# /django-celery-task — Async Task (Celery + Redis) for TriageOS

## Purpose
Generates production-grade Celery async tasks to replace **BullMQ** (Node.js) in the TriageOS Django migration. Every task includes retry logic, dead-letter handling, progress tracking, and logging.

---

## Instructions for Claude

### TriageOS BullMQ → Celery Mapping

| BullMQ (Node.js) | Celery (Django) |
|---|---|
| `new Queue('email', { redis })` | `CELERY_BROKER_URL = 'redis://localhost:6379/0'` |
| `queue.add('send-email', data)` | `send_email_task.delay(**data)` |
| `worker.process(job, done)` | `@shared_task` function |
| `job.opts.attempts` | `max_retries=3` |
| `job.opts.backoff` | `retry_backoff=True` |
| BullMQ Dashboard | Flower (`celery flower`) |

---

## Task Generation Template

### Step 1: Base Config (`config/celery.py`)
```python
# config/celery.py
# TriageOS migration: replaces BullMQ worker setup in Node.js backend
import os
from celery import Celery
from celery.utils.log import get_task_logger

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'config.settings')

app = Celery('triageos')
app.config_from_object('django.conf:settings', namespace='CELERY')
app.autodiscover_tasks()

# Task routing (mirrors BullMQ queue names)
app.conf.task_routes = {
    'tasks.email.*': {'queue': 'email'},
    'tasks.analytics.*': {'queue': 'analytics'},
    'tasks.crm.*': {'queue': 'crm'},
    'tasks.voice.*': {'queue': 'voice'},
}
```

### Step 2: Task Template (generate for specific use case)

```python
# tasks/<module>/task_name.py
# TriageOS migration: replaces BullMQ job in [original_worker_file.js]

from celery import shared_task
from celery.utils.log import get_task_logger
from celery.exceptions import MaxRetriesExceededError
import time

logger = get_task_logger(__name__)


@shared_task(
    bind=True,
    max_retries=3,
    default_retry_delay=60,          # 60s base delay
    retry_backoff=True,               # exponential: 60s, 120s, 240s
    retry_backoff_max=600,            # cap at 10 min
    retry_jitter=True,                # add randomness to avoid thundering herd
    acks_late=True,                   # only ack after completion (safe retry)
    reject_on_worker_lost=True,       # requeue if worker dies mid-task
    time_limit=300,                   # hard kill after 5 min
    soft_time_limit=240,              # SoftTimeLimitExceeded raised at 4 min
    queue='[queue_name]',
    name='tasks.[module].[task_name]',
)
def example_task(self, user_id: int, payload: dict) -> dict:
    """
    [Task description]

    TriageOS context: [what this replaces in the Node.js backend]
    Triggered by: [what causes this task to be queued]
    """
    task_id = self.request.id
    logger.info(f"[{task_id}] Starting [task_name] for user_id={user_id}")

    try:
        # ─── Main logic ───────────────────────────────────────────
        result = do_the_work(user_id, payload)
        # ──────────────────────────────────────────────────────────

        logger.info(f"[{task_id}] Completed successfully: {result}")
        return {'status': 'success', 'result': result}

    except SoftTimeLimitExceeded:
        logger.warning(f"[{task_id}] Soft time limit hit — cleaning up")
        # cleanup code here
        raise

    except (ConnectionError, TimeoutError) as exc:
        # Transient errors — retry
        logger.warning(f"[{task_id}] Transient error, retry {self.request.retries}/{self.max_retries}: {exc}")
        raise self.retry(exc=exc)

    except MaxRetriesExceededError:
        logger.error(f"[{task_id}] Max retries exceeded for user_id={user_id}")
        # Dead-letter: log to DB, alert ops
        _send_to_dead_letter(task_id, user_id, payload)
        raise

    except Exception as exc:
        logger.exception(f"[{task_id}] Unexpected error: {exc}")
        raise  # Don't retry unknown errors
```

### Step 3: TriageOS Specific Tasks to Generate

**Email Task** (replaces ZeptoMail/Nodemailer workers):
```python
# Input: { to, subject, template_name, context }
# Replaces: backend email worker patterns
# Queue: 'email'
```

**CRM Task** (replaces crmService.js async calls):
```python
# Input: { user_data, session_data, body_parts, referral_type }
# Replaces: crmService.js createRecord() + updateRecord()
# Queue: 'crm'
# Special: OAuth token refresh handled via Django cache
```

**Session Analytics Task** (replaces sessionTracker.js VoiceSession writes):
```python
# Input: { thread_id, message_count, referral_flag, body_parts }
# Replaces: sessionTracker.js DB write logic
# Queue: 'analytics'
```

**PDF Report Task** (replaces jsPDF generation):
```python
# Input: { session_id, user_id }
# Replaces: route-level PDF generation
# Queue: 'reports' | uses: WeasyPrint or ReportLab
```

---

### Step 4: Settings Block
```python
# config/settings.py
CELERY_BROKER_URL = env('REDIS_URL', default='redis://localhost:6379/0')
CELERY_RESULT_BACKEND = env('REDIS_URL', default='redis://localhost:6379/0')
CELERY_ACCEPT_CONTENT = ['json']
CELERY_TASK_SERIALIZER = 'json'
CELERY_RESULT_SERIALIZER = 'json'
CELERY_TIMEZONE = 'Asia/Dhaka'
CELERY_BEAT_SCHEDULE = {
    'cleanup-expired-sessions': {
        'task': 'tasks.analytics.cleanup_expired_sessions',
        'schedule': 3600.0,  # every hour
    },
}
```

---

## Example Trigger
```
/django-celery-task
Task: Send email verification (replace nodemailer verifyEmail.js flow)
Queue: email
Priority: high
Retry: yes, 3 attempts with backoff
```
