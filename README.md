# Hijaa — Project Documentation

Hijaa (هجاء) is a web platform that helps children aged 7 to 12 who struggle with Arabic reading. Children practise reading through short, level-based exercises; parents follow skill progress; reviewed doctors can follow linked children and chat with the parent. The MVP is web-only and free for a limited period.

> Hijaa is not a diagnosis tool and not treatment, and it does not replace a specialist.

## Purpose of this repository

This repository holds the **documentation and product specifications** for the whole Hijaa project. It does not contain application code. Use it as the single source of truth for what Hijaa does, its scope, requirements, and legal drafts. The implementation lives in the companion repositories linked below.

## Project repositories

| Repository | Description |
|---|---|
| [hijaa-docs](https://github.com/Mohamed-Shahen-AI/hijaa-docs) | Documentation, product requirements, feature list, SRS, and legal drafts (this repo). |
| [hijaa-front](https://github.com/Roaa672005/Hijaa-front) | Web front end (React). Child practice UI, parent dashboard, doctor and admin interfaces. |
| [hijaa-back](https://github.com/M0hamedabohelal/hijaa-back) | Back end API (Node.js + PostgreSQL). Accounts, progress, doctor links, chat, admin review. |
| [hijaa-ai](https://github.com/Mohamed-Shahen-AI/hijaa-ai) | AI service (Python FastAPI). Generated practice and test questions with automated checks. |

## Documents in this repository

| File | What it covers |
|---|---|
| [PRD.md](PRD.md) | Product Requirements Document: problem, goals and success measures, users, MVP scope (and out-of-scope), competitors, and constraints. |
| [Feature List.md](Feature%20List.md) | Complete list of MVP features with priorities, plus features explicitly out of the MVP. |
| [SRS.md](SRS.md) | Software Requirements Specification: numbered, testable functional requirements for accounts, assessment, AI generation and question bank, speech, progress, doctor features, and admin. |
| [Legal Drafts.md](Legal%20Drafts.md) | First-draft Arabic legal texts (consent, privacy notice, terms of use). **Non-binding drafts pending legal review — not legal advice and not to be shown to users as final.** |

## System overview

- **Users:** child (7–12), parent, reviewed doctor, admin. A teacher/specialist reviews content outside daily platform use.
- **Core flow:** Google sign-in → parent consent and PIN → up to 5 child profiles → 6-question parent questionnaire → fixed initial assessment → practice at levels 0–6 with stories, speech exercises, and AI-generated questions (validated automatically; fallback to approved bank questions, then fixed backup questions).
- **Doctor support:** doctors are reviewed before admission; parents search and link doctors with consent; text chat, ratings, report and block.
- **Admin:** reviews doctors, reports, child progress, and generated questions, and controls AI generation spend.
- **Tech stack:** React front end; Node.js + PostgreSQL back end; Python FastAPI AI service. Mobile (Flutter) app and payments are out of the MVP.

## Documentation conventions

- Requirements in `SRS.md` are numbered (`FR-01`, ...) and testable; cross-reference them in issues and pull requests when implementing or changing behavior.
- `PRD.md`, `Feature List.md`, and `SRS.md` share the same version (currently v3.11) and should be updated together when scope changes.
- Legal drafts are kept separate and clearly marked; source files use the names referenced in the SRS (`PRD.md`, `Feature List.md`, `SRS.md`, `Legal Drafts.md`).
