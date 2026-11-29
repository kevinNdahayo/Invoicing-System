# Feature: Invoice Maintenance

**Feature ID:** 10
**Branch pattern:** `feature/10-invoice-maintenance`
**Status:** Draft
**Created:** 2026-11-28
**Input:** Look at, find, and edit invoices. Invoices can be changed while they are still pending or approved, are locked once invoiced, and are corrected afterwards only with credits on a later invoice.
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md), [Feature 3 — Customer Maintenance](feature-03-customer-maintenance.md), [Feature 6 — Project Maintenance](feature-06-project-maintenance.md), [Feature 11 — Invoice Generation](feature-11-invoice-generation.md)

---

## User Stories

### US-10.1: Find and view invoices

**As a** an owner, admin, or project manager
**I want to** search invoices by number, customer, project, status, and date and open one
**So that** I can answer any question about what we billed

**Priority:** P1
**Independent test:** Search by customer; all of its invoices are listed. Open one to see header, lines, and totals
**Acceptance scenarios:** see ### US-10.1 under Gherkin AC

### US-10.2: Edit a pending invoice

**As a** an admin or owner
**I want to** change description, quantity, rate, terms, and lines on an invoice that is not yet invoiced
**So that** the invoice is right before it goes to the customer

**Priority:** P1
**Independent test:** Change terms from 30 to 15; the due date is recalculated
**Acceptance scenarios:** see ### US-10.2 under Gherkin AC

### US-10.3: Add a manual line or a credit

**As a** an admin or owner
**I want to** add a line (including a negative amount) to an invoice that is not yet invoiced
**So that** I can give a discount, refund, or write off hours

**Priority:** P1
**Independent test:** Add a line "Goodwill discount" of -500.00; the total goes down by 500
**Acceptance scenarios:** see ### US-10.3 under Gherkin AC

### US-10.4: Remove a line or void an invoice

**As a** an admin or owner
**I want to** remove a line or void a whole invoice that is not yet invoiced
**So that** the underlying time and expenses become available to invoice again

**Priority:** P2
**Independent test:** Void a pending invoice; its time returns to Approved and can be invoiced again
**Acceptance scenarios:** see ### US-10.4 under Gherkin AC

### US-10.5: Correct an invoiced invoice with a credit

**As a** an admin or owner
**I want to** credit amounts on a later invoice when an invoiced invoice was wrong
**So that** accounting history is never changed

**Priority:** P2
**Independent test:** Add a negative line on the next invoice referring to the earlier invoice number
**Acceptance scenarios:** see ### US-10.5 under Gherkin AC

---

## Requirements

### Functional Requirements

**Invoice record**

- **FR-001**: An **invoice** MUST have an **invoice number** (unique, assigned in order, never reused or changed — this is how we and the customer's accountant talk about it), an **invoice date**, **payment terms** (15 or 30 days), a **due date** (invoice date + terms), a **customer**, a **project**, a **status**, and lines.
- **FR-002**: Invoices MUST copy at creation the company header and remit-to information (Feature 2), the customer name, customer number and mailing address, the project name, description, and sponsor, and the invoice recipient email, so later changes do not alter an existing invoice.
- **FR-003**: An invoice has a **status**: `PENDING` (created, waiting for project manager approval), `APPROVED` (project manager said it looks right), and `INVOICED` (sent to the customer). There is no draft status.
- **FR-004**: Each invoice is for **one project** of one customer, because different projects may go to different people.
- **FR-005**: An invoice MUST show a **total** = sum of all line totals (services + expenses, including negative lines).

**Lines**

- **FR-006**: An **invoice line** has a **type** (`SERVICE` or `EXPENSE`), a **date** (or period for services), a **description**, a **quantity**, a **rate**, and a **total** = quantity × rate (rounded to cents). One structure covers both: for services the quantity is hours, for expenses it is a count (usually 1).
- **FR-007**: A line total MAY be negative (credit, refund, or discount). The invoice total MAY NOT be negative; if it would be, the system MUST warn and require an admin or owner to confirm.
- **FR-008**: Lines created from time or expenses keep a link to those source entries so it is always possible to see which time and expenses are behind a line.

**Editing**

- **FR-009**: An invoice MAY only be edited while it is `PENDING` or `APPROVED`. Editing an `APPROVED` invoice MUST set it back to `PENDING` so the manager approves again.
- **FR-010**: An admin or owner MAY change: payment terms (the due date recalculates), the description, quantity and rate of a line, and MAY add or remove lines.
- **FR-011**: Changing a quantity or rate on a line created from time MUST be recorded (who, when, old and new value, reason) and the source time entries are left unchanged.
- **FR-012**: An `INVOICED` invoice is **locked**: nothing on it MAY be changed or deleted by anyone. This is an accounting rule — history is never rewritten.

**Credits and voiding**

- **FR-013**: A mistake or discount on an `INVOICED` invoice MUST be fixed by a **credit line** (negative amount) on a later invoice for the same project, with a description that refers to the original invoice number.
- **FR-014**: A `PENDING` or `APPROVED` invoice MAY be **voided** by an admin or owner with a reason. Voiding MUST release its time entries back to `APPROVED` and its expenses back to `ENTERED` so they can be invoiced again. A voided invoice number MUST stay in the list as `VOID`; numbers are not reused.
- **FR-015**: A removed line MUST also release its source time or expenses.
- **FR-016**: If the customer is unhappy with the hours, the client wants a way to put a **negative charge** on the service lines; the owner MAY also bill a customer nothing for a project by giving a discount line equal to the total.

**Viewing and printing**

- **FR-017**: The invoice MUST be viewable on screen and printable/downloadable as a **PDF** in the standard layout shown in Section 6 of the overview.
- **FR-018**: `PROJECT_MANAGER`s MAY view invoices for their own projects. `TEAM_MEMBER`s MUST NOT see invoices.
- **FR-019**: The invoice list MUST filter by customer, project, status, date range, and invoice number and show totals.

---

## Assumptions

- The client currently writes invoices in Word by copying the previous invoice. This system replaces that with generated invoices that can still be adjusted.
- Discounts are not a percentage feature. A discount is simply a negative line or a lower rate ("I just need a way to put a negative charge in").
- Payments and collections (receiving money, aging) are not described by the client and are outside this version.
- Invoice numbers are numeric and count up (e.g. INV-000001); the format was not specified.
- Taxes are not mentioned and are not calculated.

---

## Edge Cases

- Edit an `INVOICED` invoice → `ConflictError`
- Delete an `INVOICED` invoice → `ConflictError`
- Terms other than 15 or 30 → `ValidationError`
- Quantity or rate with more than 2 decimals → `ValidationError`
- Invoice total would be negative → warning and confirmation
- Credit line referring to an invoice number that does not exist for the customer → `ValidationError`
- Project manager opens another manager's invoice → `NotFoundError`

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: An invoiced invoice is bit-for-bit identical every time it is opened or printed
- **SC-003**: Invoice numbers are unique and never reused, even for voided invoices
- **SC-004**: Line totals always equal quantity × rate; invoice total always equals the sum of its lines

---

## Data Ownership & Isolation

- Invoices belong to the customer and project they were created for.
- Admin and owner can see and edit all. Project managers only see their own projects' invoices.

---

## Key Entities

- **Invoice**: a bill to a customer for one project: number, date, terms, due date, status, header copies, total
- **Invoice Line**: one line on an invoice: type, date/period, description, quantity, rate, total, links to its source time or expense

---

## Data Model Requirements

### `invoices` table

Sheet: **Invoice**. Company, customer and project header data are copied on creation.

| Field | Type | Rules |
|---|---|---|
| `invoice_id` | Integer | Required, unique; assigned automatically, never changes |
| `number` | String | Unique; counts up (e.g. `INV-000001`) |
| `date` | Date | Required |
| `term` | Integer | 15 or 30; copied from the customer |
| `due_date` | Date | `date` + `term` days |
| `customer_id` | Integer | References `customers.customer_id` |
| `project_id` | Integer | References `projects.project_id` |
| `period_start` | Date | Billing period start |
| `period_end` | Date | Billing period end |
| `status` | String | `PENDING` / `APPROVED` / `INVOICED` / `VOID`; `INVOICED` is locked |
| `total` | Decimal | Sum of line totals |
| `approved_by` | Integer | References `employees.employee_id`; set by [Feature 12](feature-12-invoice-approval-sending.md) |
| `approved_at` | DateTime | Set by [Feature 12](feature-12-invoice-approval-sending.md) |

### `invoice_line_items` table

Sheet: **Inline Item**. One structure for services and expenses: quantity × rate = total.

| Field | Type | Rules |
|---|---|---|
| `line_item_id` | Integer | Required, unique; assigned automatically, never changes |
| `invoice_id` | Integer | References `invoices.invoice_id` |
| `type` | String | `SERVICE` / `EXPENSE` |
| `date` | Date | Expense date, or period end for a service line |
| `description` | String | Role name (service) or expense description |
| `quantity` | Decimal | Hours (service) or count (expense) |
| `rate` | Decimal | Project role rate (service) or unit amount (expense); negative for a credit |
| `total` | Decimal | `quantity` × `rate` |

---

## Gherkin AC

### US-10.1 — Find and view invoices

#### Scenario: Search by customer

- **Given** customers "Northwind" and "Contoso" each have invoices
- **When** an admin searches for customer "Northwind"
- **Then** only Northwind invoices are listed with their totals

#### Scenario: Project manager only sees their own projects' invoices

- **Given** an invoice exists for a project the manager does not manage
- **When** the manager opens it
- **Then** the system returns `NotFoundError`

### US-10.2 — Edit a pending invoice

#### Scenario: Admin changes the terms

- **Given** pending invoice "INV-000012" dated 12-16 with terms 30
- **When** the admin changes the terms to 15
- **Then** the due date becomes 12-31

#### Scenario: Editing an approved invoice sends it back for approval

- **Given** invoice "INV-000012" is APPROVED
- **When** the admin changes a line description
- **Then** the invoice status is PENDING

#### Scenario: Invoiced invoice is locked

- **Given** invoice "INV-000010" is INVOICED
- **When** the admin tries to change any line
- **Then** the system gives a conflict error

### US-10.3 — Add a manual line or a credit

#### Scenario: Admin adds a discount line

- **Given** pending invoice "INV-000012" has a total of 7500.00
- **When** the admin adds a SERVICE line "Goodwill discount" with quantity 1 and rate -500.00
- **Then** the line total is -500.00
- **And** the invoice total is 7000.00

#### Scenario: Invoice total cannot silently go negative

- **Given** pending invoice total is 300.00
- **When** the admin adds a line of -500.00
- **Then** the system warns the total would be negative and asks for confirmation

### US-10.4 — Remove a line or void an invoice

#### Scenario: Voiding releases time

- **Given** pending invoice "INV-000012" has a line made from 60 approved hours
- **When** the admin voids it with reason "Wrong project"
- **Then** the invoice status is VOID
- **And** the 60 hours are APPROVED again and can be invoiced
- **And** number "INV-000012" is not reused

#### Scenario: Removing a line releases its expenses

- **Given** a pending invoice has an expense line
- **When** the admin removes that line
- **Then** the expense is ENTERED again

#### Scenario: Invoiced invoice cannot be voided

- **Given** "INV-000010" is INVOICED
- **When** the admin tries to void it
- **Then** the system gives a conflict error

### US-10.5 — Correct an invoiced invoice with a credit

#### Scenario: Credit goes on the next invoice

- **Given** "INV-000010" was INVOICED with 10 hours too many at 125.00
- **When** the admin adds a line "Credit for INV-000010: 10 hours" of -1250.00 to the next pending invoice for the project
- **Then** the next invoice total is reduced by 1250.00
- **And** "INV-000010" is unchanged
