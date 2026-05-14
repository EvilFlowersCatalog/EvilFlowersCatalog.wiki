# Readium LCP Integration Guide

This document describes the complete Readium LCP (Licensed Content Protection) integration in EvilFlowers Catalog.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Components](#components)
- [Workflows](#workflows)
- [API Endpoints](#api-endpoints)
- [Configuration](#configuration)
- [Database Models](#database-models)
- [Deprecated and Dead Code](#deprecated-and-dead-code)

---

## Overview

EvilFlowers Catalog implements **Standard LCP** (per-publication encryption):
- One encrypted file per publication
- Multiple user licenses reference the same encrypted content
- Each license uses the user's stored passphrase hash
- Efficient storage and bandwidth usage

### Key Features

✅ **Per-Publication Encryption**: Encrypt once, license many times
✅ **Service Layer Architecture**: Clean separation of concerns
✅ **Explicit License Creation**: No automatic behaviors
✅ **License Gateway Pattern**: Standard LCP integration
✅ **Optimistic Registration**: Status set to REGISTERED immediately on queue; optional webhook for confirmation

---

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    EvilFlowers API                       │
│  (Django Application - Public HTTPS Endpoint)           │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ┌──────────────────────────────────────────────────┐  │
│  │            Service Layer                         │  │
│  ├──────────────────────────────────────────────────┤  │
│  │  • ContentEncryptionService                      │  │
│  │  • LCPServerClient                               │  │
│  │  • StatusServerClient                            │  │
│  │  • LicenseService                                │  │
│  └──────────────────────────────────────────────────┘  │
│                                                          │
│  ┌──────────────────────────────────────────────────┐  │
│  │            Views/API Endpoints                   │  │
│  ├──────────────────────────────────────────────────┤  │
│  │  • POST /licenses (create)                       │  │
│  │  • GET /licenses/{id}.lcpl (License Gateway)     │  │
│  │  • POST /hooks/encryption (webhook)              │  │
│  │  • GET /entries/{id}/availability                │  │
│  └──────────────────────────────────────────────────┘  │
│                                                          │
└────────────┬──────────────────────────┬─────────────────┘
             │                          │
             │ (Internal Network)       │
             ▼                          ▼
    ┌─────────────────┐      ┌──────────────────┐
    │  LCP License    │      │  LCP Status      │
    │  Server (lcpsv) │      │  Server (lsd)    │
    │                 │      │                  │
    │  Port: 8989     │      │  Port: 8990      │
    │  (Internal)     │      │  (Internal)      │
    └─────────────────┘      └──────────────────┘
             │
             │ (Calls Store Method)
             ▼
    ┌─────────────────┐
    │  lcpencrypt     │
    │  Worker         │
    │  (Celery Queue) │
    └─────────────────┘
```

### Security Model

- **EvilFlowers API**: Public HTTPS endpoint, requires authentication
- **LCP Servers**: Internal network only, NOT web-accessible
- **lcpencrypt Worker**: Internal Celery worker, communicates with LCP Server
- **Encrypted Content**: Can be served publicly (content is encrypted)

---

## Components

### 1. Service Layer

#### ContentEncryptionService

Manages the content encryption lifecycle.

**Key Methods**:
- `encrypt_acquisition(acquisition)` - Triggers encryption for a publication
- `mark_encryption_completed(lcp_content_id, encrypted_url)` - Called by optional webhook on success
- `mark_encryption_failed(lcp_content_id, error_message)` - Called by optional webhook on error
- `mark_registered_with_lcp_server(encrypted_content)` - Marks content as registered
- `get_encrypted_content_url(encrypted_content)` - Generates public download URL
- `is_ready_for_licensing(acquisition)` - Checks if content is ready (status == REGISTERED)

#### LCPServerClient

Communicates with the LCP License Server (lcpsv).

**Key Methods**:
- `generate_license(license, user_passphrase, passphrase_hash, print_limit, copy_limit)` - Creates new license
- `fetch_fresh_license(license)` - Gets updated license (for License Gateway)
- `update_license_rights(license)` - Updates dates/limits for renewals/returns
- `hash_passphrase(passphrase)` - SHA-256 hash of passphrase (uppercase)

The client reads `EVILFLOWERS_READIUM_LCPSV_URL` for the license server address and falls back to `EVILFLOWERS_READIUM_BASE_URL` for the `provider_url` (overridable via `EVILFLOWERS_READIUM_PROVIDER_URL`).

#### StatusServerClient

Communicates with the LCP Status Server (lsd).

**Key Methods**:
- `register_license(lcp_license)` - Registers license with Status Server
- `revoke_license(license, reason)` - Permanently revokes license
- `return_license(license)` - Returns license (ends immediately, updates LCP Server rights)
- `renew_license(license, new_end_date)` - Extends license validity, updates LCP Server rights
- `cancel_license(license, reason)` - User-initiated cancellation
- `get_license_status(license)` - Query current status (not exposed via API, see [Deprecated and Dead Code](#deprecated-and-dead-code))
- `get_registered_devices(license)` - List registered devices (not exposed via API)
- `check_overshared_licenses(device_threshold)` - Detect abuse (not called anywhere)

#### LicenseService

Manages the complete license lifecycle.

**Key Methods**:
- `get_entry_availability(entry, start_date, end_date)` - Calendar-based availability
- `can_user_borrow(entry, user, start_date, end_date)` - Pre-creation validation
- `create_license(entry, user, start_date, duration_days, ...)` - **Main entry point** for license creation; the user must have `lcp_passphrase_hash` set on their profile
- `fetch_fresh_license(license)` - Used by License Gateway
- `renew_license(license, new_duration_days)` - Extend license
- `return_license(license)` - End license immediately
- `revoke_license(license, reason)` - Permanent revocation
- `cancel_license(license, reason)` - User cancellation
- `get_license_status(license)` - Delegates to StatusServerClient (not exposed via API)
- `get_registered_devices(license)` - Delegates to StatusServerClient (not exposed via API)

### 2. Models

#### EncryptedContent

Tracks encryption status per publication (one per Acquisition).

**Fields**:
- `acquisition` (OneToOneField) - Link to Acquisition
- `status` (CharField) - pending / encrypting / completed / failed / registered
- `lcp_content_id` (CharField) - Unique UUID for this encrypted content
- `encrypted_path` (CharField) - Path to encrypted file
- `encrypted_url` (URLField) - Public download URL (set optimistically at queue time)
- `encryption_algorithm` (CharField) - Always `http://www.w3.org/2001/04/xmlenc#aes256-cbc`
- `content_key_encrypted` (TextField) - Field exists but is never populated
- `encrypted_at`, `registered_at` (DateTimeField) - Timestamps
- `error_message` (TextField) - Error details if failed

**Status transitions**: See [Workflow 1](#workflow-1-content-encryption-one-time-per-publication).

#### License

Represents a user license for an entry.

**Fields**:
- `entry` (ForeignKey) - Entry being licensed
- `user` (ForeignKey) - User owning the license
- `encrypted_content` (ForeignKey) - Link to encrypted content (shared across users)
- `state` (CharField) - ready / active / returned / expired / revoked / cancelled
- `starts_at`, `expires_at` (DateTimeField) - License validity period
- `lcp_license_id` (UUIDField) - LCP Server license ID
- `passphrase_hint` (CharField) - User's passphrase hint
- `passphrase_hash` (CharField) - SHA-256 hash of passphrase (uppercase hex)
- `device_count` (PositiveIntegerField) - Number of registered devices

### 3. Signal Handler

The `trigger_readium_encryption` post-save signal on the `Entry` model (`apps/core/models/entry.py`) automatically triggers `ContentEncryptionService.encrypt_acquisition()` for each existing EPUB or PDF acquisition whenever `readium_enabled` is set to `True` on an entry. This ensures that toggling Readium on an entry with existing files will immediately queue the encryption worker.

---

## Workflows

### Workflow 1: Content Encryption (One-Time Per Publication)

The service uses an **optimistic registration** strategy: immediately after creating the `EncryptedContent` record, the status is set to `REGISTERED` and `encrypted_url` is computed before the worker is even queued. This works because `lcpencrypt` registers synchronously with the LCP server via `-lcpsv` before returning, and encryption typically completes in under one second. The `-notify` flag is not passed to the worker; LCP server registration via `-lcpsv` is sufficient.

If a webhook call is received (for example when a `-notify` URL is configured externally), the webhook handler will call `mark_encryption_completed()` then `mark_registered_with_lcp_server()`, updating status through `COMPLETED` back to `REGISTERED`.

```mermaid
sequenceDiagram
    participant Admin
    participant Django
    participant CES as ContentEncryptionService
    participant Broker as Event Broker
    participant Worker as lcpencrypt Worker
    participant LCP as LCP License Server

    Admin->>Django: Upload Entry + Acquisition (readium_enabled=True)
    Django->>CES: encrypt_acquisition(acquisition)
    CES->>Django: Create EncryptedContent (status=PENDING)
    CES->>Django: Set status=REGISTERED, encrypted_url (optimistic)
    CES->>Broker: Queue lcpencrypt task
    Note over CES,Broker: params: input_file, contentid, storage, filename, lcpsv, url

    Broker->>Worker: Dispatch task
    Worker->>Worker: Encrypt file with AES-256
    Worker->>LCP: Register via -lcpsv (Store Method)
    LCP-->>Worker: OK (content registered)
    Note over Worker: No -notify: registration via -lcpsv is sufficient
```

**Worker task parameters**:
- `input_file`: Original file storage path
- `contentid`: `lcp_content_id` (UUID)
- `storage`: Catalog-relative output directory for encrypted file
- `filename`: `lcp_content_id` (no extension; lcpencrypt appends `.lcpdf` or `.epub`)
- `lcpsv`: LCP License Server URL (internal)
- `url`: `{EVILFLOWERS_READIUM_BASE_URL}/readium/v1/content` — LCP server registers `{url}/{filename}` as the content location

### Workflow 2: License Creation

Before creating a license the user **must** have `lcp_passphrase_hash` set on their profile. This is done via `PUT /api/v1/users/{id}` with the `lcp_passphrase` field. The API view hashes the passphrase with SHA-256 and stores it on the user. If no passphrase hash is present, `LicenseService.create_license()` raises a `ValueError`.

```mermaid
sequenceDiagram
    participant User
    participant API as License API
    participant LS as LicenseService
    participant LCP as LCPServerClient
    participant LSD as StatusServerClient
    participant LCPSV as LCP Server
    participant LSDSV as Status Server

    User->>API: POST /readium/v1/licenses
    Note over User,API: {entry_id, duration, starts_at (optional)}

    API->>LS: create_license(entry, user, start_date, duration_days)
    LS->>LS: Read user.lcp_passphrase_hash (raises ValueError if missing)
    LS->>LS: can_user_borrow() — validate availability
    LS->>LS: Check encrypted_content.status == REGISTERED
    LS->>API: Create License record (state=READY)

    LS->>LCP: generate_license(license, passphrase_hash)
    LCP->>LCPSV: POST /contents/{lcp_content_id}/license
    LCPSV-->>LCP: Return complete LCP license JSON
    LCP->>API: Update License.lcp_license_id

    LS->>LSD: register_license(lcp_license)
    LSD->>LSDSV: PUT /licenses
    LSDSV-->>LSD: OK

    API-->>User: Return License (state=READY)
```

**Steps**:
1. User requests license via `POST /readium/v1/licenses`:
   ```json
   {
     "entry_id": "uuid",
     "duration": "14 00:00:00",
     "starts_at": "2025-01-01T00:00:00Z"
   }
   ```
   `starts_at` is optional; it defaults to the current time.
2. LicenseService validates:
   - User has `lcp_passphrase_hash` set
   - Concurrent license limits not exceeded
   - User does not already have an active license for the entry
   - Content is encrypted and registered (`status == REGISTERED`)
3. License record created (`state=READY`)
4. `LCPServerClient.generate_license()`:
   - Sends partial-license payload with user info and passphrase hash to `POST /contents/{lcp_content_id}/license`
   - Receives complete LCP license JSON; stores `lcp_license_id` on the License record
5. `StatusServerClient.register_license()`:
   - Registers license with Status Server: `PUT /licenses`
6. Returns License to user

### Workflow 3: Reading App Downloads License (License Gateway)

```mermaid
sequenceDiagram
    participant App as Reading App
    participant GW as License Gateway
    participant LS as LicenseService
    participant LCP as LCPServerClient
    participant LCPSV as LCP Server

    App->>GW: GET /readium/v1/licenses/{id}.lcpl
    Note over App,GW: With authentication (Bearer token or Basic auth)

    GW->>GW: Authenticate user
    GW->>GW: Check permissions (user owns license)
    GW->>LS: fetch_fresh_license(license)

    LS->>LS: Validate license state (not revoked/expired/cancelled)
    LS->>LCP: fetch_fresh_license(license)
    LCP->>LCPSV: POST /licenses/{lcp_license_id}
    Note over LCP,LCPSV: Include user info + passphrase hash
    LCPSV-->>LCP: Fresh LCP license JSON

    LCP-->>LS: Return fresh license
    LS-->>GW: Return fresh license
    GW-->>App: Return .lcpl file
    Note over GW,App: Content-Type: application/vnd.readium.lcp.license.v1.0+json

    App->>App: Import .lcpl file
    App->>App: Prompt user for passphrase
    App->>App: Hash passphrase, verify against license
    App->>App: Extract encrypted_url from license
```

**Steps**:
1. Reading app requests: `GET /readium/v1/licenses/{id}.lcpl`
2. License Gateway (`LicenseDownloadView`):
   - Authenticates user (Bearer/Basic auth)
   - Verifies user owns the license
   - Validates license state (not revoked, expired, or cancelled)
3. Calls `LicenseService.fetch_fresh_license()`
4. `LCPServerClient` fetches fresh license from LCP Server via `POST /licenses/{lcp_license_id}`
5. Returns `.lcpl` file with `Content-Type: application/vnd.readium.lcp.license.v1.0+json`
6. Reading app:
   - Imports `.lcpl` file
   - Prompts user for passphrase
   - Hashes passphrase and verifies against the license
   - Downloads encrypted content from `encrypted_url`
   - Decrypts with passphrase

### Workflow 4: License State Changes

**Return License**:
```
User/App → PUT /readium/v1/licenses/{id}  {"state": "returned"}
  → LicenseService.return_license()
  → StatusServerClient.return_license()
      → license.expires_at = now(), license.state = RETURNED
      → LCPServerClient.update_license_rights()  (PATCH /licenses/{id})
```

**Renew License**:
```
User/Admin → PUT /readium/v1/licenses/{id}  {"state": "renewed", "duration": "14 00:00:00"}
  → LicenseService.renew_license(new_duration_days=14)
  → StatusServerClient.renew_license()
      → license.expires_at = now() + 14 days
      → LCPServerClient.update_license_rights()  (PATCH /licenses/{id})
  → License remains ACTIVE/READY
```

**Revoke License**:
```
Admin → PUT /readium/v1/licenses/{id}  {"state": "revoked"}
  → LicenseService.revoke_license()
  → StatusServerClient.revoke_license()
      → PATCH /licenses/{lcp_license_id}/status  {"status": "revoked"}
      → license.state = REVOKED (permanent)
```

---

## API Endpoints

All endpoints are under the `/readium/v1/` prefix.

### POST /licenses

Create a new license for a user. Requires `lcp_passphrase_hash` to be set on the user profile beforehand.

**Request body**:
```json
{
  "entry_id": "uuid",
  "duration": "14 00:00:00",
  "starts_at": "2025-01-01T00:00:00Z"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `entry_id` | UUID | Yes | UUID of a readium-enabled Entry |
| `duration` | Duration string | Yes | License duration, e.g. `"14 00:00:00"` for 14 days |
| `starts_at` | ISO 8601 datetime | No | License start time (default: now) |

**Response** (201 Created):
```json
{
  "id": "uuid",
  "entry_id": "uuid",
  "user_id": "uuid",
  "state": "ready",
  "starts_at": "2025-01-01T00:00:00Z",
  "expires_at": "2025-01-15T00:00:00Z",
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-01-01T00:00:00Z",
  "download_url": "/readium/v1/licenses/{id}.lcpl"
}
```

### GET /licenses

List licenses. Non-superusers see only their own licenses.

**Filter parameters**:

| Parameter | Type | Description |
|-----------|------|-------------|
| `user_id` | UUID | Filter by user (superusers only) |
| `entry_id` | UUID | Filter by entry |
| `state` | string | Filter by license state |
| `starts_at__gte` | ISO 8601 | Licenses starting on or after this datetime |
| `starts_at__lte` | ISO 8601 | Licenses starting on or before this datetime |
| `expires_at__gte` | ISO 8601 | Licenses expiring on or after this datetime |
| `expires_at__lte` | ISO 8601 | Licenses expiring on or before this datetime |

**Response**:
```json
{
  "results": [
    {
      "id": "uuid",
      "entry_id": "uuid",
      "user_id": "uuid",
      "state": "active",
      "starts_at": "2025-01-01T00:00:00Z",
      "expires_at": "2025-01-15T00:00:00Z",
      "created_at": "2025-01-01T00:00:00Z",
      "updated_at": "2025-01-01T00:00:00Z",
      "download_url": "/readium/v1/licenses/{id}.lcpl",
      "entry": { ... }
    }
  ]
}
```

The list endpoint uses `LicenseSerializer.Detailed`, which includes a nested `entry` object. The detail endpoint (`GET /licenses/{id}`) uses `LicenseSerializer.Base`, which omits the nested entry.

### GET /licenses/{id}

Get license details (Base serializer, no nested entry).

### GET /licenses/{id}.lcpl

**License Gateway**: Download `.lcpl` file for reading apps.

**Response**:
- `Content-Type: application/vnd.readium.lcp.license.v1.0+json`
- `Content-Disposition: attachment; filename="BookTitle.lcpl"`
- Body: Complete LCP license JSON

### PUT /licenses/{id}

Update license state and optionally duration.

**Request body**:
```json
{
  "state": "returned",
  "duration": "14 00:00:00"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `state` | string | No | New state: `active`, `returned`, `renewed`, `revoked`, `cancelled` |
| `duration` | Duration string | No | Used with `state=renewed` to set renewal period |

### GET /entries/{id}/availability

Get availability calendar for an entry.

**Query parameters**:
- `start_date`: Start of date range (ISO 8601)
- `end_date`: End of date range (ISO 8601)

**Response**:
```json
{
  "available": true,
  "max_concurrent": 5,
  "calendar": [
    {
      "date": "2025-01-01",
      "available_slots": 3,
      "total_slots": 5,
      "is_available": true
    }
  ]
}
```

### POST /hooks/encryption

Webhook for optional `lcpencrypt` CMS notification (internal use).

The webhook is not required for normal operation because the service uses optimistic registration. If called, it drives the `EncryptedContent` through `COMPLETED` then back to `REGISTERED`. The code checks both `payload.get("uuid")` and `payload.get("contentid")` for compatibility.

**Request body (CMSMsg format)**:
```json
{
  "uuid": "lcp_content_id",
  "title": "Publication title",
  "content_type": "application/pdf+lcp",
  "date_published": "...",
  "description": "..."
}
```

If this webhook returns a non-2xx status, `lcpencrypt` will roll back by deleting the content from the LCP server. The endpoint must always return 2xx on success.

---

## Configuration

### Django Settings

```python
# LCP License Server (Internal — NOT web-accessible)
# Default: http://127.0.0.1:8989
EVILFLOWERS_READIUM_LCPSV_URL = 'http://user:pass@lcp-server:8989'

# LCP Status Server (Internal — NOT web-accessible)
# Default: http://127.0.0.1:8990
EVILFLOWERS_READIUM_LSDSV_URL = 'http://lsd-server:8990'

# Public base URL used for encrypted content URLs in licenses
# Default: http://{DJANGO_RUNSERVER_IP}:{DJANGO_RUNSERVER_PORT}
EVILFLOWERS_READIUM_BASE_URL = 'https://yourdomain.com'

# Local directory for encrypted content storage
# Default: {BASE_DIR}/data/evilflowers/readium
EVILFLOWERS_READIUM_DATADIR = '/mnt/readium'

# Provider URL embedded in LCP licenses (optional)
# Default: falls back to EVILFLOWERS_READIUM_BASE_URL
EVILFLOWERS_READIUM_PROVIDER_URL = 'https://yourdomain.com'
```

> **Deprecated**: `EVILFLOWERS_READIUM_LCPENCRYPT_NOTIFY_URL` is defined in settings and present in `.env.example` and `compose.yml` for backwards compatibility, but it is **no longer read by any service code**. See [Deprecated and Dead Code](#deprecated-and-dead-code).

### LCP License Server Configuration

**`config.yaml`**:
```yaml
lcp:
  public_base_url: "https://yourdomain.com"
  host: "0.0.0.0"
  port: 8989
```

### LSD Status Server Configuration

**`config.yaml`**:
```yaml
lsd:
  public_base_url: "https://yourdomain.com"
  license_link_url: "https://yourdomain.com/readium/v1/licenses/{license_id}.lcpl"
  host: "0.0.0.0"
  port: 8990
```

### Entry Configuration

Configure per-entry LCP behaviour through the standard entry write endpoint:

```http
PUT /api/v1/catalogs/{catalog_id}/entries/{entry_id}
Content-Type: application/json

{
  "config": {
    "readium_enabled": true,
    "readium_amount": 5
  }
}
```

The default value for `readium_enabled` is `false` and for `readium_amount` is `1`. `readium_amount` is the maximum number of concurrent **active** licenses on this entry; the form validator rejects values below `1`.

Partial updates are supported — keys omitted from `config` retain their stored value. To change only `readium_amount`, send `{ "config": { "readium_amount": 5 } }` and `readium_enabled` (and every other config key) is preserved.

#### Reducing `readium_amount`

`readium_amount` reductions that would over-saturate the entry are **hard-rejected** at the API layer. If 4 licenses are currently active and you `PUT` `readium_amount=2`, the server returns:

```http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json

{
  "title": "Cannot reduce readium_amount below current active license count",
  "type": "/readium-amount-below-active-count",
  "detail": "Requested readium_amount=2 is below the current active license count=4. Revoke or wait for excess licenses to terminate, then retry.",
  "additional_data": {
    "current_active_count": 4,
    "requested_readium_amount": 2,
    "licenses_url": "/readium/v1/licenses?entry_id={uuid}&state=active"
  }
}
```

Operator playbook to reduce:

1. `GET /readium/v1/licenses?entry_id={uuid}&state=active` — list the active licenses.
2. For each license you intend to terminate early, `PATCH /readium/v1/licenses/{license_id} { "state": "revoked" }`. Or wait for natural attrition (return / expiry).
3. When `active_count <= desired_amount`, retry the `PUT`.

Equality is allowed: `readium_amount == active_count` succeeds.

#### Detecting pre-existing over-saturation

Entries whose `readium_amount` was written via direct JSON before IP-004 may carry `active_count > readium_amount`. The form validator only catches new writes, so legacy state is surfaced on the entry serializer (`active_count`, `over_saturated`) and via a list filter:

```
GET /api/v1/entries?over_saturated=true
```

These entries need manual remediation (same revoke-or-wait playbook above).

#### Saturation filtering

Operators can find entries by computed LCP state:

```
GET /api/v1/entries?lcp_state=fully_borrowed
GET /api/v1/entries?lcp_state=fully_borrowed,available_in_days
```

Valid values: `not_lcp`, `available_now`, `available_in_days`, `active_loan_for_user`, `fully_borrowed`. The filter is computed per-request and is linear in catalog size — pair with pagination.

### Permissions

License management permissions are split between state changes (admin-friendly) and content downloads (owner-only):

- **`PATCH /readium/v1/licenses/{id}` (return / revoke / cancel)** — license owner OR catalog manager (`UserCatalog.Mode.MANAGE`) OR superuser.
- **`GET /readium/v1/licenses/{id}.lcpl` (download `.lcpl`)** — license owner only. Catalog managers and superusers are NOT exempted; break-glass content access goes through a separate audited management command.
- **License list (`GET /readium/v1/licenses?entry_id=…`)** — owner sees their own; catalog manager sees licenses on entries in catalogs they MANAGE; superuser sees all.
- **Reservation list (`GET /readium/v1/reservations?entry_id=…`)** — symmetric with licenses; catalog managers see row-level data including `user_id` and `position`.

### Audit query for legacy bad values

If you suspect direct-JSON writes set `readium_amount<1` or omitted the key on a `readium_enabled=true` entry, run:

```sql
SELECT id, title, catalog_id, config->>'readium_amount' AS amount
  FROM entries
 WHERE config->>'readium_enabled' = 'true'
   AND (config->>'readium_amount' IS NULL
        OR (config->>'readium_amount')::int < 1);
```

Fix any rows surfaced with a direct `UPDATE`. The form validator from IP-004 prevents new bad writes.

### User Passphrase Setup

A user **must** have their LCP passphrase configured before creating a license. Use the user update endpoint:

```
PUT /api/v1/users/{id}
```

```json
{
  "lcp_passphrase": "user-chosen-passphrase",
  "lcp_passphrase_hint": "Hint to remember the passphrase"
}
```

The API hashes the plain passphrase with SHA-256 (uppercase hex) and stores it on `user.lcp_passphrase_hash`. The plain passphrase is never persisted.

---

## Database Models

### EncryptedContent

```sql
CREATE TABLE encrypted_contents (
    id UUID PRIMARY KEY,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    acquisition_id UUID UNIQUE NOT NULL,  -- OneToOne
    status VARCHAR(20),  -- pending/encrypting/completed/failed/registered
    lcp_content_id VARCHAR(255) UNIQUE,
    encrypted_path VARCHAR(500),
    encrypted_url VARCHAR(500),
    encryption_algorithm VARCHAR(50),  -- always AES-256-CBC URI
    content_key_encrypted TEXT,        -- field exists; never populated
    encrypted_at TIMESTAMP,
    registered_at TIMESTAMP,
    error_message TEXT
);
```

### License

```sql
CREATE TABLE licenses (
    id UUID PRIMARY KEY,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    entry_id UUID NOT NULL,
    user_id UUID NOT NULL,
    encrypted_content_id UUID,  -- ForeignKey to EncryptedContent
    state VARCHAR(15),  -- ready/active/returned/expired/revoked/cancelled
    starts_at TIMESTAMP NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    lcp_license_id UUID UNIQUE,
    passphrase_hint VARCHAR(255),
    passphrase_hash VARCHAR(64),  -- SHA-256 uppercase hex
    device_count INTEGER,
    UNIQUE(entry_id, user_id, state)
);
```

---

## Security Considerations

### 1. Network Security
- ✅ LCP Servers are on internal network only
- ✅ Only EvilFlowers API is publicly accessible (HTTPS)
- ✅ Encrypted content can be served publicly (it's encrypted)

### 2. Authentication
- ✅ All API endpoints require authentication (Bearer/Basic)
- ✅ Users can only access their own licenses
- ✅ License Gateway verifies ownership before serving `.lcpl`

### 3. Passphrase Security
- ✅ Plain passphrase NEVER stored
- ✅ Only SHA-256 hash stored in database (uppercase hex, per LCP spec)
- ✅ Hash included in LCP license for reading apps to verify

### 4. Content Protection
- ✅ Files encrypted with AES-256-CBC
- ✅ Content key managed by LCP Server
- ✅ Each license uses the user's unique passphrase hash
- ✅ Device registration limits abuse

---

## Troubleshooting

### Content Not Encrypting

**Check**:
1. Is `readium_enabled=True` on the Entry?
2. Check EncryptedContent status: `EncryptedContent.objects.filter(acquisition=...)`
3. Check Celery worker logs for the `evilflowers_lcpencrypt_worker` queue
4. Verify LCP Server is accessible from the worker at `EVILFLOWERS_READIUM_LCPSV_URL`

### License Creation Fails

**Check**:
1. Does the user have `lcp_passphrase_hash` set? Check via `GET /api/v1/users/{id}` — look for `has_lcp_passphrase: true`
2. Is content encrypted? `encrypted_content.status == 'registered'`
3. Check availability: are concurrent limits exceeded?
4. Does user already have an active license?
5. Check LCP Server logs

### Reading App Can't Open License

**Check**:
1. Is license in a valid state (not revoked/expired/cancelled)?
2. Verify `.lcpl` file downloads correctly from `GET /readium/v1/licenses/{id}.lcpl`
3. Check `encrypted_url` in license points to accessible content (`GET /readium/v1/content/{lcp_content_id}`)
4. Verify passphrase hash matches what the user entered

---

## Deprecated and Dead Code

The following items exist in the codebase but are no longer part of the active execution path. They are retained for reference or backwards compatibility only.

| Item | Location | Notes |
|------|----------|-------|
| `readium_encrypt` management command | `apps/core/management/commands/readium_encrypt.py` | Legacy command replaced by `encrypt_readium_content`. Still passes `-notify` to the worker; the current service layer does not. |
| `EVILFLOWERS_READIUM_LCPENCRYPT_NOTIFY_URL` | `settings/base.py`, `.env.example`, `compose.yml` | Defined in settings and referenced in legacy command, but not read by `ContentEncryptionService`. No `-notify` flag is passed to workers by the current service. |
| `EncryptedContent.content_key_encrypted` | `apps/readium/models.py` | Field exists on the model and in the database but is never set by any code path. |
| `EncryptedContent.encryption_algorithm` | `apps/readium/models.py` | Always contains the default value `http://www.w3.org/2001/04/xmlenc#aes256-cbc`; never set explicitly by service code. |
| `LicenseService.get_license_status()` / `get_registered_devices()` | `apps/readium/services/license_service.py` | Implemented and delegating to `StatusServerClient`, but not exposed through any API view or URL route. |
| `StatusServerClient.check_overshared_licenses()` | `apps/readium/services/status_server_client.py` | Implemented but never called from any view, task, or management command. |
| `EncryptedContent.EncryptionStatus.ENCRYPTING` | `apps/readium/models.py` | Status value exists in the choices list but is never assigned anywhere in the codebase. |

---

## Migration Notes

When deploying this integration to existing instances:

1. **Run migrations**: Creates `EncryptedContent` table and updates `License` model
2. **Encrypt existing content**: For existing readium-enabled entries, manually trigger encryption via `ContentEncryptionService.encrypt_acquisition()` or by re-saving entries with `readium_enabled=True` (the signal handler will fire)
3. **Update existing licenses**: Link old licenses to new EncryptedContent records
4. **Update configuration**: Set all required environment variables
5. **Deploy LCP/LSD servers**: Ensure internal network connectivity

---

## Related Documentation

- [Readium LCP Specification](https://readium.org/lcp-specs/)
- [LCP Server Documentation](../readium/lcp-server-wiki/)
- [Client Integration Guide](./Readium-LCP-Client-Integration.md)