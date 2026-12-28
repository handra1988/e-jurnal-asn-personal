# E-Jurnal ASN Personal — Project Documentation

E-Jurnal ASN Personal is a personal, offline-first ASN work journal PWA. It is a private-use productivity and documentation tool, not a replacement for official BKN e-Kinerja or an official performance assessment system.

## Start here
1. `AGENTS.md` — mandatory instructions for GitHub Copilot Agent.
2. `PRD_E-JURNAL_ASN_PERSONAL.md` — product requirements and locked decisions.
3. `ARCHITECTURE.md` — technical design.
4. `DATABASE_SCHEMA.md` — IndexedDB data model.
5. `UI_UX_SPECIFICATION.md` — screens and interaction behavior.
6. `SECURITY_SPECIFICATION.md` — privacy, backup, and security.
7. `IMPLEMENTATION_PLAN.md` — phased delivery and ready-to-use agent prompts.
8. `TESTING_PLAN.md` — verification strategy.

## Product facts
- Static frontend hosted on GitHub Pages.
- Vite + vanilla JavaScript ES modules.
- IndexedDB local storage.
- PWA, mobile-first, primary target iPhone 15.
- No backend or automatic cloud sync in MVP.
- First-run onboarding wizard.
- Optional app PIN.
- Empty initial database; no demo data.
- Encrypted JSON backup, including attachments.
- PDF reports generated on-device.

## Important privacy warning
The GitHub repository is public. Never commit personal NIP, journal entries, evidence files, private documents, backups, passwords, tokens, or local database exports. Keep backup files in a separate private location.

## Initial Copilot Agent prompt
Open the repository in GitHub Copilot Agent and send:

> Read AGENTS.md, PRD_E-JURNAL_ASN_PERSONAL.md, and all supporting specifications. Inspect the repository without changing files. Report current state, gaps, risks, and a detailed Phase 1 plan with files to create/change and test commands. Do not implement yet.

## Deployment note
GitHub Pages may host a project under a repository subpath. Confirm the repository name and configure Vite `base`, manifest `start_url`/`scope`, and service worker paths accordingly.
