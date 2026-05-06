# Receiving Management App — API Surface

All endpoints are Next.js API routes under `/api`. Every endpoint (except auth) requires an authenticated session and automatically scopes queries to the user's `companyId`.

---

## Authentication

NextAuth handles auth routes at `/api/auth/[...nextauth]`. These are standard NextAuth endpoints — not custom.

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/auth/callback/credentials` | Login with email/password (NextAuth built-in) |
| POST | `/api/auth/signout` | Logout (NextAuth built-in) |
| GET | `/api/auth/session` | Get current session (NextAuth built-in) |

**Session strategy**: JWT with long expiry (30+ days). On each successful login, the API updates `user.lastLoginAt` to the current UTC timestamp.

**NextAuth `authorize` callback must**:
- Verify email + password against `users` table
- Check `isActive === true` (reject deactivated users)
- Update `lastLoginAt`
- Return user with `companyId` and `role` embedded in the JWT

---

## Ticket Lifecycle

### Initialize Ticket

```
POST /api/deliveries/init
```

Called when the receiver taps "New Ticket." Atomically generates the next ticket number and creates a skeleton delivery record.

**Auth**: Receiver, Buyer, Admin

**Request body**: None

**Response** `201`:
```json
{
  "id": "clxyz...",
  "ticketNumber": "R-0000042"
}
```

**Server logic**:
1. Atomic increment: `UPDATE companies SET ticket_counter = ticket_counter + 1 WHERE id = $companyId RETURNING ticket_counter, ticket_prefix`
2. Format ticket number: `${prefix}-${counter.toString().padStart(7, '0')}`
3. Create delivery record: `{ ticketNumber, receiverId: session.user.id, companyId, status: UNCLAIMED }`
4. Return `id` and `ticketNumber`

> **Offline note**: If the receiver has no connectivity, they cannot call this endpoint. The mobile app should pre-fetch 1–3 ticket numbers when online to cover brief connectivity gaps. Full offline ticket creation (where the ticket number is assigned on sync) is a post-MVP enhancement.

---

### Submit Ticket

```
PUT /api/deliveries/:id/submit
```

Called when the receiver completes the form and hits submit. Populates the skeleton record with all captured data and triggers the email notification.

**Auth**: Must be the receiver who initialized the ticket

**Request body**:
```json
{
  "imageUrl": "https://res.cloudinary.com/.../photo.jpg",
  "scanUrl": "https://res.cloudinary.com/.../scan.pdf",
  "recipientIds": ["user_id_1", "user_id_2"],
  "shipperId": "shipper_id_1 | null",
  "shipperCustom": "Custom Shipper Name | null",
  "receiverNote": "Left at loading dock B | null"
}
```

**Validation**:
- `recipientIds` — required, at least one, all must exist in same company
- `shipperId` and `shipperCustom` — mutually exclusive (one or neither, not both)
- `imageUrl` — optional (but expected)
- `scanUrl` — optional (but expected)
- Delivery must exist, belong to the same company, and not already be submitted

**Response** `200`:
```json
{
  "id": "clxyz...",
  "ticketNumber": "R-0000042",
  "emailSent": true
}
```

**Server logic**:
1. Update delivery with all fields
2. Create `DeliveryRecipient` rows for each recipient
3. Send email via Resend to all recipients (photo inline, scan as PDF attachment)
4. Set `emailSent = true` if email succeeds, leave `false` if it fails
5. Return the delivery

---

### Get Ticket Detail

```
GET /api/deliveries/:id
```

Returns full ticket detail including receiver info, recipients, notes, claim status, and media URLs.

**Auth**: Any authenticated user in the same company

**Response** `200`:
```json
{
  "id": "clxyz...",
  "ticketNumber": "R-0000042",
  "status": "CLAIMED",
  "createdAt": "2026-05-05T14:30:00Z",
  "receiver": {
    "id": "user_...",
    "firstName": "Mike",
    "lastName": "Johnson"
  },
  "imageUrl": "https://res.cloudinary.com/.../photo.jpg",
  "scanUrl": "https://res.cloudinary.com/.../scan.pdf",
  "shipper": {
    "id": "shipper_...",
    "name": "UPS"
  },
  "shipperCustom": null,
  "receiverNote": "Left at loading dock B",
  "recipients": [
    {
      "id": "user_...",
      "firstName": "Jane",
      "lastName": "Smith"
    }
  ],
  "claimedBy": {
    "id": "user_...",
    "firstName": "Jane",
    "lastName": "Smith"
  },
  "claimedAt": "2026-05-05T15:00:00Z",
  "notes": [
    {
      "id": "note_...",
      "author": {
        "firstName": "Jane",
        "lastName": "Smith"
      },
      "note": "Deliver to Job 2417 trailer. Hold for crew pickup tomorrow morning.",
      "isClaimant": true,
      "createdAt": "2026-05-05T15:00:00Z"
    }
  ],
  "emailSent": true
}
```

---

### List Tickets (Dashboard)

```
GET /api/deliveries
```

Paginated, filterable list for the dashboard.

**Auth**: Any authenticated user in the same company

**Query parameters**:
| Param | Type | Description |
|-------|------|-------------|
| `page` | int | Page number (default: 1) |
| `limit` | int | Items per page (default: 25, max: 100) |
| `status` | string | Filter: `UNCLAIMED` or `CLAIMED` |
| `receiverId` | string | Filter: by receiver user ID |
| `recipientId` | string | Filter: by recipient user ID ("sent to") |
| `claimedById` | string | Filter: by claiming party user ID |
| `search` | string | Search: matches against ticket number |
| `dateFrom` | ISO date | Filter: created on or after |
| `dateTo` | ISO date | Filter: created on or before |
| `sort` | string | Sort field: `createdAt`, `ticketNumber` (default: `createdAt`) |
| `order` | string | Sort order: `asc` or `desc` (default: `desc`) |

**Response** `200`:
```json
{
  "data": [
    {
      "id": "clxyz...",
      "ticketNumber": "R-0000042",
      "status": "UNCLAIMED",
      "createdAt": "2026-05-05T14:30:00Z",
      "receiver": { "firstName": "Mike", "lastName": "Johnson" },
      "recipients": [
        { "firstName": "Jane", "lastName": "Smith" },
        { "firstName": "Bob", "lastName": "Davis" }
      ],
      "claimedBy": null,
      "hasNote": true,
      "hasImage": true,
      "hasScan": true
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 25,
    "total": 143,
    "totalPages": 6
  }
}
```

**Note**: List view returns `hasNote`, `hasImage`, `hasScan` booleans (not full URLs/content). Full data is loaded on the detail page.

---

### Delete Ticket

```
DELETE /api/deliveries/:id
```

**Auth**: Admin only

**Response** `204`: No content

Permanently deletes the delivery and all associated recipients and notes (cascade).

---

## Claim & Rejection

### Claim Ticket

```
POST /api/deliveries/:id/claim
```

**Auth**: Buyer or Admin who is a recipient on the ticket

**Request body**:
```json
{
  "note": "Deliver to Job 2417 trailer. Hold for crew pickup tomorrow morning."
}
```

**Validation**:
- Ticket must be `UNCLAIMED`
- User must be a current recipient on the ticket
- `note` is required (the claim instruction)

**Response** `200`:
```json
{
  "id": "clxyz...",
  "ticketNumber": "R-0000042",
  "status": "CLAIMED",
  "claimedBy": { "firstName": "Jane", "lastName": "Smith" },
  "claimedAt": "2026-05-05T15:00:00Z"
}
```

**Server logic** (single transaction):
1. Set `delivery.status = CLAIMED`
2. Set `delivery.claimedById = session.user.id`
3. Set `delivery.claimedAt = now()`
4. Create `DeliveryNote` with `isClaimant = true`

---

### Reject Ticket

```
POST /api/deliveries/:id/reject
```

**Auth**: Buyer or Admin who is a recipient on the ticket

**Request body**: None

**Validation**:
- User must be a current recipient on the ticket
- Ticket must be `UNCLAIMED` (cannot reject an already-claimed ticket)

**Response** `200`:
```json
{
  "id": "clxyz...",
  "ticketNumber": "R-0000042",
  "remainingRecipients": 2
}
```

**Server logic**:
1. Delete the `DeliveryRecipient` row for this user (hard delete)
2. No status change, no notification to anyone
3. Return the count of remaining recipients

---

## Notes

### Add Note

```
POST /api/deliveries/:id/notes
```

**Auth**: Any authenticated user in the same company (Receiver, Buyer, Admin)

**Request body**:
```json
{
  "note": "Material has been moved to warehouse C."
}
```

**Validation**:
- `note` is required, non-empty
- Cannot set `isClaimant` via this endpoint (use the claim endpoint instead)

**Response** `201`:
```json
{
  "id": "note_...",
  "author": { "firstName": "Jane", "lastName": "Smith" },
  "note": "Material has been moved to warehouse C.",
  "isClaimant": false,
  "createdAt": "2026-05-05T16:00:00Z"
}
```

---

## File Upload

### Upload Image

```
POST /api/upload/image
```

Accepts a photo, resizes/compresses it, uploads to Cloudinary, returns the URL.

**Auth**: Receiver, Buyer, Admin

**Request**: `multipart/form-data` with `file` field (JPEG, PNG, HEIC)

**Response** `200`:
```json
{
  "url": "https://res.cloudinary.com/xxx/image/upload/v123/deliveries/photo_abc.jpg"
}
```

**Server logic**:
1. Validate file type and size (max ~10MB raw)
2. Upload to Cloudinary with transformation: `width: 1200, crop: limit, quality: auto:good, format: jpg`
3. Return the resulting URL

**Alternative**: Use Cloudinary's signed upload directly from the client. In that case this endpoint becomes `GET /api/upload/signature` which returns a signed upload URL and preset name. This avoids proxying the file through the API server.

---

### Upload Scan

```
POST /api/upload/scan
```

Accepts a PDF generated by the document scanner, uploads to Cloudinary, returns the URL.

**Auth**: Receiver, Buyer, Admin

**Request**: `multipart/form-data` with `file` field (PDF)

**Response** `200`:
```json
{
  "url": "https://res.cloudinary.com/xxx/raw/upload/v123/deliveries/scan_abc.pdf"
}
```

**Server logic**:
1. Validate file type (PDF only) and size (max ~20MB)
2. Upload to Cloudinary as raw file
3. Return the resulting URL

---

## User Management

### Search Users (Recipient Dropdown)

```
GET /api/users
```

Used by the receiver's recipient search dropdown and the admin user management page.

**Auth**: Any authenticated user (recipient search) or Admin (full management view)

**Query parameters**:
| Param | Type | Description |
|-------|------|-------------|
| `search` | string | Searches first name, last name, or full name |
| `groupId` | string | Filter by group/division |
| `role` | string | Filter by role |
| `isActive` | boolean | Filter by active status (default: true) |
| `page` | int | Page number (default: 1) |
| `limit` | int | Items per page (default: 25, max: 100) |

**Response** `200`:
```json
{
  "data": [
    {
      "id": "user_...",
      "firstName": "Jane",
      "lastName": "Smith",
      "email": "jane@example.com",
      "role": "BUYER",
      "isActive": true,
      "group": { "id": "group_...", "name": "Electrical" }
    }
  ],
  "pagination": { "page": 1, "limit": 25, "total": 47, "totalPages": 2 }
}
```

**Note**: For the recipient dropdown on the mobile app, the client should debounce the `search` param and use a smaller `limit` (e.g., 10).

---

### Create User

```
POST /api/users
```

**Auth**: Admin only

**Request body**:
```json
{
  "email": "newuser@example.com",
  "password": "temporaryPassword123",
  "firstName": "Bob",
  "lastName": "Davis",
  "role": "BUYER",
  "groupId": "group_... | null"
}
```

**Validation**:
- `email` must be globally unique
- `role` must be one of: `RECEIVER`, `BUYER`, `ADMIN`
- `groupId` must belong to the same company (if provided)

**Response** `201`: Created user object (without `passwordHash`)

---

### Update User

```
PATCH /api/users/:id
```

**Auth**: Admin only

**Request body** (all fields optional):
```json
{
  "firstName": "Robert",
  "lastName": "Davis",
  "email": "bob.davis@example.com",
  "role": "ADMIN",
  "groupId": "group_...",
  "isActive": false
}
```

**Response** `200`: Updated user object

---

## Group Management

### List Groups

```
GET /api/groups
```

**Auth**: Any authenticated user (for dropdowns) or Admin (for management)

**Response** `200`:
```json
{
  "data": [
    { "id": "group_...", "name": "Electrical", "userCount": 12 },
    { "id": "group_...", "name": "Plumbing", "userCount": 8 }
  ]
}
```

---

### Create Group

```
POST /api/groups
```

**Auth**: Admin only

**Request body**:
```json
{ "name": "Mechanical" }
```

**Validation**: Name must be unique within the company.

**Response** `201`: Created group object

---

### Update Group

```
PATCH /api/groups/:id
```

**Auth**: Admin only

**Request body**:
```json
{ "name": "Mechanical Systems" }
```

**Response** `200`: Updated group object

---

### Delete Group

```
DELETE /api/groups/:id
```

**Auth**: Admin only

**Response** `204`: No content. Users in this group have their `groupId` set to null.

---

## Shipper Management

### List Shippers

```
GET /api/shippers
```

**Auth**: Any authenticated user (for dropdown) or Admin (for management)

**Response** `200`:
```json
{
  "data": [
    { "id": "shipper_...", "name": "UPS" },
    { "id": "shipper_...", "name": "FedEx" },
    { "id": "shipper_...", "name": "LTL Freight" }
  ]
}
```

---

### Create Shipper

```
POST /api/shippers
```

**Auth**: Admin only

**Request body**:
```json
{ "name": "DHL" }
```

**Validation**: Name must be unique within the company.

**Response** `201`: Created shipper object

---

### Update Shipper

```
PATCH /api/shippers/:id
```

**Auth**: Admin only

**Request body**:
```json
{ "name": "DHL Express" }
```

**Response** `200`: Updated shipper object

---

### Delete Shipper

```
DELETE /api/shippers/:id
```

**Auth**: Admin only

**Response** `204`: No content. Deliveries referencing this shipper have `shipperId` set to null (shipper name is lost — consider keeping the name via `shipperCustom` backfill before delete).

---

## Company Settings

### Get Company Settings

```
GET /api/company
```

**Auth**: Admin only

**Response** `200`:
```json
{
  "id": "company_...",
  "name": "ABC Construction",
  "timezone": "America/New_York",
  "ticketPrefix": "R"
}
```

---

### Update Company Settings

```
PATCH /api/company
```

**Auth**: Admin only

**Request body** (all fields optional):
```json
{
  "name": "ABC Construction LLC",
  "timezone": "America/Chicago",
  "ticketPrefix": "ABC"
}
```

**Validation**:
- `timezone` must be a valid IANA timezone identifier
- `ticketPrefix` should be 1–5 alphanumeric characters

**Response** `200`: Updated company object

---

## Notifications

### Get Notification Count

```
GET /api/notifications/count
```

Returns the number of deliveries with activity since the user's last login. Used for the in-app notification badge.

**Auth**: Any authenticated user

**Response** `200`:
```json
{
  "count": 3
}
```

**Server logic**:
```sql
SELECT COUNT(*) FROM deliveries d
JOIN delivery_recipients dr ON dr.delivery_id = d.id
WHERE dr.user_id = $userId
  AND d.company_id = $companyId
  AND (
    d.created_at > $lastLoginAt
    OR d.claimed_at > $lastLoginAt
    OR EXISTS (
      SELECT 1 FROM delivery_notes dn
      WHERE dn.delivery_id = d.id AND dn.created_at > $lastLoginAt
    )
  )
```

---

## Error Response Format

All errors follow a consistent shape:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "At least one recipient is required.",
    "field": "recipientIds"
  }
}
```

**Standard error codes**:
| Code | HTTP Status | Meaning |
|------|-------------|---------|
| `UNAUTHORIZED` | 401 | Not logged in or session expired |
| `FORBIDDEN` | 403 | Insufficient role/permissions |
| `NOT_FOUND` | 404 | Resource not found or not in user's company |
| `VALIDATION_ERROR` | 422 | Invalid input |
| `CONFLICT` | 409 | Duplicate (e.g., email already exists, ticket already claimed) |
| `INTERNAL_ERROR` | 500 | Server error |

---

## Endpoint Summary

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/api/deliveries/init` | Receiver+ | Generate ticket number, create skeleton |
| PUT | `/api/deliveries/:id/submit` | Receiver (owner) | Complete and send ticket |
| GET | `/api/deliveries` | Any | Dashboard list (paginated, filterable) |
| GET | `/api/deliveries/:id` | Any | Ticket detail |
| DELETE | `/api/deliveries/:id` | Admin | Delete ticket |
| POST | `/api/deliveries/:id/claim` | Buyer+ (recipient) | Claim ticket |
| POST | `/api/deliveries/:id/reject` | Buyer+ (recipient) | Reject ticket |
| POST | `/api/deliveries/:id/notes` | Any | Add note |
| POST | `/api/upload/image` | Any | Upload photo |
| POST | `/api/upload/scan` | Any | Upload scanned PDF |
| GET | `/api/users` | Any / Admin | Search users / manage users |
| POST | `/api/users` | Admin | Create user |
| PATCH | `/api/users/:id` | Admin | Update user |
| GET | `/api/groups` | Any | List groups |
| POST | `/api/groups` | Admin | Create group |
| PATCH | `/api/groups/:id` | Admin | Update group |
| DELETE | `/api/groups/:id` | Admin | Delete group |
| GET | `/api/shippers` | Any | List shippers |
| POST | `/api/shippers` | Admin | Create shipper |
| PATCH | `/api/shippers/:id` | Admin | Update shipper |
| DELETE | `/api/shippers/:id` | Admin | Delete shipper |
| GET | `/api/company` | Admin | Get company settings |
| PATCH | `/api/company` | Admin | Update company settings |
| GET | `/api/notifications/count` | Any | Notification badge count |
