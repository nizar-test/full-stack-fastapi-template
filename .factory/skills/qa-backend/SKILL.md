---
name: qa-backend
description: >
  QA tests for the backend API. Tests authentication endpoints, user management,
  items CRUD, and admin operations using curl/API calls.
  Verifies API behavior, status codes, and permission boundaries across personas.
---

# QA Backend API

## App Overview

- **Framework**: FastAPI (Python)
- **Database**: PostgreSQL with SQLModel ORM
- **Auth**: JWT Bearer tokens (HS256, PyJWT)
- **API Base**: `http://localhost:8000/api/v1`
- **Docs**: `http://localhost:8000/docs` (Swagger UI)

## Testing Target

### Local Development (Default)
1. Ensure Docker Compose services are running (`docker compose up -d`)
2. Backend API at `http://localhost:8000`
3. Database seeded by prestart script

### CI Environment
1. Ensure PostgreSQL is running
2. Run migrations: `cd backend && alembic upgrade head`
3. Start server: `cd backend && fastapi dev app/main.py &`
4. Wait for `http://localhost:8000/api/v1/utils/health-check/` to respond

**CRITICAL:** Never fall back to a remote environment when testing a PR branch.

## Authentication

### Get Admin Token
```bash
curl -s -X POST http://localhost:8000/api/v1/login/access-token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=${FIRST_SUPERUSER}&password=${FIRST_SUPERUSER_PASSWORD}"
```
Response: `{"access_token": "<token>", "token_type": "bearer"}`

### Get Regular User Token
First create the user (see Flow 2), then:
```bash
curl -s -X POST http://localhost:8000/api/v1/login/access-token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=qa+user_${RUN_ID}@example.com&password=QaTestPass123!"
```

### Authenticated Request Pattern
```bash
curl -s -X GET http://localhost:8000/api/v1/users/me \
  -H "Authorization: Bearer ${TOKEN}"
```

## Available Test Flows

### Flow 1: Authentication API
**Relevant when:** Changes to `backend/app/api/routes/login.py`, `backend/app/core/security.py`, `backend/app/api/deps.py`.

**Steps:**
1. `POST /api/v1/login/access-token` with valid admin credentials → 200, returns token
2. `POST /api/v1/login/access-token` with invalid password → 400
3. `POST /api/v1/login/access-token` with non-existent email → 400
4. `POST /api/v1/login/test-token` with valid Bearer token → 200, returns user info
5. `POST /api/v1/login/test-token` without token → 401
6. `POST /api/v1/login/test-token` with expired/invalid token → 401

### Flow 2: User Signup API
**Relevant when:** Changes to `backend/app/api/routes/users.py` (signup endpoint), user models.

**Steps:**
1. `POST /api/v1/users/signup` with valid data → 200, returns user object
   ```json
   {"email": "qa+user_{RUN_ID}@example.com", "password": "QaTestPass123!", "full_name": "QA Test User"}
   ```
2. `POST /api/v1/users/signup` with duplicate email → 400
3. `POST /api/v1/users/signup` with invalid email format → 422
4. Verify the created user can login via `/api/v1/login/access-token`

### Flow 3: Password Recovery API
**Relevant when:** Changes to password recovery/reset endpoints, email sending logic.

**Steps:**
1. `POST /api/v1/password-recovery/{email}` with registered email → 200
2. Check Mailcatcher for recovery email: `GET http://localhost:1080/messages`
3. Extract reset token from email body
4. `POST /api/v1/reset-password/` with token + new password → 200
5. Verify login with new password works
6. `POST /api/v1/password-recovery/nonexistent@example.com` → 404

### Flow 4: Users API (Current User)
**Relevant when:** Changes to user profile endpoints, PATCH/DELETE user logic.

**Steps (regular_user persona):**
1. `GET /api/v1/users/me` → 200, returns current user info
2. `PATCH /api/v1/users/me` with `{"full_name": "Updated Name"}` → 200
3. `GET /api/v1/users/me` → verify name updated
4. `PATCH /api/v1/users/me/password` with current + new password → 200
5. Verify login with new password

**Negative tests:**
1. `PATCH /api/v1/users/me/password` with wrong current password → 400
2. `GET /api/v1/users/me` without auth → 401

### Flow 5: Items CRUD API
**Relevant when:** Changes to `backend/app/api/routes/items.py`, item models, CRUD operations.

**Steps (regular_user persona):**
1. `POST /api/v1/items/` with `{"title": "Test Item", "description": "Test Desc"}` → 200
2. `GET /api/v1/items/` → 200, list includes the new item
3. `GET /api/v1/items/{id}` → 200, returns item details
4. `PUT /api/v1/items/{id}` with updated title → 200
5. `GET /api/v1/items/{id}` → verify update applied
6. `DELETE /api/v1/items/{id}` → 200
7. `GET /api/v1/items/{id}` → 404

**Negative tests:**
1. `POST /api/v1/items/` without auth → 401
2. `DELETE /api/v1/items/{id}` for another user's item (as regular user) → 403
3. `POST /api/v1/items/` with missing required fields → 422

### Flow 6: Admin User Management API
**Relevant when:** Changes to admin user management endpoints, user list, user CRUD by admin.

**Steps (admin persona):**
1. `GET /api/v1/users/` → 200, returns paginated user list
2. `POST /api/v1/users/` with new user data → 200
3. `GET /api/v1/users/{id}` → 200, returns user details
4. `PATCH /api/v1/users/{id}` with updates → 200
5. `DELETE /api/v1/users/{id}` → 200
6. `GET /api/v1/users/{id}` → 404

**Negative tests (regular_user persona):**
1. `GET /api/v1/users/` without admin → 403
2. `POST /api/v1/users/` without admin → 403
3. `DELETE /api/v1/users/{other_id}` without admin → 403

### Flow 7: Health Check
**Relevant when:** Changes to utility endpoints, app startup, database connectivity.

**Steps:**
1. `GET /api/v1/utils/health-check/` → 200
2. Verify response indicates healthy status

## Persona Test Matrix

| Flow | Admin | Regular User |
|------|-------|--------------|
| Authentication | Primary | Secondary |
| User Signup | - | Primary (creates account) |
| Password Recovery | - | Primary |
| Users (me) | Secondary | Primary |
| Items CRUD | Secondary (sees all) | Primary (own items only) |
| Admin User Mgmt | Primary | Negative test (denied) |
| Health Check | Either | Either |

## Known Failure Modes

1. **Form-encoded login.** The login endpoint expects `application/x-www-form-urlencoded` with field name `username` (not `email`). Using JSON or wrong field names will return 422.

2. **Prestart not run.** If the database hasn't been migrated and seeded (prestart script), all endpoints may fail. Ensure `docker compose up` completes the prestart service or run `alembic upgrade head` manually.

3. **CORS in local dev.** Direct browser-based API calls from a different origin may be blocked. When using curl, this is not an issue. For agent-browser API tests, use the frontend proxy.

4. **Superuser email case sensitivity.** The app may treat emails as case-insensitive. Use the exact email from `FIRST_SUPERUSER` env var.

5. **Pagination defaults.** `GET /api/v1/users/` and `GET /api/v1/items/` use pagination. Default limit may be 100. Use `?skip=0&limit=100` if needed.
