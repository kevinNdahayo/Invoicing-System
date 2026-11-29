# Feature: Time Entry

**Feature ID:** 7
**Branch pattern:** `feature/07-time-entry`
**Status:** Draft
**Created:** 2026-11-28
**Input:** Let employees and contractors record the billable hours they worked each day: which project, which billing role, which date, how many hours. Make it quick, allow changes until time is approved, and keep a record of where the time stands (entered, approved, denied, invoiced).
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md), [Feature 6 — Project Maintenance](feature-06-project-maintenance.md)

---

## User Stories

### US-7.1: Enter time

**As a** team member (employee or contractor)
**I want to** enter the hours I worked on a project in a role on a date
**So that** my billable hours are captured for invoicing

**Priority:** P1
**Independent test:** Enter 8 hours on "Web Portal" as Programmer for today; it shows on my timesheet as Entered
**Acceptance scenarios:** see ### US-7.1 under Gherkin AC

### US-7.2: Change or delete my time

**As a** team member
**I want to** change or delete a time entry that has not been approved yet
**So that** I can fix mistakes or add things I forgot

**Priority:** P1
**Independent test:** Change 8 hours to 6; the new value is shown. An approved entry cannot be changed
**Acceptance scenarios:** see ### US-7.2 under Gherkin AC

### US-7.3: See my timesheet

**As a** team member
**I want to** see my time by day for the current billing period with its status and totals
**So that** I can check what I entered and what is still waiting

**Priority:** P1
**Independent test:** My timesheet lists each day, project, role, hours, and status with period totals
**Acceptance scenarios:** see ### US-7.3 under Gherkin AC

### US-7.4: Resubmit denied time

**As a** team member
**I want to** see time my project manager denied, with the reason, and correct it
**So that** it can be approved and billed

**Priority:** P2
**Independent test:** A denied entry shows the reason; after I correct it, its status is Entered again
**Acceptance scenarios:** see ### US-7.4 under Gherkin AC

### US-7.5: Enter time for non-billable internal work

**As a** team member
**I want to** record time on internal projects
**So that** the company knows what internal work costs

**Priority:** P3
**Independent test:** Enter 3 hours on an internal project; it shows in my timesheet and never reaches an invoice
**Acceptance scenarios:** see ### US-7.5 under Gherkin AC

---

## Requirements

### Functional Requirements

**What a time entry is**

- **FR-001**: A **time entry** says: *on this project, in this role, on this date, I worked this many hours.* It MUST have a **project role assignment** (which gives the project, the role, and the person), a **work date**, and **hours**.
- **FR-002**: The system MUST NOT ask for start and stop times; only the total hours for the day.
- **FR-003**: Hours MUST be greater than 0 and no more than 24, in steps of 0.25 (quarter hours). One person's entries for one date MUST NOT total more than 24 hours.
- **FR-004**: A time entry MAY have a short **description** (task information) of what was done.
- **FR-005**: Only **billable** time is tracked for billable projects. Personal or non-billed time is not entered. Time on **internal** projects MAY be entered to track cost.
- **FR-006**: A time entry has a **status**: `ENTERED` (not yet reviewed), `APPROVED`, `DENIED`, or `INVOICED`. A new entry starts as `ENTERED`.

**Who, where, and when**

- **FR-007**: A person MAY only enter time for **active** projects they are assigned to, using one of their own assignments (so the right role and rate apply).
- **FR-008**: If a person holds more than one role on the same project, they MUST choose which role the time belongs to.
- **FR-009**: A person MAY enter time for any date from the project start date up to today. Future dates MUST be rejected.
- **FR-010**: The system SHOULD make entry fast: preselect the person's most recently used project and role, and let several entries be added for one day on one screen.
- **FR-011**: A contractor MUST be able to enter time exactly like an employee.
- **FR-012**: A person MUST NOT enter, view, or change another person's time. `OWNER` and `ADMIN` MAY enter or correct time on behalf of someone (for example for someone on leave); such entries record who entered them.

**Changing entries**

- **FR-013**: A person MAY change or delete their own entries while the status is `ENTERED` or `DENIED`, at any time during the billing period and until the entry is approved.
- **FR-014**: An `APPROVED` or `INVOICED` entry MUST NOT be changed or deleted by the person who entered it. A project manager MAY reopen an approved entry that is not invoiced (Feature 8). After an entry is invoiced nothing can change it.
- **FR-015**: Changing a `DENIED` entry MUST set its status back to `ENTERED` and keep the denial reason in history.
- **FR-016**: The system MUST keep a history of every change to an entry (who, when, old and new value).

**Timesheet**

- **FR-017**: A person's **timesheet** MUST list their entries for a chosen period (default: the current billing period) with date, project, role, hours, and status, and MUST show totals per day and per period.
- **FR-018**: The timesheet MUST make it easy to see which weekdays have no time at all.

---

## Assumptions

- Best policy is entering time every day, because people forget; but entries can be added or fixed any time before approval.
- The old process was a shared spreadsheet with a tab per project and a row per person; this system replaces it.
- The system does not know whether a person was sick or on vacation; no time is simply no entry.
- Employees are salaried, so entering time never affects their pay. About ten official holidays exist; the system does not need a holiday calendar to accept time.
- The role on an entry comes from the assignment, so the same person can be billed at a senior rate for coding and the project manager rate for management on the same project.
- Quarter-hour steps are a design choice; the client only said "hours".

---

## Edge Cases

- Hours of 0, negative, or more than 24 → `ValidationError`
- A day that would exceed 24 hours in total → `ValidationError`
- Date in the future → `ValidationError`
- Date before the project start → `ValidationError`
- Project not Active, or person not assigned → `ValidationError` / `NotFoundError`
- Editing an Approved or Invoiced entry → `ConflictError`
- Editing someone else's entry as a team member → `NotFoundError`

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Entering one day's time takes under 30 seconds in user testing
- **SC-003**: An Approved or Invoiced entry can never be changed by the person who entered it
- **SC-004**: No person has more than 24 hours on a date

---

## Data Ownership & Isolation

- A time entry belongs to one person. Only they (and owner/admin on their behalf) can add or change it.
- The project manager of the project can review it but not edit hours.

---

## Key Entities

- **Time Entry**: hours worked on one date under one project role assignment, with status, description, and history

---

## Data Model Requirements

### `project_time` table

Sheet: **Project Timeline** (time entries). Project, role, rate and person come from the assignment.

| Field | Type | Rules |
|---|---|---|
| `time_entry_id` | Integer | Required, unique; assigned automatically, never changes |
| `project_id` | Integer | References `projects.project_id` |
| `assignment_id` | Integer | References `project_role_assignments.assignment_id`; required |
| `date` | Date | Required; not in the future; not before project start |
| `hours` | Decimal | > 0 and ≤ 24, quarter-hour steps; ≤ 24 per person per day |
| `description` | String | Optional task information |
| `status` | String | `ENTERED` / `APPROVED` / `DENIED` / `INVOICED` |
| `denial_reason` | String | Required when `DENIED` |
| `approved_by` | Integer | References `employees.employee_id`; set by [Feature 8](feature-08-time-review-approval.md) |
| `approved_at` | DateTime | Set by [Feature 8](feature-08-time-review-approval.md) |
| `line_item_id` | Integer | References `invoice_line_items.line_item_id`; set when invoiced |

---

## Gherkin AC

### US-7.1 — Enter time

#### Scenario: Team member enters time

- **Given** "Cole" is assigned as Programmer on active project "Web Portal"
- **When** Cole enters 8 hours for today on "Web Portal" as Programmer
- **Then** the entry is saved with status ENTERED
- **And** it shows on his timesheet

#### Scenario: Person with two roles chooses one

- **Given** "Cole" is Project Manager and Senior Programmer on "Web Portal"
- **When** Cole enters 3 hours as Senior Programmer
- **Then** the entry uses the Senior Programmer role and rate

#### Scenario: Hours must be valid

- **Given** "Cole" is entering time
- **When** Cole enters 25 hours
- **Then** the system gives a validation error
- **And** nothing is saved

#### Scenario: Day total cannot exceed 24 hours

- **Given** "Cole" already has 20 hours today
- **When** Cole enters 6 more hours
- **Then** the system gives a validation error

#### Scenario: Closed project refuses time

- **Given** "Web Portal" is CLOSED
- **When** Cole enters time on it
- **Then** the system gives a validation error

#### Scenario: Future date is rejected

- **Given** "Cole" is entering time
- **When** Cole enters a date tomorrow
- **Then** the system gives a validation error

### US-7.2 — Change or delete my time

#### Scenario: Entry can be changed before approval

- **Given** "Cole" has an ENTERED entry of 8 hours
- **When** Cole changes it to 6 hours
- **Then** the entry shows 6 hours
- **And** the change is in the entry history

#### Scenario: Approved entry cannot be changed

- **Given** "Cole" has an APPROVED entry
- **When** Cole tries to change its hours
- **Then** the system gives a conflict error

#### Scenario: Cole cannot touch someone else's time

- **Given** "Sam" has an entry
- **When** Cole requests it
- **Then** the system returns `NotFoundError`

### US-7.3 — See my timesheet

#### Scenario: Timesheet shows period totals

- **Given** "Cole" entered 8 hours on 12-01 and 6 hours on 12-02
- **When** Cole opens his timesheet for 12-01 to 12-15
- **Then** both entries show with status
- **And** the period total is 14.00

#### Scenario: Days without time are visible

- **Given** "Cole" has no entry for Wednesday 12-03
- **When** Cole opens his timesheet
- **Then** 12-03 is marked as having no time

### US-7.4 — Resubmit denied time

#### Scenario: Denied entry shows the reason

- **Given** "Cole" has an entry denied with reason "Wrong project"
- **When** Cole opens it
- **Then** the reason "Wrong project" is shown

#### Scenario: Correcting a denied entry resets its status

- **Given** "Cole" has a DENIED entry
- **When** Cole corrects the project and saves
- **Then** the status is ENTERED
- **And** the denial is kept in history

### US-7.5 — Enter time for non-billable internal work

#### Scenario: Internal time is tracked but never invoiced

- **Given** an internal project "Time Tracker v2" is ACTIVE and "Cole" is assigned
- **When** Cole enters 3 hours
- **Then** the entry is saved
- **And** it is never included when invoices are generated
