# Feature: Invoice Approval and Sending

**Feature ID:** 12
**Branch pattern:** `feature/12-invoice-approval-sending`
**Status:** Draft
**Created:** 2026-11-28
**Input:** After generation the project manager reviews each invoice and approves it; then the accounting clerk sends it to the customer (normally by email) and the invoice becomes invoiced and locked.
**Depends on:** [Feature 10 — Invoice Maintenance](feature-10-invoice-maintenance.md), [Feature 11 — Invoice Generation](feature-11-invoice-generation.md)

---

## User Stories

### US-12.1: Review and approve an invoice

**As a** project manager
**I want to** look at the invoice for my project and approve it or send it back with comments
**So that** I confirm it matches the work we did before the customer sees it

**Priority:** P1
**Independent test:** Approve a pending invoice; its status becomes APPROVED
**Acceptance scenarios:** see ### US-12.1 under Gherkin AC

### US-12.2: Send an invoice to the customer

**As a** an admin (accounting clerk)
**I want to** email approved invoices to the project's invoice recipient with one button, or print them to mail
**So that** customers receive them quickly and they do not get lost

**Priority:** P1
**Independent test:** Send an approved invoice; the customer's contact is emailed a PDF and the invoice becomes INVOICED
**Acceptance scenarios:** see ### US-12.2 under Gherkin AC

### US-12.3: Send all approved invoices at once

**As a** an admin
**I want to** send every approved invoice in one action
**So that** billing day takes minutes

**Priority:** P2
**Independent test:** Send All sends every APPROVED invoice and reports successes and failures
**Acceptance scenarios:** see ### US-12.3 under Gherkin AC

### US-12.4: See what is still waiting

**As a** an admin or owner
**I want to** see invoices waiting for approval and who must approve them
**So that** nothing is forgotten

**Priority:** P2
**Independent test:** The waiting list shows pending invoices with the responsible manager and age
**Acceptance scenarios:** see ### US-12.4 under Gherkin AC

### US-12.5: Resend an invoice

**As a** an admin
**I want to** send an invoiced invoice again, or print another copy
**So that** customers who lose it can get it again

**Priority:** P3
**Independent test:** Resend an invoice; the customer is emailed again; the invoice is unchanged
**Acceptance scenarios:** see ### US-12.5 under Gherkin AC

---

## Requirements

### Functional Requirements

**Approval**

- **FR-001**: A project manager MUST see the `PENDING` invoices for projects they manage, with all lines, totals, and the source time and expenses behind them.
- **FR-002**: Approving an invoice MUST set its status to `APPROVED` and record who and when. The manager is saying "yes, that looks like what we did."
- **FR-003**: A manager MAY instead **send an invoice back** with a comment. The invoice stays `PENDING` with the comment visible to the admin, who corrects it (Feature 10) or voids and regenerates it. Approval is then asked again.
- **FR-004**: A project manager MUST NOT approve invoices for projects they do not manage. `OWNER` MAY approve any invoice.
- **FR-005**: Any later change to an `APPROVED` invoice sets it back to `PENDING` (Feature 10).

**Sending**

- **FR-006**: Only `APPROVED` invoices MAY be sent. Only `ADMIN` and `OWNER` MAY send.
- **FR-007**: The normal method is **email**: the system MUST email a PDF of the invoice to the project's **invoice recipient** (Feature 6). The email MUST come from the company address, have a clear subject with invoice number and project, and MAY attach receipts for expense lines.
- **FR-008**: The system MUST also support **print**: the clerk can download or print the PDF to mail it to the customer's address (customers may prefer paper).
- **FR-009**: A project with no invoice recipient email MUST NOT be emailed; the clerk is told and can print instead.
- **FR-010**: When an invoice is sent successfully the system MUST set the status to `INVOICED`, record the **sent date**, the **method** (`EMAIL` or `MAIL`), who sent it, and set the status of all of its time entries to `INVOICED` and its expenses to `INVOICED`.
- **FR-011**: If email sending fails the invoice MUST stay `APPROVED`, the error MUST be shown, and the clerk MAY retry.
- **FR-012**: An `INVOICED` invoice is locked (Feature 10).

**Batch and visibility**

- **FR-013**: The **Send All** action MUST send every `APPROVED` invoice, continue after a failure, and report each result.
- **FR-014**: The system MUST show what is still waiting: `PENDING` invoices (who must approve) and `APPROVED` invoices (ready to send), so nobody has to look around. An admin MAY remind a manager by email from this list.
- **FR-015**: **Resend** MUST email or print the same stored invoice again and record it in the send history without changing the invoice.

---

## Assumptions

- The client currently mails or faxes invoices and they get lost; email is the goal.
- Customers differ in how they handle invoices: the contact on the project usually passes it to their accountant, so we send to that contact. Whether a customer signs or approves on their side is outside the system.
- The system does not record payment received in this version.
- Invoice date is the date of generation; the date sent may be later. Due date stays as calculated from the invoice date.
- A reminder email to managers about pending invoices is allowed but the client did not request a schedule.

---

## Edge Cases

- Send a `PENDING` invoice → `ConflictError` (must be approved first)
- Approve an invoice that is already approved or invoiced → no change
- Project without an invoice recipient email → cannot email
- Email provider fails → invoice stays `APPROVED`
- Manager approves another manager's invoice → `NotFoundError`
- Team member tries to send → `NotAuthorizedError`

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: No invoice can reach INVOICED without being APPROVED first
- **SC-003**: Every sent invoice records date, method, and sender
- **SC-004**: After sending, the PDF the customer received can always be reproduced exactly

---

## Data Ownership & Isolation

- Managers see only their projects' invoices. Admin and owner see all.
- Send history belongs to the invoice and cannot be edited.

---

## Key Entities

- **Invoice Approval**: who approved or sent the invoice back, when, and the comment
- **Invoice Send Record**: one send or resend of an invoice: date, method, recipient, who, and result

---

## Data Model Requirements

### `invoices` table

Owned by [Feature 10](feature-10-invoice-maintenance.md). Fields this feature changes:

| Field | Type | Rules |
|---|---|---|
| `invoice_id` | Integer | Existing invoice |
| `status` | String | `PENDING` references `APPROVED` (project manager or `OWNER`) references `INVOICED` (after a successful send); locked once `INVOICED` |
| `approved_by` | Integer | References `employees.employee_id` |
| `approved_at` | DateTime | Set on approval |

### `invoice_sends` table

| Field | Type | Rules |
|---|---|---|
| `send_id` | Integer | Required, unique; assigned automatically, never changes |
| `invoice_id` | Integer | References `invoices.invoice_id` |
| `sent_at` | DateTime | Required |
| `method` | String | `EMAIL` / `PRINT` |
| `recipient` | String | Invoice recipient email |
| `sent_by` | Integer | References `employees.employee_id` |
| `result` | String | `SENT` / `FAILED` |

---

## Gherkin AC

### US-12.1 — Review and approve an invoice

#### Scenario: Manager approves

- **Given** pending invoice "INV-000012" for a project managed by "Cole"
- **When** Cole approves it
- **Then** the status is APPROVED
- **And** Cole and the time are recorded

#### Scenario: Manager sends an invoice back

- **Given** pending invoice "INV-000012" has a wrong description
- **When** Cole sends it back with comment "Fix description"
- **Then** the invoice stays PENDING
- **And** the admin sees the comment

#### Scenario: Manager cannot approve another project's invoice

- **Given** an invoice belongs to a project Cole does not manage
- **When** Cole tries to approve it
- **Then** the system returns `NotFoundError`

### US-12.2 — Send an invoice to the customer

#### Scenario: Admin emails an approved invoice

- **Given** "INV-000012" is APPROVED and the project invoice recipient is "dana@northwind.com"
- **When** the admin selects Send by Email
- **Then** an email with the PDF is sent to "dana@northwind.com"
- **And** the invoice is INVOICED with sent date, method EMAIL, and sender
- **And** its time entries and expenses are INVOICED

#### Scenario: Pending invoice cannot be sent

- **Given** "INV-000013" is PENDING
- **When** the admin tries to send it
- **Then** the system gives a conflict error

#### Scenario: Failed email keeps the invoice approved

- **Given** "INV-000012" is APPROVED and the email service fails
- **When** the admin sends it
- **Then** the invoice stays APPROVED
- **And** the error is shown

#### Scenario: Admin prints instead of emailing

- **Given** "INV-000012" is APPROVED and the project has no recipient email
- **When** the admin chooses Print and Mark as Mailed
- **Then** a PDF is produced
- **And** the invoice is INVOICED with method MAIL

### US-12.3 — Send all approved invoices at once

#### Scenario: Send All reports each result

- **Given** 3 invoices are APPROVED and one email fails
- **When** the admin selects Send All
- **Then** 2 invoices become INVOICED
- **And** 1 stays APPROVED
- **And** the result lists all three outcomes

### US-12.4 — See what is still waiting

#### Scenario: Waiting list shows who must act

- **Given** 2 invoices are PENDING for manager "Cole" and 1 is APPROVED
- **When** the admin opens the waiting list
- **Then** the 2 pending invoices show Cole and their age
- **And** the approved one is shown as ready to send

### US-12.5 — Resend an invoice

#### Scenario: Resend does not change the invoice

- **Given** "INV-000010" is INVOICED
- **When** the admin resends it
- **Then** the customer receives the same PDF again
- **And** a second send record is added
- **And** the invoice is unchanged
