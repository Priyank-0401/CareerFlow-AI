# Phase 1: User Authentication & Profile - Context

**Gathered:** 2026-06-01
**Status:** Ready for planning

<domain>
## Phase Boundary

Implement user signup, login, and logout functionalities with secure email/password auth and Google OAuth integration. Manage the user session via JWTs (including refresh tokens), and set up the user profile builder to capture core settings (skills, location, salary preferences).

</domain>

<decisions>
## Implementation Decisions

### Google OAuth Integration
- **D-01**: Google OAuth will automatically register a new user. If the user doesn't exist in the database, a new user account and profile are created immediately.
- **D-02**: Google profile picture URLs will be stored in the database and displayed inside the application.

### Session Lifespan & JWT Policies
- **D-03**: Access tokens will expire in 1 hour.
- **D-04**: Refresh tokens will be stored in HTTP-only cookies for transparent access token renewal.

### Profile Fields & Data Structure
- **D-05**: Preferred Salary is stored as a single number representing the preferred minimum salary (e.g. 100000).
- **D-06**: User Skills are stored as a flexible array of lowercase string tags (e.g., `["react", "java", "spring boot"]`) to allow users to input any custom skill.

### The Agent's Discretion
- Exact UI layout and design for the login and registration forms (utilizing Shadcn UI and Tailwind CSS).
- Validation error message wording.
- Token signature encryption algorithm choice (standard HS256 or RS256).

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Project Specifications
- [.planning/PROJECT.md](file:///d:/Projects/CareerFlow%20AI/.planning/PROJECT.md) — Core value and high-level requirements.
- [.planning/REQUIREMENTS.md](file:///d:/Projects/CareerFlow%20AI/.planning/REQUIREMENTS.md) — Detailed user registration (AUTH-01 to AUTH-03) and profile constraints (USER-01).

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- Greenfield project. No existing code assets to reuse.

### Established Patterns
- Greenfield project. No conventions established yet.

### Integration Points
- This is the foundation module. All subsequent modules (Resume Management, Applications, etc.) will integrate with these User and Session schemas.

</code_context>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.

</deferred>

---

*Phase: 01-user-authentication-profile*
*Context gathered: 2026-06-01*
