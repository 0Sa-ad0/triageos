# /git-commit-structured — Conventional Commits + CHANGELOG Entry

## Purpose
Generate a well-structured git commit message and CHANGELOG entry for any change in the TriageOS codebase. Enforces Conventional Commits spec for clean git history — essential for demonstrating professional AI-native workflow.

---

## How to Use
After finishing work on a feature/fix, run:
```
/git-commit-structured
Changes: [paste git diff summary or describe what changed]
```

---

## Conventional Commits Format

```
<type>(<scope>): <short summary>

[optional body — explain WHY, not WHAT]

[optional footer — breaking changes, issue refs]
```

### Types
| Type | Use For |
|---|---|
| `feat` | New feature or capability |
| `fix` | Bug fix |
| `refactor` | Code restructure, no behavior change |
| `perf` | Performance improvement |
| `test` | Adding or updating tests |
| `chore` | Tooling, dependencies, config |
| `docs` | Documentation only |
| `ci` | CI/CD pipeline changes |
| `migrate` | TriageOS-specific: Django migration step |

### Scopes (TriageOS specific)
| Scope | Maps To |
|---|---|
| `auth` | login, register, JWT, verifyToken |
| `chat` | chatdashboard, GPT-4o function calling |
| `voice` | realtimeVoice, WebSocket, OpenAI Realtime |
| `sessions` | sessionTracker, Admin_Log, Socket.IO |
| `users` | user-import, registration, User table |
| `zoho` | zohoService, CRM integration |
| `azure` | Azure TTS, WebRTC, avatar |
| `email` | nodemailer, ZeptoMail, verification |
| `db` | migrations, schema changes, db-init.sql |
| `django` | Django migration work |
| `frontend` | React components, UI changes |
| `infra` | server.js, CORS, env, Docker |

---

## Generation Instructions for Claude

### Step 1: Read the diff or change description
Ask if not provided: "What files changed and what was the goal?"

### Step 2: Generate the commit message

**Single-focus change:**
```
feat(voice): add Server-VAD silence threshold tuning

Reduces false voice-activity triggers in noisy environments by
exposing SILENCE_THRESHOLD as env var. Default 0.3 tested at
sub-400ms latency on production TriageOS sessions.

Replaces: hardcoded threshold in realtimeVoice.js line 47
Tested: 200 live sessions, zero regression in transcription accuracy
```

**Bug fix:**
```
fix(auth): resolve JWT cookie not sent on cross-origin requests

Frontend (localhost:3000) → backend (localhost:5000) failed auth
due to missing sameSite: 'lax' in dev session config. Production
already used 'none' correctly.

Closes: #42
```

**Django migration:**
```
migrate(django/accounts): add ClinicUser model with db_table='User'

Phase 1 of Node.js → Django migration. ClinicUser mirrors existing
MySQL User table exactly via db_table meta. --fake-initial required
on existing databases to avoid re-creating the table.

Migration: accounts 0001_initial
Risk: ZERO — fake-initial on existing table, no data touched
Tested: staging DB with 1,200 existing rows
```

**Refactor:**
```
refactor(sessions): extract medicalAnalysis to shared utility

Moved keyword detection logic from chatdashboard.js to
utils/medicalAnalysis.js for reuse by realtimeVoice.js.
No behavior change — same keyword lists, same output shape.

Before: duplicated in 2 files (~180 lines each)
After: single source of truth (~95 lines)
```

### Step 3: Generate CHANGELOG entry

```markdown
## [Unreleased]

### Added
- feat(voice): Server-VAD silence threshold now configurable via `SILENCE_THRESHOLD` env var

### Fixed
- fix(auth): JWT cookie `sameSite` value corrected for cross-origin dev environments

### Migration
- migrate(django/accounts): ClinicUser model phase 1 — accounts app scaffold complete
```

---

## Multi-File Commit Grouping

If changes span multiple concerns, decide: **one commit or many?**

```
Rule: One commit = one logical change.

✅ One commit:
   feat(chat): add emergency_referral field to Admin_Log + API response
   (model + serializer + route all serve the same feature)

❌ Don't squash unrelated:
   fix(auth): token expiry + refactor(voice): cleanup zombie connections
   → These are two separate commits
```

---

## Example Trigger
```
/git-commit-structured
Changes: Added Django ChatSession model mapping to Admin_Log table,
         with migration using --fake-initial, and pytest test suite
Type: migrate
Scope: django/sessions
```

**Output:**
```
migrate(django/sessions): add ChatSession model mapping Admin_Log table

Replaces direct mysql2 Admin_Log writes in sessionTracker.js with
Django ORM ChatSession model. db_table='Admin_Log' preserves all
existing production data — no destructive migration needed.

Migration: sessions 0001_initial (--fake-initial on existing DBs)
Tests: 12 pytest cases covering model, serializer, API + company scoping
Risk: ZERO — existing 100k+ session rows fully preserved

Part of: TriageOS Node.js → Django migration, Phase 2
Previous: accounts 0001_initial (User + Company models)
Next: voice Django Channels consumer (Phase 3)
```
