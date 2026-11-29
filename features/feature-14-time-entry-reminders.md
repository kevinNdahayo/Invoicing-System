# Feature: Time Entry Reminders

**Feature ID:** 14\
**Branch pattern:** `feature/14-time-entry-reminders`\
**Status:** Draft\
**Created:** 2026-11-28\
**Input:** Email people each morning when they have not entered time for the previous working day.\
**Depends on:** [Feature 4 — Employee Maintenance](feature-04-employee-maintenance.md), [Feature 6 — Project Maintenance](feature-06-project-maintenance.md), [Feature 7 — Time Entry](feature-07-time-entry.md)

---

## User Stories

### US-14.1: Get a daily reminder

**As a** team member
**I want to** get a reminder when I did not enter time yesterday
**So that** I do not forget and nobody has to chase me\
**Priority:** P1\
**Independent test:** Cole is assigned to an active project and entered no time on the previous working day; at the reminder time Cole is emailed a reminder for that day\
**Acceptance Scenarios:** see ### US-14.1 under Gherkin AC

### US-14.2: See my projects in the reminder

**As a** team member
**I want to** see the projects I am assigned to in the reminder with a link to enter time
**So that** entering time takes one click\
**Priority:** P2\
**Independent test:** Cole is assigned to "Web Portal" and "Data Warehouse" and misses a day; the reminder lists both projects with links to enter time\
**Acceptance Scenarios:** see ### US-14.2 under Gherkin AC

### US-14.3: Set the reminder schedule

**As an** admin
**I want to** set what time the reminders are sent and which days count
**So that** reminders arrive when they are useful\
**Priority:** P3\
**Independent test:** Set the reminder time to 8:30 AM; the next reminders are sent at 8:30 AM\
**Acceptance Scenarios:** see ### US-14.3 under Gherkin AC

---

## Functional Requirements

**When reminders go out**

- **FR-001:** Every working day (Monday to Friday) at the **reminder time** (default 8:00 AM company time) the system MUST email each active person assigned to at least one active billable or internal project who has **no time entry** for the previous working day.
- **FR-002:** A reminder MUST NOT be sent to a person who has entered any time for that day, who is deactivated, or who has no active assignments.
- **FR-003:** The reminder MUST only say that no time was entered for the day (for example "You haven't entered time for Tuesday").
- **FR-004:** Employees MUST NOT be able to turn the reminders off. An `ADMIN` MAY exclude a person for a date range (for example, a long vacation or leave).
- **FR-005:** People MAY mark a day as **not working** so they stop being reminded for it (also removing them from the missing-time list in Feature 8).

**What reminders contain**

- **FR-006:** A reminder MUST include the date missing, a list of the person's active projects and roles with links to enter time, and a link to the timesheet.
- **FR-007:** If a person misses several days in a row, one reminder MUST list all the missing days (not one email per day).

**Settings**

- **FR-008:** The reminder time, the days included, and an optional list of company holidays MUST be settings that an `ADMIN` can change. On a company holiday no reminders are sent.
- **FR-009:** The system MUST record each reminder sent (person, date missing, time sent) and MUST NOT send the same reminder twice for the same missing day within one day.

---

## Assumptions

- **A-1:** Time should be entered daily; weekly entry gets forgotten.
- **A-2:** Reminders are sent by email only.

---

## Edge Cases

| ID | Situation | Expected behavior | Related |
|---|---|---|---|
| EC-1 | The person has no active assignment. | No reminder is sent. | FR-002 |
| EC-2 | The day is a weekend or a company holiday. | No reminder is sent. | FR-001, FR-008 |
| EC-3 | The person marked the day as not working. | No reminder is sent. | FR-005 |
| EC-4 | The person missed several days in a row. | One email lists all the missing days. | FR-007 |

---

## Success Criteria

- **SC-1:** Every scenario under Gherkin AC passes.
- **SC-2:** No person who entered time for a day gets a reminder for that day.
- **SC-3:** No person gets more than one reminder email per day.

---

## Data Ownership & Isolation

- Reminders are only sent to the person concerned; the admin can see the log.

---

## Key Entities

- **Reminder Setting**: send time, days included, and company holidays
- **Reminder Record**: a reminder sent: person, missing dates, sent time
- **Not-Working Day**: a day a person or manager has marked as not working

---

## Data Model Requirements

### `reminder_settings` table

| Field | Type | Rules |
|---|---|---|
| `setting_id` | Integer | Required; unique |
| `send_time` | Time | Required; default 08:00 |
| `days` | String | Required; default Monday–Friday |
| `holidays` | String | Optional |

### `reminders` table

| Field | Type | Rules |
|---|---|---|
| `reminder_id` | Integer | Required; unique |
| `employee_id` | Integer | Required; references `employees.employee_id` |
| `missing_date` | Date | Required; unique per employee |
| `sent_at` | DateTime | Required |

### `not_working_days` table

| Field | Type | Rules |
|---|---|---|
| `not_working_day_id` | Integer | Required; unique |
| `employee_id` | Integer | Required; references `employees.employee_id` |
| `start_date` | Date | Required |
| `end_date` | Date | Required; not before `start_date` |
| `marked_by` | Integer | Required; references `employees.employee_id` |

---

## Gherkin AC

### US-14.1 — Get a daily reminder

#### Scenario: Missing time triggers a reminder

- **Given** "Cole" is assigned to an active project and entered no time on Tuesday
- **When** Wednesday 8:00 AM arrives
- **Then** Cole is emailed that he has not entered time for Tuesday

#### Scenario: No reminder when time was entered

- **Given** "Cole" entered 8 hours on Tuesday
- **When** Wednesday 8:00 AM arrives
- **Then** Cole gets no reminder

#### Scenario: Reminders skip weekends

- **Given** "Cole" entered nothing on Friday
- **When** Saturday arrives
- **Then** no reminder is sent on Saturday
- **And** Monday's reminder lists Friday

#### Scenario: Several missing days in one email

- **Given** "Cole" entered nothing on Monday and Tuesday
- **When** Wednesday 8:00 AM arrives
- **Then** Cole gets one email listing Monday and Tuesday

#### Scenario: Person cannot opt out

- **Given** "Cole" tries to turn off reminders
- **When** he looks for the setting
- **Then** there is no setting available to him

### US-14.2 — See my projects in the reminder

#### Scenario: Reminder lists projects and links

- **Given** "Cole" is assigned to "Web Portal" and "Data Warehouse"
- **When** a reminder is sent
- **Then** it lists both projects and roles with links to enter time

### US-14.3 — Set the reminder schedule

#### Scenario: Admin changes the send time

- **Given** the reminder time is 8:00 AM
- **When** the admin sets 8:30 AM
- **Then** reminders are sent at 8:30 AM

#### Scenario: Holidays are skipped

- **Given** 12-25 is a company holiday
- **When** 12-26 arrives
- **Then** no one is reminded about 12-25

#### Scenario: Admin excludes a person on leave

- **Given** "Sam" is excluded from 12-20 to 01-03
- **When** reminders run on 12-22
- **Then** Sam gets no reminder
