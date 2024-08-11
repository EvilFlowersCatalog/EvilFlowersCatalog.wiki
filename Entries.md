# Config

EvilFlowers allows you to tweak certain behaviors related to processing or distributing entries. The current supported values are:

- `evilflowers_ocr_enabled`: If set to `true`, EvilFlowers will attempt OCR magic on input PDFs.
- `evilflowers_ocr_rewrite`: If set to `true` and `EVILFLOWERS_OCR_ENABLED` is enabled, EvilFlowers will conjure or rewrite the text layer in the PDF.
- `evilflowers_annotations_create`: Grants users the power to create `Annotation` layers on `Entry`.
- `evilflowers_viewer_print`: Determines whether the viewer should reveal or conceal the print button.
- `evilflowers_render_type`: Informs the editor of the render method. Currently supported:
  - `document`: Acquisition is downloaded in a single swoop.
  - `page`: Acquisition must be downloaded page by page.
- `evilflowers_share_enabled`: Unleashes the ability to share user-acquisition types.
- `evilflowres_metadata_fetch`: If set to `true`, EvilFlowers will endeavor to fetch BibTeX info using IDENTIFIERS, if available.
- `readium_enabled`: If set to `true`, this Entry will be protected using the Readium DRM.

# Acquisitions

## User acquisition modes

EvilFlowers offers a variety of modes for creating user acquisitions, which can be configured using the `EVIL_FLOWERS_USER_ACQUISITION_MODE`. The modes currently supported are:

- `single`: Users can have only one **UserAcquisition** instance per entry. If a **UserAcquisition** already exists during `POST /v1/user-acquisitions`, the request will return `HTTP 303 See Other`, pointing to the details of the existing **UserAcquisition** instance (`GET /v1/user-acquisitions/:user_acquisition_id`).
- `multiple`: Users can create as many **UserAcquisition** instances as their hearts desire.

