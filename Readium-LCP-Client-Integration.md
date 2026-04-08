# Readium LCP Client Integration Guide

This document explains how to integrate Readium LCP license acquisition into your web application.

## Overview

Your web application will:
1. Ensure the user has an LCP passphrase configured in their profile (one-time setup)
2. Check if a book is available for borrowing
3. Create a license on the server
4. Download the `.lcpl` file
5. User opens `.lcpl` in their reading application (Thorium, Adobe Digital Editions, etc.)

**Important**: Your web app only handles license acquisition. Users open the `.lcpl` file in their own reading application which handles decryption and display.

---

## Prerequisites

### Authentication

All API calls require authentication. Get a JWT token:

```http
POST /api/v1/auth/token
Content-Type: application/json

{
  "username": "user@example.com",
  "password": "secret"
}
```

Response:
```json
{
  "access": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

Use the `access` token in all subsequent requests:
```http
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGc...
```

---

## Complete Workflow

### Step 1: Set Up LCP Passphrase (One-Time)

Before a user can borrow any LCP-protected book, they must have an LCP passphrase set on their profile. This is a one-time setup step. The passphrase is hashed on the server and never stored in plain text.

Check whether the current user already has a passphrase set by inspecting the `has_lcp_passphrase` field in their profile:

```http
GET /api/v1/users/me
Authorization: Bearer <token>
```

Response:
```json
{
  "id": "user-uuid",
  "username": "user@example.com",
  "name": "Jane",
  "surname": "Doe",
  "has_lcp_passphrase": false,
  "lcp_passphrase_hint": null,
  ...
}
```

If `has_lcp_passphrase` is `false`, prompt the user to set a passphrase via their profile before they can borrow books.

**Set or update the LCP passphrase**:

```http
PUT /api/v1/users/{user_id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Jane",
  "surname": "Doe",
  "lcp_passphrase": "mysecretpassword123",
  "lcp_passphrase_hint": "My library password"
}
```

The `lcp_passphrase_hint` field is optional. The passphrase is hashed server-side using SHA-256 before storage.

**Passphrase requirements**:
- Minimum 4 characters, maximum 255 characters
- The passphrase itself is never stored; only its hash is retained
- If the passphrase is lost, a new one must be set and all existing licenses become inaccessible to reading apps

Example UI for passphrase setup:
```html
<form id="passphrase-form">
  <h3>Set Your LCP Passphrase</h3>
  <p>You will need this passphrase every time you open a borrowed book in your reading application.</p>

  <label>Passphrase *</label>
  <input type="password" id="passphrase" minlength="4" required>
  <small>Minimum 4 characters. This cannot be recovered if lost.</small>

  <label>Passphrase Hint (optional)</label>
  <input type="text" id="hint" placeholder="e.g., My library password">
  <small>A reminder shown when opening the book in your reading app.</small>

  <button type="submit">Save Passphrase</button>
</form>
```

### Step 2: Check Availability

Before creating a license, check if the book is available.

**Request**:
```http
GET /readium/v1/entries/{entry_id}/availability?start_date=2025-01-01&end_date=2025-01-15
Authorization: Bearer <token>
```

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
  ],
  "encryption": {
    "status": "registered",
    "ready_for_licensing": true,
    "encrypted_at": "2025-01-01T00:00:00Z",
    "error_message": null
  }
}
```

Check both `available` and `encryption.ready_for_licensing`. If either is `false`, the book cannot be borrowed yet:

- `available: false` — no borrowing slots are available for the requested period
- `encryption.ready_for_licensing: false` — the book is still being prepared for LCP (e.g., `status: "encrypting"`)

### Step 3: Create License

Send the license creation request. The server uses the passphrase already stored in the user's profile — no passphrase is passed at this step.

**Request**:
```http
POST /readium/v1/licenses
Authorization: Bearer <token>
Content-Type: application/json

{
  "entry_id": "123e4567-e89b-12d3-a456-426614174000",
  "duration": "14 00:00:00"
}
```

**Fields**:
- `entry_id` (required) — UUID of the entry to license
- `duration` (required) — loan period in Django duration format: `"DD HH:MM:SS"`, e.g., `"14 00:00:00"` for 14 days
- `starts_at` (optional) — ISO 8601 datetime for license start; defaults to now

**Response** (201 Created):
```json
{
  "id": "789e4567-e89b-12d3-a456-426614174999",
  "entry_id": "123e4567-e89b-12d3-a456-426614174000",
  "user_id": "user-uuid",
  "state": "ready",
  "starts_at": "2025-01-01T00:00:00Z",
  "expires_at": "2025-01-15T00:00:00Z",
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-01-01T00:00:00Z",
  "download_url": "/readium/v1/licenses/789e4567-e89b-12d3-a456-426614174999.lcpl"
}
```

**Store the license `id`** — you will need it to download the `.lcpl` file. The `download_url` field provides the ready-to-use path.

### Step 4: Download .lcpl File

Immediately after creating the license, download the `.lcpl` file using the `download_url` from the response or the constructed path.

**Request**:
```http
GET /readium/v1/licenses/{license_id}.lcpl
Authorization: Bearer <token>
```

**Response**:
- Status: 200 OK
- Content-Type: `application/vnd.readium.lcp.license.v1.0+json`
- Content-Disposition: `attachment; filename="BookTitle.lcpl"`
- Body: LCP license JSON

**Trigger browser download**:
```javascript
async function downloadLicenseFile(licenseId) {
  const response = await fetch(
    `/readium/v1/licenses/${licenseId}.lcpl`,
    {
      headers: {
        'Authorization': `Bearer ${token}`
      }
    }
  );

  const blob = await response.blob();
  const url = window.URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'license.lcpl';
  document.body.appendChild(a);
  a.click();
  window.URL.revokeObjectURL(url);
  a.remove();
}
```

### Step 5: User Opens .lcpl in Reading App

After download, instruct the user:

```
License downloaded successfully!

To read this book:
1. Open the downloaded .lcpl file
2. Your reading application will open (Thorium, Adobe Digital Editions, etc.)
3. Enter your LCP passphrase when prompted
4. The book will download and decrypt

Reading Apps:
- Thorium Reader (Windows/Mac/Linux)
- Adobe Digital Editions (Windows/Mac)
- Readium Mobile (iOS/Android)
```

---

## User Flow Diagram

```mermaid
flowchart TD
    A([User account created]) --> B{Has LCP passphrase?}
    B -- No --> C[Set passphrase via\nPUT /api/v1/users/id]
    C --> D[Passphrase stored as\nSHA-256 hash]
    B -- Yes --> E[Browse catalog]
    D --> E

    E --> F[Select book]
    F --> G[GET /readium/v1/entries/id/availability]
    G --> H{Available and\nencryption ready?}
    H -- No --> I[Show unavailable message]
    H -- Yes --> J[POST /readium/v1/licenses\nentry_id + duration]
    J --> K{License created?}
    K -- Error: no passphrase --> C
    K -- Error: no slots --> I
    K -- Success --> L[GET /readium/v1/licenses/id.lcpl]
    L --> M[Browser downloads .lcpl]
    M --> N[User opens .lcpl in reading app]
    N --> O[User enters passphrase]
    O --> P([Book decrypted and readable])
```

---

## Complete Code Example

### JavaScript (Web Application)

```javascript
class EvilFlowersLCPClient {
  constructor(apiUrl, authToken) {
    this.apiUrl = apiUrl;
    this.authToken = authToken;
  }

  async getCurrentUser() {
    const response = await fetch(
      `${this.apiUrl}/api/v1/users/me`,
      {
        headers: {
          'Authorization': `Bearer ${this.authToken}`
        }
      }
    );

    if (!response.ok) {
      throw new Error('Failed to fetch user profile');
    }

    return await response.json();
  }

  async setPassphrase(userId, passphrase, hint = '') {
    const user = await this.getCurrentUser();

    const body = {
      name: user.name,
      surname: user.surname,
      lcp_passphrase: passphrase
    };
    if (hint) body.lcp_passphrase_hint = hint;

    const response = await fetch(
      `${this.apiUrl}/api/v1/users/${userId}`,
      {
        method: 'PUT',
        headers: {
          'Authorization': `Bearer ${this.authToken}`,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(body)
      }
    );

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.detail || 'Failed to set passphrase');
    }

    return await response.json();
  }

  async checkAvailability(entryId, startDate, endDate) {
    const params = new URLSearchParams();
    if (startDate) params.append('start_date', startDate.toISOString().split('T')[0]);
    if (endDate) params.append('end_date', endDate.toISOString().split('T')[0]);

    const response = await fetch(
      `${this.apiUrl}/readium/v1/entries/${entryId}/availability?${params}`,
      {
        headers: {
          'Authorization': `Bearer ${this.authToken}`
        }
      }
    );

    if (!response.ok) {
      throw new Error('Failed to check availability');
    }

    return await response.json();
  }

  async createLicense(entryId, durationDays = 14, startsAt = null) {
    // Format duration as Django DurationField string: "DD HH:MM:SS"
    const duration = `${durationDays} 00:00:00`;

    const body = {
      entry_id: entryId,
      duration: duration
    };
    if (startsAt) body.starts_at = startsAt.toISOString();

    const response = await fetch(
      `${this.apiUrl}/readium/v1/licenses`,
      {
        method: 'POST',
        headers: {
          'Authorization': `Bearer ${this.authToken}`,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(body)
      }
    );

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.detail || 'Failed to create license');
    }

    return await response.json();
  }

  async downloadLicenseFile(licenseId, filename = 'license.lcpl') {
    const response = await fetch(
      `${this.apiUrl}/readium/v1/licenses/${licenseId}.lcpl`,
      {
        headers: {
          'Authorization': `Bearer ${this.authToken}`
        }
      }
    );

    if (!response.ok) {
      throw new Error('Failed to download license file');
    }

    const blob = await response.blob();
    const url = window.URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = filename;
    document.body.appendChild(a);
    a.click();
    window.URL.revokeObjectURL(url);
    a.remove();
  }
}

// Usage Example
async function borrowBook(entryId, bookTitle) {
  const client = new EvilFlowersLCPClient(
    'https://api.example.com',
    localStorage.getItem('auth_token')
  );

  try {
    // 0. Verify the user has an LCP passphrase configured
    const user = await client.getCurrentUser();
    if (!user.has_lcp_passphrase) {
      alert('Please set your LCP passphrase in your profile settings before borrowing books.');
      return;
    }

    // 1. Check availability
    const startDate = new Date();
    const endDate = new Date(startDate.getTime() + 14 * 24 * 60 * 60 * 1000);

    const availability = await client.checkAvailability(entryId, startDate, endDate);

    if (!availability.available) {
      alert('This book is not currently available for borrowing.');
      return;
    }

    if (availability.encryption && !availability.encryption.ready_for_licensing) {
      alert('This book is being prepared. Please try again in a few minutes.');
      return;
    }

    // 2. Create license (passphrase is already set on the user's profile)
    showLoading('Creating license...');
    const license = await client.createLicense(entryId, 14);

    // 3. Download .lcpl file
    await client.downloadLicenseFile(license.id, `${bookTitle}.lcpl`);

    hideLoading();

    // 4. Show success message
    showSuccessDialog(
      'License Created!',
      `
      Your license has been created and downloaded.

      To read the book:
      1. Open the downloaded .lcpl file
      2. Your reading app will open
      3. Enter your LCP passphrase when prompted

      The license expires on: ${new Date(license.expires_at).toLocaleDateString()}
      `
    );

  } catch (error) {
    hideLoading();
    alert(`Error: ${error.message}`);
  }
}
```

---

## API Reference

### GET /api/v1/users/me

Get the current authenticated user's profile. Check `has_lcp_passphrase` to determine whether passphrase setup is needed.

**Response**:
```json
{
  "id": "uuid",
  "username": "string",
  "name": "string",
  "surname": "string",
  "has_lcp_passphrase": true,
  "lcp_passphrase_hint": "string or null"
}
```

### PUT /api/v1/users/{user_id}

Update user profile including LCP passphrase.

**Request Body**:
```json
{
  "name": "string",
  "surname": "string",
  "lcp_passphrase": "string",
  "lcp_passphrase_hint": "string"
}
```

The `lcp_passphrase` field is write-only; it is hashed server-side and never returned. The `lcp_passphrase_hint` is optional and is returned in GET responses.

### GET /readium/v1/entries/{entry_id}/availability

Check if entry is available for borrowing.

**Query Parameters**:
- `start_date` (date string `YYYY-MM-DD`, optional)
- `end_date` (date string `YYYY-MM-DD`, optional)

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
  ],
  "encryption": {
    "status": "registered",
    "ready_for_licensing": true,
    "encrypted_at": "2025-01-01T00:00:00Z",
    "error_message": null
  }
}
```

### POST /readium/v1/licenses

Create a new license. The user's LCP passphrase must already be set on their profile.

**Request Body**:
```json
{
  "entry_id": "uuid",
  "duration": "14 00:00:00",
  "starts_at": "2025-01-01T00:00:00Z"
}
```

- `entry_id` — required
- `duration` — required; Django DurationField format `"DD HH:MM:SS"`
- `starts_at` — optional; ISO 8601 datetime; defaults to now

**Response** (201):
```json
{
  "id": "uuid",
  "entry_id": "uuid",
  "user_id": "uuid",
  "state": "ready",
  "starts_at": "datetime",
  "expires_at": "datetime",
  "created_at": "datetime",
  "updated_at": "datetime",
  "download_url": "/readium/v1/licenses/{id}.lcpl"
}
```

### GET /readium/v1/licenses/{license_id}.lcpl

Download LCP license file.

**Response**:
- Content-Type: `application/vnd.readium.lcp.license.v1.0+json`
- Body: LCP license JSON

### PUT /readium/v1/licenses/{license_id}

Update license state or renew the loan period.

**Request Body**:
```json
{
  "state": "returned",
  "duration": "14 00:00:00"
}
```

- `state` — optional; one of `ready`, `active`, `returned`, `expired`, `revoked`, `cancelled`
- `duration` — optional; Django DurationField format `"DD HH:MM:SS"`; used when renewing (`state: "renewed"`)

### GET /readium/v1/licenses

List the authenticated user's licenses.

---

## Error Handling

### Common Errors

**"Entry not found"** (404):
```json
{
  "detail": "Entry not found"
}
```
The entry UUID is invalid or the entry does not exist.

**"entry_id is required"** (400):
```json
{
  "detail": "entry_id is required"
}
```
Missing required field in request body.

**"No LCP passphrase available. Please set your default passphrase"** (400):
```json
{
  "detail": "Cannot create license: No LCP passphrase available. Please set your default passphrase"
}
```
The user has not set an LCP passphrase on their profile. Direct them to the profile passphrase setup step.

**"Content not ready for licensing"** (400):
```json
{
  "detail": "Content not ready for licensing. Current status: encrypting"
}
```
The book is still being encrypted. Try again later or poll the availability endpoint for `encryption.ready_for_licensing`.

**"No available slots for the requested period"** (400):
```json
{
  "detail": "Cannot create license: No available slots for the requested period"
}
```
Maximum concurrent licenses for the entry have been reached.

**"User already has an active license for this entry"** (400):
```json
{
  "detail": "Cannot create license: User already has an active license for this entry"
}
```
The user already has an active or ready license for this book.

### Error Handling Example

```javascript
async function createLicense(entryId, durationDays) {
  try {
    const response = await fetch('/readium/v1/licenses', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        entry_id: entryId,
        duration: `${durationDays} 00:00:00`
      })
    });

    if (!response.ok) {
      const error = await response.json();

      // Show user-friendly messages
      if (error.detail && error.detail.includes('No LCP passphrase')) {
        throw new Error('Please set your LCP passphrase in your profile settings before borrowing books.');
      } else if (error.detail && error.detail.includes('already has an active license')) {
        throw new Error('You already have an active license for this book.');
      } else if (error.detail && error.detail.includes('No available slots')) {
        throw new Error('This book is currently unavailable. Please try again later.');
      } else if (error.detail && error.detail.includes('not ready for licensing')) {
        throw new Error('This book is being prepared. Please try again in a few minutes.');
      } else {
        throw new Error(error.detail || 'Failed to create license');
      }
    }

    return await response.json();
  } catch (error) {
    console.error('License creation failed:', error);
    throw error;
  }
}
```

---

## Best Practices

### 1. Passphrase Setup

**Communicate clearly to users**:
- The passphrase is set once in their profile and applies to all borrowed books
- The passphrase is never stored in plain text on the server
- If the passphrase is changed, previously borrowed books may no longer be openable in the reading app
- The hint (if provided) will be shown by the reading app when the book is opened

### 2. User Experience

✅ **Do**:
- Check `has_lcp_passphrase` before showing a borrow button, and guide users to set it up first
- Check `encryption.ready_for_licensing` before attempting to create a license
- Display the license expiration date prominently
- Provide clear instructions for opening the `.lcpl` file in a reading app
- Offer a direct link to the passphrase setup form when license creation fails due to missing passphrase

❌ **Don't**:
- Pass or handle the passphrase during license creation — it is managed at profile level
- Allow users to attempt borrowing without first verifying `has_lcp_passphrase`
- Hide the license expiration date
- Store the plain passphrase anywhere in the frontend

### 3. Download Flow

```javascript
// Good: Automatic download after license creation
async function borrowBook(entryId) {
  const license = await createLicense(...);
  await downloadLicenseFile(license.id);  // Immediate download
  showInstructions();  // Then show instructions
}

// Bad: Making user click again
async function borrowBook(entryId) {
  const license = await createLicense(...);
  showMessage('License created. Click here to download.');  // Extra step!
}
```

### 4. License Management

Show users their active licenses:
```javascript
async function showMyLicenses() {
  const response = await fetch('/readium/v1/licenses', {
    headers: { 'Authorization': `Bearer ${token}` }
  });

  const { results } = await response.json();

  results.forEach(license => {
    displayLicense({
      book: license.entry_id,
      expiresAt: new Date(license.expires_at),
      state: license.state,
      downloadUrl: license.download_url,
      canReturn: license.state === 'active' || license.state === 'ready',
      canRenew: license.state === 'active' || license.state === 'ready'
    });
  });
}
```

---

## Testing

### Test Checklist

- [ ] User can set LCP passphrase via profile (`PUT /api/v1/users/{id}`)
- [ ] `GET /api/v1/users/me` returns `has_lcp_passphrase: true` after passphrase is set
- [ ] Check availability shows correct slots and encryption status
- [ ] License creation succeeds when passphrase is set
- [ ] License creation fails with `"No LCP passphrase available"` when no passphrase is set
- [ ] License creation fails with missing `entry_id`
- [ ] `.lcpl` file downloads correctly
- [ ] `.lcpl` file opens in reading application
- [ ] License return works (`PUT /readium/v1/licenses/{id}` with `state: "returned"`)
- [ ] License renewal works (`PUT /readium/v1/licenses/{id}` with `state: "renewed"` and `duration`)
- [ ] Expired license cannot be downloaded
- [ ] Already-borrowed book shows error

---

## Related Documentation

- [Server Integration Guide](./Readium-LCP-Integration.md) - Complete server-side documentation
- [Readium LCP Specification](https://readium.org/lcp-specs/) - Official LCP spec
- [Thorium Reader](https://www.edrlab.org/software/thorium-reader/) - Recommended reading application