# Entries

An `Entry` represents a single publication (book, article, dataset, …) inside a `Catalog`. Each entry has structured metadata, one or more `Acquisition` files, and a free-form `config` blob that toggles per-entry behaviour.

## Per-entry config

The `Entry.config` JSON column is validated against the `EntryConfig` `TypedDict` (`apps/core/models/entry.py`) and backfilled by the [`entry_defaults`](Management-commands.md#entry_defaults) management command. Current keys:

| Key | Default | Description |
|---|---|---|
| `evilflowers_ocr_enabled` | `false` | When `true`, a PDF upload declares a `files.ocr` job (see [Background jobs](Asynchronous-Tasks.md#background-jobs-ip-031)). Needs `EVILFLOWERS_OCR_ENABLED` and the entry's language. |
| `evilflowers_ocr_rewrite` | `false` | When `true`, the OCR'd PDF replaces the acquisition's file, and LCP re-encryption and extraction run again. When `false`, it is added as a new acquisition. |
| `evilflowers_ocr_engine` | (unset) | `tesseract` or `rapidocr`: the OCR engine when the job's spec names none. Unset: the worker's `OCR_DEFAULT_ENGINE` (#156). |
| `evilflowers_annotations_create` | `true` | Allows users to create `Annotation` rows on this entry (read by the EvilFlowers Viewer). |
| `evilflowers_viewer_print` | `true` | Controls whether the EvilFlowers Viewer exposes the print button. |
| `evilflowers_render_type` | `"document"` | `"document"` — single-shot download; `"page"` — page-by-page rendering. |
| `evilflowers_share_enabled` | `true` | Allows users to share their `UserAcquisition` instances with other users. |
| `evilflowers_metadata_fetch` | `false` | When `true`, the first save of an entry with an ISBN and no citation looks the ISBN up (`EVILFLOWERS_ISBN_METADATA_SERVICES`, free services only) and stores its BibTeX `citation`, and fills authors, publisher and year where they are empty (#202). Values a librarian entered are never replaced; authors are added only to an entry without any. A failing service is logged and the save goes on. Existing entries: `manage.py enrich_from_isbn`. |
| `evilflowers_ip_block` | `false` | Restrict downloads to `EVILFLOWERS_ALLOWED_IP_RANGES` for this entry. |
| `readium_enabled` | `false` | Activate the Readium LCP pipeline — uploads will be encrypted and licensable. See [Readium LCP Integration](Readium-LCP-Integration.md). |
| `readium_amount` | `1` | Maximum number of *active* licenses concurrently held against this entry. Must be ≥ 1. |

Partial updates are supported on `PUT /api/v1/catalogs/{catalog_id}/entries/{entry_id}` — any key omitted from `config` keeps its stored value. See [IP-004](../proposals/posts/ip-004-readium-amount-configurability.md) for the `readium_amount` reduction guard.

## Acquisitions

An `Acquisition` is a single file attached to an entry (PDF, EPUB, ZIP, …). A `UserAcquisition` represents one user's access to a specific `Acquisition` — it's what `EVILFLOWERS_ENFORCE_USER_ACQUISITIONS=1` checks before serving downloads.

### User acquisition modes

`EVILFLOWERS_USER_ACQUISITION_MODE` controls whether a single user can hold multiple `UserAcquisition` rows per entry:

- `single` (default): At most one `UserAcquisition` per (user, entry). `POST /api/v1/user-acquisitions` returns `HTTP 303 See Other` (with `Location:` pointing at the existing row) when a record is already present.
- `multiple`: Any number of `UserAcquisition` rows per (user, entry). Each `POST` creates a fresh row.

The setting is read on every request, so it can be flipped without restarting the server.

### Readium LCP entries

When `readium_enabled` is `true`, downloads go through the LCP license workflow instead of the standard acquisition surface — see [Readium LCP Integration](Readium-LCP-Integration.md) for the full pipeline and [Readium LCP Client Integration](Readium-LCP-Client-Integration.md) for the frontend contract.
