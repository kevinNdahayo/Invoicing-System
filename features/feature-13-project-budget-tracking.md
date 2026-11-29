# Feature: Project Budget Tracking

**Feature ID:** 13
**Branch pattern:** `feature/13-project-budget-tracking`
**Status:** Draft
**Created:** 2026-11-28
**Input:** Show project managers how much has been spent and billed against each project's budget, after every billing cycle, so that budget changes are caught early and the customer is never surprised.
**Depends on:** [Feature 6 — Project Maintenance](feature-06-project-maintenance.md), [Feature 7 — Time Entry](feature-07-time-entry.md), [Feature 9 — Expense Entry](feature-09-expense-entry.md), [Feature 11 — Invoice Generation](feature-11-invoice-generation.md)

---

## User Stories

### US-13.1: See budget versus spent for a project

**As a** project manager
**I want to** see a project's budget, what has been invoiced, and what is approved or entered but not yet invoiced
**So that** I can manage the project against its budget

**Priority:** P1
**Independent test:** A project with budget 120,000 and 90,000 of invoiced plus approved work shows 75% used and 30,000 remaining
**Acceptance scenarios:** see ### US-13.1 under Gherkin AC

### US-13.2: See all my projects at once

**As a** project manager
**I want to** see every project I manage with its budget status on one screen
**So that** I can spot problems quickly

**Priority:** P1
**Independent test:** The list shows each project with budget, spent, percent used, and a flag
**Acceptance scenarios:** see ### US-13.2 under Gherkin AC

### US-13.3: Get a warning when a project goes over budget

**As a** project manager or owner
**I want to** be warned when a project's spent amount passes its budget
**So that** we talk to the customer before the invoice, not after

**Priority:** P2
**Independent test:** When spent passes the revised budget by 10%, the project shows "Tell customer"
**Acceptance scenarios:** see ### US-13.3 under Gherkin AC

### US-13.4: See every budget change

**As a** project manager or owner
**I want to** see the history of the revised budget with who and when
**So that** we can explain changes to the customer

**Priority:** P3
**Independent test:** Two revisions show in order with old and new amounts
**Acceptance scenarios:** see ### US-13.4 under Gherkin AC

---

## Requirements

### Functional Requirements

**Numbers**

- **FR-001**: For each project the system MUST show: **initial budget**, **revised budget**, **invoiced** (total of lines on `INVOICED` invoices, credits included), **in progress** (total of lines on `PENDING`/`APPROVED` invoices), **approved, not invoiced** (hours × current rate plus expenses), **entered, not approved** (hours × current rate plus expenses), **total spent** = invoiced + in progress + approved not invoiced + entered not approved, **remaining** = revised budget − total spent, and **percent used** = total spent ÷ revised budget.
- **FR-002**: Amounts for hours MUST use the project role rate; internal projects show hours only.
- **FR-003**: The figures MUST be up to date whenever time, expenses, or invoices change (no overnight delay).
- **FR-004**: The project view MUST also break down hours and amount by billing role, and show the number of weeks/months elapsed against the estimated end date.

**Warnings**

- **FR-005**: A project MUST show a status flag: **On budget** (spent ≤ revised budget), **Over budget** (spent > revised budget), **Tell customer** (spent ≥ 110% of revised budget), and **Serious** (spent ≥ 150% of revised budget).
- **FR-006**: The client's rule: a change of around 10% is told to the customer; a change of 50% or 100% is a surprise and must never happen. The 110% and 150% thresholds MUST be settings an `OWNER` or `ADMIN` can change.
- **FR-007**: When a project first reaches **Over budget**, **Tell customer**, or **Serious** the project manager and owner MUST be notified by email once for that level.
- **FR-008**: Before a project's revised budget is raised the system MUST show the percent change from the initial budget.

**History and access**

- **FR-009**: Every change to a revised budget MUST be saved with who, when, old value, new value, and an optional reason, and MUST NOT be editable.
- **FR-010**: A `PROJECT_MANAGER` MAY see the budget view for projects they manage. `OWNER` and `ADMIN` MAY see all. `TEAM_MEMBER`s MUST NOT see budgets or rates.
- **FR-011**: The budget view SHOULD be available after every billing cycle; project managers want it every time invoices are produced because "their job is to manage the project".

---

## Assumptions

- The budget is an estimate of the total price, not a fixed price. Little changes are normal; the system helps the manager see them early.
- The client wants this "to be part of the system" even though it was not on the original list; priority P1 for the main view.
- Percentages and thresholds are the best interpretation of "10 percent the customer gets told, 50 or 100 percent is a surprise".
- Cost to the company (what we pay people) is not tracked; only billing amounts.

---

## Edge Cases

- Revised budget of 0 → percent used is not calculated (shown as n/a)
- Project with no rates (internal) → shows hours only
- Credits on invoices reduce the invoiced amount
- Team member opens budget view → `NotAuthorizedError`
- Manager opens another manager's project → `NotFoundError`

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Total spent always equals the sum of its four parts
- **SC-003**: Budget view for a project with 5,000 time entries loads in under 2 seconds
- **SC-004**: Every budget change has an author and a time

---

## Data Ownership & Isolation

- Budget views are limited to the project's manager, admin, and owner.

---

## Key Entities

- **Budget Snapshot**: calculated numbers for a project: invoiced, in progress, approved, entered, spent, remaining, percent used
- **Budget Change**: one change to a revised budget: who, when, old and new value, reason

---

## Data Model Requirements

This feature stores only budget changes. Spending is read from these tables:

| Table | Owner | Used for |
|---|---|---|
| projects (budget, revised_budget) | Feature 6 | Budget to compare against |
| project_time, project_roles (rate) | Feature 7, Feature 6 | Hours × rate for entered, approved and invoiced time |
| expenses | Feature 9 | Billable expenses not yet invoiced |
| invoices, invoice_line_items | Feature 10, Feature 11 | Amounts already invoiced |

### `budget_changes` table

| Field | Type | Rules |
|---|---|---|
| `budget_change_id` | Integer | Required, unique; assigned automatically, never changes |
| `project_id` | Integer | Required, references `projects.project_id` |
| `old_budget` | Decimal | Required |
| `new_budget` | Decimal | Required; > 0 |
| `reason` | String | Required |
| `changed_by` | Integer | Required, references `employees.employee_id` |
| `changed_at` | DateTime | Required |

---

## Gherkin AC

### US-13.1 — See budget versus spent for a project

#### Scenario: Numbers add up

- **Given** "Web Portal" has revised budget 120000, 50000 invoiced, 10000 on a pending invoice, 20000 approved not invoiced, and 10000 entered not approved
- **When** the manager opens the budget view
- **Then** total spent is 90000
- **And** remaining is 30000
- **And** percent used is 75%
- **And** the flag is On budget

### US-13.2 — See all my projects at once

#### Scenario: List shows only my projects

- **Given** "Cole" manages 2 projects and another manager manages a third
- **When** Cole opens the budget list
- **Then** 2 projects are listed with budget, spent, percent used, and flag

### US-13.3 — Get a warning when a project goes over budget

#### Scenario: Tell customer at 110%

- **Given** revised budget is 100000
- **When** total spent reaches 112000
- **Then** the flag is "Tell customer"
- **And** the manager and owner are emailed once

#### Scenario: Serious at 150%

- **Given** revised budget is 100000
- **When** total spent reaches 155000
- **Then** the flag is "Serious"

#### Scenario: No repeat email at the same level

- **Given** "Tell customer" email was already sent
- **When** more time is entered that keeps the level the same
- **Then** no second email is sent

### US-13.4 — See every budget change

#### Scenario: Budget history is listed

- **Given** the budget was revised from 120000 to 135000, then to 150000
- **When** the manager opens budget history
- **Then** both changes are listed with who, when, old, and new values
- **And** the percent change from the initial budget is shown

#### Scenario: Team member cannot see budgets

- **Given** a team member is logged in
- **When** the team member opens a project budget
- **Then** the system returns `NotAuthorizedError`
