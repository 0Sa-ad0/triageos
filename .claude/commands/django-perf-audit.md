# /django-perf-audit — Performance Audit: N+1 Queries + ORM Optimization

## Purpose
Detect and fix N+1 query problems, missing `select_related`/`prefetch_related`, unindexed filters, and slow querysets in the TriageOS Django codebase. Critical given **100k+ ClinicUser records** and high-volume session data in production.

---

## Instructions for Claude

### Step 1: Identify the Target
Ask: "Which view or queryset are we auditing?"

Then read:
1. The ViewSet `get_queryset()` method
2. The serializer (nested serializers are N+1 traps)
3. Any `for` loops over querysets in views or serializers

---

## Step 2: N+1 Detection Checklist

### Red Flags in Code (N+1 patterns):
```python
# ❌ N+1 — hits DB for every user's company name
sessions = ChatSession.objects.all()
for s in sessions:
    print(s.user.email)       # DB hit per session
    print(s.user.company.name) # DB hit per session per user

# ✅ Fix
sessions = ChatSession.objects.select_related('user__company').all()
```

```python
# ❌ Nested serializer without prefetch
class ChatSessionSerializer(serializers.ModelSerializer):
    user = ClinicUserSerializer()  # N+1 if not prefetched

# ✅ Fix in ViewSet
class ChatSessionViewSet(viewsets.ModelViewSet):
    queryset = ChatSession.objects.select_related('user__company').all()
```

```python
# ❌ ManyToMany without prefetch_related
class ClinicUser(models.Model):
    tags = models.ManyToManyField(Tag)

users = ClinicUser.objects.all()
for u in users:
    print(u.tags.all())  # N+1

# ✅ Fix
users = ClinicUser.objects.prefetch_related('tags').all()
```

---

## Step 3: Django Debug Toolbar / django-silk Setup (dev only)

```python
# config/settings/development.py
INSTALLED_APPS += ['debug_toolbar', 'silk']
MIDDLEWARE += ['debug_toolbar.middleware.DebugToolbarMiddleware', 'silk.middleware.SilkyMiddleware']
INTERNAL_IPS = ['127.0.0.1']
```

For programmatic query counting in tests:
```python
# In pytest tests
from django.test.utils import override_settings
from django.db import connection, reset_queries

@override_settings(DEBUG=True)
def test_list_sessions_no_n_plus_one(auth_client):
    ChatSessionFactory.create_batch(20)
    reset_queries()

    response = auth_client.get('/api/sessions/')

    query_count = len(connection.queries)
    # Should be ~2-3 queries (sessions + users + companies), not 21+
    assert query_count <= 5, f"N+1 detected: {query_count} queries for 20 sessions"
```

---

## Step 4: TriageOS-Specific Audit Points

### VoiceSession (high-volume table):
```python
# ❌ Unoptimized — SuperAdmin loads all 100k+ sessions
class VoiceSessionViewSet(viewsets.ModelViewSet):
    queryset = VoiceSession.objects.all()

# ✅ Optimized
class VoiceSessionViewSet(viewsets.ModelViewSet):
    queryset = (
        VoiceSession.objects
        .select_related('user', 'user__clinic')
        .only(                          # Only fetch needed columns
            'id', 'thread_id', 'created_at', 'message_count',
            'referral_flag', 'emergency_flag',
            'user__email', 'user__clinic__name'
        )
        .order_by('-created_at')        # Use indexed column
    )
    pagination_class = StandardResultsSetPagination  # NEVER load all records
```

### ClinicUser with Clinic FK:
```python
# Mirror MySQL index: idx_email_clinic
class ClinicUser(models.Model):
    class Meta:
        indexes = [
            models.Index(fields=['email', 'clinic'], name='idx_email_clinic'),
        ]

# Query using index
ClinicUser.objects.filter(email=email, clinic=clinic_id)  # ✅ uses index
ClinicUser.objects.filter(email__icontains=email)          # ❌ full table scan
```

---

## Step 5: Audit Report Format

Output this after analysis:

```markdown
## Performance Audit Report — [ViewSet/Model Name]

### Query Count (before)
- Endpoint: GET /api/sessions/
- Queries per request: [N] (measured via connection.queries)
- Estimated DB time: [X ms]

### Issues Found
1. [CRITICAL] N+1 on `user.company` in ChatSessionSerializer
   - Impact: 20 sessions = 41 queries instead of 3
   - Fix: `select_related('user__company')`

2. [WARNING] Missing pagination on SuperAdmin list view
   - Impact: 100k+ records loaded into memory
   - Fix: Add `PageNumberPagination`

3. [INFO] `body_parts` stored as TEXT — parsed every request
   - Impact: Minor CPU overhead
   - Fix: Migrate to `JSONField`

### Optimized Queryset
\```python
[full optimized queryset]
\```

### Query Count (after)
- Queries per request: [N] → 3
- Performance gain: [X]%
```

---

## Example Trigger
```
/django-perf-audit
Target: VoiceSessionViewSet GET list endpoint
Context: SuperAdmin can see all sessions (100k+ rows in VoiceSession)
Measure: query count + response time
```
