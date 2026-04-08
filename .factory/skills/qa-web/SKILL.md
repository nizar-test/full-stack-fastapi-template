---
name: qa-web
description: >
  QA tests for the web frontend app. Tests login, signup, password recovery,
  items CRUD, user settings, and admin panel using agent-browser.
  Verifies UI interactions and permission boundaries across personas.
---

# QA Web Frontend

## App Overview

- **Framework**: React 19 + Vite 7 + TanStack Router
- **UI**: Radix UI + Tailwind CSS 4 + shadcn-style components
- **Forms**: React Hook Form + Zod validation
- **Auth**: JWT Bearer token stored in localStorage
- **API Client**: Auto-generated from OpenAPI spec via @hey-api/openapi-ts

## Testing Target

### Local Development (Default)
1. Ensure Docker Compose services are running (`docker compose up -d`)
2. Frontend is served at `http://localhost:5173`
3. Backend API at `http://localhost:8000`
4. Mailcatcher at `http://localhost:1080`

### CI Environment
1. Start the dev server locally: `cd frontend && bun install && bun run dev &`
2. Wait for `http://localhost:5173` to respond
3. Ensure backend is also running

**CRITICAL:** Never fall back to a remote environment (staging/prod) when testing a PR branch. Either use a local dev server or report BLOCKED.

## Authentication

### Admin Login
1. Navigate to `http://localhost:5173/login`
2. Enter email from `FIRST_SUPERUSER` env var
3. Enter password from `FIRST_SUPERUSER_PASSWORD` env var
4. Click "Log In" button
5. Verify redirect to dashboard (`/`)
6. Verify admin can see "Admin" link in sidebar/navigation

### Regular User Login
1. First create the user via signup flow (see Flow 2) or API
2. Navigate to `/login`
3. Enter credentials
4. Click "Log In"
5. Verify redirect to dashboard
6. Verify NO "Admin" link visible

### API-based Auth (faster for setup)
```
POST http://localhost:8000/api/v1/login/access-token
Content-Type: application/x-www-form-urlencoded
username=<email>&password=<password>
```
Use the returned `access_token` as Bearer token for API calls to create test data.

## Available Test Flows

### Flow 1: Login
**Relevant when:** Changes to `frontend/src/routes/login.tsx`, auth hooks, login API, or any auth-related code.

**Steps (admin persona):**
1. Navigate to `/login`
2. Verify login form is displayed with email, password fields, and "Remember me" checkbox
3. Enter valid admin credentials
4. Click "Log In"
5. Verify redirect to dashboard
6. Verify user info displayed correctly

**Steps (invalid credentials):**
1. Navigate to `/login`
2. Enter invalid email/password
3. Click "Log In"
4. Verify error message is displayed
5. Verify user stays on login page

**Remember Me (if present):**
1. Login with "Remember me" checked -- verify token persists
2. Login without "Remember me" -- verify session behavior

### Flow 2: Signup
**Relevant when:** Changes to `frontend/src/routes/signup.tsx`, signup API, user creation logic.

**Steps (new_signup persona):**
1. Navigate to `/signup`
2. Fill in: Full Name, Email (`qa+signup_{RUN_ID}@example.com`), Password, Confirm Password
3. Click "Sign Up"
4. Verify success message or redirect to login
5. Login with the new credentials
6. Verify dashboard shows empty state (no items)

**Negative test:**
1. Try signup with already-existing email
2. Verify appropriate error message
3. Try signup with weak/mismatched passwords
4. Verify validation errors

### Flow 3: Password Recovery/Reset
**Relevant when:** Changes to password recovery routes, email templates, reset flow.

**Steps:**
1. Navigate to `/recover-password`
2. Enter a registered user's email
3. Click submit
4. Check Mailcatcher API (`GET http://localhost:1080/messages`) for the recovery email
5. Extract reset token/link from email
6. Navigate to `/reset-password` with the token
7. Enter new password
8. Verify success message
9. Login with new password to confirm it works

**Mailcatcher API:**
- List messages: `GET http://localhost:1080/messages`
- Get message: `GET http://localhost:1080/messages/{id}.html`
- Delete all: `DELETE http://localhost:1080/messages`

### Flow 4: Items CRUD
**Relevant when:** Changes to items routes, item components, items API endpoints.

**Steps (regular_user persona):**
1. Login as regular user
2. Navigate to `/items`
3. Verify empty state or existing items list
4. **Create**: Click "Add Item", fill title and description, submit
5. Verify new item appears in list
6. **Read**: Click on item to view details
7. **Update**: Edit item title/description, save
8. Verify changes are reflected
9. **Delete**: Delete the item
10. Verify item is removed from list

**Steps (admin persona):**
1. Login as admin
2. Navigate to `/items`
3. Verify admin can see items from all users (if applicable)

**Negative test:**
1. Try creating item with empty/invalid data
2. Verify validation errors

### Flow 5: User Settings
**Relevant when:** Changes to settings routes, profile components, password change, account deletion.

**Steps (regular_user persona):**
1. Login as regular user
2. Navigate to `/settings`
3. **Profile Update**: Change full name, save, verify update
4. **Password Change**: Enter current password, new password, confirm -- verify success
5. **Email Display**: Verify email is shown (may be read-only)

**Account Deletion (use dedicated test user):**
1. Login as a disposable test user
2. Navigate to `/settings`
3. Click "Delete Account" or similar
4. Confirm deletion
5. Verify redirect to login
6. Verify cannot login with deleted credentials

### Flow 6: Admin Panel
**Relevant when:** Changes to admin routes, user management components, admin API endpoints.

**Steps (admin persona):**
1. Login as admin
2. Navigate to `/admin`
3. Verify user list is displayed
4. **Create User**: Click add user, fill details, submit
5. Verify new user appears in list
6. **Edit User**: Modify user details (role, status)
7. **Delete User**: Remove a test user
8. Verify user is removed from list

**Negative test (regular_user persona):**
1. Login as regular user
2. Try to navigate to `/admin`
3. Verify access is denied (redirect to dashboard or error message)
4. Try to access admin API endpoints directly
5. Verify 403/401 response

## Persona Test Matrix

| Flow | Admin | Regular User | New Signup |
|------|-------|--------------|------------|
| Login | Primary | Secondary | - |
| Signup | - | - | Primary |
| Password Recovery | - | Primary | - |
| Items CRUD | Secondary (see all) | Primary (own items) | Verify empty state |
| User Settings | Secondary | Primary | - |
| Admin Panel | Primary | Negative test (denied) | - |

## Known Failure Modes

1. **Vite HMR websocket.** Agent-browser may see websocket connection errors in the console from Vite's hot module reload. These are harmless and should be ignored.

2. **OAuth2 form encoding.** The login endpoint expects `application/x-www-form-urlencoded` with `username` (not `email`) and `password` fields. If testing via curl/API, use the correct content type.

3. **First superuser creation.** The first superuser is created by the `prestart` script. If the database is fresh and prestart hasn't run, admin login will fail. Ensure `docker compose up` has completed the prestart service.

4. **Mailcatcher availability.** Mailcatcher only runs in local dev via Docker Compose. Password recovery email tests will be BLOCKED in environments without Mailcatcher.

5. **Token in localStorage.** The app stores the JWT token in `localStorage.access_token`. After login, verify this key exists. After logout, verify it's cleared.
