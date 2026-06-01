# Pitfalls Research - CareerFlow AI

## Critical Domain Pitfalls

### 1. Web Scraping & IP Rate Limiting
- **The Pitfall**: Greenhouse, Lever, and LinkedIn apply strict rate limits, IP blocking, or Cloudflare verification pages.
- **Prevention Strategy**:
  - Prefer official public JSON/XML feeds or open APIs where available (e.g. Greenhouse API, Ashby API).
  - Implement request delay offsets, proxy rotation, or randomized user-agent strings.
  - Dedicate caching (Redis) so jobs are not refetched unnecessarily.

### 2. High Cost of LLM Tokens (Matching & Tailoring)
- **The Pitfall**: Passing full, long JDs alongside long resume profiles to Claude/GPT-4o on every search will cause high API costs.
- **Prevention Strategy**:
  - Pre-filter matches using local PostgreSQL keyword indexing (Full-Text Search) before sending to LLM.
  - Chunk job descriptions to isolate core requirements (e.g., stripping standard company boilerplates).

### 3. Inaccurate Resume Parsing (Hallucinations)
- **The Pitfall**: Raw text parsing can fail on multi-column layouts, table borders, and custom formatting, resulting in missing skills.
- **Prevention Strategy**:
  - Combine simple rule-based parsers with a structured LLM JSON output schema (Function Calling).
  - Provide a fallback user interface where users can review and correct their parsed details.

### 4. Scheduler Reliability
- **The Pitfall**: Cron schedulers could overlap executions if a scrape takes longer than the scheduled interval (e.g., hourly scrapes backing up).
- **Prevention Strategy**:
  - Use lock systems or transactional state flags (`is_fetching` boolean or Spring Batch job state).

---
*Last updated: 2026-06-01*
