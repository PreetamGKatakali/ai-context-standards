# 🏗️ arch.md — System Architecture

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Runtime | Node.js | 20.x LTS |
| Framework | Express.js | 4.x |
| Database | PostgreSQL | 15.x |
| Cache | Redis | 7.x |
| Auth | JWT + Refresh Tokens | — |
| Validation | Zod | 3.x |
| ORM | Knex.js (query builder) | 3.x |
| Testing | Jest + Supertest | — |
| Container | Docker + Docker Compose | — |
| Queue | BullMQ (Redis-backed) | — |

---

## System Overview

```
Client (Web/Mobile)
        │
        ▼
  [API Gateway / Nginx]
        │
        ▼
  [Express App — Port 3000]
   ├── Auth Middleware (JWT verify)
   ├── Rate Limiter (Redis)
   ├── Request Validator (Zod)
   └── Route Handlers
           │
    ┌──────┴──────┐
    ▼             ▼
[PostgreSQL]   [Redis]
 (primary DB)  (cache + sessions + queues)
```

---

## Service Boundaries

### Auth Service
- Handles: register, login, logout, refresh token, password reset
- Issues: JWT access token (15min) + refresh token (7 days)
- Refresh tokens stored in Redis with user ID as key
- Password hashing: bcrypt with 12 salt rounds

### User Service
- Handles: profile CRUD, avatar upload, account settings
- Never returns password hash in any response
- Avatar stored in S3 — only URL stored in DB

### Task Service
- Handles: task CRUD, assignment, status updates, due dates
- Tasks belong to a Project, assigned to a User
- Status flow: `todo` → `in_progress` → `review` → `done` (no skipping)
- Deleted tasks are soft-deleted (`deleted_at` timestamp), never hard deleted

### Notification Service
- Runs as a BullMQ worker (separate process)
- Triggered by task events (assigned, due soon, completed)
- Sends via email (SendGrid) and in-app (WebSocket)
- Never blocks the main API response — always async/queued

---

## Data Flow — Creating a Task

```
1. POST /api/tasks
2. Auth Middleware → verify JWT → attach req.user
3. Zod Validator → validate body shape
4. TaskController → call TaskService.create()
5. TaskService → insert into DB (Knex)
6. TaskService → push event to BullMQ queue
7. TaskController → return 201 + created task
8. BullMQ Worker → send notification async
```

---

## API Structure

```
Base URL: /api/v1

Auth:
  POST   /auth/register
  POST   /auth/login
  POST   /auth/logout
  POST   /auth/refresh
  POST   /auth/forgot-password
  POST   /auth/reset-password

Users:
  GET    /users/me
  PATCH  /users/me
  DELETE /users/me

Projects:
  GET    /projects
  POST   /projects
  GET    /projects/:id
  PATCH  /projects/:id
  DELETE /projects/:id

Tasks:
  GET    /projects/:projectId/tasks
  POST   /projects/:projectId/tasks
  GET    /projects/:projectId/tasks/:id
  PATCH  /projects/:projectId/tasks/:id
  DELETE /projects/:projectId/tasks/:id
```

---

## Auth Flow

```
Login → returns { accessToken, refreshToken }
All requests → Authorization: Bearer <accessToken>
Access token expires → call POST /auth/refresh with refreshToken
Refresh token expires → force re-login
Logout → delete refresh token from Redis
```

---

## Error Response Format (Always follow this)

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable message here",
    "details": {}
  }
}
```

## Success Response Format

```json
{
  "success": true,
  "data": {},
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 100
  }
}
```

---

## Caching Strategy (Redis)

| What | Key Pattern | TTL |
|------|------------|-----|
| User profile | `user:{userId}:profile` | 5 min |
| Project list | `user:{userId}:projects` | 2 min |
| Rate limit | `ratelimit:{ip}` | 1 min |
| Refresh token | `refresh:{userId}` | 7 days |
| Session blacklist | `blacklist:{token}` | Until token expiry |

**Rule:** Always invalidate cache on write operations for that resource.