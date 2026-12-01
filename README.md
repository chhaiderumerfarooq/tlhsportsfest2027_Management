# TLH Sports Fest 2027 — Management Dashboard

Live: https://chhaiderumerfarooq.github.io/tlhsportsfest2027_Management/

A static page for the registration team to review registrations. It uses the same Apps Script backend as the public form ([tlhsportsfest2027](https://github.com/chhaiderumerfarooq/tlhsportsfest2027), `backend/Admin.js`).

## Adding a user
In the registration Google Sheet, open the **Users** tab and add a row:

| Username | Password | Name | Role | Active | Last Login |
|---|---|---|---|---|---|
| ali | (type a password) | Ali Raza | Verifier | TRUE | (filled automatically) |

- **Password:** type it in plain text and give it to the person. It is replaced with an encrypted hash right away, so it can't be read back. To reset a password, type a new one over the hash.
- **Role:**
  - `Super Admin`: everything below, plus **edit any registration detail** (✎ Edit details on each card) and the **⚙ Event Settings** tab (event name, open/close, deadlines, bank details, and the full games list)
  - `Admin`: review registrations and see the Activity Log
  - `Verifier`: review registrations
  - `Viewer`: read-only
- **Active:** set to `FALSE` to block an account. Any session it has open ends on its next request.
- After 5 wrong passwords the account is locked for 15 minutes. Sessions last 6 hours.

## Reviewing a registration
- Each card shows the payment proof and every player's CNIC/B-Form image. Click an image to open it full size; you can rotate and zoom, and the ← → keys move through the documents.
- Mark **Payment** and **ID / CNIC** as Verified or Rejected. Clicking the same choice again undoes it. **Approve both** verifies both at once.
- These columns are kept in sync in the Sheet: `Payment Check`, `ID Check`, `Reviewed By`, `Reviewed At`, `Admin Notes`, and the overall `Verification Status`.
- Players older than the age limit for their group are flagged in red.
- Every login and every change is recorded in the **Logs** tab (Admin accounts also see it in the dashboard).
