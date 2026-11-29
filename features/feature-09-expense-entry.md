# Feature: Expense Entry

**Feature ID:** 9
**Branch pattern:** `feature/09-expense-entry`
**Status:** Draft
**Created:** 2026-11-28
**Input:** Record expenses incurred for a customer's project (travel, software or cloud services bought for the project) with receipts, so they can be billed on the next invoice.
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md), [Feature 6 — Project Maintenance](feature-06-project-maintenance.md)

---

## User Stories

### US-9.1: Enter an expense

**As a** team member, project manager, or admin
**I want to** enter an expense for a project with date, description, amount, and a receipt
**So that** money we spent on behalf of the project is billed to the customer

**Priority:** P1
**Independent test:** Enter a 240.00 flight on "Web Portal" with a receipt; it shows as an expense Entered
**Acceptance scenarios:** see ### US-9.1 under Gherkin AC

### US-9.2: Change or delete an expense

**As a** the person who entered it (or admin)
**I want to** correct or remove an expense before it is invoiced
**So that** mistakes can be fixed

**Priority:** P1
**Independent test:** Change the amount; the new amount shows. An invoiced expense cannot be changed
**Acceptance scenarios:** see ### US-9.2 under Gherkin AC

### US-9.3: Enter recurring cloud charges

**As a** an admin (accounting clerk)
**I want to** enter cloud service charges for a project every month
**So that** they are billed monthly as agreed in the contract

**Priority:** P2
**Independent test:** Enter a monthly 1,200.00 cloud charge on the project; it appears on the next invoice
**Acceptance scenarios:** see ### US-9.3 under Gherkin AC

### US-9.4: Mark an expense as not billable

**As a** project manager or admin
**I want to** mark an expense as not billable to the customer
**So that** mistakes we caused are absorbed, not billed

**Priority:** P2
**Independent test:** Mark an expense not billable; it never appears on an invoice but stays recorded
**Acceptance scenarios:** see ### US-9.4 under Gherkin AC

---

## Requirements

### Functional Requirements

**Expense record**

- **FR-001**: An **expense** MUST have a **project**, a **date**, a **description**, a **quantity** (default 1; could be more than one of the same thing), a **unit amount**, and a **total** (quantity × unit amount, rounded to cents).
- **FR-002**: An expense MAY have one or more **receipts or documents** attached (image or PDF, up to 10 MB each), because "if somebody asks, we can prove we spent the money". Receipts SHOULD be required for any expense of 25.00 or more (limit set by admin).
- **FR-003**: An expense MUST be entered on an `ACTIVE` project; the person entering MUST be assigned to the project, or be an `ADMIN` or `OWNER`.
- **FR-004**: An expense MUST record who entered it and when.
- **FR-005**: An expense has a **status**: `ENTERED`, `INVOICED`. It MUST NOT be changed or deleted by anyone once `INVOICED`.
- **FR-006**: An expense is **billable** by default. It MAY be marked **not billable** by the project manager, admin, or owner with a reason; a not-billable expense is never put on an invoice.

**Billing rules**

- **FR-007**: Expenses MUST be passed to invoices at cost; the system does not add a markup.
- **FR-008**: Billing timing follows the contract: normally expenses go on the next invoice created after they are entered. Cloud charges MAY be entered and billed monthly (so the company can close their own accounts each month).
- **FR-009**: Expenses MUST be shown on the invoice as separate expense lines with date, description, and amount (Feature 11).

**Review**

- **FR-010**: Entered expenses MUST appear in the draft invoice (Feature 11) so the project manager can review them when approving the invoice (Feature 12).
- **FR-011**: Expenses MUST NOT need a separate approval before invoicing. (The client described review only for time and for the invoice.)

**Who can do what**

- **FR-012**: A `TEAM_MEMBER` or `PROJECT_MANAGER` MAY enter expenses on their own projects and change their own until invoiced.
- **FR-013**: `ADMIN` MAY enter or correct expenses on any project (the accounting clerk may enter expenses they paid, for example cloud services).
- **FR-014**: `OWNER` MAY do anything.

---

## Assumptions

- Travel, purchased software, and cloud services are the main expense types. A type field is not required.
- Whether an expense is billable depends on the contract with the customer. By default we bill what we spent on the customer's behalf.
- If we make a mistake that causes a surprise charge, we take the loss; if it was a mutual surprise, we negotiate with the customer. The system supports this by marking the expense not billable or by crediting an invoice (Feature 10).
- Currency is dollars only.
- The 25.00 receipt rule and 10 MB limit are suggested defaults, not stated by the client.

---

## Edge Cases

- Amount ≤ 0 or quantity ≤ 0 → `ValidationError`
- Missing description or date → `ValidationError`
- Date in the future → `ValidationError`
- Project not active → `ValidationError`
- Unsupported file type or file too large → `ValidationError`
- Edit or delete an invoiced expense → `ConflictError`
- Team member enters an expense on a project they are not assigned to → `NotFoundError`

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: No expense is ever on two invoices
- **SC-003**: An invoiced expense can never be changed
- **SC-004**: Receipts can always be opened again from the expense

---

## Data Ownership & Isolation

- An expense belongs to one project. People only see expenses for their own projects; admin and owner see all.
- Receipts are visible only to people who can see the expense.

---

## Key Entities

- **Expense**: money spent for a project: date, description, quantity, unit amount, total, billable flag, status
- **Receipt**: a file attached to an expense as proof of spending

---

## Data Model Requirements

### `expenses` table

Feeds the **Inline Item** rows of type *expenses*.

| Field | Type | Rules |
|---|---|---|
| `expense_id` | Integer | Required, unique; assigned automatically, never changes |
| `project_id` | Integer | References `projects.project_id`; project must be `ACTIVE` |
| `date` | Date | Required |
| `description` | String | Required |
| `quantity` | Decimal | Required; > 0 |
| `unit_amount` | Decimal | Required |
| `total` | Decimal | `quantity` × `unit_amount` |
| `billable` | Boolean | Not-billable expenses are never invoiced |
| `status` | String | `ENTERED` / `INVOICED` |
| `line_item_id` | Integer | References `invoice_line_items.line_item_id`; set when invoiced |
| `entered_by` | Integer | References `employees.employee_id` |

### `receipts` table

| Field | Type | Rules |
|---|---|---|
| `receipt_id` | Integer | Required, unique; assigned automatically, never changes |
| `expense_id` | Integer | References `expenses.expense_id` |
| `file` | String | Stored file reference (PDF or image) |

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
- **Then** the system gives a validation error

#### Scenario: Closed project refuses expenses

- **Given** "Web Portal" is CLOSED
- **When** Cole enters an expense on it
- **Then** the system gives a validation error

### US-9.2 — Change or delete an expense

#### Scenario: Expense is corrected before invoicing

- **Given** "Cole" has an ENTERED expense of 240.00
- **When** Cole changes it to 204.00
- **Then** the expense shows 204.00

#### Scenario: Invoiced expense is locked

- **Given** an expense is INVOICED
- **When** anyone tries to change it
- **Then** the system gives a conflict error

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
- **Then** the system returns `NotAuthorizedError`
