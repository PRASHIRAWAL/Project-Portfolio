# Eventify++

**Integrated Institutional Event Governance and Intelligence System**

Eventify++ is a role-based web application designed to manage college events from proposal submission and approval through registration, execution and post-event review. It connects students, committee members, committee convenors and institute administrators in a shared platform with role-specific access.

## Live Application

[Open Eventify++](https://eventify-final.onrender.com/)

The application is hosted on Render with a PostgreSQL database on Neon. The free hosting instance may take some time to start after inactivity. Public event discovery is accessible from the application; role-specific dashboards require authenticated accounts.

## Problem Statement

Institutional events often involve disconnected proposal documents, spreadsheets, manual approvals, venue booking requests and participation records. This makes it difficult to detect scheduling clashes, track expenses, verify event completion and preserve committee knowledge across academic years.

Eventify++ addresses these challenges through a centralized, traceable workflow that combines institutional event management with intelligent decision-support tools and structured governance checks.

## Role-Based Portals

| Role | Responsibilities |
|---|---|
| Student | Discover published events, view the calendar, register individually or as a team, access QR tickets, submit eligible feedback and receive released certificates. |
| Committee Member | Prepare and revise proposals, specify venue, schedule and budget, generate supporting documents, manage registrations, attendance, expenses and reports. |
| Committee Convenor | Review proposals and revision histories, request changes or forward recommendations, supervise event execution, and review feedback and term handovers. |
| Institute Administrator | Manage committees, venues and appointments, review approvals and venue conflicts, publish events, and monitor budgets, analytics and integrity findings. |

## Key Features

| Feature | Functionality |
|---|---|
| Proposal and approval workflow | Versioned proposals pass through committee convenor and institute administration review. Requested changes can be addressed and resubmitted. |
| Venue scheduling | Checks booking intervals, capacity, facilities and maintenance availability. Conflicting confirmed reservations are blocked, and feasible alternatives are ranked. |
| Event readiness | Checks proposal documentation, venue and schedule, budget, institutional requirements and operational preparedness before advancing an event. |
| Registration and attendance | Supports individual and team registration, private QR tickets, attendance tracking and registration management. |
| Document and budget management | Organizes committee-scoped documents, proposal attachments, approved budgets, expense records and event reports. |
| Post-event review | Supports feedback, certificate release, financial reconciliation and independent integrity review after event completion. |
| Institutional analytics | Aggregates event activity, registrations, verified attendance, budgets, approved expenses, feedback and available venue-utilization data. |
| Knowledge continuity | Preserves committee handovers and reusable proposal templates across academic terms. |

## Intelligent Automation and Decision Support

Eventify++ includes three core governance mechanisms and four standalone decision-support tools.

### Governance Mechanisms

| Engine | Approach |
|---|---|
| Intelligent Venue Allocation Engine (IVAE) | Rule-based evaluation of scheduling intervals, venue capacity, suitability, facilities and existing reservations. Transactional booking checks prevent conflicting confirmed allocations. |
| Event Readiness Assessment Engine (ERAE) | Weighted assessment of documentation, venue and scheduling, budget, institutional and operational readiness. Mandatory requirements can block approval regardless of the aggregate score. |
| Event Integrity and Accountability Engine (EIAE) | Evidence-based reconciliation of attendance, finances, documentation, event execution and feedback. Findings identify discrepancies for corrective action and independent review. |

### Decision-Support Tools

| Tool | Approach |
|---|---|
| Event Success Predictor | Uses a five-nearest-neighbour classifier when sufficient qualifying historical event data is available; otherwise reports insufficient data. |
| Event Feedback Analyzer | Summarizes ratings and identifies recurring keyword themes in feedback. |
| Venue Availability and Capacity Finder | Evaluates feasible venue options using capacity, suitability and availability constraints. |
| Workforce Predictor | Estimates coordination and support requirements using rule-based calculations. |

The platform combines data-driven prediction with deterministic rules. Readiness and integrity assessments are decision-support indicators, not learned probabilities or independent certifications. The event success predictor depends on the availability and quality of historical records.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| Database | SQLModel, SQLAlchemy, SQLite (local), PostgreSQL (hosted) |
| Documents and QR | python-docx, ReportLab, pypdf, Pillow, qrcode, zxing-cpp |
| Deployment | Render, Neon PostgreSQL, GitHub |

## System Architecture and Workflow

```text
Student | Committee Member | Convenor | Institute Admin
                         |
                         v
               Browser-based portals
                         |
                         v
              FastAPI application API
                         |
             Authentication and role scope
                         |
       +-----------------+-------------------+
       |                 |                   |
 Proposal & approval   Governance         Registration,
 workflows             engines & tools    events, analytics
       |                 |                   |
       +-----------------+-------------------+
                         |
                SQLModel / SQLAlchemy
                         |
              SQLite or PostgreSQL database
```

### Event Lifecycle

1. A committee member prepares and submits an event proposal.
2. The committee convenor reviews the proposal and either requests changes or forwards a recommendation.
3. The institute administrator evaluates the schedule, venue conflicts, budget and readiness requirements.
4. A feasible proposal is approved and published, with its confirmed venue reservation recorded.
5. Students discover the event, register and access their QR tickets.
6. The responsible committee manages event execution, attendance and expense records.
7. The completed event proceeds to feedback, certificate release, final reports and integrity review.

## Access Control and Validation

The application uses authenticated sessions and role-scoped access to protect committee documents, institutional records and student-specific data. Approval and venue reservation checks are coordinated to avoid confirming overlapping bookings.

The deployment uses a hosted PostgreSQL database and a readiness endpoint to support service health checks. The application's source documentation records regression tests and browser workflow checks; these are development-stage verification, not a security certification or a guarantee of production-scale performance.

## Project Attribution

**Developed by:** Prashi Rawal and Tanisha Sharma

Eventify++ is a collaborative software engineering project combining full-stack web development, database design, workflow automation, decision analytics and institutional governance.

## Source Code Availability

The full application source code is maintained in a private GitHub repository. This portfolio entry describes the system and links to the deployed application. Source code access or an authenticated demonstration of the role-based portals may be discussed upon request, subject to collaborator approval.
