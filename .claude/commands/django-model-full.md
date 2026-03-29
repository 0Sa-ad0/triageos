# /django-model-full — Generate a Complete Django Model Chain

## Purpose
Takes a plain-English description or a MySQL `CREATE TABLE` statement and generates the full vertical slice for the **TriageOS Django migration**:
**Model → Serializer → ViewSet → URL → Admin → Migration plan**

---

## Instructions for Claude

### Input Format (provide one of these):

**Option A — From MySQL:**
```sql
CREATE TABLE Admin_Log (
    Thread_ID VARCHAR(255) NOT NULL UNIQUE,
    Doctor_Referral ENUM('YES', 'NO') DEFAULT 'NO',
    ...
)
```

**Option B — From description:**
```
I need a VoiceSession model that tracks a user's triage conversation with the AI,
including thread ID, message count, body parts mentioned, and whether
a clinical referral was triggered.
```

---

## Generation Checklist

### 1. `models.py`
```python
class VoiceSession(models.Model):
    """
    TriageOS migration: replaces VoiceSession table (db-init.sql)
    Node.js equivalent: sessionTracker.js VoiceSession writes
    """
    # Explicit db_table to avoid migration conflicts with existing MySQL data
    class Meta:
        db_table = 'VoiceSession'
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['thread_id'], name='idx_thread_id'),
            models.Index(fields=['referral_flag'], name='idx_referral_flag'),
            models.Index(fields=['created_at'], name='idx_created_at'),
        ]
```

Rules:
- Always explicit `db_table` (preserves existing MySQL table names)
- Use `TextChoices` for ENUM fields:
  ```python
  class ReferralStatus(models.TextChoices):
      YES = 'YES', 'Yes'
      NO = 'NO', 'No'
  ```
- Use `JSONField` for `Body_Parts TEXT` (store as JSON list in Django)
- Always `blank=True, null=True` for nullable fields

### 2. `serializers.py`
```python
class VoiceSessionSerializer(serializers.ModelSerializer):
    # Validate referral_flag + emergency_flag consistency
    def validate(self, data):
        if data.get('emergency_flag') == 'YES':
            data['referral_flag'] = 'YES'  # Mirror clinicalAnalysis.js logic
        return data
```

- Always include `read_only_fields = ['created_at', 'updated_at']`
- Add `SerializerMethodField` for computed properties
- Nested serializers for FK relations (e.g., user details)

### 3. `views.py` — ViewSet Pattern
```python
class VoiceSessionViewSet(viewsets.ModelViewSet):
    queryset = VoiceSession.objects.select_related('user').all()
    serializer_class = VoiceSessionSerializer
    permission_classes = [IsAuthenticated, IsClinicScoped]
    filter_backends = [DjangoFilterBackend, OrderingFilter, SearchFilter]
    filterset_fields = ['referral_flag', 'emergency_flag']
    search_fields = ['thread_id', 'user__email']
    ordering_fields = ['created_at', 'message_count']

    def get_queryset(self):
        # Clinic-scoped: users only see their clinic's sessions
        user = self.request.user
        if user.role == 'SuperAdmin':
            return super().get_queryset()
        return super().get_queryset().filter(user__clinic_id=user.clinic_id)
```

### 4. `urls.py`
```python
router = DefaultRouter()
router.register(r'voice-sessions', VoiceSessionViewSet, basename='voice-session')
urlpatterns = router.urls
```

### 5. `admin.py`
```python
@admin.register(VoiceSession)
class VoiceSessionAdmin(admin.ModelAdmin):
    list_display = ['thread_id', 'user', 'referral_flag', 'message_count', 'created_at']
    list_filter = ['referral_flag', 'emergency_flag', 'created_at']
    search_fields = ['thread_id', 'user__email']
    readonly_fields = ['created_at', 'finished_at']
    date_hierarchy = 'created_at'
```

### 6. Migration Safety Check
After generating the model, always output:
```
⚠️  Migration risk assessment:
- Table: [table_name] — [EXISTS / NEW]
- Data loss risk: [NONE / LOW / HIGH]
- Recommended: python manage.py migrate --fake-initial (if table exists)
- Rollback SQL: ALTER TABLE / DROP COLUMN ...
```

---

## Example Trigger
```
/django-model-full
Source: db-init.sql VoiceSession table
Target app: triage
Include: full test suite
```
