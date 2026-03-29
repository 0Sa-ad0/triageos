# TriageOS — Claude Code Workflow Library

> AI-native Django development config. Built for a Node.js → Django + DRF migration of a real-time clinical triage API. Every command here reflects how I actually work — not templates, not demos.

---

## Stack

| Model | Role |
|---|---|
| **Claude Opus 4.6** (via Antigravity) | Architecture, Django/DRF system design, deep reasoning |
| **Claude Sonnet 4.6** (via Antigravity) | Implementation, debugging, code review — 150+ prompts/day |
| **Gemini 3.1 Pro** (Google Ultra) | Long-context codebase navigation, multi-file analysis |

---

## `.claude/` — What's Inside

```
.claude/
├── CLAUDE.md          ← Project brain: architecture, migration phases, AI tiers, debug playbook
├── settings.json      ← Claude Code permissions config
└── commands/          ← 10 custom slash commands
```

---

## Commands

| Command | What it does |
|---|---|
| `/django-scaffold-app` | Full Django app generation (models, views, URLs, admin, tests) |
| `/django-model-full` | Vertical slice: Model → Serializer → ViewSet → URL in one shot |
| `/django-migration-safe` | Migration analysis + rollback SQL before any `migrate` |
| `/django-auth-jwt` | Frontend-compatible JWT auth via `djangorestframework-simplejwt` |
| `/django-celery-task` | Async task with retry logic, dead-letter handling, progress tracking |
| `/django-test-suite` | pytest + factory_boy test suite (model, serializer, API, auth) |
| `/django-perf-audit` | N+1 detection, missing `select_related`, unindexed filter audit |
| `/triage-voice-debug` | WebSocket + OpenAI Realtime API session debugging playbook |
| `/triage-api-review` | Structured API route review: security, performance, migration readiness |
| `/git-commit-structured` | Conventional commit message + CHANGELOG entry generator |

---

## Context

**TriageOS v1** — Node.js + Express + BullMQ + MySQL (live, production)

**TriageOS v2** — Django + DRF + Celery + PostgreSQL (in progress)

Migration driven entirely through Claude Code sessions using the commands above.
Key challenges this `.claude/` library was built to solve:

- **Migration safety** — 100k+ live records, zero tolerance for data loss
- **Custom user model** — `AbstractBaseUser` replacing legacy MySQL table, `db_table` preserved
- **JWT compatibility** — React frontend expects exact claim shape `{ id, email, role, clinic_id }` from legacy Node.js; Django JWT output must match
- **BullMQ → Celery** — queue routing, retry logic, dead-letter handling
- **N+1 queries** — high-volume session data with SuperAdmin list views across 100k+ rows

---

## Philosophy

I don't use Claude Code as an autocomplete tool. Each session is a structured co-engineering conversation — I provide architectural context, constraints, and review every output before it touches production. The commands in this repo encode that process as reusable, high-context prompt templates.

150+ sessions/day. Zero manual boilerplate.
