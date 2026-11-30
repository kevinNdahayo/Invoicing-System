# Feature: Project Maintenance

**Feature ID:** 6\
**Branch pattern:** `feature/06-project-maintenance`\
**Status:** Draft\
**Created:** 2026-11-28\
**Input:** Set up projects for customers with their dates, budget, contacts, billing roles, rates, and assigned people.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md), [Feature 3 — Customer Maintenance](feature-03-customer-maintenance.md), [Feature 4 — Employee Maintenance](feature-04-employee-maintenance.md), [Feature 5 — Billing Role Maintenance](feature-05-billing-role-maintenance.md)

---

## User Stories

### US-6.1: Add a project

**As a** project manager (or admin)
**I want to** set up a project for a customer with a name, description, dates, and budget
**So that** time can be entered and invoices can be created for it\
**Priority:** P1\
**Independent test:** Add project "Web Portal" for "Northwind" with a budget of 120,000.00; it is saved as PENDING\
**Acceptance Scenarios:** see ### US-6.1 under Gherkin AC

### US-6.2: Set the project's billing roles and rates

**As a** project manager
**I want to** choose which billing roles are on the project and the hourly rate for each
**So that** time is billed at the rate agreed with the customer\
**Priority:** P1\
**Independent test:** Add Programmer at 125.00 and Project Manager at 150.00 to Web Portal; both are listed as project roles with those rates\
**Acceptance Scenarios:** see ### US-6.2 under Gherkin AC

### US-6.3: Assign people to project roles

**As a** project manager
**I want to** assign team members to a billing role on the project
**So that** they can enter time for that role\
**Priority:** P1\
**Independent test:** Assign Cole as Programmer on Web Portal and activate the project; Cole can enter time on Web Portal as Programmer\
**Acceptance Scenarios:** see ### US-6.3 under Gherkin AC

### US-6.4: Set project contacts and invoice email

**As a** project manager
**I want to** record the sponsor and contacts at the customer, including where to email invoices
**So that** invoices go to the right person\
**Priority:** P1\
**Independent test:** Add contact "Dana" with an email and mark Dana as the invoice recipient; Dana is shown as the project's invoice recipient\
**Acceptance Scenarios:** see ### US-6.4 under Gherkin AC

### US-6.5: Change a project's budget and dates

**As a** project manager
**I want to** revise the budget and the estimated end date while keeping the original
**So that** we can compare the original estimate with the current one\
**Priority:** P2\
**Independent test:** Change the revised budget of Web Portal from 120,000.00 to 135,000.00; the initial budget still shows 120,000.00\
**Acceptance Scenarios:** see ### US-6.5 under Gherkin AC

### US-6.6: Activate and close a project

**As a** project manager
**I want to** move a project from Pending to Active and later to Closed
**So that** time can only be entered on live projects\
**Priority:** P1\
**Independent test:** Activate Web Portal; Cole can enter time on it. Close it; new time is rejected\
**Acceptance Scenarios:** see ### US-6.6 under Gherkin AC

### US-6.7: Find and list projects

**As an** admin, project manager, or team member
**I want to** see the projects I am allowed to see, filtered by customer and status
**So that** I can find the one I need\
**Priority:** P2\
**Independent test:** Filter projects by status ACTIVE; only active projects the person is allowed to see are listed\
**Acceptance Scenarios:** see ### US-6.7 under Gherkin AC

---

## Functional Requirements

**Project record**

- **FR-001:** A project MUST belong to exactly one **customer** (except internal projects, FR-009) and MUST have a **name** (unique within the customer) and a **description** (printed near the top of its invoices).
- **FR-002:** Several projects MAY exist for one customer at the same time, each with different people and contacts.
- **FR-003:** A project MUST have a **start date**. It MUST have an **estimated end date** that MAY change later and MUST NOT be earlier than the start date.
- **FR-004:** A project MUST have an **initial budget** (dollars, 0 or more, 2 decimals). The initial budget MUST NOT change after the project is saved. A **revised budget** MAY be changed any time; it starts equal to the initial budget.
- **FR-005:** Every project MUST have a **project manager** (a person with access role `PROJECT_MANAGER` or `ADMIN`).
- **FR-006:** A project MUST have a **billing period** setting: every 2 weeks (default), weekly, or monthly. This is used by invoice generation (Feature 11).
- **FR-007:** A project has a **status**: `PENDING`, `ACTIVE`, or `CLOSED`. A new project starts `PENDING`.
- **FR-008:** Every project has a hidden internal **ID** that never changes, and a readable **project code** (e.g. `1001-A`: customer number plus a letter or sequence) that is unique and shown on screens and invoices.
- **FR-009:** A project MAY be marked **internal** (non-billable) (work we do for ourselves). An internal project has no customer, has no billing roles or rates, accepts time so we can see what it costs us, and is never invoiced.

**Billing roles and rates on the project**

- **FR-010:** A **project role** links a billing role to the project with an hourly **rate**. A role MUST appear at most once per project.
- **FR-011:** When a project role is added the rate MUST start from the customer's rate for that role (Feature 3) and otherwise from the standard rate of the role (Feature 5). The project manager MAY change it for this project. Rates are therefore **by role, by project**.
- **FR-012:** A rate MUST be greater than 0 with at most 2 decimals.
- **FR-013:** Changing a project role rate MUST affect only time that is not yet on an invoice; amounts on invoices already created MUST NOT change. The change MUST be recorded (who, when, old rate, new rate).
- **FR-014:** If the work needs a role that does not exist on the customer's contract, the project manager MAY add a **new role** for the project, but a rate for it MUST be given at the same time. A role that does not yet exist in the company role list MUST be added by an `ADMIN` first (Feature 5).
- **FR-015:** A project role MUST NOT be removed once time has been entered under it. It MAY be set inactive so it is not offered for new time.

**Assignments**

- **FR-016:** A **project role assignment** links one person to one project role on one project. It tells the system *who* works on the project and *in which role*, and therefore which rate applies.
- **FR-017:** A person MAY be assigned to many projects and MAY hold different roles on different projects.
- **FR-018:** A person MAY be assigned to **more than one role on the same project** (for example a project manager who also codes can be both Project Manager and Senior Programmer). Each time entry picks one of these assignments (Feature 7).
- **FR-019:** A person MAY be removed from a project only if they have no time on it; otherwise the assignment is set inactive and stays for history.
- **FR-020:** Only active people MAY be assigned.

**Contacts**

- **FR-021:** A project MUST have at least one **customer contact** for invoices: a **name**, an **email**, and a **phone number**. One contact MUST be marked the **invoice recipient**; invoices are emailed to this person.
- **FR-022:** A project MAY have a **sponsor** (the person at the customer who approves our invoices) and other contacts. The sponsor and invoice recipient can be the same person or different people, and can differ between projects of the same customer.
- **FR-023:** If no contact is entered, the customer's main contact (Feature 3) is offered as the default. No postal address is needed for contacts.

**Status rules**

- **FR-024:** Time and expenses MAY only be entered on an `ACTIVE` project. A `PENDING` project is set up but not live yet; a `CLOSED` project accepts nothing new.
- **FR-025:** A project MAY be activated only if it has a customer (unless internal), at least one project role, at least one assignment, and an invoice recipient (billable projects).
- **FR-026:** A project MAY be closed at any time by its project manager or an admin, but the system MUST warn if there is time or expenses that are not yet invoiced. Those can still be reviewed and invoiced after closing (Features 8, 11).
- **FR-027:** A `CLOSED` project MAY be re-opened by an `ADMIN`.

**Who can do what**

- **FR-028:** Any `PROJECT_MANAGER` or `ADMIN` MAY add a project. The manager adds the project roles and assignments.
- **FR-029:** Only the project's manager or `ADMIN` MAY edit it. Team members MAY view only the projects they are assigned to (without budget or rates).
- **FR-030:** A project MUST NOT be deleted once it has time, expenses, or invoices; a project with none MAY be deleted while `PENDING`.

---

## Assumptions

- **A-1:** Project managers set up projects, roles, and assignments without an extra approval step.
- **A-2:** Large work is split into several projects.
- **A-3:** Dates and budget are estimates and may change; the initial budget is kept for comparison.
- **A-4:** The project code is the customer number plus a sequence.
- **A-5:** The invoice shows one short project description; individual tasks are not listed.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Estimated end date before the start date. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-003 |
| EC-2 | Activating a project with no project roles, no assignments, or no invoice recipient. | Rejected as an invalid status transition (409 Conflict). | FR-025 |
| EC-3 | The same billing role added twice to a project. | Rejected as a duplicate (409 Conflict); nothing is saved. | FR-010 |
| EC-4 | A new project role added without a rate. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-014 |
| EC-5 | Removing an assignment that has time. | The assignment is set inactive instead of removed. | FR-019 |
| EC-6 | Changing the initial budget. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-004 |
| EC-7 | A team member tries to edit a project. | Access denied (403 Forbidden). | FR-029 |
| EC-8 | Time or expenses entered on a `PENDING` or `CLOSED` project. | Rejected as an invalid status transition (409 Conflict). | FR-024 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** Every project has a unique project code.
- **SC-3:** A project role rate change never changes an existing invoice.
- **SC-4:** The initial budget never changes after the project is saved.

---

## Data Ownership & Isolation

- A project belongs to one customer and one project manager.
- Only that manager and admin can edit it. Team members only see projects they are assigned to.

---

## Key Entities

- **Project**: a piece of work for a customer: name, description, dates, budget, status, manager, billing period
- **Project Role**: a billing role on a project with the agreed hourly rate
- **Project Role Assignment**: a person filling a project role on a project
- **Project Contact**: a person at the customer: name, email, phone, and whether they receive invoices

---

## Data Model Requirements

### `projects` table

| Field | Type | Rules |
|---|---|---|
| `project_id` | Integer | Required; unique |
| `code` | String | Required; unique |
| `name` | String | Required; unique per customer |
| `description` | String | Required |
| `customer_id` | Integer | Required unless `internal`; references `customers.customer_id` |
| `start_date` | Date | Required |
| `est_end_date` | Date | Required; not before `start_date` |
| `budget` | Decimal | Required; ≥ 0; cannot change after save |
| `revised_budget` | Decimal | Required; ≥ 0; defaults to `budget` |
| `manager_id` | Integer | Required; references `employees.employee_id` |
| `billing_period` | String | Required; `WEEKLY` / `BIWEEKLY` / `MONTHLY`; default `BIWEEKLY` |
| `internal` | Boolean | Required; default false |
| `status` | String | Required; `PENDING` / `ACTIVE` / `CLOSED`; default `PENDING` |

### `project_roles` table

| Field | Type | Rules |
|---|---|---|
| `project_role_id` | Integer | Required; unique |
| `project_id` | Integer | Required; references `projects.project_id` |
| `role_id` | Integer | Required; references `roles.role_id`; unique per project |
| `rate` | Decimal | Required; > 0; 2 decimals |

### `project_role_assignments` table

| Field | Type | Rules |
|---|---|---|
| `assignment_id` | Integer | Required; unique |
| `project_id` | Integer | Required; references `projects.project_id` |
| `project_role_id` | Integer | Required; references `project_roles.project_role_id` |
| `employee_id` | Integer | Required; references `employees.employee_id`; unique per project role |
| `is_active` | Boolean | Required; default true |

### `project_contacts` table

| Field | Type | Rules |
|---|---|---|
| `contact_id` | Integer | Required; unique |
| `project_id` | Integer | Required; references `projects.project_id` |
| `name` | String | Required |
| `email` | String | Required; valid email format |
| `phone` | String | Required |
| `is_sponsor` | Boolean | Required; default false |
| `is_invoice_recipient` | Boolean | Required; exactly one true per project |

---

## Gherkin AC

### US-6.1 — Add a project

#### Scenario: Project manager adds a project

- **Given** a project manager is logged in
- **And** customer "Northwind" exists
- **When** the manager adds "Web Portal" with a description, start 2026-12-01, estimated end 2027-03-01, and budget 120000
- **Then** the project is saved with status PENDING
- **And** initial budget and revised budget both show 120000
- **And** the project gets a project code

#### Scenario: End date cannot be before start date

- **Given** a project manager is logged in
- **When** the manager saves a project that ends before it starts
- **Then** the system rejects it with a validation error

#### Scenario: Internal project has no customer

- **Given** an admin is logged in
- **When** the admin adds an internal project "Time Tracker v2"
- **Then** the project is saved as internal
- **And** it has no customer and no rates

### US-6.2 — Set the project's billing roles and rates

#### Scenario: Role starts from the customer rate

- **Given** "Northwind" has Programmer at 125.00
- **When** the manager adds Programmer to project "Web Portal"
- **Then** the project role is saved with rate 125.00

#### Scenario: Manager overrides the rate for this project

- **Given** "Web Portal" has Programmer at 125.00
- **When** the manager sets the project rate to 140.00
- **Then** the project role shows 140.00
- **And** the change is recorded with who and when

#### Scenario: New role needs a rate

- **Given** a project manager is editing a project
- **When** the manager adds a role without a rate
- **Then** the system rejects it with a validation error

#### Scenario: Rate change does not touch invoiced time

- **Given** "INV-1004" billed Programmer hours at 125.00
- **When** the manager changes the project rate to 140.00
- **Then** "INV-1004" still shows 125.00

### US-6.3 — Assign people to project roles

#### Scenario: Manager assigns a person to a role

- **Given** "Cole" is active and "Web Portal" has Programmer
- **When** the manager assigns Cole as Programmer
- **Then** Cole is listed on the project as Programmer

#### Scenario: One person holds two roles on one project

- **Given** "Cole" is Project Manager on "Web Portal"
- **When** the manager also assigns Cole as Senior Programmer
- **Then** both assignments are saved
- **And** Cole can choose either when entering time

#### Scenario: Inactive person cannot be assigned

- **Given** "Sam" is deactivated
- **When** the manager assigns Sam
- **Then** the system rejects it with a validation error

### US-6.4 — Set project contacts and invoice email

#### Scenario: Manager sets an invoice recipient

- **Given** a project manager is editing a project
- **When** the manager adds contact "Dana" with email and phone and marks her as invoice recipient
- **Then** Dana is saved as the invoice recipient

#### Scenario: Default contact comes from the customer

- **Given** "Northwind" has main contact "Alex"
- **When** the manager creates a project and enters no contact
- **Then** "Alex" is offered as the default contact

### US-6.5 — Change a project's budget and dates

#### Scenario: Revised budget keeps the original

- **Given** "Web Portal" has initial budget 120000
- **When** the manager revises the budget to 135000
- **Then** revised budget shows 135000
- **And** initial budget still shows 120000

#### Scenario: Initial budget cannot be changed

- **Given** "Web Portal" is saved
- **When** the manager tries to edit the initial budget
- **Then** the system does not allow it

### US-6.6 — Activate and close a project

#### Scenario: Project is activated

- **Given** "Web Portal" is PENDING with roles, an assignment, and an invoice recipient
- **When** the manager activates it
- **Then** the status is ACTIVE
- **And** assigned people can enter time

#### Scenario: Project without roles cannot be activated

- **Given** "Web Portal" has no project roles
- **When** the manager activates it
- **Then** the system rejects it with a validation error

#### Scenario: Closed project refuses new time

- **Given** "Web Portal" is CLOSED
- **When** Cole tries to enter time on it
- **Then** the system rejects it with a validation error

#### Scenario: Closing warns about unbilled work

- **Given** "Web Portal" has approved time that is not yet invoiced
- **When** the manager closes the project
- **Then** the system warns about the unbilled amount
- **And** the project is closed
- **And** the approved time can still be invoiced

### US-6.7 — Find and list projects

#### Scenario: Team member sees only assigned projects

- **Given** "Cole" is assigned to "Web Portal" but not "Data Warehouse"
- **When** Cole lists projects
- **Then** only "Web Portal" is listed

#### Scenario: Filter by status and customer

- **Given** three projects exist for two customers
- **When** an admin filters by customer "Northwind" and status ACTIVE
- **Then** only matching projects are listed
