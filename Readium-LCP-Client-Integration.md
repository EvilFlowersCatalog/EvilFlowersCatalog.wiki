# Readium LCP — Frontend Integration Guide

This document is the canonical guide for frontend engineers building against EvilFlowersCatalog's Readium LCP surface. It covers what to render, which endpoints to call, and how to handle the queue.

> **Looking for server/operator docs?** See [Readium-LCP-Integration.md](Readium-LCP-Integration.md) (architecture, server config, encryption pipeline) and [Readium-LCP-Deployment.md](Readium-LCP-Deployment.md) (production deployment).

---

## Mental Model

EvilFlowersCatalog is a **library** that lends DRM-protected publications. Three concepts to keep straight:

- **Entry** — a publication (book/article). When `readium_enabled` is `true`, the entry supports lending. `readium_amount` is the number of *concurrent active loans* the entry permits (5 means up to 5 users can hold the book at once).
- **License** — a single user's loan on a single entry. Has a start time, an expiry, and a state. The user downloads a `.lcpl` file and opens it in an LCP-compliant reader (Thorium, Adobe Digital Editions, etc.). EvilFlowersCatalog does **not** render the book itself.
- **Reservation** — a place in line. When all of an entry's licenses are in use, a user can reserve a slot. When a loan ends, the head of the queue is promoted to *available* and gets a deadline to claim. If they claim, the reservation becomes a license. If they miss the deadline, they expire and the next user in line is promoted.

A user has at most one active license **and** at most one non-terminal reservation per entry. They can never queue for something they already hold.

---

## Authentication

All endpoints require a bearer JWT. Acquire one via:

```http
POST /api/v1/auth/token
Content-Type: application/json

{ "username": "user@example.com", "password": "secret" }
```

Response:

```json
{
  "access": "eyJhbGc...",
  "refresh": "eyJhbGc..."
}
```

Pass on every subsequent request:

```http
Authorization: Bearer eyJhbGc...
```

A passphrase is also required *per user* before they can borrow — see [Passphrase setup](#passphrase-setup).

---

## What Frontend Renders Per Entry

Every entry returned by `GET /api/v1/entries`, `GET /api/v1/catalogs/{id}/entries/{id}`, and friends carries an LCP block computed per-request for the calling user. The relevant fields:

| Field | Type | Meaning |
|---|---|---|
| `lcp_state` | enum | Headline state — see below |
| `total_slots` | int | The entry's `readium_amount` (configured cap) |
| `active_count` | int | How many licenses are currently in use |
| `available_slots` | int | `max(0, total - active)` — clamped to zero |
| `over_saturated` | bool | `true` if `active_count > total_slots` (legacy data — see [over-saturation](#legacy-over-saturation)) |
| `next_available_at` | ISO 8601 or null | Earliest expiry among active licenses (when full) |
| `user_active_license_id` | UUID or null | Set if the calling user already holds a license on this entry |
| `queue_length` | int | Reservations in `queued` or `available` status |
| `user_reservation_id` | UUID or null | Set if the calling user is in the queue |
| `user_position` | int or null | 1-based position when the user is `queued` (null when `available`) |

### `lcp_state` values

```mermaid
stateDiagram-v2
    [*] --> not_lcp
    [*] --> available_now
    [*] --> active_loan_for_user
    [*] --> fully_borrowed
    [*] --> available_in_days

    not_lcp: not_lcp\n(LCP not enabled on this entry)
    available_now: available_now\n(slot free, user can borrow)
    active_loan_for_user: active_loan_for_user\n(user already holds a license)
    fully_borrowed: fully_borrowed\n(all slots taken, no expiry data)
    available_in_days: available_in_days\n(all slots taken, but next_available_at is known)
```

| State | UI prompt |
|---|---|
| `not_lcp` | Show normal acquisition link (no borrow flow) |
| `available_now` | "Borrow" button → `POST /readium/v1/licenses` |
| `active_loan_for_user` | "Continue reading" / "Return loan" / "Renew" — link to `user_active_license_id` |
| `fully_borrowed` | "Reserve" button → `POST /readium/v1/reservations`. Show `queue_length` |
| `available_in_days` | "Reserve — available around `{next_available_at}`" + `queue_length` |

If `user_reservation_id` is set, never offer "Reserve" again — show the queue card instead (see [Reservation lifecycle](#reservation-lifecycle-queue)).

---

## Passphrase Setup

A user **must** set an LCP passphrase before borrowing. The passphrase is hashed (SHA-256) and stored once; the plaintext is never persisted. The hash is what gets embedded in every `.lcpl` the user is issued — the reading app prompts for the plaintext on first open.

Check the user's current state:

```http
GET /api/v1/users/me
```

Response includes:

```json
{
  "id": "…",
  "username": "user@example.com",
  "lcp_passphrase_hash": "ABCDEF…",
  "lcp_passphrase_hint": "favourite colour"
}
```

If `lcp_passphrase_hash` is null, gate the borrow UI behind a setup modal:

```http
PUT /api/v1/users/{user_id}
Content-Type: application/json

{
  "lcp_passphrase": "user-chosen-plaintext",
  "lcp_passphrase_hint": "favourite colour"
}
```

Once set, the server uses it transparently for every future license — the borrow flow itself does **not** ask for it again.

---

## Happy Path — Borrow an Available Book

```mermaid
sequenceDiagram
    participant SPA
    participant API as EvilFlowersCatalog API
    participant Reader as LCP Reading App

    SPA->>API: GET /api/v1/entries/{id}
    API-->>SPA: { lcp_state: "available_now", ... }
    SPA->>API: POST /readium/v1/licenses { entry_id, duration }
    API-->>SPA: 201 { id, download_url, ... }
    SPA->>API: GET /readium/v1/licenses/{id}.lcpl
    API-->>SPA: <.lcpl file>
    SPA->>Reader: open .lcpl
    Reader-->>Reader: prompts for passphrase, decrypts, displays
```

**Step 1.** Confirm `lcp_state == "available_now"` (or `active_loan_for_user` — then skip to the license panel).

**Step 2.** Create the license:

```http
POST /readium/v1/licenses
Content-Type: application/json

{
  "entry_id": "550e8400-e29b-41d4-a716-446655440000",
  "duration": "14 00:00:00"
}
```

`duration` is a Python timedelta string `"DAYS HH:MM:SS"`. Most loans are 14 days.

Response — `201 Created`:

```json
{
  "id": "01928bc1-…",
  "entry_id": "550e8400-…",
  "user_id": "f1c8…",
  "state": "ready",
  "starts_at": "2026-05-14T10:00:00Z",
  "expires_at": "2026-05-28T10:00:00Z",
  "download_url": "/readium/v1/licenses/01928bc1-…/.lcpl",
  "reader_requirements": {
    "reader": "Thorium Reader",
    "reader_url": "https://www.edrlab.org/software/thorium-reader/",
    "note": "LCP-protected publications can only be opened in an LCP-compliant reader."
  }
}
```

Display `reader_requirements` to the user the first time they borrow — most users have never seen an `.lcpl` file before.

**Step 3.** Trigger the `.lcpl` download:

```http
GET /readium/v1/licenses/01928bc1-…/.lcpl
```

Response: `application/vnd.readium.lcp.license.v1.0+json` — a small JSON file the user saves to disk. The recommended filename is `<entry-title>.lcpl`. Most browsers open the OS "save file" dialog on this content type.

**Step 4.** The user opens the `.lcpl` in their reading app, types their passphrase, and the reader decrypts and displays the publication. Your frontend is done.

---

## Reservation Lifecycle (Queue)

When `lcp_state` is `fully_borrowed` or `available_in_days`, the user can join the queue.

```mermaid
stateDiagram-v2
    [*] --> queued: POST /reservations
    queued --> available: server promotes\n(loan freed)
    queued --> cancelled: PATCH status=cancelled
    available --> claimed: PATCH status=claimed
    available --> expired: claim_deadline passed
    available --> cancelled: PATCH status=cancelled
    claimed --> [*]
    expired --> [*]
    cancelled --> [*]
```

Only **two** transitions are client-driven: `cancelled` (user changed their mind) and `claimed` (user converts an `available` reservation into a license). Promotion (`queued → available`) and expiry (`available → expired`) happen server-side on license-state changes and a minute-grained sweep.

### Place a reservation

```http
POST /readium/v1/reservations
Content-Type: application/json

{ "entry_id": "550e8400-…" }
```

Response — `201 Created`:

```json
{
  "id": "0192f1aa-…",
  "entry_id": "550e8400-…",
  "user_id": "f1c8-…",
  "position": 3,
  "status": "queued",
  "requested_at": "2026-05-14T10:00:00Z",
  "available_at": null,
  "claim_deadline": null,
  "claimed_license_id": null
}
```

Common rejections — `409 Conflict`:

- "User already has an active license for this entry" — the user is already reading it.
- "User already has a reservation for this entry" — they're already in line.
- "User has reached the reservation cap (5)" — system-wide per-user cap on simultaneous reservations.

### Track queue progress

Poll the entry or the user's reservation list. The cheapest single-entry check:

```http
GET /api/v1/entries/{entry_id}
```

The entry response carries `user_position` (1-based when `queued`) and `user_reservation_id`. When the user reaches the head and a slot frees, the server flips their reservation to `status: "available"` and sets a `claim_deadline` (default: 48 hours from now). At that point switch from "Position N in queue" to a prominent "Claim now — expires `{claim_deadline}`" card.

The user can also list their own reservations:

```http
GET /readium/v1/reservations?status=queued,available
```

Status filters accept a comma-separated list (`queued,available` is the typical "still in flight" view).

### Claim an available reservation

When the user clicks "Claim":

```http
PATCH /readium/v1/reservations/{id}
Content-Type: application/json

{ "status": "claimed" }
```

Success — `201 Created`, with a `Location` header pointing at the new license and a body containing the full license object (same shape as `POST /readium/v1/licenses`). From here the flow is identical to the borrow happy path: download the `.lcpl`, open it in the reading app.

If the deadline has passed between fetch and PATCH:

- `400 Bad Request` (or `409 Conflict`) with `"Claim deadline has passed"`. Refresh the reservation; its status is now `expired`. The next user in line has been promoted.

### Cancel a reservation

```http
PATCH /readium/v1/reservations/{id}
Content-Type: application/json

{ "status": "cancelled" }
```

Allowed from `queued` or `available`. Positions behind the cancelled user reflow.

### Reservation notifications

The server sends emails on three events:

- `reservation_placed` — confirmation, position number.
- `reservation_available` — your slot is open, deadline included.
- `reservation_expired` — you missed the deadline.

Frontend doesn't need to render anything special for these; emails are out of band. But the `available` email contains a deep link back to the SPA claim screen — make sure your route handles `/reservations/{id}/claim`.

---

## License Lifecycle (Active Loans)

Once a user has an active license, four operations apply:

### List the user's licenses

```http
GET /readium/v1/licenses?state=ready,active
```

Non-admins automatically see only their own licenses (plus, after IP-004, licenses on entries in catalogs they MANAGE — see [Admin Operations](#admin-operations-catalog-managers)).

### Renew

The user can extend their loan, subject to provider policy (the server may deny if the queue is non-empty or if the loan was just issued). The reading app typically initiates this through the LSD `renew` link inside the `.lcpl`, but the SPA can also offer a button:

```http
PATCH /readium/v1/licenses/{id}
Content-Type: application/json

{ "state": "renewed", "duration": "14 00:00:00" }
```

Possible responses:

- `200 OK` — new `expires_at` returned in the license body.
- `403 Forbidden` (RFC 7807) — denied by policy. The `detail` field explains why (queue non-empty, embargo, etc.).

### Return early

```http
PATCH /readium/v1/licenses/{id}
Content-Type: application/json

{ "state": "returned" }
```

Returns the license immediately. The slot frees and (if anyone is queued) the server promotes the head of the queue.

### Cancel

```http
PATCH /readium/v1/licenses/{id}
Content-Type: application/json

{ "state": "cancelled" }
```

Cancel is the equivalent of return for a `ready` license that was never activated. The frontend rarely needs to distinguish — show "Return" in the UI and let the server pick the right state transition.

### Revocation

Only catalog managers and superusers can revoke a license (see [Admin Operations](#admin-operations-catalog-managers)). The user receives a `license_revoked` notification email. The frontend should treat any non-`ready`/`active` state as "loan ended" and stop showing read/return controls.

### License states

| State | Meaning |
|---|---|
| `ready` | Issued, not yet activated by a reading app |
| `active` | At least one device has registered the license |
| `returned` | User returned it early (terminal) |
| `expired` | `expires_at` has passed (terminal) |
| `revoked` | Operator revoked (terminal) |
| `cancelled` | Cancelled before activation (terminal) |

---

## Admin Operations (Catalog Managers)

A user with `UserCatalog.Mode.MANAGE` on a catalog is a *catalog manager*. Frontend should expose an admin surface to them with these capabilities:

### Configure an entry's cap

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

**Partial updates work** — sending only `{"config": {"readium_amount": 5}}` preserves every other config key. Same for any other key under `config`.

`readium_amount` must be `>= 1`. There is no upper bound.

### Cap reduction reject (IP-004)

The server **hard-rejects** any reduction that would over-saturate the entry. If 4 licenses are active and you `PUT readium_amount: 2`:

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
    "licenses_url": "/readium/v1/licenses?entry_id=…&state=active"
  }
}
```

Render the conflict as a modal showing `current_active_count`, with a direct link to the active-license list. Operator playbook: revoke or wait for licenses until `active_count <= desired_amount`, then retry. **Equality is allowed** (e.g. reducing 5→4 when exactly 4 are active is fine).

### See who is borrowing an entry

```http
GET /readium/v1/licenses?entry_id={uuid}&state=active
```

Catalog managers see licenses on entries in any catalog they MANAGE. The response carries `user_id`, `starts_at`, `expires_at`, `state`, and `device_count` (number of devices the user has registered). High `device_count` is the oversharing signal — see IP-003 Phase 2.

### Revoke a license

```http
PATCH /readium/v1/licenses/{id}
Content-Type: application/json

{ "state": "revoked" }
```

Available to license owner OR catalog manager OR superuser. The user receives a `license_revoked` notification.

> **Admins cannot download other users' `.lcpl` files.** The `.lcpl` download endpoint is owner-only by design. Break-glass content access goes through an audited management command, not the API.

### See the reservation queue on an entry

```http
GET /readium/v1/reservations?entry_id={uuid}&status=queued,available
```

Catalog managers see all reservations on entries in their catalogs with full row data (`user_id`, `position`, `requested_at`, `claim_deadline`).

### Find saturated and over-saturated entries

```http
GET /api/v1/entries?lcp_state=fully_borrowed
GET /api/v1/entries?lcp_state=fully_borrowed,available_in_days
GET /api/v1/entries?over_saturated=true
```

`lcp_state` accepts a comma-separated list. `over_saturated=true` returns legacy entries whose `active_count > readium_amount` — these were over-saturated before IP-004's validator landed and need manual remediation. The filter is computed per-request and is linear in catalog size; pair with pagination on large catalogs.

---

## Legacy Over-saturation

Before IP-004, `readium_amount` could be set via direct JSON write to values below the current `active_count`. The validator now prevents new bad writes, but pre-existing rows are not retroactively healed. The frontend exposes this state via two fields:

```json
{
  "total_slots": 2,
  "active_count": 4,
  "available_slots": 0,
  "over_saturated": true,
  "lcp_state": "fully_borrowed"
}
```

When `over_saturated` is `true`, render a small admin banner: *"This entry has 4 active loans but a cap of 2. Reduce the active loans or raise the cap."* End users (non-managers) don't need to see this — it's an admin remediation signal.

---

## Availability Calendar

For a calendar UI that shows when slots will open up:

```http
GET /readium/v1/entries/{entry_id}/availability?start_date=2026-05-14&end_date=2026-08-14
```

Response:

```json
{
  "available": true,
  "max_concurrent": 5,
  "active_count": 4,
  "over_saturated": false,
  "queue_length": 2,
  "calendar": [
    {
      "date": "2026-05-14",
      "available_slots": 1,
      "total_slots": 5,
      "active_count": 4,
      "over_saturated": false,
      "is_available": true
    },
    {
      "date": "2026-05-15",
      "available_slots": 1,
      "total_slots": 5,
      "active_count": 4,
      "over_saturated": false,
      "is_available": true
    }
  ],
  "encryption": {
    "status": "registered",
    "ready_for_licensing": true,
    "encrypted_at": "2026-05-10T08:00:00Z",
    "error_message": null
  }
}
```

The `encryption` block is set only when `readium_enabled` is `true`. If `ready_for_licensing` is `false`, suppress the borrow button — content is still being processed by the LCP encryption pipeline (see [Readium-LCP-Integration.md](Readium-LCP-Integration.md)).

---

## Error Handling Cheat Sheet

All error responses follow [RFC 7807](https://datatracker.ietf.org/doc/html/rfc7807) (`application/problem+json`):

```json
{
  "title": "Short human-readable summary",
  "type": "/some-detail-type",
  "detail": "Long-form description, sometimes templated with values",
  "additional_data": { "...": "context-specific" }
}
```

Frontend should always read `title` for the headline and `detail` for the body. Match on `type` for typed handling:

| Status | `type` | Meaning | Frontend action |
|---|---|---|---|
| `400` | `/passphrase-required` | User has no `lcp_passphrase_hash` set | Redirect to passphrase setup. `additional_data.set_passphrase_url` is the SPA route hint |
| `400` | `/validation-error` | Form validation failed | Show field errors from `validation_errors[]` |
| `403` | (none / Insufficient permissions) | Caller lacks permission | Show "You do not have access" |
| `404` | `/not-found` | Resource missing | Treat as 404 — entry/license/reservation may have been deleted |
| `409` | `/readium-amount-below-active-count` | Cap reduction would over-saturate | Show modal with `additional_data.current_active_count` and link to `licenses_url` |
| `409` | `/conflict` | Generic conflict (user already has license, deadline passed, queue cap reached, …) | Show `detail` verbatim — server messages are user-facing |
| `422` | `/validation-error` | Form parsed but failed semantic validation | Show errors |
| `500` | (none) | Server error | Generic "Something went wrong" — log `trace` if `DEBUG` |

---

## Endpoint Reference (Quick)

### User identity

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/v1/users/me` | Current user, including LCP passphrase state |
| `PUT` | `/api/v1/users/{id}` | Set/update LCP passphrase + hint |

### Entries (LCP fields on every entry response)

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/v1/entries` | Paginated list; supports `lcp_state=…` and `over_saturated=…` filters |
| `GET` | `/api/v1/catalogs/{cid}/entries/{eid}` | Detail with LCP fields |
| `PUT` | `/api/v1/catalogs/{cid}/entries/{eid}` | Admin: configure `config.readium_amount` etc. (subject to cap-reduction reject) |
| `GET` | `/readium/v1/entries/{id}/availability` | Per-day availability calendar |

### Licenses

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/readium/v1/licenses` | Create a license (borrow) |
| `GET` | `/readium/v1/licenses` | List; filter `entry_id`, `state`, `user_id`, `device_count__gte` |
| `GET` | `/readium/v1/licenses/{id}` | License detail |
| `PATCH` | `/readium/v1/licenses/{id}` | State transitions: `returned`, `renewed`, `cancelled`, `revoked` |
| `GET` | `/readium/v1/licenses/{id}.lcpl` | **Owner-only.** Download the `.lcpl` file |

### Reservations

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/readium/v1/reservations` | Join the queue (`{ "entry_id": "…" }`) |
| `GET` | `/readium/v1/reservations` | List; filter `entry_id`, `user_id`, `status` (comma-separated) |
| `GET` | `/readium/v1/reservations/{id}` | Reservation detail |
| `PATCH` | `/readium/v1/reservations/{id}` | Client transitions only: `cancelled` or `claimed` |

---

## What the Frontend Does Not Do

To avoid common pitfalls, here is the explicit non-list:

- **Does not render the publication.** That's the LCP reading app's job (Thorium / Adobe Digital Editions / Readium-based readers). The SPA hands off via the `.lcpl` download.
- **Does not handle the passphrase plaintext at borrow time.** The passphrase is set once on the user profile; every subsequent license is signed against the stored hash transparently.
- **Does not call the LSD (License Status Document) server directly.** All status interactions are proxied through `/readium/v1/licenses/{id}/status` etc. Reading apps point at our proxy, not the upstream LSD.
- **Does not trigger queue promotion or reservation expiry.** Those are server-side side effects on license terminal-state transitions and a Celery sweep. There is no client-facing "promote" or "expire" endpoint.
- **Does not download other users' `.lcpl` files**, even as a catalog manager. That's owner-only by design (IP-004 Phase 4).

---

## Related Documentation

- [Readium-LCP-Integration.md](Readium-LCP-Integration.md) — server architecture, encryption pipeline, LCP server config.
- [Readium-LCP-Deployment.md](Readium-LCP-Deployment.md) — production deployment, certificates, Nginx config.
- [OPDS-2.md](OPDS-2.md) — OPDS 2.0 feed format (the discovery surface; some reading apps borrow directly from feeds without going through the SPA).
- IP-003 (`docs/proposals/posts/ip-003-lcp-edrlab-certification.md`) — reservation queue and notification design.
- IP-004 (`docs/proposals/posts/ip-004-readium-amount-configurability.md`) — `readium_amount` configurability, cap-reduction semantics, predicate split.
