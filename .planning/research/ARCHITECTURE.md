# System Architecture - CareerFlow AI

## System Overview

```mermaid
graph TD
    React[React Frontend] -->|REST API + JWT| Boot[Spring Boot Backend]
    Boot --> DB[(PostgreSQL)]
    Boot --> RedisCache[(Redis Cache)]
    Boot -->|Parse Files| Parser[Apache Tika / PDFBox]
    Boot -->|API Call| LLM[OpenAI / Claude API]
    Boot -->|Trigger Notification| Bot[Telegram Bot API / Email Service]
    Scheduler[Spring Scheduler] -->|Hourly/Daily Fetch| Scraper[Job Aggregator Service]
    Scraper -->|API/Scraping| JobBoards[Greenhouse, Lever, Ashby, Workable, YC, Wellfound]
```

## Component Boundaries
1. **Frontend (React)**: Handles visualization, Kanban state transitions, resume uploads, and dashboard analytics.
2. **Backend Services (Spring Boot)**:
    - **User Service**: Identity management, OAuth handshake, JWT verification.
    - **Resume Service**: Document ingestion, text extraction, parsing, profile generation.
    - **Job Aggregation Service**: Scheduled workers that query job platforms, parse schemas, and deduplicate entries.
    - **AI Matching & Generation Service**: Interfaces with OpenAI/Claude for compatibility analysis, tailoring, and letter generation.
    - **Notification Service**: Telegram bot webhook/polling handler and SMTP email dispatcher.

## Database Schema (Relational PostgreSQL)
- **Users**: Identity, credentials, preferences.
- **Resumes**: Path to raw files, parsed JSON fields (skills, work history).
- **Jobs**: Deduplicated job listings, URL links, company details.
- **Applications**: Mapped user-job relationships, board column states, timeline dates, and custom notes.

---
*Last updated: 2026-06-01*
