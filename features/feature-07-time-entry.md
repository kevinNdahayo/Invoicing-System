# Feature: Time Entry

**Feature ID:** 7\
**Branch pattern:** `feature/07-time-entry`\
**Status:** Draft\
**Created:** 2026-11-28\
**Input:** Let team members record the hours they worked each day on a project, in a billing role.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md), [Feature 6 — Project Maintenance](feature-06-project-maintenance.md)

---

## User Stories

### US-7.1: Enter time

**As a** team member
**I want to** enter the hours I worked on a project in a role on a date
**So that** my billable hours are captured for invoicing\
**Priority:** P1\
**Independent test:** Enter 8 hours today on "Web Portal" as Programmer; the timesheet shows the entry as ENTERED\
**Acceptance Scenarios:** see ### US-7.1 under Gherkin AC

### US-7.2: Change or delete my time

**As a** team member
**I want to** change or delete a time entry that has not been approved yet
**So that** I can fix mistakes or add things I forgot\
**Priority:** P1\
**Independent test:** Change an ENTERED entry from 8 hours to 6; the timesheet shows 6. Try to change an APPROVED entry; it is rejected\
**Acceptance Scenarios:** see ### US-7.2 under Gherkin AC

### US-7.3: See my timesheet

**As a** team member
**I want to** see my time by day for the current billing period with its status and totals
**So that** I can check what I entered and what is still waiting\
**Priority:** P1\
**Independent test:** Enter 8 hours on 12-01 and 6 hours on 12-02, then open the timesheet for 12-01 to 12-15; both entries are listed and the period total is 14.00\
**Acceptance Scenarios:** see ### US-7.3 under Gherkin AC

### US-7.4: Resubmit denied time

**As a** team member
**I want to** see time my project manager denied, with the reason, and correct it
**So that** it can be approved and billed\
**Priority:** P2\
**Independent test:** Open an entry denied with reason "Wrong project", correct it, and save; its status is ENTERED\
**Acceptance Scenarios:** see ### US-7.4 under Gherkin AC

### US-7.5: Enter time for non-billable internal work

**As a** team member
**I want to** record time on internal projects
**So that** the company knows what internal work costs\
**Priority:** P3\
**Independent test:** Enter 3 hours on internal project "Time Tracker v2", then generate invoices; the entry is not on any invoice\
**Acceptance Scenarios:** see ### US-7.5 under Gherkin AC

---

## Functional Requirements

**What a time entry is**

- **FR-001:** A **time entry** says: *on this project, in this role, on this date, I worked this many hours.* It MUST have a **project role assignment** (which gives the project, the role, and the person), a **work date**, and **hours**.
- **FR-002:** The system MUST NOT ask for start and stop times; only the total hours for the day.
- **FR-003:** Hours MUST be greater than 0 and no more than 24, in steps of 0.25 (quarter hours). One person's entries for one date MUST NOT total more than 24 hours.
- **FR-004:** A time entry MAY have a short **description** (task information) of what was done.
- **FR-005:** Only **billable** time is tracked for billable projects. Personal or non-billed time is not entered. Time on **internal** projects MAY be entered to track cost.
- **FR-006:** A time entry has a **status**: `ENTERED` (not yet reviewed), `APPROVED`, `DENIED`, or `INVOICED`. A new entry starts as `ENTERED`.

**Who, where, and when**

- **FR-007:** A person MAY only enter time for **active** projects they are assigned to, using one of their own assignments (so the right role and rate apply).
- **FR-008:** If a person holds more than one role on the same project, they MUST choose which role the time belongs to.
- **FR-009:** A person MAY enter time for any date from the project start date up to today. Future dates MUST be rejected.
- **FR-010:** The system SHOULD make entry fast: preselect the person's most recently used project and role, and let several entries be added for one day on one screen.
- **FR-011:** Every team member MUST enter time the same way.
- **FR-012:** A person MUST NOT enter, view, or change another person's time. `ADMIN` MAY enter or correct time on behalf of someone (for example for someone on leave); such entries record who entered them.

**Changing entries**

- **FR-013:** A person MAY change or delete their own entries while the status is `ENTERED` or `DENIED`, at any time during the billing period and until the entry is approved.
- **FR-014:** An `APPROVED` or `INVOICED` entry MUST NOT be changed or deleted by the person who entered it. A project manager MAY reopen an approved entry that is not invoiced (Feature 8). After an entry is invoiced nothing can change it.
- **FR-015:** Changing a `DENIED` entry MUST set its status back to `ENTERED` and keep the denial reason in history.
- **FR-016:** The system MUST keep a history of every change to an entry (who, when, old and new value).

**Timesheet**

- **FR-017:** A person's **timesheet** MUST list their entries for a chosen period (default: the current billing period) with date, project, role, hours, and status, and MUST show totals per day and per period.
- **FR-018:** The timesheet MUST make it easy to see which weekdays have no time at all.

---

## Assumptions

- **A-1:** Time is best entered daily, but entries can be added or fixed any time before approval.
- **A-2:** A day with no time simply has no entry; the system does not record sick days or vacation.
- **A-3:** Entering time never affects pay. Time is accepted on any day, including holidays.
- **A-4:** The role on an entry comes from the assignment, so one person can be billed at different rates for different work on the same project.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Hours of 0 or less, more than 24, or not in quarter-hour steps. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-003 |
| EC-2 | Entries for one person on one date would total more than 24 hours. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-003 |
| EC-3 | Work date in the future or before the project start date. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-009 |
| EC-4 | The project is not `ACTIVE`. | Rejected as an invalid status transition (409 Conflict). | FR-007 |
| EC-5 | The person is not assigned to the project. | Returns 404 Not Found. | FR-007 |
| EC-6 | Changing or deleting an `APPROVED` or `INVOICED` entry. | Rejected as an invalid status transition (409 Conflict). | FR-014 |
| EC-7 | A team member asks for someone else's entry. | Returns 404 Not Found. | FR-012 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** Entering one day's time takes under 30 seconds in user testing.
- **SC-3:** An `APPROVED` or `INVOICED` entry can never be changed by the person who entered it.
- **SC-4:** No person has more than 24 hours on one date.

---

## Data Ownership & Isolation

- A time entry belongs to one person. Only they (and admin on their behalf) can add or change it.
- The project manager of the project can review it but not edit hours.

---

## Key Entities

- **Time Entry**: hours worked on one date under one project role assignment, with status, description, and history

---

## Data Model Requirements

### `project_time` table

| Field | Type | Rules |
|---|---|---|
| `time_entry_id` | Integer | Required; unique |
| `project_id` | Integer | Required; references `projects.project_id` |
| `assignment_id` | Integer | Required; references `project_role_assignments.assignment_id` |
| `date` | Date | Required; not in the future; not before project start |
| `hours` | Decimal | Required; > 0; ≤ 24; quarter-hour steps; ≤ 24 per person per day |
| `description` | String | Optional |
| `status` | String | Required; `ENTERED` / `APPROVED` / `DENIED` / `INVOICED`; default `ENTERED` |
| `denial_reason` | String | Required when `DENIED` |
| `approved_by` | Integer | Optional; references `employees.employee_id` |
| `approved_at` | DateTime | Optional |
| `line_item_id` | Integer | Optional; references `invoice_line_items.line_item_id` |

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
- **Then** the system rejects it with a validation error
- **And** nothing is saved

#### Scenario: Day total cannot exceed 24 hours

- **Given** "Cole" already has 20 hours today
- **When** Cole enters 6 more hours
- **Then** the system rejects it with a validation error

#### Scenario: Closed project refuses time

- **Given** "Web Portal" is CLOSED
- **When** Cole enters time on it
- **Then** the system rejects it with a validation error

#### Scenario: Future date is rejected

- **Given** "Cole" is entering time
- **When** Cole enters a date tomorrow
- **Then** the system rejects it with a validation error

### US-7.2 — Change or delete my time

#### Scenario: Entry can be changed before approval

- **Given** "Cole" has an ENTERED entry of 8 hours
- **When** Cole changes it to 6 hours
- **Then** the entry shows 6 hours
- **And** the change is in the entry history

#### Scenario: Approved entry cannot be changed

- **Given** "Cole" has an APPROVED entry
- **When** Cole tries to change its hours
- **Then** the system rejects it as an invalid status transition

#### Scenario: Cole cannot touch someone else's time

- **Given** "Sam" has an entry
- **When** Cole opens it
- **Then** the system reports that it was not found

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
