# Phase 1: User Authentication & Profile - Research

## Technical Domain Overview

This research covers the implementation of a secure, robust, and user-friendly Authentication and Profile system for CareerFlow AI using React 19, Spring Boot 3.3, and PostgreSQL 16.

### 1. Spring Security & OAuth2 Client Setup
- **Dependencies**: Add `spring-boot-starter-security`, `spring-boot-starter-oauth2-client`, and `io.jsonwebtoken:jjwt-api` (plus implementation and jackson support) to backend `pom.xml`.
- **Configuration**:
  - Configure `SecurityFilterChain` to permit all on `/api/auth/**` (register, login, refresh) and secure all other endpoints.
  - Implement a custom `OAuth2UserService` to load Google user info.
  - Implement `CustomSuccessHandler` (extending `SimpleUrlAuthenticationSuccessHandler`) to handle successful Google logins:
    - Retrieve or auto-create the user in the database.
    - Generate a short-lived access JWT.
    - Generate a long-lived refresh JWT, store it in the database (or Redis) for validation, and set it in a secure, HTTP-only, `SameSite=Strict` cookie.
    - Redirect the user back to the React frontend with the access token as a query parameter (or write it to local storage via postMessage if using a pop-up window).

### 2. JWT & Refresh Token Strategy
- **Access Token (1 Hour)**: Sent in authorization header as `Bearer <JWT>`. Standard claims: `sub` (user ID or email), `roles`, `iat`, `exp`.
- **Refresh Token (7 Days)**:
  - Stored in a database table `refresh_tokens` (fields: `id`, `token_hash`, `user_id`, `expiry_date`, `revoked`).
  - Saved in client browser cookies with: `HttpOnly=true`, `Secure=true`, `SameSite=Strict`, `Path=/api/auth/refresh`.
  - On `/api/auth/refresh` endpoint request: Validate refresh token cookie against database, verify expiration, rotate the refresh token (generate a new one and invalidate the old one), and return a fresh access token.

### 3. Database Schema (PostgreSQL 16)

```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Users Table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255), -- Nullable for OAuth users
    name VARCHAR(255) NOT NULL,
    provider VARCHAR(50) DEFAULT 'LOCAL', -- LOCAL or GOOGLE
    avatar_url VARCHAR(512),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- User Profiles Table
CREATE TABLE user_profiles (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
    location VARCHAR(255),
    experience VARCHAR(100),
    preferred_salary BIGINT,
    skills TEXT[] DEFAULT '{}', -- PostgreSQL text array for tag lists
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Refresh Tokens Table
CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token VARCHAR(512) UNIQUE NOT NULL,
    expiry_date TIMESTAMP WITH TIME ZONE NOT NULL,
    revoked BOOLEAN DEFAULT FALSE
);
```

### 4. Validation Architecture

To verify the authentication and profile components:
- **Unit Tests**:
  - JUnit 5 / MockMvc tests for `AuthController` and `ProfileController`.
  - Spring Security integration tests asserting unauthorized access is rejected on protected endpoints.
- **Integration Tests**:
  - Test login/register service methods against a Testcontainers PostgreSQL instance.
- **Manual Verification**:
  - Postman / curl scripts testing signup, login, refresh token rotation, and profile creation endpoints.
  - Browser verification of OAuth2 redirect, cookie presence, and localStorage token handling.

## Key Recommendations
- **OAuth User Merging**: If a user attempts to sign up via local registration with an email that already registered via Google, deny with a clear "Use Google Login" message.
- **Token Rotation**: Enforce single-use refresh tokens (Refresh Token Rotation) to detect token theft. If a refresh token is reused, invalidate all active tokens for that user.

---
*Last updated: 2026-06-01*
