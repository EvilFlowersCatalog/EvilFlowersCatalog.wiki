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

---

## Overview

EvilFlowers Catalog implements **Standard LCP** (per-publication encryption):
- One encrypted file per publication
- Multiple user licenses reference the same encrypted content
- Each license has a unique user passphrase
- Efficient storage and bandwidth usage

### Key Features

✅ **Per-Publication Encryption**: Encrypt once, license many times
✅ **Service Layer Architecture**: Clean separation of concerns
✅ **Explicit License Creation**: No automatic behaviors
✅ **License Gateway Pattern**: Standard LCP integration
✅ **Webhook-Based Status Updates**: Async encryption workflow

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
- `mark_encryption_completed(lcp_content_id, encrypted_url)` - Webhook handler for success
- `mark_encryption_failed(lcp_content_id, error_message)` - Webhook handler for errors
- `mark_registered_with_lcp_server(encrypted_content)` - Marks content as registered
- `get_encrypted_content_url(encrypted_content)` - Generates public download URL
- `is_ready_for_licensing(acquisition)` - Checks if content is ready

#### LCPServerClient
Communicates with the LCP License Server (lcpsv).

**Key Methods**:
- `generate_license(license, user_passphrase, print_limit, copy_limit)` - Creates new license
- `fetch_fresh_license(license)` - Gets updated license (for License Gateway)
- `update_license_rights(license)` - Updates dates/limits for renewals/returns
- `hash_passphrase(passphrase)` - SHA-256 hash of passphrase

#### StatusServerClient
Communicates with the LCP Status Server (lsd).

**Key Methods**:
- `register_license(lcp_license)` - Registers license with Status Server
- `revoke_license(license, reason)` - Permanently revokes license
- `return_license(license)` - Returns license (ends immediately)
- `renew_license(license, new_end_date)` - Extends license validity
- `cancel_license(license, reason)` - User-initiated cancellation
- `get_license_status(license)` - Query current status
- `get_registered_devices(license)` - List registered devices
- `check_overshared_licenses(device_threshold)` - Detect abuse

#### LicenseService
Manages the complete license lifecycle.

**Key Methods**:
- `get_entry_availability(entry, start_date, end_date)` - Calendar-based availability
- `can_user_borrow(entry, user, start_date, end_date)` - Pre-creation validation
- `create_license(entry, user, user_passphrase, ...)` - **Main entry point** for license creation
- `fetch_fresh_license(license)` - Used by License Gateway
- `renew_license(license, new_duration_days)` - Extend license
- `return_license(license)` - End license immediately
- `revoke_license(license, reason)` - Permanent revocation
- `cancel_license(license, reason)` - User cancellation

### 2. Models

#### EncryptedContent
Tracks encryption status per publication (one per Acquisition).

**Fields**:
- `acquisition` (OneToOneField) - Link to Acquisition
- `status` (CharField) - pending/encrypting/completed/failed/registered
- `lcp_content_id` (CharField) - Unique UUID for this encrypted content
- `encrypted_path` (CharField) - Path to encrypted file
- `encrypted_url` (URLField) - Public download URL
- `encryption_algorithm` (CharField) - Default: AES-256-CBC
- `encrypted_at`, `registered_at` (DateTimeField) - Timestamps
- `error_message` (TextField) - Error details if failed

#### License
Represents a user license for an entry.

**Fields**:
- `entry` (ForeignKey) - Entry being licensed
- `user` (ForeignKey) - User owning the license
- `encrypted_content` (ForeignKey) - Link to encrypted content (shared)
- `state` (CharField) - ready/active/returned/expired/revoked/cancelled
- `starts_at`, `expires_at` (DateTimeField) - License validity period
- `lcp_license_id` (UUIDField) - LCP Server license ID
- `passphrase_hint` (CharField) - User's passphrase hint
- `passphrase_hash` (CharField) - SHA-256 hash of passphrase
- `device_count` (PositiveIntegerField) - Number of registered devices

---

## Workflows

### Workflow 1: Content Encryption (One-Time Per Publication)

```mermaid
sequenceDiagram
    participant Admin
    participant Django
    participant CES as ContentEncryptionService
    participant Worker as lcpencrypt Worker
    participant LCP as LCP License Server
    participant Webhook as EncryptionWebhook

    Admin->>Django: Upload Entry + Acquisition
    Django->>CES: encrypt_acquisition(acquisition)
    CES->>Django: Create EncryptedContent (status=PENDING)
    CES->>Worker: Queue lcpencrypt task
    Note over CES,Worker: Pass lcp_content_id, input_file, output_path

    Worker->>Worker: Encrypt file with AES-256
    Worker->>LCP: Call Store Method (register encrypted content)
    LCP-->>Worker: OK (content registered)
    Worker->>Webhook: POST /hooks/encryption
    Note over Worker,Webhook: {contentid: lcp_content_id, status: "success"}

    Webhook->>CES: mark_encryption_completed()
    CES->>Django: Update EncryptedContent (status=COMPLETED)
    Webhook->>CES: mark_registered_with_lcp_server()
    CES->>Django: Update EncryptedContent (status=REGISTERED)
    Webhook-->>Worker: 200 OK
```

**Steps**:
1. Admin uploads Entry with `readium_enabled=True`
2. Acquisition is created (EPUB/PDF file)
3. ContentEncryptionService creates EncryptedContent record (status=PENDING)
4. lcpencrypt worker is queued with:
   - `contentid`: lcp_content_id (UUID)
   - `input_file`: Original file path
   - `filename`: Output path for encrypted file
   - `lcpsv`: LCP Server URL (internal)
   - `notify`: Webhook URL
5. Worker encrypts file and calls LCP Server Store Method
6. Worker POSTs to webhook with status
7. Webhook updates EncryptedContent (status=COMPLETED → REGISTERED)

### Workflow 2: License Creation

```mermaid
sequenceDiagram
    participant User
    participant API as License API
    participant LS as LicenseService
    participant LCP as LCPServerClient
    participant LSD as StatusServerClient
    participant LCPSV as LCP Server
    participant LSDSV as Status Server

    User->>API: POST /licenses
    Note over User,API: {entry_id, user_passphrase, passphrase_hint, duration_days}

    API->>LS: create_license()
    LS->>LS: Validate availability
    LS->>LS: Check encrypted_content.status == REGISTERED
    LS->>API: Create License record

    LS->>LCP: generate_license(license, user_passphrase)
    LCP->>LCP: Hash passphrase (SHA-256)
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
     "user_passphrase": "mysecret",
     "passphrase_hint": "My library password",
     "duration_days": 14
   }
   ```
2. LicenseService validates:
   - Concurrent license limits not exceeded
   - User doesn't already have active license
   - Content is encrypted and registered
3. License record created (state=READY)
4. LCPServerClient.generate_license():
   - Hashes passphrase with SHA-256
   - Calls LCP Server: `POST /contents/{lcp_content_id}/license`
   - Receives complete LCP license with lcp_license_id
5. StatusServerClient.register_license():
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

    App->>GW: GET /licenses/{id}.lcpl
    Note over App,GW: With authentication (Bearer token or Basic auth)

    GW->>GW: Authenticate user
    GW->>GW: Check permissions (user owns license)
    GW->>LS: fetch_fresh_license(license)

    LS->>LS: Validate license state (not revoked/expired)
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
2. License Gateway (LicenseDownloadView):
   - Authenticates user (Bearer/Basic auth)
   - Verifies user owns the license
   - Validates license state (not revoked/expired)
3. Calls LicenseService.fetch_fresh_license()
4. LCPServerClient fetches fresh license from LCP Server
5. Returns .lcpl file with Content-Type header
6. Reading app:
   - Imports .lcpl file
   - Prompts user for passphrase
   - Hashes passphrase and verifies
   - Downloads encrypted content from `encrypted_url`
   - Decrypts with passphrase

### Workflow 4: License State Changes

**Return License**:
```
User/App → PUT /licenses/{id} {"state": "returned"}
  → LicenseService.return_license()
  → StatusServerClient.return_license()
  → Updates expires_at = now()
  → LCPServerClient.update_license_rights()
  → License state = RETURNED
```

**Renew License**:
```
User/Admin → PUT /licenses/{id} {"state": "renewed", "duration_days": 14}
  → LicenseService.renew_license(new_duration_days=14)
  → StatusServerClient.renew_license()
  → Updates expires_at = now() + 14 days
  → LCPServerClient.update_license_rights()
  → License remains ACTIVE
```

**Revoke License**:
```
Admin → PUT /licenses/{id} {"state": "revoked", "reason": "..."}
  → LicenseService.revoke_license(reason)
  → StatusServerClient.revoke_license()
  → PATCH /licenses/{lcp_license_id}/status {"status": "revoked"}
  → License state = REVOKED (permanent)
```

---

## API Endpoints

All endpoints are under `/readium/v1/` prefix.

### POST /licenses
Create a new license for a user.

**Request**:
```json
{
  "entry_id": "uuid",
  "user_passphrase": "mysecret",
  "passphrase_hint": "My library password",
  "duration_days": 14,
  "start_date": "2025-01-01T00:00:00Z"  // optional
}
```

**Response** (201 Created):
```json
{
  "id": "uuid",
  "entry": "uuid",
  "user": "uuid",
  "state": "ready",
  "starts_at": "2025-01-01T00:00:00Z",
  "expires_at": "2025-01-15T00:00:00Z",
  "lcp_license_id": "uuid",
  "passphrase_hint": "My library password"
}
```

### GET /licenses
List all licenses (filtered by user).

**Response**:
```json
{
  "results": [
    {
      "id": "uuid",
      "entry": "uuid",
      "state": "active",
      "starts_at": "2025-01-01T00:00:00Z",
      "expires_at": "2025-01-15T00:00:00Z"
    }
  ]
}
```

### GET /licenses/{id}
Get license details.

### GET /licenses/{id}.lcpl
**License Gateway**: Download .lcpl file for reading apps.

**Response**:
- Content-Type: `application/vnd.readium.lcp.license.v1.0+json`
- Content-Disposition: `attachment; filename="BookTitle.lcpl"`
- Body: Complete LCP license JSON

### PUT /licenses/{id}
Update license state (renew/return/revoke).

**Request**:
```json
{
  "state": "returned"  // or "renewed", "revoked", "cancelled"
}
```

### GET /entries/{id}/availability
Get availability calendar for an entry.

**Query Parameters**:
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
Webhook for lcpencrypt worker notifications (internal).

**Request**:
```json
{
  "contentid": "lcp_content_id",
  "status": "success",  // or "error"
  "url": "https://example.com/content/...",  // optional
  "error": "error message"  // if status=error
}
```

---

## Configuration

### Django Settings

```python
# LCP Server (Internal - NOT web-accessible)
EVILFLOWERS_READIUM_LCPSV_URL = 'http://lcp-server:8989'

# LSD Status Server (Internal - NOT web-accessible)
EVILFLOWERS_READIUM_LSDSV_URL = 'http://lsd-server:8990'

# Public API URL (HTTPS)
EVILFLOWERS_BASE_URL = 'https://yourdomain.com'

# Encrypted content base URL (for URLs in licenses)
EVILFLOWERS_READIUM_CONTENT_URL = 'https://yourdomain.com/readium/content'

# Webhook URL (called by lcpencrypt worker)
EVILFLOWERS_READIUM_LCPENCRYPT_NOTIFY_URL = 'https://yourdomain.com/readium/v1/hooks/encryption'
```

### LCP Server Configuration

**`config.yaml`**:
```yaml
lcp:
  public_base_url: "https://yourdomain.com"
  # Internal bind address
  host: "0.0.0.0"
  port: 8989
```

### LSD Status Server Configuration

**`config.yaml`**:
```yaml
lsd:
  public_base_url: "https://yourdomain.com"
  # License link that reading apps will call (License Gateway)
  license_link_url: "https://yourdomain.com/readium/v1/licenses/{license_id}.lcpl"
  # Internal bind address
  host: "0.0.0.0"
  port: 8990
```

### Entry Configuration

To enable Readium LCP for an entry:

```python
entry.config = {
    "readium_enabled": True,
    "readium_amount": 5  # Max concurrent licenses
}
```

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
    encryption_algorithm VARCHAR(50),
    content_key_encrypted TEXT,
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
    starts_at TIMESTAMP,
    expires_at TIMESTAMP,
    lcp_license_id UUID UNIQUE,
    passphrase_hint VARCHAR(255),
    passphrase_hash VARCHAR(64),  -- SHA-256 hex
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
- ✅ License Gateway verifies ownership before serving .lcpl

### 3. Passphrase Security
- ✅ Plain passphrase NEVER stored
- ✅ Only SHA-256 hash stored in database
- ✅ Hash included in LCP license for reading apps to verify

### 4. Content Protection
- ✅ Files encrypted with AES-256-CBC
- ✅ Content key encrypted by LCP Server
- ✅ Each license has unique passphrase
- ✅ Device registration limits abuse

---

## Troubleshooting

### Content Not Encrypting

**Check**:
1. Is `readium_enabled=True` on the Entry?
2. Check EncryptedContent status: `EncryptedContent.objects.filter(acquisition=...)`
3. Check lcpencrypt worker logs
4. Verify LCP Server is accessible from worker

### License Creation Fails

**Check**:
1. Is content encrypted? `encrypted_content.status == 'registered'`
2. Check availability: Are concurrent limits exceeded?
3. Does user already have active license?
4. Check LCP Server logs

### Reading App Can't Open License

**Check**:
1. Is license in correct state (not revoked/expired)?
2. Verify .lcpl file downloads correctly
3. Check `encrypted_url` in license points to accessible content
4. Verify passphrase hash matches what user entered

---

## Migration Notes

When deploying this integration to existing instances:

1. **Run migrations**: Creates EncryptedContent and updates License model
2. **Encrypt existing content**: For existing readium-enabled entries, manually trigger encryption
3. **Update existing licenses**: Link old licenses to new EncryptedContent records
4. **Update configuration**: Set all required environment variables
5. **Deploy LCP/LSD servers**: Ensure internal network connectivity

---

## Related Documentation

- [Readium LCP Specification](https://readium.org/lcp-specs/)
- [LCP Server Documentation](../readium/lcp-server-wiki/)
- [Client Integration Guide](./Readium-LCP-Client-Integration.md)