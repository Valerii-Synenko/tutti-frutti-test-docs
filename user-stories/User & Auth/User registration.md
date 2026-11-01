---
id: US-1
status: analyzed
qase_suite: User & Auth.Registration
qase_cases:
  - TF-41
  - TF-42
  - TF-43
  - TF-44
  - TF-45
  - TF-46
  - TF-48
  - TF-49
  - TF-50
  - TF-51
  - TF-52
  - TF-53
  - TF-54
  - TF-55
  - TF-56
  - TF-57
  - TF-58
  - TF-59
  - TF-60
  - TF-61
  - TF-62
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
  - ui/src/pages/RegisterPage.tsx
related:
  - "[[Registered user login]]"
---

## Description

**As an** unregistered visitor,  
**I want to** create an account using my email and a secure password,  
**So that** I can become a registered user and access personalised features of the system.

## Acceptance Criteria

### Form layout

- **AC-1:** The registration form contains the mandatory fields `Full Name`, `Email` and `Password`, and the `Create account` button.
- **AC-2:** The form contains a link/button that takes already registered users to the Login page.

### Full Name and Email validation

- **AC-3:** The `Full Name` field cannot be empty or consist only of spaces, and is at most 255 characters long.
- **AC-4:** The `Email` field accepts only a valid email format (e.g. `name@domain.com`). If the format is invalid (e.g. missing `@` or domain), the browser's native validation message is shown and the form is not sent.
- **AC-5:** The email address must be unique, regardless of letter case. If a user submits an email that is already registered, the error _"An account with this email already exists"_ is shown after submission.

### Password requirements

- **AC-6:** The password must meet all of the following:
    - from 8 to 128 characters long;
    - at least one uppercase letter (A–Z);
    - at least one lowercase letter (a–z);
    - at least one digit (0–9);
    - at least one special character (e.g. `@`, `#`, `$`, `%`).
- **AC-7:** If any rule from AC-6 is not met while the user is typing, the dynamic hint/error _"Password does not meet complexity requirements"_ is shown under the `Password` field. It disappears once all rules are met.
- **AC-8:** Characters in the `Password` field are masked by default.

### Successful registration

- **AC-9:** When the user clicks the `Create account` button with valid data, the user account is created in the database.
- **AC-10:** The user is logged in automatically and redirected to the Market page (`/`).
- **AC-11:** An authorisation (session) token containing the new user's default role (regular user: `is_admin` and `is_seller` are `false`) is generated in the background.

## Decisions

- **AC-4:** The email format is checked by the browser's native validation (`type="email"`), with the browser's own message; the same goes for the mandatory fields (`required`) and the minimum password length (`minLength`) in the form (`ui/src/pages/RegisterPage.tsx`). Native browser checks get no test cases; the API rules behind them are tested at the API level.
- **AC-5:** The story's message _"An account with this email already exists"_ is the correct one. The API returns _"Email already registered"_ (`services/users-service/app/main.py:88`), so the cases for it are expected to fail.
- **AC-5:** Uniqueness ignores letter case (`User@x.com` = `user@x.com`). Today the email is compared as typed (`services/users-service/app/main.py:86`), so the case for it is expected to fail. Surrounding spaces are trimmed by the browser natively.
- **AC-6:** All complexity rules stand. Only the length is enforced today (8–128, `services/users-service/app/schemas.py:8`), so the complexity case is expected to fail. The 128-character maximum is now part of AC-6.
- **AC-7:** The hint appears under the `Password` field while the user types and disappears once all rules are met. It isn't implemented yet, so the case for it is expected to fail.
- **AC-3:** A name made only of spaces is invalid, and the maximum length is 255 characters (`services/users-service/app/schemas.py:9`). Today a whitespace-only name is accepted, so the case for it is expected to fail.
- **AC-9:** The `Create account` button is disabled only while the request is in progress; "active" in the story means just that.
- **AC-8:** The form has a single `Password` field; no "Confirm password" field is expected.
- **AC-11:** The default role is "regular user": the access token carries `is_admin` and `is_seller`, both `false` for a new user (`services/users-service/app/security.py:33`).
- **AC-10 / AC-11:** `POST /auth/register` returns no tokens; the UI logs in with a second call right after it (`ui/src/hooks/useAuth.tsx:76`). If that call fails, the account exists and the user sees the error on the form and can log in later; this is accepted.

## Open questions
