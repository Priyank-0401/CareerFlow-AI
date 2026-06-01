# Roadmap: CareerFlow AI

## Overview

This roadmap defines the sequence of execution for CareerFlow AI v1.0, translating the SRS modules into 10 highly focused, incremental phases. Development proceeds sequentially through database design, backend API development, and frontend integration for each core module.

## Phases

- [ ] **Phase 1: User Authentication & Profile** - Email/Password registration, JWT sessions, Google OAuth, and user profile store.
- [ ] **Phase 2: Resume Ingestion & AI Profile** - Resume upload (PDF/DOCX), text extraction, and parsing to construct user AI profile.
- [ ] **Phase 3: Job Aggregation & Sync Scheduler** - Job aggregation from Lever, Greenhouse, Ashby, Workable, YC, and Wellfound with duplicate detection and hourly/daily scheduler.
- [ ] **Phase 4: Job Search & Bookmarking** - Search and filtering (remote, location, salary) and bookmarks.
- [ ] **Phase 5: AI Job Matching & Gap Analysis** - Resume-JD compatibility score, skill gap identification, and matching explanation.
- [ ] **Phase 6: Application Kanban Tracker** - Board workspace tracking applications (Saved, Applied, Interview, Offer, Rejected) with notes.
- [ ] **Phase 7: AI Resume Tailoring** - Customized resume variant generation and keyword optimization.
- [ ] **Phase 8: Cover Letter Generator** - Tailored cover letter generator based on resume and target job description.
- [ ] **Phase 9: Notifications (Email & Telegram)** - Daily email digest and Telegram smart alerts for >80% match scores.
- [ ] **Phase 10: Analytics Dashboard** - Success metrics and conversion rate graphs.

## Phase Details

### Phase 1: User Authentication & Profile
**Goal**: Core security and profile storage.
**Depends on**: Nothing
**Requirements**: [AUTH-01, AUTH-02, AUTH-03, USER-01]
**Success Criteria**:
  1. User can register, verify, log in, and log out with email/password.
  2. User can authenticate via Google OAuth.
  3. User can save their profile settings (skills, preferences, experience level).
**Plans**: 1 plan

Plans:
- [ ] 01-01: Implement Core Authentication and Profile schemas, backend security filters, REST endpoints, and React frontend UI screens.


### Phase 2: Resume Ingestion & AI Profile
**Goal**: Resume upload and parsing.
**Depends on**: Phase 1
**Requirements**: [RES-01, RES-02, RES-03]
**Success Criteria**:
  1. User can upload a PDF or DOCX resume.
  2. System extracts and displays parsed skills, experiences, and education.
  3. System builds a profile summary and career interests outline automatically.
**Plans**: TBD

### Phase 3: Job Aggregation & Sync Scheduler
**Goal**: Automated ingestion of job postings from 6 target platforms.
**Depends on**: Phase 2
**Requirements**: [JOB-01, JOB-02, JOB-03]
**Success Criteria**:
  1. Jobs are successfully pulled from Lever, Greenhouse, Ashby, Workable, YC, and Wellfound feeds/APIs.
  2. Duplicate jobs from the same company are stored once.
  3. Spring Scheduler successfully triggers updates automatically.
**Plans**: TBD

### Phase 4: Job Search & Bookmarking
**Goal**: Querying and saving aggregated jobs.
**Depends on**: Phase 3
**Requirements**: [DSC-01, DSC-02, DSC-03]
**Success Criteria**:
  1. User can search jobs via full-text search under 2 seconds.
  2. User can filter by location, remote status, and salary bounds.
  3. User can save/bookmark a job listing.
**Plans**: TBD

### Phase 5: AI Job Matching & Gap Analysis
**Goal**: Matching engine for JDs vs parsed resumes.
**Depends on**: Phase 4
**Requirements**: [MATCH-01, MATCH-02, MATCH-03]
**Success Criteria**:
  1. System calculates and shows match percentage (e.g. 85%) for saved jobs.
  2. System displays missing vs strong skills.
  3. User can read AI-generated explanation of the compatibility score.
**Plans**: TBD

### Phase 6: Application Kanban Tracker
**Goal**: Visual dashboard for application status management.
**Depends on**: Phase 5
**Requirements**: [TRK-01, TRK-02, TRK-03]
**Success Criteria**:
  1. User sees and updates application status via Kanban board (Saved -> Applied -> Interview, etc.).
  2. User can add and view custom recruiter and interview notes.
  3. System records historical dates of status changes.
**Plans**: TBD

### Phase 7: AI Resume Tailoring
**Goal**: Customize resume content dynamically to match job specifications.
**Depends on**: Phase 6
**Requirements**: [TLR-01, TLR-02]
**Success Criteria**:
  1. User can download a tailored resume variant for a specific application.
  2. AI optimizes resume keywords without introducing false claims.
**Plans**: TBD

### Phase 8: Cover Letter Generator
**Goal**: AI cover letter generation.
**Depends on**: Phase 7
**Requirements**: [CVL-01]
**Success Criteria**:
  1. User can click a button to generate a tailored cover letter PDF/text for any job listing.
**Plans**: TBD

### Phase 9: Notifications (Email & Telegram)
**Goal**: Outbound alerts on compatibility metrics.
**Depends on**: Phase 8
**Requirements**: [NOTF-01, NOTF-02]
**Success Criteria**:
  1. User receives daily email summaries of new relevant jobs.
  2. User receives a Telegram push message instantly when a >80% matching job is found.
**Plans**: TBD

### Phase 10: Analytics Dashboard
**Goal**: Analytics visualization for application performance.
**Depends on**: Phase 9
**Requirements**: [ANL-01, ANL-02]
**Success Criteria**:
  1. User sees visual success rates (e.g., Application to Interview rates) on a dashboard.
**Plans**: TBD

## Progress

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. User Auth & Profile | 0/1 | Not started | - |
| 2. Resume Ingestion | 0/TBD | Not started | - |
| 3. Job Aggregation | 0/TBD | Not started | - |
| 4. Job Search | 0/TBD | Not started | - |
| 5. AI Matching | 0/TBD | Not started | - |
| 6. Application Tracker | 0/TBD | Not started | - |
| 7. AI Resume Tailoring | 0/TBD | Not started | - |
| 8. Cover Letter Generator | 0/TBD | Not started | - |
| 9. Notifications | 0/TBD | Not started | - |
| 10. Analytics Dashboard | 0/TBD | Not started | - |
