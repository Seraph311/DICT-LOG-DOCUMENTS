# Front Desk Manual

Role: `front_desk`. Front desk accounts can create and maintain visitor logs but
cannot access dashboards, CSM summaries/comments, exports, imports, user/lookup
administration, or the audit log.

## Signing in and out

1. Click **Staff Login** in the top bar or open `/login`.
2. Enter the username and password provided by the administrator.
3. Click **Sign in**. Front desk accounts are taken to `/visitors`.
4. To sign out, click **Log out** in the top bar. The session cookie is cleared.

After too many sign-in attempts (the limit is 10 per 15 minutes per IP address),
login is temporarily limited. Ask the administrator if you do not have an account
or need a password reset (the reset is currently performed through the
administrator API; see the administrator manual).

## Recording a new visitor

1. On the **Visitor Log** page, use the **New visitor entry** form.
2. **Date** is fixed to today for front desk accounts. If you need to record an
   earlier date, ask an administrator.
3. Enter **Name**, **Gender**, **Purpose**, optional **Describe the purpose** (shown
   when Purpose is **Others**), and **Contact number** (`09XXXXXXXXX` or
   `+639XXXXXXXXX`).
4. Click **Save** or press Enter. The form clears after a successful save and a
   green confirmation appears.
5. The system records **Time In** automatically as the current server time. You
   cannot enter or edit the Time In value from a front desk account.

If validation fails, red messages appear under the affected fields. If a network or
server error occurs, a red alert appears at the top of the form.

## Finding visitor records

The **Visitor records** table lists active records by default, newest visit date
and newest ID first.

- **Search by name** — type part of a name; results update after a short pause.
- **From / To** — filter by visit date range.
- **Purpose** — filter by purpose (the filter list is the fixed basic purpose list
  in the current frontend; newly added purposes may not appear in this dropdown
  even though they can be selected in the entry form).
- **Show voided** — include voided records in the results.
- **Still inside** — show only non-voided records with a Time In and no Time Out.
- **Reset filters** — clear all filters.
- Use **Previous** / **Next** to move through pages (25 records per page).

Columns show date, name, gender, purpose (and description), contact number, Time In,
Time Out, computed duration, status, and actions. Status labels:

- **Inside** — has Time In, no Time Out, not voided.
- **Left** — has Time Out, not voided.
- **Legacy** — no Time In recorded (for example imported/older rows), not voided.
- **Voided** — voided record.

Duration is computed from Time In to Time Out (or to the current time while the
visitor is still inside).

## Editing a record

1. Click **Edit** on a row (disabled for voided rows).
2. Change name, gender, purpose/purpose description, or contact number in the
   dialog.
3. Click **Save changes**. Press Escape or click outside the dialog to cancel.

Front desk accounts cannot change the visit date or Time In/Time Out. If you
attempt to change the date through the form, the system does not show date/time
inputs for front desk and the API rejects date changes. Contact an administrator for
date or timestamp corrections.

## Voiding a record

1. Click **Void** on an active row.
2. Confirm the browser prompt. Optionally the API accepts a reason, but the front
   desk UI currently sends no reason.
3. The record stays in the table with a **Voided** badge. Voided records cannot be
   edited, timed out, or voided again.

Prefer voiding over leaving an incorrect record active. There is no delete action.

## Timing out a visitor without a survey

Use this only when a visitor leaves without completing the CSM survey.

1. On an active row with no Time Out, click **Time out without survey**.
2. Enter a short **reason** (required, up to 200 characters).
3. Click **Confirm**. The record is closed with Time Out set to now, recorded as a
   staff closure, and marked as not having completed the survey.

The reason is stored in `close_reason` and included in the audit log. A visitor
cannot be timed out without a survey through the public page; this staff action is
the controlled exception.

## Public Time Out assistance

Visitors can use the public landing page themselves to time out and complete the
CSM survey. If they need help:

- Remind them that the name and contact number must match their Time In entry.
- The public Time Out requires a completed survey.
- If the system returns the generic "could not find an open visit" message, check
  the staff table for their open visit, verify the spelling/number, and make sure
  the visit date is today.
- If the visit was already closed or voided, the public flow will not close it
  again.

## What front desk cannot do

- View dashboards, CSM summaries/comments, forecast, exports, or audit log.
- Import CSV files.
- Create or edit user accounts and lookups.
- Backdate a visit or correct Time In/Time Out.
- Permanently delete a record.
