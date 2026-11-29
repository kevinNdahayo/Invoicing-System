# Feature: Invoice Generation

**Feature ID:** 11
**Branch pattern:** `feature/11-invoice-generation`
**Status:** Draft
**Created:** 2026-11-28
**Input:** The main job of the system: at the end of each billing period, turn approved time and entered expenses into invoices, one per project, summarized by role. One button creates all invoices that are ready.
**Depends on:** [Feature 2 — Company Maintenance](feature-02-company-maintenance.md), [Feature 3 — Customer Maintenance](feature-03-customer-maintenance.md), [Feature 6 — Project Maintenance](feature-06-project-maintenance.md), [Feature 8 — Time Review and Approval](feature-08-time-review-approval.md), [Feature 9 — Expense Entry](feature-09-expense-entry.md), [Feature 10 — Invoice Maintenance](feature-10-invoice-maintenance.md)

---

## User Stories

### US-11.1: See what is ready to invoice

**As a** an admin (accounting clerk) or owner
**I want to** see for a billing period which projects have approved time and expenses ready, and which still have time waiting
**So that** I know what can be invoiced and what is still held up

**Priority:** P1
**Independent test:** The ready list shows each project with approved hours, expenses, and the amount, and flags projects with unapproved time
**Acceptance scenarios:** see ### US-11.1 under Gherkin AC

### US-11.2: Generate invoices for a period

**As a** an admin or owner
**I want to** press one button to create an invoice for every project that is ready
**So that** I do not build invoices by hand

**Priority:** P1
**Independent test:** Generate for 12-01 to 12-15; each ready project gets a PENDING invoice with lines by role plus expenses
**Acceptance scenarios:** see ### US-11.2 under Gherkin AC

### US-11.3: Services summarized by role

**As a** an admin or owner
**I want to** have time summarized into one line per billing role for the period instead of one line per day
**So that** invoices are short and the customer is not shown who did what

**Priority:** P1
**Independent test:** 10 days of Programmer time become one line: period, role, description, 60 hours, rate 125.00, total 7,500.00
**Acceptance scenarios:** see ### US-11.3 under Gherkin AC

### US-11.4: Include expenses

**As a** an admin or owner
**I want to** put the project's billable expenses on the invoice as separate lines
**So that** the customer repays money we spent for them

**Priority:** P1
**Independent test:** A 240.00 flight appears as an expense line and the total includes it
**Acceptance scenarios:** see ### US-11.4 under Gherkin AC

### US-11.5: Generate an invoice for one project

**As a** an admin or owner
**I want to** generate (or regenerate) an invoice for just one project
**So that** I can handle a project that ends or bills on a different schedule

**Priority:** P2
**Independent test:** Choose one project and a period; only that project gets an invoice
**Acceptance scenarios:** see ### US-11.5 under Gherkin AC

---

## Requirements

### Functional Requirements

**What is invoiced**

- **FR-001**: Only time entries with status `APPROVED` and not on any invoice MAY be invoiced. Time that is `ENTERED` or `DENIED` MUST NOT be invoiced.
- **FR-002**: Only billable expenses with status `ENTERED` and not on any invoice MAY be invoiced.
- **FR-003**: Internal (non-billable) projects MUST NOT be invoiced.
- **FR-004**: Invoices MUST be created per project, because the sponsor and contacts differ by project.
- **FR-005**: Time and expenses on a `CLOSED` project that are not yet invoiced MUST still be invoiceable.
- **FR-006**: Nothing MAY be on two invoices. Running Generate twice for the same period MUST NOT duplicate lines; items already on an invoice are skipped.

**Billing period**

- **FR-007**: A **billing period** has a start date and an end date. The default is the period that fits the project's billing setting: two weeks (default), weekly, or monthly (Feature 6). The user MAY pick other dates.
- **FR-008**: All eligible time with a work date **on or before the period end date** MUST be included, so approved late time is not lost. The line MUST show the period dates.
- **FR-009**: Not everyone works in every period; a period with no eligible time and no eligible expenses for a project MUST NOT create an invoice.

**Services lines**

- **FR-010**: Approved time MUST be **summarized by project role** for the period: one service line per project role (not per day and not per person). "Nobody wants an invoice of every day."
- **FR-011**: A service line MUST show: **period** (start–end), **role**, **description** (the role name, followed by task information if entered), **hours** (sum of hours), **rate**, and **total** = hours × rate.
- **FR-012**: The line MUST NOT show who did the work. Customers see roles, not people (the client manages resources and does not want the customer asking for particular people).
- **FR-013**: The rate MUST be the **project role rate at the time of generation** and MUST be saved on the line. Later rate changes do not alter it.
- **FR-014**: Each included time entry MUST be linked to its invoice line and its status MUST become `INVOICED` when the invoice is `INVOICED`; while the invoice is `PENDING` or `APPROVED` the entries are *reserved* (they cannot be changed or put on another invoice).
- **FR-015**: If the same person worked in two roles, each role is a separate line.

**Expense lines**

- **FR-016**: Each billable expense MUST become its own expense line with its **date**, **description**, and **total** (quantity and unit amount are kept).
- **FR-017**: Receipts remain attached to the expense and MAY be included with the invoice when sent.

**Header and totals**

- **FR-018**: Each new invoice MUST get the next **invoice number** and today's date as the **invoice date**.
- **FR-019**: The **terms** (15 or 30 days) MUST be copied from the customer and the **due date** = invoice date + terms. They MAY be changed afterwards (Feature 10).
- **FR-020**: The invoice MUST show the company header (Feature 2), the customer name, customer number, mailing address, the project name, the sponsor, the project description, the services section, the expenses section, the total, and the Remit To section (pay by check to our address, or by wire with bank routing and account number).
- **FR-021**: A new invoice MUST have status `PENDING`.
- **FR-022**: Rounding: each line total is rounded to the cent; the invoice total is the sum of the rounded line totals.

**Process rules**

- **FR-023**: Only `ADMIN` and `OWNER` MAY generate invoices.
- **FR-024**: The **ready list** MUST show, per project: approved hours and amount, billable expenses, and a warning with the number of `ENTERED` hours still waiting for approval and the project manager responsible, so the clerk knows who to ask. Waiting time MUST NOT block generation.
- **FR-025**: Generate-all MUST create every ready invoice in one action and report how many were created, their total, and any projects skipped (with the reason). A failure on one project MUST NOT stop the rest.
- **FR-026**: If a project has no invoice recipient email the invoice is still created, but the project is flagged because it cannot be sent (Feature 12).

---

## Assumptions

- Projects may bill weekly, every two weeks (most common), or monthly, as the contract says; each project has one setting.
- Sample from the client: 60 hours at 125.00 for a Programmer role for 12/1–12/15 is a single line totalling **7,500.00**. (In the recording the total was first said as 6,000 and 600, which is an arithmetic slip: 60 × 125 = 7,500.)
- Cloud expenses are billed monthly so a project that bills every two weeks may only have expense lines on one invoice per month.
- Everything the customer pays for is hours × rate plus expenses; there is no fixed-fee or milestone billing in this version.
- Because this is custom software for each company, there are no product sales or inventory items on invoices.

---

## Edge Cases

- No approved time and no expenses → no invoice is created for that project
- Time approved after a period was invoiced → included in the next invoice (date is on or before the new period end)
- Project manager still has `ENTERED` time → shown as a warning; generation still works
- Role rate missing or 0 → invoice is not created for that project and the problem is listed
- Generate run twice → no duplicates
- Team member or project manager calls Generate → `NotAuthorizedError`
- Project with no invoice recipient → invoice created and flagged

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: No time entry or expense is ever on two invoices
- **SC-003**: Sum of invoice service lines equals sum of approved hours × rate for the period
- **SC-004**: Generating invoices for 50 projects with 1,000 time entries finishes in under 30 seconds
- **SC-005**: An accounting clerk can produce all invoices for a period with one button press

---

## Data Ownership & Isolation

- Only admin and owner generate invoices.
- Generated invoices belong to their customer and project.

---

## Key Entities

- **Billing Period**: a start and end date for which invoices are generated
- **Invoice**: created by this feature (see Feature 10)
- **Invoice Line**: a service line (one per project role) or expense line; keeps links to its time entries or expense

---

## Data Model Requirements

Creates rows in `invoices` and `invoice_line_items` (owned by [Feature 10](feature-10-invoice-maintenance.md)) and links the time and expenses behind them.

### `invoices` table

| Field | Type | Rules |
|---|---|---|
| `invoice_id` | Integer | New invoice; one per project per billing period |
| `number` | String | Next number in sequence (e.g. `INV-000013`) |
| `date` | Date | Generation date |
| `term` | Integer | Copied from `customers.billing_terms` |
| `due_date` | Date | `date` + `term` days |
| `customer_id` | Integer | References `customers.customer_id` |
| `project_id` | Integer | References `projects.project_id`; project not internal |
| `period_start` | Date | Billing period start |
| `period_end` | Date | Billing period end |
| `status` | String | Created as `PENDING` |
| `total` | Decimal | Sum of line totals |

### `invoice_line_items` table

| Field | Type | Rules |
|---|---|---|
| `line_item_id` | Integer | New line |
| `invoice_id` | Integer | References `invoices.invoice_id` |
| `type` | String | `SERVICE` (one per project role) or `EXPENSE` (one per expense) |
| `date` | Date | Period end (service) or expense date |
| `description` | String | Role name (service) or expense description |
| `quantity` | Decimal | Sum of approved hours (service) or expense quantity |
| `rate` | Decimal | `project_roles.rate` (service) or `expenses.unit_amount` |
| `total` | Decimal | `quantity` × `rate` |

### `project_time` and `expenses` tables

Owned by [Feature 7](feature-07-time-entry.md) and [Feature 9](feature-09-expense-entry.md). Fields this feature sets:

| Field | Type | Rules |
|---|---|---|
| `line_item_id` | Integer | References `invoice_line_items.line_item_id`; only `APPROVED` time and billable `ENTERED` expenses, dated on or before `period_end` |
| `status` | String | Becomes `INVOICED` when the invoice is sent ([Feature 12](feature-12-invoice-approval-sending.md)) |

---

## Gherkin AC

### US-11.1 — See what is ready to invoice

#### Scenario: Ready list shows approved amounts and warnings

- **Given** project "Web Portal" has 60 approved hours at 125.00 and 10 hours still ENTERED
- **And** its manager is Cole
- **When** the admin opens Ready to Invoice for 12-01 to 12-15
- **Then** "Web Portal" shows 60 hours, 7500.00 and a warning that 10 hours wait for approval by Cole

#### Scenario: Internal projects are not listed

- **Given** an internal project has approved hours
- **When** the admin opens the ready list
- **Then** the internal project is not listed

### US-11.2 — Generate invoices for a period

#### Scenario: One button creates all ready invoices

- **Given** 3 projects have approved time for 12-01 to 12-15
- **When** the admin selects Generate All
- **Then** 3 invoices are created with status PENDING
- **And** each has the next invoice number and today's date
- **And** the result says 3 created and shows their total

#### Scenario: Terms and due date come from the customer

- **Given** "Northwind" has terms 15
- **When** an invoice is generated for a Northwind project on 12-16
- **Then** the terms are 15 and the due date is 12-31

#### Scenario: Generating twice does not duplicate

- **Given** invoices were generated for the period
- **When** the admin selects Generate All again
- **Then** no new invoices are created and no time is on two invoices

#### Scenario: Projects with nothing to bill get no invoice

- **Given** a project has no approved time and no expenses
- **When** the admin generates invoices
- **Then** no invoice is created for it

#### Scenario: Team member cannot generate

- **Given** a team member is logged in
- **When** the team member calls Generate
- **Then** the system returns `NotAuthorizedError`

### US-11.3 — Services summarized by role

#### Scenario: Ten days become one line

- **Given** "Web Portal" has Programmer at 125.00 and 10 approved entries totalling 60 hours for 12-01 to 12-15
- **When** the invoice is generated
- **Then** there is one SERVICE line with period 12-01 to 12-15, role Programmer, hours 60, rate 125.00, and total 7500.00

#### Scenario: People are not shown

- **Given** two people worked as Programmer
- **When** the invoice is generated
- **Then** there is one Programmer line
- **And** no person's name appears on the invoice

#### Scenario: Two roles give two lines

- **Given** "Cole" worked 10 hours as Project Manager (150.00) and 20 hours as Senior Programmer (140.00)
- **When** the invoice is generated
- **Then** there is one Project Manager line of 1500.00 and one Senior Programmer line of 2800.00

#### Scenario: Unapproved time is excluded

- **Given** 5 hours are ENTERED and 8 hours are APPROVED
- **When** the invoice is generated
- **Then** the service line has 8 hours

#### Scenario: Rate is frozen at generation

- **Given** an invoice was generated at rate 125.00
- **When** the project rate later changes to 140.00
- **Then** the invoice line still shows 125.00

### US-11.4 — Include expenses

#### Scenario: Expense becomes its own line

- **Given** an ENTERED billable expense "Flight to client site" of 240.00 dated 12-05
- **When** the invoice is generated
- **Then** there is an EXPENSE line dated 12-05 with that description and total 240.00
- **And** the invoice total includes it

#### Scenario: Not-billable expense is skipped

- **Given** an expense is marked not billable
- **When** the invoice is generated
- **Then** it does not appear on the invoice

### US-11.5 — Generate an invoice for one project

#### Scenario: Only the chosen project is invoiced

- **Given** "Web Portal" and "Data Warehouse" are both ready
- **When** the admin generates for "Web Portal" only
- **Then** one invoice is created for "Web Portal"
- **And** "Data Warehouse" has none

#### Scenario: Closed project can still be invoiced

- **Given** "Old Site" is CLOSED with approved unbilled time
- **When** the admin generates for it
- **Then** an invoice is created
