# Invoicing System — Requirements Specification

Generated from the two recorded client sessions (see Appendix A). Each feature has its own spec file in this folder.

## 1. Purpose and How to Read This Document

This document describes how the **Invoicing System** is going to work and lists its requirement specifications. It was written from two recorded sessions: a client interview (Part 1) and a follow-up working session on the data model and features (Part 2). The requirements follow the same format as the Warehouse specs: one feature per spec with user stories, functional requirements (FR), assumptions, edge cases, success criteria (SC), data ownership, key entities, and Gherkin acceptance criteria.

Sections 2 to 9 explain the business and the overall design. Section 10 holds the 14 feature specifications. Section 11 lists the open questions that must be confirmed with the client. Appendix A traces requirements back to the recordings.

Words in `MONOSPACE` are values or error names. "MUST" means required, "MAY" means optional. Each feature is also delivered as its own markdown file in the same format as the Warehouse repo.

## 2. Business Background

The client is a company that builds **custom software projects for other companies**. They have had about 20 different clients over the last year. Projects run from about 3 months to 18 months; large ones are split into smaller projects. They do not sell packaged software, so every customer has a different problem.

- **Staff:** All employees are **salaried** (paid a fixed amount each month), so they are not paid by the hour. They still must record their time because the **company bills customers by the hour**. Some work is done by **contractors** who are not employees but record hours the same way.
- **Roles and rates:** People have wide skills and play different roles on different projects, and even different roles on the same project. A project manager who also writes code is billed at the senior programmer rate for coding time and at the project manager rate for management time. Each role has an hourly rate (for example, a programmer at 125.00 an hour).
- **Rates by project:** Rates are agreed in the customer's contract and can differ between customers and between projects. Next year the company may raise rates for new customers while existing ones keep their agreed rate. So rates are kept **by role, by project**.
- **Billing:** Customers are normally billed **every two weeks** for the work done. Some projects could bill weekly or monthly. Each customer has payment terms of **15 or 30 days**.
- **Customers and contacts:** Each customer has a name, mailing address, and customer number. Each project has its own sponsor and contact people at the customer (name, phone, email), and invoices go to the contact on the project.
- **Budgets:** Each project has a budget and an estimated start and end date. Budgets are estimates. If the total drifts by about 10% the customer is told; a 50% or 100% overrun would be a bad surprise and must not happen.
- **People in the company:** An owner, an office admin / accounting clerk, three project managers, and team members (programmers, analysts, graphic artists, and others).

## 3. Current Problems and Goals

### 3.1 Problems today

- Time is collected in a **shared spreadsheet** with a tab per project. Nobody likes entering time, so it is late or missing, and the accounting clerk has to chase people at the end of each two-week period.
- Invoices are built **manually**: the clerk gathers everyone's time, copies the previous invoice into a Word document, and edits it, so they all look "sort of the same" but take a lot of time to produce.
- Invoices are **mailed or faxed** and sometimes get lost.
- Project managers cannot easily see how much of a project's budget has been spent.

### 3.2 Goals of the new system

1. Make it **easy to enter time** (ideally every day) and **remind** people who forget, so the clerk does not have to chase them.
2. Let project managers **review and approve** their team's time so that only checked time is billed.
3. **Generate invoices automatically** from approved time and expenses, summarized by role, with one button for all projects.
4. **Send invoices by email** to the right contact on each project, with a PDF the customer can print.
5. Let project managers **track each project's budget** against what has been spent.
6. Keep the information **private** to the company with reasonable security, and usable by many people from anywhere.

## 4. Scope

### 4.1 In scope (this version)

- Log in, roles, and what each person may do (Feature 1).
- Maintaining our company, customers, employees/contractors, billing roles, and projects with their rates, contacts, and assignments (Features 2–6).
- Entering, reviewing, approving, and reminding about time (Features 7, 8, 14) and entering expenses with receipts (Feature 9).
- Generating, editing, approving, and sending invoices, including credits and discounts (Features 10–12).
- Project budget tracking (Feature 13).

### 4.2 Out of scope (not requested or explicitly excluded)

- **Payroll** and anything about pay — employees are paid by a separate payroll system; the system holds no social security numbers or pay rates for people.
- Recording **payments received**, aging reports, and collections.
- Taxes, multiple currencies, and fixed-fee/milestone billing.
- Tracking personal time, vacation, sick days, or holiday pay.
- Selling packaged software or inventory (the company only builds custom software).
- Mobile apps (the web application is expected to be usable from any location; native apps are not required).

## 5. Users and Access Roles

The system has four **access roles**. They are different from **billing roles** (Programmer, Project Manager, ...), which only decide the billing rate on a project.

| Access role | Who | Main work in the system |
|---|---|---|
| `OWNER` | The company owner | Can do everything, because if someone is away someone else must be able to do it. Appoints the admin (the accounting clerk) and approves project managers' own time. |
| `ADMIN` | Office admin / accounting clerk | Maintains the one-time data (company, customers, people, billing roles), enters expenses, generates and sends invoices, and sees what is waiting. Does most of what the owner does. |
| `PROJECT_MANAGER` | Three project managers | Sets up projects, project roles, rates, and assignments; reviews and approves time; approves invoices; tracks the budget; makes sure their team enters time. |
| `TEAM_MEMBER` | Employees and contractors | Log in, enter time and expenses on projects they are assigned to, and maintain their own profile. |

### 5.1 Access matrix

V = view, E = add/edit, A = approve/deny, G = generate/send, "own" = only their own projects or own records, — = no access.

| Function (Feature) | OWNER | ADMIN | PROJECT_MANAGER | TEAM_MEMBER |
|---|---|---|---|---|
| Log in / out, own profile (1, 4) | E | E | E | E |
| Company information (2) | E | E | — | — |
| Customers and customer rates (3) | E | E | V | — |
| Employees and contractors (4) | E | E (not owner/admin roles) | V list | own profile |
| Billing roles and standard rates (5) | E | E | V | — |
| Projects, project roles, assignments (6) | E | E | E own; may add new | V own (no rates/budget) |
| Enter time (7) | E | E (on behalf) | E own | E own |
| Review / approve time (8) | A all | V | A own projects | — |
| Enter expenses (9) | E | E | E own | E own |
| View / edit invoices (10) | E | E | V own | — |
| Generate invoices (11) | G | G | — | — |
| Approve invoices (12) | A all | — | A own projects | — |
| Send invoices (12) | G | G | — | — |
| Project budget tracking (13) | V all | V all | V own | — |
| Time reminders (14) — settings | E | E | — | receive |

A person MAY be project manager on one project and a team member on another, so project-level permissions are always checked per project. A contractor is a team member with a "contractor" flag.

## 6. How the System Works

### 6.1 End-to-end flow

```
 SET UP (admin/owner)        PROJECT (manager)         DAILY WORK (team)
 company, roles, people  ->  project, roles, rates, -> enter time + expenses
 customers, rates            contacts, assignments     (reminders if missing)
                                                              |
 BUDGET (manager)  <-  SEND (admin)  <-  APPROVE INVOICE  <-  GENERATE INVOICES  <-  REVIEW TIME
 spent vs budget       email PDF,        (manager)             (admin, one button)    (manager approves
                       status INVOICED   status APPROVED       status PENDING          or denies)
```

1. **Set up (one time, by admin/owner).** Enter our company information and remit-to details; add billing roles with standard rates; add employees and contractors with their access role.
2. **Customer and project (by admin and project manager).** When a contract is signed, the customer is added with payment terms (15 or 30 days) and agreed role rates. The project manager sets up each project: name, description, dates, budget, contacts (sponsor and invoice recipient), the billing roles with rates, and assigns people to roles. Projects start as Pending and become Active when ready.
3. **Daily work (team members).** Each day people enter the **hours they worked on a project in a role**. If someone forgets, they are reminded by email the next morning. Expenses (travel, software, cloud services) are entered with a receipt.
4. **Review (project manager).** The manager reviews entered time, approves or denies it (with a reason), and makes sure missing time is entered. Only **approved** time can be billed.
5. **Generate invoices (admin).** At the end of each billing period the admin presses one button. For every ready project the system creates a **Pending invoice**: time summarized into one line per role for the period, plus an expense line for each expense.
6. **Approve invoice (project manager).** The manager looks at the invoice and says "yes, that looks like what we did". The invoice becomes **Approved**.
7. **Send (admin).** The admin sends approved invoices by email (PDF) to the project's invoice recipient, or prints them to mail. The invoice becomes **Invoiced** and is locked for good. Mistakes are fixed with a credit on a later invoice.
8. **Watch the budget (project manager).** After every cycle the manager checks each project's budget against what has been spent.

### 6.2 Statuses

| Thing | Statuses (in order) | Rules |
|---|---|---|
| Project | `PENDING` → `ACTIVE` → `CLOSED` | Time and expenses only on `ACTIVE`. Pending = set up but not live. Closed = done; unbilled work can still be invoiced. |
| Time entry | `ENTERED` → `APPROVED` → `INVOICED` (or `DENIED` → back to `ENTERED`) | Editable by its owner until approved. Only `APPROVED` time is billed. `INVOICED` is locked. |
| Expense | `ENTERED` → `INVOICED` | Editable until invoiced. Not-billable expenses are never invoiced. |
| Invoice | `PENDING` → `APPROVED` → `INVOICED` (or `VOID`) | Pending = created, waiting for manager. Approved = manager OK. Invoiced = sent and locked: nothing can change it (accounting rule). |

### 6.3 What an invoice looks like

Each invoice covers one project of one customer. The layout comes from the client's own sample. The example below uses the client's numbers: a programmer for two weeks, 60 hours at 125.00 = **7,500.00**.

```
Acme Software, 100 Main St, Springfield              INVOICE  INV-000012
www.acme.example  555-0100  billing@acme.example     Date: 2026-12-16
                                                     Terms: 15 days   Due: 2026-12-31
Bill to: Northwind (customer 1001)
Project: Web Portal    Sponsor: Dana    <project description>

SERVICES  Period            Role         Description      Rate     Hours   Total
          12/01-12/15       Programmer   Programmer       125.00   60.00   7,500.00
EXPENSES  Date   Description                                               Total
          12/05  Flight to client site                                     240.00
                                                     TOTAL DUE          7,740.00
Remit to: check to our address, or wire (routing / account no.)
```

- **Header:** our company name, address, phone, email, and website (left); invoice number, invoice date, terms (15 or 30 days), and due date (right).
- **Bill to / project:** customer name, customer number, mailing address, project name, sponsor, and the project description.
- **Services:** one line per billing role for the billing period: period dates, role, description, rate, hours, total. People's names are **not** shown.
- **Expenses:** one line per expense: date, description, total.
- **Total** and **Remit To:** pay by check to our address, or by wire with the bank routing and account number.

## 7. Data Model

The model was worked out together in Part 2 and is captured in the data model spreadsheet (sheets: Company, Employees, Customers, Projects, Roles, Project Role, Project Role Assign, Project Timeline, Invoice, Inline Item). Field-level tables are in each feature's **Data Model Requirements** section. The main idea: a **company** has **customers**; a customer has **projects**; a project has **roles with rates**, and **people assigned to those roles**; people enter **project time**; time and **expenses** are summarized into **invoice lines** on an **invoice**. Each maintained table has an automatically assigned ID that carries no meaning and never changes, so other records can always connect to it.

| Entity | Key attributes | Relationships |
|---|---|---|
| Company | name, mailing address, website, phone, email, check address, wire info (bank, routing no., account no.) | One record; copied onto invoices |
| Customer | ID, customer number (1001, 1002, ...), name, address, payment terms (15/30), main contact (name, phone, email), active | Has many projects and customer billing roles |
| Billing Role | ID, name, description, standard rate, active | Used by customer roles and project roles |
| Customer Billing Role | customer ID, billing role ID, agreed rate | Default rate for new projects |
| Employee | ID, name, title, email, username, password (hashed), access role, type (employee/contractor), active | Has assignments, time entries, expenses |
| Project | ID, project code, customer ID, name, description, status, start date, estimated end date, initial budget, revised budget, billing period, manager, internal flag | Belongs to a customer; has project roles, contacts, expenses |
| Project Role | ID, project ID, billing role ID, rate (by role by project), active | One per role per project |
| Project Role Assignment | ID, project role ID, employee ID, active | Says who works on the project in which role |
| Project Contact | ID, project ID, name, email, phone, is sponsor, is invoice recipient | People at the customer |
| Time Entry (Project Time) | ID, assignment ID, work date, hours, description, status, invoice line ID | The project, role, rate, and person all come from the assignment |
| Expense | ID, project ID, date, description, quantity, unit amount, total, billable, status, invoice line ID, entered by | Has receipts |
| Receipt | ID, expense ID, file | Proof of spending |
| Invoice | ID, invoice number, date, terms, due date, customer ID, project ID, status, total, copies of header data | Has invoice lines and send records |
| Invoice Line | ID, invoice ID, type (service/expense), date or period, description, quantity (hours or count), rate, total | Links to the time entries or expense behind it |

### 7.1 Design rules agreed in the sessions

- **Invoices are like sales in a point-of-sale system:** an invoice has line items. One line structure serves both services and expenses: quantity × rate = total (hours for services, a count for expenses).
- **Time connects to rates through the assignment**, so the time entry does not need to repeat the person or the rate.
- **Approved-only billing:** the status on time entries is what lets the system pick only approved time for invoices.
- **Do not delete what has history.** When a person leaves or a customer/role is retired, they are deactivated, not deleted, because other data connects to them. Only records that were never used may be deleted.
- **Never rewrite accounting history.** An invoiced invoice cannot be changed; corrections are credits on a later invoice.
- **Maintenance features are easy; the hard part is creating invoices.** Features that *do* something (generate invoices) reveal which data is needed (line items, rates by customer and role).

## 8. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | **Multi-user, from anywhere.** Many people use the system at once from the office or remotely over a secure connection. |
| NFR-02 | **Private.** Company data MUST NOT be visible to anyone outside the business; every function except log in requires a session. |
| NFR-03 | **Reasonable security.** Passwords hashed, forced change of temporary passwords, sessions that end on log out, role checks on every action. No special compliance standard applies because no personal identifying data (e.g. SSN) is stored. |
| NFR-04 | **Easy time entry.** Entering a day's time takes under 30 seconds and defaults to the person's usual project and role. |
| NFR-05 | **Reliable email.** Invoice emails and reminders are sent with clear failure reporting; nothing is marked as sent unless the email succeeded. |
| NFR-06 | **Auditability.** Approvals, denials, rate changes, budget changes, and invoice sends keep who and when and cannot be edited. |
| NFR-07 | **Accuracy.** All money uses exact decimal arithmetic with cents; line total = quantity × rate; invoice total = sum of lines. |
| NFR-08 | **Performance.** Generating invoices for 50 projects completes in under 30 seconds; normal lists load in under 2 seconds. |
| NFR-09 | **Printable.** Invoices render to a PDF that looks the same on screen, in print, and as emailed. |

## 9. Feature Index

| # | Feature | Main users | Depends on |
|---|---|---|---|
| 1 | User Authorization | Everyone | — |
| 2 | Company Maintenance | Owner, Admin | 1 |
| 3 | Customer Maintenance | Owner, Admin | 1, 5 |
| 4 | Employee Maintenance | Owner, Admin, everyone (own profile) | 1 |
| 5 | Billing Role Maintenance | Owner, Admin | 1 |
| 6 | Project Maintenance | Project manager, Admin, Owner | 1, 3, 4, 5 |
| 7 | Time Entry | Team members | 1, 6 |
| 8 | Time Review and Approval | Project manager, Owner | 1, 7 |
| 9 | Expense Entry | Team members, Admin | 1, 6 |
| 10 | Invoice Maintenance | Admin, Owner, Project manager (view) | 1, 3, 6, 11 |
| 11 | Invoice Generation | Admin, Owner | 2, 3, 6, 8, 9, 10 |
| 12 | Invoice Approval and Sending | Project manager, Admin | 10, 11 |
| 13 | Project Budget Tracking | Project manager, Owner | 6, 7, 9, 11 |
| 14 | Time Entry Reminders | Team members (receive), Admin | 4, 6, 7 |

Suggested build order: 1 → 5 → 2, 3, 4 → 6 → 7, 9 → 8 → 11 → 10 → 12 → 13, 14. Features 2–6 are "maintain" features, which are straightforward; Feature 11 is the specialized feature that gives the system its purpose.

## Feature Specifications

- [Feature 1 — User Authorization](feature-01-user-authorization.md)
- [Feature 2 — Company Maintenance](feature-02-company-maintenance.md)
- [Feature 3 — Customer Maintenance](feature-03-customer-maintenance.md)
- [Feature 4 — Employee Maintenance](feature-04-employee-maintenance.md)
- [Feature 5 — Billing Role Maintenance](feature-05-billing-role-maintenance.md)
- [Feature 6 — Project Maintenance](feature-06-project-maintenance.md)
- [Feature 7 — Time Entry](feature-07-time-entry.md)
- [Feature 8 — Time Review and Approval](feature-08-time-review-approval.md)
- [Feature 9 — Expense Entry](feature-09-expense-entry.md)
- [Feature 10 — Invoice Maintenance](feature-10-invoice-maintenance.md)
- [Feature 11 — Invoice Generation](feature-11-invoice-generation.md)
- [Feature 12 — Invoice Approval and Sending](feature-12-invoice-approval-sending.md)
- [Feature 13 — Project Budget Tracking](feature-13-project-budget-tracking.md)
- [Feature 14 — Time Entry Reminders](feature-14-time-entry-reminders.md)

## Open Questions to Confirm with the Client

| Topic | Question | Feature |
|---|---|---|
| Time approval backup | Can the admin (accounting clerk) approve time if a project manager is away, or only the owner? (Spec: only the owner; client said the owner "can do everything".) | 8 |
| Who approves a manager's own time | A project manager cannot approve their own time. Spec: the owner approves it. Not stated by the client. | 8 |
| Expense approval | Do expenses need approval before billing? Spec: no — they are reviewed by the manager when approving the invoice. | 9, 12 |
| Who may add customers | Part 2 suggested the manager sets up the company when a contract is signed. Spec: only owner/admin add customers; managers set up projects. | 3, 6 |
| Billing period | Default is every two weeks; some projects may bill weekly or monthly. Confirm that one setting per project is enough. | 6, 11 |
| Time rounding and limits | Quarter-hour steps and a 24-hour daily maximum are suggested by us; the client only said "hours". | 7 |
| Reminder opt-out | The recording is unclear about turning reminders off. Spec: employees cannot turn them off, admin can exclude people for a date range. | 14 |
| Budget warning levels | Spec uses 110% (tell the customer) and 150% (serious) from the client's "10%" and "50%" comments. Confirm the numbers. | 13 |
| Invoice and project number formats | Not stated. Spec: invoice numbers count up (e.g. INV-000001); project code is customer number plus a sequence. | 6, 10 |
| Late-approved time | Time approved after a period was invoiced goes on the next invoice (dated on or before the new period end). Confirm. | 11 |
| Payments | Recording payments received and overdue tracking are not described. Confirm they are out of scope for this version. | — |
| Taxes | Not mentioned; spec has no tax. | 10, 11 |
| Description on service lines | The client wanted the role and some task information on each line; Part 2 settled on role plus project description at the top. Confirm the wording. | 11 |
| Receipt rules | Receipt required over 25.00 and 10 MB file limit are our suggestions. | 9 |

## Appendix A — Traceability to the Recordings

Part 1 = `Invoicing System.m4a` (client interview); Part 2 = `Invoicing System 2.m4a` (data model and features session). Times are mm:ss.

| Requirement or decision | Source | Feature |
|---|---|---|
| Employees are salaried; hours are recorded only because customers are billed by the hour | Part 1 00:24–01:23 | 7 |
| Different roles per project, even on the same project (PM who also codes) | Part 1 01:23–01:47 | 6, 7 |
| Invoices every two weeks; today a shared spreadsheet, Word invoices, mailed/faxed | Part 1 01:47–03:35 | 3, 11, 12 |
| Employees use the system; PMs set up projects and approve time; back office generates invoices | Part 1 04:21–04:52 | 1 |
| Multi-user, from anywhere; data private | Part 1 05:04–06:04 | 1, NFR |
| No personal identifying data; reasonable security only | Part 1 06:30–07:03 | 1, 4 |
| Each person maintains own profile; office admin updates everyone | Part 1 07:18–07:38 | 4 |
| PM is responsible for budget, reviews and approves time | Part 1 08:04–08:35 | 8, 13 |
| Rates differ by client and project; rates by role by project | Part 1 08:44–09:15, 28:25–29:29 | 3, 5, 6 |
| Client data: name, address, main contact, project sponsor, contact email/phone, account number | Part 1 09:15–10:28; Part 2 02:33–08:30, 38:50–39:49 | 3, 6 |
| Invoice contents: header, invoice number, date, terms, project, sponsor, due date, remit-to, services, expenses, total | Part 1 11:12–19:41 | 2, 11 |
| Terms of 15 or 30 days from the customer | Part 1 13:05–13:45; Part 2 07:40–08:30 | 3 |
| Pay by check or wire (remit-to) | Part 1 15:19–16:08; Part 2 04:08–04:20 | 2 |
| Expenses: travel, software; entered with receipts | Part 1 18:56–19:41, 41:14–41:30 | 9 |
| Time entered daily; billable hours only; internal non-billable projects | Part 1 20:19–21:27 | 7 |
| Reminders for missing time; easier entry | Part 1 21:50–23:35 | 7, 14 |
| Time editable during the period; becomes reviewed, then invoiced | Part 1 24:23–25:28 | 7, 8 |
| Time is summarized by role and period; people not shown | Part 1 26:05–27:23 | 11 |
| Contractors need access to enter hours | Part 1 29:45–30:07 | 4, 7 |
| Setup: client, project (name, sponsor, budget, dates), roles, people | Part 1 31:24–31:52 | 6 |
| PM sees spend versus budget; 10% tell customer; no big surprises | Part 1 32:12–32:55 | 13 |
| PM responsible for missing time; clerk generates all invoices with one button; sent by email | Part 1 33:57–35:33 | 8, 11, 12 |
| New roles need a rate; standard roles per company can be changed per project | Part 1 36:18–38:30 | 5, 6 |
| Owner can do everything; admin does most; owner assigns the accounting role | Part 1 39:46–40:32 | 1, 4 |
| Cloud expenses billed monthly; clerk may enter expenses; surprise charges negotiated | Part 1 40:35–41:55 | 9 |
| Discounts and refunds as a negative charge on the service line | Part 1 42:06–42:58 | 10 |
| Entities list: company, employee, customer, project, roles, assignment, project time, invoice, line items | Part 2 00:00–02:33, 13:03–23:11 | 7 (data model) |
| IDs with no meaning that never change | Part 2 09:23–10:45 | 7 (data model) |
| Invoice statuses pending / approved / invoiced; invoiced is locked; credits for fixes | Part 2 24:04–25:25 | 10, 12 |
| Project statuses pending / active / closed; only active projects accept time | Part 2 26:32–27:49 | 6, 7 |
| Deactivate rather than delete people with history | Part 2 27:49–28:32 | 4 |
| Only approved time creates invoice lines; time links to its line | Part 2 28:45–30:24 | 8, 11 |
| Maintain features versus the specialized create-invoices feature | Part 2 32:26–35:18, 40:10–40:42 | 10, 11 |
| Who uses what: admin/owner do maintenance and invoices; employees enter time; PMs set up projects and review | Part 2 35:46–38:20 | 1, 6, 8 |
| Invoice sent to the project's customer contact; bill weekly, bi-weekly, or monthly | Part 2 41:13–42:01 | 6, 11, 12 |
| Customer number such as 1001 and 1002, printed on invoices | Part 2 38:50–39:49 | 3 |

## Appendix B — Glossary

| Term | Meaning |
|---|---|
| Access role | What a person is allowed to do in the system: Owner, Admin, Project Manager, or Team Member. |
| Billing role | The kind of work billed on a project (Programmer, Senior Programmer, Project Manager, System Analyst, ...). It sets the hourly rate. |
| Project role | A billing role used on a specific project, with the rate agreed for that project. |
| Assignment | A person filling a project role on a project. A person can have several on one project. |
| Billing period | The date range an invoice covers (default two weeks). |
| Customer number | A readable number (1001, 1002, ...) given to each customer; printed on invoices. |
| Invoice recipient | The contact at the customer who receives the invoice by email. |
| Invoiced | The invoice has been sent to the customer and is locked. |
| Remit to | How the customer pays us: a check to our address, or a wire to our bank account. |
| Terms | Number of days (15 or 30) after the invoice date by which payment is due. |
| Credit | A negative line on a later invoice that corrects or discounts an invoiced amount. |
| Internal project | Our own non-billable work; time is tracked for cost but never invoiced. |
