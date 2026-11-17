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
| [`reindex_search`](#reindex_search) | Text search configurations, full-text index and BM25 index of every entry. |
| [`embed_entries`](#embed_entries) | Entry vectors for semantic search through `tei-embed`. |
| [`enrich_from_isbn`](#enrich_from_isbn) | Fill missing authors, publisher and year from the ISBN (#202). |
| [`dataverse_prepublish_debug`](#dataverse_prepublish_debug) | Replay a Dataverse prepublish webhook locally. |
| [`compile_templates`](#compile_templates) | Validate every MJML notification template. |
| [`test_notification`](#test_notification) | Send a single notification of a given type to a user. |
| [`test_events`](#test_events) | Smoke-test the event broker with a synthetic model instance. |
| [`celery_event_handler`](#celery_event_handler) | Apply Celery task events to the job ledger (IP-031). |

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

Produces the five EDRLab certification artifacts (`buy_ready.lcpl`, `buy_cancelled.lcpl`, `buy_revoked.lcpl`, `loan_ready.lcpl`, `loan_expired.lcpl`) plus a README. Every state transition is driven through the real service layer — no DB shortcuts.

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

## reindex_search

IP-020 / IP-021. Creates missing text search configurations (Slovak/Czech once the PostgreSQL image has
the hunspell dictionaries), rebuilds the full-text index and the denormalised search text of every entry,
and creates the BM25 index when `pg_search` is installed. Restart the application and Celery workers
afterwards: each process caches which configurations exist and whether BM25 is available.

```bash
python manage.py reindex_search
```

---

## embed_entries

IP-021. Embeds entries (title, authors, categories, summary) through `tei-embed` for semantic search.
New and edited entries are embedded by a Celery task after commit; this command is the backfill.

```bash
python manage.py embed_entries --missing
python manage.py embed_entries --catalog stu
```

| Argument | Default | Description |
|---|---|---|
| `--missing` | off | Only entries without a vector of the current model. |
| `--catalog` | all | Restrict to one catalog by `url_name`. |
| `--batch` | `64` | Entries per round of TEI calls. |

`reindex_acquisitions` was removed with the search-service (IP-021).

---

## enrich_from_isbn

#202. Fills authors, publisher and year (`published_at`) of entries that have an ISBN but lack any of them. It asks
the provider queue `EVILFLOWERS_ISBN_METADATA_SERVICES` in order (Crossref, Open Library, Slovak National Library,
Google Books), continuing past a match until every field the entry lacks has a value. Each output line names the
providers that contributed and what is still missing. Only empty fields are filled: a value a librarian entered is
never replaced, and authors are added only to an entry without any. A missing citation is stored as BibTeX too.
ISBNs stored as `urn:isbn:…`, hyphenated or ISBN-10 are normalised first. Crossref and the Slovak National Library
tell editors from authors (reviewers and illustrators are left out). `EntryAuthor` has no role, so an edited volume
without authors gets its editors as authors.

```bash
python manage.py enrich_from_isbn --catalog stu --dry-run
python manage.py enrich_from_isbn --entry <uuid>
```

| Argument | Default | Description |
|---|---|---|
| `--catalog` | all | One catalog by `url_name` or id. |
| `--entry` | all | One entry by id. |
| `--limit` | none | Stop after this many lookups. |
| `--dry-run` | off | Print what would be filled; write nothing. |
| `--delay` | `EVILFLOWERS_ISBN_METADATA_DELAY` | Seconds between lookups. |

---

## reband_paragraphs

#208. Re-bands paragraphs of active runs from their stored kind (`decision`) and probability with the `paragraph`
rule of `EVILFLOWERS_DECIDER_BANDS` (or `--thresholds`), without re-extraction. Passage search and the assistant
follow at once; run `link_extraction --steps similarity --steps graph` (or wait for the weekly similarity rebuild
and the nightly graph rebuild) for section similarity and the graph. Refuses to run without a `paragraph` rule.

```bash
python manage.py reband_paragraphs --dry-run
python manage.py reband_paragraphs --thresholds '{"paragraph": {"hide": ["references", "toc"], "upper": 0.9}}'
```

| Argument | Default | Description |
|---|---|---|
| `--entry` | all | One publication by id. |
| `--thresholds` | `EVILFLOWERS_DECIDER_BANDS` | JSON in the same shape, to try values first. |
| `--dry-run` | off | Count the changes per kind and band; write nothing. |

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

Background process that subscribes to the Celery task events of every worker (catalog and services) and applies them to the job ledger (`JobProtocol` / `JobEvent`, IP-031): status, worker, attempts, result, error and traceback, with the events' own timestamps. An older event never overwrites newer state and `revoked` is final. While the database is unreachable, events are held in memory (up to 20 000) and replayed in order; only an event that fails for its own data is logged and dropped. Run it as a single supervised process alongside the workers (dev: container `events` of pod `evilflowers-beat`). See [Asynchronous Tasks — Background jobs](Asynchronous-Tasks.md#background-jobs-ip-031).

```bash
python manage.py celery_event_handler
```
