# Settings

Some of the settings are configurable via same name environment variable.




| Setting                              | Environment variable support | Default                              | Description                                                                                                                                                        |
|--------------------------------------|------------------------------|--------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| EVILFLOWERS_PAGINATION_DEFAULT_LIMIT | ✔️                           | 10                                   | Default page size in paginated response                                                                                                                            |
| EVILFLOWERS_IMAGE_UPLOAD_MAX_SIZE    | ✔️                           | 5                                    | Maximum image upload size in megabytes                                                                                                                             |
| EVILFLOWERS_IMAGE_MIME               | ❌                            | `image/gif` `image/jpeg` `image/png` | List of supported image MIME types                                                                                                                                 |
| EVILFLOWERS_IMAGE_THUMBNAIL          | ❌                            | `(768, 480)`                         | Image thumbnail dimensions                                                                                                                                         |
| EVILFLOWERS_FEEDS_NEW_LIMIT          | ✔️                           | 20                                   | Number of entries in the **Popular** and **Latest** feeds                                                                                                          |
| EVILFLOWERS_CRON_JOBS                | ❌                            | -                                    | Definition of system CRON jobs                                                                                                                                     |
| EVILFLOWERS_IDENTIFIERS              | ❌                            | `isbn` `doi` `google`                | List of supported identifies                                                                                                                                       |
| EVILFLOWERS_USER_ACQUISITION_MODE    | ️                            | `single`                             | User acquisition mode (check [Acqisitions - User acquisition modes](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Entries#user-acquisition-modes)) |

# Redis keys

- `evilflowers:popularity:<entry_uuid>`: HyperLogLog (check [Entries - Popularity](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Entries#popularity)): 
- `evilflowers:refresh_token:<refresh_token>`: Key with expiration

# Permissions

- `core.add_user`: create new user
- `core.view_user`: list other users than self
- `core.change_user`: edit other users than self
- `core.delete_user`: delete other users
- `core.add_catalog`: create new catalog
- `core.add_apikey`: create API key (long-live access token without expiration)