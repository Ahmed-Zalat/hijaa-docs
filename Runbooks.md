# Hijaa, Operational Runbooks

Version 0.3.0, Draft for operations review
Aligned with System Architecture v0.13.0
Date: December 19, 2026
Status: Draft. Proposed until tested in staging.

## Control

| Item | Value |
|---|---|
| Owner | Hijaa Operations |
| Audience | Engineering, Operations, Security, Product |
| Scope | MVP incidents and recovery tasks |
| Sources | `System Architecture.md`, `SRS.md` |
| Change process | Test in staging, record result, update version |
| Data rule | Never copy child names, answers, audio, chat, phone numbers, or provider keys into incident notes, tickets, screenshots, or chat |

## How to use

1. Confirm incident, assign one owner. Open a record with runbook ID, start time in UTC, short description, no personal data.
2. Use least privilege. Production database access is limited to authorized admins.
3. Follow steps in order. If a step fails, stop and escalate to Engineering and Security.
4. Record result, evidence, end time. Update the runbook if a step was unclear or wrong.
5. When a second authorized admin is available, ask them to review destructive steps first.

## Runbook index

| ID | Runbook | Trigger | Owner |
|---|---|---|---|
| RB-01 | Restore PostgreSQL from backup | Data loss, corruption, failed migration, restore drill | Operations with Engineering |
| RB-02 | Rotate leaked AI provider key | Suspected or confirmed key exposure | Security with Engineering |
| RB-03 | Stop AI generation or handle spend alert | Spend 50%, 80%, 100%, unsafe output, provider incident | Engineering with Product |
| RB-04 | Revoke doctor and remove links | Safety report, admission decision, credential issue | Operations with Product |
| RB-05 | Handle account deletion request | Parent request or support escalation | Operations with Engineering |
| RB-06 | Handle suspected account compromise or PIN attack | Unusual sign-in, PIN lockouts, parent report, admin alert | Security with Operations |
| RB-07 | Verify no child audio in logs, storage, backups | Release check, privacy incident, logging change | Security with Engineering |
| RB-08 | Rebuild grouped progress, materialized views, and success measures | Metric mismatch, projection bug, stale materialized view, migration, admin request | Engineering |

## RB-01 Restore PostgreSQL from backup

Before: declare incident, record last known good time, confirm backup location and encryption access, do not restore over primary, RPO and RTO are TBD, record actual data loss window.

1. Stop Nginx, then stop the local API and worker processes directly on the host to stop public traffic and writes.
2. Pick latest encrypted automated backup from separate backup storage.
3. Create new PostgreSQL in private data subnet with same engine version and encryption.
4. Restore backup. PITR is deferred, so use basic restore.
5. Check migrations, key table counts, audit insert-only role, expected extensions.
6. Point database secret in secret manager to new instance.
7. Start API and worker, then Nginx.
8. Smoke test: parent sign-in, child practice read, sync write, admin audit write, generation fallback.
9. Send traffic through Nginx; watch errors, latency, sync failures, audit write failures.
10. Keep old instance isolated until review, then destroy per data policy.

**Verify:** API and worker healthy; idempotent sync succeeds; audit writes succeed; no child data in logs or notes.
**If it fails:** Stop, escalate to Engineering and Security. Keep backup and failed instance. Restore again to a new instance if incomplete.

## RB-02 Rotate leaked AI provider key

1. Confirm provider and environment. Never paste the key into the incident record.
2. Open incident, restrict secret manager access.
3. In provider console, revoke exposed key and create replacement with minimum scope.
4. Store replacement in secret manager, update version.
5. Restart or reload AI service and worker to read new secret.
6. Verify normal generation works and old key fails.
7. Check provider usage and spend for abuse using admin-only operational logs.
8. If abuse confirmed, contact provider, lower spend cap, review affected environment.
9. Record rotation time and provider incident reference. Never record key value.

**Verify:** New key works; old key fails; spend and usage return to expected range.
**If it fails:** Keep old key revoked. If generation must stop, use RB-03. Escalate to Security and provider account owner.

## RB-03 Stop AI generation or handle spend alert

1. At 100%, confirm generation stopped and children get approved bank or fixed backup questions.
2. At 50% or 80%, review spend trend, quota use, validation pass rate, fallback rate, provider status, and admin-only operational logs (auto-deleted after 90 days).
3. To stop generation, turn on admin kill switch in config.
4. Verify practice continues with bank then fixed backup, with no technical error for child.
5. Check AI service, provider status, circuit breaker, queue depth, recent config changes.
6. If cause is spend, do not raise cap without Product and Engineering approval.
7. Fix cause, re-enable generation after review.
8. Watch generation success, fallback rate, spend for first hour.

**Verify:** Generation resumes or stays stopped as intended; fallback rate normal; spend below cap.
**If it fails:** Keep generation stopped. Escalate to Engineering and Product. Use approved bank and fixed backup until fixed.

## RB-04 Revoke doctor and remove links

1. Confirm reason and operator admin authority.
2. Suspend doctor in admin area. Removes doctor from public directory and blocks new links.
3. Revoke every active link for the doctor.
4. Confirm doctor endpoints deny access and session is revoked or expires on next request.
5. Preserve audit records, credential documents, and reported evidence until account deletion. Never delete permanent records.
6. Notify affected parents in-platform. No child data in notice or push text.
7. Record decision and reason code in audit log.

**Verify:** Doctor absent from search; cannot read linked child progress; links inactive; audit entries exist.
**If it fails:** Escalate to Engineering and Security. Keep doctor suspended while investigating.

## RB-05 Handle account deletion request

1. Verify parent identity and confirm request.
2. Explain deletion needs online authenticated confirmation. Support must not bypass.
3. Guide parent through in-app deletion with fresh Google re-auth or PIN elevation.
4. Confirm server accepted request and cascade covers child profiles, consent, practice data, child-specific attempt log anonymization, chat, reports, notifications, local device data.
5. Confirm audit event exists with no child name.
6. Parent keeps app online until server confirmation, then local wipe finishes.
7. If offline, retry when connectivity returns. Deletion never starts offline.
8. Backups expire within 30 days. If restored before expiry, reapply deletion after restore.
9. Record only deletion request ID and completion time.

**Verify:** Child profiles and child-scoped data deleted; child-specific attempt logs anonymized by stripping child identifiers while anonymized attempt metrics remain; chat and reported evidence deleted with account; only non-content moderation metadata remains in audit; audit event exists; local wipe confirmed or scheduled; backup expiry within 30 days.
**If it fails:** Escalate to Engineering and Security. Never delete rows manually or restore deleted data except for disaster recovery; reapply deletion after any restore.

## RB-06 Handle suspected account compromise or PIN attack

1. Confirm signal and account. No parent contact details in incident record.
2. Revoke all active sessions for account.
3. Require fresh Google sign-in.
4. Keep PIN lockout counters durable. Temporary lockout lasts 15 minutes after 5 consecutive failed attempts, with progressive backoff on repeated lockouts.
5. Review audit events: admin child access, doctor links, chat, reports, config changes.
6. If PIN may be compromised, have the parent reset the PIN only through full account re-authentication with fresh Google sign-in. Do not invent a bypass.
7. Notify parent in-platform. There is no email provider in MVP.
8. If admin account involved, remove from allowlist, rotate affected secrets, review audit records.
9. Record incident without personal data.

**Verify:** Old sessions fail; new sign-in works; 15-minute lockout and progressive backoff state are recorded; any PIN reset required full account re-authentication; no unauthorized admin or doctor actions after revoke; parent can reach support in-platform.
**If it fails:** Escalate to Security and Engineering. Keep account locked until identity verified.

## RB-07 Verify no child audio in logs, storage, backups

1. Search object storage for audio MIME types and extensions.
2. Search database schema for audio columns or binary payloads. Expected: none.
3. Search logs, traces, error reports for audio bodies, base64 audio, multipart bodies, speech route body logging.
4. Confirm AI and speech service has no storage credentials and processes audio in memory only.
5. Check backups for audio artifacts.
6. If found, isolate affected store, delete audio, rotate exposed credentials, open privacy incident.
7. Confirm provider operational logs hold no child data and are the only records auto-deleted after 90 days; general structured application logs and metrics follow a separate retention rule.
8. Record evidence without copying audio.

**Verify:** No child audio in storage, logs, traces, backups; speech routes do not log bodies; speech service has no persistent storage path.
**If it fails:** Escalate to Security and Product immediately. Preserve only minimum evidence.

## RB-08 Rebuild grouped progress and success measures

1. Confirm scope and reason.
2. Confirm recent database backup exists.
3. Run idempotent rebuild job for derived progress and grouped success measures, and rebuild or refresh PostgreSQL materialized views on schedule through the worker or on demand.
4. Do not modify immutable practice events or audit records.
5. Verify star monotonicity, active minutes, grouped counts, materialized view counts match source events, and no child names in grouped views.
6. Record job ID, start time, end time, result, and materialized view refresh time.
7. If counts still mismatch, stop and escalate.

**Verify:** Progress, grouped measures, and materialized views match source events; stars never decrease; active minutes use 04:00 to 04:00 Cairo day; grouped views have no child names.
**If it fails:** Stop job. Escalate to Engineering. Never edit derived rows by hand without documented correction.

## After any runbook

Confirm service healthy and trigger resolved. Record end time, actions, evidence. Remove temporary access or config. Update runbook if a step was unclear or wrong. Add short post-incident note with no child identifiers or personal data.
