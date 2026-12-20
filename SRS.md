# Hijaa, Software Requirements Specification

Version 3.16, December 20, 2026

## 1. Introduction

### 1.1 Purpose

This document states what the Hijaa system shall do. Each functional requirement is numbered and testable.

### 1.2 Scope

The MVP is a web platform for children aged 7 to 12 who struggle with Arabic reading, their parents, reviewed Specialists, and admins. Specialist is the single external reviewer role. It includes assessment, levels 0 to 6 and stories, AI generated practice, speech exercises, Parent-created Child → Specialist assignments, assignment-scoped chat, and admin review.

Out of scope: mobile app, actual payment, Specialist edited plans or exports, multi clinic use, adult content, desktop keyboard shortcuts, diagnosis, treatment, video calls, and operational backup and restore (post-MVP, TBD).

### 1.3 Definitions

- **MVP:** the first version given to parents. It contains all features in this document.
- **Initial assessment:** fixed tasks and a parent questionnaire, done before practice.
- **Generated question:** a practice question made by an AI model after the initial assessment.
- **Question bank:** the permanent store of generated questions, with admin approval states.
- **Active day:** 04:00 to 04:00 Cairo time.
- **Child → Specialist assignment:** the child-specific relationship created only by a Parent to assign one child to one Specialist. It is separate from consent. It does not create access without active consent, and it remains stored but inactive for access while consent is withdrawn.
- **Data Copy:** an in-platform copy of data for one specific Child requested by that Child's authorized Parent after re-authentication. It is available even while consent is withdrawn without requiring re-consent, contains only data the Parent is entitled to receive under the existing Data Copy policy, is prepared through the authorized Admin-controlled Data Copy process, and is released inside the platform with no email. Requesting or receiving it does not resume processing or Specialist access, and no copy containing deleted Child data may be released after Child deletion.
- **Questionnaire total:** the plain total shown to the parent, with no diagnosis wording.
- **Questionnaire answers:** the parent's individual answers to the six questionnaire questions. They are labelled as parent answers wherever a Specialist sees them.
- **Specialist:** the single external educational/clinical reviewer system role with read-only access to approved child educational and assessment data for children assigned by their Parent and with active consent. Specialist accounts require admin review and admission.
- **Support:** the authorized admin support function. Support cannot access child data while consent is withdrawn.
- **Aggregated AI token usage:** system-level counts by AI model of total input tokens, total output tokens, and total requests, with no user, child, account, or content identifiers.

### 1.4 References

- `PRD.md`, product goals, users, and scope.
- `Feature List.md`, feature names and priorities.
- `Legal Drafts.md`, legal texts as non binding, non final drafts in a separate file until legal review. They are not part of this document.

## 2. Overall description

### 2.1 Users

Child, parent, Specialist, and admin use the platform. There is exactly one external reviewer role: Specialist. Doctor is not a separate authorization role, database role, permission set, or architectural component. A Specialist has read-only access to approved child educational and assessment data only for children currently assigned by their Parent and with active consent. Children aged 7 to 12 form one open group. Personalisation is by level and skill only.

### 2.2 Operating environment

The MVP runs in current Chrome, Edge, and Safari browsers. The front end is React. The back end is Node.js with PostgreSQL. AI services run in FastAPI. A Flutter mobile app is a later version.

### 2.3 Assumptions

Parents have a Google account and a device with a browser. Speech exercises need a microphone. If speech cannot be measured, the item is marked not measured, never wrong.

## 3. Functional requirements

### 3.1 Accounts

- **FR-01.** The system shall let parents, Specialists, and admins sign in with Google only.
- **FR-02.** The system shall keep a signed in session for 30 days, then ask for sign in again.
- **FR-03.** The system shall protect parent areas with a PIN. PIN elevation shall expire after 15 minutes of inactivity. After 5 consecutive wrong attempts, the system shall temporarily lock PIN entry for 15 minutes with progressive backoff on repeated lockouts. A parent shall reset the PIN only after full parent account re-authentication.
- **FR-04.** The system shall let a parent create up to 5 child profiles, each with separate consent and data.
- **FR-05.** The system shall store no child data before the parent accepts consent.
- **FR-06.** The system shall let a parent delete one child independently or delete the parent account. On single-child deletion the system shall delete only that child's personal and application data from active systems: child profile, consent, questionnaire and background answers, assessment attempts and history, learning and practice data, progress, skill and exercise performance, speech results, Child → Specialist assignments, invitations for that child, chats related to that child, reports and reported evidence related to that child, uploaded files and data copies for that child, notifications, summaries, and child-specific generated question attempt logs. The parent account and other children shall remain active and unaffected. On parent account deletion the system shall delete all parent and child personal and application data from active systems: parent account and sessions, parent profile, child profiles, consent, questionnaire and background answers, assessment attempts and history, learning and practice data, progress, skill and exercise performance, speech results, notifications, summaries, Child → Specialist assignments, pending invitations, chat messages, reports and reported evidence, uploaded files, and data copies. Child-specific generated question attempt logs shall be deleted, not anonymized. Generated question bank items, grouped question statistics without child identifiers, Specialist credential documents, and Specialist review records shall not be deleted. The system shall retain only system-level aggregated AI token usage statistics by model that already qualify under the non-user-identifying exception, with total input tokens, total output tokens, and total requests, optionally grouped by day or month, with no user, child, parent, account, content, or other identifier. Withdrawal of consent shall not delete data by itself and shall retain the Child → Specialist assignment inactive for access. Any legal time limit on holding unprocessed data after consent withdrawal is pending legal confirmation.

### 3.2 Assessment

- **FR-07.** The system shall require the 6 question parent questionnaire before exercises open.
- **FR-08.** The system shall show the questionnaire result as a plain total, with no diagnosis wording.
- **FR-09.** The system shall offer optional background questions B3 to B8. They shall never block exercises, never be shown to the child, and not be shared with a Specialist in the MVP.
- **FR-10.** The system shall run fixed initial assessment tasks with a practice item, no visible timer, and no red marks.
- **FR-11.** The system shall save assessment progress per item and resume after the child leaves.

### 3.3 AI generation and question bank

- **FR-12.** After the initial assessment, the system shall generate practice and test questions for the child level, skill, exercise type, and difficulty.
- **FR-13.** The generation request shall contain no child name, background answers, questionnaire answers, audio, or account identifiers.
- **FR-14.** The system shall use Claude Haiku 5.5 first and GPT-6 Luna as fallback.
- **FR-15.** The system shall run automated checks on each generated question before display, with no human review before the child sees it: valid structure, one correct answer, distinct options, clean Arabic, no links or person names, and the requested skill and level.
- **FR-16.** If a question fails a check, the system shall retry once, then use the fallback model with the same checks.
- **FR-17.** The system shall generate the next question while the child answers the current one.
- **FR-18.** If no question is ready after 10 seconds of waiting, the system shall show an approved bank question first, then a fixed backup question if none is approved for that level and skill.
- **FR-19.** The system shall score a generated question by comparing the child answer with the answer key returned with the question.
- **FR-20.** The system shall store every generated question with its options and correct answer in a permanent question bank.
- **FR-21.** The system shall write provider operational fields (model, time, level, skill, check result) to an admin-only operational log with no child identifiers or personal data, auto-deleted after 90 days. The system shall store each child answer and result for a generated question in a separate child-specific attempt log. The child-specific attempt log shall be deleted with that child or with the parent account.
- **FR-22.** The system shall let an admin filter bank questions by level, skill, state, model, and date, and approve, edit, or reject each question.
- **FR-23.** A rejected question shall never be shown again or used as a backup question.
- **FR-24.** The system shall flag bank questions with near 0% or near 100% correct rates over many attempts for admin review.
- **FR-25.** The system shall serve backup questions from approved bank questions first, then fixed backup questions, with no repeat in the same session.

### 3.4 Curriculum and practice

- **FR-26.** The system shall provide levels 0 to 6 and stories in the MVP, open without a daily cap or countdown.
- **FR-27.** The system shall give more help after each wrong try and always let the child move on after the third try.
- **FR-28.** The system shall never remove stars for a wrong answer.
- **FR-29.** The system shall offer word spacing at 1.0, 2.0, and 3.0 times, word cards, and a reading ruler. The setting shall be remembered per child.
- **FR-30.** The system shall record active minutes and show them to the parent.
- **FR-31.** After 30 minutes of continuous activity, the system shall send the parent one notice per session. The child shall not be paused or shown a break screen, and the parent shall not stop the session from the platform.
- **FR-32.** The system shall show parents progress by skill, stars, attempts, and last played, with no comparison to other children.
- **FR-33.** The system shall send a summary every 14 days with active minutes and completed exercises.
- **FR-34.** The system shall offer a daily reminder with parent opt in, a mascot customiser, and parent audio praise stored on the device only.

### 3.5 Speech

- **FR-35.** The system shall provide speech exercises in the MVP.
- **FR-36.** The system shall store no child audio from speech exercises.
- **FR-37.** If speech cannot be measured, the system shall mark the item not measured and move on.
- **FR-38.** No speech accuracy target shall be set in this document before a human test with known samples. The team shall decide the success rate from test results.

### 3.6 Specialist, assignment, invitation, chat, and ratings

- **FR-39.** The system shall admit no Specialist before an admin reviews their documents.
- **FR-40.** The system shall show parents only admitted Specialists in search, by name or specialty, with a city filter.
- **FR-41.** The Parent is the only actor who creates a Child → Specialist assignment. The system shall let a Parent assign a specific Child to a specific admitted Specialist. Admin shall not assign children, and the Specialist shall not create, assign, or remove assignments. There is no all-children or global Specialist scope. The system shall show a Specialist child data only for a child currently assigned to that Specialist by their Parent and with active consent. If either an active Parent-created assignment or active consent is absent, the Specialist cannot access the Child. The Parent may revoke an assignment, and access shall end at once when the Parent revokes it.
- **FR-42.** The Specialist view shall be read-only for assigned children with active consent: nickname, age, the plain questionnaire total, individual questionnaire answers labelled as parent answers, skill results, exercise progress, and active minutes. No child audio, no plan editing, no edit or delete action, no parent authentication/security data, no financial data, and no unrelated parent private data.
- **FR-43.** The system shall let a Specialist invite a known parent by exact phone number, at most 10 invitations per day, ending after 14 days with no reply. An invitation does not create a Child → Specialist assignment; the Parent separately assigns a specific Child to the Specialist.
- **FR-44.** Invitations and messages shall stay inside the website. If the phone number has no account, the invitation shall stay pending against that number and appear when the parent registers with it. The Specialist shall see the same neutral reply in both cases.
- **FR-45.** Chat shall be text only, at most 2000 characters per message, and only between a parent and a Specialist currently assigned to that parent's Child. New chat messages require both an active Parent-created Child → Specialist assignment and active consent. A Specialist cannot open or access chats with unrelated parents or unrelated parent conversations. When consent is withdrawn, the Specialist loses chat access and the chat closes while remaining readable to the parent while the parent account exists. When an assignment ends by parent revoke or Specialist self-deletion, the chat closes and stays readable to the parent while the parent account exists. Chat is deleted only when the parent deletes the child or account.
- **FR-46.** The system shall let a parent rate a Specialist with 1 to 5 stars and an optional comment up to 500 characters. The Specialist shall see the comment without the parent name.
- **FR-47.** The system shall let a parent or Specialist report and block the other side within an assigned parent–Specialist communication scope. The admin shall read only reported items.

### 3.7 Admin

- **FR-48.** The system shall let an admin approve, reject, or suspend Specialist registrations.
- **FR-49.** The system shall let an admin hide or ignore reported messages and ratings.
- **FR-50.** The system shall let an admin view child progress for support only while that child's consent is active, with no chat, no parent contact details, and no edit or export action. While consent is withdrawn, the child's educational, assessment, practice/progress, speech, questionnaire/background, uploaded files, and evidence data shall be inaccessible to Support. Normal Support handling shall not access, inspect, prepare, or expose withdrawn child data. Support may continue general account and product assistance without exposing withdrawn child data and may explain the Data Copy process only at a general level. This restriction does not block the Parent's separate Data Copy request under FR-59 through the authorized Admin-controlled Data Copy workflow.
- **FR-51.** The system shall let an admin stop AI generation at once and return children to approved bank and fixed backup questions.
- **FR-56.** The system shall calculate the PRD success measures from platform records and show them to admins in grouped form, with no child names: return on day 1, day 7, and day 30, with an active day from 04:00 to 04:00 Cairo time; session completion; practice sessions per week for each active child; and the learning signal from the same fixed assessment tasks before and after practice, including correct words per minute against the child's own baseline.

### 3.8 Specialist account deletion and data copy

- **FR-57.** The Specialist view shall be read-only and limited to the defined child educational and assessment data: educational profile, assessment results, individual questionnaire answers labelled as parent answers, assessment history, learning progress, skill and exercise performance, and educational analytics. It is available only for children currently assigned to that Specialist by their Parent and with active consent. It shall exclude children not assigned to that Specialist, children whose consent is withdrawn, chat with unrelated parents, parent contact details, parent account and authentication data, security credentials, financial data, admin controls, background B3 to B8, and every edit or delete action. Specialist–parent chat is limited to the scope in FR-45.
- **FR-58.** The system shall let a Specialist delete their own account after fresh Google re-authentication. On deletion the account, sessions, profile, received ratings, and pending invitations shall be deleted, access and assignments for that Specialist shall end immediately, chats shall close and stay readable to the parent while the parent account exists, affected parents shall be notified in the platform, and Specialist credential documents and review records shall be retained as admin-only records. Child educational data shall not be deleted.
- **FR-59.** The system shall let an authorized Parent request a Data Copy for one specific Child from settings after re-authentication. The request shall be available even while that Child's consent is withdrawn, and re-consent shall not be required before requesting or receiving the Data Copy. The copy shall contain only data the Parent is entitled to receive under the existing Data Copy policy and shall not expand Parent access to Specialist-only or unrelated data. An Admin shall prepare the copy through the authorized Admin-controlled Data Copy workflow and release it inside the platform to the Parent after re-authentication. The system shall send no email. Normal Support handling shall not access, inspect, prepare, or expose withdrawn Child data, and Support may explain the Data Copy process only at a general level. Requesting or receiving a Data Copy shall not resume Child-data processing or Specialist access. If the Child is re-consented before release, the pending request shall remain valid under the same Data Copy policy and shall not require a new request. If the Child is deleted before release, the system shall delete the pending request and prepared copy under the existing deletion policy and shall not release any Data Copy containing deleted Child data.

### 3.9 Notifications, sync, and prices

- **FR-52.** The system shall save child answers and progress on the device and sync them when internet returns.
- **FR-53.** The system shall send web notifications only with parent consent, and shall keep a copy of each notice inside the platform.
- **FR-54.** Notification text shall contain no child data beyond a plain notice.
- **FR-55.** The system shall show prices struck through with FREE and مجاني لفترة محدودة: 99 EGP per month, 249 EGP for 3 months, and 899 EGP per year. These shall be configuration values, changeable before any paid launch. The system shall ask for no payment or card in the MVP, and shall set up no automatic renewal.

### 3.10 Consent withdrawal

- **FR-60.** The system shall let a parent withdraw consent for one child from settings after re-authentication. On withdrawal the system shall stop practice and exercises for that child at once, stop new processing of the child's data, cancel pending invitations for that child, make the child inaccessible to the Specialist, and make the child's data inaccessible to Support. The existing Child → Specialist assignment shall remain stored but inactive for access. Withdrawal shall not by itself delete child data or end the assignment; the child data shall remain stored and unprocessed on the same child profile, and the system shall show the deletion action. Withdrawal shall not block the Parent from requesting or receiving a Data Copy for that Child under FR-59, and re-consent shall not be required for Data Copy. Requesting or receiving a Data Copy shall not itself resume practice, processing, or Specialist access. If the parent chooses deletion, the system shall delete the applicable child data under the single-child deletion part of FR-06; deletion remains separate from consent withdrawal and Data Copy. If the parent gives consent again, practice shall resume on the same child profile, the existing Child → Specialist assignment shall remain valid, and Specialist access may resume using that existing assignment when consent is active; a new Specialist invitation or assignment shall not be required solely because consent was withdrawn. Any legal time limit on holding unprocessed data after consent withdrawal is pending legal confirmation.

### 3.11 Deletion on devices

- **FR-61.** When a parent deletes one child or deletes the parent account, the system shall complete authoritative server-side deletion first and invalidate active sessions for the affected parent account. Every client or device that is online and receives the deletion or session invalidation shall clear its affected local data. A device that is offline at deletion cannot be remotely wiped while offline; when it next opens the application or reconnects, it shall validate current session, account, and child state before showing cached child data, detect that the child or account was deleted, clear affected IndexedDB and local data, clear locally stored praise audio for the affected child or account, and delete pending offline outbox events for the deleted child or account. It shall not upload those old outbox events after deletion and shall not allow the deleted child or account to become usable again from stale local data. No device inventory or complex per-device tracking is required for the MVP.

## 4. External interfaces

- **Google sign in:** identity only. Admin access uses an allowlist of Google accounts.
- **AI model providers:** one direct account per provider. Keys stay on the server, separate for development and production. A leaked key is cancelled and replaced at once.
- **Web notifications:** browser permission from the parent. A notice inside the platform is always kept as a fallback.
- **Microphone:** used only during speech exercises. No child audio is stored.

## 5. Data requirements

- Child progress, attempts, and answers stay while the child profile and parent account exist, so progress can be followed over time. They are deleted completely when the parent deletes that child or deletes the parent account. On single-child deletion, only that child's data is deleted and the parent account and other children stay active. Child-specific generated question attempt logs are deleted with the child or account; no anonymized attempt record is retained.
- Chat messages and reported evidence are deleted when the parent deletes the child or the parent account. They have no separate retention or moderation copy outside active application data. Withdrawing consent or ending an assignment does not delete chats; chats close and stay readable to the parent while the parent account exists.
- Child → Specialist assignments are created only by a Parent for a specific Child and Specialist. Admin does not assign children, and Specialist cannot create or remove assignments. There is no all-children or global Specialist scope. A Specialist sees only children currently assigned to that Specialist by their Parent.
- Specialist access requires both an active Parent-created Child → Specialist assignment and active consent. Support access to child data also requires active consent. Withdrawal makes the child inaccessible to the Specialist and Support, cancels pending invitations, retains the assignment stored and inactive, and does not delete child data. When consent is restored, the same child profile resumes, the existing assignment remains valid, and access resumes based on that existing assignment; a new invitation or assignment is not required solely because consent was withdrawn.
- A Parent authorized for a specific Child may request a Data Copy from settings while consent is active or withdrawn, without re-consenting. The copy contains only data the Parent is entitled to receive, is prepared through the authorized Admin-controlled Data Copy workflow, and is released inside the platform after re-authentication with no email. Normal Support handling cannot access, inspect, prepare, or expose withdrawn Child data and may explain the process only generally. Re-consent before release keeps a pending request valid without requiring a new request. If the Child is deleted before release, the pending request and prepared copy are deleted and no Data Copy containing deleted Child data is released. Requesting or receiving a Data Copy does not resume processing or Specialist access.
- New chat messages require an active Parent-created assignment and active consent, and chat is scoped to the valid Specialist–Parent relationship created through the assigned Child. Specialists cannot access unrelated parent conversations or unrelated parent private data. While consent is withdrawn, the Specialist loses chat access and the chat closes, remaining readable to the parent while the parent account exists.
- When consent is withdrawn for a child, withdrawal does not delete data automatically. The child's data stays on the same child profile and is not processed while the parent decides. The parent can delete that child or give consent again. Any legal time limit on holding unprocessed data after withdrawal is pending legal confirmation.
- Generated questions stay in the bank permanently. The admin bank view shows grouped numbers only, with no child names. Grouped question statistics contain no child identifiers.
- The system retains system-level aggregated AI token usage statistics by model: total input tokens, total output tokens, and total requests, optionally by day or month. The statistics contain no user, child, parent, email, name, nickname, account identifier, request content, questionnaire answers, chat content, prompts, or child data, and are not user-level analytics. They remain after child or account deletion only as already permitted by this non-user-identifying exception.
- Specialist credential documents are never deleted. Admin access only.
- No operational backup or restore system is part of the MVP. Operational backup and restore are post-MVP and TBD and do not affect MVP implementation design.
- Parent audio praise stays on the device and is never uploaded. Local deletion behavior follows FR-61.
- Only admins access the production database.
- Provider spend records and generation operational logs are the only records auto-deleted after 90 days. They are admin-only PostgreSQL records with no child identifiers or personal data and are never exported to another logging platform. General structured application logs and metrics follow a separate retention rule with no child personal data.

## 6. Non functional requirements

- **Performance:** normal non generation API responses shall complete in under 1 second at the 95th percentile with up to 50 users at once.
- **Generation timeout:** one model attempt times out after 8 seconds. The child waits at most 10 seconds before a backup question shows.
- **Generation limit:** at most 60 generated questions per child per day. After that, bank questions only.
- **Spend cap:** generation spend is capped at 15 dollars per month per provider, with alerts at 50% and 80%. At 100%, generation stops and bank questions serve.
- **Security:** data is encrypted in storage. Parent areas need the PIN; elevation expires after 15 minutes of inactivity. PIN entry locks for 15 minutes after 5 consecutive wrong attempts with progressive backoff, and a PIN reset needs full account re-authentication. Specialist credential documents are admin only.
- **Privacy:** generation requests carry no child personal data. Notifications carry no child data beyond a plain notice.
- **Availability of practice:** if both models fail, approved bank and fixed backup questions keep practice running with no technical error shown to the child.

## 7. Verification

| Requirement group | How it is verified |
|---|---|
| Accounts FR-01 to FR-06 | Test sign in, session length, PIN elevation, lockout, lockout backoff, PIN recovery, profile limits, consent, and deletion with test accounts. Verify single-child deletion deletes only that child's data, including assignments, invitations, and child-related chats, while the parent account and other children remain active and unaffected. Verify parent account deletion deletes all parent and child personal and application data from active systems, child-specific attempt logs are deleted, chat and reported evidence are deleted, and only non-identifiable aggregated AI token usage by model (input tokens, output tokens, requests) remains. |
| Assessment FR-07 to FR-11 | Walk the full flow as a parent and child. Check blocking, result wording, optional questions, and resume. Check that the parent sees the total, the Specialist sees individual answers labelled as parent answers only for assigned children with active consent, while B3 to B8 stay hidden. |
| Generation and bank FR-12 to FR-25 | Run sample generation across levels and skills. Check structure, checks, retry, fallback, timeout, backup, separated operational and child-specific attempt logs, 90-day operational log deletion, bank states, and that rejected questions are never shown. |
| Curriculum FR-26 to FR-34 | Play each level. Check help steps, stars, reading tools, active minutes, the 30 minute notice, progress, summary, and reminder. |
| Speech FR-35 to FR-38 | Human test with known samples, including child voices. The team records the measured rate and decides the success rate. Check that no audio is stored. |
| Specialist assignment, chat, ratings FR-39 to FR-47 | Test review before admission, search, Parent-only assignment of one specific Child to one specific Specialist, that Admin and Specialist cannot create or remove assignments, and that no all-children scope exists. Check unassigned and withdrawn-consent children are denied, assignment revoke, invitation limits and expiry, that invitations do not create assignments, scoped Parent–Specialist chat limits, denial of unrelated parent chats, ratings, report, and block. |
| Specialist deletion and data copy FR-57 to FR-59 | Sign in as a Specialist and check the read-only scope, that unassigned and withdrawn-consent children are denied, that edit/delete and parent authentication/security/financial data are denied, and that B3 to B8 stay hidden. Confirm scoped chat works only for assigned children's parents and unrelated parent conversations are denied. Delete a Specialist account and check access and assignments end, chats close and remain readable to the parent, affected parents are notified, child data remains, and credential and review records remain. Request a Data Copy as the authorized Parent for a specific Child with active consent and again while consent is withdrawn; confirm re-consent is not required, the copy contains only Parent-entitled data, preparation and release use the authorized Admin-controlled Data Copy workflow, release is in-platform after re-authentication, and no email is sent. Confirm normal Support handling cannot access, inspect, prepare, or expose withdrawn Child data and may explain the process only generally. Re-consent before release keeps the pending request valid without a new request. Delete the Child before release and confirm the pending request and prepared copy are deleted and no copy containing deleted Child data is released. |
| Consent withdrawal FR-60 | Withdraw consent for one child and check practice stops, new processing stops, pending invitations cancel, the child is inaccessible to the Specialist and Support, the assignment remains stored but inactive, and deletion remains available. Check withdrawal alone does not delete data and data stays unprocessed on the same profile. Check choosing deletion starts single-child deletion only and leaves the parent account and other children active. Confirm the Parent can request and receive a Data Copy for the withdrawn Child without re-consenting, that the request does not resume processing or Specialist access, and that a pending Data Copy is not released containing Child data if the Child is deleted first. Give consent again and check practice resumes on the same profile and Specialist access resumes using the existing assignment without a new invitation or assignment solely because of withdrawal. Check that re-consent before Data Copy release keeps the pending request valid without a new request. Check Specialist chat is closed while withdrawn and stays readable to the parent. |
| Deletion on devices FR-61 | Delete one child and then a parent account with one client online and another client offline. Check server-side deletion completes first and active parent sessions are invalidated. Check the online client clears affected local data. Check the offline client cannot be remotely wiped while offline; on next open or reconnect it validates state before showing cached data, clears affected IndexedDB data, praise audio, and pending outbox events, does not upload old outbox events, and does not allow the deleted child or account to be used from stale local data. |
| Admin FR-48 to FR-51 and FR-56 | Test each admin action and check its resulting state. Verify child progress support access is denied for withdrawn-consent children and normal Support handling cannot access, inspect, prepare, or expose their child data; Support may explain the Data Copy process only generally, while the separate authorized Data Copy workflow remains available to the Parent under FR-59. Seed records with known activity and check the grouped success measures, the 04:00 Cairo day boundary, and that no child names show. |
| Sync, notices, prices FR-52 to FR-55 | Cut internet during practice and restore it. Check sync, notice consent and in platform copy, and free price display with no card request. |
| Non functional | Measure API response time under load, generation timeout and spend alerts, and check encryption and admin only access. |
