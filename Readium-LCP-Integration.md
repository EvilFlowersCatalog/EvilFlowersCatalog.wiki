# Readium LCP Integration Guide

This document describes the complete Readium LCP (Licensed Content Protection) integration in EvilFlowers Catalog.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Components](#components)
- [Workflows](#workflows)
- [Reservation Queue](#reservation-queue)
- [Renewal Policy](#renewal-policy)
- [Notifications](#notifications)
- [Background Tasks](#background-tasks)
- [API Endpoints](#api-endpoints)
- [Configuration](#configuration)
- [Database Models](#database-models)
- [Management Commands](#management-commands)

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

Reads from the Status Server (status document, registered device list, oversharing scans) are not implemented on the client. The dashboards and oversharing tool work off the local `License` rows (which the LSD proxy keeps in sync via `device_count`) — see [Management Commands](#management-commands).

#### LicenseService

Manages the complete license lifecycle.

**Key Methods**:
- `get_entry_availability(entry, start_date, end_date)` - Calendar-based availability (also reports `active_count`, `over_saturated`, `queue_length`)
- `can_user_borrow(entry, user, start_date, end_date)` - Pre-creation validation
- `create_license(entry, user, start_date, duration_days, ...)` - **Main entry point** for license creation; the user must have `lcp_passphrase_hash` set on their profile (or pass an explicit `user_passphrase` / `passphrase_hash` — used by the certification-bundle command)
- `fetch_fresh_license(license)` - Used by License Gateway
- `renew_license(license, new_duration_days)` - Extend license
- `return_license(license)` - End license immediately
- `revoke_license(license, reason)` - Permanent revocation
- `cancel_license(license, reason)` - User cancellation

Every terminal-state transition (`return_license` / `revoke_license` / `cancel_license`) calls `ReservationService.promote_next(entry)` to flip the head of the reservation queue from `queued` to `available`.

#### ReservationService

Manages the per-entry reservation queue (see [Reservation Queue](#reservation-queue)).

**Key Methods**:
- `enqueue(entry, user)` - Place user at the tail of the queue
- `cancel(reservation)` - User-cancel a `queued`/`available` reservation; trailing positions reflow
- `claim(reservation)` - Convert an `available` reservation into a real License (delegates to `LicenseService.create_license`)
- `promote_next(entry)` - Internal: flip the head reservation to `available` when a slot frees
- `expire_unclaimed()` - Internal: sweep `available` reservations past their `claim_deadline` and promote the next user (called by the Celery beat job)

#### Renewal policy (`renew_policy.evaluate_renew`)

A pure decision function consulted by the `LicenseRenewalsView` (the `renew_custom_url` callback target). See [Renewal Policy](#renewal-policy).

### 2. Models

#### EncryptedContent

Tracks encryption status per publication (one per Acquisition).

**Fields**:
- `acquisition` (OneToOneField) - Link to Acquisition
- `status` (CharField) - `pending` / `completed` / `failed` / `registered`
- `lcp_content_id` (CharField) - Unique UUID for this encrypted content
- `encrypted_path` (CharField) - Path to encrypted file
- `encrypted_url` (URLField) - Public download URL (set optimistically at queue time)
- `encryption_algorithm` (CharField) - Always `http://www.w3.org/2001/04/xmlenc#aes256-cbc` (LCP spec value, recorded as metadata)
- `encrypted_at`, `registered_at` (DateTimeField) - Timestamps
- `error_message` (TextField) - Error details if failed

**Status transitions**: See [Workflow 1](#workflow-1-content-encryption-one-time-per-publication).

#### License

Represents a user license for an entry.

**Fields**:
- `entry` (ForeignKey) - Entry being licensed
- `user` (ForeignKey) - User owning the license
- `encrypted_content` (ForeignKey) - Link to encrypted content (shared across users)
- `state` (CharField) - `ready` / `active` / `returned` / `expired` / `revoked` / `cancelled`
- `starts_at`, `expires_at` (DateTimeField) - License validity period
- `lcp_license_id` (UUIDField) - LCP Server license ID
- `passphrase_hint` (CharField) - User's passphrase hint
- `passphrase_hash` (CharField) - SHA-256 hash of passphrase (uppercase hex)
- `device_count` (PositiveIntegerField) - Mirrors the LSD-tracked device count; bumped from `DeviceRegistrationProxyView` and queryable via `?device_count__gte=N` for oversharing scans (IP-003 Phase 2)

#### Reservation

A user's place in the queue for a fully-borrowed LCP-enabled entry (IP-003 Phase 3).

**Fields**:
- `entry` (ForeignKey) - Entry being queued for
- `user` (ForeignKey) - User holding the spot in line
- `position` (PositiveIntegerField) - 1-based queue position while `queued`; left untouched once promoted
- `status` (CharField) - `queued` / `available` / `claimed` / `expired` / `cancelled`
- `requested_at`, `available_at`, `claim_deadline` (DateTimeField)
- `claimed_license` (ForeignKey → License, nullable) - Set when the user successfully claims

A partial unique constraint enforces "one non-terminal reservation per (entry, user)". See [Reservation Queue](#reservation-queue) for the state machine.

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
      → ReservationService.promote_next(entry)  -- promotes head of queue, if any
```

`return_license`, `revoke_license`, and `cancel_license` all call `promote_next` at the end so the freed slot is offered to the next reservation atomically.

---

## Reservation Queue

When an LCP-enabled entry is fully borrowed, users can place themselves in the queue via `POST /readium/v1/reservations`. The queue is a first-class declarative resource — clients only PATCH `cancelled` or `claimed`; the server drives promotions and expiries.

### State machine

```
       POST /reservations
              │
              ▼
        ┌──────────┐    promote_next     ┌────────────┐
        │  queued  │ ───────────────────▶│  available │
        └──────────┘                     └────────────┘
              │                          │      │
              │ PATCH cancelled          │      │ PATCH claimed
              ▼                          │      ▼
        ┌──────────┐                     │ ┌───────────┐
        │ cancelled│                     │ │  claimed  │ (sets claimed_license)
        └──────────┘                     │ └───────────┘
                                         │ claim_deadline passes
                                         ▼
                                  ┌────────────┐
                                  │  expired   │
                                  └────────────┘
```

- **Enqueue** (`POST /reservations`): rejected if the user already has an active license or a non-terminal reservation on the entry, or if they're over `EVILFLOWERS_READIUM_MAX_RESERVATIONS_PER_USER`. A `SELECT FOR UPDATE` on the queued rows is used to compute the tail position atomically.
- **Promotion** (`queued → available`): fired implicitly when a license enters a terminal state (return / revoke / cancel) and a slot frees. Uses `SELECT FOR UPDATE SKIP LOCKED` on the head row so only one worker promotes at a time. Trailing positions reflow.
- **Claim** (`PATCH {"status": "claimed"}`): converts an `available` reservation into a real License by delegating to `LicenseService.create_license`. Returns the new License with a `Location: /readium/v1/licenses/{id}` header.
- **Expiry**: the Celery beat job `sweep_unclaimed_reservations` runs every minute, marks any `available` reservation past `claim_deadline` as `expired`, then promotes the next head.

There are no client-callable endpoints for `promote` or `expire` — those transitions are server-side only.

---

## Renewal Policy

The Status Server's `renew_custom_url` template points at `POST /readium/v1/licenses/{id}/renewals`. The endpoint consults `apps.readium.services.renew_policy.evaluate_renew` and returns either:

- **200 OK** + LSD-style document on allow, *then* delegates to `LicenseService.renew_license` so the LCP Server and Status Server are updated.
- **403 Forbidden** with RFC 7807 problem-details on deny.

`evaluate_renew` denies when:

1. The license is in a terminal state (`revoked` / `cancelled` / `expired`).
2. There is a non-terminal reservation on the entry — other users are waiting.
3. The license was created within `EVILFLOWERS_READIUM_RENEW_EMBARGO_DAYS` (post-acquisition embargo).
4. The requested new end exceeds `EVILFLOWERS_READIUM_MAX_RENEW_DAYS` from now (or the requested end is in the past).

If `requested_end` is omitted, the policy uses `now + EVILFLOWERS_READIUM_MAX_RENEW_DAYS`.

---

## Notifications

`apps/readium/signals.py` wires `pre_save`/`post_save` on License, Reservation, and User into the IP-002 NotificationService. All dispatches go via `apps.notifications.tasks.send_notification.delay(...)`. The `EVILFLOWERS_NOTIFICATIONS_ENABLED` switch gates the entire path.

| Trigger | Notification type |
|---------|-------------------|
| License `state` → `returned` | `license_returned` |
| License `state` → `revoked` | `license_revoked` |
| Reservation created (`queued`) | `reservation_placed` (includes `position`, `claim_window_hours`) |
| Reservation → `available` | `reservation_available` (includes `claim_deadline`, `claim_url`) |
| Reservation → `expired` | `reservation_expired` |
| User `lcp_passphrase_hash` rotated | `passphrase_changed` (suppressed on clear) |
| Daily 06:00 UTC sweep — license expiring within N days | `license_expiring_soon` (NotificationLog dedup per day) |

---

## Background Tasks

`apps/readium/tasks.py` registers two Celery tasks:

- `sweep_unclaimed_reservations` — every minute (beat). Expires `available` reservations past `claim_deadline` and promotes the next user.
- `notify_expiring_licenses` — daily 06:00 UTC. Sends `license_expiring_soon` for any active license expiring within `EVILFLOWERS_READIUM_EXPIRY_REMINDER_DAYS`. Dedup'd against `NotificationLog` so each (license, day) is reminded at most once.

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
| `device_count__gte` | int | Licenses with at least this many registered devices (oversharing discovery — IP-003 Phase 2) |
| `device_count__lte` | int | Upper bound on device count |

Non-superusers see their own licenses *and* licenses on entries in catalogs they have `UserCatalog.Mode.MANAGE` on. Superusers see everything.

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

Update license state and optionally duration. Allowed for the license owner, catalog managers of the entry's catalog (`UserCatalog.Mode.MANAGE`), and superusers (`check_license_state_manage` permission, IP-004 Phase 4).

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

### POST /licenses/{id}/renewals

Renewal sub-resource — the target of the LCP Status Server's `renew_custom_url` template (IP-003 Phase 3e). See [Renewal Policy](#renewal-policy) for the deny rules.

**Request body**:
```json
{ "requested_end": "2026-06-01T00:00:00Z" }
```

`requested_end` is optional; when omitted the policy uses `now + EVILFLOWERS_READIUM_MAX_RENEW_DAYS`.

**Responses**:
- `200 OK` with `Content-Type: application/vnd.readium.license.status.v1.0+json` and a small status document `{license_id, expires_at}`. The license's `expires_at` and the upstream LCP Server rights are already updated.
- `403 Forbidden` with `Content-Type: application/problem+json` and `detail` carrying the policy reason.

### LSD Proxy

All reading-app interactions with the Status Server go through these proxy endpoints — the upstream LSD is never exposed directly. Link URLs in responses are rewritten to point back through the proxy.

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/licenses/{id}/status` | GET | License Status Document |
| `/licenses/{id}/register` | POST | Device registration (bumps local `device_count`; flips `state` `ready → active`) |
| `/licenses/{id}/return` | PUT | Loan return (delegates to `StatusServerClient.return_license`) |
| `/licenses/{id}/renew` | PUT | Loan renewal (passes through `id`, `name`, `end` query params) |

All four respond with `Content-Type: application/vnd.readium.license.status.v1.0+json`. Upstream failures return `502 Bad Gateway` with a problem-details body.

### Reservations

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/reservations` | GET | List the caller's reservations (catalog managers see reservations on entries in catalogs they MANAGE, with full row-level data) |
| `/reservations` | POST | Place a reservation. Body: `{"entry_id": "<uuid>"}`. `409 Conflict` on duplicate/active-license/cap. |
| `/reservations/{id}` | GET | Read a reservation (owner or superuser) |
| `/reservations/{id}` | PATCH | Mutate status. Body: `{"status": "cancelled"}` or `{"status": "claimed"}` — `claimed` returns a new `License` with `Location: /readium/v1/licenses/{id}` and HTTP 201. |

Filters on the list endpoint: `entry_id`, `user_id`, `status` (comma-separated for OR).

### GET /entries/{id}/availability

Get availability calendar for an entry.

**Query parameters**:
- `start_date`: Start of date range (ISO 8601 date)
- `end_date`: End of date range (ISO 8601 date)

**Response**:
```json
{
  "available": true,
  "max_concurrent": 5,
  "active_count": 4,
  "over_saturated": false,
  "queue_length": 2,
  "calendar": [
    {
      "date": "2026-01-01",
      "available_slots": 3,
      "total_slots": 5,
      "active_count": 2,
      "over_saturated": false,
      "is_available": true
    }
  ],
  "encryption": {
    "status": "registered",
    "ready_for_licensing": true,
    "encrypted_at": "2025-12-01T10:00:00Z",
    "error_message": null
  }
}
```

### Entry Encryption

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/entries/{id}/encryption` | GET | Encryption status for the entry's PDF/EPUB acquisition |
| `/entries/{id}/encryption` | POST | Trigger encryption. Body: `{"force": true}` to re-encrypt. Requires `core.change_entry`. |

### Publication Manifest

`GET /readium/v1/publications/{entry_id}/manifest.json` — returns the RWPM manifest used by LCP-aware reading apps. Content-Type: `application/webpub+json`.

### Passphrase Hint

`GET /readium/v1/hint` — HTML page that LCP licenses link to via the `hint` rel. Tells the user where to recover their passphrase.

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

lcpencrypt sends no `traceparent`, so this request starts its own trace. The handler sets `lcp.content_id` on its span, so `{span.lcp.content_id="<id>"}` in Tempo finds it together with the dispatch trace.

### POST /hooks/encryption/result

Result report from the lcpencrypt worker, one per task, for **every** outcome ([#99](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/issues/99)). The worker sends it only when the task was dispatched with a `report` URL, i.e. when `EVILFLOWERS_READIUM_LCPENCRYPT_REPORT_URL` is set. Basic credentials in that URL are required, as for the notify URL.

```json
{
  "contentid": "78fb2c60-…",
  "task_id": "ec689b37-…",
  "trace_id": "6d98d2e07ce0e553407a00057aad4b39",
  "success": false,
  "error": "Encryption failed: … exited with return code 1: …",
  "report": {"cover": "rendered", "pages": 237, "toc_entries": 136, "warnings": []}
}
```

- `success: false` marks the job `failed` with `error`. This includes a package lcpencrypt withdrew from the License Server after a failed notify, even when the notify hook had already marked it `registered`.
- `success: true` stores `report` and leaves the status to the notify hook; the two may arrive in either order.
- A report whose `task_id` is not the job's current one (the job was re-queued since) is answered `200 {"status": "ignored"}`.
- Responses: 400 malformed, 401 credentials, 404 unknown `contentid` (all final for the worker); 5xx is retried.

The request carries the worker's `traceparent`, so it joins the dispatch trace (`apply_async` → worker `lcpencrypt` → this request).

Every dispatch (`_queue_encryption_task`) mints the Celery task id itself and stores it on `EncryptedContent` with the current `trace_id`, an `attempts` counter and `last_dispatched_at`. `list_encryption_jobs` returns them, the last `report`, and `stale: true` for a `pending` job without a report dispatched more than `EVILFLOWERS_READIUM_ENCRYPTION_STALE_MINUTES` (default 15) ago.

### Encrypted Content Download

`GET /readium/v1/content/{lcp_content_id}` (and `…/{lcp_content_id}.lcpdf`) — public download of the encrypted publication. Safe to expose because the bytes are encrypted; the LCP license is what gates decryption.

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

# Callback lcpencrypt POSTs to after a successful encryption (`-notify`)
EVILFLOWERS_READIUM_LCPENCRYPT_NOTIFY_URL = 'http://user:pass@catalog:8000/readium/v1/hooks/encryption'

# Where the worker reports every task's outcome (#99); unset = no reports,
# and a job that fails in the worker stays pending
EVILFLOWERS_READIUM_LCPENCRYPT_REPORT_URL = 'http://user:pass@catalog:8000/readium/v1/hooks/encryption/result'

# list_encryption_jobs flags a pending job without a report as `stale` after this
EVILFLOWERS_READIUM_ENCRYPTION_STALE_MINUTES = 15

# Local directory for encrypted content storage
# Default: {BASE_DIR}/data/evilflowers/readium
EVILFLOWERS_READIUM_DATADIR = '/mnt/readium'

# Provider URL embedded in LCP licenses (optional)
# Default: falls back to EVILFLOWERS_READIUM_BASE_URL
EVILFLOWERS_READIUM_PROVIDER_URL = 'https://yourdomain.com'

# Default loan duration when callers don't specify one
EVILFLOWERS_READIUM_DEFAULT_BORROW_DURATION_DAYS = 14

# IP-003: renewal policy (see Renewal Policy section)
EVILFLOWERS_READIUM_MAX_RENEW_DAYS = 14
EVILFLOWERS_READIUM_RENEW_EMBARGO_DAYS = 30

# IP-003: oversharing detection — threshold for `check_overshared_licenses`
EVILFLOWERS_READIUM_OVERSHARE_THRESHOLD = 5

# IP-003: reservation queue (see Reservation Queue section)
EVILFLOWERS_READIUM_RESERVATION_CLAIM_HOURS = 48
EVILFLOWERS_READIUM_MAX_RESERVATIONS_PER_USER = 5

# IP-003: lifecycle notifications — daily expiring-soon reminder window
EVILFLOWERS_READIUM_EXPIRY_REMINDER_DAYS = 3
```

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
    status VARCHAR(20),                   -- pending/completed/failed/registered
    lcp_content_id VARCHAR(255) UNIQUE,
    encrypted_path VARCHAR(500),
    encrypted_url VARCHAR(500),
    encryption_algorithm VARCHAR(50),     -- always AES-256-CBC URI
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
    encrypted_content_id UUID,            -- ForeignKey to EncryptedContent
    state VARCHAR(15),                    -- ready/active/returned/expired/revoked/cancelled
    starts_at TIMESTAMP NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    lcp_license_id UUID UNIQUE,
    passphrase_hint VARCHAR(255),
    passphrase_hash VARCHAR(64),          -- SHA-256 uppercase hex
    device_count INTEGER,
    UNIQUE(entry_id, user_id, state)
);
```

### Reservation

```sql
CREATE TABLE reservations (
    id UUID PRIMARY KEY,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    entry_id UUID NOT NULL,
    user_id UUID NOT NULL,
    position INTEGER NOT NULL,
    status VARCHAR(16),                   -- queued/available/claimed/expired/cancelled
    requested_at TIMESTAMP NOT NULL,
    available_at TIMESTAMP,
    claim_deadline TIMESTAMP,
    claimed_license_id UUID                -- nullable FK → licenses.id
);

-- Partial unique index — one non-terminal reservation per (entry, user)
CREATE UNIQUE INDEX uniq_active_reservation_per_user_entry
    ON reservations (entry_id, user_id)
    WHERE status IN ('queued', 'available');

CREATE INDEX reservations_entry_status_position_idx
    ON reservations (entry_id, status, position);
CREATE INDEX reservations_status_claim_deadline_idx
    ON reservations (status, claim_deadline);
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

## Management Commands

| Command | Purpose |
|---------|---------|
| `encrypt_readium_content [--catalog UUID] [--entry UUID] [--dry-run] [--force]` | Backfill `EncryptedContent` for readium-enabled entries that don't have one yet. Re-encryption uses `--force`. |
| `check_overshared_licenses [--threshold N] [--revoke [--no-dry-run]]` | List licenses whose `device_count >= threshold` (default: `EVILFLOWERS_READIUM_OVERSHARE_THRESHOLD`). Operator workflow: review, then re-run with `--revoke --no-dry-run` to issue Status-Server revocations. Goes through `LicenseService.revoke_license`, so the queue gets promoted automatically. |
| `generate_lcp_certification_bundle --entry UUID --output-dir PATH [--passphrase ...] [--test-user ...]` | Produce the five EDRLab certification artifacts (`buy_ready.lcpl`, `buy_cancelled.lcpl`, `buy_revoked.lcpl`, `loan_ready.lcpl`, `loan_expired.lcpl`) plus a README. Drives every state transition through the real service layer (no DB shortcuts). |
| `check_production_mode` | Post-EDRLab-patch smoke test — verifies the `/etc/evilflowers/lcp-secrets` directory exists with mode `0500`, that `cert.pem` / `key.pem` are mode `0400`, and that the LCP Server reports a v2.x profile. |

---

## Migration Notes

When deploying this integration to existing instances:

1. **Run migrations**: Brings `EncryptedContent`, `License`, and `Reservation` schemas up to date.
2. **Encrypt existing content**: For existing readium-enabled entries, run `python manage.py encrypt_readium_content` (use `--dry-run` first). Re-saving an entry with `readium_enabled=True` also fires the signal handler.
3. **Update configuration**: Set the required environment variables — see [Configuration](#configuration).
4. **Deploy LCP/LSD servers**: Ensure internal network connectivity from the Django container and the lcpencrypt worker.
5. **Enable Celery beat schedules**: `sweep_unclaimed_reservations` (every minute) and `notify_expiring_licenses` (daily 06:00 UTC) must be registered for the queue + reminder flows to work.

---

## Related Documentation

- [Readium LCP Specification](https://readium.org/lcp-specs/)
- [LCP Server Documentation](../readium/lcp-server-wiki/)
- [Client Integration Guide](./Readium-LCP-Client-Integration.md)