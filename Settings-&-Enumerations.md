# Settings

Some of the settings are configurable via same name environment variable.

| Setting                                | Environment variable support | Default                                           | Description                                                                                                                                                        |
|----------------------------------------|------------------------------|---------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| EVILFLOWERS_PAGINATION_DEFAULT_LIMIT   | ✔️                           | 10                                                | Default page size in paginated response                                                                                                                            |
| EVILFLOWERS_IMAGE_UPLOAD_MAX_SIZE      | ✔️                           | 5                                                 | Maximum image upload size in megabytes                                                                                                                             |
| EVILFLOWERS_IMAGE_MIME                 | ❌                            | `image/gif` `image/jpeg` `image/png`              | List of supported image MIME types                                                                                                                                 |
| EVILFLOWERS_IMAGE_THUMBNAIL            | ❌                            | `(768, 480)`                                      | Image thumbnail dimensions                                                                                                                                         |
| EVILFLOWERS_FEEDS_NEW_LIMIT            | ✔️                           | 20                                                | Number of entries in the **Popular** and **Latest** feeds                                                                                                          |
| EVILFLOWERS_CRON_JOBS                  | ❌                           | -                                                 | Definition of system CRON jobs                                                                                                                                     |
| EVILFLOWERS_IDENTIFIERS                | ❌                           | `isbn` `doi` `google`                             | List of supported identifies                                                                                                                                       |
| EVILFLOWERS_ENFORCE_USER_ACQUISITIONS  | ✔️                           | `0` `1`                                           | If enabled, `UserAcquisition` is created according to the  `EVILFLOWERS_USER_ACQUISITION_MODE` and `/data/v1/acquisitions/<uuid:acquisition_id>` returns HTTP 303 - See other |
| EVILFLOWERS_USER_ACQUISITION_MODE      | ✔️                           | `single`                                          | User acquisition mode (check [Acqisitions - User acquisition modes](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Entries#user-acquisition-modes)) |
| EVILFLOWERS_STORAGE_DRIVER             | ✔️                           | `apps...FileSystemStorage` | Storage driver (check [Storage](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Storage))                                                            |
| EVILFLOWERS_STORAGE_FILESYSTEM_DATADIR | ✔️                           | -                                                 | Check [Storage - Filesystem storage](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Storage#filesystemstorage)                                      |
| EVILFLOWERS_STORAGE_S3_HOST            | ✔️                           | -                                                 | Check [Storage - S3 storage](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Storage#s3storage)                                                      |
| EVILFLOWERS_STORAGE_S3_ACCESS_KEY      | ✔️                           | -                                                 | Check [Storage - S3 storage](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Storage#s3storage)                                                      |
| EVILFLOWERS_STORAGE_S3_SECRET_KEY      | ✔️                           | -                                                 | Check [Storage - S3 storage](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Storage#s3storage)                                                      |
| EVILFLOWERS_STORAGE_S3_SECURE          | ✔️                           | False                                             | Check [Storage - S3 storage](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Storage#s3storage)                                                      |
| EVILFLOWERS_STORAGE_S3_BUCKET          | ✔️                           | -                                                 | Check [Storage - S3 storage](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Storage#s3storage)                                                      |
| EVILFLOWERS_MODIFIERS                  | ❌                            | -                                                 | File modifiers used in user acquisitions                                                                                                                           |
| EVILFLOWERS_CONTACT_EMAIL              | ✔️                           | -                                                 | Administrator contact email address shown in the document intro generated in the user acquisitions                                                                 |

# Redis keys

- `evilflowers:refresh_token:<refresh_token>`: Refresh token with expiration (check [Security - Authentication](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Security#authentication))

# Permissions

- `core.add_user`: create new user
- `core.view_user`: list other users than self
- `core.change_user`: edit other users than self
- `core.delete_user`: delete other users
- `core.add_catalog`: create new catalog
- `core.add_apikey`: create API key (long-live access token without expiration)