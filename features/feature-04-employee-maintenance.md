# Feature: Employee Maintenance

**Feature ID:** 4\
**Branch pattern:** `feature/04-employee-maintenance`\
**Status:** Draft\
**Created:** 2026-11-28\
**Input:** Add, edit, and deactivate the people who use the system, and set their access role.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md)

---

## User Stories

### US-4.1: Add a person

**As an** admin
**I want to** add a person with name, title, email, username, and access role
**So that** they can log in and enter their billable hours\
**Priority:** P1\
**Independent test:** Add "Cole" as a team member; Cole can log in with the temporary password and must change it\
**Acceptance Scenarios:** see ### US-4.1 under Gherkin AC

### US-4.2: Edit a person

**As an** admin
**I want to** edit anyone's information and access role
**So that** records stay correct\
**Priority:** P1\
**Independent test:** Change Cole's title to "Senior Programmer"; the list of people shows the new title\
**Acceptance Scenarios:** see ### US-4.2 under Gherkin AC

### US-4.3: Maintain my own profile

**As a** any person
**I want to** update my own name, title, email, and password
**So that** my information stays current without asking the office\
**Priority:** P2\
**Independent test:** Log in as Cole and change the email; Cole's profile shows the new email\
**Acceptance Scenarios:** see ### US-4.3 under Gherkin AC

### US-4.4: Deactivate a person

**As an** admin
**I want to** deactivate someone who has left or who no longer works on projects
**So that** they can no longer log in but their time history is kept\
**Priority:** P1\
**Independent test:** Deactivate "Sam"; Sam can no longer log in and Sam's time entries are still listed\
**Acceptance Scenarios:** see ### US-4.4 under Gherkin AC

### US-4.5: Find and list people

**As an** admin or project manager
**I want to** see everyone in one list and filter by access role and active/inactive
**So that** I can find who to assign to a project\
**Priority:** P2\
**Independent test:** Filter the list of people by TEAM_MEMBER; only team members are listed\
**Acceptance Scenarios:** see ### US-4.5 under Gherkin AC

---

## Functional Requirements

**Person record**

- **FR-001:** A person MUST have a **name**, a **username** (unique), an **email** address, and an **access role** (`ADMIN`, `PROJECT_MANAGER`, `TEAM_MEMBER`).
- **FR-002:** Everyone who works on projects, including contractors, is a `TEAM_MEMBER`. The system makes no distinction between employees and contractors.
- **FR-003:** A person MAY have a **title**.
- **FR-004:** Every person has a hidden internal **ID** that means nothing and never changes. Time, expenses, and assignments connect to the person by this ID.
- **FR-005:** The system MUST NOT store social security numbers, salary, bank details, or any payroll information. Employees are paid by a separate payroll system.
- **FR-006:** New people MUST get a temporary password and MUST be forced to change it at first login.

**Editing and profiles**

- **FR-007:** `ADMIN` MAY edit any person's name, title, email, username, and active flag. Only an `ADMIN` MAY change an access role to or from `ADMIN`.
- **FR-008:** Each person MAY edit their own name, title, email, and password. They MUST NOT change their own access role, username, or active flag.
- **FR-009:** `ADMIN` MAY set a new temporary password for anyone who forgot theirs.
- **FR-010:** A project manager MAY see the list of people (to assign them to projects) but MUST NOT edit them.

**Deactivating**

- **FR-011:** A person MUST NOT be deleted once they have entered time, expenses, or been assigned to a project. They MAY be deactivated instead.
- **FR-012:** A person who never entered anything MAY be deleted by an `ADMIN`.
- **FR-013:** A deactivated person MUST NOT log in, receive reminders (Feature 14), or appear in the list of people for new assignments. Their historical time, expenses, and invoice lines MUST remain.
- **FR-014:** When a person is deactivated the system MUST show any open (pending or active) project assignments and warn that the project manager must assign someone else.

---

## Assumptions

- **A-1:** People have no pay rate; billing rates belong to billing roles on projects.
- **A-2:** Each person has one email address, and reminders and notices go to it.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Username already used by another person. | Rejected as a duplicate (409 Conflict); nothing is saved. | FR-001 |
| EC-2 | Invalid email address. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-001 |
| EC-3 | Deleting a person who has time, expenses, or assignments. | Rejected (409 Conflict); the person can be deactivated instead. | FR-011 |
| EC-4 | A project manager tries to give someone the `ADMIN` role. | Access denied (403 Forbidden). | FR-007 |
| EC-5 | A person tries to change their own access role. | Access denied (403 Forbidden). | FR-008 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** A person with time, expenses, or assignments can never be deleted.
- **SC-3:** A deactivated person can never log in.

---

## Data Ownership & Isolation

- Personal profile data belongs to the person; admin can also edit it.
- Project managers can see people's names and titles for assignment only.

---

## Key Entities

- **Employee**: a person who logs in. Has name, title, email, username, password, access role, and active flag

---

## Data Model Requirements

### `employees` table

| Field | Type | Rules |
|---|---|---|
| `employee_id` | Integer | Required; unique |
| `name` | String | Required |
| `title` | String | Optional |
| `email` | String | Required; valid email format |
| `is_active` | Boolean | Required; default true |
| `username` | String | Required; unique |
| `password_hash` | String | Required |
| `must_change_password` | Boolean | Required; default true |
| `access_role` | String | Required; `ADMIN` / `PROJECT_MANAGER` / `TEAM_MEMBER` |

---

## Gherkin AC

### US-4.1 — Add a person

#### Scenario: Admin adds a team member

- **Given** an admin is logged in
- **When** the admin adds "Cole" with username "cole", email, and access role TEAM_MEMBER
- **Then** the person is saved as active
- **And** a temporary password is created
- **And** Cole must change it at first login

#### Scenario: Duplicate username is rejected

- **Given** username "cole" exists
- **When** the admin adds another person with username "cole"
- **Then** the system rejects it as a duplicate

### US-4.2 — Edit a person

#### Scenario: Admin changes a title

- **Given** "Cole" has title "Programmer"
- **When** the admin changes it to "Senior Programmer"
- **Then** "Cole" shows title "Senior Programmer"

#### Scenario: Only an admin can make an admin

- **Given** a project manager is logged in
- **When** the project manager sets "Cole" access role to ADMIN
- **Then** access is denied

### US-4.3 — Maintain my own profile

#### Scenario: Person updates their own email

- **Given** "Cole" is logged in
- **When** Cole changes his email to "cole@new.com"
- **Then** "Cole" shows the new email

#### Scenario: Person cannot change their own access role

- **Given** "Cole" is logged in as TEAM_MEMBER
- **When** Cole tries to set himself to ADMIN
- **Then** access is denied

### US-4.4 — Deactivate a person

#### Scenario: Deactivated person loses access but keeps history

- **Given** "Sam" has approved time on invoice "INV-1004"
- **When** the admin deactivates "Sam"
- **Then** "Sam" cannot log in
- **And** invoice "INV-1004" is unchanged

#### Scenario: Person with history cannot be deleted

- **Given** "Sam" has entered time
- **When** the admin deletes "Sam"
- **Then** the system rejects it; the admin can deactivate the person instead

#### Scenario: Warning about open assignments

- **Given** "Sam" is assigned to an active project
- **When** the admin deactivates "Sam"
- **Then** the system lists the project and warns that the project manager must replace Sam

### US-4.5 — Find and list people

#### Scenario: Filter by access role

- **Given** two team members and one project manager exist
- **When** a project manager filters by TEAM_MEMBER
- **Then** only the two team members are listed
