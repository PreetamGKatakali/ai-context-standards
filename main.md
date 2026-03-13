# 🧭 Project Context Router — main.md

> This is the ONLY file you load first. Read this, understand the map, then pull the relevant sub-file based on the task.
> Do NOT load all files at once. Pick only what the task needs.

---

## 📌 Project Overview

**Project Name:** TaskFlow API  
**Type:** REST API Backend  
**Stack:** Node.js (Express) + PostgreSQL + Redis + Docker  
**Stage:** Production  
**Last Updated:** 2026-03-13

---

## 🗺️ Context File Map

| File | What's Inside | When to Use |
|------|--------------|-------------|
| `arch.md` | System design, tech stack, service boundaries, data flow diagrams | Writing new services, understanding how components connect, adding integrations |
| `db.md` | Table schemas, relationships, indexes, migration rules, query patterns | Writing migrations, queries, seeders, anything touching the database |
| `structure.md` | Folder layout, naming conventions, file templates, error handling patterns | Creating new files, naming functions/variables, adding new modules |
| `ops.md` | Env vars, Docker setup, CI/CD rules, logging, monitoring, deployment | Writing Dockerfiles, env configs, GitHub Actions, anything going to production |

---

## ⚡ Quick Task → File Routing Guide

**"Write a migration for a new table"** → load `db.md`  
**"Add a new API endpoint"** → load `arch.md` + `structure.md`  
**"Fix a database query"** → load `db.md`  
**"Set up a new service/module"** → load `structure.md`  
**"Add an environment variable"** → load `ops.md`  
**"Write a Docker config"** → load `ops.md`  
**"Understand how auth works"** → load `arch.md`  
**"Create a new controller"** → load `structure.md`  
**"Write a complex JOIN query"** → load `db.md`  
**"Add logging to a service"** → load `ops.md` + `structure.md`

---

## 🚫 Global Rules (Always Active — No File Needed)

- Never use `var` — always `const` or `let`
- Never use `console.log` in production code — use the logger utility
- Never hardcode secrets, URLs, or credentials anywhere
- All async functions must use `try/catch` or a wrapper
- Every new endpoint needs input validation (Zod schema)
- Never return raw database errors to the client
- All timestamps must be UTC

---

## 👥 Team Context

- **Backend:** Node.js / Express
- **DB Admin:** Runs migrations manually on prod — always write reversible migrations
- **DevOps:** Uses GitHub Actions + AWS ECS
- **Code Review:** PRs require passing tests + lint before merge