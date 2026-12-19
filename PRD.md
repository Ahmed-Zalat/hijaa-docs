# Hijaa, Product Requirements Document

Version 3.12, December 19, 2026

## 1. Summary

Hijaa is a web platform that helps children aged 7 to 12 who struggle with Arabic reading. The child practises reading in short exercises. The parent follows progress. A reviewed doctor can follow linked children and chat with the parent.

The MVP is free for a limited period. Prices show struck through with FREE and مجاني لفترة محدودة: 99 EGP per month, 249 EGP for 3 months, and 899 EGP per year. These are configuration values and can change before any paid launch. There is no payment, no card, and no automatic renewal in the MVP.

## 2. Problem

Many children can speak Arabic but struggle to read it. Arabic reading is hard for them for clear reasons. Letters change shape by position. Dots separate similar letters, such as ب and ت and ث. Short vowels are often missing in normal text. The spoken dialect at home differs from the written language at school.

General Arabic apps for young children do not solve this. They teach letters and words to small children. They do not target older children who already struggle, they do not check the child reading, and they do not link the family to a doctor.

Parents also cannot see clear progress. They need simple results by skill, not a diagnosis and not a comparison with other children.

Hijaa is not a diagnosis tool and not treatment. It does not replace a specialist.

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

**Parent.** No specialist training is assumed. The parent signs in, gives consent, answers the questionnaire, follows progress, searches for a doctor, chats, and rates the doctor.

**Doctor.** No doctor enters the platform before their documents are reviewed. The doctor follows linked children with read only progress, chats by text with parents, and builds a reputation from ratings. The doctor does not edit a plan, does not hear child audio, and does not browse parents.

**Admin.** Reviews doctors and reports, follows child progress for support, and reviews generated questions.

**Teacher or specialist.** A reviewer of content and assessment items. Not a daily platform user in the MVP.

## 5. Scope

### In the MVP

- Web platform in React. Sign in with Google only, with a 30 day session.
- Parent PIN, child profiles, and consent.
- Questionnaire, optional background questions, and a fixed initial assessment.
- Levels 0 to 6 and stories.
- AI generated practice and tests after the initial assessment, with automated checks before display and no human review before the child sees a question. If generation fails, approved bank questions serve first, then fixed backup questions.
- Speech exercises. No accuracy target is written before a human test. The team tests with known samples and decides the success rate from the results.
- Reading help tools, hint ladder, and stars.
- Progress by skill, stars, attempts, active minutes, and a summary every 14 days.
- Daily reminder with parent opt in, mascot customiser, and parent audio praise stored on the device only.
- Doctor review before admission, doctor search, linking with parent acceptance, text chat, ratings, report and block. The doctor sees questionnaire answers labelled as parent answers, and never background answers.
- Doctor invitations inside the website only, 10 per day, ending after 14 days.
- Admin review of doctors, reports, child progress, and generated questions, plus generation stop and spend controls.
- Answers saved on the device and synced when internet returns.
- Web notifications with parent consent, plus a copy inside the platform.
- One notice per session to the parent after 30 minutes of continuous play. The child is not stopped. The parent cannot stop the session from the platform.
- Prices shown struck through with FREE and مجاني لفترة محدودة: 99 EGP per month, 249 EGP for 3 months, and 899 EGP per year. Configuration values, changeable before any paid launch. No payment, no card, and no automatic renewal.

### Out of the MVP

- Flutter mobile app, in a later version.
- Actual payment.
- Doctor edited plans, doctor exports, and multi clinic use.
- Adult reading content.
- Desktop keyboard shortcuts.
- Diagnosis, treatment, and video calls.

## 6. Competitors

Competitors teach general Arabic to young children. Hijaa targets children aged 7 to 12 who struggle with reading, with practice built on Arabic reading problems, speech exercises, generated practice, and doctor follow up.

|  | Lamsa | AlifBee Kids | AyaKids | Hijaa |
|---|---|---|---|---|
| Age | Preschool, 0 to 5 in the store | 3 and up | 4 to 12 | 7 to 12, reading difficulty |
| Focus | Early learning in Arabic and English, 1200 plus games and videos | Arabic and Quran, letter tracing, words with audio, short surahs | Arabic letters, words, reading and writing, Quran games | Arabic reading for children who struggle |
| Checks child speech | No sign of it | No. Audio to copy, no correction of the child sounds | No sign of it | Yes, speech exercises |
| Initial assessment | No | No | No | Yes, questionnaire and fixed tasks, not a diagnosis |
| Doctor and chat | No | No | No | Yes |
| Parent reports | Progress reports | Weekly reports, up to 5 children | Progress tracking | Progress by skill, stars, attempts, active minutes |

AyaKids prices were not verified from a public price page, so they are not stated here as fact.

## 7. Constraints and assumptions

- The MVP is web only. A mobile app comes in a later version.
- Sign in is Google only in the MVP.
- Child progress and answers stay while the account exists, so progress can be followed over time. On account deletion child-scoped data is deleted, while child-specific generated question attempt logs are anonymized by removing child identifiers and anonymized attempt metrics are retained. Doctor documents, the admin audit log, and permanent bank questions with grouped numbers only are retained.
- Doctor documents and the admin audit log are never deleted. Admin access only.
- Generated questions are kept in a permanent question bank. Admins approve, edit, or reject them for backup use.
- Legal texts are non binding, non final drafts in a separate file, legal_drafts.md, until legal review.
- Specialist content comes from research and interviews with specialists, held by the team.
