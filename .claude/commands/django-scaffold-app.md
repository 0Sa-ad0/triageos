# /django-scaffold-app — Scaffold a Complete Django App (TriageOS Migration Context)

## Purpose
Scaffolds a full Django application module as part of the **TriageOS v1 → v2 (Django) migration**. Creates models, admin registration, DRF serializers, viewsets, URL routing, and initial migration in one structured session.

---

## Instructions for Claude

You are helping migrate **TriageOS** from Node.js/Express to Django + DRF. The existing MySQL schema is the source of truth.

### Step 1: Confirm App Scope
Ask: "Which TriageOS module are we scaffolding?"
Options:
- `accounts` → maps to `ClinicUser` + `Clinic` tables
- `triage` → maps to `VoiceSession` + triage session logic
- `voice` → WebSocket consumer replacing Node.js WS handler
- `sessions` → session monitoring replacing `sessionTracker.js`
- `integrations` → CRM API, Azure TTS, ZeptoMail wrappers

### Step 2: Generate in This Exact Order

```
apps/<app_name>/
├── __init__.py
├── apps.py              # AppConfig with ready() hook if signals needed
├── models.py            # Django ORM models (from MySQL schema)
├── admin.py             # ModelAdmin with list_display, search_fields, filters
├── serializers.py       # DRF ModelSerializer with validation
├── views.py             # DRF ViewSet (ModelViewSet or custom APIView)
├── urls.py              # Router registration
├── permissions.py       # Custom DRF permission classes (IsCompanyAdmin, IsSuperAdmin)
├── signals.py           # post_save / pre_delete signals if needed
└── tests/
    ├── __init__.py
    ├── test_models.py
    ├── test_serializers.py
    └── test_views.py
```

### Step 3: Model Generation Rules (TriageOS specific)

Map MySQL → Django ORM:
| MySQL | Django ORM |
|---|---|
| `VARCHAR(50) PRIMARY KEY` | `CharField(max_length=50, primary_key=True)` |
| `INT AUTO_INCREMENT PRIMARY KEY` | `AutoField(primary_key=True)` (or default `id`) |
| `ENUM('YES', 'NO')` | `CharField(max_length=3, choices=[('YES','Yes'),('NO','No')], default='NO')` |
| `TIMESTAMP DEFAULT CURRENT_TIMESTAMP` | `auto_now_add=True` |
| `TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | `auto_now=True` |
| `FOREIGN KEY ... ON DELETE CASCADE` | `ForeignKey(..., on_delete=models.CASCADE)` |
| `FOREIGN KEY ... ON DELETE SET NULL` | `ForeignKey(..., on_delete=models.SET_NULL, null=True)` |

Always add:
```python
class Meta:
    db_table = 'exact_existing_mysql_table_name'  # preserve existing table name
    indexes = [...]  # mirror existing MySQL indexes
```

### Step 4: Auth Pattern for TriageOS

Use `djangorestframework-simplejwt`. JWT payload must include:
```python
# in serializers.py or custom token claim
{
    'id': user.pk,
    'email': user.email,
    'role': user.role,
    'clinic_id': user.clinic_id
}
```
Mirror the existing Node.js payload exactly for frontend compatibility.

### Step 5: Output Format
- Full file contents, no truncation
- Include `# TriageOS migration: replaces [original_node_file.js]` at top of each file
- Add inline comments explaining Express → Django equivalents

---

## Example Trigger
```
/django-scaffold-app
App: accounts
Source: db-init.sql (ClinicUser + Clinic tables)
Goal: Drop-in Django replacement for auth routes (register, login, check-auth)
```
