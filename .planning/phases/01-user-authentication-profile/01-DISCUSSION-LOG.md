# Phase 1: User Authentication & Profile - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-06-01
**Phase:** 01-user-authentication-profile
**Areas discussed:** Google OAuth Integration, Session Lifespan & JWT Policies, Profile Fields & Data Structure

---

## Google OAuth Integration

| Option | Description | Selected |
|--------|-------------|----------|
| Automatic Registration | If a user logs in via Google and doesn't exist, create their account and profile automatically. | ✓ |
| Pre-registration Required | Users must register with email/password first, then link their Google account from their profile page. | |

| Option | Description | Selected |
|--------|-------------|----------|
| Store and display profile pic | Save the Google profile picture URL and display it in the application. | ✓ |
| Ignore profile pic | Do not save or display user profile pictures. | |

**User's choice:** Automatic registration and storing profile picture.
**Notes:** Streamlines the onboarding process by auto-creating profiles and personalizing UI with Google avatar images.

---

## Session Lifespan & JWT Policies

| Option | Description | Selected |
|--------|-------------|----------|
| Standard JWT + Refresh Token | Access tokens expire in 1 hour; use Refresh Tokens stored in HTTP-only cookies to renew session transparently. | ✓ |
| Simple Long-lived JWT | Tokens expire in 7 days; store in localStorage, no refresh token logic. | |
| Short-lived JWT (No Refresh) | Tokens expire in 24 hours; user must log in again when it expires. | |

**User's choice:** Standard JWT + Refresh Token.
**Notes:** Prioritizes security with short-lived access tokens while maintaining a seamless user experience using cookies for background session renewals.

---

## Profile Fields & Data Structure

| Option | Description | Selected |
|--------|-------------|----------|
| Min-Max Range | Store minimum and maximum values separately (e.g. Min: 80,000, Max: 120,000) with currency code. | |
| Single Number | Store a single preferred minimum salary (e.g. 100,000+). | ✓ |
| Free-form Text | Allow free text (e.g. "100k-120k USD", "negotiable"). | |

| Option | Description | Selected |
|--------|-------------|----------|
| String Tags | A flexible array of strings (lowercase tags, e.g. ["react", "java", "spring boot"]) so users can type any skill. | ✓ |
| Predefined Dictionary | Users select skills from a predefined dictionary/list in the DB, plus a custom write-in fallback. | |

**User's choice:** Single number for minimum salary, and flexible string tags array for user skills.
**Notes:** Simpler salary representation (focused on threshold) and open-ended tags for developer skills.

---

## the agent's Discretion

- Setup of form validation messages and client-side schemas.
- UI styling and layout spacing for login, register, and profile configuration screens.
- Choice of HS256 vs RS256 token verification signing algorithm.

## Deferred Ideas

None.

---

*Phase: 01-user-authentication-profile*
*Discussion log generated: 2026-06-01*
