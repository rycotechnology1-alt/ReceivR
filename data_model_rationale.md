# Data Model — Design Rationale

The Prisma schema is at [schema.prisma](file:///c:/Repos/Receiver-Tracking/prisma/schema.prisma). Below are the non-obvious decisions and why they were made.

---

## Ticket Number Generation

The `Company` table has a `ticketCounter` field. When a receiver creates a ticket, the API will:

```sql
-- Atomic increment, returns the new counter value
UPDATE companies SET ticket_counter = ticket_counter + 1 WHERE id = $1 RETURNING ticket_counter;
```

Then format: `${company.ticketPrefix}-${counter.toString().padStart(7, '0')}`

> [!IMPORTANT]
> This must be done in a transaction to prevent duplicate ticket numbers under concurrent submissions. Prisma's `$transaction` with the raw SQL above handles this cleanly.

**Why not a Postgres SEQUENCE?** Sequences are global, not company-scoped. A counter on the Company row gives per-tenant isolation and lets each company have its own prefix.

---

## Shipper "Other" Pattern

Two fields on `Delivery`:
- `shipperId` → FK to `Shipper` table (null when "Other" or not selected)
- `shipperCustom` → free-text string (only populated when "Other" is selected)

**At the API layer**, the logic is:
- If user selects a shipper from the list → set `shipperId`, leave `shipperCustom` null
- If user selects "Other" and types a name → set `shipperCustom`, leave `shipperId` null
- If user skips shipper entirely → both null

**For display**, the query resolves: `shipper?.name ?? shipperCustom ?? "N/A"`

---

## Claiming vs. Rejection

**Claiming** sets three things atomically:
1. `Delivery.status` → `CLAIMED`
2. `Delivery.claimedById` → the buyer's user ID
3. `Delivery.claimedAt` → current UTC timestamp
4. Creates a `DeliveryNote` with `isClaimant = true`

**Rejection** does one thing:
- Deletes the buyer's `DeliveryRecipient` row (hard delete, per the brief)
- No status change, no notification

The denormalized `claimedById` and `claimedAt` on `Delivery` exist so the dashboard can display the claiming party column without joining through `DeliveryNote`. The `isClaimant` flag on `DeliveryNote` marks which note was the claim note for the detail view.

---

## `emailSent` Flag

The brief says: "If email send fails, ticket is still saved" and "Failed sends should be logged for admin visibility."

Rather than a separate email log table (overkill for MVP), a boolean `emailSent` on `Delivery` tracks success. Admins can filter `emailSent = false` to find failures. A background retry job can re-attempt unsent emails.

---

## User Soft Deactivation

`isActive` on `User` defaults to `true`. When an admin deactivates a user:
- The user can no longer log in (checked in the auth layer, not the DB)
- Their historical tickets, notes, and claims are preserved
- Their name still appears on past deliveries

**Why not hard delete?** Deleting a user would orphan or cascade-delete their delivery records, destroying audit history.

---

## Indexes

| Index | Purpose |
|---|---|
| `users(companyId)` | Base tenant scoping for all user queries |
| `users(companyId, lastName, firstName)` | Recipient search dropdown |
| `users(companyId, groupId)` | Recipient search by group/division |
| `deliveries(companyId, status)` | Dashboard filter: show unclaimed tickets |
| `deliveries(companyId, createdAt)` | Dashboard sort: newest first (default) |
| `deliveries(companyId, receiverId)` | Dashboard filter: by receiver |
| `deliveries(companyId, claimedById)` | Dashboard filter: by claiming party |
| `delivery_recipients(userId)` | "Sent to me" filter for buyers |
| `delivery_notes(deliveryId)` | Load notes for ticket detail page |

All dashboard-facing indexes are compound with `companyId` first for tenant isolation.

---

## Delete Behavior (onDelete)

| Relationship | onDelete | Why |
|---|---|---|
| Company → Users, Groups, Shippers, Deliveries | `Cascade` | Deleting a company removes all its data |
| User → Deliveries (as receiver) | `Restrict` | Cannot delete a user who has created deliveries |
| User → Deliveries (as claimer) | `SetNull` | Deactivated claimer — delivery persists, claim reference nulled |
| User → DeliveryNote (as author) | `Restrict` | Cannot delete a user who has authored notes |
| User → DeliveryRecipient | `Cascade` | If user is deleted, remove them from recipient lists |
| Shipper → Deliveries | `SetNull` | Deleted shipper — delivery persists, shipper reference nulled |
| Group → Users | `SetNull` | Deleted group — users persist, group reference nulled |

---

## What's NOT in the Schema (by design)

| Omitted | Reason |
|---|---|
| NextAuth Session/Account tables | Using JWT strategy with credentials provider — no DB sessions needed |
| Email template storage | MVP uses a single hardcoded email template. Not configurable. |
| Audit log table | Overkill for MVP. Can be added later. |
| File/attachment table | MVP supports exactly 1 photo + 1 scan per delivery, stored as URLs on the Delivery row. A normalized attachments table is a post-MVP enhancement. |
| Notification table | In-app notifications (§4H) can be derived from query: "deliveries where I'm a recipient AND activity occurred after my last login." No separate notification table needed for MVP. |

---

## Open Decision

> [!IMPORTANT]
> **In-app notification tracking**: The schema doesn't include a `lastLoginAt` field on User. If you want the in-app notification badge ("new activity since last visit"), we need either:
> - A `lastLoginAt` timestamp on User (simple, slightly imprecise)
> - A `lastSeenAt` timestamp on DeliveryRecipient (per-ticket read tracking — more complex but more accurate)
>
> **Recommendation**: Add `lastLoginAt` on User for MVP. It's one field and covers the use case.
