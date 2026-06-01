# Research Summary - CareerFlow AI

This document synthesizes findings across the core technical areas of stack choice, system features, architecture patterns, and potential pitfalls for CareerFlow AI.

## Key Findings

### Stack Overview
- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS, Shadcn UI.
- **Backend**: Java 21, Spring Boot 3.3, Spring Security (JWT).
- **Database & Cache**: PostgreSQL (FTS), Redis (for job ingestion caching).
- **AI**: LangChain4j or Spring AI wrapper for OpenAI & Anthropic Claude APIs.

### Table Stakes Features
- Email-based authentication and user profiles.
- Resume upload (PDF/DOCX) and parsed text profiling.
- Core job aggregators pulling from Lever, Greenhouse, Ashby, Workable, YC, and Wellfound.
- Kanban application tracker board.
- Basic compatibility matching score.

### Critical Watch-Outs
- **Scraping blockades**: Rate limiting on job boards. Mitigation: Use JSON APIs/feeds, rotative request headers, and cache jobs in Redis.
- **LLM Cost Control**: Parsing and tailoring can consume excessive OpenAI/Claude tokens. Mitigation: Pre-filter matches with PostgreSQL FTS; chunk descriptions.
- **Parsing Errors**: OCR/Text extraction issues. Mitigation: Allow user editing of extracted profiles.

---
*Last updated: 2026-06-01*
