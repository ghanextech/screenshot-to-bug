# ScreenshotToBug

> Turn a screenshot and a few notes into a clearer bug report.

**An open-source utility by [Ghanex Tech](https://github.com/ghanextech).** Built in the open so developers, students, designers, and users can contribute.

![Project status](https://img.shields.io/badge/status-project%20scaffold-blue) ![License](https://img.shields.io/badge/license-Apache--2.0-green) ![Contributions](https://img.shields.io/badge/contributions-welcome-brightgreen)

## What is ScreenshotToBug?

A developer utility that drafts a structured bug report from a screenshot and a short user explanation.

This repository starts with the product definition, technical direction, and contributor documentation. **It is a project scaffold, not a finished application.** Features below are planned until code, tests, and release notes demonstrate otherwise.

## The problem we want to solve

Developers and QA testers spend time translating screenshots and informal messages into reproducible issue reports. Important environment details or reproduction steps are often missing.

## The idea

Collect a screenshot and a short explanation, generate a structured draft, identify missing details, and export GitHub-ready Markdown.

## Who can use it?

- QA testers
- Frontend and backend developers
- Open-source maintainers

## Planned MVP

The first useful version should focus on these user-visible capabilities:

- [ ] Attach a screenshot and enter a short description.
- [ ] Draft steps to reproduce, expected result, actual result, and environment fields.
- [ ] Ask for missing information rather than inventing it.
- [ ] Allow review and editing before export.
- [ ] Copy or download GitHub issue Markdown.

## Proposed technology stack

The stack is a starting proposal. Contributors may suggest alternatives through an issue before a large dependency or architecture change.

| Technology | Purpose |
|---|---|
| TypeScript + React + Vite | screenshot form and preview |
| Optional Python FastAPI service | image/OCR processing |
| Provider adapter interface | optional LLMs, never required for basic template generation |
| Pydantic / Zod | validated issue schema |
| Vitest + pytest | schema and prompt tests |

## Suggested repository structure

```text
screenshot-to-bug/
├── docs/                 # Product, architecture, roadmap, and development docs
├── tests/                # Automated tests and safe fixtures
├── .github/              # Issue and pull request templates
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── SUPPORT.md
├── PRIVACY.md
└── LICENSE
```

The application source folders will be added with the first implementation PR; see [Development setup](docs/DEVELOPMENT.md).

## Getting started

1. Read [the project brief](docs/PROJECT_BRIEF.md) to understand scope and acceptance criteria.
2. Read [CONTRIBUTING.md](CONTRIBUTING.md) before making changes.
3. Check open issues and choose an issue labelled `good first issue` or `help wanted`.
4. Follow [Development setup](docs/DEVELOPMENT.md). The scaffold does not yet contain a runnable application, so implementation PRs should add the relevant package manifests and tests.

## How can anyone contribute?

You do not need to be an employee of Ghanex Tech. Contributions are welcome from beginners and experienced contributors, including:

- **Developers:** implement features, fix bugs, improve performance, write tests, and review code.
- **Designers:** improve usability, responsive layouts, accessibility, and icons.
- **Technical writers:** improve setup guides, examples, troubleshooting, and translations.
- **Testers and users:** report reproducible issues, test edge cases, and suggest useful workflows.
- **Domain contributors:** review requirements, file-format behaviour, privacy, and accessibility.

Start with an issue or discussion for larger changes. Small documentation corrections can usually be submitted directly as a pull request.

## Roadmap

- [ ] **Milestone 1:** Manual structured bug template from screenshot and notes
- [ ] **Milestone 2:** Optional AI draft adapter with missing-field checks
- [ ] **Milestone 3:** GitHub issue export and browser extension exploration

Track detailed tasks in [docs/ROADMAP.md](docs/ROADMAP.md). Roadmap items are proposals, not delivery promises.

## Privacy and safety

Screenshots may contain tokens, customer data, or personal information. Warn users to redact secrets. Do not send screenshots to an AI provider without explicit selection and consent.

Read [PRIVACY.md](PRIVACY.md) and [SECURITY.md](SECURITY.md) before submitting data-handling or security-sensitive changes.

## Project documentation

- [Project brief and requirements](docs/PROJECT_BRIEF.md)
- [Architecture proposal](docs/ARCHITECTURE.md)
- [Development setup](docs/DEVELOPMENT.md)
- [Roadmap](docs/ROADMAP.md)
- [Contributing guide](CONTRIBUTING.md)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Security policy](SECURITY.md)
- [Privacy notes](PRIVACY.md)
- [Support](SUPPORT.md)

## License

Licensed under the [Apache License 2.0](LICENSE). Contributions are submitted under the same license unless a separate written agreement says otherwise.

## Repository topics

`bug-reporting, developer-tools, qa, ai, open-source`

---

Maintained in the open by [Ghanex Tech](https://github.com/ghanextech). Suggestions and contributions are welcome.
