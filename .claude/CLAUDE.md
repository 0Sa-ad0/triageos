# TriageOS — Claude Code Project Intelligence
> Open-source AI-powered clinical triage API platform  
> **Personal project by Touhidul Islam Saad** | github.com/saad/triageos  
> **AI Orchestration:** Claude Opus/Sonnet via Antigravity (architecture & deep reasoning) + Gemini 2.5 Pro (long-context codebase navigation)

---

## 🏗️ What This Project Is

**TriageOS** is an open-source backend platform that powers real-time AI-driven clinical triage. It enables multi-tenant healthcare organizations to deploy voice-enabled AI assistants that conduct preliminary symptom assessment, detect referral urgency, and maintain auditable session records.

**Core capabilities:**
- Real-time voice triage via WebSocket + OpenAI Realtime API (sub-500ms latency)
- GPT-4o Function Calling for symptom extraction → structured clinical reports
- Multi-tenant clinic/organization management with RBAC
- Session monitoring with clinical audit trails
- Bulk user import with 3-layer data validation pipeline

**Stack:** Node.js v1 (current, production) → **Django + DRF v2 (active migration)**

---

## 🗺️ Architecture at a Glance

```
┌─────────────────────────────────────────────────────────┐
│  React Frontend (SPA)                                    │
│  react-router-dom | Framer Motion | recharts             │
└─────────────┬───────────────────────┬───────────────────┘
              │ REST (axios)           │ WebSocket / Socket.IO
              ▼                        ▼
┌─────────────────────────────────────────────────────────┐
│  Node.js + Express Backend                               │
│  Port: 5000 | WebSocket path: /realtime-ws               │
│  Auth: JWT (httpOnly cookie) | express-session           │
├─────────────┬───────────────────────┬───────────────────┤
│  MySQL Pool │  Redis (BullMQ/cache) │  OpenAI SDK       │
│  (mysql2)   │  Async job queues     │  Realtime + GPT4o │
└─────────────┴───────────────────────┴───────────────────┘
              │
              ▼ External Integrations
   CRM API | Azure TTS / WebRTC | ZeptoMail SMTP
```

---

## 📁 Project Structure (Node.js v1)

```
triageos/
├── backend/
│   ├── server.js            # Express + WebSocket + Socket.IO bootstrap
│   ├── db.js                # mysql2 pool (auto-detects Mac=dev / Linux=prod)
│   ├── db-init.sql          # Schema: Clinic, ClinicUser, VoiceSession, AuditLog
│   ├── middleware/
│   │   └── auth.js          # JWT verifyToken — httpOnly cookie OR Bearer header
│   ├── routes/              # All mounted under /api/*
│   │   ├── auth/            # register, login, logout, check-auth
│   │   ├── triage/          # chatdashboard, realtimeVoice
│   │   ├── sessions/        # sessionTracker + Socket.IO monitor
│   │   ├── admin/           # clinic registration, user-import
│   │   └── notifications/   # email verification, password reset
│   ├── services/
│   │   └── crmService.js    # CRM OAuth2 + lead/record creation
│   └── utils/
│       └── clinicalAnalysis.js  # Referral detection + body-part extraction
└── frontend/
    ├── src/
    │   ├── App.js            # React Router + AnimatePresence layout
    │   ├── apiConfig.js      # Centralized axios base URL
    │   └── components/       # UI components
    └── public/
```

---

## 🗄️ Database Schema (MySQL — `triageos`)

| Table | Purpose | Key Fields |
|---|---|---|
| `Clinic` | Multi-tenant organization entity | `clinic_id` (PK, VARCHAR), `name`, `email`, `is_active` ENUM('YES','NO') |
| `ClinicUser` | Platform users scoped to a clinic | `user_id` (AI PK), `clinic_id` (FK), `role`, `is_verified`, `supervisor_email` |
| `STG_Import_User` | Staging table for bulk CSV/XLSX validation | Mirror of ClinicUser, used in 3-layer import pipeline |
| `VoiceSession` | Per-session AI triage audit trail | `thread_id` (UNIQUE), `referral_flag`, `emergency_flag`, `body_parts` TEXT, `message_count` |

**Key indexes:** `idx_email_clinic`, `idx_thread_id`, `idx_referral_flag`, `idx_last_activity`

---

## 🔐 Auth Architecture

- **Token:** JWT signed with `JWT_SECRET`, stored as **httpOnly cookie** (`token`)
- **Fallback:** `Authorization: Bearer <token>` header also accepted
- **Token payload:** `{ id, email, role, clinic_id }`
- **Roles:** `SuperAdmin` → `ClinicAdmin` → `User` (clinic-scoped)
- **Session:** `express-session` for WebSocket handshake continuity
- **Verification:** Email token flow via ZeptoMail SMTP

---

## 🎙️ Realtime Voice Architecture

```
Browser WebSocket → server.js (/realtime-ws)
    → handleRealtimeWebSocket()
        → OpenAI Realtime API (WebSocket bridge)
        → Server-VAD for voice activity detection
        → clinicalAnalysis.js for referral/body-part extraction
        → VoiceSession audit log write via sessionTracker
```

- **Latency target:** sub-500ms end-to-end
- **ICE/WebRTC:** Used for Azure TTS avatar relay with token-based handshake

---

## ⚙️ Environment Variables

### Backend `.env` / `.env.production`
```
# Database (dev uses DEV_ prefix, prod uses plain)
DEV_DB_HOST / DB_HOST
DEV_DB_PORT / DB_PORT
DEV_DB_USER / DB_USER
DEV_DB_PASSWORD / DB_PASSWORD
DEV_DB_NAME / DB_NAME

# App
PORT=5000
NODE_ENV=development|production
FRONTEND_URL=http://localhost:3000
SESSION_SECRET=
JWT_SECRET=

# OpenAI
OPENAI_API_KEY=

# CRM
CRM_CLIENT_ID=
CRM_CLIENT_SECRET=
CRM_REFRESH_TOKEN=

# Azure
AZURE_SPEECH_KEY=
AZURE_SPEECH_REGION=

# Email
ZEPTO_MAIL_API_KEY=
EMAIL_FROM=
```

---

## 🚀 Django Migration Initiative (v2)

> **Strategic Context:** TriageOS v1 runs on Node.js/Express. The v2 migration to **Django + DRF** unlocks: ORM-level data integrity, Django Admin, DRF serializer validation, Celery-based task orchestration, and pytest coverage.

### Why Django for TriageOS v2:
- **Django ORM** → replaces raw `mysql2` queries with type-safe models
- **Django Admin** → auto-generated admin panel for clinic management
- **DRF serializers** → schema-enforced validation replacing manual `req.body` checks
- **Celery + Redis** → replaces BullMQ with Python-native async tasks
- **pytest-django** → adds the test coverage v1 currently lacks
- **Django Channels** → WebSocket consumer replacing Express WS server

### Migration Phases:
| Phase | Scope | Status |
|---|---|---|
| 1 | Auth + ClinicUser + Clinic models | 🔲 Planned |
| 2 | Triage chat + session endpoints | 🔲 Planned |
| 3 | Voice WebSocket → Django Channels | 🔲 Planned |
| 4 | Admin dashboard + bulk import | 🔲 Planned |

### Django Project Target Structure:
```
triageos_django/
├── config/               # settings/, urls.py, wsgi.py, asgi.py
├── apps/
│   ├── accounts/         # ClinicUser, Clinic models + JWT auth
│   ├── triage/           # VoiceSession, TriageMessage models + DRF views
│   ├── voice/            # Django Channels WebSocket consumer
│   ├── sessions/         # AuditLog equivalent + monitoring
│   └── integrations/     # CRM, Azure TTS, ZeptoMail wrappers
├── tasks/                # Celery async tasks (replaces BullMQ)
└── tests/                # pytest-django test suites
```

---

## 🤖 AI Orchestration Workflow

### Prompt Architecture (150+ sessions/day)

**Tier 1 — Architecture (Claude Opus via Antigravity):**
- Django migration planning + system design
- Model design from MySQL schema
- Security architecture decisions

**Tier 2 — Implementation (Claude Sonnet via Antigravity):**
- Feature implementation with full context injection
- Debugging with stack traces
- DRF serializer/viewset generation
- Code review + refactoring

**Tier 3 — Long-context analysis (Gemini 2.5 Pro via Google Ultra):**
- Large-file navigation (voice route files are 60KB+)
- Cross-file dependency mapping
- Multi-file diff review

### Context Injection Template:
```
Project: TriageOS — AI clinical triage API (Node.js v1 → Django v2)
File: [filename + purpose]
Task: [specific engineering goal]
Constraints: [latency target / security requirement / backward compat]
Output format: [code only / explanation + code / review]
```

---

## ⚡ Common Commands

```bash
# Backend dev server
cd backend && npm run watch     # nodemon

# Frontend dev server
cd frontend && npm start        # CRA dev server on :3000

# Django v2 (in progress)
python manage.py runserver
python manage.py makemigrations
python manage.py migrate
pytest
```

---

## 🚫 NEVER DO (Critical Rules)

1. **Never write to `.env` files** — read only
2. **Never DROP database tables** — migrations only, always reversible
3. **Never bypass `verifyToken` middleware** on protected routes
4. **Never hardcode secrets** — always `process.env.*` or `settings.*`
5. **Never run raw DELETE without a WHERE clause**
6. **Never push directly to `main`** — feature branch → PR
7. **Never modify schema indexes** without checking existing query plans

---

## 🐛 Debugging Playbook

### WebSocket drops
1. Check CORS origin list in `server.js` verifyClient
2. Verify `SESSION_SECRET` is set (session middleware runs before WS)
3. Check OpenAI Realtime API key quota

### MySQL connection failure
1. `db.js` detects `darwin` platform → uses `DEV_DB_*` vars
2. Check if MySQL is running: `brew services list | grep mysql`
3. Pool limit is 10 — check for connection leaks

### JWT failures
1. Cookie not sent? Check `credentials: true` in CORS + `withCredentials` in axios
2. Token expired? Default `maxAge: 3600000` (1 hour)
3. Role missing? Verify JWT payload includes `role` on login

---

## 📋 Pre-Commit Checklist

- [ ] No `console.log` with tokens, passwords, or PII
- [ ] All async routes have try/catch
- [ ] New env vars documented in this CLAUDE.md
- [ ] DB queries use parameterized inputs (no string interpolation)
- [ ] CORS origin list updated if new domain added
