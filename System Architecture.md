# Hijaa, System Architecture

Version 0.11.2, Draft for team review
Aligned with product documentation v3.11
Date: December 19, 2026
Status: Draft. Confirmed requirements, team decisions, and proposed items are separated. See section 19.

## Document control

| Item | Value |
|---|---|
| Owner | Hijaa Engineering |
| Audience | Engineering, Security, Product, QA, Operations, Legal review |
| Scope | MVP web platform for children 7 to 12, parents, reviewed doctors, admins |
| Sources | `PRD.md`, `Feature List.md`, `SRS.md`, `Legal Drafts.md` (v3.11) |
| Related design | `System Design.md` covers component internals |
| Change process | Material changes need an ADR update and requirement check |
| Legal status | Legal drafts are non-binding and non-final until counsel approves |

This document defines the high-level structure: components, boundaries, external systems, major flows, constraints, deployment boundaries, and why the system is shaped this way. It does not replace the SRS. If they disagree, the SRS wins until this document is fixed.

### Decision status legend

| Status | Meaning |
|---|---|
| Confirmed | Stated in `PRD.md`, `Feature List.md`, `SRS.md`, or `Legal Drafts.md`. Legal drafts stay non-final. |
| Derived | Direct result of a Confirmed requirement. Requirement fixed; implementation may need approval. |
| Proposed | Recommendation only. Needs team review and ADR acceptance. |
| Accepted | Team decision in section 19. |
| Accepted with modification | Team decision with changes applied. |
| Open / TBD | Unresolved choice, owner to name. |
| Rejected | Reviewed and excluded from MVP. |
| Deferred | Excluded from MVP, may revisit later with new evidence. |

The December 16, 2026 review covered 14 assumptions, 8 follow-ups, and 5 simplifications. Open items must be resolved before Version 1.0.

## 1. Executive summary

Hijaa is a privacy-first, local-first web platform for Arabic reading practice. Children practise short exercises; parents follow progress and control consent; reviewed doctors view linked children read-only and chat with parents; admins review doctors, reports, questions, and platform health.

Stack and decisions:

1. **React web app, PWA (decision 5).** Child, parent, doctor, and admin views; device state for sync. React Confirmed; PWA, service worker, IndexedDB, outbox, sync protocol Accepted; TypeScript Proposed.
2. **Node.js modular monolith (1).** Owns identity, consent, learning, doctors, chat, notifications, admin, audit, config. Node.js Confirmed; schema and module ownership Accepted; module details, TypeScript, interfaces Proposed.
3. **Stateless FastAPI AI and speech service (2).** Generates and validates questions and processes speech in memory. FastAPI Confirmed; stateless isolation and speech placement Accepted; adapters and validators Proposed.
4. **Data and operations.** PostgreSQL main database; Redis or Valkey short-lived cache (23); private object storage for doctor documents (4); background worker (6); restricted network and egress, secret manager (3); append-only audit with signed exports and fail-closed writes (8). OCI in Riyadh (15, 16); single server with Nginx for TLS and reverse proxy (24). Deferred: HA standby, read replicas, PITR (25), full OpenTelemetry (26), advanced release controls (27). No email provider (17).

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
| ASR-05 | Non-generation API p95 under 1 second at 50 concurrent users | SRS 6 | Stateless API on the single server, indexed PostgreSQL, PostgreSQL rate limits, Redis or Valkey cache (23), async generation Proposed |
| ASR-06 | Audit log and doctor documents never deleted; admin-only | FR-06, FR-39, SRS 5 | Append-only audit, private bucket, short-lived signed URLs, least privilege, access audit Proposed |
| ASR-07 | Doctor access read-only after admission and parent link | FR-39 to FR-47 | Relationship checks, immediate revocation, read-only endpoints Proposed |
| ASR-08 | Generation spend and volume bounded and controllable | FR-51, SRS 6 | 60 per child per day; 15 USD per provider per month; alerts 50% and 80%; stop 100%; admin kill switch Confirmed. Metering Proposed |
| ASR-09 | Parent audio praise never uploaded | FR-34, SRS 5 | Device-only storage Confirmed |
| ASR-10 | Pricing is configuration; no payment or card flow | FR-55 | Config service and admin values Proposed; payments disabled Confirmed |
| ASR-11 | Speech degrades to `not_measured`, never marked wrong | FR-37, SRS 2.3 | Field Proposed; never wrong Confirmed |

### 2.2 Constraints

- Web only: current Chrome, Edge, Safari. React front end; Node.js and PostgreSQL back end; FastAPI AI.
- Google-only sign-in for parents, doctors, admins. Admin also needs a Google account allowlist.
- Hosting is Oracle Cloud Infrastructure in Riyadh. Web push uses Firebase. No email provider (17).
- Web notifications need browser permission and always keep an in-platform copy.
- Microphone only for speech exercises. Speech accuracy target is set after human tests with known samples.
- Parent phones are unverified (19). Invitations match normalized doctor-supplied phone to parent account phone reference, with neutral responses and rate limits.
- Relevant `Legal Drafts.md` rules are confirmed MVP product requirements, including chat deletion with account and backups at most 30 days (20). Legal wording stays unchanged and non-final until counsel approves.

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
| Google Identity | Sign-in Confirmed; PKCE Accepted (7) | Sign-in for parents, doctors, admins | Auth request; gets verified email, subject, name. PKCE auth code, backend token exchange, admin allowlist Confirmed |
| Claude Haiku 5.5 | Model Confirmed; adapter Proposed | Primary generation | Sends level, skill, exercise type, difficulty, language, random request ID; gets question, options, answer key. Server-side key, 8-second timeout Confirmed, validation before use |
| GPT-6 Luna | Model Confirmed; adapter Proposed | Fallback generation | Same minimized payload and response. Same validation, separate server key, circuit breaker Proposed |
| Speech provider or engine | Open / TBD; no retention Confirmed | Speech measurement | Sends short audio stream and exercise reference, no child identity; gets result or failure. TLS, memory-only processing (FR-36), `not_measured` Confirmed |
| Firebase Cloud Messaging | Accepted (15); no email provider | Web push | Plain notice text and token; delivery response. Consent-gated, no child data, in-platform copy authoritative Confirmed |
| Oracle Cloud Infrastructure | Accepted (3, 15, 16); Riyadh | Hosting, storage, secrets, monitoring | App traffic and logs; managed service endpoints. Private network, restricted egress, secret manager (3), encryption Confirmed |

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

    subgraph Server["Single Server (OCI Riyadh, decision 24)"]
        Nginx["Nginx<br/>TLS termination, reverse proxy, static assets"]
        API["Node.js Modular Monolith API<br/>REST /api/v1"]
        Worker["Background Worker<br/>jobs, reminders, summaries, projections"]
        AI["FastAPI AI and Speech Service<br/>stateless (decision 2)"]
        Cache[("Redis or Valkey<br/>short-lived cache (23)")]
        API --> AI
        Worker --> AI
        API --> Cache
    end

    subgraph Data["Data Tier (private)"]
        PG[("PostgreSQL<br/>system of record, job queue and limits (23)")]
        Obj[("Private Object Storage<br/>doctor documents (4)")]
        Audit[("Permanent audit log<br/>append-only (8)")]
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
| Web app | React Confirmed; PWA, service worker, IndexedDB Accepted (5); TypeScript Proposed | Role UI, RTL, offline practice, outbox, web push, microphone. Device-local state; hashed static assets served by Nginx | Cached shell; practice continues offline; sync retries |
| Nginx | TLS Confirmed; single-server Nginx reverse proxy Accepted (24) | TLS termination, reverse proxy to API, static asset serving. Single instance | Restart Nginx after API is healthy |
| Backend API | Node.js Confirmed; modular monolith Accepted (1); TypeScript and REST Proposed | Auth, consent, profiles, assessment, practice, sync, doctors, chat, admin, notices, audit, config. Stateless; state in PostgreSQL; single server | Process restart; clients retry with idempotency keys Proposed |
| Background worker | Accepted (6); Node.js shared modules | Reminders, summaries, invitation expiry, notices, spend alerts, projection rebuilds, retention. PostgreSQL jobs (23), worker loop on the single server | Jobs retry; delays do not block practice |
| AI and speech service | FastAPI Confirmed; stateless service and speech Accepted (2); validators Proposed | Generation adapter, validation, provider fallback, speech measurement, memory-only audio. Stateless, no audio storage; bounded by provider quotas Proposed | API uses approved bank then fixed backup; speech returns `not_measured` |
| Cache | Accepted (23); Redis or Valkey | Short-lived cache for hot reads and config flags; no durable state. Local instance on the single server | Cache miss falls back to PostgreSQL |
| PostgreSQL | Confirmed; HA standby, read replicas, PITR deferred (25) | Core data, question bank, doctor workflows, chat, audit, job queue, rate limits. Primary plus separate automated encrypted backups; vertical scaling and partitioning when needed | Restore via `Runbooks.md`; local practice continues during outage |
| Object storage | Encrypted Confirmed; private bucket Accepted (4); OCI Riyadh (15, 16) | Private encrypted OCI bucket for doctor credentials and review evidence. Durable, versioned Proposed, managed | Doctor admission blocked while unavailable |
| Audit store | Permanent admin-only Confirmed; append-only, signed exports, fail-closed Accepted (8) | Append-only PostgreSQL table plus periodic immutable export. Insert-only, durable; partitioning Proposed | Privileged admin actions fail closed if audit write fails |

Redis or Valkey is the application cache (23); PostgreSQL is not used as a cache. PostgreSQL tables and row locks cover the job queue and rate limits.

## 6. Backend module boundaries

Node.js modular monolith with module schema ownership is Accepted decision 1. Node.js and PostgreSQL are Confirmed. Detailed modules, interfaces, schemas: `System Design.md` section 6.

One Node.js deployable has strict module ownership. Each module owns its schema and exposes an internal service interface. Modules never write another module's tables. Cross-module reads use published queries or events. Simple transactions now; service extraction later if scale needs it.

| Module group | Responsibility |
|---|---|
| Identity and Access | Sign-in, sessions, PIN, roles, authorization boundaries |
| Consent and Family | Parent accounts, child profiles, consent, deletion |
| Assessment and Learning | Questionnaire, initial assessment, curriculum, practice, progress |
| Content and AI Gateway | Question bank, generation orchestration, validation, spend controls |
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

FR-52 confirms answers and progress save on device and sync when internet returns. PWA, service worker, IndexedDB, outbox, sync, conflict rules are Accepted decision 5. Detailed design: `System Design.md` section 9.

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

Child-scoped data is deleted or anonymized with account. Chat deletes with account. Generated questions and grouped statistics remain without child IDs. Doctor documents and audit records are permanent and admin-only. Backups expire within 30 days. Provider operational logs are admin-only, hold no child IDs or personal data, and are retained without automatic deletion. No child audio stored.

## 11. Security and privacy architecture

Confirmed: Google-only sign-in, 30-day session, parent PIN with lockout after 5 wrong tries, encryption in transit and at rest, admin-only production database access, permanent doctor documents and audit log, private object storage, minimal generation requests, no child audio retention, read-only doctor access, plain notifications with no child data.

Accepted (3, 7, 8): OIDC PKCE, HttpOnly Secure SameSite session cookie, Argon2id PIN hash, parent elevation, step-up re-auth, durable lockout, private subnets, restricted egress, secret manager, admin allowlist, role and relationship checks, append-only audit with signed exports and fail-closed writes. Production DB access is simple per decision 9: authorized admins only, strong credentials stored securely, restricted and audited, no regular user or developer direct access, no break-glass or JIT. Logging pipeline, field-level encryption, and browser header details remain Proposed. Details: `System Design.md` section 11.

### 11.1 Trust boundaries

```mermaid
flowchart LR
    subgraph Untrusted["Untrusted Zone"]
        Browser["Browser / Device"]
        Providers["External Providers"]
    end
    subgraph Ingress["Ingress (Single Server, decision 24)"]
        Proxy["Nginx TLS reverse proxy"]
    end
    subgraph Private["Private Application Zone (single server)"]
        API["Node API"]
        Worker["Worker"]
        AI["FastAPI AI Service"]
        Cache[("Redis or Valkey cache")]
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
    API --> Cache
    AI -->|"TLS, minimized payload"| Providers
```

Trust rules:

- Browser is untrusted. Authorization, scoring, consent, quota, validation happen on server.
- External providers are untrusted processors. Their output is validated as untrusted input.
- AI service has no access to PostgreSQL, child profiles, chat, doctor documents, or object storage.
- Database and object storage endpoints are private, reachable only from application tier.
- Authorized admins only access production database. Credentials are stored securely. Access is restricted and audited. Regular users and developers have no direct database access. No break-glass or JIT system in MVP (9).

## 12. Reliability and resilience

Practice continuity, fallback, spend stop, speech `not_measured`, offline sync, and automated encrypted PostgreSQL backups stored separately are Confirmed or required. RPO and RTO are TBD (22). HA standby, read replicas, PITR are deferred (25). Detailed failure and backup design: `System Design.md` section 12.

If AI providers, AI service, or network fail, children continue with approved bank then fixed backup. Offline answers queue locally and sync later. PostgreSQL backups are encrypted and stored separately; restore procedure is in `Runbooks.md`. Audit writes fail closed. Account deletion needs online confirmation.

## 13. Performance and scalability

MVP follows only the performance and availability requirements explicitly defined in the SRS. No availability SLA or numerical growth commitment is defined (22).

### 13.1 Confirmed service targets

| SLI | Confirmed target | Source | Measurement (Proposed) |
|---|---|---|---|
| Non-generation API latency | p95 under 1 second at 50 concurrent users | SRS 6 | Server-side request duration at Nginx and app |
| Model attempt timeout | 8 seconds per attempt | SRS 6 | AI service provider adapter timing |
| Fallback wait bound | At most 10 seconds from wait start to question display | FR-18, SRS 6 | Client and server timing |
| Practice availability | Approved bank then fixed backup if both models fail; no technical error to child | SRS 6 | Fallback and backup serve tests |

### 13.2 Capacity and validation

Baseline is 50 concurrent users. Capacity can grow later without re-architecture, but no growth multiple is promised or tested. Detailed capacity and load validation: `System Design.md` section 13.

Read replicas are deferred (25). API stays stateless; generation stays outside the normal request path.

## 14. Observability and operations

MVP uses structured logs and basic metrics. Full OpenTelemetry is deferred (26). Detailed telemetry and dashboards: `System Design.md` section 14. Runbooks: `Runbooks.md`.

Provider spend and generation operational logs are stored in PostgreSQL only, admin-only, no child identifiers or personal data. Only operational fields; retained without automatic deletion. No separate analytics or logging platform. Audit events are separate from telemetry.

## 15. Deployment and delivery architecture

Hosting is OCI in Riyadh (15, 16). Web push uses Firebase. No email provider. Single server with Nginx TLS and reverse proxy is the ingress baseline (24). Redis or Valkey provides short-lived cache (23). Restricted network and egress, secret manager: Accepted (3). Object storage for doctor documents: Accepted (4). Worker: Accepted (6). Append-only audit with signed exports and fail-closed writes: Accepted (8). Deferred: HA standby, read replicas, PITR (25), full OpenTelemetry (26), SBOM, image signing, automated rollback (27). Release uses lightweight CI and restart-based deploy with manual rollback. No strict RPO or RTO set.

### 15.1 Environment topology

| Environment | Purpose | Data | Provider keys | Access |
|---|---|---|---|---|
| Development | Feature work and unit tests | Synthetic only | Separate dev keys, low caps | Engineering |
| Staging | Integration, E2E, performance, privacy checks | Synthetic only | Separate staging keys, low caps | Engineering and QA |
| Production | Live MVP | Real family data, least privilege | Separate production keys in secret manager | Authorized admins only for production database; restricted engineering operations without direct database access; on-call |

No production child data in development or staging. Test fixtures use synthetic names and synthetic audio or no audio. Detailed OCI topology, backups, pipeline: `System Design.md` section 15.

## 16. Configuration

Configuration key names and admin configuration UI are Accepted decision 14. Values are not hardcoded in client or backend. Detailed catalog: `System Design.md` section 16.

Configuration covers pricing, family limits, auth, assessment, learning, practice, AI limits and routing, doctor invitations, chat and rating limits, active day, and analytics cohort threshold. Changes are validated, audited, applied through admin UI or versioned configuration.

## 17. Architecture decisions

Review decisions are in section 19. Accepted: ADR-001, 002, 003, 004, 009, 010, 011, modified 012. Proposed: ADR-005, 006, 007, 008. Requirement-derived rules stay requirements even if a proposed ADR is rejected.

| ADR | Decision | Status | Why and consequence |
|---|---|---|---|
| ADR-001 | Node.js modular monolith with strict schema and module ownership | Accepted (1) | Fits team size and transactions; allows later extraction. Enforce boundaries. |
| ADR-002 | Stateless FastAPI for AI and speech | Accepted (2) | Fits Python AI, limits child data exposure, isolates speech and AI concerns, allows kill switch. Adds internal hop. |
| ADR-003 | PostgreSQL for core data, job queue, rate limits; Redis or Valkey for short-lived cache | Accepted (23) | Durable consistency without using the cache as a system of record. Adds one cache service on the single server. |
| ADR-004 | Local-first PWA: service worker, IndexedDB, append-only outbox, batch sync | Accepted (5) | Offline practice and idempotent sync. Adds client sync complexity and schema versioning. |
| ADR-005 | Speech audio memory-only | Proposed | Strong privacy; meets FR-36. No replay for QA; use synthetic samples. |
| ADR-006 | Dual-provider generation with validation and bank/backup ladder | Proposed | Meets fallback, wait bound, continuity. More provider and validator upkeep. |
| ADR-007 | Permanent questions with rejected fingerprints; child try logs follow deletion | Proposed | Reconciles permanent bank with deletion and grouped admin view. |
| ADR-008 | Doctor access via active link, read-only, immediate revoke | Proposed | Enforces consent and least privilege. Check link and admission on every query. |
| ADR-009 | Pricing, limits, routing, kill switches in versioned config and admin UI | Accepted (14) | Free-period display and launch changes without code. Needs validation, audit, cache invalidation. |
| ADR-010 | OCI Riyadh, private subnets, restricted egress, secret manager | Accepted (3, 15, 16) | Confirmed security baseline. Legal wording still needs counsel. |
| ADR-011 | Append-only audit with signed immutable exports and fail-closed writes | Accepted (8) | Permanent, admin-only, tamper-evident. Storage grows; plan partitions and export lifecycle. |
| ADR-012 | Authorized admins and specialists see selected or all child-level data and group analytics regardless of size; cohort threshold only for anonymized or aggregated analytics where individuals cannot otherwise be identified | Accepted with modification (13) | Protects anonymized analysis without blocking authorized support. Child views read-only, audited, no chat, contact, edit, or export. |

## 18. Requirement traceability

Links Confirmed requirements and accepted decisions to components. Sections refer to this document for boundaries and `System Design.md` for implementation. Proposed or Open components are drafts.

| Group | Main components | Sections | Verify |
|---|---|---|---|
| FR-01 to FR-06 Accounts | Identity and Access, Consent and Family, Audit | 6, 10.3, 11.2, 11.3 | Google flow, 30-day expiry, PIN lockout, 5-child limit, consent gate, deletion cascade, retained records |
| FR-07 to FR-11 Assessment | Assessment, Practice and Sync | 6, 9.2, 10 | Questionnaire gate, plain total, optional B3 to B8, fixed tasks, per-item resume |
| FR-12 to FR-25 Generation and bank | Question Bank and AI Gateway, FastAPI AI, Admin | 7, 10, 11.5, 16 | Minimized DTO, model order, validation, retries, prefetch, 10-second budget, bank states, rejected fingerprints, rate flags, admin filters, no session repeat |
| FR-26 to FR-34 Curriculum and practice | Curriculum and Learning, Practice and Sync, Notifications | 6, 9, 10, 16 | Levels 0 to 6, no daily cap, hint ladder, stars never decrease, reading tools, active minutes, 30-minute notice, 14-day summary, reminder, device-only praise |
| FR-35 to FR-38 Speech | Speech Gateway, FastAPI speech | 8, 11.5 | No audio stored, not-measured outcome, human calibration before target |
| FR-39 to FR-47 Doctor, chat, ratings | Directory, Linking, Messaging and Safety, Ratings | 6, 10, 11.2, 11.3, 11.7 | Admission review, directory search and city filter, link consent and revoke, read-only fields, invitation limits and expiry, neutral response, chat limits, anonymous ratings, report, block |
| FR-48 to FR-51, FR-56 Admin and metrics | Admin and Audit, Configuration, Analytics | 6, 7.6, 10.4, 11.6, 16 | Doctor decisions, report moderation, authorized child-level views with audit and no chat or contact, kill switch, audit entries, grouped measures, 04:00 Cairo active day, no child names in grouped measures, cohort threshold only for anonymized or aggregated analytics |
| FR-52 Sync | Local store, Practice and Sync | 9 | Offline answers, outbox retry, idempotent batch sync, conflict rules |
| FR-53 to FR-54 Notifications | Notifications, worker, Firebase push | 5, 6, 11.7 | Consent, in-platform copy, plain notice without child data |
| FR-55 Pricing and no payment | Configuration, Web app | 2.1, 16 | Struck-through prices, FREE and مجاني لفترة محدودة, config change, no card or renewal |
| SRS 6 non-functional | All containers, observability, deployment | 7, 12, 13, 14, 15 | API p95, generation timeout and wait, daily limit, spend alerts and stop, encryption, admin-only access, backup fallback |

## 19. Decision record

Review on December 16, 2026: assumptions 1 to 14, follow-ups 15 to 22, simplifications 23 to 27. Statuses are in the legend above.

| # | Status | Decision |
|---|---|---|
| 1 | Accepted | Node.js modular monolith; strict schema and module ownership. |
| 2 | Accepted | Stateless FastAPI service for AI and speech. |
| 3 | Accepted | OCI private subnets, restricted egress, secret manager. |
| 4 | Accepted | Private encrypted object storage for doctor documents. |
| 5 | Accepted | PWA, service worker, IndexedDB, event outbox, batch sync, conflict rules. |
| 6 | Accepted | Background worker and job queue. |
| 7 | Accepted | OIDC PKCE, HttpOnly Secure SameSite session cookie, Argon2id PIN hash, elevation, step-up re-auth, durable lockout. Durations configurable, Open. |
| 8 | Accepted | Append-only audit role, signed immutable exports, fail-closed writes. |
| 9 | Accepted with modification | Simple admin-only production DB access, no break-glass or JIT. Authorized admins only, strong credentials stored securely, restricted and audited; no direct access for regular users or developers. |
| 10 | Accepted | Question states: `validated`, `approved`, `edited`, `rejected`, `flagged`. |
| 11 | Ignored / open | Normalized content hash not adopted. Blocked rejected repeats Confirmed; fingerprint mechanism open. |
| 12 | Accepted | Online authentication confirmation, server cascade, local wipe. |
| 13 | Accepted with modification | Authorized admins and specialists view one child on selection, all children individually on select all, and group analytics regardless of size. Fewer-than-10 threshold applies only to anonymized or aggregated analytics where individuals cannot otherwise be identified; never restricts authorized child-level views. Child views are read-only and audited, with no chat, parent contact, edit, or export. |
| 14 | Accepted | Key names and admin configuration UI. |
| 15 | Confirmed | Oracle Cloud Infrastructure and Firebase. |
| 16 | Accepted | Riyadh. Legal wording pending counsel. |
| 17 | Rejected | No email provider; in-platform notices and web push only. |
| 18 | Open | Speech engine and accuracy threshold set after human tests with known samples. |
| 19 | Rejected for MVP | Phones not verified. Invitations match normalized doctor-supplied phone with parent account phone reference. Residual risk accepted with neutral responses, 10 per day, 14-day expiry, reporting, and monitoring. |
| 20 | Confirmed as MVP product requirements | Legal draft rules apply to architecture and implementation; wording unchanged, non-final until counsel. Chat and reported evidence delete or anonymize with account; backups at most 30 days. Only non-content moderation metadata (report ID, decision, reason code, timestamps) remains in the permanent audit log. No separate evidence retention or legal hold in the MVP. |
| 21 | Accepted | Provider spend and generation logs in PostgreSQL only, admin-only, no child IDs or personal data, operational fields only, no automatic deletion, no separate analytics or logging platform. |
| 22 | Rejected fixed commitments | RPO and RTO TBD; separate automated encrypted PostgreSQL backups and documented tested restore required; no availability SLA or numerical growth commitment. |
| 23 | Accepted | Redis or Valkey is the short-lived cache. PostgreSQL is not used as a cache. PostgreSQL tables and row locks cover job queue and rate limits. Trade-off: one extra cache service on the single server. |
| 24 | Accepted | Single server with Nginx for TLS termination and reverse proxy. Trade-off: restart interrupts access during deploy, no horizontal failover. |
| 25 | Deferred | HA standby, read replicas, PITR deferred. Primary PostgreSQL with separate encrypted backups and restore. Trade-off: longer recovery, possible recent data loss, reporting shares primary. Revisit with evidence. |
| 26 | Deferred | Full OpenTelemetry deferred. Structured logs and basic metrics. Trade-off: less tracing, slower diagnosis. |
| 27 | Partly accepted | CI keeps lint, typecheck, unit tests, dependency and secret scans, migration check, basic SAST if available, restart-based deploy, manual rollback. Defer SBOM, image signing, automated rollback. Trade-off: higher release risk, less supply-chain assurance. |

Open and derived items:

- Derived, needs confirmation: delete or anonymize child attempt logs while keeping permanent bank questions and grouped counts (FR-06 vs FR-20/21). Product and Legal confirm split.
- Open: question fingerprint mechanism (blocked repeats Confirmed); speech engine, audio caps, accuracy threshold after human tests; PIN elevation and lockout durations and recovery flow; API contract and OpenAPI.
- Proposed: precomputed admin metric snapshots (grouped on demand or materialized views; slower reports at larger volume).
- Revisit deferred items with evidence: HA standby, read replicas, PITR (25) operations data; full OpenTelemetry (26); advanced supply-chain controls (27).

Review summary: 11 assumptions accepted (1, 2, 3, 4, 5, 6, 7, 8, 10, 12, 14), 2 accepted with modification (9, 13), 1 ignored (11). Follow-ups 15 to 22 and simplifications 23 to 27 are recorded above.

Before Version 1.0: close delivery tasks T-01 to T-04, resolve remaining open items, approve final legal wording with counsel, and review Proposed ADRs 005, 006, 007, 008. Version 1.0 is the approved baseline.

## 20. Risks and open decisions

| Risk or open decision | Impact | Mitigation and owner |
|---|---|---|
| Legal drafts non-final | Notice and store text may change | Keep configurable; counsel before launch; Product and Legal |
| Speech target before human tests | Mislabel children | Threshold in config; test known child samples; Product and QA |
| Phones not verified | Wrong or spoofed number may expose invitation or reach wrong account | Decision 19 controls: exact match, neutral reply, 10 per day, 14-day expiry, rate limits, reporting, monitoring; Security and Product accept risk |
| No availability SLA, single-server ingress, and deferred DB resilience | Partners expect commitment; restart interrupts access, slower recovery | State MVP status; keep continuity and fallback; stay within 50 users; monitor; use restore procedure; revisit decision 25 with evidence; Product and Engineering |

## 21. Delivery tasks

These accepted risks are delivery tasks, not open decisions. Each task closes with evidence before Version 1.0.

| ID | Task | Acceptance evidence | Owner | Where specified |
|---|---|---|---|---|
| T-01 | Treat push as best effort and keep the in-platform notice authoritative; test supported browsers and installed iOS | Supported browser and installed iOS test matrix passes; denied, unsupported, or failed push still leaves an in-platform notice and unread state; push payload has no child data | Notifications with QA | Design 6, 10.3, 12.1 |
| T-02 | Require online authenticated confirmation for deletion; wipe local data only after server confirmation; retry an interrupted wipe | Offline deletion is blocked; interrupted wipe resumes; a restore before backup expiry reapplies deletion; completion audit event exists; no child data remains on device | UX and Engineering | Design 9.1, 10.3, 11.2 |
| T-03 | Restrict admin database access and child-level views to authorized admins with secure credentials, explicit permission, read-only views, and audit on every access; no user or developer database access, break-glass, JIT, chat, contact, edit, export, or cohort hiding | Access review passes; negative tests deny developer database access, break-glass, JIT, edit, export, chat, contact, and cohort hiding; every child view writes an audit event; admin actions fail closed when audit write fails | Security and Product | Design 11.3, 11.6, 11.7 |
| T-04 | Verify Arabic RTL, accessibility, and low-end device behavior on supported browsers and slow networks | RTL and accessibility checklist passes; low-end device and slow network tests pass; open defects are closed or accepted by Product and QA | QA and Design | Design 13.3, 15.3 |

## 22. Future evolution

- **Flutter app:** reuse versioned REST API, offline event contract, Google identity. Device-only praise and sync model apply.
- **Payments:** add billing module and provider behind disabled flag. Pricing config is already separate.
- **Doctor plans, exports, multi-clinic:** need write-scoped permissions, consent, audit, data minimization, tenant IDs, stronger isolation. Not in MVP.
- **Video calls:** need separate real-time media architecture, consent, retention, security review. Excluded from MVP.
- **More AI providers:** add adapters behind router, validation, spend meter, kill switch without changing client or practice contracts.

## 23. Glossary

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
| Parent elevation | Short-lived server flag after correct PIN; needed for parent areas |
| Question fingerprint | Mechanism to block rejected repeats. Normalized hash ignored (11); mechanism open |
| Rejected question | Failed validation or admin review; never shown again |
| Sync outbox | Durable device queue of practice events awaiting server acknowledgement |
| Wait budget | Max 10 seconds child waits for generated question before bank or fixed backup |
| Operational log | Admin-only PostgreSQL record of provider spend and generation events; operational fields only, no child IDs or personal data, retained without automatic deletion, not exported elsewhere |
| RPO | Recovery point objective: max acceptable data loss window. TBD |
| RTO | Recovery time objective: max acceptable restore time. TBD |
| PITR | Point-in-time recovery. Deferred (25) |
