# HRM System: Overview

**English** | [Українська](OVERVIEW.uk.md)

> This is the short version. For all features, module logic and limitations, see the [full description](README.md).

## What It Is

An internal web system for absence management. Employees request vacations and sick leave, HR approves the requests, and the system calculates balances, sends emails and prepares reports.

## The Problem It Solves

Tracking absences in spreadsheets and chats leads to wrong balances, lost approvals and overlaps within a team. The system replaces this with one place where:

- everyone sees their own balance and the status of their requests;
- HR sees overlapping absences before making a decision;
- days are accrued and expire automatically;
- a report for any period is ready at once and can be exported to XLSX.

## What It Looks Like

![Absence planner](assets/planner.png)

*Planner: who is away and when. Employee view.*

![Request approval window](assets/request-approvement.png)

*Request approval. Administrator view.*

The interface is in Ukrainian, and the data in the screenshots is demo data.

## Built With

- **Backend:** PHP 8.4, Symfony 7.4, Doctrine ORM
- **Frontend:** Vue 3, TypeScript, Vuetify 4, Vite
- **Data:** PostgreSQL 18, Valkey 8 (cache, sessions, queue)
- **Quality:** PHPUnit, Vitest, Playwright, PHPStan (level 8), deptrac

## Architecture

A modular monolith: one application, one database and 10 modules whose boundaries are checked automatically. A background worker handles emails and accruals.

```mermaid
flowchart LR
    SPA[Vue 3 SPA] -->|JSON API| P[Symfony]
    P --> DB[(PostgreSQL)]
    P --> V[(Valkey)]
    V --> W[Background worker]
    W --> DB
    W --> M[Email]
```

## Status

The project is in development, and the repository is currently private.
