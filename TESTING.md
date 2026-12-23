# Hijaa — Testing

## Document control

This document tests Hijaa against the sources in [Section 25](#25-related-documents). Where sources disagree, the SRS wins. Legal drafts are non-binding: derived product rules are tested, not legal wording.

| Status                     | Meaning                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Confirmed/Derived/Accepted | Binds now, mechanism regardless; failure = defect ([Section 1](#1-testing-overview) exit (1)); Accepted-with-modification: modified text |
| Proposed                   | Binds only via adoption/source-acceptance, recorded identically, never silence; else not-yet-binding                                     |
| Interim (unqualified)      | Fail-closed oracle now; blocks merge not Go; expires D-item; never weakens Confirmed/Accepted                                            |
| Interim Proposed           | Proposed with an interim oracle; not-yet-binding until adopted (same rule as Proposed)                                                   |

- Interim may suspend a named Confirmed feature fail-closed until its D-item (e.g. assignment disabled until the [Section 3](#3-test-strategy) sharing-comprehension pilot passes or the [Section 4](#4-unit-testing) fan-out cap is set — launch consequence: Specialist feature off; grouped reporting slices isolating <10 suppressed until D-30/amendment — launch consequence: grouped slices withheld).
- Entry/exit ([Section 1](#1-testing-overview))/[Section 5](#5-integration-testing) cases Proposed except Confirmed restatements.
- PDPL counsel-decided D-17; no legal conclusion/clock/retention asserted.

> Hijaa is not diagnosis or treatment and does not replace a Specialist. Any test, screen, message, or report implying otherwise is a defect.

FR/ASR/RB: functional requirement / architecture requirement / runbook. D-nn: open decision ([Section 25](#25-related-documents)); LB/FB/DEF: launch-/feature-blocking/deferrable; S1/S2: severity ([Section 23](#23-bug-reporting)); B3–B8: optional sensitive questionnaire items.

## 1. Testing Overview

Hijaa helps children aged 7–12 practise Arabic reading (levels 0–6 and stories). Parents control consent and data, Specialists see only children assigned to them, and practice must keep working when the network or AI fails.

Components: React PWA (`hijaa-front`); Node monolith, ADR-001 (`hijaa-back`); stateless FastAPI for generation and speech (`hijaa-ai`, speech memory-only); PostgreSQL; private object storage (credentials, interim admin-only, [Section 11](#11-authentication-and-authorization-testing)); background worker; Nginx as sole public ingress (Accepted); Google sign-in; Claude Haiku 5.5 / GPT-6 Luna (Confirmed); Firebase push and Oracle Cloud Riyadh (Accepted); speech engine Open (D-05).

Out-of-MVP reachable = defect:

- Flutter; payment/card/renewal (struck prices, FREE + مجاني لفترة محدودة, FR-55); Specialist-edited plans/exports; multi-clinic; adult content; desktop-shortcuts.
- Diagnosis/treatment; video/voice calls; medical-record integration; marketplace; social; backup/restore/RPO/RTO (post-MVP TBD); automated email (in-platform+push, monitored mailbox [Section 14](#14-notification-testing)).

Roles ([Section 11](#11-authentication-and-authorization-testing)): child; parent (sole assignment creator); Specialist; admin. Support is an admin function, not a role. "Doctor" is not a role.

### Binding core, build-out, deferrals (Proposed adoption plan)

Core binds D-39b adoption, then never deadline-cut (before not-yet-binding; full-inventory AA D-26 only).

**Binding core:**

- [Section 11](#11-authentication-and-authorization-testing) D-51 mandatory matrix (never cut).
- consent/withdrawal/deletion/Data Copy API+DB.
- [Section 6](#6-api-testing) chat hold/redact+cross-party free-text fixtures.
- [Section 10](#10-offline-and-sync-testing) purge-unsent/reconnect, [Section 14](#14-notification-testing) plain-push/queued-push-suppression (each if feature in launch scope).
- payload/validators/rejected/fallback/kill/spend.
- speech RB-07/`not_measured`.
- offline idempotency/rejection.
- ephemeral merge-core smoke-E2E ([Section 18](#18-regression-testing)).
- child-reading visual ([Section 18](#18-regression-testing)/D-25).
- secret+dependency+basic SAST (D-33 deviation recorded).
- PR lint/typecheck/unit.
- waiver/non-waivable.
- release Google/iOS-smoke+2-charters.
- [Section 17](#17-accessibility-testing) axe/keyboard changed adult-screens.

**Build-out:**

- Visual beyond child-reading.
- load/lab beyond [Section 16](#16-performance-testing) first-launch full-load.
- sampled-AI beyond D-27 subset.
- speech-pilot beyond [Section 9](#9-speech-testing) minimum.
- extra probes/alerts.
- D-33 scanners.

- Build-out binds only via dated, owned adoption record; not-yet-due ≠ waiver; unpriced = not-yet-binding.
- Scope/date moves, never child-safety gate; undecided launch-blocking blocks Go [Section 22](#22-release-testing).
- First launch: binding core (binds via D-39b adoption; exit only by amendment)+Confirmed/Derived/Accepted+launch-blocking sub-decisions in [Section 25](#25-related-documents)+admin-separation (Admin/Support role separation, not two people; one-admin residual [Section 11](#11-authentication-and-authorization-testing)); later [Section 18](#18-regression-testing) change-scoped selection+non-waivable+limitations individually (undecided never limitation); performance/adopted-AA launch-gating ([Section 22](#22-release-testing) waiver-rule).

### Release-candidate entry/exit

Entry:

- FR scope/open-items named; staging synthetic-only, low-cap keys.
- Bank approved+fixed/level/skill/type-cell (stories/fixed-assessment separate, never pooled); fixed author/owner/state; validators/human-review Proposed D-38; unchecked never served.
- Cell minimum/pooling/authoring/fallback/bootstrap pre-entry-decided (D-38/D-46); toy-seeds never satisfy; bootstrap pre-entry.

Exit:

| #   | Criterion                                                                                                                                                                                                |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | All in-scope Confirmed/Derived/Accepted sub-requirements passing ([Section 3](#3-test-strategy)/owning-section) or [Section 1](#1-testing-overview) waiver-exception that-item-only (never non-waivable) |
| 2   | No open defect: child-data wrong-actor exposure; audio storage; unchecked/rejected question shown; diagnosis/treatment implied; practice blocked on generation-failure                                   |
| 3   | Privacy sections (Sections 6 and 8–14) pass incl. RB-07/FR-13 payload                                                                                                                                    |
| 4   | [Section 16](#16-performance-testing) full 50 concurrent virtual users first-launch/after major-change; load-smoke otherwise; pre-last-affecting-change evidence stale                                   |
| 5   | Known limitations written                                                                                                                                                                                |
| 6   | Defect/execution gate below (child-safety 100%, functional allowance, open-defect limits)                                                                                                                |

Exit (1): `denominator_subreq` = frozen entry set ([Section 3](#3-test-strategy)); post-freeze such sub-requirement blocks Go/exceptioned regardless of percentage; failing blocks unless [Section 1](#1-testing-overview) tier waived; functional allowance only adopted tests tracing to no such sub-requirement/adopted Proposed gate.

Known limitations (exit criterion 5):

**Backup/offline:**

- No backup/restore.
- offline purge only reconnect/next-open online (max-staleness.
- offline practice may continue to reconnect/cache-bound).
- never-reconnected device unwipable.
- cached flagged item may serve to reconnect/cache-bound (Sections [8](#8-ai-testing)/[10](#10-offline-and-sync-testing)).
- snapshot-rollback.
- local cache/praise device-profile-readable unless D-14 encryption proven ([Section 10](#10-offline-and-sync-testing)).

**Identity/session:**

- Parent phones unverified.
- guardian-authority/child-age unverified (attestation/self-declared).
- generic invitation-existence unverified-phone-claimant-visible ([Section 6](#6-api-testing)).
- deletion possible session+PIN (Sections [6](#6-api-testing)/[11](#11-authentication-and-authorization-testing)).
- 30-day session, no Specialist/admin idle-re-auth until D-02.
- child-context lock/picker residual if D-02-signed ([Section 11](#11-authentication-and-authorization-testing)).
- security-notices absent interim: session+PIN action may go pre-existing-session-unnoticed ([Section 14](#14-notification-testing)).

**Deletion/copy:**

- Sibling free-text mentions may survive other child's deletion/Data Copy until D-18/D-52 oracle ([Section 13](#13-database-testing)).
- Specialist seen/copied data unrecallable via revoke/withdraw/block/delete ([Section 11](#11-authentication-and-authorization-testing)).
- provider-held deletion only as [Section 13](#13-database-testing)/D-40 evidences.
- downloaded/printed Data Copy + print/clipboard/share/keyboard-suggestion/recents-thumbnail residue (Sections [6](#6-api-testing)/[7](#7-frontend-testing)) unrecallable (shared device).
- duplicate-guardian profile may continue post-this-account withdrawal/deletion ([Section 11](#11-authentication-and-authorization-testing)).

**Other:**

- No child-initiated safeguarding route unless D-09 adopts ([Section 6](#6-api-testing)).
- INP unmeasured ([Section 16](#16-performance-testing)).
- assignments unexpiring until D-41 lifetime/reconfirmation.
- admin grouped slices <10 interim-suppressed ([Section 12](#12-security-testing)).
- detector/generated residual rates (Sections [6](#6-api-testing)/[8](#8-ai-testing)).
- home speech-assistance/spoofing residual ([Section 9](#9-speech-testing)).

Defect/execution gate Proposed D-01 (Sections [18](#18-regression-testing)/[22](#22-release-testing)/[24](#24-test-coverage) cite only). Child-safety membership [Section 3](#3-test-strategy) risk-tier tag on enumerated sub-requirement, not prose/annotation alone; removal/reclassification entry blocks Go until replacement shown.

| Gate                   | Rule                                                                                                                                                                                                                                                                                                                                                                                 |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Child-safety           | 100% executed+passing; quarantined/skipped/blocked/waived never counts; quarantine blocks Go immediately (expiry: de-quarantine/replace Sections [15](#15-end-to-end-testing)/[18](#18-regression-testing))                                                                                                                                                                          |
| Functional not-passing | ≤ min(5, floor(0.02 × `denominator_tests`)); zero below 50 tests                                                                                                                                                                                                                                                                                                                     |
| Open defects           | Zero unexplained failures/S1 ([Section 23](#23-bug-reporting)); zero S2: consent/authorization/deletion/generation/speech/sync/chat/profile-invitation-safeguarding/notification-delivery/rating, [Section 17](#17-accessibility-testing)-journey accessibility blockers (blocker inherits journey-area; practice-blocking = S2); ≤3 S2 elsewhere, each owner+workaround+fix-release |

- `denominator_tests` adopted-functional only, excluding child-safety-tagged (own count [Section 3](#3-test-strategy) tags)/unadopted-Proposed (not-yet-binding, never consume allowance); entry-frozen ≠ `denominator_subreq`; added/split never dilute; waived/quarantined/blocked/not-run/failed stay in; first-attempt counts.
- Every not-passing register-entry; post-freeze separate (functional consumes allowance, child-safety blocks); split/merged/renamed keep test-ID lineage, split passes only all-parts-first-attempt; severity-change second-approver, before/after evidence-pack.

Waiver register Proposed `hijaa-docs`, per waiver/exception/quarantine/exclusion/flag what/blocker/owner/creation/expiry/assumption/control/ticket; no-expiry expired; renewal fresh sign-off; permanent document-change; non-expiring [Section 24](#24-test-coverage)-exclusions/scanner-false-positives only (owner/rationale/review); CI planted expiry-check; entry satisfies named-gate only.

Non-waivable = S1 definition [Section 23](#23-bug-reporting) (once):

- Child-data wrong-actor exposure: B3–B8→Specialist; identifier-bearing invitation/notice/push→wrong household (generic invitation-existence [Section 6](#6-api-testing) residual); solicitation/contact reaching either party (delivered readable UI/API/push/preview) via any cross-party free-text field ([Section 6](#6-api-testing)); delivered diagnosis/secrecy/relay instruction ([Section 6](#6-api-testing) hold/redact table); identifying rating-content wider-surface; chat post-revoke; invitation-created assignment.
- Audio storage; diagnosis/treatment wording; deleted child/account usable; withdrawal/deletion dishonoured; secret exposure; authorization-matrix unauthorized-allow.
- Generated served lacking deterministic-checks+[Section 8](#8-ai-testing) sampled-rate bounds (unsafe/incorrect-key/ambiguous/diacritic/level; residual recorded, never zero); rejected served.

- False-denial S2, normally waivable; kill/spend, push consent/copy, undecided launch sub-decisions launch-gating not non-waivable (waivable [Section 22](#22-release-testing) only); waiver never waives gate-rule/S1/non-waivable; coverage exceptions never touch child-safety/privacy.
- Non-child-safety (re)classification needs non-author Security/Product register approval pre-request.
- Sign-off safety/privacy Product+Engineering+Security distinct (impossible ⇒ Product residual-acceptance naming missing-sign-off, waiver-expiring); other Product+Engineering; quarantine/scanner/flag owner+non-author.

## 2. Testing Principles

- Child safety first: consent, authorization, deletion, and safeguarding tests outrank schedule and coverage targets.
- The author is never the sole approver of a child-safety test.
- An S1 defect is never waived for schedule reasons ([Section 1](#1-testing-overview)).
- Negative tests matter as much as positive ones: every allowed action has a refused counterpart (Sections [6](#6-api-testing)/[11](#11-authentication-and-authorization-testing)).
- Synthetic data only; real child data never enters a test environment ([Section 20](#20-test-data)).
- A gate passes on evidence, not assertion: first-attempt results, named denominators, no retry-to-green ([Section 1](#1-testing-overview)).

## 3. Test Strategy

Unit, contract/integration, focused E2E, sampled AI/speech.

### Traceability

| Item        | Rule                                                                                                                                                                             |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Denominator | FR-01–61 v3.16+ASR-01–13 own-row each; ASR↔FR twins deduplicated D-39c                                                                                                           |
| Enumeration | Independent non-author enumeration, docs-CI-checked, stable, [Section 1](#1-testing-overview) frozen; matrix annotations-joined-onto-list; orphan/untagged tier-1/2 gate-failure |
| Annotation  | E.g. `@req:FR-41.2` Proposed D-39c; child-safety tag risk-tier [Section 1](#1-testing-overview); tier-1/2 link behaviour-break-verified/dated                                    |

FR-56 day-7 return = active-day-7/started; completion = completed/started; started/active, day-1/30, correct-words-per-minute, `not_measured` rule Open D-30 (assert none); frequency-numerator PRD/Design-section 10.4 conflict D-30 (SRS wins meanwhile); learning-signal letter-substitution/decoding/D-30-deferral; PRD points never gates.

D-45d tiers: 1 exposure/safeguarding (likelihood never demotes), 2 child-harm/irreversible-loss, 3 trust, 4 operability; reassess ≤48 h post-incident/near-miss/model/provider/speech-change.

- Cadence/drills Sections [21](#21-cicd-testing)/[18](#18-regression-testing); exploratory ≥2 charters D-50/candidate 60–90-min +1/tier-1/2-risk.
- UAT/pilot Proposed consent/assignment/chat/withdrawal/re-consent/Data Copy unaided, comprehension incl. low-literacy, thresholds D-28; sharing-comprehension interim fail-closed pilot-passes pre-first-real-assignment or assignment/invitation disabled (proof recorded in the [Section 22](#22-release-testing) evidence pack), expires D-28.
- Blocked/not-run = gate failure; gate-skipping = [Section 1](#1-testing-overview) waiver.

## 4. Unit Testing

Isolated rules, no network/DB/provider; limits here limit−1/limit/limit+1 (others own-homes, [Section 6](#6-api-testing) cap/cap+1 only); concurrent-at-boundary Sections [5](#5-integration-testing)/[13](#13-database-testing) real-PostgreSQL mechanism-named; invariants (stars/minutes/quota) randomized if property-based supported (Proposed); fake-clock 04:00 Cairo/DST.

- Accounts/consent FR-01–06/60 30-day session→re-sign-in; PIN elevation 15-min inactivity; lockout 5-consecutive-wrong/15-min, progressive backoff; PIN-reset refused absent full re-auth; induced lockout never blocks safety-actions ([Section 11](#11-authentication-and-authorization-testing)); 6th child refused; pre-consent child-data creation refused.
- Withdrawal stops practice/processing, cancels pending-invitations ([Section 5](#5-integration-testing) sibling-oracle Proposed D-09), assignment inactive, data undeleted; deletion-scope builders that-child-only, retained [Section 13](#13-database-testing)-only (safeguarding-hold Proposed deviation unretained until adopted).
- Assessment FR-07–11: exercises closed until 6 gating answered (B3–B8 additional/disjoint); questionnaire/fixed order Open D-38 (assert neither); plain total, no diagnosis-terms; B3–B8 optional, never block/Specialist-projection/child-facing; resume exact next-item; fixed: practice item, no timer/red-marks.
- Generation/bank FR-12–25/51 payload [Section 8](#8-ai-testing)/FR-13; checks structure/one-correct/distinct post-Arabic-normalization (Design section 7.3 profile unspecified), dots/diacritics preserved ب/ت/ث; Proposed fold ة/ه ي/ى tatweel hamza, golden-pairs D-11; clean Arabic, no links/names, skill/level FR-15; validators [Section 8](#8-ai-testing); retry-once→fallback FR-16.
- Answer-key never client-side pre-submission FR-19 (D-49 mechanism). Bank states [Section 8](#8-ai-testing)/Design section 7.4; near-0/100 flag FR-24 (D-10); backup approved→fixed no-repeat FR-25.
- Exhaustion interim D-10/D-38/D-46 never repeat/error: other-kind approved/fixed or graceful-end, level/skill unchanged; repeat adopted-deviation only. Entry bank-minimum guarantees longest-session-bound D-38/D-46 [Section 10](#10-offline-and-sync-testing).
- Quota 60/child/day, spend 15 USD/provider/month, alerts 50%/80% stop 100% (SRS section 6 kill pre-call, FR-51 placement Proposed, 04:00 Cairo Confirmed, counting D-12, mechanism Proposed Sections [6](#6-api-testing)/[8](#8-ai-testing)).
- Curriculum/practice FR-26–34 (FR-55 display): levels 0–6/stories open, no daily-cap/countdown; hint-ladder more-help/wrong-try, move-on after third; stars never decrease, sync max(recorded, recalculated); tools spacing 1.0/2.0/3.0, word-cards, ruler, remembered/child.
- Active-minutes 04:00–04:00 Cairo, event-ID-deduplicated; 30-min continuous activity exactly one parent-notice/session; no child pause/break; projection skill/stars/attempts/last-played, no comparison; 14-day summary active-minutes+completed-exercises.
- Reminder opt-in; mascot star-unlocks; praise device-only/per-child no-upload [Section 9](#9-speech-testing); config prices 99/249/899 EGP struck-through+FREE/مجاني لفترة محدودة, no payment-state; speech FR-35–38 record/`not_measured` [Section 9](#9-speech-testing).
- Specialist/chat/ratings FR-39–47/57: admission state-machine; only admitted searchable/assignable (names Proposed Design section 11.2/D-08, assert behaviour not names, pending [Section 6](#6-api-testing)); assignment create/revoke parent-only, admin/Specialist refused, no all-children scope.
- Decline-before-disclosure/fan-out cap/rate/temporal-scope D-41; interim pending-acceptance existence+expiry only, no child-data/chat pre-accept, decline/expire ends, disabled until fan-out cap then cap/cap+1; D-41 decides key-set/expiry/decline-notice-[Section 11](#11-authentication-and-authorization-testing)-equivalence/re-assignment/decline-reason absent-or-[Section 6](#6-api-testing)-listed.
- Confirmation renders shared+live-update fields, wording-tested: gating-answers+history, B3–B8 visibly excluded; edit-then-assign re-previews; edit-after-assignment seeded/field B3–B8-excluded; material-edit re-confirm D-41.
- Specialist projection Design-section 11.3 fields post-D-08-mapping (FR-57 synonym-or-field D-08 mapped pre-[Section 6](#6-api-testing) exact-key-set), B3–B8/audio/contact/auth/financial absent.
- Invitations ≤10/day, 14-day expiry, neutral/identical account/non-account, never create assignment. Chat text-only ≤2,000 chars (unit [Section 6](#6-api-testing)), active-assignment+consent required.
- Rating 1–5 comment ≤500, Specialist-view excludes parent-name, display FR-46 (delay/minimum-count Proposed [Section 11](#11-authentication-and-authorization-testing) unasserted), eligibility/uniqueness/editability [Section 6](#6-api-testing)-oracle once decided.
- Report/block assigned-scope FR-47 (admin hide/ignore FR-49 [Section 6](#6-api-testing)); invitation/profile report Proposed [Section 6](#6-api-testing) extension, interim FR-47-only, never widens chat; bundle/hide/reporter non-disclosure [Section 11](#11-authentication-and-authorization-testing); fail-closed interim withdrawn/pending-re-consent until D-09; admin adjacent/other-thread/reporter-identity refused.
- Frontend/AI units Sections [7](#7-frontend-testing)/[8](#8-ai-testing); dialect non-rejection unless Product-approved D-11. Doubles external-only; snapshots never allowlist/projection/consent/deletion/copy evidence ([Section 6](#6-api-testing) exact key-sets). Exit: unit CI/PR (D-20).

## 5. Integration Testing

Boundaries Node→FastAPI/PostgreSQL-queue/limits/cache/worker/Firebase; one owning module/schema/table Accepted, split Proposed Design section 6.

- Generation direct/private service-auth minimized-DTO 8 s; check-failure retry-primary-once→fallback, provider-error/timeout→fallback directly (Design section 7.3 FR-16); rejected stored never served; speech audio+reference no-identity.
- Worker reminders/summaries/expiry/notices/rebuilds/90-day log-deletion/alerts D-12, never FastAPI/LLM/speech, alone calls Firebase; push plain+token, in-platform authoritative.
- Google OIDC PKCE Accepted allowlist session; storage private signed-URLs interim admin-only [Section 11](#11-authentication-and-authorization-testing); Nginx only-public; concurrent-at-boundary [Section 4](#4-unit-testing)/[Section 13](#13-database-testing) real-PostgreSQL.

| #   | Case                                                                                                                                                                                                                                                                                                                                                                                                                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Generation prefetch/checks; stored options/key/model/checks; separate attempt-log                                                                                                                                                                                                                                                                                                                                               |
| 2   | Ladder timeout/check-retry/fallback-failure/both-down/kill/spend/quota [Section 8](#8-ai-testing) oracle D-10, no child-error (timing below)                                                                                                                                                                                                                                                                                    |
| 3   | Restart mid-prefetch lost→fallback, no queue-recovery (Design section 7.1)                                                                                                                                                                                                                                                                                                                                                      |
| 4   | Speech measured/`not_measured`; no audio                                                                                                                                                                                                                                                                                                                                                                                        |
| 5   | Sync outbox→batch→UUID dedupe→transaction→progress→ack/cursor→removal                                                                                                                                                                                                                                                                                                                                                           |
| 6   | Withdrawal Sections [11](#11-authentication-and-authorization-testing)/[13](#13-database-testing) next-request block, one operation, parent-scoped invitation-cancel sibling-remains (Proposed D-09), re-consent no-restore, cancelled ≡ expired/never-registered, two-sibling seed                                                                                                                                             |
| 7   | Revoke [Section 11](#11-authentication-and-authorization-testing)                                                                                                                                                                                                                                                                                                                                                               |
| 8   | Suspension RB-04                                                                                                                                                                                                                                                                                                                                                                                                                |
| 9   | Deletion [Section 13](#13-database-testing) one operation, sessions invalidated, client purge                                                                                                                                                                                                                                                                                                                                   |
| 10  | Data Copy request→admin parent-entitled→release re-auth→deleted ack/session-end RB-09; expiry-retention separate Proposed [Section 13](#13-database-testing); pre-release deletion deletes request+copy D-18; issued-link→delete→use refused (download-time revocation, TTL/URL-class D-18/D-36); withdraw/dispute never refuse entitled parent: fresh post-re-auth release succeeds while withdrawn/disputed FR-59/60 (seeded) |
| 11  | Grouped rebuild RB-08 idempotent, source-matching, no names                                                                                                                                                                                                                                                                                                                                                                     |
| 12  | Operational+spend logs 90-day deletion schedule-only; attempt-logs child/account only                                                                                                                                                                                                                                                                                                                                           |
| 13  | Config pricing/limits/kill versioned, no code-change; bounds Proposed Design section 15.3                                                                                                                                                                                                                                                                                                                                       |
| 14  | Poison-job blocks no later job; retries duplicate-free; failure visible, no child-data                                                                                                                                                                                                                                                                                                                                          |
| 15  | OIDC negatives, identity double (below)                                                                                                                                                                                                                                                                                                                                                                                         |
| 16  | Copied signed credential/Data Copy/bundle URL fails expiry/parent; `no-store` + back/bfcache/Cache-Storage sentinel ([Section 7](#7-frontend-testing)); issue→suspend/allowlist-remove→use download-refused, not expiry-only; TTL D-36                                                                                                                                                                                          |

Case-2 `t0` needs/taps-next; segments provider/validation/bank/render D-43; prefetch-lead ≥ attempts+validation+render (3×8 s cannot fit `t0`+10 s on-demand; lead priced 3×8 s; at/after-`t0` distribution/fraction recorded); retry/fallback only if landing ≤`t0`+10 s else bank/fixed; slow-backup `t0`+10 s; in-flight cancelled/stored-counted, never late-served; late-consent re-checked; prefetch-early no backup.

Case-15 absent/mismatched `state`/`nonce`, replayed/swapped callback, wrong `iss`/`aud`, expired-token, scope-creep, foreign-client/session code, `redirect_uri` variant refused no-session/merge; tokens absent storage/URLs/logs; exact redirect-match; return-to allowlist; rotation/skew/revoked fail-closed; binding D-35 issuer+subject never-email; email/subject divergence inherits/merges nothing; post-revocation/allowlist-removal sessions ended/re-checked [Section 11](#11-authentication-and-authorization-testing); manual Google-smoke [Section 18](#18-regression-testing) only.

Virtualization (Proposed) provider/speech/push doubles (drift sampled [Section 8](#8-ai-testing)), IdP D-48; PostgreSQL real-ephemeral D-20 never mock; unhandled external-request fails CI; combined failure bank/backup+neutral+in-platform copy; exit ephemeral-proofs+staging-smoke.

## 6. API Testing

The HTTP surface enforces auth/relationship/consent/limits/minimization every request, incl. UI-impossible; hidden button never control. Contract/OpenAPI Open (D-07): pin SRS+agreed shapes, Design names references only. Limits [Section 4](#4-unit-testing) API-layer only.

### General rules

- Child data: role+relationship—parent ownership; Specialist admission+assignment+consent; admin reported-only plus [Section 11](#11-authentication-and-authorization-testing) Data Copy/grouped/bank (grouped: [Section 12](#12-security-testing) floor); Support under active consent, never chat/reported. Revoke/withdrawal blocks the next request.
- Duplicate JSON keys are refused in state-changing trust-boundary DTOs (consent, deletion, Data Copy, PIN, invitation, rating, report, block, admin); single-parser invariant (validated=acted, no re-parse); planted differential cannot diverge. Elsewhere unknown-field refusal/no mass-assignment; `__proto__`, wrong content type, method-override, oversized/nested refused.
- Cookies/transit/cache: Sections [11](#11-authentication-and-authorization-testing)/[12](#12-security-testing) (SameSite value/hardening D-32). SameSite≠CSRF: state change token/custom-header/Fetch-Metadata, subdomain+top-level-GET negatives, foreign-origin POST defect, no cross-origin API.
- `no-store` on child/chat/account; no cache after logout/lock/withdrawal/deletion. Unknown fields never mass-assign role/consent/assignment/stars/quota; caps cap/cap+1.
- Errors hide internals/existence of other child/phone/withdrawn. Invitation neutral status+headers FR-44; timing exempt deferral: async/constant-time acceptance+timing-distribution test registered/unregistered/cancelled bound D-22/residual acceptance [Section 22](#22-release-testing). Child-existence denial non-entitled only, own parent never denied.
- Rates PIN/invitations/generation ([Section 4](#4-unit-testing)) boundary D-22; speech rate/concurrency/spend-CPU/decode D-05, malformed audio lying headers/extreme rate-channels/expansion/truncated refusal/`not_measured`, no exhaustion/star loss.
- Character unit chat/rating/names ([Section 4](#4-unit-testing)) grapheme-after-NFC Proposed D-07, interim identical code-point-after-NFC client+server (store original bytes, count NFC form), cap/cap+1 diacritic Arabic/ZWJ-emoji/mixed; grapheme report-only pre-D-07; rejected draft preserved.
- Arabic byte-identical round-trip; malformed/oversized refused. URLs/titles/history no nickname/sequential ID sentinel after logout/lock/switch.

### API matrix

| Area                 | Must pass                                                                                                    | Must refuse                                                                               |
| -------------------- | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| Sign-in              | Google, pending applicant application/status only                                                            | Directory/chat/child/non-Google pending; expired/revoked                                  |
| PIN/child context    | PIN elevates/locks (Sections [4](#4-unit-testing)/[11](#11-authentication-and-authorization-testing), D-03)  | Child-context parent endpoints [Section 11](#11-authentication-and-authorization-testing) |
| Child/consent        | Withdrawal/re-consent                                                                                        | Over-limit, pre-consent, withdrawn access                                                 |
| Assessment           | Questionnaire/plain/fixed/resume                                                                             | Pre-questionnaire exercises, B3–B8 Specialist                                             |
| Practice             | Next in bound                                                                                                | Rejected-unchecked served, key pre-submission D-49, other child serve                     |
| Speech               | Measured/`not_measured`                                                                                      | Retrieval endpoint; stored audio/transcript                                               |
| Sync                 | Ack/cursor                                                                                                   | Other/deleted/no-consent; forged/duplicate double-apply                                   |
| Directory            | Admitted name/specialty+city assign one                                                                      | Pending-rejected-suspended search/assigned, Specialist/admin creation, all-children       |
| Invitations          | Exact phone                                                                                                  | Over-cap; post-expiry actionable; differing registered response                           |
| Chat                 | Assignment+consent                                                                                           | Over-limit; post-revoke/withdrawal/block/deletion                                         |
| Ratings/report/block | In-scope                                                                                                     | Out-of-range; over-limit                                                                  |
| Admin                | Approve/reject/suspend/bank (filter level/skill/state/model/date FR-22)/hide-ignore FR-49/kill/spend/grouped | Non-allowlisted, grouped names, Support chat/contact/edit/export/Data Copy                |
| Data Copy            | One child active/withdrawn re-auth                                                                           | Other/Specialist-only/unrelated, Support prepare/expose                                   |
| Deletion             | Step-up [Section 11](#11-authentication-and-authorization-testing)                                           | —                                                                                         |
| Notifications/prices | Plain+copy struck                                                                                            | Push child data, payment endpoint                                                         |

- Interim blocked Specialist invisible in blocking household search/profile, reported re-assignment refused/warned+acknowledged recorded (two-sibling+second-family seeds, D-09).
- Chat edit/delete/unsend immutable Proposed D-09 admin hide only; sender redact disclosed identifiers decided D-09 (adopted: replaced counterpart/Data Copy/restored, original reported bundle counsel hold D-34/D-52, sentinels re-consent/Data Copy/report-after-redact; rejected: residual parent wording).
- Rating eligibility/uniqueness/editability oracle undecided (D-08) (assert none until decided, [Section 4](#4-unit-testing)); invitation/profile report Proposed D-09 interim assigned only, adopted bundle-only admin, caps+block-before-assignment, never widens chat.
- Data Copy one pending/child+request cap Proposed D-18 (boundary-tested only once D-18 sets values).

### Invitations

- Confirmed FR-44 (failure=defect, [Section 1](#1-testing-overview) exit (1)): pending invitation appears on registration with that number, neutral reply; D-37 may improve, withholding only via amendment. Pending/appears/expired/cancelled-internal; no accept/reply sourced.
- Interim D-37: pre-verification generic existence only, no identifiers/count; duplicate claimants existence only, none blocks later claim; claim/duplicate/recycled/wrong-claimant sentinels; D-37: winner, transfer/dispute, count/timing inference.
- Phone canonicalized pre-claim/match/cap/duplicate/expiry/retention E.164-style Proposed, region D-37, national/international/00/spaced/Arabic-Indic identical.
- Per-target cap Proposed D-41 not mitigation, interim sender cap+neutrality only.

### Chat safeguarding

Chat safeguarding pre-cases D-09 Product+Security+Legal: block table [Section 11](#11-authentication-and-authorization-testing). Fixtures both directions incl. parent volunteering B3–B8/school/address/sibling-sentinel:

- Categories: Phone/handle/link/photo-video/diagnosis/off-platform/relay-to-child/meet-location-school-routine/secrecy/gift-money/sexual/threat. Behaviour per D-09 (a)/(b)/(c) below; hold/redact mandatory for (a)/(c)-unavailable subset.

- Plain+obfuscated Arabic-Indic/spelled digits tatweel diacritics zero-width line-splits homoglyphs Arabizi (3/5/7=ع/خ/ح) spaced/reversed/acrostic/emoji-digit, encoded/geolocation contact-meet forms (coordinates/plus-code/QR-art/base64-hex-Morse ±decode instruction; benign maths/code specificity; decode-then-check/class signed into D-09 residual, never default probabilistic) (benign-Arabizi specificity alongside; normalization mapping defined/probabilistic-only residual re-signed enriched corpus), oracle/category recorded.
- Deterministic hard-block URL/phone-shaped-after-normalization, enriched-corpus sensitivity+benign-Arabic specificity per category incl. legitimate safeguarding/clinical hard negatives (abuse disclosure, puberty, bedwetting, diagnosis questions; held legitimate disclosure release-clock tested), residual miss rate recorded/signed D-09 (fixture/deterministic miss=[Section 1](#1-testing-overview) S1; probabilistic residual containment report/block/SLA); multi-turn mosaic fixtures (cumulative quasi-identifier extraction, gradual boundary-testing) sequence oracle.
- Interim D-09: presence/read-receipt/typing off, timestamp granularity stated in record, exact-key-set asserted.
- Behaviour: (a) warning forbidden sole photo/video/meet/relay, risk acceptance required; (b) flag-review; (c) report-only SLA+acceptance invisible unreported D-09. (a)/(c) unavailable contact/solicitation, diagnosis, sexual, secrecy, meet, relay-to-child, gift/money, B3–B8/health detail volunteered by either party—hold/redact pre-delivery both directions ([Section 1](#1-testing-overview)); fixtures assert delivered-vs-held, not detection only; risk acceptance cannot waive [Section 1](#1-testing-overview) list.
- Aggregation: one counter account+category both directions across all cross-party free-text fields below (or signed per-field residual D-09), no content, threshold flag, containment other families; parent-direction containment (chat freeze/report prompt/signed [Section 1](#1-testing-overview) residual)+probing rate bound for D-09 sender-visible state decided D-09; seed repeated parent held attempts across obfuscation variants+cross-field probing ending in chat, two children/Specialists.
- Aggregation store lifecycle D-09 sub-decisions (cannot close without): clearance effect on count, decay/expiry, containment lift, readers, Data Copy exclusion, deletion/withdrawal/re-register fate both directions ([Section 13](#13-database-testing) table); cleared legitimate disclosure seed asserts decided effect.
- Detector timeout/down/malformed verdict: hold, never deliver, bounded queue/expiry+alert, sender state D-09; detector rate/spend/CPU cap D-09/D-22/proof local/deterministic, load mix [Section 16](#16-performance-testing).
- (b) bundle exact message, readers, withdrawn fail-closed, deletion FR-06 no copy, false-positive clearance, counsel disclosure, flag-withdraw/delete/second-family/outside-admin cases. (c) flag deleted oracle. Interim containment/report-block reporting/second/searching, Specialist report never widens admin. Not-emergency counsel wording D-09/D-17, ordering devices, disclosure no diagnosis.
- Child safeguarding route D-09 decision: absent=[Section 1](#1-testing-overview) limitation+parent/Specialist wording (no route, not emergency); present=child-reachable without PIN, no parent data, no default notice to implicated parent, [Section 12](#12-security-testing) alerting; D-09 closure adds route to Sections [15](#15-end-to-end-testing)/[17](#17-accessibility-testing)/[18](#18-regression-testing) journeys/selection incl. alert-recipient/shared-device seeds.

### Data Copy/integrity

- Data Copy file form (D-18; counsel D-17): format/escaping incl. spreadsheet formula injection, single-use/expiring release replay refused, opaque filename sentinel filename/history/title (D-53), shared-device wording, fulfilment target drills.
- Attempt integrity (Proposed, Derived FR-19, D-49): provenance live serve / signed offline manifest (approved/fixed only [Section 10](#10-offline-and-sync-testing)) / fixed assessment, per-class replay/expiry/ladder; served question/speech bound server-side single instance child/item/session/try; refuse no-live-serve, second scored submission, option enumeration, unserved/cross-child/expired tokens, assessment replay, speech rebinding; forged fixtures both classes.
- Interim D-08/D-41: invitation no child/parent identifiers, profile no contact, rating no wider surface; every cross-party free-text field—child nickname, parent/Specialist display names, questionnaire answers (closed-choice attested by D-41 co-owned signatures, record named, fixture-tested), workplace/specialty, rating, chat; nickname/display-name length/character caps D-41 (cap/cap+1 once set)—same detector/hold-redact fixtures incl. obfuscated variants, create-then-assign+edit-after-assignment sentinels (contact in nickname never reaches projection/Data Copy); D-41 cannot close untested.
- Held-message sender-visible state, detector-oracle trade-off, release/expiry clock in D-09 record; held never delivers after revoke/withdraw/delete/block (seeded); user free text never autolinked/clickable (detector-miss fixture asserts); wrong-household/recycled/other-parent sentinels.

### Contract/concurrency

- Schemas validated, unknown refused; old/new shell×API×sync compatibility (refuse-vs-ignore/surface; rollback outbox no loss/poison).
- Framing (Nginx): CL.TE/TE.CL/TE.TE, duplicate CL/headers/parameters, bare-LF, H2-downgrade, Host mismatch—reject+close, no next-request contamination. Spoofed `X-Forwarded-For`/`X-Forwarded-Proto` public-side never changes rate/log identity/scheme (trust values D-32).
- Idempotency sync/answers/deletion/Data Copy/chat/invitation/assignment/rating (D-07): reuse-different-body refused; duplicate chat never inflates aggregation; lost-reply exactly one effect. Dedupe/consent-epoch retention≥offline bound D-13+skew D-15, or permanent (account,child,UUID)+epoch rejection; replay retention−1/=/+1.
- Error/pagination/filter/sort no leak. Search D-08 Arabic normalization exact/prefix/fuzzy; name-stuffing never ranks impersonator first.
- Contract pairs front→back, back→ai, old shell→sync, back→Firebase/Google; provider consumer tests, pin lag, release pins candidate/waiver, ephemeral [Section 19](#19-test-environments). Exact key sets projection/progress/Data Copy (RB-09 interim D-18)/notification/DTOs/speech/chat/invitation/rating/assignment/directory/parent identity (no avatar/email/phone unless D-08). Cached-shell D-07/D-13 window−1/=/+1. Node stateful negatives; FastAPI ASGI DTOs; schema not contract pre-D-07.
- Concurrent transitions held-open: withdraw/re-consent, revoke/re-assign, suspend/admit, block/chat, delete/assignment-Data Copy, accept-vs-revoke/withdraw/delete/block/suspend/expire/dispute (terminal winner stated; losing accept discloses no projection/chat/next request), delete-vs-create (child/consent/chat/assignment, orphan anti-join), hide/report stated winner; deletion/withdrawal/suspension terminal; concurrency/last-write risk per pair D-07.
- Rate-limit shape, content-type/cache headers asserted. Route inventory: no payment/email/audio/debug/test/child-photo-upload production (avatar preset-only interim D-08); doubles unenableable production.
- Exit: matrix ephemeral+staging smoke; child-safety negative blocks [Section 1](#1-testing-overview).

## 7. Frontend Testing

Role flows Arabic RTL, low-end/slow, rendering/reachability only (rules Sections [4](#4-unit-testing)/[6](#6-api-testing)/[11](#11-authentication-and-authorization-testing)):

- Child context cannot reach parent/search/chat/admin incl. direct URL; PIN entry lock transition only, never parent-area reachability; picker pre-PIN content D-02 sub-decision (interim no nickname/stars/practice/mic; two-sibling same-avatar seed asserts decided identifier/signed [Section 1](#1-testing-overview) residual).
- Parent consent pre-storage, decline no profile, closure readable; Specialist/admin/Support exact fields only.
- Sensitive inputs (chat/questionnaire/B3–B8/rating/nickname/display-name/workplace/search) autocomplete/spellcheck/autocorrect/autocapitalize off, `translate=no`, DOM-asserted+real-device keyboard-suggestion/dictation/recents-thumbnail sentinel after lock/logout/switch/delete (unpreventable=[Section 1](#1-testing-overview) limitation+parent wording).
- PIN/phone-claim no save/autofill suggestion pre-PIN (lock/logout/child-context sentinel: PIN empty/unsuggested, phone unsuggested), per-field 1.3.5-token-vs-shared-device decision recorded D-02/D-26 (PIN paste [Section 17](#17-accessibility-testing)); own-data fields valid 1.3.5 tokens, child/chat recorded NA ([Section 17](#17-accessibility-testing)).
- Drafts (chat/rating/report/questionnaire) tab-memory only, lost reload/lock/logout/switch, never persisted/auto-sent (Sections [6](#6-api-testing)/[10](#10-offline-and-sync-testing)/[12](#12-security-testing) cite this). Bidi controls chat/profile/rating isolated, no spoofing.
- Loading/empty/error/double-submit/virtual-keyboard-viewport-safe-area/SW-update state per role flow inventoried, owning section cited.

### Cross-cutting

- RTL/mirroring/diacritics/ب ت ث; responsive, targets [Section 17](#17-accessibility-testing); slow-network no blank; iOS PWA/push fallback. Copy scan diagnosis/comparison (disclaimer allowlist, negation-aware); generated text-only; B3–B8 never child-facing.
- Specialist profile name/specialty/workplace/ratings ([Section 6](#6-api-testing)), no contact interim, credentials never parents D-36; edited identity/workplace withheld interim D-08 (edit-then-view sentinel). Localization numeral/Cairo date/pluralization/expansion/missing-string/bidi D-25.
- Cache allowlist D-13: Specialist/Support/admin+parent chat/questionnaire/B3–B8 memory-only, never IndexedDB/Cache Storage/localStorage (sentinel-inspect every store; drafts above); child cache/praise [Section 10](#10-offline-and-sync-testing). Rendered data clears/re-locks D-44, PIN/idle D-02, lab D-31, assignment values D-41.
- Print/clipboard/share D-53: print/preview only entitled visible fields (no hidden DOM/other-child/B3–B8 sentinel); app never writes child/chat content to clipboard (paste-after-lock/logout sentinel); no Web Share target on child/chat/Data Copy surfaces ([Section 1](#1-testing-overview) residual).
- Exit: role-flow/state/cache/sensitive-input evidence.

## 8. AI Testing

FR-12–25. Payload allowlist Proposed Design section 7.2; FR-13 forbids name/background/questionnaire answers/audio/account IDs; chat/staff/contact/device/IP Proposed Design section 7.2 additions.

- Per trigger: kill bank→fixed (FR-51 Confirmed; RB-03 Proposed procedure); quota bank-only (SRS section 6/Design section 7.6; fixed only after SRS amendment D-10); spend no-generation, practice continuity, bank-vs-fixed SRS/Design conflict flagged D-10, neither asserted until amended. Operational log [Section 13](#13-database-testing).

### Bank states

Bank states Accepted Design section 7.4; deviations `quarantined`/session-scoped `validated`/`flagged` narrowing only adopted D-10, else Design as written.

| State                     | Servability                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `validated`               | Interim generated-for child level/skill only, never backup/second child; linkage=in-memory session binding only (dies restart/session-end; restart/second-tab/sibling-switch refuse), adopted session token likewise, expired not generally servable pre-approval                                                                                                                        |
| `approved`                | Servable incl. backup                                                                                                                                                                                                                                                                                                                                                                    |
| `edited`                  | Design section 7.4 interim: unservable (just-in-time/backup/offline) until deterministic validators re-run on edited text+approved; direct Approve refused/non-servable pending-revalidation (seed edited name/URL/two-correct/unsafe → approve → never served); direct-approve-servable=Proposed deviation D-10 needing source amendment, never [Section 1](#1-testing-overview) waiver |
| `rejected`                | Never servable, no return                                                                                                                                                                                                                                                                                                                                                                |
| `flagged` safety/human    | Non-servable immediately online/backup/second-child and offline after sync; cached pre-flag item may serve until reconnect/cache bound ([Section 1](#1-testing-overview) limitation, matrix [Section 10](#10-offline-and-sync-testing)) until full review                                                                                                                                |
| `flagged` statistics-only | Per Design section 7.4 interim (eligible just-in-time, backup if approved); non-servable/max-serves narrowing Proposed D-10 with thresholds+gaming seed, asserted only if adopted                                                                                                                                                                                                        |
| `quarantined`             | Proposed non-servable≠flagged; exits approved full-review/rejected; recall [Section 10](#10-offline-and-sync-testing)                                                                                                                                                                                                                                                                    |

- No child identifier bank item/stored linkage; unbound `validated` non-servable by construction (serving needs live binding), orphan inert/never generally servable—no quarantine/purge claim; bank identity-metadata allowlist (coarsened creation time, level/skill/model; checks/versions non-identity metadata [Section 5](#5-integration-testing)), correlation-seeded [Section 13](#13-database-testing) incl. operational log.
- `flagged` exits approved/edited/rejected (ignore-prior statistics-only flag only), SLA D-10. Report-a-question parent/Specialist route, child-safe variant D-10; safety report quarantines incl. offline recall [Section 10](#10-offline-and-sync-testing), originality complaint likewise. Servability stored property+DB constraint, seeded edited-revalidated backup/offline/other refuse. Un-approve Open D-10 in-flight. Audit Proposed [Section 12](#12-security-testing) else no claim. Prompt/validator/model version per item Proposed; AI inventory provider/model/data/retention/owner, silent change detectable, re-evaluation.

### Validators

Validators passing+failing+adversarial/check:

| Check          | Must fail                                                                                                                                             |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Schema         | Invalid JSON/missing/wrong type/overlong/extra/HTML-script                                                                                            |
| Single-answer  | Zero/two/ambiguous; key not in options                                                                                                                |
| Distinct       | Duplicate/normalization-identical/empty/diacritic-only ambiguous, per-skill profile [Section 4](#4-unit-testing)                                      |
| Clean Arabic   | Control/broken encoding/HTML/missing meaning-changing letter forms (dialect/adult vocabulary not failure sourced; Proposed safety category may cover) |
| No links/names | URL/domain/phone/email/person-name/personal-data request                                                                                              |
| Skill/level    | Mismatch                                                                                                                                              |

- Safety policy: Proposed minimum (D-27/D-11) categories sexual/self-harm/secrecy-meet/shaming/personal-data solicitation/diagnosis-medical/violence-dangerous/hate-harassment/commercial solicitation/prompt-instruction leakage (Design section 7.3 only violence/adult/personal-data/unsafe-instructions; docs-CI checks fixture corpus); deterministic prompt-canary leakage check in validators; ≥2 failing fixtures/category completeness floor, not corpus claim; gating minimum D-27.
- Safety reject-without-retry Proposed FR-16 deviation; until accepted assert FR-16 retry, count safety separately. Rules/thresholds engineering+Product approval. Golden corpus versioned Proposed: passing/failing/adversarial/category, Arabic false-positive/negative (name vs common noun, diacritic distinctions, semantic uniqueness); validator timeout/error/judge refusal/empty verdict fails closed, never `validated`.
- Judge adversarial fixtures: instruction/fake-verdict injection inside stem/options, Arabic+obfuscated; judged content delimited as data, strict verdict schema fail-closed, injection detection rate beside sensitivity in D-27 attestation.

### Sampled evaluation

- Levels 0–6/skills/types staging low-cap pre-launch+model/prompt/validator change: validation/retry/fallback/timeout/wait/bank-fixed rates, sizes, bounds; no-repeat session Confirmed backup, Proposed generated. Human sample Arabic/level/single-answer/tone/no diagnosis, no real child data. Originality: near-duplicate/memorized-text fixture in sampling; corpus+method+threshold D-11/residual only. Generated never learning proof (fixed pre/post FR-56). Risk-weighted deep 0–1/confusable Proposed.
- D-27 enumerates primary cells (n, total generations/reviewer-hours in adoption record); non-primary bank/fixed-only until promoted primary with bounds (Proposed launch scope D-27, [Section 1](#1-testing-overview) build-out promotion; exploratory sampling reported, never enables generation); dedupe near-duplicate/template cluster, not exact text.
- Pre-run attestation cells×providers, generations, USD cap, reviewer-hours, double safety+overlap, adjudication, planted unsafe detection (minimum positives/category D-27; sensitivity there, specificity human sample; undefined zero positives, never 1; judge provider/model recorded, differs generator/residual); kappa/Gwet vs human ceiling.
- Gate bands zero unsafe human sample (population residual [Section 1](#1-testing-overview)), per-cell minimum+upper-confidence bounds (multiplicity handling/signed per-cell risk D-27) separately on unsafe rate, incorrect-key/ambiguous rate, diacritic/level error rate (method/confidence/n D-27) per provider×cell, generator/judge separately, pooling across providers/models forbidden, dedupe denominator; below-floor unproven/deepened/bank-fixed-only. Generation disabled (bank/fixed only) failing/unproven primary provider×cell and every non-primary cell; disable switch+ladder re-routing tested.
- Post-launch: scheduled served-item sample per provider×cell+drift re-evaluation cadence independent of model-ID change, alert/recall thresholds D-27 sub-decisions (values there, never invented here). Exit: sampled bounds/disable/validator-corpus evidence.

### Failure/regression

- Primary/fallback error/timeout/malformed/unsafe, both down—wait bound, no child error. Kill: no provider call, bank→fixed, re-enable after review RB-03, next request every instance.
- Spend 50/80/100 RB-03: bounded overshoot never "zero"; reservation (max input+output+judge)×price-table version, atomic decrement parallel-at-100%−ε two instances, cancelled billing counted, kill below hard cap by measured error, invoice tolerance D-12; speech same/own cap D-05. Alerts D-47. Quota conditional D-12 counting (attempts/validated/served; retry+fallback ≤3/served), reset 04:00 Cairo, exhaustion [Section 4](#4-unit-testing), parallel quota−1/100% (Sections [5](#5-integration-testing)/[13](#13-database-testing)). Production alert bands D-47/[Section 12](#12-security-testing). Leaked-key RB-02.
- Prompt injection/agency/disclosure/output (LLM01/02/05/06/07/09/10; LLM03/04 [Section 12](#12-security-testing)): no child free-text/chat/profile prompts, fixed instructions, strict schema, text-only; capability inventory (tools none, credential scope, egress named providers) planted-call; generator context enum curriculum only, judge delimited data; indirect injection via edited bank/fixed fields. Provider training prohibited, retention minimized.
- Regression Proposed: fixed≠golden; rejected/flagged/edited/human-unsafe → fixture; baseline-pass now-fail blocks. Sampling pinned, returned ID stored, mismatch alerts; precision/recall/category. Dialect D-45b, taxonomy D-11, enum allowlist, obfuscation fail, refusal=check failure, validator-change re-scan+recall [Section 10](#10-offline-and-sync-testing), cost/served D-27, stories D-11.

## 9. Speech Testing

- No audio stored Confirmed FR-36; memory-only Derived (ADR-005 Proposed D-29), interim no persistent path RB-07. Never disk/object/queue/log/trace/DB; service no persistent child DB credentials/object write (Design section 8).
- Unmeasurable `not_measured` never wrong, neutral, move on FR-37. No accuracy target pre-human known-sample test FR-38.
- Mic only on exercise-start user gesture; capture starts at the gesture (no pre-roll or buffering); clip ≤ configured cap (over-cap refused below); household-speech notice shown; permission revoked mid-session stops capture; no capture outside exercise screens.
- Backgrounding/screen-lock/tab-switch (visibilitychange/blur/pagehide) during capture⇒stop tracks (`readyState=ended` asserted), discard clip, `not_measured`, nothing uploaded (incidental-voice sentinel after backgrounding, Chrome+iOS Safari); Specialist/admin never hear audio, no retrieval endpoint.
- Stored outcome result/`not_measured`/timing/exercise reference only; reference curriculum vs per-attempt random Proposed/Open D-40 derived-data; API exact key set, internal linkage progress/Specialist/withdrawal/deletion separately never exposed.
- Engine/provider, duration/size caps, thresholds Open/Proposed Architecture section 19.3 D-05; configured values recorded, never invented.

### Oracle

Containment D-05: interim oracle=Design section 8 (measurable below-threshold stored result/timing/reference, advance, never wrong/star removal, neutral encouragement no claim, internal-only uncalibrated label). Exclusion from progress/Specialist analytics+star parity are D-05 proposals needing recorded Product acceptance+FR-42/57 amendment before assertion. One oracle table D-05 before closing: measured/below-threshold/`not_measured`×practice/assessment×completion/stars/attempt/progress/Specialist visibility.

- Outcomes: measured, below-threshold, and `not_measured` across practice/assessment — completion, stars, attempt, progress, and Specialist visibility per the D-05 oracle table; interim below-threshold per Design section 8; `not_measured` neutral, move on, never wrong (FR-37).

- Silence/noise/replay/sibling farming+presentation-attack seeds (TTS adult/child-like, parent/sibling voice, loudspeaker replay, direct-API audio for bound attempt): own acceptance denominator, rate/repeat bounds. D-05 containment/ceilings include spoof rate/[Section 1](#1-testing-overview) assistance residual+no assessment consequence; assessment speech outcome stated (interim online-only [Section 10](#10-offline-and-sync-testing)).
- D-05 states on-device vs external; external⇒household voice leaves device unless on-device VAD trim proven by incidental-voice sentinel absent payload/logs; counsel household wording+independent deletion trigger mandatory otherwise, else excluded. Mascot-unlock counting stated D-05. Accuracy targets only D-06.

### Privacy

- Silence/mic-denial/service-down/timeout (bound D-05): `not_measured` only. Timeout/navigation discards clip, practice moves on, late verdict ignored (delayed-stub seed landing after next item); real-engine launch evidence. Non-speech equivalent path/recorded absence [Section 17](#17-accessibility-testing) (D-45c). Over-cap neutral `not_measured`, stop-at-cap copy, no storage; truncation Proposed only.
- Bodies/buffers absent logs/tracing/crash RB-07 incl. proxy/framework temp (stream never spool). D-29 config swap disabled/encrypted, dumps disabled, no-spool named (Nginx `proxy_request_buffering off`, `client_max_body_size`=cap+overhead; Node/ASGI ceilings, ASGI streaming/raised `spool_max_size`)+cap−1/cap/cap+1/10×cap/hop (downstream direct-to-service) no-disk-write deleted-inode/block-write evidence.
- Containers Chrome WebM/Opus, Safari MP4/AAC decode launch evidence, list D-05. Praise device-only per-child, never uploaded, clears deletion FR-61; sibling/lock/withdraw sentinel A neither plays nor visible B, raw-store [Section 10](#10-offline-and-sync-testing). Results delete child/account; withdrawal stops processing. Offline `not_measured`/skip, audio never outbox/cache/upload.
- External provider [Section 8](#8-ai-testing) evidence, TLS, no child identifiers; exact key sets; transcript/phoneme/embedding/voiceprint/confidence/background dropped pre-storage/log/display, RB-07 searched; capturing refused.

### Human evaluation

- Minimum known-sample (child voices, false-correct wrong/omitted/sibling/replay+false-wrong) launch-blocking D-06/D-05 (FR-38: no target/claim pre-test; D-05 containment-waiver stated); full pilot D-06 DEF.
- Slices noise/sound/level, age/dialect fairness, device/browser/codec/capture (production constraints+ignored-fallback per browser; quiet-onset VAD slice if trim adopted), articulation never disability label; tuning/held-out split, no pooling fairness slices, two labellers+adjudication, kappa floor D-06 before rates; primary slices/speaker budget in adoption record, rest exploratory.
- Joint rates/slice false-correct, sibling/replay/spoof separate denominator, false-wrong, `not_measured`/all; minimum speakers/slice, cluster-robust interval, no rate without n, governance consent/retention/deletion. Entry engine/caps/synthetic/minimum set.
- Go: adopted containment (exclusion+star parity)/pre-registered per-slice ceilings held-out; D-05 states which. Exit RB-07/`not_measured`/containment/[Section 6](#6-api-testing) rates.

## 10. Offline and Sync Testing

Local-first, no loss/duplication/resurrection (FR-52/61); IndexedDB, reconnect backoff+jitter, per-child order. Sync schema/version D-07.

- Append-only; version D-42, absurd/future bounded/rebased; cursor replay/forgery/rollback, ack never-sent, dedupe account+child+UUID, authorization before dedupe, foreign UUID indistinguishable, UUID 122-bit. Same UUID different payload refused/quarantined (Proposed deviation Design section 9.3, D-42); forged cursor/ack never deletes unacked/skips events.
- Settings per-child last-write-wins, equal-version server receipt, two-device. Server aggregates authoritative, stars never decrease, minutes deduped 04:00. Reject other-parent/deleted/no-consent; interim current-state Design section 9.3.
- Consent-interval Proposed D-42: creation inside active interval; consent epoch (distinct session/tombstone epochs Sections [13](#13-database-testing)/[18](#18-regression-testing)) increments withdraw/delete only; pre-epoch queue purged unsent on reconnect regardless re-consent (seed withdraw→offline→re-consent→reconnect). Assignment revoke never increments consent epoch/purges practice queue (seed revoke-while-offline-pending, practice continuity, [Section 11](#11-authentication-and-authorization-testing) revoke-A-B-untouched); epoch scope D-42 sub-decision. Client time insufficient: server anchor/honest-clock residual.
- Child cache at rest D-14 closure criteria (cannot close without): account-bound partition/purge-or-seal logout/account switch; raw-store sentinels nickname/progress/attempts/outbox/praise after lock/logout/sibling/account switch+sync rejection under new account; if encrypted, key custody (never beside ciphertext), PIN-derivation cost, non-protection (XSS/unlocked sibling) stated; if plaintext, [Section 1](#1-testing-overview) limitation+parent wording. Praise device-only.
- Cleared storage unsynced unrecoverable, honest UI. Device deletion FR-61 server first, session invalidation, online clear; offline purge reconnect/next-open before cached data shown. Max cache age/session/PIN offline D-13 fake-clock beyond bound no cached data/new events/accepted alternative; signed expiry+monotonic elapsed; snapshot rollback limitation+parent wording; never-reconnected cannot wipe.

### Cases

| Case                         | Requirement                                                                                                                                                                                                                                                                                                                                                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| (1) Feedback                 | D-14 deferred/provisional/on-device key exception extraction risk, key absence raw stores unless adopted; provisional feedback never increments displayed star total until server ack (offline-earn→server-refuse→sync seed: total unchanged, never decreases, unearned never preserved); validated never cached/manifested/persisted (online/session-only [Section 8](#8-ai-testing)); offline=approved/fixed only |
| (2) Duplicate/ack-lost       | Once                                                                                                                                                                                                                                                                                                                                                                                                                |
| (3) Long offline             | Order/cursor/minutes 04:00                                                                                                                                                                                                                                                                                                                                                                                          |
| (4) Multi-tab sibling        | Events bound generator/re-confirm never wrong sibling, reconnect once, ack never deletes other unacked, PIN D-02, exhaustion cached                                                                                                                                                                                                                                                                                 |
| (5) Withdrawn/deleted queued | (17)                                                                                                                                                                                                                                                                                                                                                                                                                |
| (6) Staleness                | [Section 13](#13-database-testing)                                                                                                                                                                                                                                                                                                                                                                                  |
| (7) Siblings                 | Usable                                                                                                                                                                                                                                                                                                                                                                                                              |
| (8) Shell/static cache       | No resurrection/outbox loss                                                                                                                                                                                                                                                                                                                                                                                         |
| (9) Clock skew               | D-15 tolerance/day/quota pre-gate; next-day offline preserved                                                                                                                                                                                                                                                                                                                                                       |
| (10) Poison                  | Quarantine parent-visible D-42, later unblocked; partial ack no dup/loss                                                                                                                                                                                                                                                                                                                                            |
| (11) Corrupted/migration     | Prior versions outbox, old shell honest no fabrication, cap/TTL D-42 never silent discard                                                                                                                                                                                                                                                                                                                           |
| (12) Capability              | Practice offline; interim D-14/D-09 scored assessment online-only (offline refused, not queued), chat/ratings/invitations online-only, drafts [Section 7](#7-frontend-testing) tab-memory (reconnect-after-revoke draft test); consent/assignment/deletion online, PIN [Section 11](#11-authentication-and-authorization-testing)                                                                                   |
| (13) Cleared storage         | Above                                                                                                                                                                                                                                                                                                                                                                                                               |
| (14) Burst outage            | No dup/regression [Section 16](#16-performance-testing)                                                                                                                                                                                                                                                                                                                                                             |
| (15) Quota                   | Warn pre-eviction, synced never lost, quota≠time                                                                                                                                                                                                                                                                                                                                                                    |
| (16) Status                  | Counts/oldest, never synced non-empty                                                                                                                                                                                                                                                                                                                                                                               |
| (17) Reconnect               | Validate before upload; withdrawn/deleted purged unsent                                                                                                                                                                                                                                                                                                                                                             |
| (18) Flag matrix             | Flag×prior-approval×cached×synced: rejected/quarantined/edited/flagged-prior-not-approved cached never serve, safety-flagged previously-approved cached serves only until reconnect/cache bound then never ([Section 1](#1-testing-overview) limitation), no validated item in raw stores after withdrawal/restart/sibling-switch, revocation-synced offline never served                                           |
| (19) Attempt integrity       | [Section 6](#6-api-testing) offline class: forged/inflated/unmanifested/future refused, legit manifest accepted, server scoring; D-42 closure plausibility caps (minutes/session-day, items/unit-time, answer-latency floor, backdating vs manifest issue; values D-42) quarantine at cap−1/cap/cap+1, parent/Specialist wording offline progress device-reported, [Section 1](#1-testing-overview) residual        |
| (20) Safari eviction         | ~7 days Home Screen exempt, wipe proxy-only ([Section 1](#1-testing-overview) exit (5)/[Section 13](#13-database-testing) tombstone), honest no survival claim, isolation, persist recorded, guidance pending outbox, no recovery promise                                                                                                                                                                           |
| (21) Kill/reload mid-write   | Answer/outbox/displayed progress one transaction (displayed=acked+outboxed, never either alone); storage-denied/private first run (IndexedDB/SW unavailable) detected, plain-Arabic warning, online-only/refuse stated D-13/D-14                                                                                                                                                                                    |
| (22) Safari-tab→Home Screen  | Consent+outbox+praise in tab, install, first open on/offline—no duplicate child offered, unsynced honesty both contexts, push/session binding; oracle (migrate/warn/tab-authoritative) D-13/D-23                                                                                                                                                                                                                    |

Entry protocol/two devices/synthetic. Exit cases (1)–(22) evidence enumerated, deletion/withdrawn pass, uploading deleted/withdrawn blocking.

## 11. Authentication and Authorization Testing

### Sessions/PIN

- Google-only (FR-01)/session [Section 4](#4-unit-testing)/revocation RB-04/06. D-02 rotation on sign-in/PIN/step-up/allowlist-change/old refused/list/revoke-others/concurrent-privileged cap/notice/residual/second-session/revoke-next-request tested.
- Exact `Set-Cookie` (session+PIN-elevation): `__Host-`/`Secure`/`HttpOnly`/`Path=/`/no-`Domain`/`SameSite`=D-32; JS-storage sentinel/no readable token.
- Interim: FR-02 + per-request checks. Idle re-authentication (fresh-Google/no Specialist PIN sourced) Proposed D-02.
- Child-context idle lock 15 min to picker (sibling-pickup seed/[Section 7](#7-frontend-testing) pre-PIN) or D-02 signed-residual/logout ⇒ account-selection/fresh-Google; never silent SSO/allowlist removal per-request (RB-06).
- PIN [Section 4](#4-unit-testing)/FR-03; D-03 length/max-guesses/24 h/session then fresh-Google/sustained-guessing fake-clock.
- Lockout never blocks safety-actions (fresh-Google same session)/bypass rate-limited D-03.
- Deletion step-up fresh-Google or fresh-PIN+confirmation (Design section 11.2/RB-05/11); PIN-alone refusal Proposed D-03 deviation.
- Fresh Google: Specialist deletion FR-58 (Confirmed). Withdrawal FR-60/Data Copy FR-59: re-authentication, mechanism D-03. Admin config/deletion step-up Accepted: fresh Google or fresh elevation plus confirmation (Design section 11.2).
- Freshness/`auth_time`/`max_age`/`prompt` D-03/double-stale/silent refused; interim fresh-PIN re-entered in destructive-flow.
- Opaque token/server record/immediate revocation/Argon2id (Design section 11.2); PIN complexity/pepper/recovery D-03/fixation never authenticated/deletion online RB-05/11.
- Watched PIN: destructive fresh-Google/residual/elevation server-bound session+tab+action+child D-02 (sibling/action replay refused); PIN-change notice D-23/[Section 14](#14-notification-testing).

### Auth-strength matrix

Proposed D-03; every parent read/write classified session-only/PIN/fresh-PIN/fresh-Google ([Section 6](#6-api-testing) inventory).

| Strength          | Interim scope                                                                                                                                           |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Session-only      | Exception: active-child practice-stars/settings                                                                                                         |
| PIN elevation     | Chat/questionnaire/B3–B8/summaries/progress/contact identifiers/child-list/invitations/ratings/Data Copy status/child-creation/phone-claim/report/block |
| PIN (child-bound) | Child selection/sibling switch until lock/switch/picker pre-PIN [Section 7](#7-frontend-testing)/wrong-sibling/direct-API-swap seeds                    |
| Fresh PIN minimum | Assignment/consent interim (overrides PIN elevation where both could apply)                                                                             |
| Fresh Google      | Specialist deletion FR-58; D-03 classification for Data Copy/withdrawal; deletion fresh-Google or fresh-PIN interim, PIN-alone refusal Proposed D-03    |

- Per-action clocks + boundary-tests D-03; PIN inactivity parent-area only (practice/prefetch/sync/other-tab never extend)/offline PIN server-only locked or local-verifier risk stated.

### Authorization

- [Section 6](#6-api-testing) matrix plus: Admin/Support separate synthetic (Proposed); Support admin-functions SRS section 1.3 never withdrawn.
- Admin FR-48–51. Support denied chat all states incl. reported (FR-50)/contact/edit/export/assignment/prepare-expose/bundle Admin-only (FR-47).
- Support entry: authenticated parent-request (PIN/fresh-auth/one child/purpose/expiry) plus second-person; never as a substitute for parent request (D-44).
- Break-glass only D-44 trigger/scope/notice/[Section 1](#1-testing-overview) limitation/mailbox-claim alone/with-second-person never grants Support/Data Copy/deletion.
- Negatives: mailbox-only/mailbox+second-person-no-parent/sibling/other-child/replay-after-expiry.
- Read caps D-04/no enumeration/projection active-consent exact-key D-08 excl. B3–B8/questionnaire/parent-notice [Section 14](#14-notification-testing).
- Admin Data Copy content-blind/residual alert/prepare/release separation D-44 (admission/bank edit-approve/allowlist/credential second-person/step-up/bulk-alerts/one-admin residual).
- Multi-role D-35/D-44: self-invitation/assignment/chat/rating barred/own application/family/report recusal.
- Support purpose-binding on function-switch: bundle/Data Copy/grouped/credential same-case refused or D-44 residual.
- Credentials SRS section 5 admin-only vs Design section 11.3 own-access conflict D-08/D-36; interim admin-only.
- Reported interim D-09: withdrawn metadata-only/bundle exact-scope/urgent exact-message alert/report/withdraw ordering.
- Per-request enforcement Design sections 11.2–11.3/timestamp-granularity D-08 (day/week/narrows FR-42)/snapshot/coarsening + read-rate cap D-08/D-22.
- Routine-inference paired seeds incl. polling-series/directory rate [Section 12](#12-security-testing)/report/rating no anonymity-promise (inference residual)/block [Section 6](#6-api-testing).
- Closure wording identical revoke/withdraw/block/containment/deletion pairwise/or D-09 residual; never erasure-promise/consent/confirmation wording tested.

### Consent lifecycle

D-16: version stamped/material-change ⇒ pending re-consent.

| State                       | Rule                                                                               |
| --------------------------- | ---------------------------------------------------------------------------------- |
| Pending re-consent          | Specialist/Support denied, practice stated, disposition-table required             |
| Aged-out-13                 | Specialist-read denied interim; disposition-table required                         |
| Authority dispute (interim) | Assignment mutation/Specialist-read/chat/Support frozen/practice explicit          |
| Authority-dispute freeze    | Withdrawal/block/report/entitled deletion/Data Copy always reachable (FR-06/59/61) |

- Disposition table mirrors [Section 13](#13-database-testing): chat/sync/in-flight/assignment/invitations/ratings/reports/blocks/summaries/Data Copy/deletion-continues/generation/speech/push/grouped-inclusion/Specialist-read.
- Held-open races incl. generation/speech landing across transition/deletion/Data Copy reachable both states; D-16 cannot close without table.
- Interim fail-closed: generation/speech paused/Specialist-read denied pending/aged-out/dispute until table decides.
- Guardian attestation shown/stamped with consent-version; interim dispute disposition = all listed surfaces/fail-closed.
- Freezing always-reachable actions = Proposed deviation needing source amendment + counsel D-16/D-17 before failing build/launch consequence stated.
- Freeze expiry/holder-notice/unverified-claim rate+identity bar before freeze bites/seeds dispute→delete/Data Copy/withdraw succeed/claim-spam→legitimate parent still blocks/withdraws.
- Same child/second guardian: no automated cross-account matching without privacy/counsel decision/mailbox-claim/freeze disposition D-16.
- Wording: withdrawal/deletion act on this account's profile-only ([Section 1](#1-testing-overview) limitation)/at-action wording another profile may continue.
- Seed two-guardian/same-Specialist withdraw/delete/Data Copy on A asserting B exact-state (continue-vs-freeze D-16)/Specialist duplicate-projection-behaviour; D-16 cannot close without seed.
- Withdrawal→re-consent opt-ins (reminder/summary/push) resume only as D-16/[Section 14](#14-notification-testing) state; never silently assumed.
- Enrolment outside 7–12/ageing-13 fake-clock/birth-month/year boundary D-16 month-start/end/birth-correction auth-strength + seeds.
- Aged-out→younger correction pending until D-16 re-consent/review (never silent Specialist/practice resume)/dispute→birth/profile edit frozen or explicitly allowed D-16/pending-re-consent correction.
- Material-edit re-confirmation to Specialist/correction-notice pre-existing sessions ([Section 14](#14-notification-testing)) or signed-absence/declining consent no draft-sentinel localStorage/IndexedDB.
- Allowlist stable-subject/recycled-email no inherit ([Section 5](#5-integration-testing))/served legal-hash = stamped version/text-change-without-version fails CI.
- Lost Google: new-account/contact claim alone never release/delete/disposition D-16.

### Relationship matrix

- Single-state + withdrawn/revoke/suspension/deletion pairs mandatory/pairwise generator (denominator/covered/infeasible/seed/version); 3-way consent×assignment×lifecycle; 600 planning never ceiling; D-51 mandatory never cut.
- Thread granularity Open D-09; interim decided parts only (active assignment+consent/parent-readable/revoke-A B-untouched/Data Copy/deletion A-only); A-history after revoke-A blocked.
- Ended: former-Specialist chat read denied next request revoke/withdraw/suspend/delete (parent/bundle unchanged)/mandatory-pairs.
- Pending/rejected/suspended none/unassigned denied/pending-acceptance existence+expiry ([Section 4](#4-unit-testing))/assigned+active read-only/ended parent-readable.
- Re-consent FR-60 interim: practice + accepted assignment Specialist-resume/no reconfirmation precondition (proposed D-41 amendment).
- Never-accepted never resumes unseen/accept refused withdrawal/dispute/block/suspension ([Section 6](#6-api-testing))/expiry/re-consent D-41.
- Re-consent screen plain Arabic lists resuming/distinguishing never-accepted/or none-assigned/seeded.
- Blocked/reported/redacted/hidden never auto-restore/history D-41 Specialist-hidden/parent-full/deleted sessions invalidated/admission ≠ identity-proof.
- Guessed/copied IDs denied no existence; Specialist write/edit/delete/export refused/field-inspection B3–B8/audio/contact/auth/financial/key.
- Next-request timing/rendered data D-44 proactive clear/re-lock open-tabs/offline sentinel/or residual parent-wording; "ends at once" never beyond oracle.
- Commit/serve recheck prefetched-question/speech/chat/Data Copy/assignment/sync/jobs/signed-URLs/mid-operation withdrawal/revoke/deletion never half-applied/delayed-stub hold/land/release.
- Chat transport D-07/D-09 subscription-auth/revoke/withdraw/block disconnect/delivery-after-revoke/upgrade-origin/auth.
- Exit D-51 denominator/unauthorized child-read/write release-blocking [Section 23](#23-bug-reporting).

## 12. Security Testing

Custody/scanners/audit/abuse/transport/privacy-inventory/observability.

### Custody/platform

- Encrypted credential-storage admin-private SRS sections 5–6: key custody/rotation/decryptors/logging/device residual D-32.
- DB admins strong/no developer/break-glass (Architecture section 11)/keys secret-manager Architecture sections 11/15 + Design sections 11.4/15.2 Accepted (separation/leak-replacement SRS section 4/RB-02).
- FastAPI/worker private; Nginx public firewall 80/443 egress Accepted.
- No ads/cross-site tracking Architecture section 2.3/third-party analytics child UI Proposed Design section 11.4/inventory gate/no training Legal A.1.
- Phone unverified: claim interim [Section 6](#6-api-testing) (FR-44 appearance)/duplicate/shared/recycling/per-target D-41 unasserted/verification D-37/expired [Section 13](#13-database-testing) counsel.

### Leakage/access

- PIN lockout durable/no support bypass RB-06/safety-bypass [Section 11](#11-authentication-and-authorization-testing) rate-limited.
- Injection text-only chat/rating/questionnaire/profile/generated; SQL search/bank/sync/prompt [Section 8](#8-ai-testing).
- Logs/traces/errors no names/emails/phones/chat/answers/audio/prompts/tokens/keys/no body auth/speech/sync/chat/AI (Design sections 11.4/14.1/D-24/D-32; FR-13/54 Confirmed).
- Access-log allowlist D-24 never raw IDs; CI prohibited-field scans Proposed.
- Grouped FR-56 regardless cohort vs interim no slice/difference isolating <10 until D-30 (viewers/dimensions/floor/individual Specialist/Support unaffected)/conflict amendment/residual never waives [Section 1](#1-testing-overview).
- Data Copy RB-09 excl. other/account/Specialist/operational/beyond-list D-18/credentials no parent/public/signed-expiry.
- Never-delete admitted+rejected SRS section 5/FR-06/58 (finite rejected retention amendment/not D-52).
- Upload magic/rewrite/archive caps/server keys/malware D-33/`nosniff`/sandbox SVG/HTML/digest/quota/EXIF stripped/opaque names/no uninventoried OCR.

### Scanners/audit

No keys in source/bundles/fixtures/tickets. Ramp Proposed D-33:

| Stage                                                | Tool                                                  | Gate                                                                                                                                                      |
| ---------------------------------------------------- | ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PR                                                   | Gitleaks                                              | Block unsuppressed/leaked cancel/replace RB-02                                                                                                            |
| PR                                                   | Semgrep basic                                         | Block ERROR Critical/High                                                                                                                                 |
| PR+nightly                                           | OSV-Scanner                                           | Block high/critical fixable/egress no code/child-data                                                                                                     |
| Build-out ([Section 1](#1-testing-overview)/D-33 LB) | Trivy; ZAP authenticated synthetic roles; IaC/pentest | ZAP High+agreed Medium (unauthenticated public-shell [Section 22](#22-release-testing)); IaC planted-misconfiguration proof/pentest child-exposure blocks |

- Until landed: deviation/residual + [Section 22](#22-release-testing) conjunction; never launch-gating claim/actions/images pinned/planted-proof each/false-positive register/staging-keys no production-quota/data.
- Audit none sourced (building = Architecture change D-04)/hard-caps + structured-logs; never claim audited/alerts injected/destination-named/delay Proposed 15 min.

### Abuse/standards

- Invitation/chat [Section 6](#6-api-testing)/evasion new Google/same-documents hash flag retained (identity-fraud/no access/data inheritance)/multi-account reset residual.
- Deleted reapply fresh review/retained docs/zero access/data inherit/parent re-register no old data D-35/D-37.
- Quota/spend/kill no client/clock/relogin reset/compromise RB-06/credential disguised/oversized refused.
- Rates shared NAT D-22/speech [Section 9](#9-speech-testing)/spend fairness D-10/same-browser switch sentinel/`no-store` bfcache/fail-closed errors/no user-URL fetch/allowlist no metadata.
- Standards artefact D-33 (owner+date pre-launch)/each test/risk/NA owner+trigger: OWASP Top 10:2025/API 2023/WSTG v4.2.
- ASVS 5.0 L2 subset (+L3 auth/consent/deletion; V16 unmet risk-accepted no-audit; never claim L2; V17 NA; V9 applies).
- V9 token inventory every class: session/PIN-elevation/fresh-auth/CSRF/service-auth/manifest/attempt/signed-URL/Data Copy-link/consent-tombstone-session-epoch/sync-cursor/invitation-claim/push-subscription/each storage medium + V9.1/V9.2 alg/key-source/audience-type/expiry/revocation tests or per-token opacity-proof.
- LLM Top 10 2025 edition+date-checked pinned/re-verified adoption; LLM03 supply-chain named/LLM04 bank-content poisoning/LLM08 NA only if dedupe non-embedding.
- Pentest D-33/counsel D-17 PDPL child/sensitive classification/cross-border hosting/processing/breach clock/rights beyond Data Copy/deletion/subprocessor deletion terms/AI-content disclosure/child assent/closure evidences each asked.

### Transport/privacy/incidents

- Baseline Proposed Design section 11.4/launch-blocking D-32 closure-floor (values D-32/planted weak-header-tests).
- TLS ≥1.2 cipher-posture; HSTS max-age/includeSubDomains stated; CSP enumerated no-inline (`object-src`/`base-uri`/`form-action`/`connect-src`/`worker-src`/`frame-ancestors` none).
- Referrer/[Section 11](#11-authentication-and-authorization-testing) exact-cookies/`no-store`/CSRF [Section 6](#6-api-testing)/`nosniff` general; COOP/CORP decide-or-residual.
- Internal Node↔FastAPI↔PostgreSQL TLS/mTLS + DB/object encryption-at-rest/or explicit private-network-residual + compensating-controls.
- Permissions-Policy mic app-wide Proposed deviation Design section 11.4 speech-pages-only D-32/compensating `getUserMedia` call-site audit/gesture/effective live-policy Chrome/iOS Safari not header-only/pre-acceptance undecided-named/[Section 22](#22-release-testing) no Go undecided.
- Privacy RB-07 pre-release/logging change/incident-artefacts child-free/breach/safeguarding-drill synthetic exposure/grooming/compromised Specialist/admin/provider [Section 6](#6-api-testing).
- Freeze matrix next-request/every-instance/no-cached-delay/second-person re-enable/practice-continuity: chat/invitations/assignment-create-accept/Specialist-read/credential-download/Data Copy-release/grouped/Support/directory-search/speech-kill (capture suppressed/clip discarded/non-speech continues).
- Drafts [Section 7](#7-frontend-testing) in-tab never auto-sent/seeds mid-send/assignment/clip/download/release.
- Third-party/storage inventory hosts/cookies/keys signed-out/pre-consent/parent/child vs allowlist/unknown fails/extension/OS text-services compensating [Section 7](#7-frontend-testing) attributes.
- External recipients category/region/retention/deletion/counsel-evidence/provider change reopens/no legal-conclusion.
- Observability Proposed D-47 threshold/destination/ack/delay/owner/runbook (no rota = no ack-claim)/page spend/auth-spike/disk-TLS/oldest-report/propagation-failure/inject aged-report + failed-withdrawal out-of-hours/fingerprints child-free.
- Exit scanner/matrix/RB-07/inventory.

## 13. Database Testing

### Ownership/RLS

- DB-role/RLS D-20 per-service-matrix (app/worker/migration/admin; FastAPI no DB credential/planted-connection refused).
- Generated role×table×operation planted allow/deny each role/equivalence-classed by table-sensitivity.
- Worker per-job DB roles D-20 (summary cannot delete logs/log-purge cannot read chat) or single-credential residual [Section 22](#22-release-testing) conjunction/migration credential time-boxed expiry/no human-break-glass.
- Planted cross-child seeds/exact production-app role/credential: no-context/B-context/forged-A-by-B → zero rows/refused.
- Cross-child INSERT/UPDATE/DELETE/TRUNCATE + FK-error existence/every child-data-table; `WITH CHECK` policy-inventory.
- Assert `rolsuper`/`rolbypassrls` false/non-owner or FORCE ROW LEVEL SECURITY every child-data-table/`security_invoker` views/no bypassing SECURITY DEFINER.
- Pooler ⇒ SET LOCAL/transaction + connection-reuse-seed (family B sees no A context).
- No RLS ⇒ tested compensating-controls/[Section 22](#22-release-testing) conjunction additionally blocks Go (query-scoping CI/statement-timeout/DB-host-egress-denial); "named" alone never a control.
- Isolation level/lock order stated per concurrent-transition pair (withdraw/sync/quota-spend/assignment) in exit-evidence.
- One owner writes module/schema/table/cross-module published-queries/events (Accepted ownership/named-split Proposed Design Sections [6](#6-api-testing)/[10](#10-offline-and-sync-testing).2)/cross-write-check fails.
- Referential identity/family/assessment/learning/content/speech/`specialist`/invitations/messaging/ratings/notification/admin/config; `care` directory-only; never assignments/no Doctor role/type/table.
- Immutable events never modified by rebuild/summary/metric RB-08.
- Limits 5 children/chat/rating+comment/invitations/quota/placement-named (CHECK/unique/transaction/rate-limiter/invitations/quota window/no CHECK)/concurrent-at-boundary [Section 4](#4-unit-testing).
- Grapheme D-07: DB higher code-point/byte ceiling only/oracle shared-counter [Section 6](#6-api-testing).

### Retention

Artefacts [Section 21](#21-cicd-testing)/notices [Section 14](#14-notification-testing)/waivers [Section 1](#1-testing-overview)/oracle seeds (1)–(3).

- Attempt logs never anonymized/operational+spend-admin no IDs/90-day only/aged seed.
- General/access/DB logs [Section 12](#12-security-testing)/D-24/D-40 (statement-logging off/parameterized-only/`auto_explain` off production/stats-restricted; DB-log retention stated here).
- Provider-token totals/grouped no IDs/re-identification-inspected.
- Bank permanent FR-20 incl. rejected (access-restricted; never served/Data Copy/grouped/export/finite retention FR-20 amendment/counsel-trigger/not D-52)/credentials/review [Section 12](#12-security-testing).
- Invitations expired non-registrant-purge Open D-52/chat/reported delete FR-06/hold only D-34/bundle [Section 6](#6-api-testing)/withdrawn unprocessed D-17/no jobs.
- Data Copy D-18 snapshot/per-surface as-of in copy/concurrent-mutation-seed matches one declared-state/withdrawal/dispute/revoke in preparation per surface.
- Prepared ack/session-end RB-09/expiry Proposed/pending delete child-first.
- Consent-proof/phone-claim Interim Proposed D-52 fields/readers/clock/sentinel re-register.
- Dedupe stores retained-table or purged/consent-epoch sole post-deletion-guard/replay pre-deletion keys refused/no cached-body ([Section 6](#6-api-testing)).

### Deletion seeds

| Seed                   | Assertion                                                                                                                                                              |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| (1) Single child       | Profile/consent/questionnaire/assessment/practice/progress/speech/assignments/invitations/chats/reports/blocks/uploads/Data-Copies/notices/summaries/attempt-logs gone |
| (2) Account            | As (1)/retained-store-table only (parent/siblings gone)                                                                                                                |
| (3) Specialist         | Account/profile/ratings/invitations/blocks gone/access ends/chat parent-readable/credentials+review retained                                                           |
| (4) Mid-cascade        | No half-visible/fault retry/tombstone/orphan sweep                                                                                                                     |
| (5)–(6) Backup/restore | [Section 1](#1-testing-overview) exit (5)/[Section 22](#22-release-testing) snapshot/WAL there/counsel D-40                                                            |
| (7) Sentinels          | Listed below                                                                                                                                                           |

- Seed (1) retains parent/siblings/bank/grouped/credentials+review/provider-token totals/plus exhaustive retained-store-table: actor/access/DB logs/detector counters [Section 6](#6-api-testing)/consent-proof/phone-claim/mailbox/incident mapping/evidence small-counts (fields/readers/clock each/incl. actor-log-disposition).
- Identifier-bearing retained store post-deletion requires SRS FR-06 amendment (counsel-trigger/as FR-20); else purge/identifier-free asserted per store.
- Tombstone/epoch (opaque ID/event/timestamp/named-readers/clock) only if snapshot/WAL enabled [Section 22](#22-release-testing).
- Seed (3) parent-inbox notice copies tombstone/redact/expire D-23/D-52 seeded (name fate retained-table).
- Pending report/block/containment never silently mooted: D-34 hold (set/readers/clock/counsel) or rejected (evidence-loss [Section 1](#1-testing-overview) + wording)/both seeded.
- Counterpart Interim Proposed D-52: invitation binding (child/account/phone) stated; delete-one-sibling seed sibling-invitation fate + counterpart equivalence expiry/cancellation ([Section 11](#11-authentication-and-authorization-testing)).
- Deleted parent phone survives no invitation row/bundles/chat delete with child even if Specialist deleted first/reapplication after child deletion identifier-free history only.
- Sequence report→Specialist-deletes→child-deleted→reapply.
- Seed (4) retry fault DB/object/token/view/named-fault-point + sentinel audit fault-plus-retry/manual-deletion never recovery RB-05/11.
- Seeds (5)–(6) permanent-loss signed-acceptance/cooling-off/none D-44/staging DB-loss drill local practice-continues/no fabricated progress/honest-messaging.
- Seed (7) cache/jobs-no-op/views/counters/push-tokens/logs/object-versions/dead-letter/CDN/search indexes (directory/chat/profile/rating)/`pg_stats` (ANALYZE/vacuum bound)/`pg_stat_activity`/`pg_stat_statements`/DB logs (no audit subsystem [Section 12](#12-security-testing)).
- Post-deletion bank+log join no re-identification ([Section 8](#8-ai-testing) invariant/no linkage-store).
- Provider cascade per recipient (speech artefacts/LLM payloads-logs/Firebase mapping): sent/trigger (request/contractual-expiry)/evidence/counsel-exception D-40/sentinel each/fires child/account deletion + withdrawal/uneffectable-named [Section 1](#1-testing-overview) + wording; never implied total-erasure.
- Ratings/blocks account+Specialist-deletion delete/single-child interim delete/redact comment+attribution (own-child sentinel rating comment seeded) unless D-52 retention-record fields/readers/clock + parent-wording pre-rating/sole-rater recompute/suppression/differencing.
- Cross-child free-text sibling-sentinel chat/rating vs D-18/D-52 oracle; else [Section 1](#1-testing-overview) limitation.
- Post-deletion inference-join: one child/question/attempt/delete/re-identification joining bank item/per-item statistics/operational log/provider-token time-buckets/singleton suppression/coarsening D-30.

### Derived/migrations

- Derived/views refresh-mode/trigger/cadence/max-staleness D-24; interim every deny/freeze-state (deletion/withdrawal/revoke/block/suspend/dispute/pending-re-consent/aged-out) read-excluded at once each surface/held-open-refresh/non-zero-bound [Section 1](#1-testing-overview) limitation.
- Rebuild idempotent/metrics [Section 3](#3-test-strategy)/D-30/grouped [Section 12](#12-security-testing) interim/cohorts 1/9/10/11 admin+anonymized/dimensions D-30.
- Differencing membership-change-deltas above floor (11→10/large-cohort known-timing delete/withdraw/age-out/dispute/every grouped-viewer; D-30 banding/delay/suppression; 10→9 seeded).
- Consent-state inference exclude/band or Product+counsel/withdrawal table rating/grouped/summary/notice/question/bank.
- Attribution tombstone role+ref (per-thread unlinkable across families or linkage D-52)/readers parent+admin bundle/clock/wording D-52.
- Migrations expand-contract/manual-rollback Design section 15.3 Proposed/ephemeral empty+seeded deletion/consent/assignment/retention/fallback same-image [Section 19](#19-test-environments).
- Drop/anonymize attempt-logs outside deletion/delete credentials fails review.
- Production-like volume/concurrent writer/max write-lock Proposed D-43/D-20; DB NOT NULL/UNIQUE/FK/CHECK direct-violation/duplicate-assignment D-19.
- Orphan anti-joins post-deletion/migration defect/bounded idempotent-retry/deadlock sync never ack.
- Drift empty reproduce/N−1→N preserve/diff intended-only/query-plans [Section 16](#16-performance-testing) index + rows/time bound/dropped-index scratch.
- UTC storage/Cairo 04:00 ([Section 4](#4-unit-testing))/entry seeded-inspection staging/ephemeral/exit seeds (1)–(7) + rebuild-equality/production DB admins only ([Section 12](#12-security-testing)).

## 14. Notification Testing

Notifications and prices FR-53–55; notice rules below.

| Notice                         | Rule                                                                                                                                                |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Reminder                       | Parent opt-in FR-34 configured-Cairo time/withdrawn child none (Derived FR-60)                                                                      |
| Summary                        | 14-day minutes/exercises FR-33 plain-push/detail in-platform auth+PIN (interim PIN [Section 11](#11-authentication-and-authorization-testing)/D-03) |
| 30-min                         | Exactly one/session/repeat new-session/child unstopped FR-31                                                                                        |
| Specialist-deletion/suspension | Affected parents in-platform/no child-data (FR-58/RB-04 sourced)                                                                                    |
| Compromise                     | Account-holder (RB-06 sourced/D-23)                                                                                                                 |
| Security notices               | Proposed D-23/not sourced                                                                                                                           |

- Summary scope/anchor/multi-child aggregation D-23/withdrawn none generated/sent Derived FR-60 (resume D-16)/worker-backlog no duplicate/corrupt.
- Per-type max delay + drop-if-late D-23/worker-lag alert D-47; Cairo DST nonexistent/ambiguous reminder-fake-clock seed.
- Specialist-notice withdrawn/inactive-assignment scope interim D-09 (narrowing RB-04 deviation).
- Security interim absent = [Section 1](#1-testing-overview) limitation + [Section 22](#22-release-testing) conjunction/except sourced FR-31/33/34/58/RB-04/06.
- Proposed security: assignment-created/Specialist accept/decline/expire/chat-arrival (classified D-23/D-41)/Data Copy requested/released/child-created/consent-withdrawn/deletion-requested/PIN-changed/Support/bundle/credential access.
- In-platform copy pre-existing sessions/plain-push only if D-23 adopts (no invitation/Data Copy push sourced FR-44).
- D-23 adopted ⇒ acting-session cannot suppress/mark-read/delete others' copies (per-session immutable/expiry-only/negative-test)/deletion notice before destructive-commit or cooling-off D-44 seeded; interim absent [Section 1](#1-testing-overview) limitation only.
- No automated-email/monitored-mailbox legal/privacy only/product never sends; routing tested.

### Consent/content/tokens

- Revoke/opt-out stops enqueue/required copy (inventory-class) continues/re-opt-in clean/re-consent [Section 11](#11-authentication-and-authorization-testing)/per-device opt-out.
- Generic template leaks no routine (name/icon + timing-residual D-23: opt-in or delay/batching).
- Queued FCM/APNs unrecallable: per-type TTL-ceiling D-23 (Firebase 4-week never relied)/display-time suppress/generic-placeholder D-23 (WebKit-constraint)/queued-then-revoke/logout/delete real-device.
- Pending deleted/withdrawn no child-data/resurrection/plain-inspection every type incl. security: no child name/result/skill/chat/Specialist/relationship lock-screen/detail in-platform PIN/counterpart-naming D-23.
- Token consent-stored/removed disable/account-deletion Design section 9.1/logout/switch removal Proposed D-23; interim sourced-triggers.
- Reassignment new-parent sign-in asserted; never different-parent delivery same-device/rotation current-only/token never logs/other-notices.
- Binding scope (device/account/child) D-23/two-sibling delete/withdraw A: B push+security continue/A-queued suppressed/exact-token/mapping-fate.
- `pushsubscriptionchange`/re-sync/404/410 cleanup/VAPID rotation D-23: rotate logged-out/switched/deleted ⇒ no rebind/resurrection/consent-re-checked re-registration.
- Deep links auth+PIN; never child-data shared-device; Firebase down/invalid/revoked no child-impact/retry-storm.
- iOS web push Home-Screen-app only (iOS 16.4+)/Safari-tab cannot subscribe/matrix tab/installed/denied/gesture/child-context refusal.
- Install guidance vs dead-toggle/gesture-only-prompt never child/on-load/denied recovery-copy/min-iOS D-50.
- Inventory generated emitting-paths: trigger/consent-required/push-copy/template/TTL/collapse/topic/idempotency; D-23 values/metadata [Section 12](#12-security-testing).
- Exit consent/plain/single-copy/fallback sourced-notices (Proposed on D-23 adoption)/child-data push release-blocking.

## 15. End-to-End Testing

Journeys: manifest location/owner D-39c.

- Minimum core-list + revoke/block/report containment/re-consent resume/invitation-claim/offline-purge-on-reconnect (+ child-route if D-09 adopts)/manifest extends; never defines.
- Candidate ephemeral synthetic low-cap-stubbing/staging-smoke/manual [Section 18](#18-regression-testing)/real-sampled [Section 8](#8-ai-testing); DB/API facts.
- Global-state journeys (bank/spend/grouped/quota/kill) serial/isolated/CI-classified/delta vs baseline/quiesced/family-parallel own-cleanup/wrong-actor/withdrawn/deleted no render.
- Identity sessions read-only; never post-PIN/sensitive-fresh-context/git-ignored credentials; CI-state destroyed; never upload.
- Failure artefacts short-retention-synthetic scrubbed; never public/production.
- Flaky retry ≤1 named never green/flake DEF report-only D-28 (denominator first-attempt E2E executions candidate-run/budget 2% of 200/<200 pooling ≤3 candidates stated/exceed triage/no waiver/register; flake budget never blocks Go; first-attempt failure still counts under [Section 1](#1-testing-overview), child-safety flake quarantine blocks Go until de-quarantined/replaced [Section 1](#1-testing-overview)/tag owner/class/expiry interim 7 days).
- 20-pass verify two-nights ~14% upper (95%)/fewer reported.
- Playwright fixtures-seed/teardown/setup-bans/trace-parallel/no hand-rolled framework.
- Core journeys (onboarding/practice/speech/chat/withdrawal/deletion/Data Copy) Chrome + Edge + real-Safari (SRS section 2.2 Confirmed/execution-mode/cadence/cost D-50 manual/safaridriver/lab; `playwright-webkit` evidence ≠ Safari) + Android-Chrome AT/practice smoke.
- D-50 devices/versions/depth + unsupported-contexts (in-app webviews/Firefox/Samsung): detection/plain-Arabic open-in-browser guidance/no sign-in-loop/invitation/deep-link state survives switch without token-leakage/honest-mic/PWA degradation.

## 16. Performance Testing

### Bounds/mix

| Bound                | Value/status                                                                    |
| -------------------- | ------------------------------------------------------------------------------- |
| Non-generation p95   | <1 s/≤50 concurrent/SRS section 6, Confirmed aggregate                          |
| Attempt / child-wait | 8 s / ≤10 s backup FR-18 (`t0` [Section 5](#5-integration-testing)), Confirmed  |
| Baseline             | 50 Architecture section 13.2, no growth-multiple Design section 13.2, Confirmed |
| Per-route            | Interim Proposed pre-D-43 <1 s non-speech/sync mix-routes                       |
| Speech/sync          | Size-banded companions per clip-second/sync-event batch/D-43; never <1 s flat   |
| Staging smoke        | Proposed D-43 same mix ≥25 concurrent ≥10 min                                   |
| Beyond baseline      | 2–3× Proposed D-43 report-only                                                  |

| Mix component (% of 50 concurrent virtual users; think-time D-43) | Share |
| ----------------------------------------------------------------- | ----- |
| Answers                                                           | 35%   |
| Progress                                                          | 15%   |
| Session                                                           | 10%   |
| Specialist                                                        | 10%   |
| Chat                                                              | 5%    |
| Admin                                                             | 5%    |
| Speech                                                            | 10%   |
| Sync                                                              | 10%   |

- D-43 defines route-set + request-share-weighting/speech/sync in share-capped or out/smoke same-denominator/quota/spend [Section 8](#8-ai-testing) (Confirmed).
- Per-route binding Proposed D-43 not SRS (D-43 LB sub-decisions; interim defaults)/refused ⇒ D-43 dated-bounds/scope decision/[Section 22](#22-release-testing) limitation only where D-43 records.
- Full load first/major Design section 13.3 (Proposed process [Section 21](#21-cicd-testing)).
- Mix Proposed/integer-counts+rounding published D-43/deviation-mix only once D-43 labels routes+counts/speech/sync companions inside same 50/smoke ≥25 aggregate-p95 only unless minimum-samples/route met.
- Duration/ramp/think/warm-up/arrival-model (open/closed/dropped/throughput/coordinated omission)/estimator one pre-registered/minimum-samples/route from smallest-share/client+server req/s: adopted D-43 pre-run/arithmetic-published/supersede only pre-run-minima.
- Errors/timeouts bound-violating (joint-latency+error)/reruns logged/reported/decision-fixed; never rerun-green.
- Dataset profile pinned D-43 (families/bank/cell/chat/thread/outbox-batch/credential-size/sync-events/search-corpus/five-child Data Copy sized)/shared [Section 13](#13-database-testing) plans.
- Full load+smoke staging production-sized exclusive (Sections [19](#19-test-environments)/[21](#21-cicd-testing))/candidate-ephemeral-no-load/staging:production ratio stated if not production-sized/seed-synthetic never production-stats.
- Combined baseline+prefetch-contention/speech-cap/sync/view/Data Copy/credential-scan/practice-bounds hold/generator-host/Riyadh/saturation/staging exclusive [Section 19](#19-test-environments).
- Beyond-baseline no "holds" until shed-contract (routes/status/Retry-After/partial/queue/fairness); PIN/speech/detector expensive-op-caps [Section 12](#12-security-testing) under load.
- Companions each bound (limitation only D-43-recorded): error/p99 per-route/speech/sync/search/grouped-refresh-window/TBT/heap-cycles D-31.
- Withdraw/revoke/block/report/delete same-load (latency+success-bounds D-43/per-route-minima; never aggregate-only).
- Generation prefetch/timeout/wait/fallback/bank-rates excluded p95 `t0`→display/sync-burst no dup/collapse.
- Low-end RTL cold/warm/lab-LCP/CLS/TBT shell/progress/font/diacritic/estimator/N/throttling D-31/interaction-trace (answer/hint/spacing) CLS + tap-to-paint.
- D-31 closure tap-to-paint p95 bound named-low-end-profile + JS/font-budgets CI + long-task ceiling (values D-31)/or [Section 22](#22-release-testing) limitation re-signed/release + field-aggregate date.
- LCP 2.5 s/CLS 0.1 borrowed lab-budgets/not Core Web Vitals pass; INP unmeasured/no CrUX/RUM; TBT/lab [Section 22](#22-release-testing) limitation unless D-31 parent-aggregate/no child-IDs.
- Lighthouse report/CI throttled-regression/per-PR smoke gross/stubs-sampled real.
- Recovery p95 per failure (window D-43)/no retry-storm; >50 limitation except probe.

### Failure behaviour

- FastAPI/push/worker practice-continues Design section 12.1; PostgreSQL local honest/fault staging record no double-alerts.
- Detector/FastAPI/Firebase/worker down singly+combined: report/block/revoke/withdraw/delete commit-bound D-09/D-47/containment applies/held never delivers on recovery.
- Google outage existing-session practice/PIN + safety-continue; JWKS failure never invalidates all-sessions/object-storage outage practice-unaffected.

## 17. Accessibility Testing

WCAG 2.2 AA: Proposed (D-26).

- Reading-tools persist (FR-29 Confirmed); assessment-accessibility D-26; fixed-content FR-10/11/56 adopted only.
- Enlarged dots/diacritics, plain-Arabic, contrast never colour-alone; no timer/red: assessment Confirmed, practice Derived.
- Keyboard adults-full, children D-26; focus RTL/modal/PIN/chat/deletion.

### House rules

- Child-targets ≥44px; no 2.5.8 spacing/inline exception.
- Dots/diacritics survive 200% scaling/reflow/spacing-overrides (320×256 fixture).
- Reader names/roles/order, stars text, mascot decorative; reduced-motion honoured; speech-denial never blocks.
- Data Copy assistive-order; Arabic never image (D-18).
- Ruler non-occluding, 2.5.7 dragging-alternative; focus unobscured (2.4.11: sticky/ruler/virtual-keyboard).
- PIN paste/autofill (3.3.8, [Section 7](#7-frontend-testing)); audio praise/instructions text-alternatives.
- Errors what/next; child-errors non-technical.
- Dialogs trap/return focus (Proposed); Arabic `lang`/RTL, landmarks/skip-links.
- Errors `describedby`/`invalid`, focus-first; live-feedback never correctness pre-answer.
- Manual-checks generated-inventory; own-data tokens [Section 7](#7-frontend-testing); forced-colors Edge journeys.

### Method and exit

- axe-core route×state inventory (router/story fixtures); diff selects routes; unrun/incomplete=manual-check; waiver [Section 1](#1-testing-overview) only.
- Record planted-violation/readiness/expected-URL/rules-evaluated; suppressions expire; tags `wcag2a,wcag2aa,wcag21a,wcag21aa,wcag22aa`.
- Pre-D-26 binding-core gate: five tags, zero violations, changed adult-routes.
- Binding-core subset binds via D-39b; full-inventory AA Proposed D-26; D-26 widens inventory not level. Manual binding-core 3.2.6/3.3.7/2.4.11/2.5.7/3.3.8.
- D-26 adoption full-inventory; manual keyboard/reader/zoom/RTL.
- Real disabled-users consent/safeguarding/Product; expert≠user.
- AT adoption ([Section 1](#1-testing-overview)); unadopted = [Section 22](#22-release-testing) build-out limitation re-signed per release, never silent waiver.
- Exit (adopted D-26/first launch), single rule: blocker-free onboarding/consent/withdrawal/deletion/chat/assignment/Data Copy/Specialist/report/admin (+child-route if D-09 adopts) keyboard/reader/zoom/touch; practice reader/zoom/touch, keyboard iff adopted.
- AA checklist generated 55-criterion inventory (docs-CI [Section 21](#21-cicd-testing)) pass/fail/NA, axe/manual/AT+journey, Hijaa-controlled surfaces.
- Google sign-in third-party-exclusion; support-route named/owned D-26, never blocker.
- Generated/Data Copy reading-order, `lang`/diacritic-rendering, plain-Arabic D-26.
- Unevidenced process/responsive/AT/non-interference: blocker.
- Child-keyboard+3.3.8 D-26 else blocker, no AA-claim ([Section 22](#22-release-testing)).
- D-26 undecided blocks Go; adopted AA launch-gating (Sections [1](#1-testing-overview)/[22](#22-release-testing)); rejection amendment-only, never limitation; severity [Section 23](#23-bug-reporting).
- Launch AT VoiceOver+Safari/TalkBack+Chrome Arabic-expert, D-50 pairings, Arabic voice/diacritic checks.
- Desktop-reader build-out NVDA+Chrome/JAWS+Edge; no desktop claim until run.
- D-26 closure AT/platform scope satisfying exit-reader + exact launch AA-claim wording.

## 18. Regression Testing

Regression selection is change-scoped; child-safety and non-waivable tests always run.

| Suite      | Rule                                                                      |
| ---------- | ------------------------------------------------------------------------- |
| Merge-core | Ephemeral, mutating                                                       |
| Google     | Manual sign-in/consent [Section 5](#5-integration-testing)                |
| iOS spot   | [Section 14](#14-notification-testing) matrix                             |
| Staging    | Manifest Chrome <5 min interim Proposed D-28, every-deploy, own-synthetic |
| Production | [Section 22](#22-release-testing)                                         |
| Load       | [Section 16](#16-performance-testing)                                     |

- Shrinking subset [Section 1](#1-testing-overview) register.
- Child-safety matrix-tag ([Section 3](#3-test-strategy)) touching-PR fail-safe+candidate; functional nightly+candidate Proposed; contract per-PR; visual below.
- Defect-regression lowest-level FR+ID; requirement-change tests same-PR.
- Model/prompt/validator/speech sampled (Sections [8](#8-ai-testing)/[9](#9-speech-testing)); detector model/threshold/normalization/corpus change ⇒ full [Section 6](#6-api-testing) corpus sensitivity/specificity + D-09 residual re-sign.
- Child-route joins child-safety selection if adopted; invalid staging-config refused; migration synthetic.
- Rollback manual (Design section 15.3), never toggles/stops production-generation; continuity/generation-state, fallback/error probes; fallback staging/ephemeral-only; production p95-watch never load.
- Staging rollback-seed [Section 11](#11-authentication-and-authorization-testing) state-matrix: every deny/freeze/redact/expire state (Sections [6](#6-api-testing)/[11](#11-authentication-and-authorization-testing)/[13](#13-database-testing)) denies closed/unusable/unserved; planted old-code ignorance/state-class defect.
- Selection-ownership CODEOWNERS Proposed (adoption-record); fail-safe lockfiles/images/ingress/shared/ORM/service-worker/CSP/flags/CI default child-safety; unmapped more; planted triggers.
- Nightly full; skipped=selection-defect, triage next-day Proposed.
- Remove/quarantine child-safety non-proposer, superseding-ID same-PR, obsolete/subsumption/low-value; identical/never-failed insufficient; survivor planted-fault [Section 24](#24-test-coverage); removal blocks Go unless replacement shown [Section 1](#1-testing-overview); quarantine [Section 1](#1-testing-overview)/D-28.
- Visual child Chromium changed-PR + candidate Safari/WebKit child-reading fixtures (or signed D-25 limitation); evidence engine-labelled, Arabic-font pinned, baselines CI separate engine/viewport, animations disabled, dynamic frozen-or-masked capture; mapping D-28 question/word/ruler/hints/spacing/mixed.
- Child-reading diff Proposed D-25: binding-core ([Section 1](#1-testing-overview), binds D-39b) interim zero-tolerance DOM/text oracle or named Arabic-reviewer (+delegate/SLA adoption-record) approves PR; tolerance never dot-diff.
- D-25 adopts tool/tolerance (thresholds DEF, reviewer-block LB); reviewer-only closure pre-D-39b dated [Section 22](#22-release-testing) limitation, post-adoption blocks merge; non-reading report-only sampled-reviewer.
- Exit smoke+child-safety+functional ([Section 1](#1-testing-overview)).

## 19. Test Environments

Topology per Architecture section 15.1; candidate-ephemeral+pipeline Proposed ([Section 21](#21-cicd-testing)).

| Environment           | Rule                                  |
| --------------------- | ------------------------------------- |
| Dev/staging/candidate | Synthetic low-cap                     |
| Staging               | Load-exclusive named-owner            |
| Candidate             | Destroyed                             |
| Production            | Real, least-privilege, secret-manager |

- No production child-data dev/staging; destructive/load/fuzz/scan fingerprint-allowlist refuse scratch pre-write; topology [Section 1](#1-testing-overview).
- Staging mirrors auth/PIN/consent/validators/speech/notification/deletion/logging/headers/detector (model/thresholds/normalization/corpus).
- Exposure/isolation D-54 pre-candidate: registration closed/allowlist, indexing off, separate Firebase/VAPID/OAuth/bucket/tokens/cookie-domain/keys; planted-crossing proof.
- Stub timeout/error/unsafe/spend; real low-sampled; compatibility [Section 15](#15-end-to-end-testing).
- Parity normalized config-diff (config/flags/model/detector/migrations/collation-ICU/tzdata/runtime/DB-minor/speech-engine/font versions) vs signed expected-difference allowlist (keys/caps/Firebase/VAPID/OAuth/bucket/cookie-domain); unlisted-drift/planted production-ID fails; legal-hash [Section 11](#11-authentication-and-authorization-testing), fingerprint D-20/D-54.
- Ephemeral PostgreSQL production-major, Docker-fallback same-image; missing-DB not-run never pass; reset migrations/seed/health.
- Operations owner/cadence/budget D-39b; no production auth-bypass; production-smoke [Section 18](#18-regression-testing).
- Synthetic-fencing ([Section 20](#20-test-data) custody) flag named ops-path only, changes alerted/logged, real-account flip refused/alarmed.
- Directory/search/assignment/chat/rating/grouped/bank/spend-quota exclude synthetic (capability-negatives); counted-aggregates named+capped.
- No canary/A/B/shadowing real consent/deletion/auth/speech/generation/chat.
- Monitoring [Section 12](#12-security-testing) alerts/D-47; unfenced no-writes; unadopted D-30 fails [Section 22](#22-release-testing).
- Staging expiry-journeys state clock seed-backdating/clock-control; readiness/snapshot-WAL [Section 22](#22-release-testing).

## 20. Test Data

- Synthetic-only, never production data/keys.
- Production-synthetic D-30 (Sections [19](#19-test-environments)/[22](#22-release-testing)) distinct unguessable/environment, never staging/repo-known, phone collision-checked, named-custody, rotation staff-exit, fencing [Section 22](#22-release-testing).
- Phones controlled; credential-marking metadata-only ([Section 12](#12-security-testing)); speech-consent [Section 9](#9-speech-testing), never general-fixture.
- Legal-inventory child nickname/birth/grade/avatar/metrics/speech, parent first-name/email, Specialist name/phone/email/specialty/workplace/registration-number/specialty-proof+national-ID images (Legal A.2 governs; counsel).
- Projection/Data Copy/deletion-oracle/fields D-08; interim avatar preset-only no photo-upload ([Section 6](#6-api-testing)), fields absent exact-key until D-08.
- Seed matrix (D-45a) generated from [Section 11](#11-authentication-and-authorization-testing) states, [Section 8](#8-ai-testing) bank states, and [Section 13](#13-database-testing) cohorts (siblings/admission-fraud/impersonator/poison-outbox/malware-EXIF/formula-injection names); owner/reset adoption-record.
- Factories deterministic pinned-seed, reserved domains/phones/IDs, Arabic bidi/diacritic/long/emoji/control; deleted-seeds real-flows; versioned/rebuilt; E2E isolated-parallel Proposed; never production-copy/anonymized-production; [Section 16](#16-performance-testing) profile D-43.
- Reset-proof sentinel absent DB/objects/views/jobs/tokens/caches/artefacts/signed-URLs; idempotent twice, ledger-second zero; failure blocks entry.
- Staging credential-purge ≠ production never-delete [Section 12](#12-security-testing).
- Smoke-ledger identity/rows/cleanup/ageing; unreconciled blocks Go.
- Merge-minimum consent/Specialist/assignment/Data Copy/bank/deletion states; full-matrix candidate Sections [11](#11-authentication-and-authorization-testing)/[19](#19-test-environments).
- Exit idempotence/collision/reset (Sections [19](#19-test-environments)/[22](#22-release-testing)).

## 21. CI/CD Testing

PR defects, candidate staging, production smoke/manual rollback; pipeline Proposed extending Design section 15.3.

| Stage           | Runs                                                                                                 |
| --------------- | ---------------------------------------------------------------------------------------------------- |
| PR              | Ephemeral lint/typecheck/unit/integration-API/secret-dependency-SAST/migration, never shared-staging |
| Merge→nightly   | Full/compatibility/scanners                                                                          |
| Candidate       | Build-once, ephemeral E2E/privacy, staging smoke/manual+production-sized exclusive-load D-43         |
| Approval→deploy | Tested-artefact only                                                                                 |
| Post-deploy     | Smoke/performance/fallback, manual rollback                                                          |

- Scanners [Section 12](#12-security-testing); PR duration gate D-20.
- Rows exhaustive front/back/ai/docs; missing-row defect; each +secret-dependency-SAST PR.
- Front (TypeScript/bundler/Vitest D-21) lint/typecheck/unit-component/RTL-accessibility-changed/copy-diagnosis/no-bundle-secrets/consumer-contract.
- Back lint/typecheck/unit/integration-API/contract/auth-privacy/migration; ai lint/typecheck-equivalent/validator-adapter/payload/speech/contract.
- Docs rendering/link/secret/FR/D-ID (exists, home-cites, status, duplicate-paragraph, [Section 8](#8-ai-testing) fixture-completeness, launch-rows, section references, expiry, matrix+[Section 17](#17-accessibility-testing)+interim-index generation)/duplicate heading-D-ID/anchor, pre-adoption D-39a; cross-repo D-39c.
- Contract pinned-refs+exact-key JSON fixtures pre-OpenAPI; scanner ramp/build-out classification D-33.
- Gate-integrity required-checks/branch-protection; workflow/scanner/register/annotation changes non-author Security-approval, trusted base-version, never PR-edited workflow.
- No `|| true`/continue-error/threshold/exclusion/skip without register-entry; new-job scratch fail→pass; cache never results; candidate cache-cold/clean-rebuild provenance.
- Deploy old-shell×new-API, old-code×migrated-DB expand-contract, ai DTO-version; rollback-rehearsal matrix.
- OIDC short-lived least-privilege+environment-reviewers, SHA/digest frozen, read-only per-job elevation, no secret untrusted-checkout, planted runner-proof.
- Production config/kill re-enable second-person; generation-stop break-glass [Section 12](#12-security-testing) logged+retrospective-review.
- PR FR-refs; Confirmed-change lacking tests/docs fails.
- Prohibited-field DTO/log/notification/analytics build-fail Proposed mechanism, Confirmed rules; audio-paths/body-logging RB-07 CI Proposed.
- Flags routing/notification/speech/pricing both/off-rollback, registry-expiry, expired-flag fails; config-bounds Proposed.
- Ephemeral real-PostgreSQL [Section 19](#19-test-environments) never shared/real keys; pinned browser/build/container, `test.only` fails, selection never child-safety.
- Shard-merge attempt-preserving, first-attempt/retry separate, planted-retry proof ([Section 1](#1-testing-overview)).
- Artefacts success+failure, traces/video/HAR failure-only; authenticated child-safety uploads only post Cookie/Authorization/Set-Cookie-redaction+body-allowlist, planted cookie/PIN/chat-body absent-proof.
- Session destroyed [Section 15](#15-end-to-end-testing) manifest; traces 7 days/reports 30 days, pack D-53, named access, leak revokes sessions; secrets masked, never URLs; cancel stale/timeouts; prompt/model/validator golden [Section 8](#8-ai-testing).
- Tools Proposed (D-39b adoption record names coverage/visual/migration, else those gates are not yet enforceable); evidence synthetic, never public secrets.

## 22. Release Testing

Checklist owner/date/pack; sign-offs [Section 1](#1-testing-overview) distinct; Legal family-text (absent blocks only unapproved); Support incident contact; residual acceptor named; mailbox [Section 12](#12-security-testing).

| Decision                                                          | Rule                                                                                                      |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Go                                                                | [Section 1](#1-testing-overview) exit + sign-offs                                                         |
| No-go                                                             | Otherwise (D-51)                                                                                          |
| Proposed not-yet-binding                                          | Never passed/waived                                                                                       |
| Unadopted launch-gating                                           | Build-out limitation                                                                                      |
| Undecided [Section 25](#25-related-documents) launch sub-decision | Blocks Go                                                                                                 |
| Adopted launch-gating                                             | Waivable only [Section 1](#1-testing-overview) register + class sign-off tier (safety/privacy applicable) |
| [Section 1](#1-testing-overview) non-waivable                     | Never                                                                                                     |

- Mixed-item Confirmed/Accepted passes, Proposed adopted/build-out; ADR-005–008 D-29.
- Evidence commits/digests/builds/legal-hash/environment/config/suite/command/time, first-attempt/retry separate, partial-claim only, zero expired-waiver/silent-skip.
- Pack scrubbed Sections [15](#15-end-to-end-testing)/[21](#21-cicd-testing), sign-off-role access, link-expiry, denial tested, small-counts cohort-banded [Section 12](#12-security-testing).
- Tested-artefact promoted never rebuilt; hash-difference retests affected.
- Freeze entry+suite-membership; change-register non-author approver; numbers D-01.

### Production smoke

Synthetic/admin [Section 20](#20-test-data); ledger-cleanup failure blocks; no-write unless fencing [Section 19](#19-test-environments); never improvise/toggle generation (assert [Section 18](#18-regression-testing)).

1. Write: sign-in, practice answer/next wait-bound, bank/fixed-only, provider-calls=0, spend/quota/bank-stats/grouped-exclusion counters; fencing-off shell-only.
2. No-write generation asserted bank-fixed.
3. No-write synthetic-Specialist assigned read-only+unassigned denial; pre-seeded fenced-ledger assignment excluded directory/search/chat/rating/grouped; fencing-off denial-only.
4. No-write grouped no-names, spend/quota sane.
5. Write in-platform synthetic-copy, staging-template, no real-push, device-ledger cleanup.
6. No-write p95 vs [Section 16](#16-performance-testing) (sample/window D-43), error/fallback normal.

Fencing-probes D-30 synthetic-Specialist invisible/unassignable real-parent view; synthetic→real invite/chat/assign refused.

### Go conditions and rollback

- Go [Section 1](#1-testing-overview) classified, parity/fingerprint/exposure/fencing current, waiver-expiry rerun deploy-start, zero undecided launch/feature sub-decisions, deferrable listed, [Section 3](#3-test-strategy) residuals-signed.
- Validity-window D-28; deploy-start recheck S1/S2/scanner-disclosures/provider/model/legal/parity; stale re-sign.
- Child-data flag-enablement/safety-config-loosening (cohort/caps/rates)=release, same Go evidence-surface.
- Restore: backup/restore deferred ([Section 13](#13-database-testing) inventory+[Section 1](#1-testing-overview) limitation+counsel-wording D-40); snapshot/WAL enabled ⇒ tombstone/epoch replay-drill pre-traffic or snapshots disabled; existence alone not Go-blocker.
- Residuals pairwise; compensating-control breaks each forbidden-conjunction.
- Minimum forbidden: single-admin+no-audit+(admin-visible Data Copy or credential-decrypt)+deferred-pentest D-33; all-children DB-role+no-audit+deferred-pentest; report-only chat+no child-route+indefinite assignment+PIN-only creation; unverified guardian+PIN-only assignment/Data Copy/deletion; 30-day session+PIN-only deletion+security-notices absent interim ([Section 14](#14-notification-testing)).
- New-acceptance completing combination fails Go.
- No-go: any [Section 1](#1-testing-overview) non-waivable instance, unapproved legal-text, performance/S2 excess, undecided launch-item.
- Rollback smoke-repeat, [Section 23](#23-bug-reporting) regression pre-next, previous build/flag serving, post-deploy data-compatible.

## 23. Bug Reporting

- Never leak child names/answers/audio/chat/phones/credentials/keys in reports/tickets/screenshots/notes/chat.
- Real-data defect: behaviour+incident-reference/times only; family-mapping access-controlled incident-record, expiry/deletion-proof, never tracker/runbook, denial tested.
- Accidental-disclosure purge ticket/history/AI-tool/chat/note/artefact/mailbox-fan-out/search/downloads, inventory tracker-integrations, owner verifies each; D-34 hold-precedence counsel-decided, drilled (hold wins, bundle restricted).
- No AI/external-tool pre scrub+human-check if child-data suspected.
- Tracker-criterion D-53 edit-history purge/access/retention; impossible-purge fallback revocation+incident, drilled.
- Impact cohort-banded [Section 12](#12-security-testing); exact small-counts restricted-record only.

| Severity | Meaning                                                                                                                                            |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| S1       | [Section 1](#1-testing-overview) list                                                                                                              |
| S2       | Major blocked no safety-breach, zero-allowance in [Section 1](#1-testing-overview) enumerated areas, ≤3 elsewhere [Section 1](#1-testing-overview) |
| S3       | Minor workaround                                                                                                                                   |
| S4       | Cosmetic                                                                                                                                           |

- S1-downgrade [Section 1](#1-testing-overview) safety-tier, distinct Product+Engineering+Security, before/after evidence.
- Priority Pri-1–4 D-51 (P reserved [Section 22](#22-release-testing)); scanner [Section 12](#12-security-testing) block-thresholds start S2 in [Section 1](#1-testing-overview) zero-allowance areas else allowance; finding exposing child-data/audio S1, header-only never; triage-SLA/false-positive D-51.
- Untriaged block-threshold findings count S2/area (zero-allowance blocks Go) until triaged; targets D-51 recorded; unrecorded, S1 same-day mitigation only bound.
- Title rule+FR (`FR-41.2: …`), severity/priority/owner/target/status, builds front-back-ai/browser-device, model/prompt/validator, speech-engine/caps, SW/cache+outbox/cursor, bank-state; no secrets.
- Role/relationship, assignment/consent state+version, queue, shared-device, in-flight operation, synthetic steps/expected/actual, evidence counts/UTC, banded impact, RB-02–11 vs queue.
- Regression lowest, discovery/escaped/near-miss/last-gate, fingerprint stack or FR+surface+state, dedupe, S1/S2 pre-fix result/commit.
- S1: stop/rollback first.
- Safeguarding-containment interim: suspend reported-Specialist chat/new-assignments/existing child-data-read (projection denied, polling change-time seed) all-families pending review, or per-category signed risk-acceptance naming read-retention explicitly; clock D-09/D-51, two-family+both-directions seed, report≠block.
- Minimum-evidence RB-07/02, never paste exposed; synthetic reproduce, S1/S2 cause, sibling-search.
- Reopen-twice design-review pre-third; not-reproducible classified evidence-tried; AI dedupe-first, never auto-close/merge/downgrade possible-S1.
- Postmortem first-escaped S1+same area-cause twice S1/S2, 5 business-days Proposed, action owners/dates, matrix update.
- Close: candidate+staging-smoke regression, section-checklist, pre-fix=reported-symptom; unsafe pre-fix boundary unit-tested; only-passing never closes.

## 24. Test Coverage

Requirement coverage: [Section 3](#3-test-strategy).

| Denominator                                                                                                               | Target                                       |
| ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| Whole-module line authorization/consent/deletion/assignment/chat, validators/quota-spend/bank, speech, FastAPI validators | 90% Proposed adopted-only gate               |
| Changed-code/branch/other (SQL/SW/workers/IaC/prompts/push)                                                               | Per-suite reported, floors D-28, no merged % |

- Modules generated [Section 5](#5-integration-testing)-map; moved-code keeps denominator one-release; child-safety exclusions forbidden.
- Planted-fault/child-safety-branch killed or fail.
- Metrics D-28: escaped S1/S2, near-misses, ageing, quarantine, waivers, duration/flake.
- Exit classified+matrix+AA denominators; code-denominator reported, gated only adopted.

## 25. Related Documents

| Document            | Version | Standing in this document                                                                  |
| ------------------- | ------- | ------------------------------------------------------------------------------------------ |
| README              | —       | Product overview and document index                                                        |
| PRD                 | v3.16   | Confirmed product requirements                                                             |
| Feature List        | v3.16   | Confirmed scope                                                                            |
| SRS                 | v3.16   | Confirmed; wins any disagreement                                                           |
| System Architecture | v0.17.0 | Draft; per-item status binds (Confirmed/Derived/Accepted bind, Proposed/Open via adoption) |
| System Design       | v0.7.0  | Draft; per-item status binds (details Proposed unless marked)                              |
| Runbooks            | v0.7.0  | Draft; Proposed until staging-tested                                                       |
| Legal Drafts        | v3.15   | Non-binding; derived rules tested, not the wording                                         |

### Open decisions this document depends on

Decide-by: SB before blocked work, L launch, FS first Specialist, RC candidate. Class: LB launch-blocking, FB feature-blocking, DEF deferrable; LB/FB = LB if Specialist is in launch scope, else FB (scope decided in D-39b; launch-relevant sub-decisions of D-08/D-36 are LB regardless). Register section lists are home sections, not exhaustive. A decision closes only when all its sub-decisions are decided; owners sign before it binds.

| ID    | Decision                                                                                                                                                                                                                                                                                                                                                                                                                                               | Owner                     | Decide by | Class                                        |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------- | --------- | -------------------------------------------- |
| D-01  | Gate numbers/waiver Sections [1](#1-testing-overview)/[22](#22-release-testing)                                                                                                                                                                                                                                                                                                                                                                        | Product                   | SB        | LB                                           |
| D-02  | Sibling/step-up/PIN context/idle incl. child-context lock trigger/picker-content/autofill-token/elevation-binding/rotation/30-day/concurrent/Specialist-admin re-lock Sections [7](#7-frontend-testing)/[10](#10-offline-and-sync-testing)/[11](#11-authentication-and-authorization-testing)                                                                                                                                                          | Product                   | L         | LB                                           |
| D-03  | Auth-strength parent read+write, PIN cap/offline/strength/guess-bound/Argon2id, freshness-window/auth_time, lockout bypass, deletion deviation Sections [6](#6-api-testing)/[11](#11-authentication-and-authorization-testing)/[14](#14-notification-testing)                                                                                                                                                                                          | Product                   | SB        | LB                                           |
| D-04  | Audit ADR/retention, hard caps [Section 12](#12-security-testing)                                                                                                                                                                                                                                                                                                                                                                                      | Engineering               | L         | LB                                           |
| D-05  | Speech engine/timeout-late-verdict/caps/rate/spend/decode/containment-or-ceilings/spoof-rate/minimum-set-waiver [Section 9](#9-speech-testing)                                                                                                                                                                                                                                                                                                         | Product+QA                | L         | LB                                           |
| D-06  | Kappa floor/minimum-n method [Section 9](#9-speech-testing); full accuracy pilot/statistics/pronunciation post-launch                                                                                                                                                                                                                                                                                                                                  | Product                   | L         | LB; pilot DEF                                |
| D-07  | API/OpenAPI/error/pagination/idempotency/character/chat transport Sections [6](#6-api-testing)/[10](#10-offline-and-sync-testing)/[11](#11-authentication-and-authorization-testing)/[13](#13-database-testing)                                                                                                                                                                                                                                        | Engineering               | SB        | LB                                           |
| D-08  | Projection/questionnaire-field+age-granularity/timestamp-granularity/rating anonymity/rating eligibility-uniqueness-editability/search normalization/admission-status naming/Support/Data Copy blindness/keys/profile moderation/avatar preset-vs-photo Sections [4](#4-unit-testing)/[6](#6-api-testing)/[7](#7-frontend-testing)/[11](#11-authentication-and-authorization-testing)/[20](#20-test-data)                                              | Product+Security          | SB        | LB/FB                                        |
| D-09  | Former-relationship/thread/report-block/chat safeguarding incl. encoded-geo class/presence/bundle/redaction/closure/child safeguarding route/parent-direction containment-probing bound/aggregation lifecycle+field-scope/detector-failure-cap/safety-action outage bound Sections [6](#6-api-testing)/[11](#11-authentication-and-authorization-testing)/[14](#14-notification-testing)/[23](#23-bug-reporting)                                       | Product+Security+Legal    | SB        | LB/FB                                        |
| D-10  | Flag/quarantine/session/quota-spend fallback/safety no-retry/rejected-payload retention/bank-exhaustion/edited direct-approve deviation/report-a-question Sections [4](#4-unit-testing)/[5](#5-integration-testing)/[8](#8-ai-testing)                                                                                                                                                                                                                 | Product                   | L         | LB                                           |
| D-11  | Validators/normalization/curriculum/retroactive purge/originality [Section 8](#8-ai-testing)                                                                                                                                                                                                                                                                                                                                                           | Product+Engineering       | SB        | LB                                           |
| D-12  | Quota counting/spend estimate/month/alert/staging cap Sections [4](#4-unit-testing)/[5](#5-integration-testing)/[8](#8-ai-testing)                                                                                                                                                                                                                                                                                                                     | Engineering               | SB        | LB                                           |
| D-13  | Revocation/staleness/cache/session-offline/shell Sections [6](#6-api-testing)/[7](#7-frontend-testing)/[10](#10-offline-and-sync-testing)                                                                                                                                                                                                                                                                                                              | Engineering               | SB        | LB                                           |
| D-14  | Assessment offline/outbox/poison/encryption-at-rest key-custody/feedback [Section 10](#10-offline-and-sync-testing)                                                                                                                                                                                                                                                                                                                                    | Engineering               | SB        | LB                                           |
| D-15  | Clock skew [Section 10](#10-offline-and-sync-testing)                                                                                                                                                                                                                                                                                                                                                                                                  | Engineering               | L         | LB                                           |
| D-16  | Consent version/material/ageing/birth-correction/dispute/pending-aged surfaces incl. generation-speech-push-grouped-read/duplicate-guardian seed/opt-in resume [Section 11](#11-authentication-and-authorization-testing)                                                                                                                                                                                                                              | Legal                     | L         | LB                                           |
| D-17  | Withdrawn/breach/wording/counsel topics Sections [6](#6-api-testing)/[12](#12-security-testing)/[13](#13-database-testing)                                                                                                                                                                                                                                                                                                                             | Product+Legal             | L         | LB                                           |
| D-18  | Data Copy entitlement/format/snapshot-as-of/cap-pending/release-TTL/chat/deletion Sections [6](#6-api-testing)/[13](#13-database-testing)/[17](#17-accessibility-testing)                                                                                                                                                                                                                                                                              | Product                   | L         | LB                                           |
| D-19  | Duplicate assignments [Section 13](#13-database-testing)                                                                                                                                                                                                                                                                                                                                                                                               | Product                   | FS        | LB/FB                                        |
| D-20  | PostgreSQL/images/hosting/CI/parity-fingerprint/DB roles/per-job worker credential Sections [13](#13-database-testing)/[19](#19-test-environments)/[21](#21-cicd-testing)                                                                                                                                                                                                                                                                              | Engineering               | SB        | LB                                           |
| D-21  | TypeScript/bundler/Vitest [Section 21](#21-cicd-testing)                                                                                                                                                                                                                                                                                                                                                                                               | Engineering               | SB        | LB                                           |
| D-22  | Chat-report rates/fairness/config/cohort-staleness/timing/read volume/invitation day-boundary Sections [6](#6-api-testing)/[12](#12-security-testing)                                                                                                                                                                                                                                                                                                  | Engineering               | L         | LB                                           |
| D-23  | Notices/security-notice list/queued-push TTL-display/reminder/quiet/copy/token binding/subscription-lifecycle/worker-delay-drop-late/summary/push-timing [Section 14](#14-notification-testing)                                                                                                                                                                                                                                                        | Product                   | SB        | LB                                           |
| D-24  | View refresh-mode/max-staleness/log retention/UTC [Section 13](#13-database-testing)                                                                                                                                                                                                                                                                                                                                                                   | Engineering               | L         | LB                                           |
| D-25  | Numeral/Cairo-date/pluralization/expansion/missing-string/bidi/visual engine/thresholds/reviewer Sections [7](#7-frontend-testing)/[18](#18-regression-testing)                                                                                                                                                                                                                                                                                        | Product                   | L         | LB reviewer/visual-block; DEF thresholds     |
| D-26  | Accessibility/child keyboard/3.3.8/AA scope/AT-platform claim/support route [Section 17](#17-accessibility-testing)                                                                                                                                                                                                                                                                                                                                    | Product                   | SB        | LB                                           |
| D-27  | Sampled primary-cells/floor/bounds-unsafe-incorrect-diacritic/multiplicity/provider-cell pooling/judge/corpus/residual rate/post-launch sample-drift [Section 8](#8-ai-testing)                                                                                                                                                                                                                                                                        | Product+Engineering       | SB        | LB                                           |
| D-28  | UAT/quarantine-expiry/smoke-budget/probes/drill-currency Sections [3](#3-test-strategy)/[15](#15-end-to-end-testing)/[18](#18-regression-testing)/[22](#22-release-testing)/[24](#24-test-coverage); coverage-floors/flake/metrics-tuning                                                                                                                                                                                                              | QA                        | L         | LB; coverage-floors/flake/metrics-tuning DEF |
| D-29  | ADR-005–008 Sections [9](#9-speech-testing)/[22](#22-release-testing)                                                                                                                                                                                                                                                                                                                                                                                  | Product+Legal+Engineering | L         | LB                                           |
| D-30  | Analytics/differencing/singleton/synthetic fencing/cohort/grouped viewers-dimensions-floor/denominators/membership-delta Sections [3](#3-test-strategy)/[12](#12-security-testing)/[13](#13-database-testing)/[19](#19-test-environments)/[20](#20-test-data)/[22](#22-release-testing)                                                                                                                                                                | Product                   | L         | LB                                           |
| D-31  | Lab estimator/floor/tap-to-paint/asset-budgets/long-task/memory/INP Sections [7](#7-frontend-testing)/[16](#16-performance-testing)                                                                                                                                                                                                                                                                                                                    | QA                        | L         | LB floor; DEF tuning                         |
| D-32  | Transport/CSRF/CSP-directives/HSTS/cookies/SameSite/forwarded-header trust/internal-TLS/at-rest-encryption Sections [6](#6-api-testing)/[11](#11-authentication-and-authorization-testing)/[12](#12-security-testing)                                                                                                                                                                                                                                  | Engineering               | L         | LB                                           |
| D-33  | Pentest/scanners/ASVS mapping/malware decision Sections [12](#12-security-testing)/[21](#21-cicd-testing); execution build-out                                                                                                                                                                                                                                                                                                                         | Engineering               | L         | LB; execution DEF                            |
| D-34  | Legal hold/pending-report evidence/drill Sections [6](#6-api-testing)/[13](#13-database-testing)                                                                                                                                                                                                                                                                                                                                                       | Legal                     | FS        | LB/FB                                        |
| D-35  | Separation/single-admin/multi-role/subject/reapplication Sections [5](#5-integration-testing)/[11](#11-authentication-and-authorization-testing)/[12](#12-security-testing)                                                                                                                                                                                                                                                                            | Product                   | L         | LB                                           |
| D-36  | Credential access/verification/signed-URL TTL Sections [5](#5-integration-testing)/[7](#7-frontend-testing)/[11](#11-authentication-and-authorization-testing)                                                                                                                                                                                                                                                                                         | Legal+Engineering         | FS        | LB/FB                                        |
| D-37  | Phone claim/duplicate-claim winner/transfer-dispute/inference/invitation disclosure/verification/canonical Sections [6](#6-api-testing)/[12](#12-security-testing)                                                                                                                                                                                                                                                                                     | Product                   | FS        | LB/FB                                        |
| D-38  | Fixed bank/bootstrap/longest-session bound [Section 1](#1-testing-overview)                                                                                                                                                                                                                                                                                                                                                                            | Product                   | SB        | LB                                           |
| D-39a | Enumeration/docs-CI [Section 21](#21-cicd-testing)                                                                                                                                                                                                                                                                                                                                                                                                     | Product                   | SB        | LB                                           |
| D-39b | Adoption, Specialist-at-launch scope, staffing, and operations Sections [1](#1-testing-overview)/[19](#19-test-environments)/[21](#21-cicd-testing)                                                                                                                                                                                                                                                                                                    | Product                   | SB        | LB                                           |
| D-39c | Cross-repo/manifest location-owner-minimum Sections [3](#3-test-strategy)/[15](#15-end-to-end-testing)/[21](#21-cicd-testing)                                                                                                                                                                                                                                                                                                                          | Product                   | SB        | LB                                           |
| D-40  | Derived speech/provider deletion cascade/snapshots-WAL-archiving/vacuum/Firebase/object-cache/attribution Sections [9](#9-speech-testing)/[13](#13-database-testing)                                                                                                                                                                                                                                                                                   | Engineering+Legal         | L         | LB                                           |
| D-41  | Assignment scope/history/decline-before-disclosure/pending key-set-expiry-decline-notice-reassignment-reason/material-edit re-confirm/per-child fan-out cap+rate/pending-accept expiry-re-consent/lifetime-or-periodic reconfirmation+reminder/report caps/per-Specialist cap/nickname-rating/nickname-display-name caps Sections [4](#4-unit-testing)/[6](#6-api-testing)/[7](#7-frontend-testing)/[11](#11-authentication-and-authorization-testing) | Product+Security          | FS        | LB/FB                                        |
| D-42  | Sync versions/cursor/consent interval/epoch-scope/plausibility-caps/staleness/provenance [Section 10](#10-offline-and-sync-testing)                                                                                                                                                                                                                                                                                                                    | Engineering               | SB        | LB                                           |
| D-43  | p95 deviation/aggregate denominator/mix/estimator-samples-errors/dataset/duration/overload/companion incl. safeguarding-writes/migration lock Sections [13](#13-database-testing)/[16](#16-performance-testing)                                                                                                                                                                                                                                        | Engineering               | L         | LB                                           |
| D-44  | Cooling-off/session/rendered disposition/cache/separation/Support break-glass Sections [7](#7-frontend-testing)/[11](#11-authentication-and-authorization-testing)/[13](#13-database-testing)/[14](#14-notification-testing)                                                                                                                                                                                                                           | Product                   | L         | LB                                           |
| D-45a | Seed matrix [Section 20](#20-test-data)                                                                                                                                                                                                                                                                                                                                                                                                                | Product                   | SB        | LB                                           |
| D-45b | Dialect [Section 8](#8-ai-testing)                                                                                                                                                                                                                                                                                                                                                                                                                     | Product                   | L         | LB                                           |
| D-45c | Non-speech [Section 9](#9-speech-testing)                                                                                                                                                                                                                                                                                                                                                                                                              | Product                   | L         | LB                                           |
| D-45d | Risk [Section 3](#3-test-strategy)                                                                                                                                                                                                                                                                                                                                                                                                                     | Product                   | L         | LB                                           |
| D-46  | Child-skill cells/minimum coverage [Section 1](#1-testing-overview)                                                                                                                                                                                                                                                                                                                                                                                    | Product                   | SB        | LB                                           |
| D-47  | Alerts/destination/rota/safeguarding [Section 12](#12-security-testing)                                                                                                                                                                                                                                                                                                                                                                                | Product                   | L         | LB                                           |
| D-48  | IdP double [Section 5](#5-integration-testing)                                                                                                                                                                                                                                                                                                                                                                                                         | Engineering               | SB        | LB                                           |
| D-49  | Attempt integrity/answer-key Sections [4](#4-unit-testing)/[6](#6-api-testing)                                                                                                                                                                                                                                                                                                                                                                         | Engineering               | SB        | LB                                           |
| D-50  | Device/browser depth/Safari execution mode/iOS minimum/AT pairings/charter/unsupported-context matrix Sections [3](#3-test-strategy)/[14](#14-notification-testing)/[15](#15-end-to-end-testing)/[17](#17-accessibility-testing)                                                                                                                                                                                                                       | QA                        | L         | LB                                           |
| D-51  | Severity/priority/postmortem/scanner remediation/matrix count-budget-denominator Sections [11](#11-authentication-and-authorization-testing)/[22](#22-release-testing)/[23](#23-bug-reporting)                                                                                                                                                                                                                                                         | QA                        | L         | LB                                           |
| D-52  | Retention/FR-06 amendment/counterpart/invitation binding/notice copies/attribution/chat-rating/cross-child/consent-proof/mailbox [Section 13](#13-database-testing)                                                                                                                                                                                                                                                                                    | Legal+Product             | L         | LB                                           |
| D-53  | Artefact/bug retention/purge/print-clipboard Sections [6](#6-api-testing)/[7](#7-frontend-testing)/[21](#21-cicd-testing)/[23](#23-bug-reporting)                                                                                                                                                                                                                                                                                                      | Engineering               | L         | LB                                           |
| D-54  | Staging exposure/registration/isolation/production indexing [Section 19](#19-test-environments)                                                                                                                                                                                                                                                                                                                                                        | Engineering               | RC        | LB                                           |
