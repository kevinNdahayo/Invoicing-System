# Feature: User Authorization

**Feature ID:** 1
**Branch pattern:** `feature/01-user-authorization`
**Status:** Draft
**Created:** 2026-11-28
**Input:** Control who can use the invoicing system based on who they are and what access role they have. Support log in and log out. Make sure people only see and change what their job needs.
**Depends on:** —

---

## User Stories

### US-1.1: Log in

**As a** an employee or contractor (owner, admin, project manager, or team member)
**I want to** log in with my username and password
**So that** I can use the parts of the system my access role allows

**Priority:** P1
**Independent test:** Call `login` with a good username and password; the session has that person's access role
**Acceptance scenarios:** see ### US-1.1 under Gherkin AC

### US-1.2: Log out

**As a** person who is logged in
**I want to** log out
**So that** nobody else can keep using the system as me

**Priority:** P1
**Independent test:** Log in, log out, then try a protected action and get a not-authenticated error
**Acceptance scenarios:** see ### US-1.2 under Gherkin AC

### US-1.3: Role-based access control

**As a** the owner
**I want to** setup, invoicing, and approval functions to be limited to the right access roles
**So that** people only do the work they are responsible for

**Priority:** P1
**Independent test:** A `TEAM_MEMBER` session trying to generate invoices gets a Not Authorized Error; an `ADMIN` session is allowed
**Acceptance scenarios:** see ### US-1.3 under Gherkin AC

### US-1.4: Project scope

**As a** the owner
**I want to** project managers and team members to only see the projects they are assigned to
**So that** project and client information is not shown to people who do not need it

**Priority:** P1
**Independent test:** A team member asking for a project they are not assigned to gets a Not Found Error; the owner sees all projects
**Acceptance scenarios:** see ### US-1.4 under Gherkin AC

---

## Requirements

### Functional Requirements

- **FR-001**: The system MUST let a person log in with a username and password.
- **FR-002**: The system MUST only let them in if the username and password match what is stored.
- **FR-003**: If login fails, the system MUST show one generic error. It MUST NOT say whether the username or the password was wrong.
- **FR-004**: When someone logs out, the system MUST end the session so they are no longer authorized on that client.
- **FR-005**: The system MUST reject log out if nobody is logged in.
- **FR-006**: Each person MUST have exactly one **access role**: `OWNER`, `ADMIN`, `PROJECT_MANAGER`, or `TEAM_MEMBER`. (The accounting clerk and the office admin are both `ADMIN`.) Contractors are `TEAM_MEMBER`s.
- **FR-007**: Passwords MUST be stored so they cannot be read back (hashed), and MUST NOT be shown on any screen or in any log.
- **FR-008**: A person who is deactivated (Feature 4) MUST NOT be able to log in, and any session they have MUST stop working on the next protected action.
- **FR-009**: The system MUST be usable by many people at the same time from any location (office or remote) over a secure connection.
- **FR-010**: There MUST be an initial `OWNER` account so the company can log in before anyone else exists.
- **FR-011**: Only the owner MAY give or remove the `ADMIN` access role.

**Billing roles are separate from access roles**

- **FR-012**: A person's **billing role** on a project (Programmer, Project Manager, System Analyst, ...) is separate from their access role. Being a `PROJECT_MANAGER` on one project and a team member on another MUST NOT need two accounts or two logins.
- **FR-013**: A person MAY be project manager on one project and an ordinary team member on another. Project-level permissions MUST be checked per project (see US-1.4).

**Project scope**

- **FR-014**: A `TEAM_MEMBER` MUST only see and enter time or expenses for projects they are assigned to.
- **FR-015**: A `PROJECT_MANAGER` MUST only see, edit, and approve things for projects they manage, plus the projects they are assigned to as a team member.
- **FR-016**: `OWNER` and `ADMIN` MAY see every customer, project, time entry, expense, and invoice.
- **FR-017**: If a person asks for a record outside their scope, the system MUST report Not Found (not Not Authorized) so it does not reveal that the record exists.

---

## Assumptions

- One password per person; username is unique.
- The first owner account is created by a seed/script, not a sign-up screen.
- Accounts for employees and contractors are created in Feature 4. This feature only logs people in and checks what they are allowed to do.
- The company holds no personal data beyond username, password, name, title, and work email (the client confirmed there is no SSN or other personal identifying information in the system; payroll is done elsewhere). Reasonable security is enough; there is no regulated data.
- Password reset/recovery is handled by an `ADMIN` setting a new temporary password in Feature 4.
- Detailed access matrix is in Section 5 of the overview.

---

## Edge Cases

- Empty username or password → `ValidationError`
- Unknown username, wrong password, or inactive person → `NotAuthenticatedError` with the same generic message
- Log out with no session → `NotAuthenticatedError`
- Access role is not allowed to do the function → `NotAuthorizedError`
- Team member or project manager asks for a project outside their scope → `NotFoundError`
- Person is deactivated while logged in → the next protected action returns `NotAuthenticatedError`
- The only `OWNER` tries to remove their own owner role → `ValidationError` (there must always be at least one active owner)

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Bad or inactive credentials never create a session
- **SC-003**: After log out, every protected action returns `NotAuthenticatedError`
- **SC-004**: No stored password can be read back as plain text

---

## Data Ownership & Isolation

- A session belongs to one person. It never acts as someone else.
- Access role and project assignments are read from the stored records at log in and checked again on each protected action.
- Owner and admin can see everything. Everyone else only sees their own projects.

---

## Key Entities

- **Employee**: a person who uses the system (employee or contractor). Has a username, password, access role, and active flag (Feature 4)
- **Session**: the logged-in person's identity for one client (employeeId, username, access role, login time)

---

## Data Model Requirements

### `employees` table

Owned by [Feature 4](feature-04-employee-maintenance.md). Fields used for sign-in:

| Field | Type | Rules |
|---|---|---|
| `employee_id` | Integer | Existing employee |
| `username` | String | Required, unique |
| `password_hash` | String | Required; hash only, never plain text |
| `access_role` | String | `OWNER` / `ADMIN` / `PROJECT_MANAGER` / `TEAM_MEMBER`; checked on every action |
| `is_active` | Boolean | Inactive employees cannot log in |
| `must_change_password` | Boolean | True for a temporary password; forces a change at next login |

### `sessions` table

| Field | Type | Rules |
|---|---|---|
| `session_id` | Integer | Required, unique; assigned automatically, never changes |
| `token` | String | Required, unique |
| `employee_id` | Integer | Required, references `employees.employee_id` |
| `login_at` | DateTime | Required |
| `expiration_date` | DateTime | Required; ended on log out |

---

## Gherkin AC

### US-1.1 — Log in

#### Scenario: Person logs in with valid credentials

- **Given** an active person exists with username "cole" and a password and access role "PROJECT_MANAGER"
- **When** the person submits those credentials
- **Then** the system creates a session
- **And** the session shows the access role

#### Scenario: Person logs in with a wrong password

- **Given** an active person exists with username "cole"
- **When** the person submits username "cole" and an incorrect password
- **Then** the system shows "Invalid username or password"
- **And** no session is created

#### Scenario: Unknown user cannot log in

- **Given** no person exists with username "ghost"
- **When** someone submits username "ghost" and any password
- **Then** the system shows "Invalid username or password"
- **And** no session is created

#### Scenario: Deactivated person cannot log in

- **Given** contractor "sam7" has been deactivated
- **When** "sam7" submits the correct credentials
- **Then** the system shows "Invalid username or password"
- **And** no session is created

### US-1.2 — Log out

#### Scenario: Logged-in person logs out

- **Given** a person is logged in
- **When** the person selects Log out
- **Then** the session ends
- **And** calling any protected operation returns `NotAuthenticatedError`

#### Scenario: Log out with no one logged in

- **Given** no person is logged in
- **When** the client attempts to log out
- **Then** the system returns `NotAuthenticatedError`

### US-1.3 — Role-based access control

#### Scenario: Admin uses an invoicing function

- **Given** a person is logged in with access role "ADMIN"
- **When** the person opens Generate Invoices
- **Then** the system allows access

#### Scenario: Team member is denied an invoicing function

- **Given** a person is logged in with access role "TEAM_MEMBER"
- **When** the person calls Generate Invoices
- **Then** the system returns `NotAuthorizedError`

#### Scenario: Menu shows only permitted functions

- **Given** a person is logged in with access role "TEAM_MEMBER"
- **When** the home screen is shown
- **Then** the menu includes Enter Time, Enter Expense, and My Timesheet
- **And** the menu does not include Employee Maintenance, Generate Invoices, or Approve Time

#### Scenario: Only the owner can grant the admin role

- **Given** an `ADMIN` is logged in
- **When** the admin tries to give another person the "ADMIN" role
- **Then** the system returns `NotAuthorizedError`

### US-1.4 — Project scope

#### Scenario: Team member is limited to assigned projects

- **Given** "cole" is a team member assigned to project "P-1001-A"
- **And** project "P-1002-B" exists and "cole" is not assigned
- **When** "cole" requests project "P-1002-B"
- **Then** the system returns `NotFoundError`

#### Scenario: Same person has different power on different projects

- **Given** "cole" is the project manager of "P-1001-A" and a team member on "P-1003-C"
- **When** "cole" tries to approve time on "P-1003-C"
- **Then** the system returns `NotAuthorizedError`

#### Scenario: Owner can access every project

- **Given** a person is logged in with access role "OWNER"
- **And** projects exist for several customers
- **When** the owner lists projects
- **Then** projects for every customer are returned
