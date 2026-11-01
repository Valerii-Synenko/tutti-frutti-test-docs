---
id: US-3
status: analyzed
qase_suite: User & Auth.Logout
qase_cases:
  - TF-2
  - TF-3
  - TF-4
  - TF-5
  - TF-6
  - TF-7
  - TF-8
  - TF-9
  - TF-10
  - TF-11
  - TF-12
  - TF-13
  - TF-14
  - TF-15
  - TF-16
  - TF-17
  - TF-18
  - TF-19
  - TF-20
  - TF-21
  - TF-22
  - TF-63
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
  - ui/src/hooks/useCart.tsx
  - ui/src/pages/CabinetPage.tsx
  - ui/src/pages/OrdersPage.tsx
related:
  - "[[Registered user login]]"
  - "[[User registration]]"
---

## Description

**As a** logged-in user,  
**I want to** log out of my account,  
**So that** nobody else using this browser can act on my behalf or see my personal data.

## Acceptance Criteria

### Logout control

- **AC-1:** The `Log out` button is shown in the NavBar on every page only while the user is logged in. A logged-out visitor sees the `Log in` link instead.

### Successful logout

- **AC-2:** After clicking `Log out`, the user is redirected to the Market page (`/`).
- **AC-3:** After logout, the NavBar no longer shows the user's name, the `My Orders` link or the `Log out` button, and shows the `Log in` link.
- **AC-4:** After logout, the cart is cleared, so the next person who logs in on this browser does not inherit it.
- **AC-5:** After logout, the browser `Back` button does not return the user to a page that was rendered while they were logged in.

### Session termination

- **AC-6:** Logout revokes the user's refresh token on the server. A revoked refresh token can no longer be exchanged for a new access token. A user can't revoke another user's refresh token.
- **AC-7:** After logout, opening a page that requires authentication (e.g. `/cabinet`) redirects the user to the Login page (`/login`).
- **AC-8:** The logout endpoint requires a valid access token. A request without one is rejected with `401`.

## Decisions

- **AC-6:** Only the refresh token is revoked. The access token stays valid until it expires (15 min by default) and is not tracked server-side (`services/users-service/app/main.py:197`); this short window is accepted.
- **AC-6:** The refresh token in the logout request is optional, and a missing, empty or malformed one is ignored with `204` (`services/users-service/app/main.py:202`). Logout never fails for the user; there is just nothing to revoke.
- **AC-6:** Logout must not revoke another user's refresh token. Today the API doesn't check that the token belongs to the caller (`services/users-service/app/main.py:200`), so the case for it is expected to fail.
- **AC-6:** Logging out on one device doesn't end sessions on other devices; "log out everywhere" is out of scope.
- **AC-2 / AC-6:** The UI logs the user out locally right away and doesn't wait for the logout request (`ui/src/hooks/useAuth.tsx:86`). If that request fails (network error, expired access token, which gets `401` per AC-8), the refresh token stays valid until it expires; this is accepted.
- **AC-7:** Every page that requires login redirects a logged-out user to the Login page, including My Orders. Today `/orders` shows "No orders yet." instead (`ui/src/pages/OrdersPage.tsx:13`), so the case for it is expected to fail.
- **AC-4:** The cart is cleared only by the `Log out` button (`ui/src/components/Navbar.tsx:14`); other ways a session ends (e.g. expired tokens) are out of scope.
- No confirmation dialog before logout and no message after it.

## Open questions
