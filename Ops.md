# ⚙️ ops.md — Production Guardrails & DevOps

## Environment Variables

### Required — App will refuse to start without these (validated via Zod in config/env.js)

```bash
# Server
NODE_ENV=production          # 'development' | 'staging' | 'production'
PORT=3000
APP_URL=https://api.taskflow.com

# Database
DB_HOST=
DB_PORT=5432
DB_NAME=taskflow_prod
DB_USER=
DB_PASSWORD=
DB_POOL_MIN=2
DB_POOL_MAX=10
DB_READ_HOST=               # Read replica — use for heavy queries

# Redis
REDIS_HOST=
REDIS_PORT=6379
REDIS_PASSWORD=

# Auth
JWT_SECRET=                 # Min 64 chars, randomly generated
JWT_EXPIRES_IN=15m
REFRESH_TOKEN_EXPIRES_IN=7d

# AWS S3 (avatars)
AWS_REGION=ap-south-1
AWS_S3_BUCKET=taskflow-uploads
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=

# SendGrid (emails)
SENDGRID_API_KEY=
EMAIL_FROM=noreply@taskflow.com

# Sentry (error tracking)
SENTRY_DSN=

# Rate Limiting
RATE_LIMIT_WINDOW_MS=60000  # 1 minute
RATE_LIMIT_MAX=100          # requests per window per IP
```

### Naming Rules
- Use `SCREAMING_SNAKE_CASE` always
- Group by service (DB_, REDIS_, AWS_, JWT_)
- Never abbreviate ambiguously — `DB_HOST` not `DBH`
- Boolean vars: `ENABLE_SWAGGER=true`, not `SWAGGER=1`

---

## Docker Setup

### Dockerfile
```dockerfile
FROM node:20-alpine AS base
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM base AS production
COPY src/ ./src/
COPY server.js ./
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
EXPOSE 3000
CMD ["node", "server.js"]
```

### docker-compose.yml (local dev)
```yaml
version: '3.9'

services:
  api:
    build: .
    ports:
      - "3000:3000"
    env_file: .env
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: taskflow_dev
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

---

## CI/CD — GitHub Actions

### Triggers
- `push` to `main` → deploy to **production**
- `push` to `staging` → deploy to **staging**
- `pull_request` to `main` or `staging` → run tests only

### Pipeline Steps (in order)
```
1. Lint (ESLint)
2. Unit Tests (Jest)
3. Integration Tests (Supertest)
4. Build Docker image
5. Push to ECR
6. Run DB migrations (knex migrate:latest)
7. Deploy to ECS (rolling update)
8. Health check — wait for /health to return 200
9. Notify Slack on success/failure
```

### Rules
- **Never skip migrations** — always run before deploy
- **Never deploy if tests fail** — no exceptions
- **Rollback trigger:** if health check fails after 3 retries → auto rollback to previous task definition
- **Secrets:** all env vars stored in AWS Secrets Manager, injected at runtime — never in `.env` files on server

---

## Logging Standards

### Log Levels
```
ERROR  → Unexpected failures, unhandled exceptions, DB connection failures
WARN   → Rate limits hit, deprecated usage, retried operations
INFO   → Request lifecycle, task created/updated, user login/logout
DEBUG  → Query details, cache hits/misses (dev/staging only)
```

### Required Fields on Every Log
```javascript
{
  level: 'info',
  message: 'Task created',
  timestamp: '2026-03-13T10:00:00.000Z',  // UTC always
  requestId: 'uuid-here',                  // attach to every request via middleware
  userId: 'uuid-here',                     // when available
  service: 'task-service'                  // which module logged this
}
```

### What to NEVER Log
- Passwords or password hashes
- JWT tokens or refresh tokens
- Full credit card or payment info
- Personally identifiable info (PII) beyond userId

---

## Monitoring & Alerts

| What | Tool | Alert Threshold |
|------|------|----------------|
| Error tracking | Sentry | Any new error type → immediate Slack alert |
| Uptime | AWS CloudWatch | Downtime > 1 min → PagerDuty |
| DB connections | CloudWatch | Pool > 80% → warning alert |
| Memory | CloudWatch | > 85% → warning |
| Response time | CloudWatch | p95 > 2s → warning |
| Failed logins | Custom | > 10 fails/min same IP → auto-block + alert |

---

## Health Check Endpoint

```javascript
// GET /health — no auth required
// Returns 200 if healthy, 503 if not

app.get('/health', async (req, res) => {
  const checks = {
    db: await checkDB(),      // knex.raw('SELECT 1')
    redis: await checkRedis() // redis.ping()
  };

  const isHealthy = Object.values(checks).every(Boolean);

  return res.status(isHealthy ? 200 : 503).json({
    status: isHealthy ? 'healthy' : 'degraded',
    checks,
    timestamp: new Date().toISOString()
  });
});
```

---

## Security Rules

- All responses include security headers (via `helmet.js`)
- CORS: only allow origins in `ALLOWED_ORIGINS` env var
- Rate limiting: 100 req/min per IP globally, 10 req/min on auth endpoints
- All file uploads: validate MIME type + file size before S3
- SQL injection: Knex parameterized queries only — never string concatenation
- Dependencies: run `npm audit` in CI pipeline — fail on high severity