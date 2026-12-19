# Hijaa, Software Requirements Specification

Version 3.12, December 19, 2026

## 1. Introduction

### 1.1 Purpose

This document states what the Hijaa system shall do. Each functional requirement is numbered and testable.

### 1.2 Scope

The MVP is a web platform for children aged 7 to 12 who struggle with Arabic reading, their parents, reviewed doctors, and admins. It includes assessment, levels 0 to 6 and stories, AI generated practice, speech exercises, doctor linking and chat, and admin review.

Out of scope: mobile app, actual payment, doctor edited plans or exports, multi clinic use, adult content, desktop keyboard shortcuts, diagnosis, treatment, and video calls.

### 1.3 Definitions

- **MVP:** the first version given to parents. It contains all features in this document.
- **Initial assessment:** fixed tasks and a parent questionnaire, done before practice.
- **Generated question:** a practice question made by an AI model after the initial assessment.
- **Question bank:** the permanent store of generated questions, with admin approval states.
- **Active day:** 04:00 to 04:00 Cairo time.
- **Link:** an accepted connection between a doctor and a child, approved by the parent.

### 1.4 References

- PRD_light.md, product goals, users, and scope.
- feature_list_light.md, feature names and priorities.
- legal_drafts.md, legal texts as non binding, non final drafts in a separate file until legal review. They are not part of this document.

## 2. Overall description

### 2.1 Users

Child, parent, doctor, and admin use the platform. A teacher or specialist reviews content outside daily platform use. Children aged 7 to 12 form one open group. Personalisation is by level and skill only.

### 2.2 Operating environment

The MVP runs in current Chrome, Edge, and Safari browsers. The front end is React. The back end is Node.js with PostgreSQL. AI services run in FastAPI. A Flutter mobile app is a later version.

### 2.3 Assumptions

Parents have a Google account and a device with a browser. Speech exercises need a microphone. If speech cannot be measured, the item is marked not measured, never wrong.

## 3. Functional requirements

### 3.1 Accounts

- **FR-01.** The system shall let parents, doctors, and admins sign in with Google only.
- **FR-02.** The system shall keep a signed in session for 30 days, then ask for sign in again.
- **FR-03.** The system shall protect parent areas with a PIN. PIN elevation shall expire after 15 minutes of inactivity. After 5 consecutive wrong attempts, the system shall temporarily lock PIN entry for 15 minutes with progressive backoff on repeated lockouts. A parent shall reset the PIN only after full parent account re-authentication.
- **FR-04.** The system shall let a parent create up to 5 child profiles, each with separate consent and data.
- **FR-05.** The system shall store no child data before the parent accepts consent.
- **FR-06.** The system shall let a parent delete the account and the child data with it. On deletion, child-specific generated question attempt logs shall be anonymized by removing child identifiers while anonymized attempt metrics are retained. Doctor documents, the admin audit log, and permanent bank questions with grouped numbers only are not deleted.

### 3.2 Assessment

- **FR-07.** The system shall require the 6 question parent questionnaire before exercises open.
- **FR-08.** The system shall show the questionnaire result as a plain total, with no diagnosis wording.
- **FR-09.** The system shall offer optional background questions B3 to B8. They shall never block exercises, never be shown to the child, and not be shared with a linked doctor in the MVP.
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
- **FR-21.** The system shall write provider operational fields (model, time, level, skill, check result) to an admin-only operational log with no child identifiers or personal data, auto-deleted after 90 days. The system shall store each child answer and result for a generated question in a separate child-specific attempt log.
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

### 3.6 Doctor, chat, and ratings

- **FR-39.** The system shall admit no doctor before an admin reviews their documents.
- **FR-40.** The system shall show parents only admitted doctors in search, by name or specialty, with a city filter.
- **FR-41.** The system shall show a doctor child data only after the parent accepts a link, and access shall end at once when the parent revokes it.
- **FR-42.** The doctor view shall be read only: nickname, age, questionnaire answers labelled as parent answers, skill results, exercise progress, and active minutes. No audio and no plan editing.
- **FR-43.** The system shall let a doctor invite a known parent by exact phone number, at most 10 invitations per day, ending after 14 days with no reply.
- **FR-44.** Invitations and messages shall stay inside the website. If the phone number has no account, the invitation shall stay pending against that number and appear when the parent registers with it. The doctor shall see the same neutral reply in both cases.
- **FR-45.** Chat shall be text only, at most 2000 characters per message, and only with an active link.
- **FR-46.** The system shall let a parent rate a doctor with 1 to 5 stars and an optional comment up to 500 characters. The doctor shall see the comment without the parent name.
- **FR-47.** The system shall let a parent or doctor report and block the other side. The admin shall read only reported items.

### 3.7 Admin

- **FR-48.** The system shall let an admin approve, reject, or suspend doctor registrations.
- **FR-49.** The system shall let an admin hide or ignore reported messages and ratings.
- **FR-50.** The system shall let an admin view child progress for support, with no chat, no parent contact details, and no edit or export action.
- **FR-51.** The system shall let an admin stop AI generation at once and return children to approved bank and fixed backup questions.
- **FR-56.** The system shall calculate the PRD success measures from platform records and show them to admins in grouped form, with no child names: return on day 1, day 7, and day 30, with an active day from 04:00 to 04:00 Cairo time; session completion; practice sessions per week for each active child; and the learning signal from the same fixed assessment tasks before and after practice, including correct words per minute against the child's own baseline.

### 3.8 Notifications, sync, and prices

- **FR-52.** The system shall save child answers and progress on the device and sync them when internet returns.
- **FR-53.** The system shall send web notifications only with parent consent, and shall keep a copy of each notice inside the platform.
- **FR-54.** Notification text shall contain no child data beyond a plain notice.
- **FR-55.** The system shall show prices struck through with FREE and مجاني لفترة محدودة: 99 EGP per month, 249 EGP for 3 months, and 899 EGP per year. These shall be configuration values, changeable before any paid launch. The system shall ask for no payment or card in the MVP, and shall set up no automatic renewal.

## 4. External interfaces

- **Google sign in:** identity only. Admin access uses an allowlist of Google accounts.
- **AI model providers:** one direct account per provider. Keys stay on the server, separate for development and production. A leaked key is cancelled and replaced at once.
- **Web notifications:** browser permission from the parent. A notice inside the platform is always kept as a fallback.
- **Microphone:** used only during speech exercises. No child audio is stored.

## 5. Data requirements

- Child progress, attempts, and answers stay while the account exists, so progress can be followed over time. They are deleted when the account is deleted, except child-specific generated question attempt logs are anonymized by removing child identifiers and retained as anonymized attempt metrics.
- Generated questions stay in the bank permanently. The admin bank view shows grouped numbers only, with no child names.
- Doctor documents are never deleted. Admin access only.
- The admin audit log is never deleted. Every admin opening of child progress and every bank decision is logged with who did it and when.
- Parent audio praise stays on the device and is never uploaded.
- Only admins access the production database.
- Provider spend records and generation operational logs are the only records auto-deleted after 90 days. They are admin-only PostgreSQL records with no child identifiers or personal data and are never exported to another logging platform. General structured application logs and metrics follow a separate retention rule with no child personal data.

## 6. Non functional requirements

- **Performance:** normal non generation API responses shall complete in under 1 second at the 95th percentile with up to 50 users at once.
- **Generation timeout:** one model attempt times out after 8 seconds. The child waits at most 10 seconds before a backup question shows.
- **Generation limit:** at most 60 generated questions per child per day. After that, bank questions only.
- **Spend cap:** generation spend is capped at 15 dollars per month per provider, with alerts at 50% and 80%. At 100%, generation stops and bank questions serve.
- **Security:** data is encrypted in storage. Parent areas need the PIN; elevation expires after 15 minutes of inactivity. PIN entry locks for 15 minutes after 5 consecutive wrong attempts with progressive backoff, and a PIN reset needs full account re-authentication. Doctor documents and the audit log are admin only.
- **Privacy:** generation requests carry no child personal data. Notifications carry no child data beyond a plain notice.
- **Availability of practice:** if both models fail, approved bank and fixed backup questions keep practice running with no technical error shown to the child.

## 7. Verification

| Requirement group | How it is verified |
|---|---|
| Accounts FR-01 to FR-06 | Test sign in, session length, PIN elevation, lockout, lockout backoff, PIN recovery, profile limits, consent, and deletion with test accounts. Verify attempt logs are anonymized while anonymized attempt metrics and retained records remain. |
| Assessment FR-07 to FR-11 | Walk the full flow as a parent and child. Check blocking, result wording, optional questions, and resume. |
| Generation and bank FR-12 to FR-25 | Run sample generation across levels and skills. Check structure, checks, retry, fallback, timeout, backup, separated operational and child-specific attempt logs, 90-day operational log deletion, bank states, and that rejected questions are never shown. |
| Curriculum FR-26 to FR-34 | Play each level. Check help steps, stars, reading tools, active minutes, the 30 minute notice, progress, summary, and reminder. |
| Speech FR-35 to FR-38 | Human test with known samples, including child voices. The team records the measured rate and decides the success rate. Check that no audio is stored. |
| Doctor and chat FR-39 to FR-47 | Test review before admission, search, linking, revoke, invitation limits and expiry, pending invitations, chat limits, ratings, report, and block. |
| Admin FR-48 to FR-51 and FR-56 | Test each admin action and check the audit log entry for it. Seed records with known activity and check the grouped success measures, the 04:00 Cairo day boundary, and that no child names show. |
| Sync, notices, prices FR-52 to FR-55 | Cut internet during practice and restore it. Check sync, notice consent and in platform copy, and free price display with no card request. |
| Non functional | Measure API response time under load, generation timeout and spend alerts, and check encryption and admin only access. |
