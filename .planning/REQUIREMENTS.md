# Requirements: CareerFlow AI

**Defined**: 2026-06-01
**Core Value**: Streamlining the job search and application pipeline through automated job aggregation, precise AI-powered resume matching, and intelligent tailoring.

## v1 Requirements

Requirements for the initial release, mapped to active phases.

### Module 1: User Management
- [ ] **AUTH-01**: User can register and sign up with email and password.
- [ ] **AUTH-02**: User can log in and log out securely, with JWT-based session persistence.
- [ ] **AUTH-03**: User can authenticate using Google OAuth.
- [ ] **USER-01**: User can create and update their profile with details like Name, Email, Location, Experience, Preferred Salary, and Skills.

### Module 2: Resume Management
- [ ] **RES-01**: User can upload resumes in PDF and DOCX formats.
- [ ] **RES-02**: System parses uploaded resume extracting Skills, Education, Projects, Experience, and Technologies.
- [ ] **RES-03**: System builds user AI profile consisting of user skill profile, career interests, and experience summary.

### Module 3: Job Aggregation Engine (Phase 1 Sources)
- [ ] **JOB-01**: System automatically fetches jobs from Wellfound, Y Combinator Jobs, Greenhouse, Lever, Ashby, and Workable.
- [ ] **JOB-02**: Scheduler runs hourly/daily job aggregation tasks.
- [ ] **JOB-03**: System detects and stores duplicate job postings once (e.g., across Lever and company site).

### Module 4: Job Discovery
- [ ] **DSC-01**: User can search jobs by Role, Skills, Company, and Location.
- [ ] **DSC-02**: User can filter jobs by Remote Status (Remote, Hybrid, Onsite), Salary, Experience, and Company Size.
- [ ] **DSC-03**: User can bookmark/save jobs.

### Module 5: AI Matching Engine
- [ ] **MATCH-01**: System analyzes Resume vs JD to output a compatibility Match Score percentage.
- [ ] **MATCH-02**: System outputs a Skill Gap Analysis identifying missing and strong skills.
- [ ] **MATCH-03**: AI generates an explanation of why the candidate was matched.

### Module 6: Application Tracker
- [ ] **TRK-01**: User can track applications using a Kanban Board with columns: Saved, Applied, Screening, Interview, Offer, Rejected.
- [ ] **TRK-02**: User can add interview and recruiter notes to each application.
- [ ] **TRK-03**: System tracks timeline dates (Applied Date, Interview Date, Outcome Date).

### Module 7: AI Resume Tailoring
- [ ] **TLR-01**: System generates customized resume variants matching specific Job Descriptions.
- [ ] **TLR-02**: AI applies keyword optimization and phrasings without falsifying credentials.

### Module 8: Cover Letter Generator
- [ ] **CVL-01**: System generates tailored cover letters based on user's resume and job description.

### Module 9: Notifications
- [ ] **NOTF-01**: Daily email digest summarizing newly found jobs.
- [ ] **NOTF-02**: Telegram smart alert notifications when a job matches with a compatibility score > 80%.

### Module 10: Analytics Dashboard
- [ ] **ANL-01**: User can view analytics dashboard displaying total applications sent, interviews, rejections, and offers.
- [ ] **ANL-02**: User can view success metrics such as Application -> Interview and Interview -> Offer conversion rates.

## v2 Requirements

Deferred to Phase 2/future releases.

### Module 3: Job Aggregation Engine (Phase 2 Sources)
- **JOB-04**: System automatically fetches jobs from LinkedIn, Naukri, and Indeed.

### Module 11: AI Career Agent
- **AGNT-01**: Conversational career assistant to answer user questions (e.g., "Find remote Product Ops jobs", "What skills am I missing?", "Which applications need follow-up?").

## Out of Scope

| Feature | Reason |
|---------|--------|
| Auto-submit applications | Risk of getting blacklisted by company ATS platforms or triggering anti-bot protections |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | Phase 1 | Pending |
| AUTH-02 | Phase 1 | Pending |
| AUTH-03 | Phase 1 | Pending |
| USER-01 | Phase 1 | Pending |
| RES-01 | Phase 2 | Pending |
| RES-02 | Phase 2 | Pending |
| RES-03 | Phase 2 | Pending |
| JOB-01 | Phase 3 | Pending |
| JOB-02 | Phase 3 | Pending |
| JOB-03 | Phase 3 | Pending |
| DSC-01 | Phase 4 | Pending |
| DSC-02 | Phase 4 | Pending |
| DSC-03 | Phase 4 | Pending |
| MATCH-01 | Phase 5 | Pending |
| MATCH-02 | Phase 5 | Pending |
| MATCH-03 | Phase 5 | Pending |
| TRK-01 | Phase 6 | Pending |
| TRK-02 | Phase 6 | Pending |
| TRK-03 | Phase 6 | Pending |
| TLR-01 | Phase 7 | Pending |
| TLR-02 | Phase 7 | Pending |
| CVL-01 | Phase 8 | Pending |
| NOTF-01 | Phase 9 | Pending |
| NOTF-02 | Phase 9 | Pending |
| ANL-01 | Phase 10 | Pending |
| ANL-02 | Phase 10 | Pending |

**Coverage:**
- v1 requirements: 26 total
- Mapped to phases: 26
- Unmapped: 0 ✓

---
*Requirements defined: 2026-06-01*
*Last updated: 2026-06-01 after initial definition*
