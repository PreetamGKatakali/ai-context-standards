# 🗄️ db.md — Database Schema & Rules

## Connection

```
Host:     DB_HOST (env)
Port:     5432
Database: DB_NAME (env)
User:     DB_USER (env)
Password: DB_PASSWORD (env)
Pool:     min 2, max 10 connections
```

---

## Tables

### users
```sql
CREATE TABLE users (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email         VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  full_name     VARCHAR(100) NOT NULL,
  avatar_url    TEXT,
  role          VARCHAR(20) NOT NULL DEFAULT 'member', -- 'admin' | 'member'
  is_verified   BOOLEAN NOT NULL DEFAULT false,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at    TIMESTAMPTZ -- soft delete
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_deleted_at ON users(deleted_at) WHERE deleted_at IS NULL;
```

### projects
```sql
CREATE TABLE projects (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name        VARCHAR(100) NOT NULL,
  description TEXT,
  owner_id    UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  status      VARCHAR(20) NOT NULL DEFAULT 'active', -- 'active' | 'archived'
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at  TIMESTAMPTZ
);

-- Indexes
CREATE INDEX idx_projects_owner_id ON projects(owner_id);
CREATE INDEX idx_projects_status ON projects(status);
```

### project_members
```sql
CREATE TABLE project_members (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  user_id    UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  role       VARCHAR(20) NOT NULL DEFAULT 'viewer', -- 'owner' | 'editor' | 'viewer'
  joined_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE(project_id, user_id)
);

-- Indexes
CREATE INDEX idx_project_members_project ON project_members(project_id);
CREATE INDEX idx_project_members_user ON project_members(user_id);
```

### tasks
```sql
CREATE TABLE tasks (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id   UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  title        VARCHAR(255) NOT NULL,
  description  TEXT,
  status       VARCHAR(20) NOT NULL DEFAULT 'todo', -- 'todo' | 'in_progress' | 'review' | 'done'
  priority     VARCHAR(20) NOT NULL DEFAULT 'medium', -- 'low' | 'medium' | 'high' | 'urgent'
  assigned_to  UUID REFERENCES users(id) ON DELETE SET NULL,
  created_by   UUID NOT NULL REFERENCES users(id),
  due_date     TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  position     INTEGER NOT NULL DEFAULT 0, -- for ordering within status column
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at   TIMESTAMPTZ
);

-- Indexes
CREATE INDEX idx_tasks_project_id ON tasks(project_id);
CREATE INDEX idx_tasks_assigned_to ON tasks(assigned_to);
CREATE INDEX idx_tasks_status ON tasks(status);
CREATE INDEX idx_tasks_due_date ON tasks(due_date) WHERE due_date IS NOT NULL;
CREATE INDEX idx_tasks_deleted_at ON tasks(deleted_at) WHERE deleted_at IS NULL;
```

### task_comments
```sql
CREATE TABLE task_comments (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  task_id    UUID NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,
  user_id    UUID NOT NULL REFERENCES users(id),
  content    TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ
);

CREATE INDEX idx_task_comments_task_id ON task_comments(task_id);
```

---

## Relationships

```
users ──< projects (owner_id)
users ──< project_members >── projects
users ──< tasks (assigned_to, created_by)
projects ──< tasks
tasks ──< task_comments
users ──< task_comments
```

---

## Migration Rules

1. **Always write both `up` and `down` migrations** — prod team runs rollbacks manually
2. **Never drop a column directly** — first add `deprecated_` prefix, keep for 1 sprint, then drop
3. **Never rename a column** — add new column, migrate data, drop old one in a later migration
4. **All migrations must be idempotent** — use `IF NOT EXISTS`, `IF EXISTS`
5. **Never modify existing migration files** — create a new one
6. **Migration file naming:** `YYYYMMDDHHMMSS_description_of_change.js`

### Migration File Template (Knex)

```javascript
// 20260313120000_add_priority_to_tasks.js
exports.up = async (knex) => {
  await knex.schema.alterTable('tasks', (table) => {
    table.string('priority', 20).notNullable().defaultTo('medium').after('status');
  });
};

exports.down = async (knex) => {
  await knex.schema.alterTable('tasks', (table) => {
    table.dropColumn('priority');
  });
};
```

---

## Query Patterns

### Always filter soft-deleted records
```javascript
// ✅ Correct
knex('tasks').whereNull('deleted_at')

// ❌ Wrong — returns deleted records
knex('tasks')
```

### Soft delete (never hard delete)
```javascript
// ✅ Correct
knex('tasks')
  .where({ id: taskId })
  .update({ deleted_at: knex.fn.now() })

// ❌ Never do this
knex('tasks').where({ id: taskId }).delete()
```

### Pagination pattern
```javascript
const { page = 1, limit = 20 } = query;
const offset = (page - 1) * limit;

const [tasks, [{ count }]] = await Promise.all([
  knex('tasks').whereNull('deleted_at').limit(limit).offset(offset),
  knex('tasks').whereNull('deleted_at').count('id as count')
]);
```

### Tasks with assignee info (standard JOIN)
```javascript
knex('tasks as t')
  .leftJoin('users as u', 'u.id', 't.assigned_to')
  .whereNull('t.deleted_at')
  .where('t.project_id', projectId)
  .select(
    't.*',
    'u.full_name as assignee_name',
    'u.avatar_url as assignee_avatar'
  )
```

---

## Enum Values (Source of Truth)

```javascript
// Task status — strict flow, no skipping
TASK_STATUS = ['todo', 'in_progress', 'review', 'done']

// Task priority
TASK_PRIORITY = ['low', 'medium', 'high', 'urgent']

// User role (global)
USER_ROLE = ['admin', 'member']

// Project member role
PROJECT_ROLE = ['owner', 'editor', 'viewer']

// Project status
PROJECT_STATUS = ['active', 'archived']
```

---

## Performance Rules

- Always use `SELECT specific_columns` — never `SELECT *` in production queries
- Paginate everything — max 100 records per query
- Use indexes for all WHERE, JOIN, ORDER BY columns (already defined above)
- Use `knex.transaction()` when doing multiple related writes
- Heavy reports / analytics → use a read replica (DB_READ_HOST env var)