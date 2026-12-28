# Testing Plan — E-Jurnal ASN Personal

## 1. Test layers

- Unit tests: date/time calculations, validators, duration, overlap detection, backup envelope parsing.
- Service tests: journal workflows, SKP relations, attachment persistence, import/export.
- IndexedDB tests: use a browser-compatible test environment; verify transaction behavior.
- Component/UI tests: forms, validation, navigation, empty/error/loading states.
- End-to-end tests: main journal workflow, report generation, backup restore.
- Manual QA: iPhone Safari and installed Home Screen PWA.

## 2. Core scenarios

### Journal
- Create manual journal.
- Create journal from template.
- Multiple journals on same date.
- Routine and incidental types.
- Edit, archive, delete with confirmation.
- Search by keyword/date/category/status.
- Empty required fields rejected with clear messages.
- Duration calculation correct.
- Overnight entry correctly represented.
- Overlap warns but save remains possible.
- Weekend, holiday, and after-hours entries are accepted.

### SKP and attachments
- Link one journal to one SKP target.
- Link one journal to multiple SKP targets.
- Remove one relation without deleting journal.
- Deactivate SKP target while retaining historical relation.
- Add/open/remove attachment.
- Attachment limit enforced.
- Missing attachment or invalid relation handled safely.

### Persistence and migration
- Data remains after reload and app restart.
- Upgrade from each supported database version.
- Migration failure does not silently erase records.
- Profile and preferences persist.
- New install starts with no journal demo records.

### Backup and restore
- Export valid encrypted backup.
- Restore with correct password.
- Reject wrong password.
- Reject malformed JSON/envelope.
- Reject unsupported future version.
- Reject oversized payload.
- Reject invalid references and attachment metadata.
- Failed import leaves existing data unchanged.
- Confirm backup contains attachments.
- Confirm no plaintext journal payload is visible in encrypted backup file.

### PWA and deployment
- Manifest paths correct at repository subpath.
- Service worker scope correct.
- App shell loads after first online visit.
- Core journal flows work offline.
- Update does not destroy IndexedDB.
- GitHub Actions deploys expected build.

## 3. Acceptance traceability

Map automated and manual tests to AC-01 through AC-18 in the PRD. Maintain a traceability checklist in test reports.

## 4. iPhone 15 manual checklist

Test using current supported iOS version available at release:
- Open app in Safari.
- Add to Home Screen and launch from icon.
- Verify viewport, safe areas, bottom navigation, keyboard behavior.
- Verify date/time pickers and form scrolling.
- Create/edit journal offline after app shell is cached.
- Add and reopen photo/document attachments.
- Generate PDF and inspect share/download behavior.
- Export and import encrypted backup.
- Test large backup warning and memory behavior.
- Enable/disable optional PIN and test relaunch behavior.
- Verify storage status and backup reminder UI.
- Close/reopen app and verify records.
- Confirm no claim of push notification support unless separately verified.

Record iOS version, device, browser mode (Safari vs Home Screen), date, and pass/fail result.

## 5. Privacy regression checklist

- Search repository for NIP, actual journal descriptions, private filenames, tokens, and secrets.
- Inspect all staged files before commit.
- Ensure test data is synthetic.
- Ensure downloaded backups are not inside repository workspace.
- Ensure no network requests transmit journal or attachment data.
