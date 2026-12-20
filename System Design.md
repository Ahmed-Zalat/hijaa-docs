# Hijaa, System Design

Version 0.7.0, Draft for engineering review
Aligned with System Architecture v0.17.0
Date: December 20, 2026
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

Node.js modular monolith with module schema ownership is Accepted. Node.js and PostgreSQL are Confirmed. Module split, interfaces, and naming are Proposed from SRS requirement groups. Every schema and table has exactly one owning module. Each module owns its schema, exposes an internal service interface, and never writes another module's tables. Cross-module reads use published queries or events, and cross-module operations use the owning module's service interface. Simple transactions now; service extraction later if scale needs it. Table-level ownership and read rules are in section 10.2.

| Module | Responsibilities (requirements) | Schema and contents |
|---|---|---|
| Identity and Access | Google OIDC, 30-day server session, admin allowlist, PIN verify, elevation, lockout, recovery, role and relationship checks, base accounts, authentication identity, and Specialist sign-in (FR-01 to FR-03, FR-57) | `identity`: base accounts for all roles including Specialist sign-in, sessions, roles, admin allowlist, PIN hash, elevation state, lockout state. Sole owner of base accounts, authentication identity, and roles; no Doctor role or account type. |
| Consent and Family | Up to 5 child profiles, consent per child, consent-gated creation, single-child and parent account deletion, parent phone for invitations (FR-04 to FR-06, FR-44, FR-60, FR-61) | `family`: parent profile, normalized phone reference (unverified), child profiles, consent, deletion requests scoped to one child or the account |
| Assessment | 6-question parent questionnaire, plain total to the parent, individual answers to Specialist labelled as parent answers, optional background B3 to B8, fixed initial assessment, per-item resume (FR-07 to FR-11, FR-42, FR-57) | `assessment`: questionnaire responses, background answers, fixed items, per-item progress |
| Learning and Practice | Levels 0 to 6, stories, fixed content, hint ladder, star rules, reading tools and per-child settings, sessions, answer events, idempotent sync, server-derived progress, active minutes, 30-minute play notice, 14-day summaries (FR-11, FR-26 to FR-34, FR-52) | `learning`: levels, skills, stories, fixed exercises and fixed backup items, reading settings, mascot state, practice sessions, answer events, sync cursors, progress snapshots, active-minute aggregates, summaries. Sole owner of learning and practice data. |
| Question Bank and AI Gateway | Quota checks, prefetch, wait budget, direct FastAPI calls, provider routing, validation, retries, bank states, admin review, child-specific attempt logs (FR-12 to FR-25, FR-51) | `content`: questions, options, answer keys, validations, review state, grouped stats, child-specific attempt logs, admin-only provider spend and generation operational logs with no child IDs or personal data, auto-deleted after 90 days |
| Speech Gateway | Ephemeral audio intake and forwarding, outcome normalization, `not_measured` (FR-35 to FR-38) | `speech`: sole owner of speech result records with measurement result, `not_measured`, timing metadata, and exercise reference only; no audio. Never directly writes `learning` data. |
| Care | Existing care-domain directory records only; never owns Specialist profiles, access scopes, or Parent-created Child → Specialist assignments and creates no separate Doctor role | `care`: existing care-domain directory records only; no Doctor role, base accounts, roles, Specialist profiles, access scopes, or assignments |
| Specialist | Specialist profile, configuration, access-scope records limited to Parent-created Child → Specialist assignments, read-only review of assigned children with active consent (FR-39 to FR-45, FR-57) | `specialist`: Specialist profiles, configuration, access-scope records, and Parent-created Child → Specialist assignments linked to an `identity` account; no base account, session, or role tables. Owns all Child → Specialist assignments; no all-children or global scope. |
| Invitations | Specialist phone-matched invitations with unverified phones, 10 per day, 14-day expiry, neutral response; invitations never create assignments (FR-43, FR-44) | `invitations`: invitations and invitation status only; assignments are owned by `specialist` |
| Messaging and Safety | Text-only assignment-scoped chat, 2000-character limit, active Parent-created assignment plus active consent check, unrelated-parent denial, report, block, admin moderation queue (FR-45, FR-47, FR-49) | `messaging`: conversations, messages, reports, reported evidence, blocks, moderation decisions, scoped to the valid Specialist–Parent relationship created through an assigned Child |
| Ratings | 1 to 5 stars, optional comment up to 500 characters, anonymous Specialist view (FR-46) | `ratings`: Specialist ratings and comments |
| Notifications | Consent and preferences, in-platform copy, web push, daily reminder, 30-minute notice, summaries; no email provider (FR-31, FR-33, FR-34, FR-53, FR-54) | `notification`: preferences, consent, records, delivery attempts, reminder schedules |
| Admin | Admin operations, Specialist admission, grouped success measures, authorized Admin-controlled Data Copy preparation and in-platform release for a specific Child requested by the authorized Parent, including when consent is withdrawn and without re-consent, limited to Parent-entitled data; Support progress only while consent is active and normal Support handling cannot access, inspect, prepare, or expose withdrawn-consent child data and may explain the Data Copy process only generally (FR-48 to FR-51, FR-56, FR-59) | `admin`: view metadata, materialized views, data copy requests |
| Configuration | Versioned values, pricing display, limits, feature flags, kill switches (FR-51, FR-55) | `config`: versioned values, feature flags, pricing display config |

## 7. AI generation design

Confirmed: generation after initial assessment (FR-12), SRS generation rules (models, checks, retry, timeouts, prefetch, fallback, permanent bank, admin review, limits, spend controls, kill switch), and Accepted state names. Flow, DTO, validators, and spend meter are Proposed. Rejected questions are never shown again or used for backup. For the MVP, generation uses direct private calls from the Node API to FastAPI; it is not a Worker job and is not placed on a queue.

### 7.1 End-to-end generation flow

1. Child submits an answer. Node API scores it with the server-side answer key, records the attempt, and updates aggregates.
2. API prefetches the next question while the child continues, after checking child daily quota and provider spend. Prefetch is a direct call from the Node API to FastAPI; no Worker or queue is involved.
3. API sends FastAPI the minimized pedagogical DTO. FastAPI calls primary Claude Haiku 5.5 with an 8-second timeout. Retry and fallback follow section 7.3.
4. Valid candidate is stored with question, options, answer key, model, and checks. Rejected candidates are stored as rejection records and never shown.
5. On next-question request, API returns an eligible prefetched question ready within 10 seconds from wait start. Otherwise section 7.5 serves approved bank then fixed backup. An in-flight direct FastAPI request may finish and store a valid question later. Child sees no technical error.

Generation path for the MVP: Node API calls FastAPI directly over the private network, and FastAPI is the only caller of AI providers. The Node API is the only component that calls FastAPI for generation. Prefetch is a direct Node API to FastAPI request/response call initiated in the API process while the child answers; it is not a background job, not a PostgreSQL job queue item, and the Worker does not call FastAPI or AI providers. Each Node API to FastAPI call is a direct request bounded by the 8-second model attempt timeout and the 10-second child wait budget. If the Node API or FastAPI restarts, any in-flight prefetch is lost and the fallback ladder serves approved bank then fixed backup; no queue recovery is required.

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

Allowed fields are pedagogical and request-scoped only. Never send to AI service, provider prompts, or AI logs: child name or nickname, child ID, parent ID, account ID, background answers, questionnaire answers, audio, chat content, Specialist or staff data, contact details, device ID, IP address. Backend links a generated question to a child only in its own database via question ID and attempt record. Provider traffic uses a random per-request ID.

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

Admin bank views filter by level, skill, state, model, date. They show grouped statistics and content with no child names. Child-specific attempt logs are separate from the 90-day operational log and are deleted with the child or parent account. Grouped question statistics keep counts only with no child identifiers.

### 7.5 Fallback ladder and wait budget (Proposed orchestration)

Required: prefetch while child answers; wait at most 10 seconds; approved bank then fixed backup; no session repeat; no technical error shown.

1. Start prefetch when child submits an answer or nears the end of the current item.
2. Generation starts as a direct Node API to FastAPI request while the child answers; no Worker or queue is involved.
3. On next-question request, API waits at most 10 seconds from wait start for an eligible prefetched question.
4. At expiry, serve an approved bank question for same level and skill without session repeats. If none exists, serve fixed backup without session repeats. An in-flight direct FastAPI request may finish and store a valid question later. Child is not kept waiting.

### 7.6 Cost, quota, and kill-switch controls

Limits and thresholds are Confirmed by SRS. Enforcement, circuit breaker, cache invalidation, and secret manager storage are Proposed. Provider keys stay server-side, separate per environment (SRS 4).

| Control | Confirmed value or behavior | Enforcement (Proposed) |
|---|---|---|
| Child daily generation limit | 60 generated questions per child per active day (04:00 to 04:00 Cairo) | Node API quota guard before calling FastAPI; after limit only bank content |
| Model attempt timeout | 8 seconds per attempt | FastAPI provider adapter |
| Child wait budget | At most 10 seconds before backup | Node API practice endpoint direct call and wait budget |
| Monthly provider spend cap | 15 USD per provider per month | Spend meter; alerts 50% and 80%, hard stop 100% |
| Admin kill switch | Stops generation immediately; children get approved bank then fixed backup | Config flag checked before every provider call; PostgreSQL cache-table invalidation on change |
| Provider failure protection | Per-provider circuit breaker with half-open probes | FastAPI provider router |
| Rejected content protection | Rejected questions are never shown again or used for backup | Question bank state validation and storage |
| Provider operational log retention | Auto-deleted after 90 days; no child IDs or personal data | Scheduled PostgreSQL deletion job |
| Child attempt log deletion | Deleted completely with the child or parent account; no anonymized attempt record retained | Child or account deletion transaction |
| AI token usage aggregation | System-level totals by model for input tokens, output tokens, and requests; no identifiers; retained after child or account deletion | Provider response handling updates aggregate counters, never user-linked |
| Prompt injection and safety | No child free text in prompts; fixed system instructions; output schema validation; text-only rendering | AI service and client rendering |

All cost and quota counters are server-side. Provider keys live only in server-side secret manager, separate per environment. Leaked key rotation is in `Runbooks.md`.

Provider spend and generation operational logs follow this rule: PostgreSQL, no child identifiers or personal data, admin-only, operational fields only for cost, usage, debugging, provider reliability, never exported to another logging platform, auto-deleted by a scheduled PostgreSQL job after 90 days. General structured application logs and metrics follow a separate retention rule from these operational logs and contain no child personal data.

## 8. Speech design

Speech exercises, no audio storage, `not_measured` fallback, human testing before accuracy target are Confirmed (FR-35 to FR-38). Speech placement in stateless FastAPI is Accepted. Memory-only processing is derived from FR-36. Audio caps, engine or provider, thresholds are Proposed or Open. No provider selected.

1. Parent or device grants microphone on user gesture. App captures short audio in memory.
2. App sends `POST /speech/attempts` as multipart over TLS to Node API.
3. Node forwards audio stream to FastAPI with exercise reference and no child identity.
4. Engine processes audio in memory. Audio exists only in memory and request stream; never written to disk, object storage, queues, logs, traces, or database.
5. Measurable: service normalizes score and threshold, returns measured or below-threshold. The Node API's Speech Gateway module stores the result in its `speech` schema linked to the child attempt with no audio, returns feedback, and the child may advance.
6. Not measurable: service returns `not_measured`. The Speech Gateway module stores `not_measured`, never wrong, returns neutral feedback, and the child moves on. No child audio shown to Specialists or admins; no endpoint retrieves audio.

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
| Child practice answers and outbox events | IndexedDB | Yes, via sync API | Single-child or account deletion confirmed; online client clears affected data, or offline client purges affected data on next open or reconnect before showing cached data |
| Current practice session and progress snapshot | IndexedDB | Yes, as events and derived snapshot | Single-child or account deletion confirmed; online client clears affected data, or offline client purges affected data on next open or reconnect before showing cached data |
| Reading tool settings (word spacing 1.0, 2.0, 3.0, word cards, ruler) | IndexedDB | Yes, versioned per child | Single-child or account deletion confirmed; local clear for affected child or account |
| Mascot accessories and earned stars | IndexedDB | Yes, as progress state | Single-child or account deletion confirmed; local clear for affected child or account |
| Parent audio praise | Device-only | Never, no upload endpoint | Parent deletes locally, or single-child deletion for affected child, or account deletion; offline device purges on next open or reconnect before showing cached data |
| Offline app shell and approved static exercises | Cache Storage via service worker | No | Cache version change, local wipe, or deletion check on next open or reconnect; stale cached child data is not shown after deletion |
| Web push subscription token | IndexedDB and push service | Yes, with parent consent | Parent disables notifications or deletes account |

### 9.2 Sync protocol (Accepted design)

1. Practice event: client-generated UUID, child reference, event type, client timestamp, device clock metadata, schema version, optional idempotency key.
2. Client appends to durable IndexedDB outbox before updating visible UI.
3. Online, client posts batches to `POST /api/v1/sync` with batch idempotency key and cursor.
4. Server checks auth, parent-child relationship, active consent, and that the child is not deleted, deduplicates by event UUID, appends events transactionally, updates derived progress, returns acknowledgement with next cursor.
5. Client removes acknowledged events. Retries use exponential backoff with jitter and keep per-child order.
6. Server-derived aggregates are authoritative after sync. Immutable practice events are the source of truth for progress.
7. Stars never decrease: server takes maximum of recorded and recalculated earned stars (FR-28).
8. Active minutes use bounded activity intervals, deduplicated by event ID, assigned to active day 04:00 to 04:00 Cairo (FR-30, FR-56).
9. Settings use per-child version numbers with last-write-wins. Reading tool settings are remembered per child (FR-29).
10. 30 minutes continuous activity creates one notification record and one parent notice per session. Child is not paused; no break screen (FR-31).

### 9.3 Conflict and offline behavior (Accepted design)

- Practice answers are append-only; concurrent edits are not expected. Duplicate submissions are ignored by event UUID.
- Profile or setting conflicts use highest explicit version; ties break by server receipt time.
- After long offline periods, outbox keeps order and sync resumes from last acknowledged cursor.
- API rejects events for a child not owned by the authenticated parent, deleted, or without active consent.
- If local storage is cleared before sync, unsynced progress on that device cannot be recovered. UI shows sync status and retries when online.

### 9.4 Deletion on devices (MVP behavior)

When a parent deletes one child or deletes the parent account:

1. The server performs the authoritative deletion from the server-side data store first.
2. Active sessions for the affected parent account are invalidated.
3. Every client or device that is online and receives the deletion or session invalidation clears affected local data. For single-child deletion, only the deleted child's data is cleared; for account deletion, all parent and child local data is cleared.
4. A device that was offline at deletion cannot be remotely wiped while offline.
5. When that device next opens the application or reconnects, it validates current session, account, and child state before showing cached child data, detects that the child or account was deleted, clears affected IndexedDB and local data, clears locally stored praise audio for the affected child or account, and deletes pending offline outbox events for the deleted child or account.
6. The client never uploads those old outbox events after deletion. The server also rejects events for deleted children or deleted accounts.
7. The application does not allow the deleted child or account to become usable again from stale local data.
8. No device inventory or complex per-device tracking is required for the MVP. The behavior uses existing session invalidation and push delivery, and the UX states that an offline device is purged on next open or reconnect.

## 10. Data design

Node.js modular monolith with module schema ownership is Accepted. Private object storage for Specialist credential documents is Accepted. ER entities, table names, and relationships are Proposed modeling from SRS and legal drafts. Retention rules from SRS and relevant `Legal Drafts.md` rules are Confirmed as MVP product requirements; legal wording stays non-final. This model adds no new product behavior. `specialist` owns Specialist profiles, configuration, access-scope records, and all Child → Specialist assignments; `care` owns only its existing care-domain directory records and never Specialist profiles or assignments. `learning` owns learning and practice data; `speech` owns speech results and never writes `learning` tables.

### 10.1 Logical data model

- PARENT creates CHILD_PROFILE; has PARENT_PHONE; gives CONSENT and RATING; files REPORT; creates BLOCK; creates and revokes SPECIALIST_ASSIGNMENT for a specific child; receives NOTIFICATION; requests DATA_COPY for a specific Child even while that Child's consent is withdrawn, after re-authentication and without re-consenting.
- CHILD_PROFILE requires CONSENT; has QUESTIONNAIRE_RESPONSE, READING_SETTING, MASCOT_STATE, optional BACKGROUND_ANSWER, ASSESSMENT_ATTEMPT, SPEECH_RESULT, SYNC_EVENT, PROGRESS_SNAPSHOT, CHILD_ATTEMPT_LOG, SPECIALIST_ASSIGNMENT; plays PRACTICE_SESSION containing ANSWER_EVENT.
- GENERATED_QUESTION offers QUESTION_OPTION; checked by QUESTION_VALIDATION; answered as CHILD_ATTEMPT_LOG.
- SPECIALIST_PROFILE is linked to an IDENTITY base account; owns configuration and access-scope records; is the subject of the Parent-created SPECIALIST_ASSIGNMENT for one CHILD_PROFILE; communicates with that child's Parent only through assignment-scoped conversation; receives RATING and REPORT; creates BLOCK; may delete its own account. No Doctor profile, account, or role exists separately.
- SPECIALIST_ASSIGNMENT is created only by a Parent for one specific child and one admitted Specialist. It is separate from consent, is required with active consent for Specialist access and new chat messages, remains stored but inactive for access when consent is withdrawn, and is valid again on re-consent without a new invitation or assignment.
- DATA_COPY is requested by an authorized Parent for one specific CHILD_PROFILE after re-authentication, including while that Child's consent is withdrawn and without re-consenting. ADMIN prepares and releases it inside the platform through the authorized Admin-controlled Data Copy workflow using only Parent-entitled data, with no email. Normal Support handling cannot access, inspect, prepare, or expose withdrawn Child data and may explain the process only generally. Re-consent before release keeps the pending request valid without a new request; Child deletion before release deletes the request and prepared copy and no copy containing deleted Child data is released. Requesting or receiving a DATA_COPY does not resume processing or Specialist access.
- Assignment-scoped conversation is between the Parent and the Specialist assigned to that parent's Child. New CHAT_MESSAGE records require both the active Parent-created assignment and active consent. A Specialist cannot open or access conversations with unrelated Parents or unrelated parent private data.
- ADMIN updates CONFIG_VALUE; refreshes METRIC_MATERIALIZED_VIEW; reviews Specialist admission records; prepares and releases DATA_COPY for a specific Child requested by the authorized Parent, including while that Child's consent is withdrawn and without requiring re-consent, limited to Parent-entitled data through the authorized Admin-controlled Data Copy workflow, and does not create or remove Child → Specialist assignments and creates no all-children or global Specialist scope. Normal Support handling cannot access, inspect, prepare, or expose withdrawn Child data and may explain the Data Copy process only generally. Provider spend and generation records stay admin-only.
- CARE owns only its existing care-domain directory records and never Specialist profiles, access scopes, or assignments. IDENTITY owns base accounts, authentication identity, and Specialist sign-in records. SPEECH owns speech results and never directly writes LEARNING.

### 10.2 Schema and table ownership

Every schema and table has exactly one owner module. Only the owner module may write its tables. Other modules read only through the owner's published query or service interface. Cross-module operations call the owner's service interface and never write another module's tables directly. A single PostgreSQL transaction may coordinate calls from the orchestrating owner module without direct cross-schema writes. The section 6 module table lists each owner's schema contents.

| Schema | Owner module | Tables and data owned | Write rule | Read and cross-module rule |
|---|---|---|---|---|
| `identity` | Identity and Access | Base accounts for all roles including Specialist sign-in, sessions, roles, admin allowlist, PIN hash, elevation state, lockout state | Identity and Access only | Other modules reference account ID read only through Identity and Access interface; no Doctor role or account type |
| `family` | Consent and Family | Parent profiles, normalized phone references, child profiles, consent, deletion requests for one child or the account | Consent and Family only | Ownership, consent, and deletion status read through Consent and Family interface; coordinates deletion |
| `assessment` | Assessment | Questionnaire responses, background answers, fixed items, per-item progress | Assessment only | Specialist and admin views read through Assessment interface; B3 to B8 never exposed to Specialist |
| `learning` | Learning and Practice | Levels, skills, stories, fixed exercises and fixed backup items, reading settings, mascot state, practice sessions, answer events, sync cursors, progress snapshots, active-minute aggregates, summaries | Learning and Practice only | Views read through Learning and Practice interface; sole owner of learning and practice data; Speech Gateway never writes these tables |
| `content` | Question Bank and AI Gateway | Questions, options, answer keys, validations, review state, grouped statistics, child-specific attempt logs, provider spend records, generation operational logs | Question Bank and AI Gateway only | Admin bank views read through Content interface; child attempt log deletion called through Content interface |
| `speech` | Speech Gateway | Speech results with measurement result, `not_measured`, timing metadata, and exercise reference only; no audio | Speech Gateway only | Learning and Practice and views read speech results through Speech Gateway interface; Speech Gateway never writes `learning` tables |
| `care` | Care | Existing care-domain directory records only; no base accounts, roles, Specialist profiles, access scopes, or assignments | Care only | No module reads Specialist profiles or assignments from `care`; `care` never writes `specialist` or child data |
| `specialist` | Specialist | Specialist profiles, configuration, access-scope records, and Parent-created Child → Specialist assignments linked to an `identity` account; no base account, session, or role tables | Specialist only | Other modules read Specialist profile and assignment data through Specialist interface; Admin and Specialist cannot create or remove assignments; no all-children scope |
| `invitations` | Invitations | Invitations and invitation status | Invitations only | Specialist and Admin read invitations through Invitations interface; invitations never create Child → Specialist assignments |
| `messaging` | Messaging and Safety | Conversations, messages, reports, reported evidence, blocks, moderation decisions, scoped to the valid Specialist–Parent relationship created through an assigned Child | Messaging and Safety only | Admin moderation reads reported items through Messaging interface; deletion called through Messaging interface; unrelated parent conversations denied |
| `ratings` | Ratings | Specialist ratings and comments | Ratings only | Specialist module and read views read ratings through Ratings interface |
| `notification` | Notifications | Preferences, consent, notice records, delivery attempts, reminder schedules | Notifications only | Other modules request notices through Notifications interface |
| `admin` | Admin | View metadata, materialized views, data copy requests | Admin only | Refreshes materialized views from published queries; authorized Data Copy workflow assembles Data Copies through owning module read interfaces limited to Parent-entitled data for a specific Child, including when consent is withdrawn and without re-consent; normal Support handling gets no withdrawn Child data |
| `config` | Configuration | Versioned values, feature flags, pricing display config | Configuration only | Other modules read config through Configuration interface; Admin changes values through Configuration interface |

Cross-module operations happen through the owning module interface. Consent and Family coordinates single-child and parent account deletion in one PostgreSQL transaction and calls each owning module's deletion interface for that child or account; each module deletes only its own rows. Admin data copy assembly runs through the authorized Admin-controlled Data Copy workflow for an authorized Parent and specific Child, including when that Child's consent is withdrawn and without requiring re-consent; it calls owning module read interfaces only for Parent-entitled data, releases inside the platform after re-authentication with no email, and does not create a normal Support access path to withdrawn Child data. Re-consent before release keeps the pending request valid without a new request; if the Child is deleted before release, the pending request and prepared copy are deleted and no copy containing deleted Child data is released. Admin materialized view refresh reads published queries and never writes source module tables. Specialist views call owning module read interfaces. Specialist credential-document metadata and private object storage objects are owned by `specialist`; `care` never owns Specialist profiles, access scopes, or assignments. Speech Gateway records speech results only and never writes `learning` tables.

### 10.3 Data retention and deletion

| Data | Active retention and access rule | On single-child deletion | On parent account deletion |
|---|---|---|---|
| Parent account and profile | While account exists | Retained; parent account remains active | Deleted completely |
| Child profiles, consent, questionnaire and background answers, assessment attempts and history, practice events and sessions, progress, skill and exercise performance, speech results, notifications, summaries | While parent account exists. Consent withdrawal stops processing but retains data on the same profile and keeps the assignment stored but inactive for access. Specialist access requires active admission, an active Parent-created Child → Specialist assignment, and active consent; Support child-data access requires active consent | Deleted completely for that child only; other children and parent account remain active | Deleted completely for all children and the parent account |
| Child → Specialist assignments and pending invitations | Parent-created assignments exist while child and parent account exist; access requires the assignment plus active consent. Withdrawal retains the assignment stored but inactive for access and cancels pending invitations; re-consent resumes access under the existing assignment without a new invitation or assignment. Parent revoke ends an assignment; child or account deletion deletes affected assignments; Specialist self-deletion ends assignments for that Specialist | Deleted for that child only | Deleted completely |
| Parent audio praise | Device only, never on server | Removed for affected child by online clear or offline purge on next open or reconnect (FR-61), or parent local delete | Removed by local clear or offline purge (FR-61) |
| Generated questions, options, answer keys, validations | Permanent | Retained without child IDs | Retained without child IDs |
| Child-specific generated question attempt logs | While child profile and account exist | Deleted completely for that child; no anonymized attempt record retained | Deleted completely for all related children; no anonymized attempt record retained |
| Grouped question statistics | Permanent | Retained as counts only, no child identifiers | Retained as counts only, no child identifiers |
| Aggregated AI token usage statistics | Permanent system-level totals by model, optionally by day or month: input tokens, output tokens, requests | Retained only under the non-identifying exception; no user, child, account, content, or other identifier | Retained only under the non-identifying exception; no user, child, account, content, or other identifier |
| Specialist credential documents and review records | Permanent, admin-only | Retained; Specialist data, not child data | Retained; Specialist data, not parent data |
| Specialist account and profile | Identity-owned base account and sign-in while account exists; Specialist-owned profile, configuration, and access-scope records. Self-deletion is a separate flow | Unaffected; Specialist account remains unless it self-deletes | Unaffected; Specialist self-deletion is separate and deletes account, sessions, profile, received ratings, and pending invitations, ends assignments immediately, and retains credential documents and review records |
| Chat messages | While parent account exists and conversation exists. New messages require active Parent-created assignment and active consent. Scoped only to the Parent associated with an assigned Child. When consent is withdrawn (the assignment remains stored but inactive for access), the Parent revokes an assignment, or Specialist self-deletion occurs, chat closes to the Specialist and stays readable to the parent while the parent account exists. Not deleted solely by withdrawal, assignment end, or Specialist self-deletion | Deleted completely for chats related to that child | Deleted completely with parent account |
| Reports and reported evidence | While related child or account exists; no moderation metadata copy outside active application data | Deleted completely for reports and evidence related to that child | Deleted completely with parent account; no moderation metadata copy retained |
| Data copy request, prepared copy, and released in-platform copy | Request remains open while handled for the authorized Parent and specific Child, including when consent is withdrawn and without re-consent; contains only Parent-entitled data; prepared copy deleted after release is acknowledged; normal Support handling cannot access, inspect, prepare, or expose withdrawn Child data | Deleted with the child, including pending request and prepared or released in-platform copy; no Data Copy containing deleted Child data is released after deletion | Deleted with account, including pending request and prepared or released in-platform copies; no Data Copy containing deleted Child data is released after deletion |
| Provider spend and generation operational logs | Auto-deleted after 90 days in PostgreSQL, admin-only, no child IDs or personal data, no separate platform | Not child-scoped; unaffected | Not child-scoped; unaffected |
| General structured application logs and metrics | Separate retention rule from operational logs, no child personal data | Not child-scoped; unaffected | Not child-scoped; unaffected |

Deletion rules:

1. **Single-child deletion.** Online authenticated confirmation with parent re-authentication or step-up starts a server-confirmed transaction that deletes only that child's data: child profile, consent, questionnaire and background answers, assessment attempts and history, practice events and sessions, progress, skill and exercise performance, speech results, Child → Specialist assignments, invitations for that child, chats related to that child, reports and report evidence related to that child, uploaded files, any pending Data Copy request, prepared copy, and released in-platform copy for that child, notifications, summaries, and child-specific generated question attempt logs. Each owning module deletes its own rows through its interface in the same transaction. The parent account, other children, and the parent's unrelated data remain active and unaffected. No deleted record stays in active application stores. No Data Copy containing deleted child data is released after this deletion. Only non-identifiable grouped question statistics, permanent question bank items, Specialist credential documents, Specialist review records, and aggregated AI token usage remain. The server then invalidates active sessions for the affected parent account and local deletion follows section 9.4.
2. **Parent account deletion.** Online authenticated confirmation starts a server-confirmed transaction that deletes all parent and child personal and application data: parent account and sessions, parent profile, child profiles, consent, questionnaire and background answers, assessment attempts and history, practice events and sessions, progress, skill and exercise performance, speech results, notifications, summaries, Child → Specialist assignments, pending invitations, chat messages, reports and report evidence, uploaded files belonging to the parent or child, and data copies, including pending Data Copy requests and prepared or released in-platform copies. No Data Copy containing deleted parent or child data is released after this deletion. Child-specific generated question attempt logs are deleted in the same transaction. No deleted record stays in active application stores. Only system-level aggregated AI token usage by model remains under the non-identifying exception, without user or child identifiers, plus the permanent records listed above. The server then invalidates active sessions and local deletion follows section 9.4.
3. **Consent withdrawal.** Withdrawal does not delete data or end the assignment. Practice and exercises stop immediately and no new processing occurs; pending invitations cancel; the child becomes inaccessible to the Specialist and Support; the existing Parent-created Child → Specialist assignment remains stored but inactive for access; the child data stays stored and unprocessed on the same profile. The parent is shown the deletion action and can delete that child under single-child deletion or give consent again. The Parent may still request and receive a Data Copy for that child while consent is withdrawn without re-consenting, as defined in rule 6; requesting or receiving it does not resume practice, processing, or Specialist access. Re-consent resumes practice on the same child profile, keeps the existing assignment valid, and allows Specialist access to resume using that assignment; a new invitation or assignment is not required solely because consent was withdrawn. Support may continue general account and product assistance without exposing withdrawn child data. Any legal time limit on holding unprocessed data is pending final legal confirmation.
4. **Active Specialist access and Support access.** Specialist access requires an admitted Specialist, an active Parent-created Child → Specialist assignment, and active consent. Parent is the only actor who creates assignments; Admin and Specialist cannot create or remove assignments; there is no all-children or global Specialist scope. A Specialist sees only children currently assigned to them by their Parent and with active consent. Support access to child educational, assessment, practice/progress, speech, questionnaire/background, uploaded files, or evidence data requires active consent and is denied while consent is withdrawn. Parent revoke ends the assignment and access immediately. Consent withdrawal blocks Specialist and Support access while the assignment remains stored but inactive for access. Child or parent account deletion deletes affected assignments; Specialist self-deletion ends that Specialist's access and assignments immediately.
5. **Chat and assignment lifetime.** New chat messages require an active Parent-created Child → Specialist assignment and active consent, and chat is scoped to the valid Specialist–Parent relationship created through the assigned Child. A Specialist cannot open or access chats with unrelated Parents or unrelated parent conversations. When consent is withdrawn, the Specialist loses chat access and the chat closes, remaining readable to the parent while the parent account exists. When an assignment ends by parent revoke or Specialist self-deletion, the chat closes and stays readable to the parent while the parent account exists. Chat messages are deleted only by single-child deletion for chats related to that child or by parent account deletion; withdrawal or assignment end alone does not delete chat.
6. **Data Copy eligibility and lifecycle.** An authorized Parent may request a Data Copy for one specific child from settings after re-authentication whether that child's consent is active or withdrawn. Re-consent is not required before requesting or receiving the Data Copy. Requesting or receiving a Data Copy is Parent access to the Parent's own stored child data; it does not resume child-data processing or Specialist access. The copy contains only data the Parent is entitled to receive under the existing Data Copy policy and does not expand access to Specialist-only or unrelated data. The copy is prepared through the existing authorized Admin-controlled Data Copy workflow and released inside the platform after re-authentication; no email is sent and no audit-log subsystem is added. Normal Support handling cannot access, inspect, prepare, or expose withdrawn child data and may explain the Data Copy process only at a general level; the authorized Data Copy workflow is not a new Support exception or access path. If the child is re-consented while a Data Copy request is pending, the pending request remains valid under the same policy and does not require a new request; re-consent separately restores practice and Specialist access under existing assignment and consent rules. If the child is deleted before the Data Copy is released, the pending request and prepared copy are deleted under single-child deletion; no Data Copy containing deleted child data may be released after deletion, and deletion remains a separate destructive action from consent withdrawal and Data Copy.

Specialist self-deletion uses the same online confirmation and step-up. It deletes the account, sessions, profile, received ratings, and pending invitations, ends access and assignments for that Specialist at once, closes chats and keeps them readable to the parent while the parent account exists, notifies affected parents in the platform, leaves child educational data untouched, and retains Specialist credential documents and review records as admin-only records.

No operational backup or restore system is part of the MVP. Any backup/restore and retention policy is post-MVP and TBD and does not affect MVP design. Legal text stays non-binding, non-final, and not shown to families or stores as final until counsel approves. Provider spend records and generation operational logs are auto-deleted after 90 days. Specialist credential documents, grouped bank questions, and grouped question statistics are permanent. AI token usage statistics are system-level aggregates, not user-level analytics.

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
| AI token usage | Provider responses | System-level aggregates by model: input tokens, output tokens, requests, optionally by day or month; no user or child identifiers; retained after deletion |

Grouped admin success measures are served from PostgreSQL materialized views refreshed on schedule by the worker or on demand, so reporting does not load the practice path. Child-level access, read-only views, and the fewer-than-10 threshold are defined in architecture sections 11.1 and 17 (ADR-012) and this document section 11.3. Grouped success measures without child names stay separate (FR-56). AI token usage statistics are system-level aggregates, not user-level analytics.

## 11. Security and identity design

Trust boundaries are in `System Architecture.md` section 11.1. This section covers internal controls, authorization, and threats.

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
| Step-up for destructive actions | Accepted: fresh Google re-auth or fresh elevation plus explicit confirmation for single-child deletion, account deletion, and admin config changes |
| Specialist admission | Admin reviews documents before admission Confirmed; parents see only admitted Specialists. Proposed statuses `pending`, `admitted`, `rejected`, `suspended`; only `admitted` appear in search and can receive Parent-created assignments |
| Relationship authorization | Proposed: every child data request checks role and relationship: parent ownership, active Parent-created Child → Specialist assignment, active consent, and Specialist admission; Support child-data access requires active consent, and Support may continue general account and product assistance without child data. Parent revoke or consent withdrawal blocks access immediately (Confirmed) |

### 11.3 Authorization model

Rules are Derived from FR-04 to FR-60, architecture section 17 (ADR-012), and this document section 11.3. Enforcement is Proposed.

| Actor | Allowed | Denied |
|---|---|---|
| Parent | Own account, children, questionnaires, progress, summaries, Specialist search, Parent-only create and revoke of a Child → Specialist assignment, consent withdrawal per child, assignment-scoped chat and ratings for the assigned Specialist, notifications, single-child deletion, account deletion, Data Copy request for a specific own Child whether consent is active or withdrawn without re-consenting | Other parents' children, raw bank answers, admin controls or operational records |
| Child context | Active child's practice, assessment, reading settings, mascot, speech, local device data | Parent settings, PIN, Specialist search, chat, admin routes |
| Admin | Specialist admission queue and credential documents, reported messages and ratings, child progress for support only while consent is active, general account and product assistance without withdrawn child data, explaining the Data Copy process to a Parent at a general level, authorized Admin-controlled Data Copy preparation and in-platform release for a specific Child requested by the authorized Parent including when consent is withdrawn and without re-consent (limited to Parent-entitled data), group analytics regardless of size, question review, grouped success measures, config, generation stop and spend controls | Child data while consent is withdrawn except through the authorized Data Copy workflow limited to Parent-entitled data; normal Support handling cannot access, inspect, prepare, or expose withdrawn child data (educational, assessment, practice/progress, speech, questionnaire/background, uploaded files, evidence), chat with parent or child, viewing parent contact details, editing progress, exporting child data from support view, creating or removing Child → Specialist assignments, creating an all-children or global Specialist scope, hiding child-level views behind an anonymized cohort threshold |
| Specialist | Own profile and credential documents, configuration, admitted directory, read-only view of currently Parent-assigned children with active consent (nickname, age, plain questionnaire total, individual questionnaire answers labelled as parent answers, skill results, exercise progress, active minutes, assessment history, learning progress, educational analytics), assignment-scoped chat with the Parent of an assigned child while consent is active, own ratings without parent names | Admin/Specialist assignment or removal of children, all-children or global scope, unassigned or withdrawn-consent children, unrelated Parents or unrelated parent conversations/private data, parent contact details, parent account and authentication/security data, financial data, admin controls, editing or deleting child records, export, background B3 to B8, child audio |

### 11.4 Data protection

Encryption at rest and PIN protection are Confirmed. Secret manager is Accepted. OIDC, session, Argon2id are Accepted. TLS versions, KMS envelope, field-level encryption, log redaction, browser headers are Proposed. No operational backup or restore system is part of the MVP; any backup/restore policy is post-MVP and TBD and does not affect MVP design.

| Layer | Proposed control |
|---|---|
| In transit | TLS 1.2+ external; TLS or private service auth between tiers; HSTS; secure cookies; no child data in query strings |
| At rest | AES-256 for database and object storage; KMS envelope; PostgreSQL short-lived cache table holds cache data only |
| Secrets | Server secret manager, never source control or browser bundles; separate dev, staging, production keys; rotation; leak procedure in `Runbooks.md` |
| Field sensitivity | Phone references and credential metadata in restricted or encrypted columns; Specialist credential documents in private bucket with short-lived signed URLs |
| Logging and tracing | Structured logs, allowlisted fields; redact names, emails, phones, answers, prompts, audio, tokens, sessions; no body logging on auth, speech, sync, chat, AI routes; general logs and metrics have a separate retention rule; provider operational logs auto-deleted after 90 days |
| Browser security | CSP with no inline script, frame ancestors none, HSTS, referrer policy, microphone permission only on speech pages, text output, no third-party analytics in child UI |

### 11.5 AI and content safety

- Fixed server instructions and only the minimized DTO. Child answers, free text, chat, and profile data never enter prompts.
- Strict JSON output rendered as text only. No generated HTML, Markdown, links, or embedded resources. Show only after all checks pass. Rejected candidates never reach child, backup, or provider memory.
- Provider contracts must prohibit training on submitted data and minimize retention where available. Provider logging settings are production readiness checks.
- AI endpoints are internal-only with service auth from Node API. Output logs hold validation outcomes and metadata, not child names or full personal data.

### 11.6 Threat model summary (Proposed)

| Threat | Mitigation |
|---|---|
| Stolen parent session, shared device, or child in parent/admin areas | HttpOnly secure cookie, 30-day expiry, 15-minute PIN elevation, 15-minute lockout after 5 failed tries with progressive backoff, PIN reset only via full re-authentication, device wipe, session revoke, restricted child context, server-side role checks |
| Specialist reaches unassigned or withdrawn child, or credential leak | Admission, active Parent-created assignment, and active consent checks per request; no all-children or global scope; immediate block on revoke or consent withdrawal; read only; no audio or background answers; no unrelated parent contact or conversations; scoped chat only with parent of assigned child; private bucket, short-lived admin signed URLs |
| Prompt injection or unsafe output | Fixed instructions, minimized DTO, strict JSON schema, Arabic and safety checks, text-only rendering, rejected questions never shown or used for backup |
| Personal data leak via AI or logs | Allowlist DTO, AI service without child database access, log and trace redaction, operational logs auto-deleted after 90 days, CI tests failing on prohibited fields |
| Child audio retained by accident | Memory-only service, no storage credentials, body logging off, CI and operational storage and log scans |
| Account deletion leaves data | Single-child and account deletion transactions delete all applicable personal and application data; child attempt logs deleted; only non-identifiable grouped statistics and AI token usage aggregates remain; server deletes first, invalidates sessions, online clients clear local data, and offline devices purge affected data on next open or reconnect before showing cached child data; no backup/restore system in MVP |
| Invitation enumeration or spam | Exact normalized phone match, 10 per day per Specialist, 14-day expiry, neutral response for account and non-account cases, rate limits, reporting. Phones unverified, so wrong or spoofed number can reach wrong account; Product and Security accept residual risk |
| Chat abuse | Active Parent-created assignment plus active consent, scoped to parent of assigned child, deny unrelated parent chats, text only, 2000-character limit, report, block, admin sees reported items only, rate limits |
| Token or secret leak | Server secret manager, environment separation, rotation, least-privilege scopes, secret scanning |
| Insider, admin, or Specialist misuse | Admin allowlist, identity-owned Specialist accounts with admission and role checks, least privilege, simple admin-only production DB access with strong secure credentials, no user or developer direct DB access, privacy reviews, read-only restricted child views only for Parent-assigned children with active consent, no all-children scope, denied withdrawn-consent child data for normal Support handling while the authorized Data Copy workflow is limited to Parent-entitled data for the requesting Parent, grouped views without child names, normal security logs separate from any user-access tracking |

## 12. Reliability and error handling

Resilience principles and confirmed continuity requirements are in architecture section 12. This section defines failure behavior and retries. No operational backup or restore system is part of the MVP.

### 12.1 Failure handling matrix (Proposed)

| Failure | Child experience | Parent, Specialist, admin | Recovery |
|---|---|---|---|
| Primary model timeout or error | Prefetched or bank question, no technical error | No visible impact | Fallback model, circuit breaker, retry later |
| Primary validation failure | Normal flow | Admin sees validation metrics | Retry once, fallback model, then bank or backup |
| Both models unavailable | Approved bank then fixed backup, no error | Alert and metrics | Practice continues; backfill when providers return |
| Spend reaches 100% or admin stops generation | Bank and fixed backup | Admin alert or stopped state | Raise cap or wait for new month, or re-enable after review |
| AI service unavailable | Bank then fixed backup | Alert | Restart; circuit breaker prevents storm |
| Speech unavailable or low confidence | Neutral feedback, `not_measured`, move on | Metric shows not-measured rate | Retry future items; never mark wrong |
| API offline or network loss | Practice continues locally, answers queue in outbox | Parent features unavailable with retry message | Batch sync with idempotency when online |
| PostgreSQL primary failure | Local session continues until sync attempt | Temporary retryable errors on new requests | Database outage until service is restored or repaired; no operational backup or restore system in MVP; retry sync when available; HA standby, PITR, and backup/restore are post-MVP TBD |
| Push provider down | No child impact | Parent still sees in-platform copy | Deliver later or rely on record |
| Worker backlog | No child impact | Reminder, summary, or materialized view refresh may be delayed | Priority queue, worker retries, durable jobs; admin reports remain available from the last refresh; Worker has no AI generation role |
| Specialist credential storage unavailable | No child impact | Specialist review paused | Admission blocked until storage healthy |
| Deletion while offline | Deletion not started | UI explains confirmation needs connectivity | Retry when online. After server deletion, an offline device cannot be wiped remotely while offline; it purges affected local data, praise audio, and pending outbox events on next open or reconnect before showing cached child data and never uploads old outbox events |

### 12.2 Backup and restore scope (post-MVP)

There is no operational backup or restore system in the MVP. RPO, RTO, backup retention, and restore procedures are not defined for the MVP and are post-MVP TBD. No deletion ledger, deletion manifest, restore reconciliation system, or backup-specific suppression mechanism is part of the MVP. Authoritative single-child deletion, parent account deletion, session invalidation, and client local purge under sections 9.4 and 10.3 are the MVP behavior. Any future backup or restore design is post-MVP and does not affect the MVP implementation.

## 13. Performance and capacity design

Confirmed service targets are in architecture section 13.1. This section covers capacity and validation.

### 13.1 Confirmed service targets

See `System Architecture.md` section 13.1.

### 13.2 Capacity approach (not a numerical commitment)

Baseline is 50 concurrent users. Design allows growth without re-architecture, but no growth multiple is promised or tested as an acceptance criterion.

- API is stateless on the single server behind Nginx; capacity grows by vertical sizing.
- PostgreSQL uses connection pooling and indexes on child, session, sync cursor, and question bank filters. No operational backup or restore system is in the MVP; HA standby and PITR are deferred post-MVP.
- PostgreSQL tables and row locks provide job queue and rate-limit counters, and a short-lived cache table with expiry in PostgreSQL provides the application cache. Valkey is deferred.
- Generation is prefetched through direct Node API to FastAPI calls and is not a Worker job or queued job. Normal non-generation API latency excludes generation wait; non-generation API target still applies.
- Static assets and app shell use cache headers and immutable hashed names, served by Nginx. Large append-only tables can use time partitioning. Grouped admin metrics are served from PostgreSQL materialized views refreshed on schedule by the worker or on demand so reporting does not load the practice path.

### 13.3 Load and performance validation (Proposed process)

Before launch and after major change:

1. Load test normal API at 50 concurrent users; assert p95 under 1 second for non-generation routes.
2. Measure prefetch hit rate, 8-second attempt timeouts, 10-second wait outcomes, fallback rates.
3. Test sync bursts from many devices after simulated network outage.
4. Test single-child and account deletion with one online client and one offline client, including session invalidation, local purge on next open or reconnect, praise audio, and old outbox rejection.
5. Test child UI on low-end devices and slow networks with RTL Arabic content.

No backup or restore drill applies because no operational backup/restore system is part of the MVP.

## 14. Observability design

Observability principles and operational log requirements are in architecture section 14. This section defines telemetry, dashboards, alerts. Runbooks are in `Runbooks.md`.

### 14.1 Telemetry (Proposed)

- MVP uses structured logs and basic metrics with shared request ID. Full OpenTelemetry stack deferred.
- Personal data redaction runs before log and trace export. Prohibited fields: child names, parent emails, phones, chat content, answers, audio, prompts, tokens, provider keys.
- Client errors are collected without child identifiers; session and child references removed.
- Normal application, security, error, and operational logs are not a user-access audit trail.
- The 90-day scheduled deletion applies only to admin-only provider spend records and generation operational logs (Decision 21); they are auto-deleted after 90 days. General structured application logs and metrics follow a separate retention rule. Child-specific attempt logs are deleted with the child or parent account. System-level aggregated AI token usage by model (input tokens, output tokens, requests) has no user or child identifiers and remains after child or account deletion.

### 14.2 Dashboards and alerts (Proposed)

| Area | Metrics | Proposed alert |
|---|---|---|
| API health | Request rate, error rate, p50 and p95 latency, saturation | Error spike, p95 regression |
| Sync | Outbox depth proxy, sync failure rate, batch latency | Sync failure above threshold |
| Generation | Requests, validation pass rate, primary retry rate, fallback rate, timeout rate, wait-budget expiries | Provider outage, validation anomaly, fallback spike |
| AI cost | Spend per provider, percent of 15 USD cap, child quotas hit | Alert at 50% and 80%, hard stop at 100% |
| Speech | Attempt rate, not-measured rate, latency | Spike in `not_measured` or failures |
| Practice continuity | Bank and fixed backup serve rate | Elevated backup serve rate |
| Database | Connections, slow queries, storage | Capacity alerts |
| Security | Auth failures, PIN lockouts, report rate, blocked actions | Anomaly detection and security review |
| Operational log retention | Provider operational log age and scheduled deletion job result | Deletion job failure alerts Engineering |

## 15. Deployment and delivery design

Environment topology and deployment boundaries are in architecture section 15. This section defines OCI topology and delivery pipeline.

### 15.1 Environment topology

See `System Architecture.md` section 15.1.

### 15.2 Accepted OCI hosting in Riyadh with single server and Nginx

- Hosting is OCI in Riyadh. Legal wording still needs final legal review.
- Ingress: Nginx on the single server for TLS termination, static assets, and reverse proxy to the local Node API only. The Node API calls FastAPI directly on the private network with service authentication for generation and speech. FastAPI and the worker have no public route. The worker runs defined background jobs only and does not call FastAPI or AI providers.
- Clients call only the Nginx origin. No cross origin API and no CORS for FastAPI.
- API, worker, and FastAPI run as containers on an internal container network on the single server, with no published ports. Nginx is the only public entry point and also serves static assets. The firewall allows only 80 and 443 inbound.
- PostgreSQL private. No operational backup or restore system is in the MVP. HA standby, PITR, backup/restore, RPO, and RTO are post-MVP TBD.
- PostgreSQL hosts the short-lived cache table alongside the job queue and rate limits. Valkey is deferred. Private object storage bucket for Specialist credential documents, public access blocked.
- Secret manager stores provider keys, database credentials, signing keys, service tokens. Network rules allow only required service ports and provider endpoints through a controlled egress path.
- Centralized logging and monitoring with a separate retention rule and no child personal data (Proposed). Provider spend and generation logs: PostgreSQL, admin-only, auto-deleted after 90 days.

### 15.3 Delivery pipeline and release controls (Proposed)

Flow: PR -> CI (lint, typecheck, unit tests, basic SAST, dependency scan, secret scan, migration check) -> build container and frontend assets -> deploy staging -> E2E, privacy tests, load smoke, accessibility and RTL checks -> release approval -> restart-based deploy to production -> smoke, performance target, and fallback checks -> manual rollback on regression.

- Migrations use expand-and-contract for safe rollback.
- Feature flags gate risky behavior: new provider routing, notification changes, speech calibration, future pricing display.
- Config changes are validated against allowed bounds before activation.
- MVP CI: lint, typecheck, unit tests, dependency and secret scans, migration check, basic SAST if available. Deferred: SBOM, image signing, automated rollback.
- Rollback is manual via documented procedure when smoke checks or confirmed performance target fails.
- Production database access: authorized admins only, strong credentials stored securely, restricted; no regular user or developer direct access, no break-glass or JIT.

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
| `specialist.invitationsPerDay` | 10 | FR-43 |
| `specialist.invitationExpiryDays` | 14 | FR-43 |
| `chat.maxMessageCharacters` | 2000 | FR-45 |
| `rating.commentMaxCharacters` | 500 | FR-46 |
| `activeDay.timezone` | Africa/Cairo, boundary 04:00 to 04:00 | FR-56 |
| `analytics.anonymizedMinCohortSize` | 10, only for anonymized or aggregated analytics where individual children cannot otherwise be identified; never restricts admin child progress views or specialist read only educational views | FR-56, architecture section 17 (ADR-012) |

## 17. Open implementation items

Tracked in `System Architecture.md` section 19:

- Speech: engine, audio caps, and accuracy thresholds after human testing.
- API contract and eventual OpenAPI spec.
- Final legal wording approval with counsel and review of Proposed ADRs 005, 006, 007, 008.
- Legal time limit on holding unprocessed data after consent withdrawal.

Deferred, not open, post-MVP TBD:

- HA standby and PITR.
- Operational backup and restore system, including backup retention policy. Not part of MVP and not an open MVP release item.
- Valkey short-lived cache.
- Full OpenTelemetry.
- SBOM, image signing, and automated rollback.
