# /django-auth-jwt — JWT Auth Setup for TriageOS Django Migration

## Purpose
Migrate TriageOS's Node.js JWT auth (`middleware/auth.js` + `jsonwebtoken`) to Django using **djangorestframework-simplejwt**. The output **must be frontend-compatible** — React frontend expects the exact same JWT payload shape.

---

## Instructions for Claude

### Constraint: Frontend Compatibility
The React frontend currently reads JWT claims as:
```javascript
// From existing Node.js login route
{ id, email, role, clinic_id }
```
Django JWT output MUST contain these exact claim names. Do not rename.

---

## Step 1: Custom User Model (replaces `ClinicUser` table auth)

```python
# apps/accounts/models.py
# TriageOS migration: replaces bcrypt + manual ClinicUser table queries in login route

from django.contrib.auth.models import AbstractBaseUser, PermissionsMixin, BaseUserManager
from django.db import models


class ClinicUserManager(BaseUserManager):
    def create_user(self, email, password=None, **extra_fields):
        if not email:
            raise ValueError('Email required')
        email = self.normalize_email(email)
        user = self.model(email=email, **extra_fields)
        user.set_password(password)  # bcrypt handled by Django
        user.save(using=self._db)
        return user

    def create_superuser(self, email, password, **extra_fields):
        extra_fields.setdefault('role', 'SuperAdmin')
        extra_fields.setdefault('is_staff', True)
        extra_fields.setdefault('is_superuser', True)
        return self.create_user(email, password, **extra_fields)


class ClinicUser(AbstractBaseUser, PermissionsMixin):
    """
    Custom user model — mirrors TriageOS MySQL ClinicUser table exactly.
    db_table = 'ClinicUser' — preserves existing data, no migration needed.
    """

    class Role(models.TextChoices):
        SUPER_ADMIN = 'SuperAdmin', 'Super Admin'
        ADMIN = 'Admin', 'Admin'
        USER = 'User', 'User'

    class VerifiedStatus(models.TextChoices):
        YES = 'YES', 'Verified'
        NO = 'NO', 'Unverified'

    # Mirror MySQL ClinicUser table columns exactly
    clinic = models.ForeignKey(
        'Clinic', on_delete=models.CASCADE,
        null=True, blank=True, db_column='Clinic_ID'
    )
    email = models.EmailField(unique=True, db_column='Email')
    supervisor_email = models.EmailField(null=True, blank=True, db_column='Supervisor_Email')
    first_name = models.CharField(max_length=100, db_column='First_Name')
    last_name = models.CharField(max_length=100, db_column='Last_Name')
    dob = models.DateField(db_column='DOB')
    is_verified = models.CharField(
        max_length=3, choices=VerifiedStatus.choices,
        default=VerifiedStatus.NO, db_column='Is_Verified'
    )
    role = models.CharField(
        max_length=50, choices=Role.choices,
        default=Role.ADMIN, db_column='Role'
    )
    verification_token = models.CharField(max_length=255, null=True, blank=True)
    reset_token = models.CharField(max_length=255, null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True, db_column='Created_At')
    updated_at = models.DateTimeField(auto_now=True, db_column='Updated_At')

    # Django auth fields
    is_active = models.BooleanField(default=True)
    is_staff = models.BooleanField(default=False)

    USERNAME_FIELD = 'email'
    REQUIRED_FIELDS = ['first_name', 'last_name', 'dob']

    objects = ClinicUserManager()

    class Meta:
        db_table = 'ClinicUser'  # CRITICAL: preserves existing MySQL table
        verbose_name = 'TriageOS User'

    def __str__(self):
        return f"{self.email} ({self.role})"
```

---

## Step 2: Custom JWT Claims (match Node.js payload)

```python
# apps/accounts/authentication.py
# Mirrors Node.js jwt.sign({ id, email, role, clinic_id }, JWT_SECRET)

from rest_framework_simplejwt.serializers import TokenObtainPairSerializer
from rest_framework_simplejwt.views import TokenObtainPairView


class TriageOSTokenObtainPairSerializer(TokenObtainPairSerializer):
    @classmethod
    def get_token(cls, user):
        token = super().get_token(user)

        # MUST match Node.js JWT payload for React frontend compatibility
        token['id'] = user.pk
        token['email'] = user.email
        token['role'] = user.role
        token['clinic_id'] = str(user.clinic_id) if user.clinic_id else None

        return token

    def validate(self, attrs):
        data = super().validate(attrs)
        # Check email verification (mirrors Node.js login route check)
        if self.user.is_verified != 'YES':
            from rest_framework.exceptions import AuthenticationFailed
            raise AuthenticationFailed('Email not verified. Please check your inbox.')
        return data


class TriageOSTokenObtainPairView(TokenObtainPairView):
    serializer_class = TriageOSTokenObtainPairSerializer
```

---

## Step 3: Permission Classes (replaces verifyToken middleware)

```python
# apps/accounts/permissions.py
# Mirrors auth.js verifyToken + role checks

from rest_framework.permissions import BasePermission


class IsVerifiedUser(BasePermission):
    """Equivalent to verifyToken middleware in Node.js"""
    def has_permission(self, request, view):
        return bool(
            request.user and
            request.user.is_authenticated and
            request.user.is_verified == 'YES'
        )


class IsClinicAdmin(BasePermission):
    """Role: ClinicAdmin or SuperAdmin"""
    def has_permission(self, request, view):
        return bool(
            request.user and
            request.user.is_authenticated and
            request.user.role in ['ClinicAdmin', 'SuperAdmin']
        )


class IsSuperAdmin(BasePermission):
    """Role: SuperAdmin only"""
    def has_permission(self, request, view):
        return bool(
            request.user and
            request.user.is_authenticated and
            request.user.role == 'SuperAdmin'
        )


class IsClinicScoped(BasePermission):
    """Users can only access resources from their own clinic"""
    def has_object_permission(self, request, view, obj):
        if request.user.role == 'SuperAdmin':
            return True
        return obj.clinic_id == request.user.clinic_id
```

---

## Step 4: URL Config

```python
# config/urls.py
from rest_framework_simplejwt.views import TokenRefreshView
from apps.accounts.authentication import TriageOSTokenObtainPairView

urlpatterns = [
    path('api/auth/token/', TriageOSTokenObtainPairView.as_view(), name='token_obtain'),
    path('api/auth/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),
]
```

---

## Step 5: Settings Block

```python
# config/settings.py
from datetime import timedelta

AUTH_USER_MODEL = 'accounts.ClinicUser'  # MUST be set before first migrate

SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(hours=1),    # matches Node.js maxAge: 3600000
    'REFRESH_TOKEN_LIFETIME': timedelta(days=7),
    'ROTATE_REFRESH_TOKENS': True,
    'BLACKLIST_AFTER_ROTATION': True,
    'AUTH_HEADER_TYPES': ('Bearer',),               # matches Node.js header check
    'AUTH_COOKIE': 'token',                         # httpOnly cookie name (matches Node.js)
    'AUTH_COOKIE_HTTP_ONLY': True,
    'AUTH_COOKIE_SECURE': True,
    'AUTH_COOKIE_SAMESITE': 'None',
}
```

---

## Example Trigger
```
/django-auth-jwt
Goal: Replace login route + auth.js middleware + JWT logic
Frontend compat: must preserve { id, email, role, clinic_id } claims
Cookie: httpOnly 'token' cookie (same as Node.js)
```
