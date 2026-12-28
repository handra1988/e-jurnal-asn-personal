# UI/UX Specification — E-Jurnal ASN Personal

## 1. Design direction

**Modern Government Navy**: formal, contemporary, restrained, readable, and practical. Avoid decorative gradients, excessive shadows, unnecessary animation, ornamental patterns, and crowded dashboards.

### Color tokens
- `--color-navy: #14253D`
- `--color-emerald: #16866B`
- `--color-gold: #D4B36A`
- `--color-background: #F4F6F8`
- Add semantic tokens for surface, text, muted text, border, danger, and success. Verify contrast.

## 2. Navigation

Mobile bottom navigation:
1. Beranda
2. Jurnal
3. Kalender
4. Laporan
5. Pengaturan

On larger screens, navigation may become a side rail or top navigation while preserving the same information architecture.

## 3. First-run wizard

Steps:
1. Profil — nama, gelar, jabatan, instansi; NIP optional.
2. Preferensi kerja — weekdays, reference work hours, holidays.
3. Tampilan — system/light/dark.
4. Pengingat — weekly backup reminder preference.
5. Kunci aplikasi — explain optional PIN and allow skip.
6. Review — confirm settings and finish.

Requirements:
- Show progress.
- Back/Next navigation.
- Save progress between steps.
- Allow optional fields to be skipped.
- Do not block app access because NIP is blank.
- Explain that profile values are stored locally.
- Finish into an empty dashboard.

## 4. Dashboard

Prioritize:
- Greeting and current date.
- Quick action “Tambah Jurnal”.
- Today’s journal count.
- Total recorded duration today.
- Recent timeline.
- Small monthly summary.
- Backup reminder/storage status when relevant.

Do not show fabricated performance scores, productivity grades, or official SKP ratings.

## 5. Journal list and timeline

- Default chronological ordering.
- Clear date grouping.
- Each item shows time range, title, category, type, status, and duration.
- Use visual distinction for routine/incidental without relying on color alone.
- Search and filters should be easy to reach.
- Empty state should invite first entry, not show demo records.

## 6. Journal form

Required:
- Activity date.
- Start time.
- End time (plus explicit next-day option for overnight activity).
- Category.
- Title.
- Description.
- Activity type.
- Status.

Optional:
- Result.
- SKP target references (multi-select).
- Attachments.
- Notes.

Behavior:
- Duration preview updates as time changes.
- Warn on overlap but permit save.
- Validate end time and date offset.
- Preserve unsaved form content if navigation interruption can be handled safely.
- Show attachment file name and size; allow removal before save.
- Avoid excessively long forms on a single small screen; group fields progressively.

## 7. Calendar

- Month view with markers for dates containing journals.
- Selecting a date shows that date’s entries.
- Weekend/holiday styles are informational only.
- Allow adding activity on any date.
- Provide a clear route to month summary.

## 8. Reports

- Period selector.
- Category filter.
- Optional SKP reference visibility.
- Preview summary before generating PDF.
- Show progress and actionable error state.
- A4 report: identity/summary portrait, activity table landscape where appropriate.
- Include generated date and selected reporting period.

## 9. Settings

Sections:
- Profil.
- Preferensi hari kerja dan jam referensi.
- Hari libur.
- Tema.
- PIN aplikasi (optional).
- Backup and restore.
- Storage status.
- Data management.
- About/version/privacy notes.

## 10. Interaction and accessibility

- Touch targets should be comfortable on iPhone.
- Provide visible focus states and semantic labels.
- Inputs must have persistent labels; placeholders are not labels.
- Confirm destructive delete and restore operations.
- Use concise Indonesian UI copy.
- Support system reduced-motion preference.
- Provide clear loading, empty, success, and error states.
- Test safe-area insets for iPhone Home Screen PWA.
