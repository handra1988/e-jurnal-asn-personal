# Database Schema — E-Jurnal ASN Personal

## 1. Storage strategy

Use IndexedDB. Suggested database name: `ejurnal-asn-personal`. Use explicit schema versioning and migrations. Do not use localStorage for journal records or binary attachments.

## 2. Object stores

### `profile`
Key: `id` (use fixed key `current`).
- `id`
- `full_name`
- `professional_title`
- `position`
- `agency`
- `nip` (optional; local only)
- `created_at`
- `updated_at`

### `preferences`
Key: `key`.
- `key`
- `value`
- `updated_at`

Suggested preference keys:
- `onboarding_completed`
- `theme` (`system`, `light`, `dark`)
- `workdays`
- `reference_work_hours`
- `holidays`
- `backup_reminder_enabled`
- `backup_reminder_interval_days`
- `app_lock_enabled`
- `last_backup_at`
- `last_backup_reminder_dismissed_at`

### `journals`
Key: `id` (UUID).
- `id`
- `activity_date` (`YYYY-MM-DD`)
- `start_time` (`HH:mm`)
- `end_time` (`HH:mm`)
- `end_day_offset` (0 or 1 for supported overnight activity)
- `duration_minutes` (derived)
- `category_id`
- `title`
- `description`
- `result`
- `activity_type` (`routine`, `incidental`)
- `status` (`draft`, `completed`, `archived`)
- `notes`
- `created_at`
- `updated_at`

Indexes:
- `activity_date`
- `category_id`
- `activity_type`
- `status`
- `updated_at`

### `categories`
Key: `id`.
- `id`
- `name`
- `is_default`
- `is_active`
- `sort_order`
- `created_at`
- `updated_at`

### `templates`
Key: `id`.
- `id`
- `name`
- `category_id`
- `default_title`
- `description_prompt`
- `result_prompt`
- `is_active`
- `sort_order`
- `created_at`
- `updated_at`

### `skp_targets`
Key: `id`.
- `id`
- `period` (e.g. year)
- `target_name`
- `description`
- `notes`
- `is_active`
- `created_at`
- `updated_at`

### `journal_skp_links`
Key: compound `[journal_id, skp_target_id]`.
- `journal_id`
- `skp_target_id`
- `created_at`

This is a many-to-many relation. Ensure deleting a journal removes its links. Deactivating an SKP target should not silently erase historical links.

### `attachments`
Key: `id`.
- `id`
- `journal_id`
- `file_name`
- `mime_type`
- `size_bytes`
- `blob`
- `created_at`
- `checksum` (optional; calculate only where practical)

Index:
- `journal_id`

### `app_security`
Key: `id` (fixed key `pin`).
- `id`
- `pin_salt`
- `pin_verifier`
- `kdf_algorithm`
- `kdf_iterations`
- `created_at`
- `updated_at`

Never store plaintext PIN. Use a suitable salted verifier and rate-limit attempts. If a robust implementation cannot be justified, defer the PIN feature rather than inventing cryptography. The PIN is a casual app gate, not strong protection against a technically capable attacker with device access.

## 3. Versioning and migration

- Keep a single explicit `DB_VERSION`.
- Migrations must be sequential and idempotent where possible.
- Never drop stores or fields containing user data without an approved migration plan.
- Test upgrade from every supported previous schema.
- If migration fails, surface a clear recovery message and do not proceed as if successful.
- Recommend a backup before migrations that transform or rewrite large datasets.

## 4. Integrity rules

- `duration_minutes` must be recomputed from date/time fields.
- `end_day_offset` must be 0 or 1 in MVP.
- `activity_type` must be `routine` or `incidental`.
- `status` must be `draft`, `completed`, or `archived`.
- Foreign keys are enforced in application services because IndexedDB has no relational foreign-key constraints.
- Attachment `journal_id` must refer to an existing journal.
- Every SKP link must reference existing journal and target records.

## 5. Backup serialization

Use a versioned envelope, for example:
- `format`: stable product identifier.
- `backup_version`: integer.
- `created_at`: UTC timestamp.
- `kdf`: algorithm and parameters.
- `salt`: random bytes encoded safely.
- `iv`: unique AES-GCM nonce.
- `ciphertext`: encrypted serialized payload.
- `metadata`: non-sensitive format metadata only.

The encrypted payload contains profile, preferences, journals, categories, templates, SKP targets, links, and attachments. Encode Blob bytes as Base64 or another well-defined binary representation. Validate attachment count and size before allocation.

Do not put real backup samples in the repository. Tests must use synthetic fixtures.

## 6. Import modes

MVP should support a safe full restore with explicit confirmation. If merge is later added, define conflict rules by stable IDs and timestamps. Never silently overwrite local records.

Full restore:
1. Read file.
2. Validate envelope and size.
3. Derive key and decrypt.
4. Validate payload schema and referential integrity.
5. Show restore summary.
6. Stage data.
7. Replace stores in a controlled transaction or use a staged database swap strategy.
8. Verify counts and commit.
9. On any failure, retain the pre-import database.

A wrong password or invalid file must not modify existing data.
