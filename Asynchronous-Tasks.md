# Asynchronous Tasks

EvilFlowers Catalog uses **Celery** for asynchronous work — anything from PDF OCR to LCP encryption to nightly backups. Two execution surfaces sit on top of Celery:

- **Direct Celery tasks** registered via `@shared_task` and dispatched with `.delay()` / `signature(...).apply_async()`.
- **The events app** (`apps.events`), an abstraction that lets a single application-level event be routed to either Celery or Kafka via pluggable executors.

The broker for both surfaces defaults to the same Redis instance the cache uses (see [Settings — Redis & Celery](Settings-&-Enumerations.md#redis--celery)).

---

## Worker Topology

```mermaid
graph LR
    subgraph "EvilFlowers Catalog (Django)"
        Web[Web Process]
        Beat[Celery Beat]
        Worker[Default Celery Worker]
    end

    subgraph "Specialized Workers"
        OCR[evilflowers-ocr-worker]
        ENC[evilflowers-lcpencrypt-worker]
        DEX[evilflowers-data-worker]
    end

    Redis[(Redis Broker)]
    Kafka[(Kafka — optional)]

    Web -->|.delay / signature| Redis
    Beat -->|cron| Redis
    Redis --> Worker
    Redis -->|queue: evilflowers_ocr_worker| OCR
    Redis -->|queue: evilflowers_lcpencrypt_worker| ENC
    Redis --> DEX
    Web -->|KafkaEventExecutionService| Kafka
```

The Django process **does not run workers**. Spin them up with the standard Celery commands:

```bash
# Default worker — picks up everything not pinned to a dedicated queue
celery -A evil_flowers_catalog worker -l info

# Celery beat — drives the recurring schedules
celery -A evil_flowers_catalog beat -l info
```

Specialized workers (`evilflowers-lcpencrypt-worker`, `evilflowers-ocr-worker`, `evilflowers-data-worker`) live in their own repositories and ship as separate container images. The main project routes tasks to them by **queue name** — see `CELERY_TASK_ROUTES` in `settings/base.py`.

| Task prefix | Queue | Worker project |
|---|---|---|
| `evilflowers_ocr_worker.*` | `evilflowers_ocr_worker` | `evilflowers-ocr-worker` |
| `evilflowers_lcpencrypt_worker.*` | `evilflowers_lcpencrypt_worker` | `evilflowers-lcpencrypt-worker` |
| `evilflowers_data_extractor.*` | (default) | `evilflowers-data-worker` |
| Everything else | (default) | In-process default worker |

---

## In-process tasks (`@shared_task`)

These tasks live in this repository and run on the **default** worker. They are autodiscovered through `apps/<app>/tasks.py`.

| Task | Trigger | Description |
|---|---|---|
| `apps.tasks.tasks.backup` | Beat (when `EVILFLOWERS_BACKUP_SCHEDULE` is set) | Invokes the `backup` management command (PostgreSQL dump + per-catalog archives to the backup destination). |
| `apps.notifications.tasks.send_notification` | Dispatched by `apps.readium.signals` and friends | Renders an MJML template and sends an email. Gated by `EVILFLOWERS_NOTIFICATIONS_ENABLED`. |
| `apps.readium.tasks.sweep_unclaimed_reservations` | Beat — every minute | Expires `available` reservations past `claim_deadline` and promotes the next user in the queue. |
| `apps.readium.tasks.notify_expiring_licenses` | Beat — daily at 06:00 UTC | Sends `license_expiring_soon` for active licenses expiring within `EVILFLOWERS_READIUM_EXPIRY_REMINDER_DAYS`. Deduped against `NotificationLog`. |
| `apps.readium.tasks.expire_lapsed_licenses` | Beat — every 5 minutes | Transitions naturally-expired licenses (`ready` / `active` with `expires_at < now`) into the terminal `expired` state. |
| `apps.dataverse.tasks.resume_workflow` | Dispatched after a Dataverse prepublish webhook | Calls the Dataverse workflow-resume endpoint with backoff (controlled by `DATAVERSE_RESUME_WORKFLOW*`). |

The full beat schedule is built in `evil_flowers_catalog/celery.py`. The backup job only gets registered when both `EVILFLOWERS_BACKUP_DESTINATION` and `EVILFLOWERS_BACKUP_SCHEDULE` are set.

---

## External worker tasks

These are owned by separate repositories. Dispatch them with `celery.signature` and the full module path:

| Task name | Worker | Description |
|---|---|---|
| `evilflowers_ocr_worker.ocr` | `evilflowers-ocr-worker` | Runs Tesseract OCR over a PDF and writes the OCR'd output back to storage. |
| `evilflowers_lcpencrypt_worker.encrypt` | `evilflowers-lcpencrypt-worker` | Calls the Go `lcpencrypt` binary to encrypt a publication with AES-256 and register it with the LCP Server. See [Readium LCP Integration — Workflow 1](Readium-LCP-Integration.md#workflow-1-content-encryption-one-time-per-publication). |
| `evilflowers_data_extractor.extract` | `evilflowers-data-worker` | Extracts metadata, BibTeX, and full-text content from uploaded acquisitions. |

Example dispatch:

```python
from celery import signature

sig = signature(
    "evilflowers_ocr_worker.ocr",
    args=["/path/to/source.pdf", "/path/to/destination.pdf", "eng"],
)
result = sig.apply_async()
```

The router automatically sends the call to the correct queue because of the `evilflowers_ocr_worker.*` rule in `CELERY_TASK_ROUTES`.

---

## Events app (`apps.events`)

`apps.events` decouples "something happened in the domain" from "how it's delivered to an asynchronous consumer." Two executors ship today:

| Executor | Class |
|---|---|
| Celery | `apps.events.services.CeleryEventExecutionService` |
| Kafka  | `apps.events.services.KafkaEventExecutionService` |

Configure with:

```ini
EVILFLOWERS_EVENT_BROKER_EXECUTOR=apps.events.services.CeleryEventExecutionService
EVILFLOWERS_EVENT_BROKER_TRANSFORMER=apps.events.transformers.DjangoTransformer
```

For Kafka, additionally set `KAFKA_HOST` / `KAFKA_PORT`. Dispatch is uniform regardless of executor:

```python
from apps.events.services import get_event_broker

broker = get_event_broker()
broker.execute("entry.published", entry_instance)
```

Use the `test_events` management command to smoke-test the configuration.

---

## Task introspection

Celery worker events can be persisted into the `JobProtocol` table for an in-app task log. Run the listener alongside the workers:

```bash
python manage.py celery_event_handler
```

See the [Management Commands page](Management-commands.md#celery_event_handler) for details.

---

## Operations checklist

- **Celery worker** running the default queue (`celery -A evil_flowers_catalog worker -l info`).
- **Celery beat** running (`celery -A evil_flowers_catalog beat -l info`) so the readium sweep, expiring-soon reminder, lapsed-license transition, and (optionally) backup jobs fire on schedule.
- **Dedicated workers** for `evilflowers_lcpencrypt_worker` and `evilflowers_ocr_worker` queues when LCP / OCR features are enabled.
- **`celery_event_handler`** running if you want the `JobProtocol` log populated.
- **Redis** reachable on the URL from `CELERY_BROKER_URL`. Default: `redis://{REDIS_HOST}:{REDIS_PORT}/{REDIS_DATABASE}`.
