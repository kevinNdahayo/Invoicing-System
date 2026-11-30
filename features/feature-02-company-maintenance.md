# Feature: Company Maintenance

**Feature ID:** 2\
**Branch pattern:** `feature/02-company-maintenance`\
**Status:** Draft\
**Created:** 2026-11-28\
**Input:** Keep our company's name, address, contact details, and payment details, which print on every invoice.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md)

---

## User Stories

### US-2.1: Set up our company information

**As an** admin
**I want to** enter our company name, address, website, phone, and email
**So that** they print correctly on every invoice\
**Priority:** P1\
**Independent test:** Save the company name and mailing address, then generate an invoice; its header shows that name and address\
**Acceptance Scenarios:** see ### US-2.1 under Gherkin AC

### US-2.2: Set up how customers pay us (remit-to)

**As an** admin
**I want to** enter the address for checks and the bank details for wire transfers
**So that** every invoice tells the customer how to pay\
**Priority:** P1\
**Independent test:** Save a check address and wire details, then generate an invoice; its Remit To section shows both\
**Acceptance Scenarios:** see ### US-2.2 under Gherkin AC

### US-2.3: Edit company information

**As an** admin
**I want to** change any of this information later
**So that** new invoices use the current details\
**Priority:** P2\
**Independent test:** Change the company phone number, then generate an invoice; the new invoice shows the new number and invoices already created keep the old one\
**Acceptance Scenarios:** see ### US-2.3 under Gherkin AC

---

## Functional Requirements

- **FR-001:** There MUST be exactly one company record (our company).
- **FR-002:** The company record MUST have a **name** and a **mailing address** (street, city, state, zip). It MAY have a **website**, a **phone number**, and an **email address** to print on invoices.
- **FR-003:** The company record MUST have **remit-to** information: a **check address** (where to mail a check) and **wire information** (bank name, routing number, and account number). At least one of the two MUST be filled in.
- **FR-004:** Bank account numbers MUST be shown in full only to `ADMIN` and on invoices; they MUST be hidden (e.g. last 4 digits only) on any other screen.
- **FR-005:** Missing required data or a badly formatted email, phone, routing number (9 digits), or zip MUST give a validation error and nothing is saved.
- **FR-006:** Only `ADMIN` MAY view or edit company information.
- **FR-007:** An invoice MUST copy the company name, address, contact details, and remit-to information at the moment it is created, so later edits MUST NOT change invoices that were already created (Feature 11).

---

## Assumptions

- **A-1:** Our company information is the same for every customer and every project.
- **A-2:** Invoices show the company name as text; there is no logo.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Company name or mailing address left blank. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-002 |
| EC-2 | Neither a check address nor wire information given. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-003 |
| EC-3 | Routing number that is not 9 digits. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-005 |
| EC-4 | A team member or project manager opens the company information. | Access denied (403 Forbidden). | FR-006 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** Every invoice shows the company header and the Remit To section.
- **SC-3:** Editing company information never changes an invoice that was already created.

---

## Data Ownership & Isolation

- There is one company record, shared by the whole system.
- Only admin can see or edit it.

---

## Key Entities

- **Company**: our own company: name, mailing address, website, phone, email, check address, and wire information

---

## Data Model Requirements

### `companies` table

| Field | Type | Rules |
|---|---|---|
| `company_id` | Integer | Required; unique |
| `name` | String | Required |
| `address_line` | String | Required |
| `city` | String | Required |
| `state` | String | Required; 2-letter US state |
| `zip` | String | Required |
| `website_url` | String | Optional |
| `phone` | String | Optional |
| `email` | String | Optional; valid email format |
| `check_address` | String | Required if no wire information |
| `bank_name` | String | Required if no check address |
| `routing_number` | String | Required if no check address; 9 digits |
| `account_number` | String | Required if no check address |

---

## Gherkin AC

### US-2.1 — Set up our company information

#### Scenario: Admin saves company information

- **Given** an admin is logged in
- **When** the admin saves name "Acme Software", a full mailing address, phone, email, and website
- **Then** the company record is saved
- **And** the invoice preview header shows the name and address

#### Scenario: Company name is required

- **Given** an admin is logged in
- **When** the admin saves with a blank company name
- **Then** the system rejects it with a validation error
- **And** nothing is saved

### US-2.2 — Set up how customers pay us

#### Scenario: Admin saves check and wire information

- **Given** an admin is logged in
- **When** the admin saves a check address and wire details with a 9-digit routing number and an account number
- **Then** the remit-to information is saved

#### Scenario: Wire routing number must be valid

- **Given** an admin is logged in
- **When** the admin enters routing number "12345"
- **Then** the system rejects it with a validation error

### US-2.3 — Edit company information

#### Scenario: Old invoices keep the old phone number

- **Given** invoice "INV-1004" was created when the phone was "555-0100"
- **When** the admin changes the phone to "555-0199"
- **Then** new invoices show "555-0199"
- **And** invoice "INV-1004" still shows "555-0100"

#### Scenario: Team member cannot see company information

- **Given** a team member is logged in
- **When** the team member opens Company Maintenance
- **Then** access is denied
