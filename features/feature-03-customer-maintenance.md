# Feature: Customer Maintenance

**Feature ID:** 3\
**Branch pattern:** `feature/03-customer-maintenance`\
**Status:** Draft\
**Created:** 2026-11-28\
**Input:** Keep the customers we do projects for, with their payment terms and agreed role rates.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md), [Feature 5 — Billing Role Maintenance](feature-05-billing-role-maintenance.md)

---

## User Stories

### US-3.1: Add a customer

**As an** admin
**I want to** add a customer with its name, address, main contact, and payment terms
**So that** we can set up projects and send invoices to them\
**Priority:** P1\
**Independent test:** Add customer "Northwind" with a name, mailing address and terms of 30 days; it is listed with customer number 1001\
**Acceptance Scenarios:** see ### US-3.1 under Gherkin AC

### US-3.2: Edit a customer

**As an** admin
**I want to** edit a customer's details and payment terms
**So that** invoices use correct and current information\
**Priority:** P1\
**Independent test:** Change Northwind's terms from 30 to 15 days; the customer shows terms of 15 days\
**Acceptance Scenarios:** see ### US-3.2 under Gherkin AC

### US-3.3: Find and list customers

**As an** admin or project manager
**I want to** see all customers in one searchable list
**So that** I can find the one I need quickly\
**Priority:** P2\
**Independent test:** Save customers "Northwind" and "Contoso", then search for "north"; only Northwind is listed\
**Acceptance Scenarios:** see ### US-3.3 under Gherkin AC

### US-3.4: Set the customer's standard roles and rates

**As an** admin
**I want to** record the billing roles and hourly rates agreed in the customer's contract
**So that** new projects for this customer start with the agreed rates\
**Priority:** P2\
**Independent test:** Set Programmer at 125.00 an hour for Northwind, then add a project for Northwind; the project's Programmer rate is 125.00\
**Acceptance Scenarios:** see ### US-3.4 under Gherkin AC

### US-3.5: Deactivate a customer

**As an** admin
**I want to** deactivate a customer we no longer work with
**So that** it stops showing in lists but its history is kept\
**Priority:** P3\
**Independent test:** Deactivate Northwind; it is hidden from the customer list and cannot be chosen for a new project\
**Acceptance Scenarios:** see ### US-3.5 under Gherkin AC

---

## Functional Requirements

**Customer record**

- **FR-001:** A customer MUST have a **name** (unique among active customers) and a **mailing address** (street, city, state, zip).
- **FR-002:** The system MUST assign each customer a **customer number** automatically starting at 1001 and counting up. The customer number is unique, MUST NOT change, and is printed on invoices.
- **FR-003:** Every customer MUST also have a hidden internal **ID** that means nothing and never changes. Other records connect to the customer by this ID, not by name or number.
- **FR-004:** A customer MUST have **payment terms** of exactly `15` or `30` days (the number of days after the invoice date that payment is due). New invoices copy the terms from the customer (Feature 11).
- **FR-005:** A customer MAY have a **main contact** (name, phone, email) Projects use it as the default project contact if no other contact is given (Feature 6).
- **FR-006:** The system MAY store the customer's **website** and **notes**.
- **FR-007:** Missing or bad data MUST give a validation error and nothing is saved.

**Standard roles and rates**

- **FR-008:** A customer MAY have **customer billing roles**: a billing role (Feature 5) with an hourly rate agreed in the contract. A role MUST appear at most once per customer.
- **FR-009:** A rate MUST be greater than 0 and have at most 2 decimal places.
- **FR-010:** Changing a customer's rate MUST NOT change rates already copied to existing projects or amounts already on invoices. It only affects projects created afterward.
- **FR-011:** If a customer has no rate for a role, new projects start from the **standard rate** of the role (Feature 5).

**Lifecycle and access**

- **FR-012:** A customer MUST NOT be deleted once it has a project. It MAY be deactivated instead. A deactivated customer MUST be hidden from default lists and MUST NOT get new projects, but all history stays and can still be viewed.
- **FR-013:** A customer with no projects MAY be deleted.
- **FR-014:** Only `ADMIN` MAY add, edit, deactivate, or delete customers. `PROJECT_MANAGER`s MAY view customers.
- **FR-015:** `TEAM_MEMBER`s MUST NOT see the customer list; they only see the customer name on the projects they are assigned to.

---

## Assumptions

- **A-1:** Each customer has one contract and one set of payment terms, used for all its projects.
- **A-2:** Customers are companies. Their contacts are stored as name, phone and email only.
- **A-3:** Invoices are emailed to the project contact (Feature 6); the customer's mailing address is used for paper copies.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Terms other than 15 or 30 days. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-004 |
| EC-2 | An active customer with the same name already exists. | Rejected as a duplicate (409 Conflict); nothing is saved. | FR-001 |
| EC-3 | Deleting a customer that has projects. | Rejected (409 Conflict); the customer can be deactivated instead. | FR-012 |
| EC-4 | Rate of 0 or less. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-009 |
| EC-5 | The same billing role added twice for one customer. | Rejected as a duplicate (409 Conflict); nothing is saved. | FR-008 |
| EC-6 | A team member opens the customer list. | Access denied (403 Forbidden). | FR-015 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** Customer numbers are unique and never reused.
- **SC-3:** A customer with projects can never be deleted.
- **SC-4:** The customer list (up to 500 customers) loads in under 2 seconds.

---

## Data Ownership & Isolation

- Customer records are company-wide.
- Admin can edit them. Project managers can only view.

---

## Key Entities

- **Customer**: a client company: name, address, customer number, payment terms, main contact, active flag
- **Customer Billing Role**: an agreed hourly rate for one billing role for one customer

---

## Data Model Requirements

### `customers` table

| Field | Type | Rules |
|---|---|---|
| `customer_id` | Integer | Required; unique |
| `name` | String | Required; unique among active customers |
| `address_line` | String | Required |
| `city` | String | Required |
| `state` | String | Required; 2-letter US state |
| `zip` | String | Required |
| `number` | Integer | Required; unique; starts at 1001 |
| `main_contact_name` | String | Optional |
| `main_contact_email` | String | Optional; valid email format |
| `main_contact_phone` | String | Optional |
| `billing_terms` | Integer | Required; 15 or 30 |
| `is_active` | Boolean | Required; default true |

### `customer_roles` table

| Field | Type | Rules |
|---|---|---|
| `customer_id` | Integer | Required; references `customers.customer_id` |
| `role_id` | Integer | Required; references `roles.role_id`; unique per customer |
| `rate` | Decimal | Required; > 0; 2 decimals |

---

## Gherkin AC

### US-3.1 — Add a customer

#### Scenario: Admin adds a customer

- **Given** an admin is logged in
- **When** the admin adds "Northwind" with a full address, terms 30, and a main contact
- **Then** the customer is saved
- **And** it gets customer number 1001
- **And** it shows in the customer list

#### Scenario: Customer numbers count up

- **Given** customer "Northwind" has customer number 1001
- **When** the admin adds customer "Contoso"
- **Then** "Contoso" gets customer number 1002

#### Scenario: Terms must be 15 or 30

- **Given** an admin is logged in
- **When** the admin adds a customer with terms 45
- **Then** the system rejects it with a validation error
- **And** nothing is saved

#### Scenario: Duplicate name is rejected

- **Given** active customer "Northwind" exists
- **When** the admin adds another active customer named "Northwind"
- **Then** the system rejects it as a duplicate

### US-3.2 — Edit a customer

#### Scenario: Admin changes payment terms

- **Given** "Northwind" has terms 30
- **When** the admin changes the terms to 15
- **Then** "Northwind" shows terms 15
- **And** invoices already created keep their old terms

#### Scenario: Customer number cannot be edited

- **Given** "Northwind" has customer number 1001
- **When** the admin tries to change the number to 5000
- **Then** the system does not allow it

### US-3.3 — Find and list customers

#### Scenario: Search finds a customer by name

- **Given** customers "Northwind", "Contoso", and "Fabrikam" exist
- **When** a project manager searches for "north"
- **Then** only "Northwind" is listed

#### Scenario: Team member cannot list customers

- **Given** a team member is logged in
- **When** the team member opens the customer list
- **Then** access is denied

### US-3.4 — Set the customer's standard roles and rates

#### Scenario: Admin sets a customer rate

- **Given** "Northwind" exists and billing role "Programmer" exists
- **When** the admin sets Programmer to 125.00 for "Northwind"
- **Then** "Northwind" shows Programmer at 125.00

#### Scenario: New project copies customer rates

- **Given** "Northwind" has Programmer at 125.00 and the standard Programmer rate is 110.00
- **When** a project is created for "Northwind" with a Programmer role
- **Then** the project role starts at 125.00

#### Scenario: Raising a rate does not change existing projects

- **Given** project "P-1001-A" for "Northwind" has Programmer at 125.00
- **When** the admin raises the "Northwind" Programmer rate to 140.00
- **Then** "P-1001-A" still has Programmer at 125.00
- **And** a new Northwind project starts at 140.00

### US-3.5 — Deactivate a customer

#### Scenario: Deactivated customer cannot get new projects

- **Given** "Contoso" has projects and is deactivated
- **When** a project manager creates a project for "Contoso"
- **Then** the system rejects it with a validation error

#### Scenario: Customer with projects cannot be deleted

- **Given** "Northwind" has a project
- **When** the admin deletes "Northwind"
- **Then** the system rejects it; the admin can deactivate the customer instead
- **And** "Northwind" can still be deactivated
