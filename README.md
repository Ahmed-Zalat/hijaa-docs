# Hijaa: Project Documentation

Hijaa (هجاء) is a web platform that helps children aged 7 to 12 who struggle with Arabic reading. Children practise reading with short, level-based exercises; parents follow progress; reviewed doctors follow linked children and chat with parents. The MVP is web-only and free for a limited period.

> Hijaa is not a diagnosis tool and not treatment. It does not replace a specialist.

## Purpose

This repo holds the documentation and product specs for Hijaa. It has no application code. Use it as the single source of truth for what Hijaa does, its scope, requirements, architecture, design, runbooks, and legal drafts. App code lives in the companion repos below.

## Project repositories

| Repo | Description |
|---|---|
| [hijaa-docs](https://github.com/Mohamed-Shahen-AI/hijaa-docs) | Product requirements, feature list, SRS, architecture, system design, runbooks, and legal drafts (this repo) |
| [hijaa-front](https://github.com/Roaa672005/Hijaa-front) | React web front end for child, parent, doctor, and admin interfaces |
| [hijaa-back](https://github.com/M0hamedabohelal/hijaa-back) | Node.js and PostgreSQL API for accounts, progress, doctor links, chat, admin review |
| [hijaa-ai](https://github.com/Mohamed-Shahen-AI/hijaa-ai) | Python FastAPI service for generated practice and test questions with automated checks |

## Documents

| File | Covers |
|---|---|
| [PRD.md](PRD.md) | Product requirements: problem, goals and success measures, users, MVP scope and out-of-scope items, competitors, constraints |
| [Feature List.md](Feature%20List.md) | MVP features with priorities, plus features excluded from MVP |
| [SRS.md](SRS.md) | Numbered, testable functional requirements for accounts, assessment, AI generation and question bank, speech, progress, doctor features, admin |
| [System Architecture.md](System%20Architecture.md) | High-level structure (v0.10.0): components, boundaries, external systems, major flows, constraints, ADRs, traceability, decision record |
| [System Design.md](System%20Design.md) | Implementation design for each component: modules, AI generation, speech, local-first sync, data schema, security, reliability, performance, observability, deployment, configuration |
| [Runbooks.md](Runbooks.md) | Operational runbooks: database restore, key rotation, generation stop, doctor revocation, account deletion, account compromise, audio privacy checks, grouped metric rebuilds |
| [Legal Drafts.md](Legal%20Drafts.md) | First-draft Arabic legal texts (consent, privacy notice, terms of use). **Non-binding drafts pending legal review: not legal advice and not to be shown to users as final.** |

## Documentation conventions

- Requirements in `SRS.md` are numbered (`FR-01`, ...) and testable. Reference them in issues and pull requests when behavior changes.
- `PRD.md`, `Feature List.md`, `SRS.md`, and `System Architecture.md` align to product v3.11. Architecture is v0.10.0, draft for team review with recorded decisions. Update them together when scope changes.
- Legal drafts stay separate and clearly marked. Source file names are those used in the SRS (`PRD.md`, `Feature List.md`, `SRS.md`, `Legal Drafts.md`).
