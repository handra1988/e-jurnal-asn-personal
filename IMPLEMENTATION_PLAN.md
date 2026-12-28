# Implementation Plan — E-Jurnal ASN Personal

## Working method

Copilot Agent must inspect first, then implement one phase at a time. Each phase ends with tests, build verification, privacy review, and a concise report. Do not generate the whole application in one large change.

## Phase 0 — Repository reconnaissance
- Inspect repository, current branch, package manager, existing app, and deployment settings.
- Read PRD and supporting documents.
- Identify whether a repository subpath is required for GitHub Pages.
- Return plan and risks before editing.

**Exit criteria:** agreed task plan; no code changes required.

## Phase 1 — Project foundation
- Initialize or normalize Vite project.
- Establish folder structure and scripts.
- Add base HTML, responsive CSS, design tokens.
- Implement app shell and five navigation destinations.
- Add generic empty states.
- Add lint/test/build scripts where appropriate.

**Exit criteria:** app builds; responsive navigation works; no private data; initial UI follows design tokens.

## Phase 2 — Persistence foundation
- Add IndexedDB wrapper and schema.
- Implement versioning and migration framework.
- Add repositories and validation.
- Add profile/preferences stores.
- Keep initial journal database empty.
- Add synthetic unit tests.

**Exit criteria:** create/read/update/delete smoke tests; persistence after reload; migration tests.

## Phase 3 — Journal management
- Template and manual journal forms.
- Timeline and date grouping.
- Edit, archive, delete confirmation.
- Search and filters.
- Duration and overnight handling.
- Overlap warning.

**Exit criteria:** FR-002 through FR-008; business rule tests; no blocked weekend/off-hours entries.

## Phase 4 — SKP and attachments
- SKP target CRUD.
- Many-to-many journal-SKP links.
- Attachment add/remove/open.
- Size and type validation.

**Exit criteria:** FR-010 and FR-011; referential integrity and attachment persistence tests.

## Phase 5 — Dashboard and calendar
- Today summary.
- Month markers and selected-day list.
- Monthly recap.
- Working-day/holiday preferences remain informational.

**Exit criteria:** FR-001, FR-009, and FR-012.

## Phase 6 — PDF reporting
- Period and filter selection.
- Summary and chronological table.
- A4 layout and orientation strategy.
- Client-side generation.

**Exit criteria:** PDF content and layout tests; manual visual review on desktop and iPhone.

## Phase 7 — Security and backup
- Encrypted JSON export.
- Import validation and safe restore.
- Optional PIN gate if secure implementation passes review.
- Storage status and backup reminder.

**Exit criteria:** correct-password restore, wrong-password rejection, malformed-file rejection, failure leaves original data unchanged.

## Phase 8 — PWA and deployment
- Manifest, icons, service worker.
- Offline shell.
- Vite base path and GitHub Pages configuration.
- GitHub Actions deployment.
- Update lifecycle.

**Exit criteria:** deployment works at repository URL; installability verified; offline behavior verified after first load.

## Phase 9 — QA and release
- Full regression suite.
- Accessibility and responsive checks.
- iPhone Safari and Home Screen PWA manual QA.
- Repository privacy audit.
- README and release notes.

**Exit criteria:** all acceptance criteria pass or are explicitly listed as known limitations; no private data in repository.

## Suggested GitHub Copilot Agent prompts

### Start
“Read AGENTS.md, PRD_E-JURNAL_ASN_PERSONAL.md, and all supporting specifications. Inspect the repository without changing files. Report current state, gaps, risks, and a detailed Phase 1 plan with files to create/change and test commands. Do not implement yet.”

### Implement one phase
“Implement only Phase [N] from IMPLEMENTATION_PLAN.md. Follow AGENTS.md and all specifications. First list the intended changes and acceptance criteria. Then implement, add tests, run tests and production build, review privacy/security implications, and report changed files, results, limitations, and next steps. Do not begin the next phase.”

### Review
“Review the current implementation against the PRD and supporting specifications. Do not make changes yet. Identify functional gaps, data-loss risks, security/privacy issues, iPhone Safari usability problems, and missing tests. Prioritize findings by severity and cite file paths and line numbers.”

### Release audit
“Perform a release-readiness audit. Verify GitHub Pages base path, PWA manifest and service worker scope, offline behavior, IndexedDB migrations, backup/restore safety, and repository privacy. Do not claim iOS behavior is verified unless manual test evidence is provided.”
