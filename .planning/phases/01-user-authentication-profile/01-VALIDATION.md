---
phase: 1
slug: user-authentication-profile
status: draft
nyquist_compliant: true
wave_0_complete: false
created: 2026-06-01
---

# Phase 1 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | JUnit 5 + MockMvc (Backend), Vitest (Frontend) |
| **Config file** | pom.xml (Backend), vitest.config.ts (Frontend) |
| **Quick run command** | `mvn test -Dtest=*ControllerTest` |
| **Full suite command** | `mvn test; npm run test` |
| **Estimated runtime** | ~10 seconds |

---

## Sampling Rate

- **After every task commit:** Run quick backend/frontend test commands.
- **After every plan wave:** Run full test suite command.
- **Before `/gsd-verify-work`:** Full suite must be green.
- **Max feedback latency:** 15 seconds.

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| 01-01-01 | 01 | 1 | AUTH-01 | — | Passwords hashed using BCrypt | Integration | `mvn test -Dtest=AuthServiceTest` | ❌ W0 | ⬜ pending |
| 01-01-02 | 01 | 1 | AUTH-02 | — | JWT parsing & validation | Unit | `mvn test -Dtest=JwtProviderTest` | ❌ W0 | ⬜ pending |
| 01-01-03 | 01 | 2 | AUTH-03 | — | Google OAuth success redirect | Integration | `mvn test -Dtest=OAuthSuccessHandlerTest` | ❌ W0 | ⬜ pending |
| 01-01-04 | 01 | 3 | USER-01 | — | Profile data creation/fetch | Integration | `mvn test -Dtest=ProfileControllerTest` | ❌ W0 | ⬜ pending |
| 01-01-05 | 01 | 4 | AUTH-01 | — | Frontend register form renders and calls API | Unit | `npm run test -- AuthForm.test.tsx` | ❌ W0 | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

- [ ] Backend: Configure Spring Security baseline and test dependency stubs.
- [ ] Frontend: Configure Vitest testing configuration.

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| Google OAuth Redirect | AUTH-03 | Requires browser authentication session | Click 'Login with Google', log in via browser, verify successful redirect back to frontend application with cookies set. |

---

## Validation Sign-Off

- [x] All tasks have `<automated>` verify or Wave 0 dependencies
- [x] Sampling continuity: no 3 consecutive tasks without automated verify
- [x] Wave 0 covers all MISSING references
- [x] No watch-mode flags
- [x] Feedback latency < 15s
- [x] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
