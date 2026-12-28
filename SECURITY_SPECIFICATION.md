# Security & Privacy Specification — E-Jurnal ASN Personal

## 1. Threat model

Protect against accidental disclosure, casual access to an unlocked app, accidental repository commits, malformed backup files, and data loss. MVP does not claim protection against a determined attacker with full access to the unlocked device/browser profile.

## 2. Data classification

### Private data
- NIP.
- Personal profile.
- Journal descriptions and results.
- SKP target descriptions.
- Photos and documents.
- Backup files.
- PIN-related verifier material.

These must never be committed to the public repository or sent to third-party services.

### Public project data
- Generic source code.
- Generic documentation.
- Synthetic test fixtures.
- Public build assets without personal information.

## 3. Local storage

- Use IndexedDB for application data.
- Do not put journal text or attachment content in URLs, query parameters, analytics, console logs, or error telemetry.
- Do not add third-party analytics.
- Request persistent storage where supported and explain the result.
- Provide storage estimate/status where supported.
- Clearly state that browser storage can be removed by clearing site data or by browser/device storage management.

## 4. Optional app PIN

- Disabled by default.
- User can enable, change, or disable from Settings.
- Never store plaintext PIN.
- Use a vetted key derivation/hash approach with a unique random salt and suitable parameters.
- Rate-limit repeated attempts and add increasing delay.
- Do not store a reversible PIN.
- Provide a recovery warning: if PIN is forgotten, local app lock recovery may require clearing local security state and must not destroy journal data.
- Clearly explain PIN limitations. It is not server authentication and does not encrypt IndexedDB.
- Prefer device passcode and iOS device security for strong device-level protection.

If secure PIN verification cannot be implemented correctly, defer the feature and explain why; do not write custom cryptographic primitives.

## 5. Encrypted backup

- Use Web Crypto API.
- AES-256-GCM for authenticated encryption.
- PBKDF2 with SHA-256 and a unique random salt for deriving an AES key from a user-supplied passphrase.
- Use a fresh random 96-bit IV for each encryption operation.
- Never reuse an IV with the same key.
- Never store or transmit the backup passphrase.
- Validate algorithm identifiers and parameter bounds before expensive derivation.
- Use a clear warning that loss of the backup password means the backup cannot be recovered.
- Do not claim that exported backup encryption protects the live IndexedDB database.

## 6. Import security

- Enforce maximum file size before parsing/decrypting.
- Validate envelope fields, versions, KDF parameters, IV and salt lengths.
- Decrypt and authenticate before parsing payload.
- Validate payload schema, counts, file sizes, MIME metadata, IDs, and references.
- Treat imported strings and filenames as untrusted content; render as text, never inject as HTML.
- Do not automatically open imported URLs.
- Show a restore summary and require confirmation.
- Use atomic/staged restore so failure leaves existing data intact.
- Reject unsupported future backup versions without modifying local data.

## 7. Attachments

- Set a configurable per-file size limit; initial default 5 MB subject to device testing.
- Validate MIME type and extension, but do not treat either as proof of file safety.
- Use safe object URL lifecycle and revoke object URLs when no longer needed.
- Do not execute or embed active content from attachments.
- Avoid inline rendering of potentially active HTML/SVG documents.
- Store attachment binary data locally.

## 8. Repository hygiene

`.gitignore` should exclude:
- `.env*` (except explicitly safe examples if needed).
- local database exports.
- backup files.
- uploaded attachments.
- private documents and photos.
- temporary exports.
- local test artifacts containing real data.

Before each commit/release:
- inspect `git status`;
- inspect staged file names and diffs;
- search for NIP-like identifiers, tokens, passwords, real journal text, and local file paths;
- ensure test fixtures are synthetic;
- ensure no backup files are included.

## 9. PWA and deployment

- Use HTTPS via GitHub Pages.
- Keep GitHub Actions permissions minimal.
- Do not add server secrets because the app has no backend.
- Remember that source code and static assets are publicly readable.
- Anyone with write access to the repository may alter the deployed client. This architecture is not suitable for authoritative records requiring server-side access control.

## 10. Privacy copy

The app should explain:
- Data is stored in this browser/device profile.
- There is no automatic cloud sync.
- Clearing browser data can remove journals.
- Users should create encrypted backups regularly.
- Backup password cannot be recovered by the app.
- Optional PIN is not equivalent to database encryption.
