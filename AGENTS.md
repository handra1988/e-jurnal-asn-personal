# Instructions for GitHub Copilot Agent

## Mission
Build **E-Jurnal ASN Personal** according to `PRD_E-JURNAL_ASN_PERSONAL.md`. The PRD is the product source of truth. Read all relevant documents before editing code.

## Mandatory first response
Before implementation:
1. Inspect the repository and existing code.
2. Read the PRD and all supporting specifications.
3. Summarize the current state, architecture gaps, risks, and proposed implementation sequence.
4. Produce a task plan with small verifiable steps.
5. Do not implement the entire product in one pass.

## Document precedence
1. `PRD_E-JURNAL_ASN_PERSONAL.md` — product scope and business rules.
2. `ARCHITECTURE.md` — technical architecture.
3. `DATABASE_SCHEMA.md` — persistence model.
4. `UI_UX_SPECIFICATION.md` — interaction and visual system.
5. `SECURITY_SPECIFICATION.md` — privacy/security requirements.
6. `IMPLEMENTATION_PLAN.md` — delivery phases.
7. `TESTING_PLAN.md` — test strategy.

If documents conflict, stop and report the conflict. Do not silently choose.

## Non-negotiable constraints
- Frontend-only static application deployed to GitHub Pages.
- Use Vite, HTML, CSS, and JavaScript ES modules unless the repository already has a justified compatible setup.
- IndexedDB is the primary data store. No backend, PHP, Laravel, MySQL, cloud database, or automatic cloud sync in MVP.
- No personal data, NIP, real journal entries, attachments, backup files, passwords, tokens, or secrets in source control.
- First-run database must be empty. Do not seed demo journals.
- Onboarding mode is `wizard`.
- App lock is optional, user-controlled.
- Use `Asia/Jakarta` for user-facing date/time interpretation.
- Weekend, holiday, and outside-reference-hours activities remain valid.
- Overlapping activities warn; they do not block saving.
- A journal can link to multiple SKP targets.
- Evidence attachments are optional and stored locally.
- Encrypted export does not mean IndexedDB itself is encrypted. Never claim otherwise.
- No analytics or third-party tracking.
- Do not claim iOS push notifications or browser capabilities without testing.

## Implementation discipline
- Work one roadmap phase at a time.
- Before each phase, state files to create/change and acceptance criteria addressed.
- Prefer small, maintainable modules and clear names.
- Add or update tests with every meaningful behavior.
- Run lint/type checks (if configured), unit tests, build, and relevant browser tests after changes.
- Inspect build output for accidental local data or secrets.
- Keep dependencies minimal and explain any new dependency.
- Handle errors explicitly; do not swallow exceptions.
- Do not use fake success states.
- Do not weaken validation to make tests pass.
- Preserve existing user data during schema migrations.
- Use transactions for multi-store data changes where supported.
- For destructive actions, require explicit confirmation.

## GitHub Pages requirements
- Confirm repository path and configure Vite `base` accordingly.
- Verify manifest `start_url` and `scope`.
- Verify service worker scope and asset paths under repository subpath.
- Deploy through GitHub Actions using least-privilege permissions.
- Never commit generated user backup files or local database exports.

## Required workflow
1. Inspect.
2. Plan.
3. Implement one phase.
4. Test.
5. Review privacy/security and mobile usability.
6. Summarize changed files, tests, known limitations, and next phase.
7. Wait for user approval before starting the next major phase unless explicitly instructed to continue.

## Definition of done for a feature
- Behavior matches PRD.
- Validation and error states exist.
- Data persistence behavior is tested.
- Mobile layout is usable.
- Accessibility basics are present.
- No personal data leaks to logs, URL, source, or repository.
- Relevant automated tests pass.
- Documentation is updated.

## Initial instruction
Do not start coding immediately. First perform repository reconnaissance and return an implementation plan for Phase 1.
