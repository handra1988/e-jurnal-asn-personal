# Architecture — E-Jurnal ASN Personal

## 1. Architecture overview

A static, single-user, local-first Progressive Web App. The browser executes all application logic. GitHub Pages serves static build assets only.

```text
iPhone Safari / Home Screen PWA
          |
          v
   UI (HTML/CSS/ES Modules)
          |
   Application services
     |       |       |
     v       v       v
 IndexedDB  Web      PDF generator
 (records,  Crypto   (client-side)
 blobs)
     |
 Service Worker + Web App Manifest
     |
 GitHub Pages (static assets only)
```

No application server, API, authentication server, or cloud database exists in MVP.

## 2. Proposed stack

- Vite — development server and production bundling.
- Vanilla JavaScript ES modules — keep runtime lean.
- HTML5 and CSS3 — accessible semantic interface.
- `idb` — small IndexedDB promise wrapper.
- `vite-plugin-pwa` — manifest and service worker integration.
- `jsPDF` and `jspdf-autotable` — client-side PDF output.
- `zod` — import/export and form schema validation.
- Web Crypto API — AES-GCM encryption and PBKDF2 key derivation.
- Vitest — unit and service tests.
- Playwright — browser-level tests where environment supports it.
- GitHub Actions — static deployment.

Before adding any dependency, check maintenance status, bundle impact, license, and whether native browser APIs are sufficient.

## 3. Suggested source layout

```text
e-jurnal-asn/
├── .github/workflows/deploy.yml
├── public/
│   ├── icons/
│   │   ├── icon-192.png
│   │   ├── icon-512.png
│   │   └── apple-touch-icon.png
│   ├── manifest.webmanifest
│   └── favicon.ico
├── src/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   │   ├── dashboard.js
│   │   ├── journals.js
│   │   ├── calendar.js
│   │   ├── reports.js
│   │   └── settings.js
│   ├── database/
│   │   ├── db.js
│   │   ├── schema.js
│   │   └── migrations.js
│   ├── services/
│   │   ├── journal-service.js
│   │   ├── skp-service.js
│   │   ├── attachment-service.js
│   │   ├── backup-service.js
│   │   ├── pdf-service.js
│   │   ├── security-service.js
│   │   └── validation-service.js
│   ├── styles/
│   ├── utils/
│   └── app.js
├── tests/
├── index.html
├── vite.config.js
├── package.json
├── AGENTS.md
├── PRD_E-JURNAL_ASN_PERSONAL.md
└── supporting docs
```

The agent may adjust this structure if it documents the reason and preserves separation of concerns.

## 4. Layers

### Presentation
Renders pages, forms, timeline, calendar, modals, toasts, and navigation. It must not directly implement persistence or encryption logic.

### Application services
Implements use cases: create/update/archive/delete journal, attach SKP references, manage files, generate report, export/import backup, and update preferences.

### Data layer
Owns IndexedDB connection, schema version, migrations, repositories, and transactions.

### Platform services
Wraps Web Crypto, Storage API, file download/input, service worker status, and date/time utilities.

## 5. Data flow

- UI submits validated form values to an application service.
- Service applies business rules and persists changes through repositories.
- UI refreshes from persisted state; do not treat in-memory state as durable.
- Attachments are stored as Blob records in IndexedDB.
- PDF generation reads a consistent snapshot from local stores.
- Backup export reads all required stores, serializes and encrypts client-side.
- Backup import decrypts and validates fully before a controlled transaction.

## 6. Date/time model

- Store activity date as ISO local calendar date `YYYY-MM-DD`.
- Store start/end clock values in a consistent local-time representation.
- Persist explicit end-day offset or full timestamps for overnight activities; do not infer a negative duration.
- Store creation/update timestamps as UTC ISO strings.
- Display and interpret user-facing time in `Asia/Jakarta`.
- Tests must cover daylight/timezone conversion assumptions even though the primary zone has no seasonal DST.

## 7. GitHub Pages and PWA

GitHub Pages may publish the app under a repository subpath. Vite `base`, manifest `start_url`, manifest `scope`, asset URLs, and service worker scope must agree. Do not assume root hosting.

Service worker should cache the application shell and versioned static assets. Avoid caching private data in Cache Storage; personal records belong in IndexedDB. Provide a clear update flow when a new service worker is waiting.

PWA offline guarantees apply after successful initial load and caching. First visit still requires network access.

## 8. Operational limits

- Browser storage is best-effort unless persistent storage is granted.
- Browser/site data clearing can remove the database.
- iOS Safari and installed PWA behavior can differ.
- Large attachments and backup files can exceed memory limits.
- PDF generation and encryption must be tested on the target iPhone.
- No server-side recovery is available if local data and backups are lost.
