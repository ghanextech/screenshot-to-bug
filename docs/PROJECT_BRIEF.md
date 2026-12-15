# Project brief — ScreenshotToBug

## Name

ScreenshotToBug (`screenshot-to-bug`)

## One-line description

Turn a screenshot and a few notes into a clearer bug report.

## What is the project about?

A developer utility that drafts a structured bug report from a screenshot and a short user explanation.

## User problem

Developers and QA testers spend time translating screenshots and informal messages into reproducible issue reports. Important environment details or reproduction steps are often missing.

## Proposed idea

Collect a screenshot and a short explanation, generate a structured draft, identify missing details, and export GitHub-ready Markdown.

## Target users

- QA testers
- Frontend and backend developers
- Open-source maintainers

## MVP scope

- [ ] Attach a screenshot and enter a short description.
- [ ] Draft steps to reproduce, expected result, actual result, and environment fields.
- [ ] Ask for missing information rather than inventing it.
- [ ] Allow review and editing before export.
- [ ] Copy or download GitHub issue Markdown.

## Out of scope for the first version

- User accounts, cloud sync, and paid plans unless a later issue demonstrates a real need.
- Unreviewed destructive actions or automatic submission of user data.
- Unsupported claims about accuracy, legal compliance, or guaranteed output quality.
- Mandatory third-party AI services where a useful local or manual workflow is possible.

## Proposed technology stack

| TypeScript + React + Vite | screenshot form and preview |
| Optional Python FastAPI service | image/OCR processing |
| Provider adapter interface | optional LLMs, never required for basic template generation |
| Pydantic / Zod | validated issue schema |
| Vitest + pytest | schema and prompt tests |

## Acceptance criteria for the MVP

- A first-time user can understand the purpose and use the core workflow from the documentation.
- Input validation and failure states are clear.
- Output is verified before the application reports success.
- Automated tests cover the main transformation or workflow.
- Privacy-sensitive data is not collected or transmitted without explicit user action.
- Setup instructions are tested on at least one documented development environment.

## First contribution candidates

- **Create a bug report Markdown template**
- **Add screenshot preview and redaction guidance**
- **Build a provider-neutral generation interface**

## Project status

Documentation and product definition scaffold. Implementation has not yet been completed. Maintainers should update this section as working features land.
