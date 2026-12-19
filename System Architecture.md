# Hijaa, System Architecture

Version 0.13.0, Draft for team review
Aligned with product documentation v3.12
Date: December 19, 2026
Status: Draft. Confirmed requirements, team decisions, and proposed items are separated.

## Document control

| Item | Value |
|---|---|
| Owner | Hijaa Engineering |
| Audience | Engineering, Security, Product, QA, Operations, Legal review |
| Scope | MVP web platform for children 7 to 12, parents, reviewed doctors, admins |
| Sources | `PRD.md`, `Feature List.md`, `SRS.md` (v3.12); `Legal Drafts.md` (v3.11) |
| Related design | `System Design.md` covers component internals |
| Change process | Material changes need an ADR update and requirement check |
| Legal status | Legal drafts are non-binding and non-final until counsel approves |

This document defines the high-level structure: components, boundaries, external systems, major flows, constraints, deployment boundaries, and why the system is shaped this way. It does not replace the SRS. If they disagree, the SRS wins until this document is fixed.

### Status legend

| Status | Meaning |
|---|---|
| Confirmed | Stated in `PRD.md`, `Feature List.md`, `SRS.md`, or `Legal Drafts.md`. Legal drafts stay non-final. |
| Derived | Direct result of a Confirmed requirement. Requirement fixed; implementation may need approval. |
| Proposed | Recommendation only. Needs team review and ADR acceptance. |
| Accepted | Team decision recorded in this document. |
| Accepted with modification | Team decision with changes applied. |
| Open / TBD | Unresolved choice, owner to name. |
| Rejected | Reviewed and excluded from MVP. |
| Deferred | Excluded from MVP, may revisit later with new evidence. |

The December 16, 2026 review and the December 19, 2026 simplification decisions are reflected in the ADRs, decisions, and open items. Open items must be resolved before Version 1.0.

## 1. Executive summary

Hijaa is a privacy-first, local-first web platform for Arabic reading practice. Children practise short exercises; parents follow progress and control consent; reviewed doctors view linked children read-only and chat with parents; admins review doctors, reports, questions, and platform health.

Stack and decisions:

1. **React web app, PWA.** Child, parent, doctor, and admin views; device state for sync. React Confirmed; PWA, service worker, IndexedDB, outbox, sync protocol Accepted; TypeScript Proposed.
2. **Node.js modular monolith.** Owns identity, consent, learning, doctors, chat, notifications, admin, audit, config. Node.js Confirmed; schema and module ownership Accepted; module details, TypeScript, interfaces Proposed.
3. **Stateless FastAPI AI and speech service.** Generates and validates questions and processes speech in memory. FastAPI Confirmed; stateless isolation and speech placement Accepted; adapters and validators Proposed.
4. **Data and operations.** PostgreSQL main database for core data, job queue, rate limits, and short-lived cache table; private object storage for doctor documents; background worker; restricted network and egress, secret manager; append-only audit with signed exports and fail-closed writes. OCI in Riyadh; single server with Nginx for TLS termination and reverse proxy to the local Node API, worker, and FastAPI service. Deferred: Valkey cache, HA standby, PITR, full OpenTelemetry, advanced release controls. No email provider.

Key properties:

- **Practice continuity:** provider, AI service, or network failure never stops practice. Ladder: generated question, approved bank, fixed backup. Offline answers save locally and sync later. Order and limits Confirmed; orchestration Proposed.
- **Data minimization:** generation requests carry pedagogical fields only. No child audio stored. Notifications carry no child data. Doctor access needs admission and an active parent link. Admin access is allowlisted and audited.

## 2. Goals, constraints, and non-goals

### 2.1 Architecturally significant requirements

| ID | Requirement (Confirmed) | Source | Design response |
|---|---|---|---|
| ASR-01 | Generation requests have no child name, background or questionnaire answers, audio, or account IDs | FR-13, SRS 6 | Allowlist DTO Proposed; no child IDs to providers |
| ASR-02 | No child audio stored | FR-36, SRS 5 | Memory-only endpoint Proposed; body logging off; no storage path |
| ASR-03 | Practice continues if generation fails or stops | FR-18, FR-25, FR-51, SRS 6 | Prefetch, 10-second wait, bank then fixed backup; kill switch before provider calls Proposed |
| ASR-04 | Answers and progress save on device and sync when internet returns | FR-52 | Local store, durable outbox, idempotent sync, server-derived progress Proposed |
| ASR-05 | Non-generation API p95 under 1 second at 50 concurrent users | SRS 6 | Stateless API on the single server, indexed PostgreSQL, PostgreSQL rate limits and short-lived cache table, async generation Proposed |
| ASR-06 | Audit log and doctor documents never deleted; admin-only | FR-06, FR-39, SRS 5 | Append-only audit, private bucket, short-lived signed URLs, least privilege, access audit Proposed |
| ASR-07 | Doctor access read-only after admission and parent link | FR-39 to FR-47 | Relationship checks, immediate revocation, read-only endpoints Proposed |
| ASR-08 | Generation spend and volume bounded and controllable | FR-51, SRS 6 | 60 per child per day; 15 USD per provider per month; alerts 50% and 80%; stop 100%; admin kill switch Confirmed. Metering Proposed |
| ASR-09 | Parent audio praise never uploaded | FR-34, SRS 5 | Device-only storage Confirmed |
| ASR-10 | Pricing is configuration; no payment or card flow | FR-55 | Config service and admin values Proposed; payments disabled Confirmed |
| ASR-11 | Speech degrades to `not_measured`, never marked wrong | FR-37, SRS 2.3 | Field Proposed; never wrong Confirmed |

### 2.2 Constraints

- Web only: current Chrome, Edge, Safari. React front end; Node.js and PostgreSQL back end; FastAPI AI.
- Google-only sign-in for parents, doctors, admins. Admin also needs a Google account allowlist.
- Hosting is Oracle Cloud Infrastructure in Riyadh. Web push uses Firebase. No email provider.
- Web notifications need browser permission and always keep an in-platform copy.
- Microphone only for speech exercises. Speech accuracy target is set after human tests with known samples.
- Parent phones are unverified. Invitations match normalized doctor-supplied phone to parent account phone reference, with neutral responses and rate limits.
- Relevant `Legal Drafts.md` rules are confirmed MVP product requirements, including chat deletion with account and backups at most 30 days. Legal wording stays unchanged and non-final until counsel approves.
- Provider spend records and generation operational logs are admin-only PostgreSQL records with no child identifiers or personal data, never exported to another logging platform, and auto-deleted after 90 days. General structured application logs and metrics follow a separate retention rule with no child personal data.

### 2.3 Non-goals

Flutter app, payments, subscription billing or renewal, doctor-edited plans, exports, multi-clinic features, adult content, keyboard shortcuts, diagnosis, treatment, medical-record integration, video or voice calls, public content marketplace, social network, ads, cross-site tracking, offline account deletion without server confirmation.

## 3. Architecture principles

Proposed guidance only; no new requirements.

| Principle | Application |
|---|---|
| Privacy by design | Collect only what a feature needs. Keep sensitive data out of prompts, logs, notices, analytics. Device-only data stays on device. |
| Child safety first | No ads, sharing, audio retention, red marks, star removal, or child comparison. Model output is untrusted and validated before display. |
| Local-first practice | Practice works offline. Device owns outbox; server owns durable account and progress after sync. |
| Graceful degradation | Every AI or network dependency has a non-AI fallback. Child sees no infrastructure error in practice. |
| Least privilege and relationships | Access is role plus relationship: parent to child, active doctor link, allowlisted admin. Revocation applies on next request. |
| Modular monolith, isolated AI | One Node.js deployable with strict modules. AI and speech run in FastAPI for isolation, security, provider controls. |
| Configuration over hardcoding | Limits, pricing, routing, flags are config. Privileged changes are audited. |
| Observable and auditable | Structured logs and metrics without personal data. Privileged actions write immutable audit events. |
| Cost-aware AI | Generation is prefetched, quota-limited, deduplicated, cached, spend-capped. Backup content is seeded ahead. |

## 4. System context

### 4.1 Context diagram

```mermaid
flowchart LR
    Child["Child (7 to 12)"] --> Web["Hijaa Web App"]
    Parent["Parent / Guardian"] --> Web
    Doctor["Reviewed Doctor"] --> Web
    Admin["Hijaa Admin"] --> Web
    Specialist["Content Reviewer (outside daily use)"] -.-> Admin

    Web -->|"HTTPS, Web Push"| Platform["Hijaa Platform (Proposed design)"]

    Platform -->|"OIDC with PKCE"| Google["Google Identity (confirmed)"]
    Platform -->|"Pedagogical fields only"| LLM["Claude Haiku 5.5 / GPT-6 Luna (confirmed)"]
    Platform -->|"Ephemeral audio in memory"| Speech["Speech Processing (engine TBD)"]
    Platform -->|"Plain notices, no child data"| Push["Firebase Web Push (confirmed)"]
    Platform -->|"Encrypted storage"| OCI["Oracle Cloud Infrastructure, Riyadh (confirmed)"]
```

### 4.2 External systems and data exchanged

| System | Status | Purpose | Data and controls (Proposed unless noted) |
|---|---|---|---|
| Google Identity | Sign-in Confirmed; PKCE Accepted | Sign-in for parents, doctors, admins | Auth request; gets verified email, subject, name. PKCE auth code, backend token exchange, admin allowlist Confirmed |
| Claude Haiku 5.5 | Model Confirmed; adapter Proposed | Primary generation | Sends level, skill, exercise type, difficulty, language, random request ID; gets question, options, answer key. Server-side key, 8-second timeout Confirmed, validation before use |
| GPT-6 Luna | Model Confirmed; adapter Proposed | Fallback generation | Same minimized payload and response. Same validation, separate server key, circuit breaker Proposed |
| Speech provider or engine | Open / TBD; no retention Confirmed | Speech measurement | Sends short audio stream and exercise reference, no child identity; gets result or failure. TLS, memory-only processing (FR-36), `not_measured` Confirmed |
| Firebase Cloud Messaging | Accepted; no email provider | Web push | Plain notice text and token; delivery response. Consent-gated, no child data, in-platform copy authoritative Confirmed |
| Oracle Cloud Infrastructure | Accepted; Riyadh | Hosting, storage, secrets, monitoring | App traffic and logs; managed service endpoints. Private network, restricted egress, secret manager, encryption Confirmed |

No email provider: in-platform notices and web push are the only channels. A child has no separate Google account and uses a profile under the signed-in parent. Parent areas need a PIN; child experience runs in a restricted child context.

## 5. Container architecture

### 5.1 Container diagram

```mermaid
flowchart TB
    subgraph Device["User Device (Chrome, Edge, Safari)"]
        UI["React SPA / PWA<br/>Child, Parent, Doctor, Admin"]
        Local["IndexedDB<br/>answers, outbox, settings,<br/>mascot, device-only praise audio"]
        SW["Service Worker<br/>app shell cache, sync trigger, push"]
        Mic["Microphone<br/>speech exercises only"]
        UI <--> Local
        UI --- SW
        UI --> Mic
    end

    subgraph Server["Single Server (OCI Riyadh)"]
        Nginx["Nginx<br/>TLS termination, reverse proxy, static assets"]
        API["Node.js Modular Monolith API<br/>REST /api/v1"]
        Worker["Background Worker<br/>jobs, reminders, summaries, projections"]
        AI["FastAPI AI and Speech Service<br/>stateless"]
        API --> AI
        Worker --> AI
    end

    subgraph Data["Data Tier (private)"]
        PG[("PostgreSQL<br/>system of record, job queue, limits, cache")]
        Obj[("Private Object Storage<br/>doctor documents")]
        Audit[("Permanent audit log<br/>append-only")]
    end

    subgraph External["External Providers"]
        Google["Google OIDC"]
        LLM1["Claude Haiku 5.5"]
        LLM2["GPT-6 Luna"]
        Speech["Speech Engine"]
        FCM["Firebase Web Push"]
    end

    UI -->|"HTTPS"| Nginx
    SW -->|"HTTPS sync"| Nginx
    Nginx --> API
    API --> PG
    API --> Obj
    API --> Audit
    Worker --> PG
    AI --> LLM1
    AI --> LLM2
    AI --> Speech
    API --> Google
    Worker --> FCM
```

### 5.2 Container responsibilities

| Container | Status and tech | Responsibilities and state | Failure behavior |
|---|---|---|---|
| Web app | React Confirmed; PWA, service worker, IndexedDB Accepted; TypeScript Proposed | Role UI, RTL, offline practice, outbox, web push, microphone. Device-local state; hashed static assets served by Nginx | Cached shell; practice continues offline; sync retries |
| Nginx | TLS Confirmed; single-server Nginx reverse proxy Accepted | TLS termination, reverse proxy to local Node API, worker, and FastAPI service, static asset serving. Single instance | Restart Nginx after API is healthy |
| Backend API | Node.js Confirmed; modular monolith Accepted; TypeScript and REST Proposed | Auth, consent, profiles, assessment, practice, sync, doctors, chat, admin, notices, audit, config. Stateless; state in PostgreSQL; single server | Process restart; clients retry with idempotency keys Proposed |
| Background worker | Accepted; Node.js shared modules | Reminders, summaries, invitation expiry, notices, spend alerts, projection rebuilds, materialized view refresh, retention. PostgreSQL jobs, worker loop on the single server | Jobs retry; delays do not block practice |
| AI and speech service | FastAPI Confirmed; stateless service and speech Accepted; validators Proposed | Generation adapter, validation, provider fallback, speech measurement, memory-only audio. Stateless, no audio storage; bounded by provider quotas Proposed | API uses approved bank then fixed backup; speech returns `not_measured` |
| PostgreSQL | Confirmed; HA standby and PITR deferred | Core data, question bank, doctor workflows, chat, audit, job queue, rate limits, and short-lived cache table. Primary plus separate automated encrypted backups; vertical scaling and partitioning when needed | Restore via `Runbooks.md`; local practice continues during outage |
| Object storage | Encrypted Confirmed; private bucket Accepted; OCI Riyadh | Private encrypted OCI bucket for doctor credentials and review evidence. Durable, versioned Proposed, managed | Doctor admission blocked while unavailable |
| Audit store | Permanent admin-only Confirmed; append-only, signed exports, fail-closed Accepted | Append-only PostgreSQL table plus periodic immutable export. Insert-only, durable; partitioning Proposed | Privileged admin actions fail closed if audit write fails |

PostgreSQL is the only data store in the MVP. PostgreSQL tables and row locks cover the job queue and rate limits, and a short-lived cache table with expiry in PostgreSQL covers hot reads and config flags. Valkey is deferred; no separate cache service runs in the MVP.

## 6. Backend module boundaries

Node.js modular monolith with module schema ownership is Accepted. Node.js and PostgreSQL are Confirmed. Detailed modules, interfaces, schemas: `System Design.md` section 6.

One Node.js deployable has strict module ownership. Each module owns its schema and exposes an internal service interface. Modules never write another module's tables. Cross-module reads use published queries or events. Simple transactions now; service extraction later if scale needs it.

| Module group | Responsibility |
|---|---|
| Identity and Access | Sign-in, sessions, PIN, roles, authorization boundaries |
| Consent and Family | Parent accounts, child profiles, consent, deletion |
| Assessment and Learning | Questionnaire, initial assessment, curriculum, practice, progress |
| Content and AI Gateway | Question bank, generation orchestration, validation, spend controls, child-specific attempt logs |
| Care and Messaging | Doctor directory, invitations, links, chat, ratings, safety |
| Notifications and Admin | Reminders, summaries, admin operations, audit, config |

## 7. AI generation boundary

SRS confirms model order, automated checks, one retry then fallback model, 8-second attempt timeout, 10-second wait budget, prefetch, approved bank then fixed backup, permanent bank, admin review, quotas, spend cap, kill switch. Detailed flow, DTO, validation, states, cost controls: `System Design.md` section 7.

FastAPI is the only component calling model providers. Node API owns prefetch, quota checks, child wait budget, and fallback ladder. Requests carry pedagogical fields only, no child identity. Every candidate passes automated checks before display. If generation is unavailable, slow, or stopped, practice uses approved bank, then fixed backup.

| Constraint | Boundary |
|---|---|
| Models | Claude Haiku 5.5 primary, GPT-6 Luna fallback |
| Timeouts | 8 seconds per model attempt, at most 10 seconds before backup |
| Limits | 60 generated questions per child per day; 15 USD per provider per month |
| Spend controls | Alerts at 50% and 80%, stop at 100%, admin kill switch |
| Privacy | No child identifiers, answers, audio, chat, or contact data in provider requests |

## 8. Speech boundary

Speech exercises, no audio storage, `not_measured` fallback, and human testing before an accuracy target are Confirmed. Detailed design: `System Design.md` section 8.

Microphone only for speech exercises. Audio streams to FastAPI, processes in memory, and is never written to disk, object storage, queues, logs, traces, or database. Node API stores only measurement result, `not_measured`, timing metadata, and exercise reference. If speech cannot be measured, the exercise advances and is never marked wrong. Engine, audio caps, and accuracy thresholds stay Open until human tests with known samples.

## 9. Local-first client boundary

FR-52 confirms answers and progress save on device and sync when internet returns. PWA, service worker, IndexedDB, outbox, sync, conflict rules are Accepted. Detailed design: `System Design.md` section 9.

Web app is a PWA with IndexedDB and a durable outbox. Answers and progress write locally first, then sync in idempotent batches when online. Server-derived aggregates are authoritative after sync. Stars never decrease. Account deletion needs online confirmation, then local wipe. Unsynced progress is lost if local storage is cleared before sync.

## 10. Data architecture

PostgreSQL is the main database, private object storage holds doctor documents, audit is append-only. ER model, schemas, retention, analytics: `System Design.md` section 10.

| Data domain | Boundary |
|---|---|
| Identity and family | Accounts, sessions, consent, child profiles, deletion requests |
| Learning and practice | Assessment, practice events, progress, speech results |
| Content | Generated questions, approved bank, validations, provider operational logs |
| Care and messaging | Doctors, credential documents, links, chat, reports, ratings |
| Audit and configuration | Append-only audit events, versioned configuration |

Child-scoped data is deleted or anonymized with account. Child-specific generated question attempt logs are anonymized by stripping child identifiers while anonymized attempt metrics are retained. Chat deletes with account. Generated questions and grouped statistics remain permanent without child IDs. Doctor documents and audit records are permanent and admin-only. Backups expire within 30 days. Provider spend records and generation operational logs are admin-only, hold no child IDs or personal data, are never exported to another logging platform, and are auto-deleted after 90 days. General structured application logs and metrics follow a separate retention rule from these operational logs. No child audio stored.

## 11. Security and privacy architecture

Confirmed: Google-only sign-in, 30-day session, parent PIN with 15-minute temporary lockout after 5 consecutive wrong tries and progressive backoff, encryption in transit and at rest, admin-only production database access, permanent doctor documents and audit log, private object storage, minimal generation requests, no child audio retention, read-only doctor access, plain notifications with no child data.

Accepted: OIDC PKCE, HttpOnly Secure SameSite session cookie, Argon2id PIN hash, parent elevation expiring after 15 minutes of inactivity, temporary 15-minute PIN lockout after 5 consecutive failed attempts with progressive backoff, PIN recovery through full parent account re-authentication, step-up re-auth, durable lockout, private subnets, restricted egress, secret manager, admin allowlist, role and relationship checks, append-only audit with signed exports and fail-closed writes. Production DB access is simple: authorized admins only, strong credentials stored securely, restricted and audited, no regular user or developer direct access, no break-glass or JIT. Logging pipeline, field-level encryption, and browser header details remain Proposed. Details: `System Design.md` section 11.

### 11.1 Trust boundaries

```mermaid
flowchart LR
    subgraph Untrusted["Untrusted Zone"]
        Browser["Browser / Device"]
        Providers["External Providers"]
    end
    subgraph Ingress["Ingress (Single Server)"]
        Proxy["Nginx TLS reverse proxy"]
    end
    subgraph Private["Private Application Zone (single server)"]
        API["Node API"]
        Worker["Worker"]
        AI["FastAPI AI Service"]
    end
    subgraph Sensitive["Restricted Data Zone"]
        PG[("PostgreSQL")]
        Obj[("Doctor Documents")]
        Audit[("Audit Store")]
    end

    Browser -->|"TLS 1.2+"| Proxy
    Proxy --> API
    API -->|"Private network, service auth"| AI
    API --> PG
    API --> Obj
    API --> Audit
    AI -->|"TLS, minimized payload"| Providers
```

Trust rules:

- Browser is untrusted. Authorization, scoring, consent, quota, validation happen on server.
- External providers are untrusted processors. Their output is validated as untrusted input.
- AI service has no access to PostgreSQL, child profiles, chat, doctor documents, or object storage.
- Database and object storage endpoints are private, reachable only from application tier.
- Authorized admins only access production database. Credentials are stored securely. Access is restricted and audited. Regular users and developers have no direct database access. No break-glass or JIT system in MVP.

## 12. Reliability and resilience

Practice continuity, fallback, spend stop, speech `not_measured`, offline sync, and automated encrypted PostgreSQL backups stored separately are Confirmed or required. RPO and RTO are TBD. HA standby and PITR are deferred. Detailed failure and backup design: `System Design.md` section 12.

If AI providers, AI service, or network fail, children continue with approved bank then fixed backup. Offline answers queue locally and sync later. PostgreSQL backups are encrypted and stored separately; restore procedure is in `Runbooks.md`. Audit writes fail closed. Account deletion needs online confirmation.

## 13. Performance and scalability

MVP follows only the performance and availability requirements explicitly defined in the SRS. No availability SLA or numerical growth commitment is defined.

### 13.1 Confirmed service targets

| SLI | Confirmed target | Source | Measurement (Proposed) |
|---|---|---|---|
| Non-generation API latency | p95 under 1 second at 50 concurrent users | SRS 6 | Server-side request duration at Nginx and app |
| Model attempt timeout | 8 seconds per attempt | SRS 6 | AI service provider adapter timing |
| Fallback wait bound | At most 10 seconds from wait start to question display | FR-18, SRS 6 | Client and server timing |
| Practice availability | Approved bank then fixed backup if both models fail; no technical error to child | SRS 6 | Fallback and backup serve tests |

### 13.2 Capacity and validation

Baseline is 50 concurrent users. Capacity can grow later without re-architecture, but no growth multiple is promised or tested. Detailed capacity and load validation: `System Design.md` section 13.

API stays stateless; generation stays outside the normal request path. Grouped admin reports are served from PostgreSQL materialized views refreshed on schedule by the worker or on demand.

## 14. Observability and operations

MVP uses structured logs and basic metrics. Full OpenTelemetry is deferred. Detailed telemetry and dashboards: `System Design.md` section 14. Runbooks: `Runbooks.md`.

General structured application logs and metrics have a separate retention rule from the Decision 21 provider operational logs below and contain no child personal data. Provider spend records and generation operational logs are stored in PostgreSQL only, admin-only, no child identifiers or personal data. Only operational fields; never exported to another analytics or logging platform. The 90-day scheduled deletion applies only to these admin-only operational records; they are auto-deleted by a scheduled PostgreSQL job after 90 days, while child-specific attempt logs and general application logs and metrics follow separate rules. Audit events are separate from telemetry.

## 15. Deployment and delivery architecture

Hosting is OCI in Riyadh. Web push uses Firebase. No email provider. Single server with Nginx TLS termination and reverse proxy to the local Node API, worker, and FastAPI service is the ingress baseline. PostgreSQL short-lived cache table covers cache needs; Valkey is deferred. Restricted network and egress, secret manager: Accepted. Object storage for doctor documents: Accepted. Worker: Accepted. Append-only audit with signed exports and fail-closed writes: Accepted. Deferred: HA standby, PITR, Valkey cache, full OpenTelemetry, SBOM, image signing, automated rollback. Release uses lightweight CI and restart-based deploy with manual rollback. No strict RPO or RTO set.

### 15.1 Environment topology

| Environment | Purpose | Data | Provider keys | Access |
|---|---|---|---|---|
| Development | Feature work and unit tests | Synthetic only | Separate dev keys, low caps | Engineering |
| Staging | Integration, E2E, performance, privacy checks | Synthetic only | Separate staging keys, low caps | Engineering and QA |
| Production | Live MVP | Real family data, least privilege | Separate production keys in secret manager | Authorized admins only for production database; restricted engineering operations without direct database access; on-call |

No production child data in development or staging. Test fixtures use synthetic names and synthetic audio or no audio. Detailed OCI topology, backups, pipeline: `System Design.md` section 15.

## 16. Configuration

Configuration key names and admin configuration UI are Accepted. Values are not hardcoded in client or backend. Detailed catalog: `System Design.md` section 16.

Configuration covers pricing, family limits, auth, assessment, learning, practice, AI limits and routing, doctor invitations, chat and rating limits, active day, and analytics cohort threshold. Changes are validated, audited, applied through admin UI or versioned configuration.

## 17. Architecture decisions

Accepted: ADR-001, 002, 003, 004, 009, 010, 011, 013, modified 012. Proposed: ADR-005, 006, 007, 008. Requirement-derived rules stay requirements even if a proposed ADR is rejected.

| ADR | Decision | Status | Why and consequence |
|---|---|---|---|
| ADR-001 | Node.js modular monolith with strict schema and module ownership | Accepted | Fits team size and transactions; allows later extraction. Enforce boundaries. |
| ADR-002 | Stateless FastAPI for AI and speech | Accepted | Fits Python AI, limits child data exposure, isolates speech and AI concerns, allows kill switch. Adds internal hop. |
| ADR-003 | PostgreSQL for core data, job queue, rate limits, and short-lived cache table | Accepted | Single data store for the MVP with durable consistency. Valkey is deferred until measurements show PostgreSQL cache contention. |
| ADR-004 | Local-first PWA: service worker, IndexedDB, append-only outbox, batch sync | Accepted | Offline practice and idempotent sync. Adds client sync complexity and schema versioning. |
| ADR-005 | Speech audio memory-only | Proposed | Strong privacy; meets FR-36. No replay for QA; use synthetic samples. |
| ADR-006 | Dual-provider generation with validation and bank/backup ladder | Proposed | Meets fallback, wait bound, continuity. More provider and validator upkeep. |
| ADR-007 | Permanent question bank; child-specific attempt logs anonymized on account deletion | Proposed | Reconciles permanent bank with deletion and grouped admin view. Rejected questions are never shown. |
| ADR-008 | Doctor access via active link, read-only, immediate revoke | Proposed | Enforces consent and least privilege. Check link and admission on every query. |
| ADR-009 | Pricing, limits, routing, kill switches in versioned config and admin UI | Accepted | Free-period display and launch changes without code. Needs validation, audit, cache invalidation. |
| ADR-010 | OCI Riyadh, private subnets, restricted egress, secret manager | Accepted | Confirmed security baseline. Legal wording still needs counsel. |
| ADR-011 | Append-only audit with signed immutable exports and fail-closed writes | Accepted | Permanent, admin-only, tamper-evident. Storage grows; plan partitions and export lifecycle. |
| ADR-012 | Authorized admins and specialists see selected or all child-level data and group analytics regardless of size; cohort threshold only for anonymized or aggregated analytics where individuals cannot otherwise be identified | Accepted with modification | Protects anonymized analysis without blocking authorized support. Child views read-only, audited, no chat, contact, edit, or export. |
| ADR-013 | PostgreSQL materialized views for grouped admin metrics, refreshed on schedule by the worker or on demand | Accepted | Keeps admin reporting off the practice path as volume grows. Adds refresh scheduling and freshness visible in reports. |

## 18. Requirement traceability

Links Confirmed requirements and accepted decisions to components. Sections refer to this document for boundaries and `System Design.md` for implementation. Proposed or Open components are drafts.

| Group | Main components | Sections | Verify |
|---|---|---|---|
| FR-01 to FR-06 Accounts | Identity and Access, Consent and Family, Audit | 6, 10.3, 11.2, 11.3 | Google flow, 30-day expiry, PIN elevation and lockout, PIN recovery, 5-child limit, consent gate, deletion cascade, attempt log anonymization, retained records |
| FR-07 to FR-11 Assessment | Assessment, Practice and Sync | 6, 9.2, 10 | Questionnaire gate, plain total, optional B3 to B8, fixed tasks, per-item resume |
| FR-12 to FR-25 Generation and bank | Question Bank and AI Gateway, FastAPI AI, Admin | 7, 10, 11.5, 16 | Minimized DTO, model order, validation, retries, prefetch, 10-second budget, bank states, rejected questions never shown, separated attempt and operational logs, 90-day operational log deletion, rate flags, admin filters, no session repeat |
| FR-26 to FR-34 Curriculum and practice | Curriculum and Learning, Practice and Sync, Notifications | 6, 9, 10, 16 | Levels 0 to 6, no daily cap, hint ladder, stars never decrease, reading tools, active minutes, 30-minute notice, 14-day summary, reminder, device-only praise |
| FR-35 to FR-38 Speech | Speech Gateway, FastAPI speech | 8, 11.5 | No audio stored, not-measured outcome, human calibration before target |
| FR-39 to FR-47 Doctor, chat, ratings | Directory, Linking, Messaging and Safety, Ratings | 6, 10, 11.2, 11.3, 11.7 | Admission review, directory search and city filter, link consent and revoke, read-only fields, invitation limits and expiry, neutral response, chat limits, anonymous ratings, report, block |
| FR-48 to FR-51, FR-56 Admin and metrics | Admin and Audit, Configuration, Analytics | 6, 7.6, 10.4, 11.6, 16 | Doctor decisions, report moderation, authorized child-level views with audit and no chat or contact, kill switch, audit entries, grouped measures from materialized views, 04:00 Cairo active day, no child names in grouped measures, cohort threshold only for anonymized or aggregated analytics |
| FR-52 Sync | Local store, Practice and Sync | 9 | Offline answers, outbox retry, idempotent batch sync, conflict rules |
| FR-53 to FR-54 Notifications | Notifications, worker, Firebase push | 5, 6, 11.7 | Consent, in-platform copy, plain notice without child data |
| FR-55 Pricing and no payment | Configuration, Web app | 2.1, 16 | Struck-through prices, FREE and مجاني لفترة محدودة, config change, no card or renewal |
| SRS 6 non-functional | All containers, observability, deployment | 7, 12, 13, 14, 15 | API p95, generation timeout and wait, daily limit, spend alerts and stop, encryption, admin-only access, backup fallback |

## 19. Decisions, risks, and open items

### 19.1 Accepted decisions

| Decision | Status | Rule |
|---|---|---|
| Decision 21: Operational logs | Accepted | Provider spend records and generation operational logs are PostgreSQL-only, admin-only, with no child identifiers or personal data, operational fields only, never exported to another logging platform, and auto-deleted after 90 days. General structured application logs and metrics follow a separate retention rule. |
| Decision 23: Data store and cache | Accepted | PostgreSQL is the only data store in the MVP: tables and row locks cover the job queue and rate limits, and a short-lived cache table with expiry in PostgreSQL covers hot reads and config flags. Valkey is deferred. |
| Child-specific attempt logs (FR-06, FR-20, FR-21) | Accepted, pending final legal sign-off | Child answers and results per generated question are stored in a child-specific attempt log, separate from the 90-day operational log. On account deletion, child identifiers are stripped or nullified while anonymized attempt metrics, permanent bank questions, and grouped counts are retained. |
| PIN elevation, lockout, and recovery (FR-03) | Accepted | Elevation lasts 15 minutes of inactivity before re-prompting for the PIN. PIN entry locks for 15 minutes after 5 consecutive failed attempts, with progressive backoff on repeated lockouts. PIN reset requires full parent account re-authentication through fresh Google sign-in. |
| Admin metric snapshots | Accepted | PostgreSQL materialized views, refreshed on schedule by the worker or on demand, serve grouped admin reports without query degradation at higher volumes. |

### 19.2 Risks

| Risk or open decision | Impact | Mitigation and owner |
|---|---|---|
| Legal drafts non-final | Notice and store text may change | Keep configurable; counsel before launch; Product and Legal |
| Speech target before human tests | Mislabel children | Threshold in config; test known child samples; Product and QA |
| Phones not verified | Wrong or spoofed number may expose invitation or reach wrong account | Exact match, neutral reply, 10 per day, 14-day expiry, rate limits, reporting, monitoring; Security and Product accept risk |
| Push support varies, especially installed iOS | Parents miss notices | Always save in-platform copy; test supported browsers; Notifications |
| Offline deletion | Child data stays on server | Require online confirmation; wipe local after; UX and Engineering |
| Admin DB access and child-level views | Insider risk, broader exposure | Authorized admins only, secure credentials, restricted and audited, no user or developer DB access, no break-glass or JIT; explicit permission, read-only child views, audit every access, no chat, contact, edit, or export, no cohort hiding; Security and Product |
| Arabic RTL and low-end devices | Usability gaps | RTL and accessibility checks, low-end device tests; QA and Design |
| Child data in logs, prompts, or operational logs | Privacy or retention breach | Allowlist DTO, log and trace redaction, admin-only PostgreSQL operational logs with no child data, auto-deleted after 90 days, CI scans; Security and Engineering |
| No availability SLA, single-server ingress, and deferred DB resilience | Partners expect commitment; restart interrupts access, slower recovery | State MVP status; keep continuity and fallback; stay within 50 users; monitor; use restore procedure; revisit deferred resilience with evidence; Product and Engineering |

### 19.3 Open items before Version 1.0

- Speech engine, audio caps, and accuracy thresholds, pending human testing with known samples. Product and QA.
- API contract and OpenAPI specification. Engineering.
- Final legal wording approval with counsel, plus review of Proposed ADRs 005, 006, 007, 008. Product, Legal, and Engineering.

Version 1.0 is the approved baseline after these items close.

### 19.4 Deferred (not open)

- HA standby and PITR.
- Valkey short-lived cache.
- Full OpenTelemetry.
- SBOM, image signing, and automated rollback.

## 20. Future evolution

- **Cache:** add Valkey when measurements show PostgreSQL short-lived cache contention. No separate cache service is in the MVP.
- **Flutter app:** reuse versioned REST API, offline event contract, Google identity. Device-only praise and sync model apply.
- **Payments:** add billing module and provider behind disabled flag. Pricing config is already separate.
- **Doctor plans, exports, multi-clinic:** need write-scoped permissions, consent, audit, data minimization, tenant IDs, stronger isolation. Not in MVP.
- **Video calls:** need separate real-time media architecture, consent, retention, security review. Excluded from MVP.
- **More AI providers:** add adapters behind router, validation, spend meter, kill switch without changing client or practice contracts.

## 21. Glossary

| Term | Definition |
|---|---|
| Active day | 04:00 to 04:00 Cairo time |
| AI and speech service | Stateless FastAPI service for question generation and ephemeral speech |
| Answer key | Server-side correct answer; never sent before answer submitted |
| Approved bank | Permanent store of admin-approved generated questions for backup |
| Child context | Restricted context for one child under a signed-in parent |
| Fixed backup | Pre-authored question used when no approved bank question exists |
| Link | Parent-approved, read-only, revocable link between admitted doctor and one child |
| `not_measured` | Speech result when measurement is unreliable; never wrong |
| Child-specific attempt log | Per-child answer and result record for a generated question; separate from the 90-day operational log; child identifiers stripped on account deletion while anonymized attempt metrics remain |
| Materialized view | PostgreSQL view refreshed on schedule by the worker or on demand to serve grouped admin reports without child names |
| Parent elevation | Short-lived server flag after correct PIN; expires after 15 minutes of inactivity; needed for parent areas |
| Rejected question | Failed validation or admin review; never shown again or used for backup |
| Sync outbox | Durable device queue of practice events awaiting server acknowledgement |
| Wait budget | Max 10 seconds child waits for generated question before bank or fixed backup |
| Operational log | Admin-only PostgreSQL record of provider spend and generation events; operational fields only, no child IDs or personal data, never exported elsewhere, auto-deleted after 90 days |
| RPO | Recovery point objective: max acceptable data loss window. TBD |
| RTO | Recovery time objective: max acceptable restore time. TBD |
| PITR | Point-in-time recovery. Deferred |
| Valkey | Deferred short-lived cache service; PostgreSQL handles caching in the MVP |
