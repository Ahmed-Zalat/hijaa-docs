# Hijaa: Project Documentation

Hijaa (هجاء) is a web platform that helps children aged 7 to 12 who struggle with Arabic reading. Children practise reading with short, level-based exercises; parents follow progress; reviewed Specialists follow parent-assigned children read only and communicate with the parent through assignment-scoped chat. The MVP is web-only and free for a limited period.

> Hijaa is not a diagnosis tool and not treatment. It does not replace a Specialist.

## Purpose

This repo holds the documentation and product specs for Hijaa. It has no application code. Use it as the single source of truth for what Hijaa does, its scope, requirements, architecture, design, runbooks, and legal drafts. App code lives in the companion repos below.

## Project repositories

| Repo | Description |
|---|---|
| [hijaa-docs](https://github.com/Mohamed-Shahen-AI/hijaa-docs) | Product requirements, feature list, SRS, architecture, system design, runbooks, and legal drafts (this repo) |
| [hijaa-front](https://github.com/Roaa672005/Hijaa-front) | React web front end for child, parent, Specialist, and admin interfaces |
| [hijaa-back](https://github.com/M0hamedabohelal/hijaa-back) | Node.js and PostgreSQL API for accounts, progress, Specialist assignments, chat, admin review |
| [hijaa-ai](https://github.com/Mohamed-Shahen-AI/hijaa-ai) | Python FastAPI service for generated practice and test questions with automated checks |

## Documents

| File | Covers |
|---|---|
| [PRD.md](PRD.md) | Product requirements: problem, goals and success measures, users, MVP scope and out-of-scope items, competitors, constraints |
| [Feature List.md](Feature%20List.md) | MVP features with priorities, plus features excluded from MVP |
| [SRS.md](SRS.md) | Numbered, testable functional requirements for accounts, assessment, AI generation and question bank, speech, progress, Specialist assignment and review, scoped chat, admin |
| [System Architecture.md](System%20Architecture.md) | High-level structure (v0.17.0): components, boundaries, external systems, major flows, constraints, ADRs, traceability |
| [System Design.md](System%20Design.md) | Implementation design for each component: modules, AI generation, speech, local-first sync, data ownership, security, reliability, performance, observability, deployment, configuration |
| [Runbooks.md](Runbooks.md) | Operational runbooks: key rotation, generation stop, Specialist access revocation, parent account or Specialist account deletion, single-child deletion, account compromise, audio privacy checks, grouped metric and materialized view rebuilds, parent data copy, consent withdrawal. No operational backup or restore system in the MVP |
| [Legal Drafts.md](Legal%20Drafts.md) | First-draft Arabic legal texts (consent, privacy notice, terms of use). **Non-binding drafts pending legal review: not legal advice and not to be shown to users as final.** |
| [TESTING.md](TESTING.md) | Testing strategy: unit, integration, API, frontend, AI, speech, offline/sync, authentication/authorization, security, database, notification, end-to-end, performance, accessibility, regression, environments, test data, CI/CD, release, bug reporting, and coverage, with open decisions recorded in the final section |

## Documentation conventions

- Requirements in `SRS.md` are numbered (`FR-01`, ...) and testable. Reference them in issues and pull requests when behavior changes.
- `PRD.md`, `Feature List.md`, and `SRS.md` align to product v3.16. Architecture is v0.17.0, System Design is v0.7.0, Runbooks is v0.7.0, and Legal Drafts is v3.15; all are drafts for review. Update them together when scope changes.
- Legal drafts stay separate and clearly marked. Source file names used in this repository are `PRD.md`, `Feature List.md`, `SRS.md`, and `Legal Drafts.md`.
