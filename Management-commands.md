# Management Commands

This page lists the Django management commands shipped with the project. Run any of them via `python manage.py <command> [args]`.

| Command | Purpose |
|---|---|
| [`setup`](#setup) | Seed `Language` and `Currency` tables from `pycountry`. |
| [`dump_catalog`](#dump_catalog) | Export a catalog (entities + files) into a TAR archive. |
| [`load_catalog`](#load_catalog) | Import a catalog from a TAR archive produced by `dump_catalog`. |
| [`purge_catalog`](#purge_catalog) | Delete a catalog and all of its content. |
| [`backup`](#backup) | Dump PostgreSQL and every catalog to a backup destination. |
| [`entry_defaults`](#entry_defaults) | Backfill missing keys in `Entry.config` to the current defaults. |
| [`unusablepassword`](#unusablepassword) | Mark a user's password as unusable. |
| [`openapi`](#openapi) | Render the OpenAPI specification. |
| [`encrypt_readium_content`](#encrypt_readium_content) | Trigger LCP encryption for readium-enabled entries. |
| [`reconcile_expired_licenses`](#reconcile_expired_licenses) | One-shot backfill for licenses left in `ready` / `active` past `expires_at`. |
| [`check_overshared_licenses`](#check_overshared_licenses) | List (and optionally revoke) licenses whose device count exceeds the oversharing threshold. |
| [`generate_lcp_certification_bundle`](#generate_lcp_certification_bundle) | Produce the EDRLab LCP certification artifacts. |
| [`check_production_mode`](#check_production_mode) | Smoke-test that the LCP production-mode patch is applied. |
| [`reindex_acquisitions`](#reindex_acquisitions) | Re-enqueue text-service indexing for acquisitions. |
| [`dataverse_prepublish_debug`](#dataverse_prepublish_debug) | Replay a Dataverse prepublish webhook locally. |
| [`compile_templates`](#compile_templates) | Validate every MJML notification template. |
| [`test_notification`](#test_notification) | Send a single notification of a given type to a user. |
| [`test_events`](#test_events) | Smoke-test the event broker with a synthetic model instance. |
| [`celery_event_handler`](#celery_event_handler) | Listen to Celery worker events and persist them as `JobProtocol` rows. |

---

## setup

Initializes the database with all `Language` and `Currency` rows from `pycountry`. Idempotent — re-running keeps existing rows up to date.

```bash
python manage.py setup
```

Run this once during container startup; it is also re-runnable after `pycountry` upgrades.

---

## dump_catalog

Exports a catalog along with its entries, authors, categories, acquisitions, and (optionally) the underlying files into a TAR archive.

```bash
python manage.py dump_catalog --id <UUID> --output /path/to/catalog.tar
python manage.py dump_catalog --name stu --output /path/to/catalog.tar.xz --compression xz
```

| Argument | Default | Description |
|---|---|---|
| `--id` | — | Catalog UUID. |
| `--name` | — | Catalog `url_name` (alternative to `--id`). |
| `--output` / `-o` | `<catalog_name>.tar` | Output archive path. |
| `--compression` / `-c` | `none` | Compression algorithm. One of `none`, `xz`. |
| `--skip-files` | off | Skip the static-file payload — entities only. |

The archive contains `entities.json` and the on-disk files referenced by the catalog. Used by the `backup` command and during cross-instance migrations.

---

## load_catalog

Restores a catalog from a `dump_catalog` archive. Files are written back through the active storage driver.

```bash
python manage.py load_catalog --input /path/to/catalog.tar
python manage.py load_catalog --input /path/to/catalog.tar.xz --skip-files
```

| Argument | Default | Description |
|---|---|---|
| `--input` | — | Path to the TAR archive (`.tar` or `.tar.xz`). **Required.** |
| `--skip-files` | off | Only restore database rows; skip the file payload. |

---

## purge_catalog

Deletes a catalog and every dependent row (entries, acquisitions, files, …). The catalog can be identified by UUID or by `url_name`.

```bash
python manage.py purge_catalog --id <UUID>
python manage.py purge_catalog --name stu
```

---

## backup

Combines a PostgreSQL `pg_dump` with per-catalog archives produced by `dump_catalog`. Honours the `EVILFLOWERS_BACKUP_*` settings.

```bash
python manage.py backup -d /var/backups/evilflowers
python manage.py backup -d s3://evilflowers-backups/2026-05-25
```

| Argument | Default | Description |
|---|---|---|
| `--destination` / `-d` | current working directory | Local path or `s3://bucket/prefix`. Overrides `EVILFLOWERS_BACKUP_DESTINATION`. |

Writes `database.backup` and one `<catalog_url_name>.tar.xz` per catalog to the destination. When `EVILFLOWERS_BACKUP_DESTINATION` and `EVILFLOWERS_BACKUP_SCHEDULE` are both set, Celery beat registers a recurring `apps.tasks.tasks.backup` job that invokes this command automatically.

---

## entry_defaults

Walks every `Entry`, copies missing keys from the current `default_entry_config()` mapping, and saves the row. Useful after introducing a new config key.

```bash
python manage.py entry_defaults
```

---

## unusablepassword

Marks a user's password as unusable (Django's `set_unusable_password`). Useful when migrating local accounts to LDAP-only authentication.

```bash
python manage.py unusablepassword arthur.dent@example.com
```

---

## openapi

Renders the OpenAPI specification used to publish [elvira.digital/EvilFlowersCatalog/](https://elvira.digital/EvilFlowersCatalog/).

```bash
python manage.py openapi -o openapi.json
python manage.py openapi --format yaml -o openapi.yaml
```

Apps included in the spec are listed under `EVILFLOWERS_OPENAPI_APPS` in `base.py` (`api`, `files`, `readium`).

---

## encrypt_readium_content

Triggers the LCP encryption pipeline for readium-enabled entries that don't yet have an `EncryptedContent` row (or for those marked for re-encryption with `--force`).

```bash
python manage.py encrypt_readium_content --dry-run
python manage.py encrypt_readium_content --catalog <catalog_uuid>
python manage.py encrypt_readium_content --entry <entry_uuid> --force
```

| Argument | Default | Description |
|---|---|---|
| `--catalog` | — | Restrict to one catalog (UUID). |
| `--entry` | — | Restrict to one entry (UUID). |
| `--dry-run` | off | Report what would be done, do nothing. |
| `--force` | off | Re-trigger encryption for entries that already have an `EncryptedContent` row. |

---

## reconcile_expired_licenses

IP-009 Phase 2 backfill. Transitions licenses left in `ready`/`active` with `expires_at < now` into the terminal `expired` state so the `(entry, user, state)` partial unique index releases.

```bash
python manage.py reconcile_expired_licenses --dry-run
python manage.py reconcile_expired_licenses --catalog stu
```

| Argument | Default | Description |
|---|---|---|
| `--dry-run` | off | Print the licenses that would transition without writing. |
| `--catalog` | all | Restrict to a single catalog by `url_name`. |

The Celery beat job `apps.readium.tasks.expire_lapsed_licenses` performs the same transitions every 5 minutes; this command exists for one-shot remediation when the beat job has been off.

---

## check_overshared_licenses

Lists licenses whose `device_count` is at or above the oversharing threshold, and (optionally) revokes them via `LicenseService.revoke_license`.

```bash
python manage.py check_overshared_licenses
python manage.py check_overshared_licenses --threshold 8
python manage.py check_overshared_licenses --revoke --no-dry-run
```

| Argument | Default | Description |
|---|---|---|
| `--threshold` | `EVILFLOWERS_READIUM_OVERSHARE_THRESHOLD` | Minimum device count to flag. |
| `--revoke` | off | Revoke the flagged licenses (Status Server PATCH). Dry-run by default. |
| `--no-dry-run` | off | Required alongside `--revoke` to actually perform revocations. |

Goes through the service layer, so reservation promotion happens automatically after each revocation.

---

## generate_lcp_certification_bundle

Produces the six EDRLab certification artifacts (`buy_ready.lcpl`, `buy_cancelled.lcpl`, `buy_revoked.lcpl`, `loan_ready.lcpl`, `loan_expired.lcpl`, `protected.lcpdf`) plus a README. Every state transition is driven through the real service layer — no DB shortcuts.

```bash
python manage.py generate_lcp_certification_bundle \
  --entry <entry_uuid> \
  --output-dir ./certification \
  --passphrase test1234 \
  --test-user lcp-certification@example.com
```

| Argument | Default | Description |
|---|---|---|
| `--entry` | — | UUID of an LCP-enabled entry. **Required.** |
| `--output-dir` | — | Directory to write the bundle into. **Required.** |
| `--passphrase` | random | Plain passphrase to set on the test user and embed in the licenses. |
| `--test-user` | `lcp-certification@example.com` | Username of the dedicated test user (created if missing). |

---

## check_production_mode

Post-EDRLab-patch smoke test. Verifies that `/etc/evilflowers/lcp-secrets/` exists with mode `0500`, that `cert.pem` / `key.pem` are mode `0400`, and that the LCP Server reports a v2.x profile.

```bash
python manage.py check_production_mode
```

---

## reindex_acquisitions

IP-008 Phase 6 F2 operator command. Re-enqueues the text-service indexing task (`text:index:{entry_id}`) for matching acquisitions. The task ID is deterministic so Celery coalesces duplicates — running this twice is safe.

```bash
python manage.py reindex_acquisitions
python manage.py reindex_acquisitions --catalog stu
python manage.py reindex_acquisitions --since 2026-05-01
python manage.py reindex_acquisitions --catalog stu --since 2026-05-01 --dry-run
```

| Argument | Default | Description |
|---|---|---|
| `--catalog` | all | Restrict to one catalog by `url_name`. |
| `--since` | none | Only acquisitions touched on or after this `YYYY-MM-DD`. |
| `--dry-run` | off | Print enqueue candidates without publishing tasks. |

---

## dataverse_prepublish_debug

Replays a Dataverse prepublish workflow webhook against a local instance. Useful for testing the catalog router and resume callback without hooking up a real Dataverse.

```bash
python manage.py dataverse_prepublish_debug \
  --dataset-id 12345 \
  --global-id doi:10.5072/FK2/ABCDEF \
  --secret $DATAVERSE_WORKFLOW_SECRET
```

| Argument | Description |
|---|---|
| `--dataset-id` | Dataverse dataset numeric ID. **Required.** |
| `--global-id` | Dataverse persistent identifier. **Required.** |
| `--title` | Optional dataset title. |
| `--invocation-id` | Workflow invocation ID (used by the resume callback). |
| `--secret` | Workflow secret; must match `EVILFLOWERS_DATAVERSE_WORKFLOW_SECRET`. |

---

## compile_templates

Validates every registered MJML notification template by compiling it. Used in CI to catch broken templates.

```bash
python manage.py compile_templates
```

---

## test_notification

Sends a single notification of a given type to a user. Honours `EVILFLOWERS_NOTIFICATIONS_ENABLED`.

```bash
python manage.py test_notification arthur.dent@example.com --type license_created
```

| Argument | Default | Description |
|---|---|---|
| `username` | — | Recipient username. **Required.** |
| `--type` | `license_created` | Notification type registered in `apps.notifications.registry`. |

---

## test_events

Smoke-test the configured event broker (`EVILFLOWERS_EVENT_BROKER_EXECUTOR`) by dispatching a synthetic model instance through the `test` queue.

```bash
python manage.py test_events
```

---

## celery_event_handler

Background process that subscribes to Celery worker events and persists them into the `JobProtocol` table for the task-protocol dashboard. Run it as a supervised service alongside the workers.

```bash
python manage.py celery_event_handler
```
