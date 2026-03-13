# 🧭 ai-context-files

> Stop prompting. Start guiding.

A modular context architecture for AI-driven development. Instead of dumping one massive file into your LLM, this repo gives your AI tools a **structured map** — so they pull only what they need, when they need it.

---

## 🤔 The Problem

Most developers use AI tools like Cursor, GitHub Copilot, or Claude by either:

1. **Dumping everything** into context — token waste, confused output, hallucinated tech stacks
2. **Giving nothing** — generic code that doesn't match your project conventions

Both approaches lead to the same result: you spend more time fixing AI output than building.

This is called **Context Collapse.**

---

## 💡 The Solution — Modular Context Architecture

Instead of one massive `.md` file, you maintain **small, focused context files** — each responsible for one layer of your project.

A `main.md` router sits on top. It's the only file your AI reads first. It describes what each sub-file contains and tells the AI exactly which file to load based on the task.

```
main.md          ← The Router   (always loaded first)
├── arch.md      ← The Blueprint
├── db.md        ← The Schema
├── structure.md ← The DNA
└── ops.md       ← The Guardrails
```

The AI self-selects context based on your query. You stop prompting and start **guiding**.

---

## 📁 File Breakdown

### 🧭 `main.md` — The Router
The index file. Describes every sub-file in 1-2 lines and maps tasks to the right file.

> **Always load this first. Never load all files at once.**

Contains:
- Project overview (name, stack, stage)
- Context file map with descriptions
- Quick task → file routing guide
- Global rules that apply everywhere (no `console.log`, no `var`, UTC timestamps, etc.)

---

### 🏗️ `arch.md` — The Blueprint
High-level system design. No syntax, just the source of truth.

Contains:
- Full tech stack with versions
- System architecture diagram (ASCII)
- Service boundaries and responsibilities
- API endpoint map
- Auth flow
- Data flow for key operations
- Caching strategy

**Load when:** adding new services, understanding component connections, writing integrations, designing new features.

---

### 🗄️ `db.md` — The Schema
Everything the AI needs to work with your database correctly.

Contains:
- Full table definitions with SQL
- Indexes and why they exist
- Table relationships diagram
- Migration rules (reversible, idempotent, naming)
- Standard query patterns (soft delete, pagination, JOINs)
- Enum values — the single source of truth
- Performance rules

**Load when:** writing migrations, queries, seeders, or anything that touches the database.

---

### 🧬 `structure.md` — The DNA
How code is organized and written in this project.

Contains:
- Full folder layout with purpose of each directory
- File naming conventions
- Function and variable naming rules
- Complete module templates (controller, service, schema, routes)
- Error handling pattern
- Response helper format
- Logging rules and what never to log

**Load when:** creating new files, naming anything, adding new modules, writing controllers or services.

---

### ⚙️ `ops.md` — The Guardrails
Production rules the AI must never break.

Contains:
- All environment variables with naming conventions
- Dockerfile and docker-compose setup
- CI/CD pipeline steps and triggers
- Logging standards and required fields
- Monitoring thresholds and alerting
- Health check endpoint
- Security rules

**Load when:** writing Dockerfiles, env configs, GitHub Actions, logging, anything going to production.

---

## 🚀 How to Use

### Option 1 — Cursor (Recommended)
1. Add `main.md` to Cursor's **Always include** context
2. For task-specific work, manually attach the relevant sub-file
3. Or just reference it in your prompt: *"Check structure.md and create a new tasks module"*

### Option 2 — Prompt directly
Paste `main.md` at the start of any conversation, then ask your question. The AI will know which sub-file to reference.

### Option 3 — Full context (for complex tasks)
Load all files when doing large refactors or cross-cutting changes.

---

## 🛠️ How to Customize for Your Project

1. **Fork or clone this repo**
2. Open `main.md` and update the project overview section
3. Update each sub-file to match your actual stack, tables, folder structure
4. The more specific you are, the better the AI output

**Tips:**
- Keep each file under 300 lines — if it grows beyond that, split it
- Update files as your project evolves — treat them as living documentation
- Add a `constraints.md` for anything that doesn't fit elsewhere (business rules, legal limits, third-party API quirks)

---

## 📐 File Structure Template

```
your-project/
├── .cursor/
│   └── context/
│       ├── main.md
│       ├── arch.md
│       ├── db.md
│       ├── structure.md
│       └── ops.md
└── src/
    └── ... your code
```

Or keep them at the root — wherever your AI tool picks them up easiest.

---

## 🧩 Extend It

As your project grows, add more sub-files and register them in `main.md`:

| File | What to put in it |
|------|------------------|
| `auth.md` | Auth rules, roles, permission matrix |
| `api.md` | Full API contract, request/response examples |
| `testing.md` | Testing conventions, what to test, what to mock |
| `integrations.md` | Third-party services, webhooks, SDK usage |
| `constraints.md` | Business rules, things AI must never do |

---

## 💬 Why This Works

This pattern is essentially **manual RAG** (Retrieval-Augmented Generation) — without any infrastructure.

- ✅ Clean context window — no irrelevant information
- ✅ Faster, more accurate outputs — AI has exactly what it needs
- ✅ Cost efficient — fewer tokens, better prompt cache hits
- ✅ Easy to maintain — update one file without touching the rest
- ✅ Scales with your project — add files as complexity grows
- ✅ Works with any AI tool — Cursor, Copilot, Claude, ChatGPT

---

## 🤝 Contributing

If you've built a pattern that works well for your stack, open a PR. Contributions for different stacks (Python/FastAPI, Go, Ruby on Rails, etc.) are very welcome.

---

## 📄 License

MIT — use it, adapt it, share it.

---

*Built by developers who got tired of fixing AI output. The AI should fit your project — not the other way around.*