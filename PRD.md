# Hijaa, Product Requirements Document

Version 3.16, December 20, 2026

## 1. Summary

Hijaa is a web platform that helps children aged 7 to 12 who struggle with Arabic reading. The child practises reading in short exercises. The parent follows progress. A reviewed Specialist can follow children assigned by their parent, with read-only access to educational data, and communicate with the associated parent through assignment-scoped chat.

The MVP is free for a limited period. Prices show struck through with FREE and مجاني لفترة محدودة: 99 EGP per month, 249 EGP for 3 months, and 899 EGP per year. These are configuration values and can change before any paid launch. There is no payment, no card, and no automatic renewal in the MVP.

## 2. Problem

Many children can speak Arabic but struggle to read it. Arabic reading is hard for them for clear reasons. Letters change shape by position. Dots separate similar letters, such as ب and ت and ث. Short vowels are often missing in normal text. The spoken dialect at home differs from the written language at school.

General Arabic apps for young children do not solve this. They teach letters and words to small children. They do not target older children who already struggle, they do not check the child reading, and they do not connect the family to a Specialist.

Parents also cannot see clear progress. They need simple results by skill, not a diagnosis and not a comparison with other children.

Hijaa is not a diagnosis tool and not treatment. It does not replace a Specialist.

## 3. Goals and success measures

Goals are measured from platform records and fixed assessment tasks. An active day runs from 04:00 to 04:00 Cairo time.

| Measure | How it is measured | Reference point |
|---|---|---|
| Return after 7 days | Children active on day 7, divided by children who started | Education apps sit near 9% at the median. Well designed apps reach 15% to 25%. For Hijaa, 10% to 15% is in the market range. 25% is a stretch goal, not a pass mark. |
| Return after 1 and 30 days | Children active on day 1 and day 30 | Market reference points are near 25% on day 1 and 4% on day 30. |
| Session completion | Completed sessions, divided by started sessions | Lesson completion near 70% is the floor. 85% is a stretch goal. |
| Practice frequency | Sessions per week for each active child | 3 to 4 sessions per week is strong for education apps. |
| Learning signal | Same fixed tasks before and after practice, for the same child | Fewer letter substitution errors, better word decoding, and more correct words per minute on a fixed text. The child is compared with their own start, not with other children. |

Learning results from generated questions are not used as proof of progress. Generated questions change each time, so they are not a fair test.

The system calculates these measures from platform records and shows them to admins in grouped form, with no child names.

## 4. Users

**Child, 7 to 12.** One open group with no age split. Personalisation is by level and skill only. The child needs clear text, kind feedback, and no punishment for mistakes. Stars are never removed.

**Parent.** No specialist training is assumed. The parent signs in, gives consent, answers the questionnaire, follows progress, searches for a Specialist, assigns a specific child to a Specialist, chats with that Specialist about the assigned child, and rates the Specialist.

**Specialist.** Specialist is the single system role for the external educational/clinical reviewer. No Specialist enters the platform before their documents are reviewed and they are admitted by an admin. A Specialist can view only children currently assigned to them by that child's Parent, with read-only access to the approved educational and assessment data, including individual questionnaire answers labelled as parent answers, and only while consent is active. The Specialist can exchange scoped text chat with the Parent associated with an assigned child. The Specialist cannot assign or remove children, edit a plan or child data, hear child audio, access unrelated Parents or unrelated Parent conversations, access parent authentication/security data, access financial data, access children not assigned to them, or access children whose consent is withdrawn. Background answers B3 to B8 stay hidden.

**Admin.** Reviews Specialists and reports, follows child progress for support only while consent is active, reviews generated questions, and handles parent data copy requests. When consent is withdrawn, the child's educational, assessment, practice, speech, questionnaire/background, uploaded files, and evidence data are inaccessible to Support. Support may continue general account and product assistance without exposing withdrawn child data, and may explain the Data Copy process only at a general level. A Parent may still request a Data Copy for that child without re-consenting; the authorized Admin-controlled Data Copy workflow prepares and releases it inside the platform after parent re-authentication, limited to data the Parent is entitled to receive. Admin/Specialist assignment of children is not permitted.

## 5. Scope

### In the MVP

- Web platform in React. Sign in with Google only, with a 30 day session.
- Parent PIN, child profiles, and consent. A Parent can withdraw consent for one child from settings after re-authentication. Practice stops immediately, no new processing takes place, the child becomes inaccessible to the Specialist and Support, pending invitations cancel, and the existing Child → Specialist assignment remains stored but inactive for access. Withdrawal does not delete data, and deletion remains available.
- Parent-created Child → Specialist assignment. A Parent can assign a specific child to a specific admitted Specialist. Parent is the only actor who creates assignments. Admin does not assign children, and Specialist cannot create or remove assignments. There is no all-children or global Specialist scope. A Specialist can see only children currently assigned to that Specialist by their Parent, and access requires both an active Parent-created assignment and active consent.
- Child-specific deletion. A parent can delete one child independently without deleting the parent account or the parent's other children. Only that child's data is deleted, including that child's assignments, invitations, and related chats; the parent account and other children remain active.
- Parent account deletion. A parent can delete the account, which deletes all parent and child data under the deletion policy, including assignments, invitations, and chats.
- Questionnaire, optional background questions, and a fixed initial assessment.
- Levels 0 to 6 and stories.
- AI generated practice and tests after the initial assessment, with automated checks before display and no human review before the child sees a question. If generation fails, approved bank questions serve first, then fixed backup questions.
- Speech exercises. No accuracy target is written before a human test. The team tests with known samples and decides the success rate from the results.
- Reading help tools, hint ladder, and stars.
- Progress by skill, stars, attempts, active minutes, and a summary every 14 days.
- Daily reminder with parent opt in, mascot customiser, and parent audio praise stored on the device only.
- Specialist review before admission, Specialist search, Parent-created child assignment, scoped Parent ↔ Specialist chat, ratings, report, and block. The parent sees the plain questionnaire total. The Specialist sees the individual questionnaire answers for assigned children with active consent, labelled as parent answers, and never background answers B3 to B8.
- Specialist invitations inside the website only, 10 per day, ending after 14 days. An invitation does not create an assignment; the Parent assigns a specific child separately.
- Specialist account deletion, which ends access immediately, closes chats for the Specialist while keeping chats readable to the parent while the parent account exists, and notifies affected parents in the platform.
- Parent data copy on request for a specific Child, prepared through the authorized Admin-controlled Data Copy process and released inside the platform after parent re-authentication. A Parent may request and receive the copy even while that Child's consent is withdrawn; re-consent is not required. The copy contains only data the Parent is entitled to receive under the existing Data Copy policy. If the Child is re-consented before release, the pending request remains valid under the same policy and does not require a new request. If the Child is deleted before release, no Data Copy containing deleted Child data is released. No email is sent.
- Admin review of Specialists, reports, child progress for support while consent is active, and generated questions, plus generation stop, spend controls, and parent data copy requests. Support cannot access, inspect, prepare, or expose child data while consent is withdrawn; general account and product assistance may continue without exposing withdrawn child data, and Support may explain the Data Copy process at a general level. Data Copy preparation and release remain the separate authorized Admin-controlled workflow for the specific Child and requesting Parent.
- Answers saved on the device and synced when internet returns.
- Web notifications with parent consent, plus a copy inside the platform.
- One notice per session to the parent after 30 minutes of continuous play. The child is not stopped. The parent cannot stop the session from the platform.
- Prices shown struck through with FREE and مجاني لفترة محدودة: 99 EGP per month, 249 EGP for 3 months, and 899 EGP per year. Configuration values, changeable before any paid launch. No payment, no card, and no automatic renewal.

### Out of the MVP

- Flutter mobile app, in a later version.
- Actual payment.
- Specialist edited plans, Specialist exports, and multi clinic use.
- Adult reading content.
- Desktop keyboard shortcuts.
- Diagnosis, treatment, and video calls.
- Operational backup and restore system (post-MVP, TBD).

## 6. Competitors

Competitors teach general Arabic to young children. Hijaa targets children aged 7 to 12 who struggle with reading, with practice built on Arabic reading problems, speech exercises, generated practice, and Specialist follow up.

|  | Lamsa | AlifBee Kids | AyaKids | Hijaa |
|---|---|---|---|---|
| Age | Preschool, 0 to 5 in the store | 3 and up | 4 to 12 | 7 to 12, reading difficulty |
| Focus | Early learning in Arabic and English, 1200 plus games and videos | Arabic and Quran, letter tracing, words with audio, short surahs | Arabic letters, words, reading and writing, Quran games | Arabic reading for children who struggle |
| Checks child speech | No sign of it | No. Audio to copy, no correction of the child sounds | No sign of it | Yes, speech exercises |
| Initial assessment | No | No | No | Yes, questionnaire and fixed tasks, not a diagnosis |
| Specialist and chat | No | No | No | Yes |
| Parent reports | Progress reports | Weekly reports, up to 5 children | Progress tracking | Progress by skill, stars, attempts, active minutes |

AyaKids prices were not verified from a public price page, so they are not stated here as fact.

## 7. Constraints and assumptions

- The MVP is web only. A mobile app comes in a later version.
- Sign in is Google only in the MVP.
- There is one external reviewer system role: Specialist. Doctor is not a separate authorization role, database role, permission set, or architectural component.
- Child progress and answers stay while the child profile and account exist, so progress can be followed over time. Specialist access requires an active Parent-created Child → Specialist assignment and active consent. Support access to child data requires active consent and is unavailable while consent is withdrawn. When consent is withdrawn, practice stops, no new processing of the child's data takes place, pending invitations cancel, and the child becomes inaccessible to the Specialist and Support; the existing assignment remains stored and inactive, and withdrawal does not delete data. If the parent gives consent again, the same child profile resumes, the existing assignment remains valid, and Specialist access can resume; a new invitation or assignment is not required solely because consent was withdrawn. A Parent may request and receive a Data Copy for a specific Child while consent is withdrawn without re-consenting; the copy is prepared through the authorized Admin-controlled Data Copy process, limited to data the Parent is entitled to receive, and released inside the platform after re-authentication with no email. Re-consent before release keeps a pending Data Copy request valid without requiring a new request. If the Child is deleted before release, no Data Copy containing deleted Child data is released. Requesting or receiving a Data Copy does not resume child-data processing or Specialist access; those require re-consent under the existing assignment/consent rules. New chat messages require an active assignment and active consent; while consent is withdrawn, chat closes and stays readable to the parent while the parent account exists. Chat is deleted only when the parent deletes the child or account. The parent can delete one child or the account. Deleting one child deletes only that child's personal and application data from active systems, including the child profile, consent, questionnaire and background answers, assessments, practice data, progress, skill and exercise performance, speech results, Specialist assignments, invitations, chats related to that child, reports and report evidence related to that child, uploaded files and copies, notifications, summaries, and child-specific attempt logs. The parent account and other children remain active. On parent account deletion, all parent and child personal and application data is deleted from active systems, including parent account and profile, child profiles, consent, questionnaire and background answers, assessments, practice data, progress, skill and exercise performance, speech results, Specialist assignments, pending invitations, chat messages, reports and report evidence, uploaded files, notifications, summaries, and data copies. Child-specific attempt logs are deleted, not anonymized. Only system-level aggregated AI token usage by model (input tokens, output tokens, requests) with no user or child identifiers remains, plus Specialist credential documents and review records, permanent bank questions, and grouped counts without child identifiers. No operational backup or restore system is part of the MVP; backup and restore are post-MVP and TBD. When the parent deletes one child or the parent account, the server deletes server-side data first and invalidates active sessions for the affected parent account; every online client clears its affected local data, and an offline device clears affected local data, locally stored praise audio, and pending outbox events on its next open or reconnect before showing cached child data, never uploads old outbox events, and does not allow stale local data to make the deleted child or account usable. Any legal time limit on holding unprocessed data after consent withdrawal is pending legal confirmation.
- Specialist credential documents and review records are never deleted. Admin access only.
- Generated questions are kept in a permanent question bank. Admins approve, edit, or reject them for backup use.
- Legal texts are non binding, non final drafts in a separate file, `Legal Drafts.md`, until legal review.
- Specialist content comes from research and interviews with Specialists, held by the team.
