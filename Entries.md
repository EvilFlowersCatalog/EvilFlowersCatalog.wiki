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

### Reuse (IP-036)

A personal `POST /api/v1/user-acquisitions` answers `303 See Other` (with `Location:` pointing at the existing row)
when the user already holds a **live grant with the same acquisition and page range**, and creates one otherwise. A
different `range` is a different grant. Shared grants are links and always new.

`EVILFLOWERS_USER_ACQUISITION_MODE` (`single`/`multiple`) was removed in IP-036; a deployment that still sets it gets
a warning at start.

### Expiry and revocation

A `UserAcquisition` with `expire_at` in the past opens nothing (#215):

- downloads answer `410 Gone` with problem type `/user-acquisition-expired`, for every type, shared links included;
- annotations, regions, extraction and the assistant refuse it;
- it no longer counts as an own copy in the content gate.

Its record (`GET /api/v1/user-acquisitions/<id>`) stays visible to its holder. An expired row is never reused: the
next request creates a new one, and the old row stays as history.

`DELETE /api/v1/user-acquisitions/<id>` revokes a grant by expiring it now (its holder, a manager of the entry's
catalog, a superuser): `204`, and every read path refuses it from the next request, ranges of an open reading
session included. Its annotations and history stay.

A live grant stands on its own (IP-036 Q1): removing a reader from a catalog does not end their grants. To cut a
reader off, revoke their grants **and** remove them from the catalog, otherwise they can `POST` a new grant.

### Personalised copies (IP-036)

`EVILFLOWERS_PERSONALISED_COPY_SCOPE` decides whose a personalised PDF is:

- `reader` (default): one copy per reader and variant (page range, `?page=`, drawn annotations), shared by all their
  grants and watermarked with the reader and a copy id. Re-opens never render again.
- `grant`: one copy per grant, watermarked with the grant id (before IP-036).

A new personal grant of a PDF is rendered ahead of its first download (`EVILFLOWERS_PERSONALISED_PRERENDER`). See
`docs/files/streaming.md` for ranges, signed URLs and the database-free range path.

### Readium LCP entries

When `readium_enabled` is `true`, downloads go through the LCP license workflow instead of the standard acquisition surface — see [Readium LCP Integration](Readium-LCP-Integration.md) for the full pipeline and [Readium LCP Client Integration](Readium-LCP-Client-Integration.md) for the frontend contract.
