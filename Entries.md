# Popularity

EvilFlowers provides the ability to sort entries according to their popularity. Popularity is the number of acquisition downloads. If you wish, you can manually increase popularity by triggering `PFADD evilflowers:popularity:<entry_uuid> <visitor_uuid>` Redis command. HyperLogLog values are downloaded to the PostgreSQL database using CRON job which executes `python manage.py popularity` management command every 10min.

Redis instance is defined using these environment variables:

- `REDIS_HOST`
- `REDIS_PORT`
- `REDIS_DATABASE`

# Config

EvilFlowers provides ability to configure some behavior related to the processing or distribution the entry. Currently supported values:

- `EVILFLOWERS_OCR_ENABLED`: If `True` EvilFlowers will try to perform OCR on the input PDF.
- `EVILFLOWERS_OCR_REWRITE`: If `True` and `EVILFLOWERS_OCR_ENABLED` is enabled the EvilFlowers will create or rewrite text layer in the PDF.
- `EVILFLOWERS_ANNOTATIONS_CREATE`: Allow users to create `Annotation` layers on `Entry`
- `EVILFLOWERS_VIEWER_PRINT`: Tells if viewer should show or hide the print button
- `EVILFLOWERS_RENDER_TYPE`: Tells editor the render type method. Currently supported: 
  - `document`: acquisition is downloaded at once
  - `page`: acquisition have to be downloaded per page
- `EVILFLOWERS_SHARE_ENABLED`: Enabled share user-acquisition type
- `evilflowres_metadata_fetch`: If true, EvilFlowers will try to fetch BibTeX information using IDENTIFIERS if present