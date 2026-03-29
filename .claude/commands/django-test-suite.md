# /django-test-suite — pytest + factory_boy Test Suite for TriageOS

## Purpose
Generate a complete test suite for any TriageOS Django module using **pytest-django**, **factory_boy**, and **DRF's APIClient**. Zero tolerance for untested code — this replaces the lack of test coverage in the Node.js backend.

---

## Instructions for Claude

### Stack
```
pytest-django       # Test runner (not Django's built-in unittest)
factory_boy         # Model factories (replaces test fixtures)
faker               # Realistic fake data
pytest-cov          # Coverage reporting
freezegun           # Time freezing for token expiry tests
responses           # Mock external HTTP (Zoho, ZeptoMail, OpenAI)
```

---

## Factory Definitions

```python
# tests/factories.py
import factory
from factory.django import DjangoModelFactory
from faker import Faker

fake = Faker()


class ClinicFactory(DjangoModelFactory):
    class Meta:
        model = 'accounts.Clinic'

    clinic_id = factory.LazyFunction(lambda: fake.uuid4()[:10].upper())
    name = factory.LazyAttribute(lambda _: fake.company())
    email = factory.LazyAttribute(lambda _: fake.company_email())
    phone_number = factory.LazyAttribute(lambda _: fake.phone_number()[:20])
    is_active = 'YES'


class ClinicUserFactory(DjangoModelFactory):
    class Meta:
        model = 'accounts.ClinicUser'

    clinic = factory.SubFactory(ClinicFactory)
    email = factory.LazyAttribute(lambda _: fake.email())
    first_name = factory.LazyAttribute(lambda _: fake.first_name())
    last_name = factory.LazyAttribute(lambda _: fake.last_name())
    dob = factory.LazyAttribute(lambda _: fake.date_of_birth(minimum_age=18, maximum_age=65))
    role = 'ClinicAdmin'
    is_verified = 'YES'
    password = factory.PostGenerationMethodCall('set_password', 'TestPass123!')


class SuperAdminFactory(ClinicUserFactory):
    role = 'SuperAdmin'


class VoiceSessionFactory(DjangoModelFactory):
    class Meta:
        model = 'triage.VoiceSession'

    user = factory.SubFactory(ClinicUserFactory)
    thread_id = factory.LazyFunction(lambda: fake.uuid4())
    message_count = factory.LazyAttribute(lambda _: fake.random_int(min=1, max=50))
    referral_flag = 'NO'
    emergency_flag = 'NO'
```

---

## Test Templates by Layer

### Model Tests (`test_models.py`)
```python
# tests/accounts/test_models.py
import pytest
from tests.factories import ClinicUserFactory, CompanyFactory


@pytest.mark.django_db
class TestClinicUser:
    def test_user_str_representation(self):
        user = ClinicUserFactory(email='test@triageos.io', role='ClinicAdmin')
        assert str(user) == 'test@triageos.io (ClinicAdmin)'

    def test_password_hashed_not_plaintext(self):
        user = ClinicUserFactory()
        assert user.password != 'TestPass123!'
        assert user.check_password('TestPass123!')

    def test_clinic_cascade_delete(self):
        clinic = ClinicFactory()
        user = ClinicUserFactory(clinic=clinic)
        clinic.delete()
        from apps.accounts.models import ClinicUser
        assert not ClinicUser.objects.filter(pk=user.pk).exists()

    def test_unverified_user_cannot_login(self, api_client):
        user = ClinicUserFactory(is_verified='NO')
        response = api_client.post('/api/auth/token/', {
            'email': user.email,
            'password': 'TestPass123!'
        })
        assert response.status_code == 401
        assert 'not verified' in response.data['detail'].lower()
```

### Serializer Tests (`test_serializers.py`)
```python
# tests/accounts/test_serializers.py
import pytest
from apps.accounts.serializers import ClinicUserSerializer
from tests.factories import ClinicUserFactory


@pytest.mark.django_db
class TestClinicUserSerializer:
    def test_serializer_excludes_password_hash(self):
        user = ClinicUserFactory()
        data = ClinicUserSerializer(user).data
        assert 'password' not in data
        assert 'password_hash' not in data

    def test_clinic_scoped_queryset(self):
        user = ClinicUserFactory()
        # User should only see their clinic's data
        assert data['clinic_id'] == str(user.clinic_id)
```

### API View Tests (`test_views.py`)
```python
# tests/accounts/test_views.py
import pytest
from rest_framework.test import APIClient
from rest_framework_simplejwt.tokens import RefreshToken
from tests.factories import ClinicUserFactory, SuperAdminFactory, ChatSessionFactory


@pytest.fixture
def api_client():
    return APIClient()


@pytest.fixture
def auth_client(api_client):
    """Authenticated regular clinic user client"""
    user = ClinicUserFactory()
    token = RefreshToken.for_user(user)
    api_client.credentials(HTTP_AUTHORIZATION=f'Bearer {token.access_token}')
    api_client.user = user
    return api_client


@pytest.fixture
def superadmin_client(api_client):
    """Authenticated SuperAdmin client"""
    admin = SuperAdminFactory()
    token = RefreshToken.for_user(admin)
    api_client.credentials(HTTP_AUTHORIZATION=f'Bearer {token.access_token}')
    api_client.user = admin
    return api_client


@pytest.mark.django_db
class TestAuthEndpoints:
    def test_login_returns_jwt_with_correct_claims(self, api_client):
        """JWT must contain { id, email, role, clinic_id } — React frontend depends on this"""
        user = ClinicUserFactory()
        response = api_client.post('/api/auth/token/', {
            'email': user.email, 'password': 'TestPass123!'
        })
        assert response.status_code == 200
        import jwt
        payload = jwt.decode(response.data['access'], options={'verify_signature': False})
        assert 'id' in payload
        assert 'email' in payload
        assert 'role' in payload
        assert 'clinic_id' in payload

    def test_unauthenticated_access_denied(self, api_client):
        response = api_client.get('/api/sessions/')
        assert response.status_code == 401

    def test_clinic_user_cannot_see_other_clinic_sessions(self, auth_client):
        other_session = VoiceSessionFactory()  # different clinic
        response = auth_client.get(f'/api/voice-sessions/{other_session.pk}/')
        assert response.status_code in [403, 404]

    def test_superadmin_sees_all_sessions(self, superadmin_client):
        VoiceSessionFactory.create_batch(5)
        response = superadmin_client.get('/api/voice-sessions/')
        assert response.status_code == 200
        assert response.data['count'] == 5
```

### Celery Task Tests (`test_tasks.py`)
```python
# tests/tasks/test_email_task.py
import pytest
from unittest.mock import patch


@pytest.mark.django_db
class TestEmailTask:
    @patch('tasks.email.send_email_task.send_mail')
    def test_email_sent_on_registration(self, mock_send):
        from tasks.email.send_email_task import send_verification_email
        send_verification_email(
            to='user@test.com',
            token='abc123',
            name='Test User'
        )
        mock_send.assert_called_once()

    def test_task_retries_on_smtp_failure(self):
        # Use Celery ALWAYS_EAGER=True in test settings
        pass
```

---

## Coverage Config (`pytest.ini` / `pyproject.toml`)

```ini
[pytest]
DJANGO_SETTINGS_MODULE = config.settings.test
python_files = tests/**/test_*.py
python_classes = Test*
python_functions = test_*
addopts = --cov=apps --cov-report=html --cov-report=term-missing --cov-fail-under=80
```

---

## Run Commands
```bash
pytest                          # Full suite
pytest apps/accounts/tests/     # Single app
pytest -k "test_login"          # Single test by name
pytest --cov=apps --cov-report=html   # With HTML coverage report
pytest -x                       # Stop on first failure
pytest --reuse-db               # Reuse DB between runs (faster)
```

---

## Example Trigger
```
/django-test-suite
App: accounts
Coverage target: 85%
Include: model tests, serializer tests, API auth tests, JWT clinic_id claim verification
```
