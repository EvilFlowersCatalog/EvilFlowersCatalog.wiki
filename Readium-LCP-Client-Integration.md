# Readium LCP Client Integration Guide

This document explains how to integrate Readium LCP license acquisition into your web application.

## Overview

Your web application will:
1. Check if a book is available for borrowing
2. Prompt user to create a passphrase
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

### Step 1: Check Availability

Before creating a license, check if the book is available.

**Request**:
```http
GET /readium/v1/entries/{entry_id}/availability?start_date=2025-01-01T00:00:00Z&end_date=2025-01-15T00:00:00Z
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
  ]
}
```

If `available: false`, show user that the book cannot be borrowed.

### Step 2: Prompt User for Passphrase

Display a form asking the user to:
1. **Create a passphrase** - They'll use this to open the book
2. **Provide a hint** (optional) - To help remember the passphrase

**Important warnings to show user**:
- ⚠️ This passphrase is required to open the book
- ⚠️ The passphrase is NOT stored on the server
- ⚠️ If you forget it, you must create a new license

Example UI:
```html
<form id="license-form">
  <h3>Create License for "Book Title"</h3>

  <label>Create Passphrase *</label>
  <input type="password" id="passphrase" required>
  <small>You will need this to open the book</small>

  <label>Passphrase Hint (optional)</label>
  <input type="text" id="hint" placeholder="e.g., My library password">

  <label>Loan Period</label>
  <select id="duration">
    <option value="7">7 days</option>
    <option value="14" selected>14 days</option>
    <option value="21">21 days</option>
  </select>

  <button type="submit">Create License</button>
</form>
```

### Step 3: Create License

Send the license creation request.

**Request**:
```http
POST /readium/v1/licenses
Authorization: Bearer <token>
Content-Type: application/json

{
  "entry_id": "123e4567-e89b-12d3-a456-426614174000",
  "user_passphrase": "mysecretpassword123",
  "passphrase_hint": "My library password",
  "duration_days": 14
}
```

**Response** (201 Created):
```json
{
  "id": "789e4567-e89b-12d3-a456-426614174999",
  "entry": "123e4567-e89b-12d3-a456-426614174000",
  "user": "user-uuid",
  "state": "ready",
  "starts_at": "2025-01-01T00:00:00Z",
  "expires_at": "2025-01-15T00:00:00Z",
  "lcp_license_id": "abc12345-...",
  "passphrase_hint": "My library password"
}
```

**Store the license `id`** - you'll need it to download the `.lcpl` file.

### Step 4: Download .lcpl File

Immediately after creating the license, download the `.lcpl` file.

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
// After creating license, download .lcpl file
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
✅ License downloaded successfully!

To read this book:
1. Open the downloaded .lcpl file
2. Your reading application will open (Thorium, Adobe Digital Editions, etc.)
3. Enter your passphrase: [show hint if provided]
4. The book will download and decrypt

Reading Apps:
- Thorium Reader (Windows/Mac/Linux)
- Adobe Digital Editions (Windows/Mac)
- Readium Mobile (iOS/Android)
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

  async checkAvailability(entryId, startDate, endDate) {
    const params = new URLSearchParams();
    if (startDate) params.append('start_date', startDate.toISOString());
    if (endDate) params.append('end_date', endDate.toISOString());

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

  async createLicense(entryId, passphrase, hint, durationDays = 14) {
    const response = await fetch(
      `${this.apiUrl}/readium/v1/licenses`,
      {
        method: 'POST',
        headers: {
          'Authorization': `Bearer ${this.authToken}`,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          entry_id: entryId,
          user_passphrase: passphrase,
          passphrase_hint: hint,
          duration_days: durationDays
        })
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

    // Trigger browser download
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
    // 1. Check availability
    const startDate = new Date();
    const endDate = new Date(startDate.getTime() + 14 * 24 * 60 * 60 * 1000);

    const availability = await client.checkAvailability(entryId, startDate, endDate);

    if (!availability.available) {
      alert('This book is not currently available for borrowing.');
      return;
    }

    // 2. Prompt for passphrase
    const passphrase = prompt('Create a passphrase to protect this book:');
    if (!passphrase) return;

    const hint = prompt('Passphrase hint (optional):') || '';

    // 3. Create license
    showLoading('Creating license...');
    const license = await client.createLicense(entryId, passphrase, hint, 14);

    // 4. Download .lcpl file
    await client.downloadLicenseFile(license.id, `${bookTitle}.lcpl`);

    hideLoading();

    // 5. Show success message
    showSuccessDialog(
      'License Created!',
      `
      Your license has been created and downloaded.

      To read the book:
      1. Open the downloaded .lcpl file
      2. Your reading app will open
      3. Enter your passphrase${hint ? `: "${hint}"` : ''}

      The license expires on: ${new Date(license.expires_at).toLocaleDateString()}
      `
    );

  } catch (error) {
    alert(`Error: ${error.message}`);
  }
}

// HTML form handling
document.getElementById('license-form').addEventListener('submit', async (e) => {
  e.preventDefault();

  const entryId = e.target.dataset.entryId;
  const passphrase = document.getElementById('passphrase').value;
  const hint = document.getElementById('hint').value;
  const duration = parseInt(document.getElementById('duration').value);

  const client = new EvilFlowersLCPClient(
    window.API_URL,
    localStorage.getItem('auth_token')
  );

  try {
    const license = await client.createLicense(entryId, passphrase, hint, duration);
    await client.downloadLicenseFile(license.id);

    // Show success and instructions
    showInstructions(license);

  } catch (error) {
    showError(error.message);
  }
});
```

---

## API Reference

### GET /readium/v1/entries/{entry_id}/availability

Check if entry is available for borrowing.

**Query Parameters**:
- `start_date` (ISO 8601, optional)
- `end_date` (ISO 8601, optional)

**Response**:
```json
{
  "available": true,
  "max_concurrent": 5,
  "calendar": [...]
}
```

### POST /readium/v1/licenses

Create a new license.

**Request Body**:
```json
{
  "entry_id": "uuid",
  "user_passphrase": "string",
  "passphrase_hint": "string",
  "duration_days": 14
}
```

**Response** (201):
```json
{
  "id": "uuid",
  "state": "ready",
  "starts_at": "datetime",
  "expires_at": "datetime",
  "passphrase_hint": "string"
}
```

### GET /readium/v1/licenses/{license_id}.lcpl

Download LCP license file.

**Response**:
- Content-Type: `application/vnd.readium.lcp.license.v1.0+json`
- Body: LCP license JSON

### PUT /readium/v1/licenses/{license_id}

Update license state (renew/return).

**Request Body**:
```json
{
  "state": "returned"  // or "renewed"
}
```

### GET /readium/v1/licenses

List user's licenses.

---

## User Flow Diagram

```
┌──────────────┐
│ User browses │
│   catalog    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Select book  │
│ Check avail. │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Create pass  │
│ phrase form  │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   API call   │
│ POST license │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Download     │
│ .lcpl file   │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ User opens   │
│ .lcpl in app │
└──────────────┘
```

---

## Error Handling

### Common Errors

**"Entry not found"** (404):
```json
{
  "detail": "Entry not found"
}
```
→ Entry ID is invalid

**"entry_id is required"** (400):
```json
{
  "detail": "entry_id is required"
}
```
→ Missing required field in request

**"user_passphrase is required"** (400):
```json
{
  "detail": "user_passphrase is required"
}
```
→ Missing passphrase in request

**"Content not ready for licensing"** (400):
```json
{
  "detail": "Content not ready for licensing. Current status: encrypting"
}
```
→ Book is still being encrypted, try again later

**"No available slots for the requested period"** (400):
```json
{
  "detail": "Cannot create license: No available slots for the requested period"
}
```
→ Maximum concurrent licenses reached

**"User already has an active license for this entry"** (400):
```json
{
  "detail": "Cannot create license: User already has an active license for this entry"
}
```
→ User already borrowed this book

### Error Handling Example

```javascript
async function createLicense(entryId, passphrase, hint, duration) {
  try {
    const response = await fetch('/readium/v1/licenses', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        entry_id: entryId,
        user_passphrase: passphrase,
        passphrase_hint: hint,
        duration_days: duration
      })
    });

    if (!response.ok) {
      const error = await response.json();

      // Show user-friendly messages
      if (error.detail.includes('already has an active license')) {
        throw new Error('You already have an active license for this book.');
      } else if (error.detail.includes('No available slots')) {
        throw new Error('This book is currently unavailable. Please try again later.');
      } else if (error.detail.includes('not ready for licensing')) {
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

### 1. Passphrase Guidelines

**Show these requirements to users**:
- Minimum 8 characters
- Mix letters and numbers
- Easy to remember
- **Important**: Cannot be recovered if lost

### 2. User Experience

✅ **Do**:
- Show availability before asking for passphrase
- Display expiration date prominently
- Provide clear instructions for opening .lcpl file
- Show passphrase hint when displaying license info

❌ **Don't**:
- Store plain passphrase anywhere
- Allow weak passphrases (< 8 characters)
- Hide license expiration date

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
      book: license.entry.title,
      expiresAt: new Date(license.expires_at),
      canRenew: license.state === 'active',
      canReturn: license.state === 'active'
    });
  });
}
```

---

## Testing

### Test Checklist

- [ ] Check availability shows correct slots
- [ ] License creation succeeds with valid data
- [ ] License creation fails with missing passphrase
- [ ] .lcpl file downloads automatically
- [ ] .lcpl file opens in reading application
- [ ] User can enter passphrase in reading app
- [ ] Expired license cannot be downloaded
- [ ] Already-borrowed book shows error
- [ ] Unavailable book shows error

---

## Related Documentation

- [Server Integration Guide](./Readium-LCP-Integration.md) - Complete server-side documentation
- [Readium LCP Specification](https://readium.org/lcp-specs/) - Official LCP spec
- [Thorium Reader](https://www.edrlab.org/software/thorium-reader/) - Recommended reading application