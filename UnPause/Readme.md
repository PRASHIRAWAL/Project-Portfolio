# UnPause

**A context-aware productivity workspace for managing interruptions and returning to tasks without losing progress**

UnPause is an independently developed full-stack application that combines personal task management with interruption recovery, focus tracking and context-aware planning. It was created for a full-stack development internship assignment and extends a conventional to-do application with practical productivity workflows.

## Public Repository

[View source code and setup documentation](https://github.com/PRASHIRAWAL/UnPause) | [View application screenshots](https://github.com/PRASHIRAWAL/UnPause#screenshots)

The original repository is public and includes the application source, screenshots, REST API documentation, Postman collection and local setup instructions.

## Problem Statement

Traditional task managers track what needs to be completed, but often do not capture where a user stopped or what should happen next. An interrupted task may require unnecessary replanning before meaningful work can resume.

UnPause addresses this problem by preserving task context, helping users choose work suited to their available time and energy, and providing a structured workflow for returning to interrupted tasks.

## Key Features

| Feature | Functionality |
|---|---|
| Pause and Resume | Saves progress, notes, a concrete next action and resource links so users can return to unfinished work. |
| Focus Mode | Tracks focus time, provides first-step prompts and supports task checklists. |
| Smart Planning | Prioritizes tasks using time availability, energy, urgency, priority and saved pause context. |
| Rescue My Day | Helps reconstruct a disrupted plan without automatically moving original deadlines. |
| Quick Add | Converts shorthand task descriptions into structured details, such as deadlines, duration and priority. |
| Voice and Bulk Entry | Converts spoken or pasted task lists into editable drafts, subject to browser speech support. |
| Task Management | Supports task creation, editing, completion, reopening, deletion, recurring tasks, search and filters. |
| Productivity Insights | Compares estimated and actual focus time and highlights planning patterns. |
| Calendar and Dashboard | Provides upcoming tasks, deadlines, daily planning and progress views. |

## Workflow Automation

UnPause uses deterministic rules for task ranking, shorthand parsing and disruption recovery. Its planning decisions consider user-provided task details, deadlines, time constraints and saved progress.

This is context-aware workflow automation, not an external LLM or a trained machine learning model. Voice input uses supported browser speech recognition.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, CSS |
| Backend | Node.js, Express.js, REST API |
| Database | MongoDB; SQLite for optional local preview |
| Build | esbuild |
| Authentication | Cookie-based sessions, scrypt password hashing |
| Testing | Automated backend and logic tests, MongoDB integration tests, Playwright |
| Tooling | Docker Compose, GitHub Actions, Postman |

## System Architecture and Workflow

```text
React / TypeScript workspace
           |
           +--> Rule-based planning and input parsing
           |
           v
      Express REST API
           |
    Authenticated sessions
           |
           v
     MongoDB persistence
     Accounts and tasks
```

1. The user creates tasks and selects work that fits the available time and energy.
2. Focus Mode tracks work and checklist progress.
3. During an interruption, Pause and Resume records progress and the next action.
4. The user resumes from the stored context when returning.
5. Productivity Insights helps review completed work and planning habits.

## Authentication and Task Privacy

The backend scopes each task operation to the authenticated account rather than relying on frontend visibility. Passwords are salted and hashed, and session invalidation is supported on logout, password changes and replacement sign-ins.

The application includes automated tests for account isolation, task operations and session behaviour. Production deployment would require additional operational controls, including login rate limiting and monitoring.

## Testing and Verification

The source project's documented pre-submission verification reported:

| Check | Result |
|---|---|
| Automated logic and backend tests | 15/15 passed |
| MongoDB integration tests | 4/4 passed |
| Playwright end-to-end tests | 3/3 passed |
| Production build | Passed |

These are previously recorded local verification results. The repository's automated verification workflow and documentation are available for further review.

## Review and Run Locally

The original repository contains application screenshots and instructions for running UnPause. For reviewers with Docker and Docker Compose installed:

```bash
git clone https://github.com/PRASHIRAWAL/UnPause.git
cd UnPause
docker compose up --build -d --wait
```

Open [http://localhost:3000](http://localhost:3000) after the containers are healthy.

For other installation methods, API details and the original screenshots, refer to the [UnPause repository](https://github.com/PRASHIRAWAL/UnPause).

## Project Attribution

**Developed by:** Prashi Rawal

An independent software engineering project demonstrating full-stack development, secure account-scoped application workflows, REST API development, database integration, deterministic automation and automated testing.

## Source Code Availability

The source code and project documentation are publicly available.

[GitHub - PRASHIRAWAL/UnPause](https://github.com/PRASHIRAWAL/UnPause)
