# Hijaa, System Architecture

Version 0.17.0, Draft for team review
Aligned with product documentation v3.16
Date: December 20, 2026
Status: Draft. Confirmed requirements, team decisions, and proposed items are separated.

## Document control

| Item | Value |
|---|---|
| Owner | Hijaa Engineering |
| Audience | Engineering, Security, Product, QA, Operations, Legal review |
| Scope | MVP web platform for children 7 to 12, parents, reviewed Specialists, admins |
| Sources | `PRD.md`, `Feature List.md`, `SRS.md` (v3.16); `Legal Drafts.md` (v3.15) |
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

Hijaa is a privacy-first, local-first web platform for Arabic reading practice. Children practise short exercises; parents follow progress and control consent; reviewed Specialists view parent-assigned children read-only and communicate with the associated parent through assignment-scoped chat; admins review Specialists, reports, questions, and platform health. Specialist is the single external reviewer role.

Stack and decisions:

1. **React web app, PWA.** Child, parent, Specialist, and admin views; device state for sync. React Confirmed; PWA, service worker, IndexedDB, outbox, sync protocol Accepted; TypeScript Proposed.
2. **Node.js modular monolith.** Owns identity, consent, learning, Specialist assignments and chat, notifications, admin, config. Node.js Confirmed; schema and module ownership Accepted; module details, TypeScript, interfaces Proposed.
3. **Stateless FastAPI AI and speech service.** Generates and validates questions and processes speech in memory. FastAPI Confirmed; stateless isolation and speech placement Accepted; adapters and validators Proposed.
4. **Data and operations.** PostgreSQL main database for core data, job queue, rate limits, and short-lived cache table; private object storage for Specialist credential documents; background worker; restricted network and egress, secret manager; system-level aggregated AI token usage by model (input tokens, output tokens, requests) with no user or child identifiers. No audit-log subsystem. OCI in Riyadh; single server with Nginx for TLS termination, static assets, and reverse proxy to the local Node API only. The Node API calls FastAPI on the private network with service authentication; FastAPI and the worker have no public route. No operational backup or restore system is part of the MVP; backup and restore are post-MVP and TBD. Deferred: Valkey cache, HA standby, PITR, full OpenTelemetry, advanced release controls. No email provider.

Key properties:

- **Practice continuity:** provider, AI service, or network failure never stops practice. Ladder: generated question, approved bank, fixed backup. Offline answers save locally and sync later. Order and limits Confirmed; orchestration Proposed.
- **Data minimization:** generation requests carry pedagogical fields only. No child audio stored. Notifications carry no child data. Specialist access needs admission, an active Parent-created Child → Specialist assignment, and active consent, and is read-only for child educational/assessment data. Admin access is allowlisted. Parent is the only actor who creates assignments; Admin and Specialist do not assign children.

## 2. Goals, constraints, and non-goals

### 2.1 Architecturally significant requirements

| ID | Requirement (Confirmed) | Source | Design response |
|---|---|---|---|
| ASR-01 | Generation requests have no child name, background or questionnaire answers, audio, or account IDs | FR-13, SRS 6 | Allowlist DTO Proposed; no child IDs to providers |
| ASR-02 | No child audio stored | FR-36, SRS 5 | Memory-only endpoint Proposed; body logging off; no storage path |
| ASR-03 | Practice continues if generation fails or stops | FR-18, FR-25, FR-51, SRS 6 | Direct Node API to FastAPI calls, prefetch, 10-second wait, bank then fixed backup; kill switch before provider calls Proposed |
| ASR-04 | Answers and progress save on device and sync when internet returns | FR-52 | Local store, durable outbox, idempotent sync, server-derived progress Proposed |
| ASR-05 | Non-generation API p95 under 1 second at 50 concurrent users | SRS 6 | Stateless API on the single server, indexed PostgreSQL, PostgreSQL rate limits and short-lived cache table, prefetched direct Node API to FastAPI generation Proposed |
| ASR-06 | Specialist credential documents and review records never deleted; admin-only | FR-06, FR-39, SRS 5 | Private bucket, short-lived signed URLs, least privilege Proposed |
| ASR-07 | Specialist access read-only after admission, active Parent-created Child → Specialist assignment, and active consent | FR-39 to FR-47 | Relationship checks, immediate access blocking on revoke or consent withdrawal, read-only endpoints Proposed |
| ASR-08 | Generation spend and volume bounded and controllable | FR-51, SRS 6 | 60 per child per day; 15 USD per provider per month; alerts 50% and 80%; stop 100%; admin kill switch Confirmed. Metering Proposed |
| ASR-09 | Parent audio praise never uploaded | FR-34, SRS 5 | Device-only storage Confirmed |
| ASR-10 | Pricing is configuration; no payment or card flow | FR-55 | Config service and admin values Proposed; payments disabled Confirmed |
| ASR-11 | Speech degrades to `not_measured`, never marked wrong | FR-37, SRS 2.3 | Field Proposed; never wrong Confirmed |
| ASR-12 | Specialist access to child educational data is read only, limited to the defined educational list, and only for Parent-assigned children with active consent | FR-57 | Relationship and role checks, no all-children scope, read-only endpoints Proposed |
| ASR-13 | Single-child deletion or parent account deletion deletes applicable personal and application data; only non-identifiable aggregated AI token usage remains | FR-06, SRS 5, FR-61 | Transactional cascade across owned schemas, no anonymized attempt records, system-level token aggregates by model, scoped child deletion, server deletion then session invalidation and local purge on online or next connecting clients Proposed |

### 2.2 Constraints

- Web only: current Chrome, Edge, Safari. React front end; Node.js and PostgreSQL back end; FastAPI AI.
- Google-only sign-in for parents, Specialists, and admins. Admin also needs a Google account allowlist.
- Hosting is Oracle Cloud Infrastructure in Riyadh. Web push uses Firebase. No email provider.
- Web notifications need browser permission and always keep an in-platform copy.
- Microphone only for speech exercises. Speech accuracy target is set after human tests with known samples.
- Parent phones are unverified. Specialist invitations match a normalized Specialist-supplied phone to the parent account phone reference, with neutral responses and rate limits. An invitation does not create a Child → Specialist assignment; the Parent separately assigns a specific child.
- Relevant `Legal Drafts.md` rules are MVP product requirements pending final legal confirmation, including complete deletion of parent and child personal data on parent account deletion, single-child deletion, deletion of chat and reported evidence with the child or account, and Parent Data Copy availability for a specific Child even while consent is withdrawn without requiring re-consent. Normal Support handling does not access, inspect, prepare, or expose withdrawn Child data; the authorized Admin-controlled Data Copy workflow prepares and releases only data the Parent is entitled to receive. Operational backup and restore are not part of the MVP; backup and restore are post-MVP and TBD and do not affect MVP implementation design. Legal drafts remain non-final until counsel approves. Any legal time limit on holding unprocessed data after consent withdrawal is pending legal confirmation.
- Provider spend records and generation operational logs are admin-only PostgreSQL records with no child identifiers or personal data, never exported to another logging platform, and auto-deleted after 90 days. General structured application logs and metrics follow a separate retention rule with no child personal data.

### 2.3 Non-goals

Flutter app, payments, subscription billing or renewal, Specialist-edited plans, exports, multi-clinic features, adult content, keyboard shortcuts, diagnosis, treatment, medical-record integration, video or voice calls, public content marketplace, social network, ads, cross-site tracking, offline account deletion without server confirmation.

## 3. Architecture principles

Proposed guidance only; no new requirements.

| Principle | Application |
|---|---|
| Privacy by design | Collect only what a feature needs. Keep sensitive data out of prompts, logs, notices, analytics. Device-only data stays on device. |
| Child safety first | No ads, sharing, audio retention, red marks, star removal, or child comparison. Model output is untrusted and validated before display. |
| Local-first practice | Practice works offline. Device owns outbox; server owns durable account and progress after sync. |
| Graceful degradation | Every AI or network dependency has a non-AI fallback. Child sees no infrastructure error in practice. |
| Least privilege and relationships | Access is role plus relationship: parent to child, active Parent-created Child → Specialist assignment plus active consent, allowlisted admin. Revocation or consent withdrawal applies on the next request. |
| Modular monolith, isolated AI | One Node.js deployable with strict modules. AI and speech run in FastAPI for isolation, security, provider controls. |
| Configuration over hardcoding | Limits, pricing, routing, flags are config. Privileged changes use versioned configuration. |
| Observable and operable | Structured logs, metrics, and operational records without personal data. Normal logs are not a user-access audit trail. |
| Cost-aware AI | Generation is prefetched, quota-limited, deduplicated, cached, spend-capped. Backup content is seeded ahead. |

## 4. System context

### 4.1 Context diagram

```mermaid
flowchart LR
    Child["Child (7 to 12)"] --> Web["Hijaa Web App"]
    Parent["Parent / Guardian"] --> Web
    Specialist["Reviewed Specialist (read only)"] --> Web
    Admin["Hijaa Admin"] --> Web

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
| Google Identity | Sign-in Confirmed; PKCE Accepted | Sign-in for parents, Specialists, admins | Auth request; gets verified email, subject, name. PKCE auth code, backend token exchange, admin allowlist Confirmed |
| Claude Haiku 5.5 | Model Confirmed; adapter Proposed | Primary generation | Sends level, skill, exercise type, difficulty, language, random request ID; gets question, options, answer key. Server-side key, 8-second timeout Confirmed, validation before use |
| GPT-6 Luna | Model Confirmed; adapter Proposed | Fallback generation | Same minimized payload and response. Same validation, separate server key, circuit breaker Proposed |
| Speech provider or engine | Open / TBD; no retention Confirmed | Speech measurement | Sends short audio stream and exercise reference, no child identity; gets result or failure. TLS, memory-only processing (FR-36), `not_measured` Confirmed |
| Firebase Cloud Messaging | Accepted; no email provider | Web push | Plain notice text and token; delivery response. Consent-gated, no child data, in-platform copy authoritative Confirmed |
| Oracle Cloud Infrastructure | Accepted; Riyadh | Hosting, storage, secrets, monitoring | App traffic and logs; managed service endpoints. Private network, restricted egress, secret manager, encryption Confirmed |

No email provider and no automated email: in-platform notices and web push are the only channels. A published contact address is monitored by the team for legal and privacy correspondence and is not a system integration. A child has no separate Google account and uses a profile under the signed-in parent. Parent areas need a PIN; child experience runs in a restricted child context.

## 5. Container architecture

### 5.1 Container diagram

```mermaid
flowchart TB
    subgraph Device["User Device (Chrome, Edge, Safari)"]
        UI["React SPA / PWA<br/>Child, Parent, Specialist, Admin"]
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
        API -->|"private network, service auth"| AI
    end

    subgraph Data["Data Tier (private)"]
        PG[("PostgreSQL<br/>system of record, job queue, limits, cache")]
        Obj[("Private Object Storage<br/>Specialist credential documents")]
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
| Nginx | TLS Confirmed; single-server Nginx reverse proxy Accepted | TLS termination, static asset serving, and reverse proxy to the local Node API only. FastAPI and the worker are not reachable through Nginx. Single instance | Restart Nginx after API is healthy |
| Backend API | Node.js Confirmed; modular monolith Accepted; TypeScript and REST Proposed | Auth, consent, profiles, Specialist assignments and chat, assessment, practice, sync, admin, notices, config. Direct private caller of FastAPI for generation and speech. Stateless; state in PostgreSQL; single server | Process restart; clients retry with idempotency keys Proposed |
| Background worker | Accepted; Node.js shared modules | Reminders, summaries, invitation expiry, notices, spend alerts, projection rebuilds, materialized view refresh, retention. PostgreSQL jobs, worker loop on the single server. Not in the AI generation path and does not call FastAPI or AI providers | Jobs retry; delays do not block practice |
| AI and speech service | FastAPI Confirmed; stateless service and speech Accepted; validators Proposed | Generation adapter, validation, provider fallback, speech measurement, memory-only audio. Called over the private network by the Node API only. Stateless, no audio storage; bounded by provider quotas Proposed | API uses approved bank then fixed backup; speech returns `not_measured` |
| PostgreSQL | Confirmed; HA standby and PITR deferred post-MVP | Core data, question bank, Specialist workflows, assignments, chat, AI token usage aggregates, job queue, rate limits, and short-lived cache table. Single primary in the MVP; vertical scaling and partitioning when needed. No operational backup or restore system in the MVP | Local practice continues during outage; no restore procedure in MVP; backup and restore are post-MVP TBD |
| Object storage | Encrypted Confirmed; private bucket Accepted; OCI Riyadh | Private encrypted OCI bucket for Specialist credential documents and review evidence. Durable, versioned Proposed, managed | Specialist admission blocked while unavailable |

PostgreSQL is the only data store in the MVP. PostgreSQL tables and row locks cover the job queue and rate limits, and a short-lived cache table with expiry in PostgreSQL covers hot reads and config flags. Valkey is deferred; no separate cache service runs in the MVP. No audit-log table or store exists. System-level aggregated AI token usage statistics are stored in PostgreSQL by model and optional day or month; they contain input tokens, output tokens, and requests only, with no user, child, account, or content identifiers.

## 6. Backend module boundaries

Node.js modular monolith with module schema ownership is Accepted. Node.js and PostgreSQL are Confirmed. Detailed modules, interfaces, schemas: `System Design.md` section 6.

One Node.js deployable has strict module ownership. Each module owns its schema and exposes an internal service interface. Every schema and table has exactly one owning module. Modules never write another module's tables. Cross-module reads use published queries or events; cross-module operations use the owning module's service interface. Simple transactions now; service extraction later if scale needs it. Detailed ownership map: `System Design.md` section 10.2.

| Module group | Responsibility |
|---|---|
| Identity and Access | Sign-in, sessions, PIN, roles, authorization boundaries |
| Consent and Family | Parent accounts, child profiles, consent, deletion |
| Assessment and Learning | Questionnaire, initial assessment, curriculum, practice, progress |
| Content and AI Gateway | Question bank, generation orchestration, validation, spend controls, child-specific attempt logs |
| Specialist, Care, Invitations, and Messaging | Specialist profile, configuration, access scope, and Parent-created Child → Specialist assignments owned by `specialist`; existing care-domain directory records owned by `care` and never Specialist profiles or assignments; invitations, assignment-scoped chat, ratings, safety |
| Notifications and Admin | Reminders, summaries, admin operations, data copy requests, config |

## 7. AI generation boundary

SRS confirms model order, automated checks, one retry then fallback model, 8-second attempt timeout, 10-second wait budget, prefetch, approved bank then fixed backup, permanent bank, admin review, quotas, spend cap, kill switch. Detailed flow, DTO, validation, states, cost controls: `System Design.md` section 7.

FastAPI is the only component calling model providers. The Node API is the only component calling FastAPI for AI generation, using direct private network calls; the Worker is not an AI generation path and no generation queue exists in the MVP. Prefetch is a direct Node API to FastAPI request/response call made while the child answers, not a background job. Node API owns prefetch, quota checks, child wait budget, and fallback ladder. Requests carry pedagogical fields only, no child identity. Every candidate passes automated checks before display. If generation is unavailable, slow, or stopped, practice uses approved bank, then fixed backup.

| Constraint | Boundary |
|---|---|
| Models | Claude Haiku 5.5 primary, GPT-6 Luna fallback |
| Timeouts | 8 seconds per model attempt, at most 10 seconds before backup |
| Limits | 60 generated questions per child per day; 15 USD per provider per month |
| Spend controls | Alerts at 50% and 80%, stop at 100%, admin kill switch |
| Privacy | No child identifiers, answers, audio, chat, or contact data in provider requests |

## 8. Speech boundary

Speech exercises, no audio storage, `not_measured` fallback, and human testing before an accuracy target are Confirmed. Detailed design: `System Design.md` section 8.

Microphone only for speech exercises. Audio streams to FastAPI, processes in memory, and is never written to disk, object storage, queues, logs, traces, or database. The Node API's Speech Gateway module owns and stores speech results only: measurement result, `not_measured`, timing metadata, and exercise reference. Speech Gateway never writes learning or practice data. If speech cannot be measured, the exercise advances and is never marked wrong. Engine, audio caps, and accuracy thresholds stay Open until human tests with known samples.

## 9. Local-first client boundary

FR-52 confirms answers and progress save on device and sync when internet returns. PWA, service worker, IndexedDB, outbox, sync, conflict rules are Accepted. Detailed design: `System Design.md` section 9.

Web app is a PWA with IndexedDB and a durable outbox. Answers and progress write locally first, then sync in idempotent batches when online. Server-derived aggregates are authoritative after sync. Stars never decrease. Account or child deletion needs online confirmation on the server first; active sessions for the affected parent account are invalidated; online clients clear affected local data; an offline device cannot be wiped remotely while offline and purges affected local data on next open or reconnect before showing cached child data, including praise audio and pending outbox events, and never uploads old outbox events after deletion. No device inventory is required. Unsynced progress is lost if local storage is cleared before sync.

## 10. Data architecture

PostgreSQL is the main database and private object storage holds Specialist credential documents. There is no audit-log subsystem. ER model, schemas, retention, analytics: `System Design.md` section 10.

| Data domain | Boundary |
|---|---|
| Identity and family | Accounts, sessions, consent, child profiles, deletion requests |
| Learning and practice | Assessment, learning and practice events, progress |
| Speech | Speech results owned by Speech Gateway (`speech`); no audio |
| Content | Generated questions, approved bank, validations, provider operational logs |
| Specialist, care, and messaging | Specialist profiles, configuration, access scope, and Parent-created Child → Specialist assignments owned by `specialist`; existing care-domain directory records owned by `care` and never Specialist profiles or assignments; credential documents, invitations, scoped chat, reports, ratings |
| Configuration and operations | Versioned configuration, aggregated AI token usage statistics |

Deleting a parent account deletes all parent and child personal and application data from active systems: parent account and profile, child profiles, consent, questionnaire and background answers, assessment attempts and history, learning and practice events, progress, skill and exercise performance, speech results, notifications, summaries, Child → Specialist assignments, pending invitations, chat messages, reports and reported evidence, uploaded files belonging to the parent or child, and data copies, including pending Data Copy requests and prepared or released in-platform copies. No Data Copy containing deleted parent or child data is released after deletion. Deleting one child independently deletes the same categories scoped only to that child, including any pending Data Copy request and prepared or released in-platform copy for that child, and no Data Copy containing deleted child data is released after deletion; the parent account and other children remain active. Child-specific generated question attempt logs are deleted with the child or account; no anonymized attempt records are retained. Generated questions, grouped question statistics without child identifiers, and Specialist credential documents and review records remain permanent; Specialist credential documents are admin-only. Specialist access requires both an active Parent-created Child → Specialist assignment and active consent; there is no all-children or global Specialist scope. Consent withdrawal does not delete data or end the assignment: the assignment remains stored but inactive for access, child data stays unprocessed on the same profile, and the child is inaccessible to the Specialist and Support. When consent is restored, the same child profile resumes and the existing assignment remains valid for Specialist access; a new invitation or assignment is not required solely because consent was withdrawn. Support cannot access child data while consent is withdrawn. Parent revoke ends the assignment and access immediately; child deletion or parent account deletion deletes the affected assignments; Specialist self-deletion ends that Specialist's access and assignments immediately. Support may continue general account and product assistance without exposing withdrawn child data. A Parent may still request a Data Copy for a specific Child while that Child's consent is withdrawn without re-consenting. The copy is prepared through the authorized Admin-controlled Data Copy workflow, limited to data the Parent is entitled to receive, and released inside the platform after re-authentication with no email. Requesting or receiving a Data Copy does not resume processing or Specialist access. Normal Support handling cannot access, inspect, prepare, or expose withdrawn Child data and may explain the Data Copy process only at a general level. If the Child is re-consented before release, the pending request remains valid without a new request. If the Child is deleted before release, the pending request and prepared copy are deleted and no Data Copy containing deleted Child data is released. Chats require an active Parent-created assignment and active consent for new messages, and are scoped to the Parent associated with the assigned Child. A Specialist cannot open or access chats with unrelated Parents or unrelated parent conversations/private data. When consent is withdrawn (the assignment remains stored but inactive for access), the Parent revokes an assignment, or Specialist self-deletion occurs, chats close to the Specialist and stay readable to the parent while the parent account exists; chats are deleted only when the parent deletes the child or account. System-level aggregated AI token usage statistics by model (input tokens, output tokens, requests, optionally by day or month) remain after child or account deletion only as non-identifying data, with no user, child, account, content, or other identifier. Provider spend records and generation operational logs are admin-only, hold no child IDs or personal data, are never exported to another logging platform, and are auto-deleted after 90 days. General structured application logs and metrics follow a separate retention rule from these operational logs and are not a user-access audit trail. No child audio is stored. No operational backup or restore system is part of the MVP; backup and restore are post-MVP and TBD and do not affect MVP design. Deletion is authoritative on the server first; active sessions for the affected parent account are invalidated; every online client clears affected local data; an offline device cannot be remotely wiped while offline and purges affected local data on next open or reconnect before showing cached child data, including locally stored praise audio and pending outbox events, and does not upload old outbox events after deletion.

## 11. Security and privacy architecture

Confirmed: Google-only sign-in, 30-day session, parent PIN with 15-minute temporary lockout after 5 consecutive wrong tries and progressive backoff, encryption in transit and at rest, admin-only production database access, permanent Specialist credential documents, private object storage, minimal generation requests, no child audio retention, read-only Specialist access to the defined child educational and assessment data only for Parent-assigned children with active consent, Support denial while consent is withdrawn, Parent Data Copy availability for a specific Child even while consent is withdrawn without requiring re-consent and without granting Support access, plain notifications with no child data, complete deletion of parent and child personal data on single-child deletion or parent account deletion, and non-identifiable aggregated AI token usage retention.

Accepted: OIDC PKCE, HttpOnly Secure SameSite session cookie, Argon2id PIN hash, parent elevation expiring after 15 minutes of inactivity, temporary 15-minute PIN lockout after 5 consecutive failed attempts with progressive backoff, PIN recovery through full parent account re-authentication, step-up re-auth, durable lockout, private subnets, restricted egress, secret manager, admin allowlist, Specialist admission and role checks, Parent-created assignment and active consent checks. Production DB access is simple: authorized admins only, strong credentials stored securely, restricted, no regular user or developer direct access, no break-glass or JIT. Logging pipeline, field-level encryption, and browser header details remain Proposed. Normal application, security, error, and operational logs are not a user-access audit trail. Details: `System Design.md` section 11.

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
        Obj[("Specialist Credential Documents")]
    end

    Browser -->|"TLS 1.2+"| Proxy
    Proxy --> API
    API -->|"Private network, service auth"| AI
    API --> PG
    API --> Obj
    AI -->|"TLS, minimized payload"| Providers
```

Trust rules:

- Browser is untrusted. Authorization, scoring, consent, quota, validation happen on server.
- External providers are untrusted processors. Their output is validated as untrusted input.
- AI service has no access to PostgreSQL, child profiles, chat, Specialist credential documents, or object storage.
- Database and object storage endpoints are private, reachable only from application tier.
- Authorized admins only access production database. Credentials are stored securely. Access is restricted. Regular users and developers have no direct database access. No break-glass or JIT system in MVP.

## 12. Reliability and resilience

Practice continuity, fallback, spend stop, speech `not_measured`, and offline sync are Confirmed or required. Operational backup and restore are not part of the MVP; backup and restore are post-MVP and TBD and do not affect MVP implementation design. HA standby and PITR are deferred post-MVP. Detailed failure design: `System Design.md` section 12.

If AI providers, AI service, or network fail, children continue with approved bank then fixed backup. Offline answers queue locally and sync later. PostgreSQL is a single primary in the MVP with no operational backup or restore system; a database failure is an outage until resolved. Account or child deletion needs online confirmation on the server first.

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

API stays stateless. Prefetched generation uses direct Node API to FastAPI calls and is not a Worker job or queue. Grouped admin reports are served from PostgreSQL materialized views refreshed on schedule by the worker or on demand.

## 14. Observability and operations

MVP uses structured logs and basic metrics. Full OpenTelemetry is deferred. Detailed telemetry and dashboards: `System Design.md` section 14. Runbooks: `Runbooks.md`.

General structured application logs and metrics have a separate retention rule from the Decision 21 provider operational logs below and contain no child personal data. Provider spend records and generation operational logs are stored in PostgreSQL only, admin-only, no child identifiers or personal data. Only operational fields; never exported to another analytics or logging platform. The 90-day scheduled deletion applies only to these admin-only operational records; they are auto-deleted by a scheduled PostgreSQL job after 90 days, while child-specific attempt logs are deleted with the child or parent account and general application logs and metrics follow separate rules. Normal application, security, error, and operational logs are not a user-access audit trail. System-level aggregated AI token usage filters contain no identifiers and are not user-level analytics.

## 15. Deployment and delivery architecture

Hosting is OCI in Riyadh. Web push uses Firebase. No email provider and no automated email; a published contact address is a monitored mailbox only. Single server with Nginx for TLS termination, static assets, and reverse proxy to the local Node API only is the ingress baseline. The Node API calls FastAPI on the private network with service authentication. FastAPI and the worker have no public route and no published ports. PostgreSQL short-lived cache table covers cache needs; Valkey is deferred. Restricted network and egress, secret manager: Accepted. Object storage for Specialist credential documents: Accepted. Worker: Accepted. No audit-log subsystem is part of the MVP. No operational backup or restore system is part of the MVP; backup and restore are post-MVP and TBD. Deferred post-MVP: HA standby, PITR, backup and restore, Valkey cache, full OpenTelemetry, SBOM, image signing, automated rollback. Release uses lightweight CI and restart-based deploy with manual rollback. No RPO or RTO applies to the MVP.

### 15.1 Environment topology

| Environment | Purpose | Data | Provider keys | Access |
|---|---|---|---|---|
| Development | Feature work and unit tests | Synthetic only | Separate dev keys, low caps | Engineering |
| Staging | Integration, E2E, performance, privacy checks | Synthetic only | Separate staging keys, low caps | Engineering and QA |
| Production | Live MVP | Real family data, least privilege | Separate production keys in secret manager | Authorized admins only for production database; restricted engineering operations without direct database access; on-call |

No production child data in development or staging. Test fixtures use synthetic names and synthetic audio or no audio. Detailed OCI topology and pipeline: `System Design.md` section 15.

## 16. Configuration

Configuration key names and admin configuration UI are Accepted. Values are not hardcoded in client or backend. Detailed catalog: `System Design.md` section 16.

Configuration covers pricing, family limits, auth, assessment, learning, practice, AI limits and routing, Specialist invitations, chat and rating limits, active day, and analytics cohort threshold. Changes are validated and applied through admin UI or versioned configuration.

## 17. Architecture decisions

Accepted: ADR-001, 002, 003, 004, 009, 010, 013, modified 012. Proposed: ADR-005, 006, 007, 008. Requirement-derived rules stay requirements even if a proposed ADR is rejected.

| ADR | Decision | Status | Why and consequence |
|---|---|---|---|
| ADR-001 | Node.js modular monolith with strict schema and module ownership | Accepted | Fits team size and transactions; allows later extraction. Enforce boundaries. |
| ADR-002 | Stateless FastAPI for AI and speech | Accepted | Fits Python AI, limits child data exposure, isolates speech and AI concerns, allows kill switch. Adds internal hop. |
| ADR-003 | PostgreSQL for core data, job queue, rate limits, and short-lived cache table | Accepted | Single data store for the MVP with durable consistency. Valkey is deferred until measurements show PostgreSQL cache contention. |
| ADR-004 | Local-first PWA: service worker, IndexedDB, append-only outbox, batch sync | Accepted | Offline practice and idempotent sync. Adds client sync complexity and schema versioning. Deletion invalidates sessions, clears online clients, and purges cached data on next open or reconnect when offline. |
| ADR-005 | Speech audio memory-only | Proposed | Strong privacy; meets FR-36. No replay for QA; use synthetic samples. |
| ADR-006 | Dual-provider generation with validation and bank/backup ladder | Proposed | Meets fallback, wait bound, continuity. More provider and validator upkeep. |
| ADR-007 | Permanent question bank; child-specific attempt logs deleted with the child or parent account; grouped question statistics without child identifiers | Proposed | Reconciles permanent bank with complete child or account deletion and grouped admin view. Rejected questions are never shown. |
| ADR-008 | Specialist access requires active Parent-created Child → Specialist assignment and active consent, read-only, immediate block on revoke or withdrawal | Proposed | Enforces consent, parent ownership, and least privilege. Check assignment, consent, and admission on every query. |
| ADR-009 | Pricing, limits, routing, kill switches in versioned config and admin UI | Accepted | Free-period display and launch changes without code. Needs validation and cache invalidation. |
| ADR-010 | OCI Riyadh, private subnets, restricted egress, secret manager | Accepted | Confirmed security baseline. Legal wording still needs counsel. |
| ADR-012 | Admins see child progress for support only while consent is active; withdrawn-consent child data is inaccessible to normal Support handling, which cannot access, inspect, prepare, or expose it. A Parent may still request a Data Copy for a specific Child while consent is withdrawn without re-consenting; the authorized Admin-controlled Data Copy workflow prepares and releases only data the Parent is entitled to receive, inside the platform after re-authentication with no email. Specialists have read-only access to the defined child educational and assessment data only for Parent-assigned children with active consent; there is no selected-or-all-children scope. Admins do not see specialist-parent chat; Specialists may communicate only with the parent associated with an assigned child through assignment-scoped chat. Cohort threshold only for anonymized or aggregated analytics where individuals cannot otherwise be identified | Accepted with modification | Protects anonymized analysis and withdrawn-consent child data without blocking authorized active-consent support, Parent Data Copy for the Parent's own Child, or parent-assigned Specialist review. Child views are read only and exclude unrelated parent contact details, edit, export, and withdrawn-consent child data from normal Support handling. |
| ADR-013 | PostgreSQL materialized views for grouped admin metrics, refreshed on schedule by the worker or on demand | Accepted | Keeps admin reporting off the practice path as volume grows. Adds refresh scheduling and freshness visible in reports. |

## 18. Requirement traceability

Links Confirmed requirements and accepted decisions to components. Sections refer to this document for boundaries and `System Design.md` for implementation. Proposed or Open components are drafts.

| Group | Main components | Sections | Verify |
|---|---|---|---|
| FR-01 to FR-06 Accounts | Identity and Access, Consent and Family, Specialist | 6, 10.3, 11.2, 11.3 | Google flow, 30-day expiry, PIN elevation and lockout, PIN recovery, 5-child limit, consent gate, single-child deletion with parent and other children unaffected, complete deletion of parent and child personal and application data on account deletion, assignment and chat deletion with child/account, child attempt log deletion, non-identifiable AI token usage retained, Specialist credential documents and grouped question statistics retained |
| FR-07 to FR-11 Assessment | Assessment, Learning and Practice | 6, 9.2, 10 | Questionnaire gate, plain total to the parent, individual answers to the Specialist labelled as parent answers for assigned children with active consent, optional B3 to B8 hidden from Specialist, fixed tasks, per-item resume |
| FR-12 to FR-25 Generation and bank | Question Bank and AI Gateway, FastAPI AI, Admin | 7, 10, 11.5, 16 | Minimized DTO, model order, validation, retries, prefetch, 10-second budget, bank states, rejected questions never shown, separated attempt and operational logs, 90-day operational log deletion, rate flags, admin filters, no session repeat |
| FR-26 to FR-34 Curriculum and practice | Learning and Practice, Notifications | 6, 9, 10, 16 | Levels 0 to 6, no daily cap, hint ladder, stars never decrease, reading tools, active minutes, 30-minute notice, 14-day summary, reminder, device-only praise |
| FR-35 to FR-38 Speech | Speech Gateway, FastAPI speech | 8, 11.5 | No audio stored, not-measured outcome, human calibration before target |
| FR-39 to FR-47 Specialist assignment, chat, ratings | Specialist, Invitations, Messaging and Safety, Ratings | 6, 10, 11.2, 11.3, 11.7 | Admission review, directory search and city filter, Parent-only assignment of a specific child to a specific Specialist, no Admin/Specialist assignment or global scope, active assignment plus active consent access, read-only fields, invitation limits and expiry without creating assignments, scoped parent chat, anonymous ratings, report, block |
| FR-48 to FR-51, FR-56 Admin and metrics | Admin, Configuration, Analytics | 6, 7.6, 10.4, 16 | Specialist decisions, report moderation, Admin support progress views only with active consent and denied for withdrawn-consent children, Specialist read-only views only for Parent-assigned children with active consent, no Admin access to Specialist–parent chat, no parent contact details, kill switch, grouped measures from materialized views, 04:00 Cairo active day, no child names in grouped measures, cohort threshold only for anonymized or aggregated analytics |
| FR-52 Sync | Local store, Learning and Practice | 9 | Offline answers, outbox retry, idempotent batch sync, conflict rules |
| FR-53 to FR-54 Notifications | Notifications, worker, Firebase push | 5, 6, 11.7 | Consent, in-platform copy, plain notice without child data |
| FR-55 Pricing and no payment | Configuration, Web app | 2.1, 16 | Struck-through prices, FREE and مجاني لفترة محدودة, config change, no card or renewal |
| FR-57 to FR-59 Specialist, deletion, data copy | Specialist, Identity and Access, Consent and Family, Admin | 6, 10.3, 11.3 | Read-only scope limited to Parent-assigned children with active consent, no Admin/Specialist assignment or all-children scope, scoped chat only with parent of assigned child, unrelated parent data denied, edit/delete denied, Specialist self-deletion ends access and assignments immediately, child data untouched, Parent Data Copy for a specific Child available with active or withdrawn consent without re-consent, limited to Parent-entitled data, authorized Admin-controlled preparation and release in-platform after re-authentication with no email, normal Support handling denied access/inspection/preparation/exposure of withdrawn Child data, re-consent before release keeps request valid without a new request, Child deletion before release deletes pending request/prepared copy and no copy containing deleted Child data is released |
| FR-60 Consent withdrawal | Consent and Family, Specialist, Invitations, Admin | 6, 10.3, 11.2 | Re-authenticated withdrawal, practice stop, no new processing, pending invitation cancellation, child inaccessible to Specialist and Support, Child → Specialist assignment retained stored but inactive, deletion remains available, withdrawal does not delete data or end assignment, data stays unprocessed on the same profile, single-child deletion available, Parent can request/receive Data Copy without re-consent and without resuming processing or Specialist access, normal Support handling denied withdrawn Child data and may only explain Data Copy generally, re-consent resumes same profile and existing assignment access without a new invitation or assignment, Data Copy deletion edge respected |
| FR-61 Deletion on devices | Web app, Identity and Access, Consent and Family | 9, 10, 11.2 | Server deletion first, active parent sessions invalidated, online clients clear affected data, offline devices cannot be remotely wiped while offline, next open or reconnect validates state and clears local data, praise audio, and outbox events without uploading old events |
| SRS 6 non-functional | All containers, observability, deployment | 7, 12, 13, 14, 15 | API p95, generation timeout and wait, daily limit, spend alerts and stop, encryption, admin-only access, fixed-backup fallback |

## 19. Decisions, risks, and open items

### 19.1 Accepted decisions

| Decision | Status | Rule |
|---|---|---|
| Decision 21: Operational logs | Accepted | Provider spend records and generation operational logs are PostgreSQL-only, admin-only, with no child identifiers or personal data, operational fields only, never exported to another logging platform, and auto-deleted after 90 days. General structured application logs and metrics follow a separate retention rule. |
| Decision 23: Data store and cache | Accepted | PostgreSQL is the only data store in the MVP: tables and row locks cover the job queue and rate limits, and a short-lived cache table with expiry in PostgreSQL covers hot reads and config flags. Valkey is deferred. |
| Child-specific attempt logs (FR-06, FR-20, FR-21) | Accepted | Child answers and results per generated question are stored in a child-specific attempt log, separate from the 90-day operational log. On single-child deletion the affected log is deleted completely; on parent account deletion all related logs are deleted completely. Permanent bank questions and grouped question statistics without child identifiers are retained. |
| PIN elevation, lockout, and recovery (FR-03) | Accepted | Elevation lasts 15 minutes of inactivity before re-prompting for the PIN. PIN entry locks for 15 minutes after 5 consecutive failed attempts, with progressive backoff on repeated lockouts. PIN reset requires full parent account re-authentication through fresh Google sign-in. |
| Admin metric snapshots | Accepted | PostgreSQL materialized views, refreshed on schedule by the worker or on demand, serve grouped admin reports without query degradation at higher volumes. |
| Specialist read-only access (FR-57) | Accepted | Specialist is the single external reviewer role and signs in with Google after admission review. A Specialist reads only the defined child educational and assessment data for children currently assigned to that Specialist by their Parent and with active consent: educational profile, assessment results, individual questionnaire answers labelled as parent answers, assessment history, learning progress, skill and exercise performance, and educational analytics. Background answers B3 to B8 stay hidden. There is no all-children or Admin-created access scope. The Specialist cannot access unassigned or withdrawn-consent children, edit or delete child data, or access parent authentication/security data, financial data, or unrelated parent private data. The Specialist cannot open or access chats with unrelated Parents or unrelated parent conversations. Assignment-scoped chat with the Parent associated with an assigned child is governed by FR-45. |
| Specialist account deletion (FR-58) | Accepted | A Specialist deletes their own account after fresh Google re-authentication. Account, sessions, profile, received ratings, and pending invitations are deleted. Access and assignments for that Specialist end immediately. Chats close and stay readable to the parent while the parent account exists. Affected parents are notified in the platform. Specialist credential documents and review records are retained admin only. Child educational data is untouched. Deletion is immediate with no grace period. |
| Parent data copy (FR-59) | Accepted | An authorized Parent requests a Data Copy for one specific Child from settings after re-authentication. The request is available even while that Child's consent is withdrawn, and re-consent is not required before requesting or receiving the copy. The copy contains only data the Parent is entitled to receive under the existing Data Copy policy and does not expand Parent access to Specialist-only or unrelated data. The copy is prepared through the authorized Admin-controlled Data Copy workflow and released inside the platform after parent re-authentication; no email is sent. Normal Support handling does not access, inspect, prepare, or expose withdrawn Child data and may explain the Data Copy process only generally. Requesting or receiving a Data Copy does not resume child-data processing or Specialist access. If the Child is re-consented before release, the pending request remains valid without a new request. If the Child is deleted before release, the pending request and prepared copy are deleted and no Data Copy containing deleted Child data is released. The prepared copy is deleted after release is acknowledged. |
| Single-child deletion (FR-06) | Accepted | A parent can delete one child independently. Only that child's personal and application data is deleted: profile, consent, questionnaire and background answers, assessments, practice data, progress, skill and exercise performance, speech results, Child → Specialist assignments, invitations, chats related to that child, reports and evidence related to that child, uploaded files and copies, including any pending Data Copy request and prepared or released in-platform copy, notifications, summaries, and child attempt logs. The parent account and other children remain active and unaffected. No Data Copy containing deleted Child data is released after deletion. Only non-identifiable grouped question statistics, permanent question bank items, Specialist credential documents, Specialist review records, and aggregated AI token usage remain. |
| Complete parent account deletion (FR-06) | Accepted | Deleting a parent account deletes all parent and child personal and application data from active systems: parent account and profile, child profiles, consent, questionnaire and background answers, assessments, practice data, progress, skill and exercise performance, speech results, notifications, summaries, Child → Specialist assignments, pending invitations, chat messages, reports and reported evidence, uploaded files belonging to the parent or child, and data copies, including pending Data Copy requests and prepared or released in-platform copies. No Data Copy containing deleted parent or Child data is released after deletion. Child-specific attempt logs are deleted. Only non-identifiable grouped question statistics, permanent question bank items, Specialist credential documents, Specialist review records, and aggregated AI token usage remain. No operational backup or restore system is part of the MVP. |
| Deletion on devices (FR-61) | Accepted | The server performs authoritative deletion first and invalidates active sessions for the affected parent account. Every client or device that is online and receives the deletion or session invalidation clears affected local data. An offline device cannot be remotely wiped while offline; when it next opens or reconnects, it validates state before showing cached child data, detects the deletion, clears affected IndexedDB and local data, clears locally stored praise audio for the affected child or account, and deletes pending outbox events for the deleted child or account. Old outbox events are never uploaded after deletion, and deleted data cannot become usable again from stale local data. No device inventory is required. |
| AI token usage statistics (FR-06, SRS 5) | Accepted | System-level aggregated usage by AI model: total input tokens, total output tokens, and total requests, optionally by day or month. No user, child, parent, email, name, nickname, account ID, request content, questionnaire answers, chat content, prompts containing personal data, child data, or any identifier that can reconnect the statistics to a deleted user. Not user-level analytics. |
| Consent withdrawal (FR-60) | Accepted; legal time limit on holding unprocessed data pending final legal confirmation | A parent withdraws consent for one child from settings after re-authentication. Practice stops immediately, no new processing takes place, pending invitations cancel, and the child becomes inaccessible to the Specialist and normal Support handling. Existing assignments remain stored but inactive for access; withdrawal does not end or delete them. Deletion remains available to the parent and is separate from Data Copy. Support may continue general account and product assistance without exposing withdrawn child data. Support cannot access, inspect, prepare, or expose withdrawn child data during normal Support handling and may explain the Data Copy process only at a general level. The Parent may still request and receive a Data Copy for that specific Child while consent is withdrawn without re-consenting; the authorized Admin-controlled Data Copy workflow prepares and releases it inside the platform after re-authentication, limited to Parent-entitled data, with no email. Requesting or receiving a Data Copy does not resume processing or Specialist access. Withdrawal does not delete data by itself; child data remains stored and unprocessed on the same profile until the parent deletes that child or gives consent again. If the parent chooses deletion, the applicable child data is deleted under single-child deletion in FR-06, including any pending Data Copy request and prepared copy, and no Data Copy containing deleted Child data is released. When consent is restored, the same child profile resumes and the existing assignment remains valid, allowing Specialist access to resume without a new invitation or assignment solely because consent was withdrawn; if a Data Copy request is pending, it remains valid without a new request. |

### 19.2 Risks

| Risk or open decision | Impact | Mitigation and owner |
|---|---|---|
| Legal drafts non-final | Notice and store text may change | Keep configurable; counsel before launch; Product and Legal |
| Speech target before human tests | Mislabel children | Threshold in config; test known child samples; Product and QA |
| Phones not verified | Wrong or spoofed number may expose invitation or reach wrong account | Exact match, neutral reply, 10 per day, 14-day expiry, rate limits, reporting, monitoring; Security and Product accept risk |
| Push support varies, especially installed iOS | Parents miss notices | Always save in-platform copy; test supported browsers; Notifications |
| Offline devices after deletion | Local child data and praise audio remain on a device that is offline during deletion | Require online confirmation on server; invalidate sessions; cell/online clients clear; offline device cannot be wiped remotely and validates and purges on next open or reconnect before showing cached child data; no old outbox upload; state this limitation in UX; UX and Engineering |
| Admin DB access and child or Specialist views | Insider risk, broader exposure | Authorized admins only, secure credentials, restricted, no user or developer DB access, no break-glass or JIT; Specialist admission and role checks; read-only views limited to Parent-assigned children with active consent; no all-children scope; Support child-progress views only with active consent and denied for withdrawn-consent children; no Admin access to Specialist–parent chat or parent contact details; no edit or export from Specialist views; no cohort hiding; Security and Product |
| Holding unprocessed data after consent withdrawal | Child data held after consent is withdrawn | Counsel review of any legal time limit; processing stops, Specialist and Support access blocked, assignment retained stored but inactive, deletion remains available; Product and Legal |
| Arabic RTL and low-end devices | Usability gaps | RTL and accessibility checks, low-end device tests; QA and Design |
| Child data in logs, prompts, or operational logs | Privacy or retention breach | Allowlist DTO, log and trace redaction, admin-only PostgreSQL operational logs with no child data, auto-deleted after 90 days, CI scans; Security and Engineering |
| No availability SLA, single-server ingress, and deferred DB resilience | Partners expect commitment; restart interrupts access, slower recovery | State MVP status; keep continuity and fallback; stay within 50 users; monitor; accept single-primary outage risk; revisit deferred resilience with evidence; Product and Engineering |

### 19.3 Open items before Version 1.0

- Speech engine, audio caps, and accuracy thresholds, pending human testing with known samples. Product and QA.
- API contract and OpenAPI specification. Engineering.
- Legal time limit on holding unprocessed child data after consent withdrawal, pending counsel. Product and Legal.
- Final legal wording approval with counsel, plus review of Proposed ADRs 005, 006, 007, 008. Product, Legal, and Engineering.

Version 1.0 is the approved baseline after these items close.

### 19.4 Deferred (not open)

- HA standby and PITR.
- Operational backup and restore system, including backup retention policy. Post-MVP TBD; not part of the MVP and not an open MVP release item.
- Valkey short-lived cache.
- Full OpenTelemetry.
- SBOM, image signing, and automated rollback.

## 20. Future evolution

- **Cache:** add Valkey when measurements show PostgreSQL short-lived cache contention. No separate cache service is in the MVP.
- **Flutter app:** reuse versioned REST API, offline event contract, Google identity. Device-only praise and sync model apply.
- **Payments:** add billing module and provider behind disabled flag. Pricing config is already separate.
- **Specialist plans, exports, multi-clinic:** need write-scoped permissions, consent, data minimization, tenant IDs, stronger isolation. Not in MVP.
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
| Child → Specialist assignment | Parent-created, child-specific relationship assigning one child to one admitted Specialist. It is the only route to Specialist access, combined with active consent. It is not an all-children scope and is not created by Admin or Specialist. Withdrawal retains it stored but inactive; re-consent can reactivate access under the existing assignment. |
| Questionnaire total | Plain total shown to the parent, with no diagnosis wording |
| Questionnaire answers | The parent's individual answers to the six questionnaire questions, labelled as parent answers wherever a Specialist sees them |
| Specialist | The single external educational/clinical reviewer role. Admitted by an admin and read-only for defined child educational and assessment data only for Parent-assigned children with active consent. Cannot access unassigned or withdrawn-consent children, assign or remove assignments, edit/delete child data, or access parent authentication/security, financial, or unrelated parent private data. May exchange scoped chat only with the Parent associated with an assigned child; cannot open or access chats with unrelated Parents or unrelated parent conversations. |
| Data copy | In-platform copy of one specific Child's data requested by the authorized Parent after re-authentication even while consent is withdrawn, without requiring re-consent; limited to Parent-entitled data; prepared through the authorized Admin-controlled workflow and released inside the platform after re-authentication; no email; normal Support handling cannot access, inspect, prepare, or expose withdrawn Child data; re-consent before release keeps the pending request valid without a new request; if Child is deleted before release, pending request and prepared copy are deleted and no copy containing deleted Child data is released; requesting/receiving copy does not resume processing or Specialist access; prepared copy deleted after release |
| Consent withdrawal | Parent action per child that stops practice and new processing, makes the child inaccessible to Specialist and normal Support handling, cancels pending invitations, retains the Child → Specialist assignment stored but inactive, and keeps deletion and Parent Data Copy available; Data Copy is available without re-consenting, does not resume processing or Specialist access, and is prepared/released through the authorized Admin-controlled workflow limited to Parent-entitled data; withdrawal does not delete data or end the assignment; data stays unprocessed on the same profile until the child is deleted or consent is restored; re-consent resumes the same profile and existing assignment access and does not invalidate a pending Data Copy request; legal time limit pending final legal confirmation |
| Single-child deletion | Parent action that deletes only one child's personal and application data; the parent account and other children remain active |
| Deletion on devices | Server deletes data first and invalidates sessions; online clients clear affected local data; an offline device purges affected local data, praise audio, and outbox events on next open or reconnect before showing cached child data and never uploads old outbox events |
| `not_measured` | Speech result when measurement is unreliable; never wrong |
| Child-specific attempt log | Per-child answer and result record for a generated question; separate from the 90-day operational log; deleted completely on single-child deletion or parent account deletion |
| Aggregated AI token usage | System-level totals by AI model: input tokens, output tokens, requests, optionally by day or month; retained after child or account deletion only under the non-identifying exception, with no user, child, account, content, or other identifier |
| Operational backup (post-MVP TBD) | Not part of the MVP. Future backup and restore design is post-MVP and TBD and does not affect MVP implementation |
| Materialized view | PostgreSQL view refreshed on schedule by the worker or on demand to serve grouped admin reports without child names |
| Parent elevation | Short-lived server flag after correct PIN; expires after 15 minutes of inactivity; needed for parent areas |
| Rejected question | Failed validation or admin review; never shown again or used for backup |
| Sync outbox | Durable device queue of practice events awaiting server acknowledgement |
| Wait budget | Max 10 seconds child waits for generated question before bank or fixed backup |
| Operational log | Admin-only PostgreSQL record of provider spend and generation events; operational fields only, no child IDs or personal data, never exported elsewhere, auto-deleted after 90 days |
| RPO | Recovery point objective. Not defined for MVP because no operational backup/restore system is in MVP; post-MVP TBD |
| RTO | Recovery time objective. Not defined for MVP because no operational backup/restore system is in MVP; post-MVP TBD |
| PITR | Point-in-time recovery. Deferred post-MVP |
| Valkey | Deferred short-lived cache service; PostgreSQL handles caching in the MVP |
