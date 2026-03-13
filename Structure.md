# 🧬 structure.md — Folder Structure & Conventions

## Folder Layout

```
taskflow-api/
├── src/
│   ├── config/
│   │   ├── database.js        # Knex config + connection
│   │   ├── redis.js           # Redis client setup
│   │   └── env.js             # Validated env vars (Zod)
│   │
│   ├── modules/               # Feature-based modules
│   │   ├── auth/
│   │   │   ├── auth.routes.js
│   │   │   ├── auth.controller.js
│   │   │   ├── auth.service.js
│   │   │   ├── auth.schema.js    # Zod validation schemas
│   │   │   └── auth.test.js
│   │   ├── users/
│   │   │   ├── users.routes.js
│   │   │   ├── users.controller.js
│   │   │   ├── users.service.js
│   │   │   ├── users.schema.js
│   │   │   └── users.test.js
│   │   ├── projects/
│   │   └── tasks/
│   │
│   ├── middleware/
│   │   ├── auth.middleware.js    # JWT verification
│   │   ├── validate.middleware.js # Zod schema validator
│   │   ├── rateLimit.middleware.js
│   │   └── errorHandler.middleware.js
│   │
│   ├── utils/
│   │   ├── logger.js            # Winston logger — use this, never console.log
│   │   ├── response.js          # success() and error() response helpers
│   │   ├── pagination.js        # Pagination helper
│   │   └── asyncHandler.js      # Wraps async route handlers
│   │
│   ├── workers/
│   │   └── notification.worker.js  # BullMQ worker
│   │
│   ├── db/
│   │   ├── migrations/
│   │   └── seeds/
│   │
│   └── app.js                  # Express app setup (no listen here)
│
├── server.js                   # Entry point — only starts server
├── .env.example
├── docker-compose.yml
├── Dockerfile
└── package.json
```

---

## Naming Conventions

### Files
```
modules/[feature]/[feature].routes.js
modules/[feature]/[feature].controller.js
modules/[feature]/[feature].service.js
modules/[feature]/[feature].schema.js
modules/[feature]/[feature].test.js
```

### Functions
```javascript
// Controllers: verb + noun
getTaskById()
createTask()
updateTask()
deleteTask()

// Services: verb + noun (same pattern, different layer)
findTaskById()
createTask()
updateTaskStatus()
softDeleteTask()

// Middleware: descriptive + "Middleware" suffix
authMiddleware()
validateMiddleware(schema)

// Helpers/Utils: clear verb
formatPagination()
buildSuccessResponse()
buildErrorResponse()
```

### Variables
```javascript
// camelCase always
const userId = req.user.id;
const projectList = await ProjectService.findAll();

// Constants: SCREAMING_SNAKE_CASE
const MAX_FILE_SIZE = 5 * 1024 * 1024;
const JWT_SECRET = process.env.JWT_SECRET;

// Booleans: is/has/can prefix
const isVerified = user.is_verified;
const hasPermission = checkPermission(user, project);
```

---

## Module Template

### Controller (modules/tasks/tasks.controller.js)
```javascript
const asyncHandler = require('../../utils/asyncHandler');
const { success, error } = require('../../utils/response');
const TaskService = require('./tasks.service');
const logger = require('../../utils/logger');

const getTaskById = asyncHandler(async (req, res) => {
  const { id } = req.params;
  const { id: userId } = req.user;

  const task = await TaskService.findById(id, userId);

  if (!task) {
    return res.status(404).json(error('TASK_NOT_FOUND', 'Task not found'));
  }

  return res.status(200).json(success(task));
});

module.exports = { getTaskById };
```

### Service (modules/tasks/tasks.service.js)
```javascript
const db = require('../../config/database');
const logger = require('../../utils/logger');

const findById = async (taskId, requestingUserId) => {
  const task = await db('tasks as t')
    .leftJoin('users as u', 'u.id', 't.assigned_to')
    .whereNull('t.deleted_at')
    .where('t.id', taskId)
    .select('t.*', 'u.full_name as assignee_name')
    .first();

  return task || null;
};

module.exports = { findById };
```

### Zod Schema (modules/tasks/tasks.schema.js)
```javascript
const { z } = require('zod');

const createTaskSchema = z.object({
  body: z.object({
    title: z.string().min(1).max(255),
    description: z.string().optional(),
    priority: z.enum(['low', 'medium', 'high', 'urgent']).default('medium'),
    assigned_to: z.string().uuid().optional(),
    due_date: z.string().datetime().optional(),
  })
});

const updateTaskSchema = z.object({
  params: z.object({ id: z.string().uuid() }),
  body: z.object({
    title: z.string().min(1).max(255).optional(),
    status: z.enum(['todo', 'in_progress', 'review', 'done']).optional(),
    priority: z.enum(['low', 'medium', 'high', 'urgent']).optional(),
  })
});

module.exports = { createTaskSchema, updateTaskSchema };
```

### Route (modules/tasks/tasks.routes.js)
```javascript
const router = require('express').Router({ mergeParams: true });
const { authMiddleware } = require('../../middleware/auth.middleware');
const { validate } = require('../../middleware/validate.middleware');
const { createTaskSchema, updateTaskSchema } = require('./tasks.schema');
const { getTaskById, createTask, updateTask, deleteTask } = require('./tasks.controller');

router.use(authMiddleware); // All task routes require auth

router.get('/:id', getTaskById);
router.post('/', validate(createTaskSchema), createTask);
router.patch('/:id', validate(updateTaskSchema), updateTask);
router.delete('/:id', deleteTask);

module.exports = router;
```

---

## Error Handling Pattern

```javascript
// utils/asyncHandler.js — wraps every async controller
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

// middleware/errorHandler.middleware.js — catches everything
const errorHandler = (err, req, res, next) => {
  logger.error({ err, requestId: req.id }); // always log with requestId

  // Known operational errors
  if (err.isOperational) {
    return res.status(err.statusCode).json(
      error(err.code, err.message)
    );
  }

  // Unknown errors — never leak details
  return res.status(500).json(
    error('INTERNAL_ERROR', 'Something went wrong')
  );
};
```

---

## Response Helpers (utils/response.js)

```javascript
const success = (data, meta = null) => ({
  success: true,
  data,
  ...(meta && { meta })
});

const error = (code, message, details = null) => ({
  success: false,
  error: {
    code,
    message,
    ...(details && { details })
  }
});

module.exports = { success, error };
```

---

## Logging Rules

```javascript
// ✅ Always use logger, never console.log
const logger = require('../../utils/logger');

logger.info('Task created', { taskId, userId });
logger.warn('Rate limit approaching', { ip, count });
logger.error('DB query failed', { err, query });

// ❌ Never do this in any file
console.log('task created');
console.error(err);
```

**Always include context object** — never just a string. Minimum: `{ userId }` or `{ requestId }`.