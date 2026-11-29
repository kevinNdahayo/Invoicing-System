# Feature: Company Maintenance

**Feature ID:** 2
**Branch pattern:** `feature/02-company-maintenance`
**Status:** Draft
**Created:** 2026-11-28
**Input:** Keep our own company's information (name, address, contact details, and how customers should pay us). This information is printed at the top and bottom of every invoice.
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md)

---

## User Stories

### US-2.1: Set up our company information

**As a** an owner or admin
**I want to** enter our company name, address, website, phone, and email
**So that** they print correctly on every invoice

**Priority:** P1
**Independent test:** Save company info; the next invoice preview shows the name and address in the header
**Acceptance scenarios:** see ### US-2.1 under Gherkin AC

### US-2.2: Set up how customers pay us (remit-to)

**As a** an owner or admin
**I want to** enter the address for checks and the bank details for wire transfers
**So that** every invoice tells the customer how to pay

**Priority:** P1
**Independent test:** Save a check address and wire details; the invoice preview shows both in the Remit To section
**Acceptance scenarios:** see ### US-2.2 under Gherkin AC

### US-2.3: Edit company information

**As a** an owner or admin
**I want to** change any of this information later
**So that** new invoices use the current details

**Priority:** P2
**Independent test:** Change the phone number; a newly generated invoice shows the new one and already-invoiced invoices do not change
**Acceptance scenarios:** see ### US-2.3 under Gherkin AC

---

## Requirements

### Functional Requirements

- **FR-001**: There MUST be exactly one company record (our company).
- **FR-002**: The company record MUST have a **name** and a **mailing address** (street, city, state, zip). It MAY have a **website**, a **phone number**, and an **email address** to print on invoices.
- **FR-003**: The company record MUST have **remit-to** information: a **check address** (where to mail a check) and **wire information** (bank name, routing number, and account number). At least one of the two MUST be filled in.
- **FR-004**: Bank account numbers MUST be shown in full only to `OWNER` and `ADMIN` and on invoices; they MUST be hidden (e.g. last 4 digits only) on any other screen.
- **FR-005**: Missing required data or a badly formatted email, phone, routing number (9 digits), or zip MUST give a validation error and nothing is saved.
- **FR-006**: Only the `OWNER` and `ADMIN` MAY view or edit company information.
- **FR-007**: An invoice MUST copy the company name, address, contact details, and remit-to information at the moment it is created, so later edits MUST NOT change invoices that were already created (see Feature 11).

---

## Assumptions

- Our company information is the same for every customer and every project.
- We are a single company; multiple legal entities or branches are not needed in this version.
- A logo image is not requested; invoices use the company name as text.
- People who enter time and project managers do not need to see this information; it only matters to the customers who receive invoices.

---

## Edge Cases

- Missing company name or address → `ValidationError`
- Neither check address nor wire information given → `ValidationError`
- Routing number that is not 9 digits → `ValidationError`
- Team member opens company maintenance → `NotAuthorizedError`
- Company info is changed after invoices were generated → old invoices keep the old values

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Every invoice shows the company header and remit-to section
- **SC-003**: Editing company information never changes an already created invoice

---

## Data Ownership & Isolation

- There is one company record, shared by the whole system.
- Only owner and admin can see or edit it.

---

## Key Entities

- **Company**: our own company: name, mailing address, website, phone, email, check address, and wire information

---

## Data Model Requirements

### `companies` table

Sheet: **Company**.

| Field | Type | Rules |
|---|---|---|
| `company_id` | Integer | Required, unique; assigned automatically, never changes |
| `name` | String | Required |
| `address_line` | String | Required |
| `city` | String | Required |
| `state` | String | Required, 2-letter US state |
| `zip` | String | Required |
| `website_url` | String | Optional |
| `phone` | String | Optional |
| `email` | String | Optional; valid email format |
| `check_address` | String | Billing info (remit-to): where to mail a check |
| `bank_name` | String | Billing info (remit-to): wire |
| `routing_number` | String | Billing info (remit-to): 9 digits |
| `account_number` | String | Billing info (remit-to); shown in full only to OWNER/ADMIN and on invoices |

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
- **Then** the system gives a validation error
- **And** nothing is saved

### US-2.2 — Set up how customers pay us

#### Scenario: Admin saves check and wire information

- **Given** an admin is logged in
- **When** the admin saves a check address and wire details with a 9-digit routing number and an account number
- **Then** the remit-to information is saved

#### Scenario: Wire routing number must be valid

- **Given** an admin is logged in
- **When** the admin enters routing number "12345"
- **Then** the system gives a validation error

### US-2.3 — Edit company information

#### Scenario: Old invoices keep the old phone number

- **Given** invoice "INV-1004" was created when the phone was "555-0100"
- **When** the admin changes the phone to "555-0199"
- **Then** new invoices show "555-0199"
- **And** invoice "INV-1004" still shows "555-0100"

#### Scenario: Team member cannot see company information

- **Given** a team member is logged in
- **When** the team member opens Company Maintenance
- **Then** the system returns `NotAuthorizedError`
