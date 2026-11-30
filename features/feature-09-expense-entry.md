# Feature: Expense Entry

**Feature ID:** 9\
**Branch pattern:** `feature/09-expense-entry`\
**Status:** Draft\
**Created:** 2026-11-28\
**Input:** Record project expenses with receipts so they can be billed on the next invoice.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md), [Feature 6 — Project Maintenance](feature-06-project-maintenance.md)

---

## User Stories

### US-9.1: Enter an expense

**As a** team member, project manager, or admin
**I want to** enter an expense for a project with date, description, amount, and a receipt
**So that** money we spent on behalf of the project is billed to the customer\
**Priority:** P1\
**Independent test:** Enter a 240.00 flight on "Web Portal" with a PDF receipt; it is listed as ENTERED and the receipt opens from it\
**Acceptance Scenarios:** see ### US-9.1 under Gherkin AC

### US-9.2: Change or delete an expense

**As a** the person who entered it (or admin)
**I want to** correct or remove an expense before it is invoiced
**So that** mistakes can be fixed\
**Priority:** P1\
**Independent test:** Change the unit amount of an ENTERED expense; the new total is shown. Try to change an INVOICED expense; it is rejected\
**Acceptance Scenarios:** see ### US-9.2 under Gherkin AC

### US-9.3: Enter recurring cloud charges

**As an** admin (accounting clerk)
**I want to** enter cloud service charges for a project every month
**So that** they are billed monthly as agreed in the contract\
**Priority:** P2\
**Independent test:** Enter a 1,200.00 cloud charge on Web Portal, then generate invoices; the invoice has an expense line of 1,200.00\
**Acceptance Scenarios:** see ### US-9.3 under Gherkin AC

### US-9.4: Mark an expense as not billable

**As a** project manager or admin
**I want to** mark an expense as not billable to the customer
**So that** mistakes we caused are absorbed, not billed\
**Priority:** P2\
**Independent test:** Mark an expense not billable with a reason, then generate invoices; the expense is not on the invoice and is still listed on the project\
**Acceptance Scenarios:** see ### US-9.4 under Gherkin AC

---

## Functional Requirements

**Expense record**

- **FR-001:** An **expense** MUST have a **project**, a **date**, a **description**, a **quantity** (default 1; could be more than one of the same thing), a **unit amount**, and a **total** (quantity × unit amount, rounded to cents).
- **FR-002:** An expense MAY have one or more **receipts or documents** attached (image or PDF, up to 10 MB each). Receipts SHOULD be required for any expense of 25.00 or more (limit set by admin).
- **FR-003:** An expense MUST be entered on an `ACTIVE` project; the person entering MUST be assigned to the project, or be an `ADMIN`.
- **FR-004:** An expense MUST record who entered it and when.
- **FR-005:** An expense has a **status**: `ENTERED`, `INVOICED`. It MUST NOT be changed or deleted by anyone once `INVOICED`.
- **FR-006:** An expense is **billable** by default. It MAY be marked **not billable** by the project manager or admin with a reason; a not-billable expense is never put on an invoice.

**Billing rules**

- **FR-007:** Expenses MUST be passed to invoices at cost; the system does not add a markup.
- **FR-008:** Billing timing follows the contract: normally expenses go on the next invoice created after they are entered. Cloud charges MAY be entered and billed monthly.
- **FR-009:** Expenses MUST be shown on the invoice as separate expense lines with date, description, and amount (Feature 11).

**Review**

- **FR-010:** Entered expenses MUST appear on the pending invoice (Feature 11) so the project manager can review them when approving the invoice (Feature 12).
- **FR-011:** Expenses MUST NOT need a separate approval before invoicing.

**Who can do what**

- **FR-012:** A `TEAM_MEMBER` or `PROJECT_MANAGER` MAY enter expenses on their own projects and change their own until invoiced.
- **FR-013:** `ADMIN` MAY enter or correct expenses on any project (the accounting clerk may enter expenses they paid, for example cloud services).
- **FR-014:** `ADMIN` MAY do anything with expenses.

---

## Assumptions

- **A-1:** Expenses have no type field; the description says what was bought.
- **A-2:** Billable expenses are billed at what we spent on the customer's behalf.
- **A-3:** A surprise charge caused by our mistake is marked not billable or credited on a later invoice (Feature 10).
- **A-4:** All amounts are in US dollars.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Quantity or unit amount of 0 or less. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-001 |
| EC-2 | Description or date left blank. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-001 |
| EC-3 | An expense of 25.00 or more is saved without a receipt. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-002 |
| EC-4 | Receipt is not an image or PDF, or is larger than 10 MB. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-002 |
| EC-5 | The project is not `ACTIVE`. | Rejected as an invalid status transition (409 Conflict). | FR-003 |
| EC-6 | A team member enters an expense on a project they are not assigned to. | Returns 404 Not Found. | FR-003 |
| EC-7 | Changing or deleting an `INVOICED` expense. | Rejected as an invalid status transition (409 Conflict). | FR-005 |
| EC-8 | A team member tries to mark an expense not billable. | Access denied (403 Forbidden). | FR-006 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** No expense is ever on two invoices.
- **SC-3:** An `INVOICED` expense can never be changed.

---

## Data Ownership & Isolation

- An expense belongs to one project. People only see expenses for their own projects; admin sees all.
- Receipts are visible only to people who can see the expense.

---

## Key Entities

- **Expense**: money spent for a project: date, description, quantity, unit amount, total, billable flag, status
- **Receipt**: a file attached to an expense as proof of spending

---

## Data Model Requirements

### `expenses` table

| Field | Type | Rules |
|---|---|---|
| `expense_id` | Integer | Required; unique |
| `project_id` | Integer | Required; references `projects.project_id` |
| `date` | Date | Required |
| `description` | String | Required |
| `quantity` | Decimal | Required; > 0; default 1 |
| `unit_amount` | Decimal | Required; > 0; 2 decimals |
| `total` | Decimal | Required; = `quantity` × `unit_amount` |
| `billable` | Boolean | Required; default true |
| `status` | String | Required; `ENTERED` / `INVOICED`; default `ENTERED` |
| `line_item_id` | Integer | Optional; references `invoice_line_items.line_item_id` |
| `entered_by` | Integer | Required; references `employees.employee_id` |

### `receipts` table

| Field | Type | Rules |
|---|---|---|
| `receipt_id` | Integer | Required; unique |
| `expense_id` | Integer | Required; references `expenses.expense_id` |
| `file` | String | Required; image or PDF; ≤ 10 MB |

---

## Gherkin AC

### US-9.1 — Enter an expense

#### Scenario: Team member enters an expense with a receipt

- **Given** "Cole" is assigned to active project "Web Portal"
- **When** Cole enters expense "Flight to client site" for 240.00 and attaches a PDF receipt
- **Then** the expense is saved with status ENTERED
- **And** the receipt can be opened from the expense

#### Scenario: Quantity times unit amount gives the total

- **Given** an expense is being entered
- **When** the quantity is 2 and the unit amount is 350.00
- **Then** the total is 700.00

#### Scenario: Receipt is required above the limit

- **Given** the receipt limit is 25.00
- **When** a team member saves a 240.00 expense without a receipt
- **Then** the system rejects it with a validation error

#### Scenario: Closed project refuses expenses

- **Given** "Web Portal" is CLOSED
- **When** Cole enters an expense on it
- **Then** the system rejects it with a validation error

### US-9.2 — Change or delete an expense

#### Scenario: Expense is corrected before invoicing

- **Given** "Cole" has an ENTERED expense of 240.00
- **When** Cole changes it to 204.00
- **Then** the expense shows 204.00

#### Scenario: Invoiced expense is locked

- **Given** an expense is INVOICED
- **When** anyone tries to change it
- **Then** the system rejects it as an invalid status transition

### US-9.3 — Enter recurring cloud charges

#### Scenario: Admin enters a monthly cloud charge

- **Given** an admin is logged in and "Web Portal" is ACTIVE
- **When** the admin enters "Cloud hosting - December" for 1200.00
- **Then** the expense is saved
- **And** it appears in the next draft invoice for the project

### US-9.4 — Mark an expense as not billable

#### Scenario: Not-billable expense stays off invoices

- **Given** an ENTERED expense
- **When** the manager marks it not billable with reason "Our mistake"
- **Then** the expense is kept
- **And** it is never put on an invoice

#### Scenario: Team member cannot mark not billable

- **Given** a team member is logged in
- **When** the team member tries to mark an expense not billable
- **Then** access is denied
