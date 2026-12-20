# Hijaa, Operational Runbooks

Version 0.7.0, Draft for operations review
Aligned with System Architecture v0.17.0
Date: December 20, 2026
Status: Draft. Proposed until tested in staging.

## Control

| Item | Value |
|---|---|
| Owner | Hijaa Operations |
| Audience | Engineering, Operations, Security, Product |
| Scope | MVP incidents and operational tasks |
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
| RB-01 | Retired in MVP | No operational backup or restore system in MVP; backup and restore are post-MVP TBD | Not applicable |
| RB-02 | Rotate leaked AI provider key | Suspected or confirmed key exposure | Security with Engineering |
| RB-03 | Stop AI generation or handle spend alert | Spend 50%, 80%, 100%, unsafe output, provider incident | Engineering with Product |
| RB-04 | Revoke Specialist access | Safety report, admission decision, credential issue, Specialist review | Operations with Product |
| RB-05 | Handle parent or Specialist account deletion request | Parent or Specialist request, or support escalation | Operations with Engineering |
| RB-06 | Handle suspected account compromise or PIN attack | Unusual sign-in, PIN lockouts, parent report, admin alert | Security with Operations |
| RB-07 | Verify no child audio in logs and storage | Release check, privacy incident, logging change | Security with Engineering |
| RB-08 | Rebuild grouped progress, materialized views, and success measures | Metric mismatch, projection bug, stale materialized view, migration, admin request | Engineering |
| RB-09 | Handle parent data copy request | Parent request from settings, including while the child's consent is withdrawn | Operations with Engineering |
| RB-10 | Handle consent withdrawal for one child | Parent request or support escalation | Operations with Product |
| RB-11 | Handle single-child deletion request | Parent request from settings or support escalation | Operations with Engineering |

RB-01 is retired in the MVP. No operational backup or restore system is part of the MVP; backup and restore are post-MVP and TBD.

## RB-02 Rotate leaked AI provider key

1. Confirm provider and environment. Never paste the key into the incident record.
2. Open incident, restrict secret manager access.
3. In provider console, revoke exposed key and create replacement with minimum scope.
4. Store replacement in secret manager, update version.
5. Restart or reload the AI service only to read new secret. The worker does not call FastAPI or AI providers and does not need the provider key reloaded.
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
5. Check FastAPI service, provider status, circuit breaker, generation failure rate, recent config changes. The Node API calls FastAPI directly; no generation queue or Worker AI path exists.
6. If cause is spend, do not raise cap without Product and Engineering approval.
7. Fix cause, re-enable generation after review.
8. Watch generation success, fallback rate, spend for first hour.

**Verify:** Generation resumes or stays stopped as intended; fallback rate normal; spend below cap.
**If it fails:** Keep generation stopped. Escalate to Engineering and Product. Use approved bank and fixed backup until fixed.

## RB-04 Revoke Specialist access

1. Confirm reason and operator admin authority. This is access revocation and suspension for a Specialist; it does not create or remove Child → Specialist assignments.
2. Suspend the Specialist profile in the admin area. Remove the Specialist from the public directory, block Specialist invitations, make the Specialist ineligible for new Parent-created assignments, and deny Specialist access. Admin does not create or remove Child → Specialist assignments.
3. Revoke all active sessions for the Specialist and confirm any active chat is closed to the Specialist while remaining readable to the parent while the parent account exists.
4. Confirm Specialist endpoints deny child educational and assessment data, parent private data, authentication/security data, financial data, and chat for unrelated parents. Existing Parent-created Child → Specialist assignments remain stored but cannot grant access while the Specialist account is suspended.
5. Preserve Specialist credential documents and review records as permanent admin-only records, and preserve reported evidence until the related child or parent account is deleted. Never delete permanent records.
6. Notify affected parents in-platform. No child data in notice or push text.
7. Record the decision and reason code in the Specialist admin record.

**Verify:** Specialist absent from search; sessions revoked; Specialist denied all child data and chat access; no assignment created or removed by Admin; existing assignments cannot grant access while suspended; decision recorded.
**If it fails:** Escalate to Engineering and Security. Keep the account suspended while investigating.

## RB-05 Handle parent or Specialist account deletion request

1. Confirm account type and identity. Parent account deletion needs parent identity. Specialist deletion needs fresh Google re-authentication.
2. Explain deletion needs online authenticated confirmation. Support must not bypass.
3. Guide the parent or Specialist through in-app deletion with fresh Google re-authentication or PIN elevation.
4. For a parent, confirm the server accepted the request and the deletion cascade covers the parent account and profile, child profiles, consent, questionnaire and background answers, assessments, practice data, progress, skill and exercise performance, speech results, Child → Specialist assignments, pending invitations, chat messages, reports and report evidence, uploaded files belonging to the parent or child, data copies including any pending Data Copy request and prepared or released in-platform copy, notifications, summaries, and child-specific generated question attempt logs. Child-specific attempt logs are deleted, not anonymized. No Data Copy containing deleted parent or child data is released after deletion.
5. Confirm the server completed authoritative deletion first and invalidated active sessions for the affected parent account. Every online client or device that receives the deletion or session invalidation clears affected local IndexedDB and local data, including locally stored praise audio and pending outbox events.
6. A device that is offline at deletion cannot be remotely wiped while offline. When it next opens or reconnects, confirm it validates current session, account, and child state before showing cached child data, detects that the account was deleted, clears affected local data, praise audio, and pending outbox events, never uploads old outbox events, and does not allow the deleted account to be used from stale local data. No device inventory is required.
7. For a Specialist, confirm the account, sessions, profile, received ratings, and pending invitations are deleted, access and assignments for that Specialist end immediately, chats close and stay readable to the parent while the parent account exists, affected parents are notified in the platform, and child data is untouched. Specialist credential documents and review records remain admin-only.
8. If deletion is requested offline, retry when connectivity returns. Deletion never starts offline.
9. Record only the deletion request ID and completion time in operations notes, with no personal data.

**Verify:** Parent: all parent and child personal and application data deleted from active systems; child-specific attempt logs deleted; assignments, chat and report evidence deleted; pending Data Copy requests and prepared or released in-platform copies deleted and no Data Copy containing deleted parent or child data released; no moderation metadata copy remains; only system-level aggregated AI token usage by model (input tokens, output tokens, requests) with no user or child identifiers remains; permanent bank questions and grouped question statistics remain; no deleted account data in active stores; online clients cleared and offline clients purge on next open or reconnect without uploading old outbox events. Specialist: account, profile, ratings, pending invitations, and access end; chats closed and readable to the parent; affected parents notified; child data unchanged; credential documents and review records retained admin-only.
**If it fails:** Escalate to Engineering and Security. Never delete rows manually. There is no operational backup or restore system in MVP, so do not attempt a restore or deletion reapplication procedure.

## RB-06 Handle suspected account compromise or PIN attack

1. Confirm signal and account. No parent contact details in incident record.
2. Revoke all active sessions for account.
3. Require fresh Google sign-in.
4. Keep PIN lockout counters durable. Temporary lockout lasts 15 minutes after 5 consecutive failed attempts, with progressive backoff on repeated lockouts.
5. Review normal security and error logs for unusual sessions and admin activity. These logs are not a user-access audit trail and hold no child data.
6. If PIN may be compromised, have the parent reset the PIN only through full account re-authentication with fresh Google sign-in. Do not invent a bypass.
7. Notify parent in-platform. There is no email provider in MVP.
8. If admin account involved, remove from allowlist, rotate affected secrets, review security logs.
9. Record incident without personal data.

**Verify:** Old sessions fail; new sign-in works; 15-minute lockout and progressive backoff state are recorded; any PIN reset required full account re-authentication; no unauthorized admin or Specialist actions after revoke; parent can reach support in-platform.
**If it fails:** Escalate to Security and Engineering. Keep account locked until identity verified.

## RB-07 Verify no child audio in logs and storage

1. Search object storage for audio MIME types and extensions.
2. Search database schema for audio columns or binary payloads. Expected: none.
3. Search logs, traces, error reports for audio bodies, base64 audio, multipart bodies, speech route body logging.
4. Confirm AI and speech service has no storage credentials and processes audio in memory only.
5. If found, isolate affected store, delete audio, rotate exposed credentials, open privacy incident.
6. Confirm provider operational logs hold no child data and are the only records auto-deleted after 90 days; general structured application logs and metrics follow a separate retention rule.
7. Record evidence without copying audio.

**Verify:** No child audio in storage, logs, or traces; speech routes do not log bodies; speech service has no persistent storage path.
**If it fails:** Escalate to Security and Product immediately. Preserve only minimum evidence.

No operational backup or restore system is part of the MVP. If a backup system is added post-MVP, extend this runbook to check backup artifacts before launch.

## RB-08 Rebuild grouped progress, materialized views, and success measures

1. Confirm scope and reason.
2. Run idempotent rebuild job for derived progress and grouped success measures, and rebuild or refresh PostgreSQL materialized views on schedule through the worker or on demand.
3. Do not modify immutable practice events.
4. Verify star monotonicity, active minutes, grouped counts, materialized view counts match source events, and no child names in grouped views.
5. Record job ID, start time, end time, result, and materialized view refresh time.
6. If counts still mismatch, stop and escalate.

**Verify:** Progress, grouped measures, and materialized views match source events; stars never decrease; active minutes use 04:00 to 04:00 Cairo day; grouped views have no child names.
**If it fails:** Stop job. Escalate to Engineering. Never edit derived rows by hand without documented correction.

## RB-09 Handle parent data copy request

1. Confirm the parent identity and the one child scope. Confirm the parent is authorized for that child. No parent contact details or child data in the request record.
2. Confirm the parent used the in-app request in settings and completed re-authentication. The request is valid whether the child's consent is active or withdrawn; re-consent is not required before requesting or receiving the Data Copy.
3. Confirm the work is the authorized Admin-controlled Data Copy workflow, not normal Support handling. Normal Support handling must not access, inspect, prepare, or expose a withdrawn child's data; Support may explain the Data Copy process only at a general level. Do not create a new Support exception.
4. Confirm the child has not been deleted since the request. If the child was deleted, stop and follow RB-11: the pending request and prepared copy are deleted with that child, and no Data Copy containing deleted child data may be released.
5. If the child was re-consented before release, continue the same pending request under the same Data Copy policy. Do not require a new request because of re-consent. Re-consent separately restores practice and Specialist access under existing assignment and consent rules; requesting or receiving a Data Copy does not resume processing or Specialist access.
6. Assemble the copy from platform records only, limited to data the parent is entitled to receive under the existing Data Copy policy: child profile, consent, questionnaire answers, assessment and practice results, progress, summaries, and Specialist assignment and chat metadata. Do not include other children, parent account data, Specialist-only data, unrelated data, or provider operational logs.
7. Release the copy inside the platform to the authorized parent only after re-authentication. Do not send it by email.
8. Record only the request ID and release time in operations notes. Do not copy child data into tickets or notes and do not create an audit-log subsystem.
9. Delete the prepared copy once the parent acknowledges release or the release session ends; do not keep released copies.

**Verify:** Parent can download the copy in the platform after re-authentication whether consent is active or withdrawn, without re-consent; no email is sent; the copy contains only data the parent is entitled to receive for the requested child; normal Support handling did not access, inspect, prepare, or expose withdrawn child data and only explained the process generally; re-consent before release kept the request valid without a new request; when the child was deleted before release, the pending request and prepared copy were deleted and no copy containing deleted child data was released; prepared copy is deleted after release.
**If it fails:** Stop and escalate to Engineering and Security. Do not release a partial copy or send it outside the platform. Do not release any copy containing deleted child data or grant Support access to withdrawn child data.

## RB-10 Handle consent withdrawal for one child

1. Confirm parent identity and the one child affected. No child name in the incident record.
2. Confirm the parent withdrew consent in settings after re-authentication.
3. Confirm the server stopped practice and exercises, stopped new processing, cancelled pending invitations, and made the child inaccessible to the Specialist and normal Support handling. Confirm Support can continue general account and product assistance without exposing withdrawn child data and may explain the Data Copy process only at a general level. Normal Support handling must not access, inspect, prepare, or expose withdrawn child data. Do not end or delete the existing Child → Specialist assignment; it remains stored but inactive for access while consent is withdrawn.
4. Confirm the deletion action is shown to the parent. Do not delete child data unless the parent confirms deletion with step-up re-authentication. Withdrawal alone does not delete data, and deletion remains separate from Data Copy.
5. Confirm the Parent can still request and receive a Data Copy for that child under RB-09 without re-consenting. Data Copy is Parent access to the Parent's own stored child data; it does not resume processing or Specialist access. The copy is prepared through the authorized Admin-controlled Data Copy workflow, limited to Parent-entitled data, and released in-platform after re-authentication with no email.
6. Confirm chat is closed to the Specialist while withdrawn and stays readable to the parent while the parent account exists. New chat messages require both an active assignment and active consent.
7. If the parent gives consent again, confirm practice resumes on the same child profile. The existing Child → Specialist assignment remains valid and Specialist access can resume based on that existing assignment. A new Specialist invitation or assignment is not required solely because consent was withdrawn. If a Data Copy request is pending, it remains valid without a new request; re-consent separately restores practice and Specialist access.
8. Data stays unprocessed while consent is withdrawn. Any legal time limit on holding it is pending final legal confirmation. Escalate to Product and Legal if asked to retain or delete beyond the documented flow.
9. If deletion is confirmed, follow RB-11 for single-child deletion. Do not follow RB-05, which is parent account deletion. If a Data Copy was requested before deletion and not yet released, deletion stops its release.

**Verify:** Practice stopped; no new processing; pending invitations cancelled; child inaccessible to Specialist and normal Support handling; Support can continue general account and product assistance without withdrawn child data and may explain Data Copy generally; assignment retained stored but inactive; deletion remains available; withdrawal does not delete data by itself; child data unprocessed; Parent can request/receive Data Copy without re-consent through authorized workflow limited to Parent-entitled data with no email and no Support access; chat closed to Specialist and readable to parent; on re-consent practice resumes on same profile and existing assignment can restore Specialist access without a new invitation or assignment solely because of withdrawal, and a pending Data Copy request remains valid without a new request; if child deleted before Data Copy release, no copy containing deleted child data is released.
**If it fails:** Keep practice stopped for that child, keep Specialist and normal Support access blocked, do not end or delete the assignment for withdrawal, keep the authorized Parent Data Copy path under RB-09 without granting Support access, and escalate to Engineering, Product, and Security.

## RB-11 Handle single-child deletion request

1. Confirm parent identity and the one child affected. Confirm the request is for that child only, not the parent account. No child name in the request record.
2. Confirm the parent used the in-app deletion action with fresh Google re-authentication or PIN elevation. Support must not bypass.
3. Confirm the server accepted the request and the deletion covers only that child's personal and application data: child profile, consent, questionnaire and background answers, assessments, practice data, progress, skill and exercise performance, speech results, Child → Specialist assignments, invitations, chats related to that child, reports and report evidence related to that child, uploaded files, any pending Data Copy request, prepared copy, and released in-platform copy for that child, notifications, summaries, and child-specific generated question attempt logs. Child-specific attempt logs are deleted, not anonymized. No Data Copy containing deleted child data is released after deletion.
4. Confirm the parent account and other children remain active and unaffected. Do not delete parent account data or data belonging to other children.
5. Confirm the server completed authoritative deletion first and invalidated active sessions for the affected parent account. Every online client or device that receives the deletion or session invalidation clears affected local IndexedDB and local data for the deleted child, including locally stored praise audio and pending outbox events for that child.
6. A device that is offline at deletion cannot be remotely wiped while offline. When it next opens or reconnects, confirm it validates current session, account, and child state before showing cached child data, detects that the child was deleted, clears that child's local data, praise audio, and pending outbox events, never uploads old outbox events for the deleted child, and does not allow the deleted child to be used from stale local data. No device inventory is required.
7. If deletion is requested offline, retry when connectivity returns. Deletion never starts offline.
8. Record only the deletion request ID, affected child reference, and completion time in operations notes, with no personal data.

**Verify:** Only that child's personal and application data is deleted from active systems, including that child's Specialist assignments, invitations, chats, reports, and pending Data Copy request and prepared or released in-platform copies; no Data Copy containing deleted child data is released after deletion; parent account and other children remain active and unaffected; no moderation metadata copy remains; only system-level aggregated AI token usage by model with no user or child identifiers remains; permanent bank questions and grouped question statistics remain; online clients cleared for that child and offline clients purge on next open or reconnect without uploading old outbox events.
**If it fails:** Escalate to Engineering and Security. Never delete rows manually. There is no operational backup or restore system in MVP, so do not attempt a restore or deletion reapplication procedure.

## After any runbook

Confirm service healthy and trigger resolved. Record end time, actions, evidence. Remove temporary access or config. Update runbook if a step was unclear or wrong. Add short post-incident note with no child identifiers or personal data.
