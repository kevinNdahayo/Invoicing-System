# Feature: Employee Maintenance

**Feature ID:** 4
**Branch pattern:** `feature/04-employee-maintenance`
**Status:** Draft
**Created:** 2026-11-28
**Input:** Add and edit the people who use the system: employees and contractors. Set their access role, keep basic profile information, and deactivate them when they leave.
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md)

---

## User Stories

### US-4.1: Add an employee or contractor

**As a** an owner or admin
**I want to** add a person with name, title, email, username, and access role
**So that** they can log in and enter their billable hours

**Priority:** P1
**Independent test:** Add "Cole" as a team member; he can log in with the temporary password
**Acceptance scenarios:** see ### US-4.1 under Gherkin AC

### US-4.2: Edit a person

**As a** an owner or admin
**I want to** edit anyone's information and access role
**So that** records stay correct

**Priority:** P1
**Independent test:** Change a title; the new title is shown
**Acceptance scenarios:** see ### US-4.2 under Gherkin AC

### US-4.3: Maintain my own profile

**As a** any person
**I want to** update my own name, title, email, and password
**So that** my information stays current without asking the office

**Priority:** P2
**Independent test:** Change my email; the next reminder goes to the new email
**Acceptance scenarios:** see ### US-4.3 under Gherkin AC

### US-4.4: Deactivate a person

**As a** an owner or admin
**I want to** deactivate someone who has left or whose contract ended
**So that** they can no longer log in but their time history is kept

**Priority:** P1
**Independent test:** Deactivate "Sam"; he cannot log in and his approved time still shows on invoices
**Acceptance scenarios:** see ### US-4.4 under Gherkin AC

### US-4.5: Find and list people

**As a** an owner, admin, or project manager
**I want to** see everyone in one list and filter by employee/contractor and active/inactive
**So that** I can find who to assign to a project

**Priority:** P2
**Independent test:** Filter by contractors; only contractors are listed
**Acceptance scenarios:** see ### US-4.5 under Gherkin AC

---

## Requirements

### Functional Requirements

**Person record**

- **FR-001**: A person MUST have a **name**, a **username** (unique), an **email** address, and an **access role** (`OWNER`, `ADMIN`, `PROJECT_MANAGER`, `TEAM_MEMBER`).
- **FR-002**: A person MUST be marked as **Employee** or **Contractor**. Contractors are not company employees but enter time the same way and so need an account.
- **FR-003**: A person MAY have a **title** (shown where the person's title is needed).
- **FR-004**: Every person has a hidden internal **ID** that means nothing and never changes. Time, expenses, and assignments connect to the person by this ID.
- **FR-005**: The system MUST NOT store social security numbers, salary, bank details, or any payroll information. Employees are paid by a separate payroll system.
- **FR-006**: New people MUST get a temporary password and MUST be forced to change it at first login.

**Editing and profiles**

- **FR-007**: `OWNER` and `ADMIN` MAY edit any person's name, title, email, username, type, and active flag. Only `OWNER` MAY change an access role to or from `ADMIN` or `OWNER`.
- **FR-008**: Each person MAY edit their own name, title, email, and password. They MUST NOT change their own access role, type, username, or active flag.
- **FR-009**: `ADMIN` MAY set a new temporary password for anyone who forgot theirs.
- **FR-010**: A project manager MAY see the list of people (to assign them to projects) but MUST NOT edit them.

**Deactivating**

- **FR-011**: A person MUST NOT be deleted once they have entered time, expenses, or been assigned to a project. They MAY be deactivated instead.
- **FR-012**: A person who never entered anything MAY be deleted by an `OWNER` or `ADMIN`.
- **FR-013**: A deactivated person MUST NOT log in, receive reminders (Feature 14), or appear in the list of people for new assignments. Their historical time, expenses, and invoice lines MUST remain.
- **FR-014**: When a person is deactivated the system MUST show any open (pending or active) project assignments and warn that the project manager must assign someone else.

---

## Assumptions

- A contractor has an account and enters hours the same as an employee; the system only needs to know which they are (client: "I might want to know when we enter the people who are contracted versus employees").
- Employees are salaried, so there is no pay rate for people. Billing rates belong to billing roles on projects, not to people.
- A person has one email; reminders and invoice-approval notices go to it.
- The owner appoints admins (the accounting clerk / office admin). The owner is the person who assigns the accounting role.

---

## Edge Cases

- Duplicate username → `DuplicateError`
- Invalid email → `ValidationError`
- Person with time entries is deleted → `ConflictError` (deactivate instead)
- Admin tries to make someone `OWNER` → `NotAuthorizedError`
- Last active owner is deactivated → `ValidationError`
- Person tries to change their own access role → `NotAuthorizedError`

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: No record with history can ever be deleted
- **SC-003**: A deactivated person cannot create a session

---

## Data Ownership & Isolation

- Personal profile data belongs to the person; owner and admin can also edit it.
- Project managers can see people's names and titles for assignment only.

---

## Key Entities

- **Employee**: a person (employee or contractor) who logs in. Has name, title, email, username, password, access role, type, and active flag

---

## Data Model Requirements

### `employees` table

Sheet: **Employees**.

| Field | Type | Rules |
|---|---|---|
| `employee_id` | Integer | Required, unique; assigned automatically, never changes |
| `name` | String | Required |
| `title` | String | Optional |
| `email` | String | Required; unique; valid email format |
| `is_active` | Boolean | Required, false after deactivation |
| `username` | String | Required; unique |
| `password_hash` | String | Required; hashed, never stored in plain text |
| `must_change_password` | Boolean | True for a temporary password ([Feature 1](feature-01-user-authorization.md)) |
| `access_role` | String | `OWNER` / `ADMIN` / `PROJECT_MANAGER` / `TEAM_MEMBER` |
| `type` | String | `EMPLOYEE` / `CONTRACTOR` |

---

## Gherkin AC

### US-4.1 — Add an employee or contractor

#### Scenario: Admin adds a team member

- **Given** an admin is logged in
- **When** the admin adds "Cole" with username "cole", email, type Employee, and access role TEAM_MEMBER
- **Then** the person is saved as active
- **And** a temporary password is created
- **And** Cole must change it at first login

#### Scenario: Admin adds a contractor

- **Given** an admin is logged in
- **When** the admin adds "Sam" with type Contractor
- **Then** "Sam" is saved and listed as a Contractor

#### Scenario: Duplicate username is rejected

- **Given** username "cole" exists
- **When** the admin adds another person with username "cole"
- **Then** the system gives a duplicate error

### US-4.2 — Edit a person

#### Scenario: Admin changes a title

- **Given** "Cole" has title "Programmer"
- **When** the admin changes it to "Senior Programmer"
- **Then** "Cole" shows title "Senior Programmer"

#### Scenario: Only the owner can make an admin

- **Given** an admin is logged in
- **When** the admin sets "Cole" access role to ADMIN
- **Then** the system returns `NotAuthorizedError`

### US-4.3 — Maintain my own profile

#### Scenario: Person updates their own email

- **Given** "Cole" is logged in
- **When** Cole changes his email to "cole@new.com"
- **Then** "Cole" shows the new email

#### Scenario: Person cannot change their own access role

- **Given** "Cole" is logged in as TEAM_MEMBER
- **When** Cole tries to set himself to ADMIN
- **Then** the system returns `NotAuthorizedError`

### US-4.4 — Deactivate a person

#### Scenario: Deactivated person loses access but keeps history

- **Given** "Sam" has approved time on invoice "INV-1004"
- **When** the admin deactivates "Sam"
- **Then** "Sam" cannot log in
- **And** invoice "INV-1004" is unchanged

#### Scenario: Person with history cannot be deleted

- **Given** "Sam" has entered time
- **When** the admin deletes "Sam"
- **Then** the system gives a conflict error

#### Scenario: Warning about open assignments

- **Given** "Sam" is assigned to an active project
- **When** the admin deactivates "Sam"
- **Then** the system lists the project and warns that the project manager must replace Sam

### US-4.5 — Find and list people

#### Scenario: Filter by contractor

- **Given** two employees and one contractor exist
- **When** a project manager filters by Contractor
- **Then** only the contractor is listed
