# Hijaa, System Design

Version 0.3.0, Draft for engineering review
Aligned with System Architecture v0.13.0
Date: December 19, 2026
Status: Draft. Implementation design for team review.

## Document control

| Item | Value |
|---|---|
| Owner | Hijaa Engineering |
| Audience | Engineering, QA, Security, Operations |
| Scope | Implementation design for the Hijaa MVP |
| Sources | `System Architecture.md`, `SRS.md`, `PRD.md`, `Feature List.md` |
| Change process | Review material changes against the affected architecture section and requirements |
| Relationship | `System Architecture.md` defines boundaries and component relationships. This document defines how components are built |

## About this document

`System Architecture.md` covers structure, boundaries, external systems, major flows, constraints, ADRs, traceability. This document covers implementation: module internals, schemas, interfaces, algorithms, state machines, validation, retries, caching, detailed flows, configuration. Boundaries and component relationships belong in architecture; implementation belongs here. Do not duplicate detail. Name the other document in cross-references. Section numbers match where possible.

`SRS.md` owns requirements, `PRD.md` product intent, `Legal Drafts.md` legal text. Read architecture first. Use this document for implementation planning, code review, and test design. Stop and resolve conflicts before coding.

Status labels: **Confirmed** from source documents; **Accepted** from `System Architecture.md`; **Proposed** needs team review; **Open / TBD** unresolved; **Deferred** excluded from MVP. Details are Proposed unless marked. Update architecture for boundary changes; update this document for implementation changes.

## 6. Backend module design

Node.js modular monolith with module schema ownership is Accepted. Node.js and PostgreSQL are Confirmed. Module split, interfaces, and naming are Proposed from SRS requirement groups. Each module owns its schema, exposes an internal service interface, and never writes another module's tables. Cross-module reads use published queries or events. Simple transactions now; service extraction later if scale needs it.

| Module | Responsibilities (requirements) | Schema and contents |
|---|---|---|
| Identity and Access | Google OIDC, 30-day server session, admin allowlist, PIN verify, elevation, lockout, recovery, role and relationship checks (FR-01 to FR-03) | `identity`: accounts, sessions, roles, admin allowlist, PIN hash, elevation state, lockout state |
| Consent and Family | Up to 5 child profiles, consent per child, consent-gated creation, account deletion, parent phone for invitations (FR-04 to FR-06, FR-44) | `family`: parent profile, normalized phone reference (unverified), child profiles, consent, deletion requests |
| Assessment | 6-question parent questionnaire, plain total, optional background B3 to B8, fixed initial assessment, per-item resume (FR-07 to FR-11) | `assessment`: questionnaire responses, background answers, fixed items, per-item progress |
| Curriculum and Learning | Levels 0 to 6, stories, fixed content, hint ladder, star rules, reading tools and per-child settings, active minutes (FR-26 to FR-30, FR-32, FR-34) | `learning`: levels, skills, stories, fixed exercises, backup items, reading settings, mascot state |
| Practice and Sync | Sessions, answer events, idempotent sync, server-derived progress, 30-minute play notice, 14-day summaries (FR-11, FR-30, FR-31, FR-33, FR-52) | `practice`: sessions, answer events, sync cursors, progress snapshots, active-minute aggregates, summaries |
| Question Bank and AI Gateway | Quota checks, prefetch, wait budget, provider routing, validation, retries, bank states, admin review, child-specific attempt logs (FR-12 to FR-25, FR-51) | `content`: questions, options, answer keys, validations, review state, grouped stats, child-specific attempt logs, admin-only provider spend and generation operational logs with no child IDs or personal data, auto-deleted after 90 days |
| Speech Gateway | Ephemeral audio intake and forwarding, outcome normalization, `not_measured` (FR-35 to FR-38) | `learning` speech results only; no audio |
| Doctor Directory | Registration, credential upload, admin review, admission state, search by name, specialty, city (FR-39, FR-40, FR-48) | `care`: doctor profiles, credential metadata, reviews, admission state, links, invitations, ratings |
| Linking and Invitations | Parent accept and revoke, active link checks, phone-matched invitations with unverified phones, 10 per day, 14-day expiry, neutral response (FR-41, FR-43, FR-44) | `care` shared |
| Messaging and Safety | Text-only chat, 2000-character limit, active-link check, report, block, admin moderation queue (FR-45, FR-47, FR-49) | `messaging`: conversations, messages, reports, blocks, moderation decisions |
| Ratings | 1 to 5 stars, optional comment up to 500 characters, anonymous doctor view (FR-46) | `care` shared |
| Notifications | Consent and preferences, in-platform copy, web push, daily reminder, 30-minute notice, summaries; no email provider (FR-31, FR-33, FR-34, FR-53, FR-54) | `notification`: preferences, consent, records, delivery attempts, reminder schedules |
| Admin and Audit | Admin operations, grouped success measures, audit writes, immutable audit search (FR-48 to FR-51, FR-56) | `admin`: view metadata, materialized views, config change history. `audit`: append-only audit events, insert-only role, immutable export |
| Configuration | Versioned values, pricing display, limits, feature flags, kill switches (FR-51, FR-55) | `config`: versioned values, feature flags, pricing display config |

## 7. AI generation design

Confirmed: generation after initial assessment (FR-12), SRS generation rules (models, checks, retry, timeouts, prefetch, fallback, permanent bank, admin review, limits, spend controls, kill switch), and Accepted state names. Flow, DTO, validators, queue, and spend meter are Proposed. Rejected questions are never shown again or used for backup.

### 7.1 End-to-end generation flow

1. Child submits an answer. Node API scores it with the server-side answer key, records the attempt, and updates aggregates.
2. API prefetches the next question while the child continues, after checking child daily quota and provider spend.
3. API sends FastAPI the minimized pedagogical DTO. AI calls primary Claude Haiku 5.5 with an 8-second timeout. Retry and fallback follow section 7.3.
4. Valid candidate is stored with question, options, answer key, model, and checks. Rejected candidates are stored as rejection records and never shown.
5. On next-question request, API returns an eligible prefetched question ready within 10 seconds from wait start. Otherwise section 7.5 serves approved bank then fixed backup. In-flight work may store a valid question later. Child sees no technical error.

### 7.2 Minimized generation contract (Proposed)

Node API sends an allowlisted DTO; AI service accepts no other fields. Field names and request shape are Proposed. Prohibited fields never appearing is Confirmed.

```json
{
  "request_id": "random-uuid-v4",
  "level": 2,
  "skill": "letter_discrimination",
  "exercise_type": "multiple_choice",
  "difficulty": "developing",
  "language": "ar",
  "locale": "ar-EG",
  "attempt_index": 1
}
```

Allowed fields are pedagogical and request-scoped only. Never send to AI service, provider prompts, or AI logs: child name or nickname, child ID, parent ID, account ID, background answers, questionnaire answers, audio, chat content, doctor data, contact details, device ID, IP address. Backend links a generated question to a child only in its own database via question ID and attempt record. Provider traffic uses a random per-request ID.

### 7.3 Validation pipeline (Proposed implementation)

Check categories are Confirmed (FR-15): valid structure, one correct answer, distinct options, clean Arabic, no links or person names, requested skill and level. Automated checks replace human review before display. Safety checks and failure policy below are Proposed. Exact rules and thresholds need engineering and product approval. Rejected questions are never shown again or used for backup (FR-23).

Every candidate passes all checks before storage or display. Failure returns a typed reason to the orchestrator and hides internal details from the child.

| Check | Rule | On failure |
|---|---|---|
| Schema | Valid JSON for exercise type, required fields, correct types, length bounds | Retry |
| Single answer | Exactly one correct option, no ambiguous answer key | Retry |
| Distinct options | Non-empty and distinct after Arabic normalization | Retry |
| Clean Arabic | Valid Arabic characters and diacritics; no control characters, broken encoding, HTML, or script | Retry |
| No links or names | No URLs, domains, phone numbers, emails, detected person names | Retry |
| Skill and level | Metadata and classifier match requested skill, level, difficulty | Retry |
| Safety policy | No violence, adult content, personal data requests, unsafe instructions | Reject candidate; no retry |

Retry policy (FR-16): primary attempt times out at 8 seconds; primary check failure retries primary once; retry failure calls fallback GPT-6 Luna with the same checks; provider error or timeout calls fallback directly; fallback failure ends generation and the fallback ladder serves approved bank or fixed backup.

Valid candidate is stored permanently with options, answer key, model, timestamp, level, skill, exercise type, and validation results. Rejected candidate is stored as a rejection record and never appears again. Rejected content never reaches a child or backup path.

### 7.4 Question bank state model (Accepted names)

Confirmed: permanent storage of every generated question with options and answer key; admin filter, approve, edit, reject; rejected questions never return; correct rates near 0% or 100% over many attempts flag for review. States are Accepted.

| State | Meaning | Just-in-time use | Backup use | Admin actions |
|---|---|---|---|---|
| `validated` | Passed checks, unreviewed | Yes, to the child it was generated for, within level and skill | No | Approve, edit, reject |
| `approved` | Admin approved for backup | Yes | Yes | Edit, reject |
| `edited` | Admin changed text or options; needs validation again | No, until revalidated and approved | No | Revalidate, approve, reject |
| `rejected` | Rejected by validator or admin | Never | Never | None; never shown again or used for backup |
| `flagged` | Near 0% or near 100% correct over many attempts; eligible until reviewed | Yes, unless rejected | Yes, if approved | Review, edit, reject, ignore flag |

Admin bank views filter by level, skill, state, model, date. They show grouped statistics and content with no child names. Child-specific attempt logs are separate from the 90-day operational log; on account deletion child identifiers are stripped or nullified while anonymized attempt metrics remain. Permanent aggregates keep grouped counts only.

### 7.5 Fallback ladder and wait budget (Proposed orchestration)

Required: prefetch while child answers; wait at most 10 seconds; approved bank then fixed backup; no session repeat; no technical error shown.

1. Start prefetch when child submits an answer or nears the end of the current item.
2. Generation runs in background while child answers.
3. On next-question request, API waits at most 10 seconds from wait start for an eligible prefetched question.
4. At expiry, serve an approved bank question for same level and skill without session repeats. If none exists, serve fixed backup without session repeats. In-flight job may finish and store a valid question later. Child is not kept waiting.

### 7.6 Cost, quota, and kill-switch controls

Limits and thresholds are Confirmed by SRS. Enforcement, circuit breaker, cache invalidation, and secret manager storage are Proposed. Provider keys stay server-side, separate per environment (SRS 4).

| Control | Confirmed value or behavior | Enforcement (Proposed) |
|---|---|---|
| Child daily generation limit | 60 generated questions per child per active day (04:00 to 04:00 Cairo) | Node API quota guard before queueing; after limit only bank content |
| Model attempt timeout | 8 seconds per attempt | FastAPI provider adapter |
| Child wait budget | At most 10 seconds before backup | Node API practice endpoint |
| Monthly provider spend cap | 15 USD per provider per month | Spend meter; alerts 50% and 80%, hard stop 100% |
| Admin kill switch | Stops generation immediately; children get approved bank then fixed backup | Config flag checked before every provider call; PostgreSQL cache-table invalidation on change |
| Provider failure protection | Per-provider circuit breaker with half-open probes | FastAPI provider router |
| Rejected content protection | Rejected questions are never shown again or used for backup | Question bank state validation and storage |
| Provider operational log retention | Auto-deleted after 90 days; no child IDs or personal data | Scheduled PostgreSQL deletion job |
| Child attempt log deletion | Child identifiers stripped on account deletion; anonymized attempt metrics retained | Account deletion transaction |
| Prompt injection and safety | No child free text in prompts; fixed system instructions; output schema validation; text-only rendering | AI service and client rendering |

All cost and quota counters are server-side. Provider keys live only in server-side secret manager, separate per environment. Leaked key rotation is in `Runbooks.md`.

Provider spend and generation operational logs follow this rule: PostgreSQL, no child identifiers or personal data, admin-only, operational fields only for cost, usage, debugging, provider reliability, never exported to another logging platform, auto-deleted by a scheduled PostgreSQL job after 90 days. General structured application logs and metrics follow a separate retention rule from these operational logs and contain no child personal data.

## 8. Speech design

Speech exercises, no audio storage, `not_measured` fallback, human testing before accuracy target are Confirmed (FR-35 to FR-38). Speech placement in stateless FastAPI is Accepted. Memory-only processing is derived from FR-36. Audio caps, engine or provider, thresholds are Proposed or Open. No provider selected.

1. Parent or device grants microphone on user gesture. App captures short audio in memory.
2. App sends `POST /speech/attempts` as multipart over TLS to Node API.
3. Node forwards audio stream to FastAPI with exercise reference and no child identity.
4. Engine processes audio in memory. Audio exists only in memory and request stream; never written to disk, object storage, queues, logs, traces, or database.
5. Measurable: service normalizes score and threshold, returns measured or below-threshold. Node stores result linked to child attempt with no audio, returns feedback, child may advance.
6. Not measurable: service returns `not_measured`. Node stores `not_measured`, never wrong, returns neutral feedback, child moves on. No child audio shown to doctors or admins; no endpoint retrieves audio.

Controls:

- Microphone permission requested only when speech exercise starts.
- Engine or provider choice Open pending technical evaluation and human tests with known samples.
- Audio capped by duration and size at Nginx and service.
- Request bodies and audio buffers excluded from access logs, app logs, tracing attributes, crash reports.
- Speech service has no persistent child database credentials and no object storage write access.
- Stored outcome: measurement result, `not_measured`, timing metadata for progress, exercise reference only.
- Accuracy thresholds are configuration values, not pass/fail gates until human tests set target (FR-38).

## 9. Local-first client and sync design

FR-52 confirms answers and progress save on device and sync when internet returns. PWA, service worker, IndexedDB, event outbox, batch sync, retry, conflict rules are Accepted. Exact UUID format and schema versioning remain implementation choices.

### 9.1 Device data ownership

| Data | Device storage | Uploaded | Deleted when |
|---|---|---|---|
| Child practice answers and outbox events | IndexedDB | Yes, via sync API | Account deletion confirmed, local wipe done |
| Current practice session and progress snapshot | IndexedDB | Yes, as events and derived snapshot | Account deletion confirmed, local wipe done |
| Reading tool settings (word spacing 1.0, 2.0, 3.0, word cards, ruler) | IndexedDB | Yes, versioned per child | Account deletion confirmed |
| Mascot accessories and earned stars | IndexedDB | Yes, as progress state | Account deletion confirmed |
| Parent audio praise | Device-only | Never, no upload endpoint | Parent deletes locally or local wipe |
| Offline app shell and approved static exercises | Cache Storage via service worker | No | Cache version change or local wipe |
| Web push subscription token | IndexedDB and push service | Yes, with parent consent | Consent withdrawal or account deletion |

### 9.2 Sync protocol (Accepted design)

1. Practice event: client-generated UUID, child reference, event type, client timestamp, device clock metadata, schema version, optional idempotency key.
2. Client appends to durable IndexedDB outbox before updating visible UI.
3. Online, client posts batches to `POST /api/v1/sync` with batch idempotency key and cursor.
4. Server checks auth and parent-child relationship, deduplicates by event UUID, appends events transactionally, updates derived progress, returns acknowledgement with next cursor.
5. Client removes acknowledged events. Retries use exponential backoff with jitter and keep per-child order.
6. Server-derived aggregates are authoritative after sync. Immutable practice events are the audit source for progress.
7. Stars never decrease: server takes maximum of recorded and recalculated earned stars (FR-28).
8. Active minutes use bounded activity intervals, deduplicated by event ID, assigned to active day 04:00 to 04:00 Cairo (FR-30, FR-56).
9. Settings use per-child version numbers with last-write-wins. Reading tool settings are remembered per child (FR-29).
10. 30 minutes continuous activity creates one notification record and one parent notice per session. Child is not paused; no break screen (FR-31).

### 9.3 Conflict and offline behavior (Accepted design)

- Practice answers are append-only; concurrent edits are not expected. Duplicate submissions are ignored by event UUID.
- Profile or setting conflicts use highest explicit version; ties break by server receipt time.
- After long offline periods, outbox keeps order and sync resumes from last acknowledged cursor.
- API rejects events for a child not owned by the authenticated parent or without active consent.
- If local storage is cleared before sync, unsynced progress on that device cannot be recovered. UI shows sync status and retries when online.

## 10. Data design

Node.js modular monolith with module schema ownership is Accepted. Private object storage for doctor documents is Accepted. ER entities, table names, and relationships are Proposed modeling from SRS and legal drafts. Retention rules from SRS and relevant `Legal Drafts.md` rules are Confirmed as MVP product requirements; legal wording stays non-final. This model adds no new product behavior.

### 10.1 Logical data model

- PARENT creates CHILD_PROFILE; has PARENT_PHONE; gives CONSENT and RATING; files REPORT; creates BLOCK; receives NOTIFICATION.
- CHILD_PROFILE requires CONSENT; has QUESTIONNAIRE_RESPONSE, READING_SETTING, MASCOT_STATE, optional BACKGROUND_ANSWER, ASSESSMENT_ATTEMPT, SPEECH_RESULT, SYNC_EVENT, PROGRESS_SNAPSHOT, CHILD_ATTEMPT_LOG, LINK; plays PRACTICE_SESSION containing ANSWER_EVENT.
- GENERATED_QUESTION offers QUESTION_OPTION; checked by QUESTION_VALIDATION; answered as CHILD_ATTEMPT_LOG.
- DOCTOR_PROFILE uploads DOCTOR_DOCUMENT; reviewed by DOCTOR_REVIEW; sends DOCTOR_INVITATION; linked by LINK; receives RATING and REPORT; creates BLOCK.
- LINK enables CHAT_MESSAGE. ADMIN writes ADMIN_AUDIT_EVENT; updates CONFIG_VALUE; refreshes METRIC_MATERIALIZED_VIEW. PROVIDER_SPEND_METER counts GENERATION_BATCH; PROVIDER_OPERATIONAL_LOG is auto-deleted after 90 days.

### 10.2 Schema ownership

Schemas and contents are in the section 6 module table. Each schema has one owner module.

### 10.3 Data retention and deletion

| Data | Retention | On account deletion | Backups |
|---|---|---|---|
| Parent account and profile | While account exists | Deleted | Expire within at most 30 days (Legal rule confirmed, 20) |
| Child profiles, consent, questionnaire, background answers, practice events, progress, assessment attempts, speech results, notifications, summaries | While account and consent exist | Deleted or anonymized with account | Expire within 30 days |
| Parent audio praise | Device only, never server | Removed by local wipe | Not applicable |
| Generated questions, options, answer keys, validations | Permanent | Retained without child IDs | Retained |
| Child-specific generated question attempt logs | While account exists | Anonymized: child identifiers stripped or nullified; question, answer, and result metrics retained | Expire within 30 days |
| Grouped question statistics | Permanent | Retained as counts only | Retained |
| Doctor credential documents and review records | Permanent, admin-only | Retained | Retained |
| Admin audit log | Permanent, append-only | Retained | Retained |
| Chat messages | While account and link exist | Deleted or anonymized with account (Legal rule confirmed; wording pending) | At most 30 days (Legal rule confirmed; wording pending) |
| Reports and reported evidence | While account exists | Deleted or anonymized with account; only non-content moderation metadata (report ID, decision, reason code, timestamps) remains in the permanent audit log | At most 30 days |
| Provider spend and generation operational logs | Auto-deleted after 90 days in PostgreSQL, admin-only, no child IDs or personal data, no separate platform | Not child-scoped; unaffected | Encrypted database backups only, no separate log platform |
| General structured application logs and metrics | Separate retention rule from operational logs, no child personal data | Not child-scoped; unaffected | Not exported to another logging platform |

Deletion: online authenticated confirmation starts a server-confirmed transaction that cascades across owned schemas and writes a completion audit record with identifiers redacted or tombstoned. Child-specific attempt logs are anonymized in that transaction by stripping or nullifying child identifiers; anonymized attempt metrics remain. After server confirmation, client clears local practice storage and device-only praise audio. Online confirmation lets server revoke sessions and queue deletion reliably. FR-06 requires deleting child-scoped data with the account.

Backup expiry at most 30 days, chat and reported evidence deletion with account, and child attempt log anonymization are MVP requirements; attempt log anonymization is pending final legal sign-off. Legal text stays non-binding, non-final, unchanged, and not shown to families or stores as final until counsel approves. Reported evidence has no separate retention: it is deleted or anonymized with the account, only non-content moderation metadata remains in the audit log, and backups expire within 30 days. Provider spend records and generation operational logs are auto-deleted after 90 days. Permanent retention of doctor documents, audit log, and grouped bank questions is Confirmed by FR-06 and architecture section 5.

### 10.4 Analytics and success measures

Admin success measures come from platform records and fixed assessment tasks, grouped with no child names (FR-56). Generated questions are never evidence of learning progress.

| Measure | Source | Calculation |
|---|---|---|
| Return on day 1, 7, 30 | Practice events, account cohort timestamp | Active day 04:00 to 04:00 Cairo; grouped counts |
| Session completion | Session start and completion events | Completed divided by started |
| Practice frequency | Completed sessions per active child per week | Grouped distribution, never child ranking |
| Learning signal | Fixed assessment attempts before and after practice | Compare each child with own baseline: letter substitution errors, word decoding, correct words per minute on fixed text |
| Questionnaire result | Questionnaire total | Plain total, no diagnosis wording |
| AI generation health | Validation, timeout, fallback, spend records | Operational metrics with no child names |

Grouped admin success measures are served from PostgreSQL materialized views refreshed on schedule by the worker or on demand, so reporting does not load the practice path. Child-level access, read-only views, audit, and the fewer-than-10 threshold are defined in architecture section 11.3. Grouped success measures without child names stay separate (FR-56).

## 11. Security and identity design

Trust boundaries are in `System Architecture.md` section 11.1. This section covers internal controls, authorization, audit, and threats.

### 11.1 Trust boundaries

See `System Architecture.md` section 11.1 for diagram and rules.

### 11.2 Identity, session, and PIN controls (Accepted)

| Control | Design or rule |
|---|---|
| Google sign-in | Google only Confirmed. Accepted: OIDC auth code with PKCE, backend code exchange, verify issuer, audience, signature, nonce, expiry |
| Session | 30-day session Confirmed. Accepted: opaque high-entropy token in HttpOnly, Secure, SameSite cookie; server-side session in PostgreSQL; immediate revoke on logout, deletion, role change |
| Admin allowlist | Allowlist of Google accounts Confirmed. No self-service admin promotion Proposed |
| Parent PIN | Protects parent areas, with temporary lockout after 5 consecutive wrong tries. Accepted: slow salted Argon2id hash only, server-side verify, durable lockout counters in PostgreSQL, never store PIN in local storage, logs, analytics. Accepted: 15-minute lockout after 5 consecutive failed attempts with progressive backoff on repeated lockouts. Recovery: reset PIN only after full parent account re-authentication through fresh Google sign-in |
| Parent elevation | Accepted: short-lived flag bound to session and parent after correct PIN, expiring after 15 minutes of inactivity before re-prompting; parent endpoints need session plus active elevation; child context cannot enter parent areas |
| Step-up for destructive actions | Accepted: fresh Google re-auth or fresh elevation plus explicit confirmation for account deletion and admin config changes |
| Doctor admission | Admin reviews documents before admission Confirmed; parents see only admitted doctors. Proposed statuses `pending`, `admitted`, `rejected`, `suspended`; only `admitted` appear in search and hold active links |
| Relationship authorization | Proposed: every child data request checks parent ownership, active consent, or doctor active link. Revoke ends access immediately (Confirmed) |

### 11.3 Authorization model

Rules are Derived from FR-04 to FR-56 and architecture section 11.3. Enforcement is Proposed.

| Actor | Allowed | Denied |
|---|---|---|
| Parent | Own account, children, questionnaires, progress, summaries, doctor search, link accept and revoke, chat and ratings for linked doctors, notifications, deletion | Other parents' children, raw bank answers, admin logs |
| Child context | Active child's practice, assessment, reading settings, mascot, speech, local device data | Parent settings, PIN, doctor search, chat, admin routes |
| Doctor | Own profile and credentials, admitted directory, linked child read-only view (nickname, age, parent-answered questionnaire labelled as parent answers, skill results, exercise progress, active minutes), active-link chat, own ratings without parent names | Editing plans, background B3 to B8, child audio, parent contact details, browsing parents, export, admin routes |
| Admin | Doctor queue and docs, reported messages and ratings, child progress for support including one child or all children individually, group analytics regardless of size, question review, grouped success measures, config, generation stop and spend controls, audit search | Chat with parent or child, viewing parent contact details, editing progress, exporting child data from support view, bypassing audit, hiding child-level views behind anonymized cohort threshold |
| Authorized specialist (explicit permission) | Read-only child progress and assessment for selected or all children, group analytics regardless of size | Chat, parent contact details, editing, export, credential or security admin, bypassing audit |

### 11.4 Data protection

Encryption at rest and PIN protection are Confirmed. Secret manager is Accepted. OIDC, session, Argon2id are Accepted. TLS versions, KMS envelope, field-level encryption, log redaction, browser headers are Proposed. Backup retention at most 30 days is confirmed by architecture retention rules; legal wording pending.

| Layer | Proposed control |
|---|---|
| In transit | TLS 1.2+ external; TLS or private service auth between tiers; HSTS; secure cookies; no child data in query strings |
| At rest | AES-256 for database, object storage, backups; KMS envelope; PostgreSQL short-lived cache table holds cache data only |
| Secrets | Server secret manager, never source control or browser bundles; separate dev, staging, production keys; rotation; leak procedure in `Runbooks.md` |
| Field sensitivity | Phone references and credential metadata in restricted or encrypted columns; doctor documents in private bucket with short-lived signed URLs |
| Backups | Encrypted, access-restricted, tested restore, retention at most 30 days (Legal rule confirmed; wording pending counsel) |
| Logging and tracing | Structured logs, allowlisted fields; redact names, emails, phones, answers, prompts, audio, tokens, sessions; no body logging on auth, speech, sync, chat, AI routes; general logs and metrics have a separate retention rule; provider operational logs auto-deleted after 90 days |
| Browser security | CSP with no inline script, frame ancestors none, HSTS, referrer policy, microphone permission only on speech pages, text output, no third-party analytics in child UI |

### 11.5 AI and content safety

- Fixed server instructions and only the minimized DTO. Child answers, free text, chat, and profile data never enter prompts.
- Strict JSON output rendered as text only. No generated HTML, Markdown, links, or embedded resources. Show only after all checks pass. Rejected candidates never reach child, backup, or provider memory.
- Provider contracts must prohibit training on submitted data and minimize retention where available. Provider logging settings are production readiness checks.
- AI endpoints are internal-only with service auth from Node API. Output logs hold validation outcomes and metadata, not child names or full personal data.

### 11.6 Audit architecture

Permanent audit retention, admin-only access, and logging every admin opening of child progress and every bank decision are Confirmed by architecture section 5. Append-only privileges, signed immutable exports, fail-closed writes are Accepted. Field schema and partitions are Proposed.

Every audit event stores actor (admin ID or system), action, timestamp, and request ID when available. Event-specific fields:

| Event | Extra fields |
|---|---|
| Admin opens child progress | Child pseudonymous ID, reason |
| Admin views doctor credential document | Doctor ID, document ID |
| Admin decides doctor (approve, reject, suspend, reactivate) | Doctor ID, decision, reason code |
| Admin edits, approves, rejects bank question | Question ID, previous state, new state |
| Admin changes generation stop, spend cap, provider routing | Config key, old value, new value |
| Admin reads report or moderation item | Report ID |
| Admin decides report (hide, warn, suspend, dismiss) | Report ID, decision, reason code |
| System stops generation at spend cap | Provider, threshold, spend value |
| Account deletion completes | Deletion request ID, pseudonymous scope, no child name |

Audit records are insert-only; app roles have no update or delete grant on audit table. Scheduled job exports signed audit batches to immutable object storage. Privileged admin actions fail closed if audit write fails.

### 11.7 Threat model summary (Proposed)

| Threat | Mitigation |
|---|---|
| Stolen parent session, shared device, or child in parent/admin areas | HttpOnly secure cookie, 30-day expiry, 15-minute PIN elevation, 15-minute lockout after 5 failed tries with progressive backoff, PIN reset only via full re-authentication, device wipe, session revoke, restricted child context, server-side role checks |
| Doctor reaches unlinked or revoked child, or credential leak | Active-link and admission check per request, immediate revoke, read-only, no audio or background answers; private bucket, short-lived admin signed URLs, access audit |
| Prompt injection or unsafe output | Fixed instructions, minimized DTO, strict JSON schema, Arabic and safety checks, text-only rendering, rejected questions never shown or used for backup |
| Personal data leak via AI or logs | Allowlist DTO, AI service without child database access, log and trace redaction, operational logs auto-deleted after 90 days, CI tests failing on prohibited fields |
| Child audio retained by accident | Memory-only service, no storage credentials, body logging off, CI and operational storage and log scans |
| Account deletion leaves data | Transactional cascade, child attempt log anonymization stripping child identifiers while anonymized attempt metrics remain, anonymized permanent aggregates only, deletion audit, backup expiry at most 30 days, local wipe after confirmation |
| Invitation enumeration or spam | Exact normalized phone match, 10 per day per doctor, 14-day expiry, neutral response for account and non-account cases, rate limits, reporting. Phones unverified, so wrong or spoofed number can reach wrong account; Product and Security accept residual risk |
| Chat abuse | Active link, text only, 2000-character limit, report, block, admin sees reported items only, rate limits |
| Token or secret leak | Server secret manager, environment separation, rotation, least-privilege scopes, secret scanning |
| Insider or admin misuse | Admin allowlist, least privilege, simple admin-only production DB access with strong secure credentials and audit, no user or developer direct DB access, append-only audit, privacy reviews, restricted child views, grouped views without child names |

## 12. Reliability and error handling

Resilience principles and confirmed backup requirements are in architecture section 12. This section defines failure behavior, retries, backups.

### 12.1 Failure handling matrix (Proposed)

| Failure | Child experience | Parent, doctor, admin | Recovery |
|---|---|---|---|
| Primary model timeout or error | Prefetched or bank question, no technical error | No visible impact | Fallback model, circuit breaker, retry later |
| Primary validation failure | Normal flow | Admin sees validation metrics | Retry once, fallback model, then bank or backup |
| Both models unavailable | Approved bank then fixed backup, no error | Alert and metrics | Practice continues; backfill when providers return |
| Spend reaches 100% or admin stops generation | Bank and fixed backup | Admin alert or stopped state | Raise cap or wait for new month, or re-enable after review |
| AI service unavailable | Bank then fixed backup | Alert | Restart; circuit breaker prevents storm |
| Speech unavailable or low confidence | Neutral feedback, `not_measured`, move on | Metric shows not-measured rate | Retry future items; never mark wrong |
| API offline or network loss | Practice continues locally, answers queue in outbox | Parent features unavailable with retry message | Batch sync with idempotency when online |
| PostgreSQL primary failure | Local session continues until sync attempt | Temporary retryable errors on new requests | Restore automated encrypted backup via documented procedure, reconnect, retry sync; HA failover deferred |
| Push provider down | No child impact | Parent still sees in-platform copy | Deliver later or rely on record |
| Worker backlog | No child impact | Reminder, summary, or materialized view refresh may be delayed | Priority queue, worker retries, durable jobs; admin reports remain available from the last refresh |
| Doctor document storage unavailable | No child impact | Doctor review paused | Admission blocked until storage healthy |
| Audit store unavailable | No child impact | Privileged admin action fails closed | Restore audit pipeline before privileged operations resume |
| Deletion while offline | Deletion not started | UI explains confirmation needs connectivity | Retry when online |

### 12.2 Backup and recovery for the MVP

Fixed RPO and RTO are not MVP requirements. Simple backup controls stay; RPO and RTO are TBD until operational requirements and budget are clear.

| Asset | MVP backup control | RPO | RTO | Notes |
|---|---|---|---|---|
| PostgreSQL | Regular automated backups, encrypted and stored separately from primary | TBD | TBD | Simple restore procedure in `Runbooks.md`, test before launch |
| Object storage doctor documents | Versioned private encrypted storage | TBD | TBD | Never deleted; admin-only access |
| Audit store | Append-only table with encrypted backups | TBD | TBD | Verify export integrity periodically |
| Configuration | Versioned in PostgreSQL and infrastructure source control | TBD | TBD | Config change audit retained |

The restore procedure in `Runbooks.md` must be tested before launch.

## 13. Performance and capacity design

Confirmed service targets are in architecture section 13.1. This section covers capacity and validation.

### 13.1 Confirmed service targets

See `System Architecture.md` section 13.1.

### 13.2 Capacity approach (not a numerical commitment)

Baseline is 50 concurrent users. Design allows growth without re-architecture, but no growth multiple is promised or tested as an acceptance criterion.

- API is stateless on the single server behind Nginx; capacity grows by vertical sizing.
- PostgreSQL uses connection pooling and indexes on child, session, sync cursor, question bank filters, audit time. HA standby and PITR are deferred.
- PostgreSQL tables and row locks provide job queue and rate-limit counters, and a short-lived cache table with expiry in PostgreSQL provides the application cache. Valkey is deferred.
- Generation is async and prefetched, outside normal API latency budget.
- Static assets and app shell use cache headers and immutable hashed names, served by Nginx. Large append-only tables can use time partitioning. Grouped admin metrics are served from PostgreSQL materialized views refreshed on schedule by the worker or on demand so reporting does not load the practice path.

### 13.3 Load and performance validation (Proposed process)

Before launch and after major change:

1. Load test normal API at 50 concurrent users; assert p95 under 1 second for non-generation routes.
2. Measure prefetch hit rate, 8-second attempt timeouts, 10-second wait outcomes, fallback rates.
3. Test sync bursts from many devices after simulated network outage.
4. Test PostgreSQL restore procedure in `Runbooks.md`.
5. Test child UI on low-end devices and slow networks with RTL Arabic content.

## 14. Observability design

Observability principles and operational log requirements are in architecture section 14. This section defines telemetry, dashboards, alerts. Runbooks are in `Runbooks.md`.

### 14.1 Telemetry (Proposed)

- MVP uses structured logs and basic metrics with shared request ID. Full OpenTelemetry stack deferred.
- Personal data redaction runs before log and trace export. Prohibited fields: child names, parent emails, phones, chat content, answers, audio, prompts, tokens, provider keys.
- Client errors are collected without child identifiers; session and child references removed.
- Audit events are separate from telemetry, stored in append-only audit store.
- The 90-day scheduled deletion applies only to admin-only provider spend records and generation operational logs (Decision 21); they are auto-deleted after 90 days. General structured application logs and metrics follow a separate retention rule, and child-specific attempt logs follow account deletion anonymization.

### 14.2 Dashboards and alerts (Proposed)

| Area | Metrics | Proposed alert |
|---|---|---|
| API health | Request rate, error rate, p50 and p95 latency, saturation | Error spike, p95 regression |
| Sync | Outbox depth proxy, sync failure rate, batch latency | Sync failure above threshold |
| Generation | Requests, validation pass rate, primary retry rate, fallback rate, timeout rate, wait-budget expiries | Provider outage, validation anomaly, fallback spike |
| AI cost | Spend per provider, percent of 15 USD cap, child quotas hit | Alert at 50% and 80%, hard stop at 100% |
| Speech | Attempt rate, not-measured rate, latency | Spike in `not_measured` or failures |
| Practice continuity | Bank and fixed backup serve rate | Elevated backup serve rate |
| Database | Connections, slow queries, storage | Capacity and restore readiness alerts |
| Security | Auth failures, PIN lockouts, admin access, report rate, blocked actions | Anomaly detection and security review |
| Audit | Write success rate, export integrity | Any audit write failure pages on-call and blocks privileged actions |
| Operational log retention | Provider operational log age and scheduled deletion job result | Deletion job failure alerts Engineering |

## 15. Deployment and delivery design

Environment topology and deployment boundaries are in architecture section 15. This section defines OCI topology and delivery pipeline.

### 15.1 Environment topology

See `System Architecture.md` section 15.1.

### 15.2 Accepted OCI hosting in Riyadh with single server and Nginx

- Hosting is OCI in Riyadh. Legal wording still needs final legal review.
- Ingress: Nginx on the single server for TLS termination and reverse proxy to the local Node API, worker, and FastAPI service.
- API, worker, and FastAPI run as containers on the single server, with no public ports. Nginx is the only public entry point and also serves static assets.
- PostgreSQL private. HA standby and PITR deferred. Separate automated encrypted backups required; RPO and RTO TBD.
- PostgreSQL hosts the short-lived cache table alongside the job queue and rate limits. Valkey is deferred. Private object storage bucket for doctor documents, public access blocked.
- Secret manager stores provider keys, database credentials, signing keys, service tokens. Network rules allow only required service ports and provider endpoints through a controlled egress path.
- Centralized logging and monitoring with a separate retention rule and no child personal data (Proposed). Provider spend and generation logs: PostgreSQL, admin-only, auto-deleted after 90 days.

### 15.3 Delivery pipeline and release controls (Proposed)

Flow: PR -> CI (lint, typecheck, unit tests, basic SAST, dependency scan, secret scan, migration check) -> build container and frontend assets -> deploy staging -> E2E, privacy tests, load smoke, accessibility and RTL checks -> release approval -> restart-based deploy to production -> smoke, performance target, audit and fallback checks -> manual rollback on regression.

- Migrations use expand-and-contract for safe rollback.
- Feature flags gate risky behavior: new provider routing, notification changes, speech calibration, future pricing display.
- Config changes are validated against allowed bounds and audited before activation.
- MVP CI: lint, typecheck, unit tests, dependency and secret scans, migration check, basic SAST if available. Deferred: SBOM, image signing, automated rollback.
- Rollback is manual via documented procedure when smoke checks or confirmed performance target fails.
- Production database access: authorized admins only, strong credentials stored securely, restricted and audited; no regular user or developer direct access, no break-glass or JIT.

## 16. Configuration catalog

Values are Confirmed by SRS unless marked Proposed or Accepted. Key names and admin config UI are Accepted. Values are not hardcoded in client or backend source, as required by FR-55 for pricing and SRS limits.

| Key | MVP value or default | Source |
|---|---|---|
| `pricing.monthly` | 99 EGP, shown struck through with FREE and مجاني لفترة محدودة | FR-55 |
| `pricing.quarterly` | 249 EGP, shown struck through with FREE and مجاني لفترة محدودة | FR-55 |
| `pricing.yearly` | 899 EGP, shown struck through with FREE and مجاني لفترة محدودة | FR-55 |
| `payments.enabled` | false; no payment, card, or renewal flow | FR-55 |
| `family.maxChildrenPerParent` | 5 | FR-04 |
| `auth.sessionDays` | 30 | FR-02 |
| `auth.pinMaxAttempts` | 5 | FR-03 |
| `auth.pinElevationMinutes` | 15 minutes of inactivity | FR-03 |
| `auth.pinLockoutMinutes` | 15 | FR-03 |
| `auth.pinLockoutBackoff` | Progressive backoff on repeated lockouts | FR-03 |
| `auth.pinRecovery` | Full parent account re-authentication through fresh Google sign-in | FR-03 |
| `assessment.questionnaireQuestions` | 6 | FR-07 |
| `assessment.backgroundQuestionRange` | B3 to B8, optional | FR-09 |
| `learning.levels` | 0 to 6 | FR-26 |
| `learning.maxWrongTriesBeforeAdvance` | 3 | FR-27 |
| `practice.continuousNoticeMinutes` | 30 | FR-31 |
| `practice.summaryIntervalDays` | 14 | FR-33 |
| `ai.childDailyGenerationLimit` | 60 | SRS 6 |
| `ai.modelAttemptTimeoutSeconds` | 8 | SRS 6 |
| `ai.childWaitBudgetSeconds` | 10 | FR-18 |
| `ai.providerMonthlySpendCapUsd` | 15 per provider | SRS 6 |
| `ai.spendAlertPercentages` | 50 and 80; stop at 100 | SRS 6 |
| `ai.primaryModel` | Claude Haiku 5.5 | FR-14 |
| `ai.fallbackModel` | GPT-6 Luna | FR-14 |
| `content.operationalLogRetentionDays` | 90 | FR-21, architecture section 14 |
| `ai.generationEnabled` | true unless admin stop or spend stop | FR-51 |
| `doctor.invitationsPerDay` | 10 | FR-43 |
| `doctor.invitationExpiryDays` | 14 | FR-43 |
| `chat.maxMessageCharacters` | 2000 | FR-45 |
| `rating.commentMaxCharacters` | 500 | FR-46 |
| `activeDay.timezone` | Africa/Cairo, boundary 04:00 to 04:00 | FR-56 |
| `analytics.anonymizedMinCohortSize` | 10, only for anonymized or aggregated analytics where individual children cannot otherwise be identified; never restricts authorized admin or specialist child-level views | FR-56, architecture section 11.3 |

## 17. Open implementation items

Tracked in `System Architecture.md` section 19:

- Speech: engine, audio caps, and accuracy thresholds after human testing.
- API contract and eventual OpenAPI spec.
- Final legal wording approval with counsel and review of Proposed ADRs 005, 006, 007, 008.

Deferred, not open:

- HA standby and PITR.
- Valkey short-lived cache.
- Full OpenTelemetry.
- SBOM, image signing, and automated rollback.
