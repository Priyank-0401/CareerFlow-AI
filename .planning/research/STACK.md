# Technical Stack Research - CareerFlow AI

## Core Stack

### Frontend
- **React 19** + **TypeScript** + **Vite**: Modern, fast build toolchain.
- **Tailwind CSS**: Utility-first CSS styling.
- **Shadcn UI** + **Radix UI**: Accessible, customizable component primitives.
- **Axios** / **React Query (TanStack Query)**: For clean API data fetching and cache state management.
- **Zustand**: Lightweight global state management for user session and board states.

### Backend
- **Java 21** + **Spring Boot 3.3**: Enterprise-grade robustness, security, and performance.
- **Spring Security** + **Spring Web**: Rest API endpoints and security configurations.
- **Spring Data JPA**: Seamless database interactions.
- **Spring Batch** / **Spring Scheduler**: Orchestrates job aggregation schedules.

### Database & Cache
- **PostgreSQL 16**: Relational database with support for Full-Text Search.
- **Redis 7**: Cache store for active jobs and temporary web scraped data.

### AI Integrations
- **LangChain4j** / **Spring AI**: Integration with **OpenAI (GPT-4o)** and **Anthropic (Claude 3.5 Sonnet)**.
- **Apache Tika** / **PDFBox**: To parse text from uploaded PDF/DOCX resumes.

## Evaluation & Alternatives Considered

| Component | Selected | Alternatives | Rationale |
|-----------|----------|--------------|-----------|
| Parser | Apache Tika | Python (PyPDF2) | Keeps the backend stack uniform in Java/Spring Boot without a separate Python service. |
| Search | PostgreSQL FTS | Elasticsearch | Avoids infrastructure overhead in v1; PostgreSQL handles 10k+ rows easily. |
| AI Client | Spring AI | Raw HTTP Clients | Provides high-level abstractions for prompting, chat memory, and parsing. |

---
*Last updated: 2026-06-01*
