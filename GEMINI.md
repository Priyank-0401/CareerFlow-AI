# CareerFlow AI - Developer Guide

<!-- GSD:project-start source:PROJECT.md -->
## Project

CareerFlow AI is an AI-powered platform designed to streamline and automate the job search process. It automatically discovers relevant jobs from multiple sources, analyzes compatibility with a user's resume/profile, tracks job applications via a Kanban board, generates tailored resumes and cover letters, and acts as a personal career agent.

### Core Value
Streamlining the job search and application pipeline through automated job aggregation, precise AI-powered resume matching, and intelligent tailoring.
<!-- GSD:project-end -->

<!-- GSD:stack-start source:STACK.md -->
## Technology Stack

- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS, Shadcn UI.
- **Backend**: Java 21, Spring Boot 3.3, Spring Security (JWT).
- **Database & Cache**: PostgreSQL (with Full-Text Search), Redis (for job ingestion caching).
- **AI**: LangChain4j or Spring AI wrapper for OpenAI & Anthropic Claude APIs.
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Refer to `.planning/research/ARCHITECTURE.md` for full component boundaries and relational database structure schemas. Key highlights:
- React Frontend communicates with Spring Boot REST API using JWT credentials.
- Ingestion pipelines run asynchronously on Spring Scheduler.
- Compatibility processing uses LangChain4j integrations with LLMs.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.agent/skills/`, `.agents/skills/`, `.cursor/skills/`, or `.github/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` — do not edit manually.
<!-- GSD:profile-end -->
