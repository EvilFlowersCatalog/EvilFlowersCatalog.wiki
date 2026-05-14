# Readium LCP Deployment

This guide covers deploying EvilFlowers Catalog with Readium LCP DRM using **shared filesystem storage**. All services (Django, LCP Server, lcpencrypt worker) share a common mount point for publication files.

## Prerequisites

- Docker and Docker Compose
- LCP certificate and private key (obtained from [EDRLab](https://www.edrlab.org/))
- `htpasswd` file for LCP Server basic auth

## Architecture Overview

```
                    ┌────────────────────────┐
                    │    Reverse Proxy        │
                    │   (Nginx / Traefik)     │
                    │    :443 (HTTPS)         │
                    └────────┬───────────────┘
                             │
              ┌──────────────┼──────────────────┐
              │              │                   │
              ▼              ▼                   │
   ┌──────────────┐  ┌─────────────┐            │
   │   Django     │  │  LCP Server │            │
   │   :8000      │  │  :8989 LCP  │            │
   │              │  │  :8990 LSD  │            │
   └──────┬───────┘  └──────┬──────┘            │
          │                 │                   │
          │    ┌────────────┘                   │
          │    │                                │
          ▼    ▼                                │
   ┌──────────────────┐                         │
   │  Shared Volume   │◄────── lcpencrypt ──────┘
   │  /usr/local/app/ │        Worker
   │     private      │
   └──────────────────┘
          │
          ▼
   ┌──────────────┐    ┌──────────────┐
   │   Redis      │    │  PostgreSQL  │
   │   :6379      │    │  :5432       │
   └──────────────┘    └──────────────┘
```

All file-handling services mount the **same host directory** to the **same container path**. This ensures paths like `catalogs/{catalog_id}/{entry_id}/content.epub` resolve identically across Django, the LCP Server, and the lcpencrypt worker.

## Directory Structure

Create the required directory structure on the host:

```bash
mkdir -p data/evilflowers/private    # Shared publication storage
mkdir -p data/readium/db             # LCP Server SQLite database
mkdir -p data/readium/cert           # LCP certificate + private key
mkdir -p data/logs/readium           # LCP Server logs
mkdir -p data/db                     # PostgreSQL data
mkdir -p data/redis                  # Redis data
```

## LCP Server Configuration

### Certificate

Place your LCP certificate files:

```
data/readium/cert/cert.pem       # LCP certificate (from EDRLab)
data/readium/cert/privkey.pem    # LCP private key (from EDRLab)
```

### htpasswd

Create an `htpasswd` file for LCP Server authentication. This secures the internal LCP API:

```bash
htpasswd -c data/readium/htpasswd lcpadmin
```

### config.yaml

Create `data/readium/config.yaml`:

```yaml
profile: "basic"   # "basic" for testing, "1.0" for production

lcp:
  host: "0.0.0.0"
  port: 8989
  public_base_url: "https://your-domain.com"
  database: "sqlite3://file:/usr/local/var/readium/db/lcp.sqlite3?cache=shared&mode=rwc"
  auth_file: "/usr/local/etc/readium/htpasswd"

lsd:
  host: "0.0.0.0"
  port: 8990
  public_base_url: "https://your-domain.com"
  database: "sqlite3://file:/usr/local/var/readium/db/lsd.sqlite3?cache=shared&mode=rwc"
  license_link_url: "https://your-domain.com/readium/v1/licenses/{license_id}.lcpl"

certificate:
  cert: "/usr/local/var/readium/lcp/cert/cert.pem"
  private_key: "/usr/local/var/readium/lcp/cert/privkey.pem"

storage:
  mode: "fs"
  filesystem:
    directory: "/usr/local/app/private"

license:
  links:
    status: "https://your-domain.com/lsd/licenses/{license_id}/status"
    hint: "https://your-domain.com/hint"
    publication: "https://your-domain.com/readium/content/{publication_id}"

logging:
  log_directory: "/var/log/readium"
```

Key points:
- `storage.filesystem.directory` must match the shared mount path (`/usr/local/app/private`)
- `license_link_url` points to the EvilFlowers License Gateway, not directly to the LCP Server
- `publication` link is the public URL where reading apps will download encrypted content

## Docker Compose

### Shared Filesystem Configuration

The critical requirement is that **all file-handling services share the same mount**:

```yaml
services:
  db:
    image: postgres:16
    volumes:
      - ./data/db:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: evil_flowers_catalog
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"

  redis:
    image: "redis:7"
    command: redis-server
    ports:
      - "6379:6379"
    volumes:
      - ./data/redis:/data

  django:
    build: .
    volumes:
      - ./data/evilflowers/private:/usr/local/app/private   # <-- shared mount
    environment:
      # Storage - MUST match the shared mount path
      EVILFLOWERS_STORAGE_FILESYSTEM_DATADIR: /usr/local/app/private

      # Database
      PGHOST: db
      PGDATABASE: evil_flowers_catalog
      PGUSER: postgres
      PGPASSWORD: ${POSTGRES_PASSWORD}

      # Redis
      REDIS_HOST: redis
      REDIS_DATABASE: 1

      # Celery / Event Broker
      CELERY_BROKER_URL: "redis://redis:6379/7"
      CELERY_RESULT_BACKEND: "redis://redis:6379/7"
      EVILFLOWERS_EVENT_BROKER_EXECUTOR: "apps.events.services.CeleryEventExecutionService"
      EVILFLOWERS_EVENT_BROKER_TRANSFORMER: "apps.events.transformers.DjangoTransformer"

      # Readium LCP
      EVILFLOWERS_READIUM_LCPSV_URL: "http://lcpadmin:yourpassword@readium:8989"
      EVILFLOWERS_READIUM_LSDSV_URL: "http://readium:8990"
      EVILFLOWERS_READIUM_BASE_URL: "https://your-domain.com"
    ports:
      - "8000:8000"
    depends_on:
      - db
      - redis
      - readium

  readium:
    image: "ghcr.io/evilflowerscatalog/readium-lcp-server:master"
    volumes:
      - ./data/evilflowers/private:/usr/local/app/private   # <-- shared mount
      - ./data/readium/db:/usr/local/var/readium/db
      - ./data/readium/config.yaml:/usr/local/etc/readium/config.yaml
      - ./data/readium/htpasswd:/usr/local/etc/readium/htpasswd
      - ./data/readium/cert/cert.pem:/usr/local/var/readium/lcp/cert/cert.pem
      - ./data/readium/cert/privkey.pem:/usr/local/var/readium/lcp/cert/privkey.pem
      - ./data/logs/readium:/var/log/readium
    ports:
      - "8989:8989"   # Optional: expose for debugging only
      - "8990:8990"   # Optional: expose for debugging only

  evilflowers-lcpencrypt-worker:
    image: "ghcr.io/evilflowerscatalog/evilflowers-lcpencrypt-worker:master"
    environment:
      BROKER: "redis://redis:6379/7"
      STORAGE_PATH: /usr/local/app/private                  # <-- matches mount
    volumes:
      - ./data/evilflowers/private:/usr/local/app/private   # <-- shared mount
    depends_on:
      - redis
      - readium
```

### Volume Mount Summary

| Service | Host Path | Container Path | Purpose |
|---------|-----------|----------------|---------|
| `django` | `./data/evilflowers/private` | `/usr/local/app/private` | Read/write publications |
| `readium` | `./data/evilflowers/private` | `/usr/local/app/private` | Access encrypted content |
| `evilflowers-lcpencrypt-worker` | `./data/evilflowers/private` | `/usr/local/app/private` | Read originals, write encrypted |

All three must use the **same host path** and the **same container path**.

## Environment Variables

### Django (EvilFlowers Catalog)

| Variable                                           | Example                                            | Description                                                                   |
|----------------------------------------------------|----------------------------------------------------|-------------------------------------------------------------------------------|
| `EVILFLOWERS_STORAGE_FILESYSTEM_DATADIR`           | `/usr/local/app/private`                           | Shared storage mount                                                          |
| `EVILFLOWERS_READIUM_LCPSV_URL`                    | `http://user:pass@readium:8989`                    | LCP License Server (with htpasswd creds)                                      |
| `EVILFLOWERS_READIUM_LSDSV_URL`                    | `http://readium:8990`                              | LCP Status Server                                                             |
| `EVILFLOWERS_READIUM_BASE_URL`                     | `https://your-domain.com`                          | Public base URL for content URLs                                              |
| `EVILFLOWERS_READIUM_PROVIDER_URL`                 | `https://your-domain.com`                          | Provider URL embedded in licenses; defaults to `EVILFLOWERS_READIUM_BASE_URL` |
| `EVILFLOWERS_READIUM_DATADIR`                      | `/mnt/readium`                                     | Local directory for encrypted artifacts                                       |
| `EVILFLOWERS_READIUM_DEFAULT_BORROW_DURATION_DAYS` | `14`                                               | Default loan duration                                                         |
| `EVILFLOWERS_READIUM_MAX_RENEW_DAYS`               | `14`                                               | Maximum renewal extension (IP-003 §3e)                                        |
| `EVILFLOWERS_READIUM_RENEW_EMBARGO_DAYS`           | `30`                                               | Days after license creation before renewals are allowed                       |
| `EVILFLOWERS_READIUM_OVERSHARE_THRESHOLD`          | `5`                                                | Device-count threshold for the `check_overshared_licenses` command            |
| `EVILFLOWERS_READIUM_RESERVATION_CLAIM_HOURS`      | `48`                                               | Claim window after a reservation flips to `available`                         |
| `EVILFLOWERS_READIUM_MAX_RESERVATIONS_PER_USER`    | `5`                                                | Per-user cap on simultaneous non-terminal reservations                        |
| `EVILFLOWERS_READIUM_EXPIRY_REMINDER_DAYS`         | `3`                                                | How many days ahead of expiry the daily reminder fires                        |
| `EVILFLOWERS_EVENT_BROKER_EXECUTOR`                | `apps.events.services.CeleryEventExecutionService` | Celery event broker                                                           |
| `CELERY_BROKER_URL`                                | `redis://redis:6379/7`                             | Redis broker                                                                  |

### lcpencrypt Worker

| Variable | Example | Description |
|----------|---------|-------------|
| `BROKER` | `redis://redis:6379/7` | Must use the same Redis database as Django's Celery |
| `STORAGE_PATH` | `/usr/local/app/private` | Must match the shared mount path |

The worker receives `lcpsv` and `url` as task parameters from Django — these are not configured as worker environment variables.

## Encryption Flow (Filesystem)

When an admin uploads a publication to a readium-enabled entry:

```
1. Django saves file to:
   /usr/local/app/private/catalogs/{catalog_id}/{entry_id}/content.epub

2. Django sets EncryptedContent status to REGISTERED optimistically, then queues
   a Celery task with:
   input_file  = "catalogs/{catalog_id}/{entry_id}/content.epub"
   contentid   = {lcp_content_id}   (UUID, no extension)
   storage     = "catalogs/{catalog_id}/{entry_id}/encrypted"
   filename    = {lcp_content_id}   (no extension; lcpencrypt appends .lcpdf/.epub)
   lcpsv       = "http://user:pass@readium:8989"
   url         = "https://your-domain.com/readium/v1/content"

   Note: no -notify parameter is passed. LCP server registration via -lcpsv is
   sufficient. The status is set optimistically because lcpencrypt registers
   synchronously with the LCP server before returning, and encryption typically
   completes in under one second.

3. Worker resolves paths against STORAGE_PATH:
   input  = /usr/local/app/private/catalogs/{catalog_id}/{entry_id}/content.epub
   output = /usr/local/app/private/catalogs/{catalog_id}/{entry_id}/encrypted/{lcp_content_id}.lcpdf

4. Worker runs lcpencrypt binary:
   - Encrypts file with AES-256
   - Registers content with LCP Server via -lcpsv (PUT /content/{content_id})
```

## Enabling Readium on Entries

After deployment, enable LCP on individual entries via the API:

```http
PATCH /api/v1/entries/{entry_id}
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "config": {
    "readium_enabled": true,
    "readium_amount": 5
  }
}
```

- `readium_enabled`: Activates LCP encryption for new acquisitions
- `readium_amount`: Maximum concurrent licenses (borrowing slots)

To bulk-encrypt existing acquisitions for readium-enabled entries:

```bash
# Dry run first
python manage.py encrypt_readium_content --catalog <catalog_id> --dry-run

# Run encryption
python manage.py encrypt_readium_content --catalog <catalog_id>
```

## Verification

### 1. Check service connectivity

```bash
# From Django container - verify LCP Server is reachable
docker compose exec django curl -s http://readium:8989/

# From worker container - verify Redis broker
docker compose exec evilflowers-lcpencrypt-worker redis-cli -u redis://redis:6379/7 ping
```

### 2. Check shared volume

```bash
# Write a test file from Django
docker compose exec django touch /usr/local/app/private/test_shared

# Verify it's visible from the worker
docker compose exec evilflowers-lcpencrypt-worker ls /usr/local/app/private/test_shared

# Verify it's visible from LCP Server
docker compose exec readium ls /usr/local/app/private/test_shared

# Clean up
docker compose exec django rm /usr/local/app/private/test_shared
```

### 3. Test encryption workflow

1. Upload a publication to a readium-enabled entry
2. Check `EncryptedContent` status via API:
   ```http
   GET /readium/v1/entries/{entry_id}/encryption
   ```
3. Monitor worker logs:
   ```bash
   docker compose logs -f evilflowers-lcpencrypt-worker
   ```
4. Verify encrypted file exists:
   ```bash
   docker compose exec django ls /usr/local/app/private/catalogs/{catalog_id}/{entry_id}/encrypted/
   ```

### 4. Test license creation

The user must have a passphrase set on their profile before requesting a license. The passphrase is stored on the user account, not submitted per request.

```http
POST /readium/v1/licenses
Authorization: Bearer <token>
Content-Type: application/json

{
  "entry_id": "<entry_uuid>",
  "duration": "14 00:00:00"
}
```

The `duration` field uses Django's duration string format: `"DD HH:MM:SS"`. For 14 days use `"14 00:00:00"`. The `starts_at` field is optional and defaults to the current time.

Then download the license file:

```http
GET /readium/v1/licenses/{license_id}.lcpl
Authorization: Bearer <token>
```

Open the `.lcpl` file in [Thorium Reader](https://www.edrlab.org/software/thorium-reader/) and enter the user's passphrase to verify end-to-end flow.

## Troubleshooting

### EncryptedContent stuck in ENCRYPTING

- Check worker logs: `docker compose logs evilflowers-lcpencrypt-worker`
- Verify the worker can read the input file at `STORAGE_PATH/{input_file}`
- Verify the worker can reach the LCP Server at the `lcpsv` URL

### LCP Server returns 404 on content registration

- Check that `EVILFLOWERS_READIUM_LCPSV_URL` contains valid htpasswd credentials
- Verify the `readium` service is reachable from the worker container on port 8989
- Check Django URL configuration includes the readium URLs at `readium/v1/`

### Permission denied on shared volume

- Ensure all containers run with compatible UIDs, or set permissive directory permissions:
  ```bash
  chmod -R 777 data/evilflowers/private  # development only
  ```
- In production, align container UIDs or use a shared group

### LCP Server connection refused

- Check that the `readium` service is healthy: `docker compose ps`
- Verify `config.yaml` has correct bind address (`0.0.0.0`, not `127.0.0.1`)
- Check htpasswd credentials match what's in `EVILFLOWERS_READIUM_LCPSV_URL`

## Security Notes

- LCP Server ports (8989, 8990) must **not** be exposed publicly; they should only be accessible within the Docker network
- The `EVILFLOWERS_READIUM_LCPSV_URL` contains credentials -- use Docker secrets or environment file (`.env`) rather than hardcoding in `compose.yml`
- Encrypted content can be served publicly (it's encrypted with AES-256), but original unencrypted files must remain private
- In production, switch LCP profile from `"basic"` to `"1.0"` after EDRLab certification

## Related Documentation

- [Readium LCP Integration](./Readium-LCP-Integration) - API and architecture details
- [Readium LCP Client Integration](./Readium-LCP-Client-Integration) - Frontend integration guide
- [Storage](./Storage) - Storage driver configuration
- [Settings & Enumerations](./Settings-&-Enumerations) - All configuration options
- [LCP Server Wiki](https://github.com/readium/readium-lcp-server/wiki) - Upstream LCP Server documentation
