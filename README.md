# HRM System: Absence Management

**English** | [Українська](README.uk.md)

> [Short version](OVERVIEW.md): the idea, the architecture and two screens in two minutes.

An internal web system for a company where employees request vacations, sick leave and other absences, while HR approves the requests and manages balances, employee records and reports.

![Employee dashboard](assets/dashboard.png)

## Contents

- [The Problem It Solves](#the-problem-it-solves)
- [Roles](#roles)
- [Features](#features)
- [Typical Use Case](#typical-use-case)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Modules and Their Logic](#modules-and-their-logic)
- [Security](#security)
- [Code Quality](#code-quality)
- [Limitations](#limitations)
- [Project Status](#project-status)

## The Problem It Solves

When absences are tracked in spreadsheets and chats, the data drifts apart and HR spends time on manual calculations.

| Problem | How the system solves it |
| --- | --- |
| It is unclear how many vacation days are left | Everyone sees their own balance. It is calculated from a log of operations, so every figure can be explained |
| Approvals get lost in chats and email | Each request has a status, approvers, comments, files and a history. Changes are announced by email |
| Absences within a team overlap | The planner shows everyone on one timeline, and a request shows who in the same position is away on those days |
| Accrual and expiry of days are calculated by hand | The system does it every night and warns in advance about days that will expire |
| Employee data is scattered across files | One employee record, where the visibility of fields depends on access rights |
| Reports are put together by hand | A ready report for any period with export to XLSX |

## Roles

| Role | What they can do |
| --- | --- |
| **Employee** | Submits requests and sees the planner, colleagues, their own balance and profile |
| **HR** | Decides on requests and manages employee records, balances, probation periods, holidays and reports |
| **Administrator** | Has all HR rights and also manages access and settings |

An **approver** is an assignment, not a role: any employee can be one. Approvers vote for or against, but the final decision belongs to HR or an administrator. The interface calls approvers "відповідальні" (responsible persons).

## Features

The interface is in Ukrainian, and all data in the screenshots is demo data.

### Sign-In

Sign-in with email and password or with Google. There is no self-registration: access is granted by an administrator.

<img src="assets/login.png" alt="Sign-in page" width="360">

### Dashboard

Balances by absence type, requests, who is away today, an event calendar and important dates. Some widgets can be turned on and off. Dark and light themes are available, and time is shown in hours or days.

![Dashboard in the light theme](assets/white-theme.png)

### New Request

Type, period in days or hours, substitute, approvers, comment and files. Files can be hidden from everyone except HR and administrators. Before saving, the system checks the rules of the absence type, the working calendar, overlaps with the person's other absences and the remaining balance.

![New request form](assets/new-request.png)

### Approval

The request window has everything needed for a decision: the period, duration, approvers' votes, overlaps with colleagues in the same position, files and comments. Approvers can be sent a reminder.

![Request approval window](assets/request-approvement.png)

### Requests

A shared queue of absence requests and personal data change requests, with a status filter.

![List of requests](assets/requests.png)

### Planner

A "people × days" timeline with search and filters. Approved absences are solid, while those awaiting a decision have a dashed border.

![Absence planner](assets/planner.png)

### Employees

A directory of colleagues with search and a position filter.

![List of employees](assets/employees.png)

### My Profile

Personal and work details, balance, own requests and their history. Employees can change their photo right away, while changes to other data are reviewed by HR first.

![Employee profile](assets/my-account.png)

### Balances

Accrued, used and remaining time for each employee by absence type. Manual operations go to the same log as automatic ones.

![Employee balances](assets/balance.png)

### Reports

Standard working time, time worked and absences for a day, month, year or custom period. Grouping, filters and export to XLSX are available.

![Absence report](assets/reports.png)

### Settings

Absence types with a yearly limit and allowed days and hours, as well as holidays, events, positions, teams, offices and general parameters.

![Absence type settings](assets/settings-absence-types.png)

A separate tab manages access: role, account status and an event log.

![Access management](assets/settings-absence-access.png)

### Emails and Automatic Actions

- **Every night:** accrual and expiry of hours.
- **Every morning:** reminders about upcoming absences, days about to expire and the end of probation, as well as greetings.
- **On working days:** a "who is away today" digest.
- **Right after an event:** emails about new requests, decisions, changes and transfers.

Employees can turn off optional emails.

## Typical Use Case

An employee is planning a week of vacation.

1. She sees her balance on the dashboard, creates a request for the dates she needs, names a substitute and adds approvers. The system immediately checks the rules and the balance and reserves the hours.
2. The approvers vote for or against.
3. HR receives an email, opens the request, sees the approvers' votes and whether anyone in the same position is away on those days, and approves it.
4. The employee receives an email with the decision, the hours are deducted from her balance, and the vacation appears in the planner as approved.
5. If plans change, HR transfers or cancels the vacation. After a cancellation, the hours return to the balance.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Backend | PHP 8.4, Symfony 7.4 |
| Symfony components | Security, Messenger, Scheduler, Workflow, Mailer, Lock, Rate Limiter, Validator, Translation, Twig |
| Data | PostgreSQL 18, Doctrine ORM 3.7, Doctrine Migrations |
| Cache, sessions, queue, locks | Valkey 8 (Redis protocol) |
| Frontend | Vue 3, TypeScript, Vuetify 4, Pinia, Vue Router, vue-i18n, Vite |
| Libraries | OpenSpout (XLSX), KnpU OAuth2 Client (Google sign-in) |
| File checks | GD, qpdf |
| Tests | PHPUnit, Vitest, Playwright |
| Code analysis | PHPStan (level 8), deptrac, PHP CS Fixer, ESLint, vue-tsc |
| Infrastructure | Docker Compose, nginx, PHP-FPM; deployment to Kubernetes |

## Architecture

The backend is a **modular monolith**: one application and one database, with the code split into 10 modules with clear boundaries. For a system of this size, this keeps modules isolated without the complexity of microservices. The frontend is a single-page application that gets its data through a JSON API.

**Key decisions**

- **Module boundaries are checked automatically.** A module accesses another one only through its public interface, and there are no cycles. A violation fails the code check.
- **The balance is a log.** The total is not stored: it always equals the sum of the entries, which never change.
- **Long-running work happens in the background.** Emails go through a queue, are retried after a failure and do not slow users down.
- **No separate cron is needed.** Symfony Scheduler runs accruals and reminders. After downtime, the system performs the missed run.

## Modules and Their Logic

| Module | Purpose | Main principle |
| --- | --- | --- |
| **Absence** | Requests, absence types, working calendar | All rules are checked before saving, and state changes are defined with Symfony Workflow |
| **Balance** | Accrual, deduction, expiry, bonus days | The working year starts on the hire date, not on 1 January |
| **Employee** | Employee records, directories, probation, HR notes and files | The visibility of each field depends on the viewer's rights |
| **Access** | Sign-in, roles, invitations, sessions | Rights are defined only by the role. The last administrator cannot lose access |
| **Notification** | Emails and the delivery log | The module only sends emails, while other modules prepare the content |
| **Schedule** | Planner | Only reads data from other modules |
| **Report** | Reports and export | Only reads data from other modules |
| **Dashboard** | Widgets and company events | Brings together data from other modules |
| **Setting** | General parameters | Parameters can be changed without deploying a new version |
| **Shared** | Audit, files, error format | Shared infrastructure without business logic |

## Security

- Every right is checked on the server. Hidden buttons in the interface are only a convenience.
- Failed sign-in attempts are limited, and a sign-in from a new device triggers an email.
- Files are stored outside the public directory and served only after an access check. Their content is checked on upload.
- Important changes are recorded in an audit log: who changed what and when.

## Code Quality

- Automated tests on three levels: PHPUnit for the backend, Vitest for components and Playwright for browser scenarios.
- Static analysis, code style and module boundaries are checked with a single command.
- The architecture is documented using the C4 model, along with the database schema and the main processes.

## Limitations

- **One company.** Multiple organisations in one system are not supported.
- **Ukrainian interface only.** Texts are kept in separate files, so other languages can be added.
- **Fixed roles.** Individual rights cannot be granted to a specific person.
- **One time zone.** Schedules run on Kyiv time.
- **Few integrations.** Google sign-in and email delivery are supported. There are no payroll, accounting or calendar integrations.
- **File restrictions.** A request accepts PDF, JPG, PNG or WEBP files up to 5 MB.
- **One background worker.** A second instance could duplicate scheduled emails.

## Project Status

The project is **in development**: features and screens may change. **The repository is currently private**, so the source code is not included here.
