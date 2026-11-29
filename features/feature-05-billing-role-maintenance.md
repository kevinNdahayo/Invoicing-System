# Feature: Billing Role Maintenance

**Feature ID:** 5
**Branch pattern:** `feature/05-billing-role-maintenance`
**Status:** Draft
**Created:** 2026-11-28
**Input:** Keep the list of billing roles (Programmer, Senior Programmer, Project Manager, System Analyst, Graphic Artist, ...) and a standard hourly rate for each. These are the roles people are billed under on projects.
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md)

---

## User Stories

### US-5.1: Add a billing role

**As a** an owner or admin
**I want to** add a billing role with a name and a standard hourly rate
**So that** projects can use it and bill at that rate

**Priority:** P1
**Independent test:** Add "Programmer" at 110/hour; it shows in the role list
**Acceptance scenarios:** see ### US-5.1 under Gherkin AC

### US-5.2: Edit a billing role

**As a** an owner or admin
**I want to** change a role's name, description, or standard rate
**So that** future projects start from current rates

**Priority:** P1
**Independent test:** Change Programmer to 125; projects created afterwards start at 125
**Acceptance scenarios:** see ### US-5.2 under Gherkin AC

### US-5.3: Retire a billing role

**As a** an owner or admin
**I want to** retire a role we no longer use
**So that** nobody picks it for new projects but old invoices stay correct

**Priority:** P3
**Independent test:** Retire a role; it is not offered for new projects and still shows on old invoices
**Acceptance scenarios:** see ### US-5.3 under Gherkin AC

---

## Requirements

### Functional Requirements

- **FR-001**: A billing role MUST have a unique **name** and a **standard hourly rate** greater than 0 with at most 2 decimal places.
- **FR-002**: A billing role MAY have a **description**.
- **FR-003**: Every billing role has a hidden internal **ID** that never changes.
- **FR-004**: The standard rate is only a starting point. Changing it MUST NOT change rates already on customers, projects, or invoices.
- **FR-005**: A billing role MUST NOT be deleted once it is used by a customer, project, or invoice. It MAY be retired. A retired role MUST NOT be offered for new project roles but MUST still display on existing records.
- **FR-006**: A billing role that was never used MAY be deleted.
- **FR-007**: Roles are maintained once for the whole company (the client: anything done one time, the admin does). Only `OWNER` and `ADMIN` MAY add, edit, retire, or delete roles. Project managers MAY view roles.
- **FR-008**: A project manager MAY ask for a role that does not exist yet; the `ADMIN` adds it and the rate is agreed with the customer when the project is set up (Feature 6).

---

## Assumptions

- People can fill different billing roles on different projects and even on the same project; the role is what sets the rate, not the person.
- Typical roles mentioned: programmer, senior programmer, project manager, system analyst, graphic artist.
- There is no separate cost rate (what we pay the person); only the billing rate is tracked.

---

## Edge Cases

- Rate of 0 or negative → `ValidationError`
- Duplicate role name → `DuplicateError`
- Delete a role used on a project → `ConflictError` (retire instead)
- Project manager edits a role → `NotAuthorizedError`

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Changing a standard rate never changes an existing project role rate or invoice

---

## Data Ownership & Isolation

- Billing roles are company-wide and maintained by owner and admin.

---

## Key Entities

- **Billing Role**: a kind of work billed to customers (e.g. Programmer) with a standard hourly rate

---

## Data Model Requirements

### `roles` table

Sheet: **Roles** (billing roles).

| Field | Type | Rules |
|---|---|---|
| `role_id` | Integer | Required, unique; assigned automatically, never changes |
| `name` | String | Required; unique |
| `description` | String | Optional |
| `standard_rate` | Decimal | Required; > 0 |
| `is_active` | Boolean | Required, false after deactivation |

---

## Gherkin AC

### US-5.1 — Add a billing role

#### Scenario: Admin adds a role

- **Given** an admin is logged in
- **When** the admin adds role "Programmer" with standard rate 110.00
- **Then** "Programmer" is saved with standard rate 110.00

#### Scenario: Rate must be positive

- **Given** an admin is logged in
- **When** the admin adds a role with rate 0
- **Then** the system gives a validation error

### US-5.2 — Edit a billing role

#### Scenario: Changing the standard rate does not change projects

- **Given** project role "Programmer" on "P-1001-A" has rate 110.00
- **When** the admin changes the standard Programmer rate to 125.00
- **Then** "P-1001-A" still has 110.00
- **And** new project roles start at 125.00

### US-5.3 — Retire a billing role

#### Scenario: Retired role is not offered but still shows

- **Given** "Webmaster" is used on project "P-1001-A"
- **When** the admin retires "Webmaster"
- **Then** it is not offered when adding project roles
- **And** it still shows on "P-1001-A" and on old invoices

#### Scenario: Used role cannot be deleted

- **Given** "Programmer" is used on a project
- **When** the admin deletes "Programmer"
- **Then** the system gives a conflict error
