# /triage-api-review — Full API Route Code Review

## Purpose
Structured code review for any TriageOS API route or Django DRF view. Covers security, performance, error handling, data validation, and migration readiness.

---

## How to Use
Paste the route file and run:
```
/triage-api-review
File: backend/routes/[filename].js
```

---

## Review Dimensions

### 🔐 Security
- `verifyToken` middleware applied where needed?
- All SQL queries parameterized? (no string interpolation = no injection)
- User input validated before DB write?
- Sensitive fields excluded from responses? (`password_hash`, tokens)
- Role-checked before privileged ops? (SuperAdmin vs Admin vs User)
- Clinic-scoping enforced? (user can't see other clinic's data)
- Rate limiting on auth endpoints?

### ⚡ Performance
- List endpoints paginate? (100k+ User rows in prod)
- N+1 loops present? (DB calls inside `for` loops)
- Indexed columns used in WHERE? (check `db-init.sql`)
- Heavy ops offloaded to BullMQ?

### 🛡️ Error Handling
- All async ops in `try/catch`?
- Meaningful HTTP status codes? (not just `500` for everything)
- No stack traces in production responses?
- DB connection errors handled gracefully?

### ✅ Data Validation
- `express-validator` or manual validation on `req.body`?
- Required fields checked?
- Enum values validated? (`Role` must be `Admin/SuperAdmin/User`)
- Emails normalized? (lowercase + trimmed)

### 🔄 Django Migration Readiness
- Can this map cleanly to a DRF ViewSet?
- Raw SQL that needs ORM equivalents?
- Business logic in route? (should move to service layer)
- Magic strings that should be `TextChoices` enums?

---

## Output Format

```markdown
## Code Review: [filename]

### Findings

#### [CRITICAL] Security: Unparameterized SQL
- Line: N | Risk: SQL injection
- Fix: Use `db.execute('query WHERE col = ?', [value])`

#### [HIGH] Error Handling: Missing try/catch
- Line: N | Risk: Unhandled promise rejection crashes process
- Fix: Wrap all async DB calls in try/catch

#### [MEDIUM] Performance: No pagination
- Risk: Full table scan on 100k+ rows
- Fix: Add LIMIT/OFFSET params

#### [LOW] Code Quality: Magic strings
- Fix: `const ROLES = { ADMIN: 'Admin', SUPER_ADMIN: 'SuperAdmin' }`

#### [INFO] Migration Note
- DRF equivalent: [ViewSet name + permission classes]

### Metrics
- CRITICAL: X | HIGH: X | MEDIUM: X | LOW: X
- Migration Readiness: [1-10]/10
```

---

## TriageOS File-Specific Extra Checks

**Chat/triage route:**
- Is `thread_id` validated as belonging to requesting user?
- Is `analyzeTriageContent()` called after every AI response?
- Is `VoiceSession` written atomically with AI response?

**Voice WebSocket route:**
- WebSocket closed on error? (no zombie connections)
- OpenAI WS cleaned up on `ws.on('close')`?
- Session finalized in `VoiceSession` even if connection drops?

**user-import route:**
- File type validated by MIME type, not just extension?
- File size limited?
- Staging table cleaned up after import?
- Invalid rows reported with line numbers?

---

## Example Trigger
```
/triage-api-review
File: backend/routes/voiceDashboard.js
Focus: Security + Django migration readiness
```
