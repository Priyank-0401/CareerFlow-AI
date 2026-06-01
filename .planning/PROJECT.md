# CareerFlow AI

## What This Is

CareerFlow AI is an AI-powered platform designed to streamline and automate the job search process. It automatically discovers relevant jobs from multiple sources, analyzes compatibility with a user's resume/profile, tracks job applications via a Kanban board, generates tailored resumes and cover letters, and acts as a personal career agent.

## Core Value

Streamlining the job search and application pipeline through automated job aggregation, precise AI-powered resume matching, and intelligent tailoring to save hours of manual effort.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] **Module 1: User Management** — Sign Up/Login (Email, Google OAuth) and profile management.
- [ ] **Module 2: Resume Management** — Resume upload (PDF, DOCX), parsing, and AI-driven skill profile building.
- [ ] **Module 3: Job Aggregation Engine** — Source connectors (Wellfound, YC, Greenhouse, Lever, Ashby, Workable, LinkedIn, Naukri, Indeed) and deduplication.
- [ ] **Module 4: Job Discovery** — Full-text search and filtering by role, location, remote status, salary, and experience.
- [ ] **Module 5: AI Matching Engine** — Resume vs JD analysis yielding Match Scores, skill gap analysis, and explanations.
- [ ] **Module 6: Application Tracker** — Kanban application board with note-taking and history tracking.
- [ ] **Module 7: AI Resume Tailoring** — Custom resume variant generation and keyword optimization.
- [ ] **Module 8: Cover Letter Generator** — Tailored cover letter generation based on Resume + JD.
- [ ] **Module 9: Notifications** - Email digests, Telegram bot alerts, and smart alerts (>80% match).
- [ ] **Module 10: Analytics Dashboard** — User application/interview success metrics and rates.
- [ ] **Module 11: AI Career Agent** — Conversational agent for job search and profile questions (Phase 2).

### Out of Scope

- [N/A] — None declared in current phase.

## Context

Users are job seekers (students, fresh graduates, early-career and experienced professionals) who currently face a highly fragmented job market with duplicate listings and repetitive resume tailoring processes.

## Constraints

- **Tech Stack (Frontend)**: React, TypeScript, Tailwind, Shadcn.
- **Tech Stack (Backend)**: Spring Boot.
- **Database**: PostgreSQL with Full Text Search.
- **Cache**: Redis.
- **AI Integrations**: OpenAI, Claude API.
- **Scheduler**: Spring Scheduler.
- **Notifications**: Telegram Bot API, Email Service.
- **Security**: JWT Authentication, encrypted user data, and secure resume storage.
- **Performance**: Search response under 2 seconds.
- **Scalability**: Support for 10,000+ jobs per user.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| React + Spring Boot Stack | Selected as recommended tech stack for robustness, scalability, and type safety | — Pending |
| JWT Authentication | Recommended for secure stateless API communication | — Pending |
| PostgreSQL Full Text Search | Simplifies database stack by avoiding dedicated Elasticsearch cluster in v1 | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-06-01 after initialization*
