# Feature: User Authorization

**Feature ID:** 1\
**Branch pattern:** `feature/01-user-authorization`\
**Status:** Draft\
**Created:** 2026-11-28\
**Input:** Let people log in and out, and limit what each person can see and do by their access role.\
**Depends on:** —

---

## User Stories

### US-1.1: Log in

**As a** user (admin, project manager, or team member)
**I want to** log in with my username and password
**So that** I can use the parts of the system my access role allows\
**Priority:** P1\
**Independent test:** Log in with a correct username and password; the person is signed in with their access role\
**Acceptance Scenarios:** see ### US-1.1 under Gherkin AC

### US-1.2: Log out

**As a** person who is logged in
**I want to** log out
**So that** nobody else can keep using the system as me\
**Priority:** P1\
**Independent test:** Log in, log out, then try to open a project; authentication fails (401 Unauthorized)\
**Acceptance Scenarios:** see ### US-1.2 under Gherkin AC

### US-1.3: Role-based access control

**As an** admin
**I want** setup, invoicing, and approval functions to be limited to the right access roles
**So that** people only do the work they are responsible for\
**Priority:** P1\
**Independent test:** Log in as a team member and try to generate invoices; access is denied (403 Forbidden). Log in as an admin and try again; invoices are generated\
**Acceptance Scenarios:** see ### US-1.3 under Gherkin AC

### US-1.4: Project scope

**As an** admin
**I want** project managers and team members to only see the projects they are assigned to
**So that** project and client information is not shown to people who do not need it\
**Priority:** P1\
**Independent test:** Log in as a team member and open a project they are not assigned to; it returns 404 Not Found. Log in as an admin; every project is listed\
**Acceptance Scenarios:** see ### US-1.4 under Gherkin AC

---

## Functional Requirements

- **FR-001:** The system MUST let a person log in with a username and password.
- **FR-002:** The system MUST only let them in if the username and password match what is stored.
- **FR-003:** If login fails, the system MUST show one generic error. It MUST NOT say whether the username or the password was wrong.
- **FR-004:** When someone logs out, the system MUST end their session.
- **FR-005:** The system MUST reject log out if nobody is logged in.
- **FR-006:** Each person MUST have exactly one **access role**: `ADMIN`, `PROJECT_MANAGER`, or `TEAM_MEMBER`. (The accounting clerk and the office admin are both `ADMIN`.) Contractors are `TEAM_MEMBER`s.
- **FR-007:** Passwords MUST be stored so they cannot be read back (hashed), and MUST NOT be shown on any screen or in any log.
- **FR-008:** A person who is deactivated (Feature 4) MUST NOT be able to log in, and any session they have MUST stop working on the next protected action.
- **FR-009:** The system MUST be usable by many people at the same time from any location (office or remote) over a secure connection.
- **FR-010:** The system MUST start with one `ADMIN` account so the first person can log in.
- **FR-011:** Only an `ADMIN` MAY give or remove the `ADMIN` access role.

**Billing roles are separate from access roles**

- **FR-012:** A person's **billing role** on a project (Programmer, Project Manager, System Analyst, ...) is separate from their access role. Being a `PROJECT_MANAGER` on one project and a team member on another MUST NOT need two accounts or two logins.
- **FR-013:** A person MAY be project manager on one project and an ordinary team member on another. Project-level permissions MUST be checked per project (see US-1.4).

**Project scope**

- **FR-014:** A `TEAM_MEMBER` MUST only see and enter time or expenses for projects they are assigned to.
- **FR-015:** A `PROJECT_MANAGER` MUST only see, edit, and approve things for projects they manage, plus the projects they are assigned to as a team member.
- **FR-016:** `ADMIN` MAY see every customer, project, time entry, expense, and invoice.
- **FR-017:** If a person asks for a record outside their scope, the system MUST answer as if the record does not exist.

---

## Assumptions

- **A-1:** Each person has one password, and each username is unique.
- **A-2:** The first admin account is set up when the system is installed; there is no sign-up screen.
- **A-3:** The system stores no personal data beyond name, title, work email, username and password, so reasonable security is enough.
- **A-4:** A forgotten password is handled by an admin setting a new temporary password (Feature 4).

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Username or password left empty. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-001 |
| EC-2 | Unknown username, wrong password, or deactivated person. | Authentication fails (401 Unauthorized). The same message is shown in every case. | FR-002, FR-003, FR-008 |
| EC-3 | Log out when nobody is logged in. | Authentication fails (401 Unauthorized). | FR-005 |
| EC-4 | The person's access role does not allow the action. | Access denied (403 Forbidden). | FR-006 |
| EC-5 | A team member or project manager asks for a project outside their scope. | Returns 404 Not Found. | FR-017 |
| EC-6 | The person is deactivated while logged in. | Their next action fails authentication (401 Unauthorized). | FR-008 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** Wrong or deactivated credentials never sign anyone in.
- **SC-3:** After log out, every protected action fails authentication (401 Unauthorized).
- **SC-4:** No stored password can be read back as plain text.

---

## Data Ownership & Isolation

- A session belongs to one person. It never acts as someone else.
- Access role and project assignments are read from the stored records at log in and checked again on each protected action.
- Admin can see everything. Everyone else only sees their own projects.

---

## Key Entities

- **Employee**: a person who uses the system. Has a username, password, access role, and active flag (Feature 4)
- **Session**: the logged-in person's identity for one client (employeeId, username, access role, login time)

---

## Data Model Requirements

### `employees` table

Owned by [Feature 4](feature-04-employee-maintenance.md).

| Field | Type | Rules |
|---|---|---|
| `employee_id` | Integer | Required; unique |
| `username` | String | Required; unique |
| `password_hash` | String | Required |
| `access_role` | String | Required; `ADMIN` / `PROJECT_MANAGER` / `TEAM_MEMBER` |
| `is_active` | Boolean | Required |
| `must_change_password` | Boolean | Required; default true |

### `sessions` table

| Field | Type | Rules |
|---|---|---|
| `session_id` | Integer | Required; unique |
| `token` | String | Required; unique |
| `employee_id` | Integer | Required; references `employees.employee_id` |
| `login_at` | DateTime | Required |
| `expiration_date` | DateTime | Required |

---

## Gherkin AC

### US-1.1 — Log in

#### Scenario: Person logs in with valid credentials

- **Given** an active person exists with username "cole" and a password and access role "PROJECT_MANAGER"
- **When** the person submits those credentials
- **Then** the person is signed in
- **And** the person has their access role

#### Scenario: Person logs in with a wrong password

- **Given** an active person exists with username "cole"
- **When** the person submits username "cole" and an incorrect password
- **Then** the system shows "Invalid username or password"
- **And** the person is not signed in

#### Scenario: Unknown user cannot log in

- **Given** no person exists with username "ghost"
- **When** someone submits username "ghost" and any password
- **Then** the system shows "Invalid username or password"
- **And** the person is not signed in

#### Scenario: Deactivated person cannot log in

- **Given** team member "sam7" has been deactivated
- **When** "sam7" submits the correct credentials
- **Then** the system shows "Invalid username or password"
- **And** the person is not signed in

### US-1.2 — Log out

#### Scenario: Logged-in person logs out

- **Given** a person is logged in
- **When** the person selects Log out
- **Then** the person is signed out
- **And** any further action fails authentication

#### Scenario: Log out with no one logged in

- **Given** no person is logged in
- **When** the client attempts to log out
- **Then** authentication fails

### US-1.3 — Role-based access control

#### Scenario: Admin uses an invoicing function

- **Given** a person is logged in with access role "ADMIN"
- **When** the person opens Generate Invoices
- **Then** the system allows access

#### Scenario: Team member is denied an invoicing function

- **Given** a person is logged in with access role "TEAM_MEMBER"
- **When** the person tries to generate invoices
- **Then** access is denied

#### Scenario: Menu shows only permitted functions

- **Given** a person is logged in with access role "TEAM_MEMBER"
- **When** the home screen is shown
- **Then** the menu includes Enter Time, Enter Expense, and My Timesheet
- **And** the menu does not include Employee Maintenance, Generate Invoices, or Approve Time

#### Scenario: Only an admin can grant the admin role

- **Given** a `PROJECT_MANAGER` is logged in
- **When** the project manager tries to give another person the "ADMIN" role
- **Then** access is denied

### US-1.4 — Project scope

#### Scenario: Team member is limited to assigned projects

- **Given** "cole" is a team member assigned to project "P-1001-A"
- **And** project "P-1002-B" exists and "cole" is not assigned
- **When** "cole" opens project "P-1002-B"
- **Then** the system reports that it was not found

#### Scenario: Same person has different power on different projects

- **Given** "cole" is the project manager of "P-1001-A" and a team member on "P-1003-C"
- **When** "cole" tries to approve time on "P-1003-C"
- **Then** access is denied

#### Scenario: Admin can access every project

- **Given** a person is logged in with access role "ADMIN"
- **And** projects exist for several customers
- **When** the admin lists projects
- **Then** projects for every customer are listed
