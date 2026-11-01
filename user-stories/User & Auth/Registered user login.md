---
id: US-2
status: analyzed
qase_suite: User & Auth.Login
qase_cases:
  - TF-26
  - TF-27
  - TF-28
  - TF-29
  - TF-30
  - TF-31
  - TF-32
  - TF-33
  - TF-34
  - TF-36
  - TF-37
  - TF-38
code_commit: 4e3851b
code_paths:
  - services/users-service/app/main.py
  - services/users-service/app/security.py
  - services/users-service/app/schemas.py
  - services/users-service/app/config.py
  - services/gateway/app/main.py
  - ui/src/hooks/useAuth.tsx
  - ui/src/api/client.ts
  - ui/src/components/Navbar.tsx
  - ui/src/pages/LoginPage.tsx
related:
  - "[[User registration]]"
---

## Description

**As an** already registered user,  
**I want to** log in to the system using my email and password,  
**So that** I can access my personal account and secure data.

## Acceptance Criteria

- **AC-1:** The `Email` field accepts only a valid email format.
- **AC-2:** If the email is not registered or the password is wrong, the error message _"Invalid email or password"_ is shown.
- **AC-3:** On successful login, an access token and a refresh token are generated. The access token contains the user's roles as the `is_admin` and `is_seller` claims.
- **AC-4:** Characters in the `Password` field are masked by default.
- **AC-5:** After successful login, the user is redirected to the Market page (`/`) and sees their full name in the NavBar.
- **AC-6:** The email is case-insensitive at login.

## Decisions

- **AC-1:** The email format is checked only by the browser's native validation (`type="email"`): whatever the browser accepts is valid (e.g. `user@domain`; surrounding spaces are trimmed), and its own message is enough. Native browser checks get no test cases. The login API doesn't validate the format; any unknown username gets `401`.
- **AC-2:** Wrong credentials cover both an unregistered email and a wrong password for an existing email. Both get the same `401` _"Invalid email or password"_ (`services/users-service/app/main.py:107`), so the API doesn't reveal which emails are registered.
- **AC-2:** Brute-force protection (rate limiting, lockout after failed logins) is out of scope for this story.
- **AC-3:** The user's roles are the `is_admin` and `is_seller` claims (`services/users-service/app/security.py:33`); a refresh token is issued alongside the access token.
- **AC-5:** The NavBar shows the user's full name (`ui/src/components/Navbar.tsx:45`). After login the user always goes to the Market page, even when they were sent to the Login page from a protected page (`ui/src/pages/LoginPage.tsx:21`).
- **AC-6:** The email is case-insensitive at login. Today it is matched as typed (`services/users-service/app/main.py:104`), so the case for it is expected to fail.
- An already logged-in user who opens the Login page sees the login form, as today; this is out of scope.

## Open questions
