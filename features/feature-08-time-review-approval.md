# Feature: Time Review and Approval

**Feature ID:** 8\
**Branch pattern:** `feature/08-time-review-approval`\
**Status:** Draft\
**Created:** 2026-11-28\
**Input:** Let project managers approve or deny their team's time and see who has not entered time.\
**Depends on:** [Feature 1 — User Authorization](feature-01-user-authorization.md), [Feature 7 — Time Entry](feature-07-time-entry.md)

---

## User Stories

### US-8.1: Review time waiting for approval

**As a** project manager
**I want to** see all entered time on my projects that is waiting for review, grouped by person
**So that** I can check it before it is billed\
**Priority:** P1\
**Independent test:** Log in as the manager of Web Portal and open the review list; only ENTERED entries on projects they manage are listed\
**Acceptance Scenarios:** see ### US-8.1 under Gherkin AC

### US-8.2: Approve time

**As a** project manager
**I want to** approve one entry, selected entries, or a whole person/period at once
**So that** it becomes billable and no longer changes\
**Priority:** P1\
**Independent test:** Approve Sam's 10 ENTERED entries for 12-01 to 12-15 in one action; all 10 are APPROVED and Sam can no longer change them\
**Acceptance Scenarios:** see ### US-8.2 under Gherkin AC

### US-8.3: Deny time

**As a** project manager
**I want to** deny an entry with a reason
**So that** the person can correct it\
**Priority:** P1\
**Independent test:** Deny an entry with reason "Wrong project"; the entry is DENIED and the person sees the reason on their timesheet\
**Acceptance Scenarios:** see ### US-8.3 under Gherkin AC

### US-8.4: See who is missing time

**As a** project manager
**I want to** see which people on my projects have not entered time for the period
**So that** I can ask them to enter it before invoicing\
**Priority:** P1\
**Independent test:** A person assigned to the manager's active project has no time for the previous weekday; the missing-time list shows that person and date\
**Acceptance Scenarios:** see ### US-8.4 under Gherkin AC

### US-8.5: Reopen approved time

**As a** project manager
**I want to** take back an approval before the time is invoiced
**So that** mistakes found later can be fixed\
**Priority:** P2\
**Independent test:** Reopen an APPROVED entry that is not invoiced, with a reason; it is ENTERED again and the person is notified\
**Acceptance Scenarios:** see ### US-8.5 under Gherkin AC

---

## Functional Requirements

**Review**

- **FR-001:** A project manager MUST see the time entries of the projects they manage with status `ENTERED`, showing person, date, project, role, hours, description, and rate.
- **FR-002:** The review list MUST be filterable by project, person, date range, and status, and MUST show totals of hours and dollars.
- **FR-003:** The project manager is **responsible** for their team's time: if someone's time is not entered, it is the manager's job to get it entered. The accounting clerk MUST NOT be the one who chases people (see US-8.4).

**Approve and deny**

- **FR-004:** Approving an entry MUST set its status to `APPROVED` and record who approved it and when.
- **FR-005:** A project manager MAY approve many entries in one action (for a person, a project, or a date range).
- **FR-006:** Denying an entry MUST require a **reason**, set its status to `DENIED`, and notify the person by email and on their timesheet.
- **FR-007:** Only `APPROVED` time MAY be used to create invoice lines (Feature 11).
- **FR-008:** A project manager MUST NOT approve their own time. Their time MUST be approved by an `ADMIN`.
- **FR-009:** A project manager MAY only approve or deny time on projects they manage. `ADMIN` MAY approve or deny time on any project (the admin can cover for an absent manager) and MAY view the review list and the missing-time list.

**Reopening**

- **FR-010:** A project manager (or `ADMIN`) MAY reopen an `APPROVED` entry that is not `INVOICED`. It MUST return to `ENTERED` with a recorded reason and the person is notified. If the entry is already on a pending invoice, the system MUST warn that the invoice line will be recalculated or the invoice voided (Feature 10).
- **FR-011:** An `INVOICED` entry MUST NOT be reopened by anyone. Corrections are made as credits on a later invoice.

**Missing time**

- **FR-012:** The **missing-time list** MUST show, for each person assigned to the project manager's active projects, the working days (Monday to Friday) in the chosen date range on which they have no time entries at all.
- **FR-013:** The list is informational: the system does not know if someone was sick, on vacation, or on a holiday. A project manager can mark a day as "not working" for a person to hide it from the list.
- **FR-014:** A person who is deactivated MUST NOT appear.

---

## Assumptions

- **A-1:** The project manager is responsible for getting missing time entered; the accounting clerk's work starts once time is approved.
- **A-2:** The admin is the backup approver when a manager is away, and approves the managers' own time.
- **A-3:** Entries are usually approved together for a whole billing period.
- **A-4:** Billing periods are two weeks by default; a project can bill weekly or monthly (Feature 6).

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | Denying an entry without a reason. | Rejected with a validation error (400 Bad Request); nothing is saved. | FR-006 |
| EC-2 | Approving time on a project the manager does not manage. | Returns 404 Not Found. | FR-009 |
| EC-3 | A project manager approves their own time. | Access denied (403 Forbidden). | FR-008 |
| EC-4 | Reopening an `INVOICED` entry. | Rejected as an invalid status transition (409 Conflict). | FR-011 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** No invoice line is ever created from time that is not `APPROVED`.
- **SC-3:** Every approval and denial records who did it and when.
- **SC-4:** A manager can approve a person's whole billing period in one action.

---

## Data Ownership & Isolation

- A project manager only sees time on their projects.
- Approval records belong to the entry and cannot be edited.

---

## Key Entities

- **Time Approval Record**: who approved, denied, or reopened an entry, when, and why (kept in the entry's history)

---

## Data Model Requirements

### `project_time` table

Owned by [Feature 7](feature-07-time-entry.md).

| Field | Type | Rules |
|---|---|---|
| `time_entry_id` | Integer | Required; unique |
| `status` | String | Required; `ENTERED` / `APPROVED` / `DENIED` / `INVOICED` |
| `denial_reason` | String | Required when `DENIED` |
| `approved_by` | Integer | Required when `APPROVED`; references `employees.employee_id`; not the entry's own person |
| `approved_at` | DateTime | Required when `APPROVED` |

### `time_approvals` table

| Field | Type | Rules |
|---|---|---|
| `approval_id` | Integer | Required; unique |
| `time_entry_id` | Integer | Required; references `project_time.time_entry_id` |
| `action` | String | Required; `APPROVE` / `DENY` / `REOPEN` |
| `reason` | String | Required for `DENY` and `REOPEN` |
| `acted_by` | Integer | Required; references `employees.employee_id` |
| `acted_at` | DateTime | Required |

---

## Gherkin AC

### US-8.1 — Review time waiting for approval

#### Scenario: Manager sees time waiting on their projects

- **Given** "Cole" is project manager of "Web Portal"
- **And** team members entered time on "Web Portal" and on another manager's project
- **When** Cole opens Review Time
- **Then** only entries for "Web Portal" with status ENTERED are listed
- **And** totals of hours and dollars are shown

### US-8.2 — Approve time

#### Scenario: Manager approves a whole period for one person

- **Given** "Sam" has 10 ENTERED entries on "Web Portal" for 12-01 to 12-15
- **When** the manager approves all of Sam's entries for that period
- **Then** all 10 are APPROVED
- **And** approver and time are recorded
- **And** Sam can no longer change them

#### Scenario: Manager cannot approve their own time

- **Given** the manager has ENTERED time on their own project
- **When** the manager tries to approve it
- **Then** access is denied
- **And** only an admin can approve it

#### Scenario: Manager cannot approve another manager's project

- **Given** project "Data Warehouse" is managed by someone else
- **When** the manager tries to approve its time
- **Then** the system reports that it was not found

### US-8.3 — Deny time

#### Scenario: Manager denies with a reason

- **Given** "Sam" has an ENTERED entry
- **When** the manager denies it with reason "Wrong project"
- **Then** the entry is DENIED
- **And** Sam is emailed the reason

#### Scenario: Reason is required

- **Given** "Sam" has an ENTERED entry
- **When** the manager denies it without a reason
- **Then** the system rejects it with a validation error

### US-8.4 — See who is missing time

#### Scenario: Missing days are listed

- **Given** "Cole" has no entries on Monday and Tuesday
- **And** the manager manages a project Cole is assigned to
- **When** the manager opens Missing Time for that week
- **Then** Cole is listed with Monday and Tuesday

#### Scenario: Manager hides a day off

- **Given** "Cole" is listed for Monday
- **When** the manager marks Monday as not working for Cole
- **Then** Monday is no longer listed for Cole

### US-8.5 — Reopen approved time

#### Scenario: Manager reopens approved time

- **Given** an APPROVED entry that is not invoiced
- **When** the manager reopens it with reason "Hours were wrong"
- **Then** the entry is ENTERED
- **And** the person is notified

#### Scenario: Invoiced time cannot be reopened

- **Given** an INVOICED entry
- **When** the manager tries to reopen it
- **Then** the system rejects it as an invalid status transition
