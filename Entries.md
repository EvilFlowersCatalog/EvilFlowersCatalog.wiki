# Popularity

EvilFlowers provides the ability to sort entries according to their popularity. Popularity is the number of acquisition downloads. If you wish, you can manually increase popularity by triggering `PFADD evilflowers:popularity:<entry_uuid> <visitor_uuid>` Redis command. HyperLogLog values are downloaded to the PostgreSQL database using CRON job which executes `python manage.py popularity` management command every 10min.

Redis instance is defined using these environment variables:

- `REDIS_HOST`
- `REDIS_PORT`
- `REDIS_DATABASE`

# Config

EvilFlowers provides ability to configure some behavior related to the processing or distribution the entry. Currently supported values:

- `evilflowers_ocr_enabled`: If `true` EvilFlowers will try to perform OCR on the input PDF.
- `evilflowers_ocr_rewrite`: If `true` and `EVILFLOWERS_OCR_ENABLED` is enabled the EvilFlowers will create or rewrite text layer in the PDF.
- `evilflowers_annotations_create`: Allow users to create `Annotation` layers on `Entry`
- `evilflowers_viewer_print`: Tells if viewer should show or hide the print button
- `evilflowers_render_type`: Tells editor the render type method. Currently supported: 
  - `document`: acquisition is downloaded at once
  - `page`: acquisition have to be downloaded per page
- `evilflowers_share_enabled`: Enabled share user-acquisition type
- `evilflowres_metadata_fetch`: If `true`, EvilFlowers will try to fetch BibTeX information using IDENTIFIERS if present