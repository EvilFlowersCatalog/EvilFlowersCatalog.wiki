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

Specialized workers (`evilflowers-lcpencrypt-worker`, `evilflowers-ocr-service`, `evilflowers-data-worker`) live in their own repositories and ship as separate container images. The main project routes tasks to them by **queue name** — see `CELERY_TASK_ROUTES` in `settings/base.py`.

| Task prefix | Queue | Worker project |
|---|---|---|
| `evilflowers_ocr_worker.*` | `evilflowers_ocr_worker` | `evilflowers-ocr-service` |
| `evilflowers_lcpencrypt_worker.*` | `evilflowers_lcpencrypt_worker` | `evilflowers-lcpencrypt-worker` |
| `evilflowers_data_extractor.*` | (default) | `evilflowers-data-worker` |
| `EVILFLOWERS_MAINTENANCE_TASKS` (backup, `cleanup_orphans`, `prune_user_activity`, `prune_content_disclosures`, `prune_jobs`, `similarity_rebuild`, `rebuild_graph`, the decider's `edge_sweep` and `subject_sweep`) | `EVILFLOWERS_MAINTENANCE_QUEUE` (default `evilflowers.catalog.maintenance`, direct exchange of the same name) | This repository: a fixed-replica worker with a long shutdown grace, outside any autoscaler (#193) |
| Everything else | (default) | In-process default worker |

The maintenance queue needs a consumer, or the nightly backup and rebuilds never run:

```bash
# A dedicated maintenance consumer (k3s: one fixed replica, long terminationGracePeriodSeconds)
celery -A evil_flowers_catalog worker -l info --queues=evilflowers.catalog.maintenance --concurrency=1

# Or a single worker that does everything (Compose, no autoscaling)
celery -A evil_flowers_catalog worker -l info --queues=celery,evilflowers.catalog.maintenance
```

The backup task acks on receipt (`acks_late=False`) whatever `CELERY_TASK_ACKS_LATE` says: a backup
killed mid-run is not redelivered after the 12 h visibility timeout; the next night runs it again. Its
hard time limit is 3 h.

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
| `apps.decider.tasks.edge_sweep` | Beat — `EVILFLOWERS_DECIDER_EDGE_SCHEDULE` (01:00 when `EVILFLOWERS_DECIDER_URL` is set) | Asks `decider` how each similar section pair relates (same idea, prerequisite, example, loose, unrelated) into `SectionRelation`; the graph draws typed edges, and `unrelated` above the `edge` threshold is hidden (#190). Diagram: `docs/diagrams/sequence-decider-night-sweeps.puml`. |
| `apps.decider.tasks.mention_sweep` | Beat — `EVILFLOWERS_DECIDER_MENTION_SCHEDULE` (02:45 when the URL is set) | Asks `decider` whether a section explains, uses or only names each concept of its summary (`MentionRelation`), and whether a paragraph next to a figure refers to it (`ShowsRelation`); `EVILFLOWERS_DECIDER_MENTION_LIMIT` of each a night, untyped first, within `EVILFLOWERS_DECIDER_SWEEP_SECONDS`. The graph writes `kind`/`p` on `MENTIONS` and `SHOWS` and leaves out `named` / `no` above the `mention` / `shows` threshold (#206). |
| `apps.decider.tasks.subject_sweep` | Beat — `EVILFLOWERS_DECIDER_SUBJECT_SCHEDULE` (03:05 when the URL is set) | Suggests an MDT subject for entries with at most one: filed above `subject.upper`, a review-queue row (Django admin → Subject suggestions, accept / reject) in between, skipped below (#191). |
| `apps.dataverse.tasks.resume_workflow` | Dispatched after a Dataverse prepublish webhook | Calls the Dataverse workflow-resume endpoint with backoff (controlled by `DATAVERSE_RESUME_WORKFLOW*`). |

The full beat schedule is built in `evil_flowers_catalog/celery.py`. The backup job only gets registered when both `EVILFLOWERS_BACKUP_DESTINATION` and `EVILFLOWERS_BACKUP_SCHEDULE` are set.

---

## External worker tasks

These are owned by separate repositories. Dispatch them with `celery.signature` and the full module path:

| Task name | Worker | Description |
|---|---|---|
| `evilflowers_ocr_worker.ocr` | `evilflowers-ocr-service` | OCRs a PDF (Tesseract or RapidOCR) into a new file plus an outcome file. Sent only by the `files.ocr` job kind, never directly. |
| `evilflowers_lcpencrypt_worker.encrypt` | `evilflowers-lcpencrypt-worker` | Calls the Go `lcpencrypt` binary to encrypt a publication with AES-256 and register it with the LCP Server. See [Readium LCP Integration — Workflow 1](Readium-LCP-Integration.md#workflow-1-content-encryption-one-time-per-publication). |
| `evilflowers_data_extractor.extract` | `evilflowers-data-worker` | Extracts metadata, BibTeX, and full-text content from uploaded acquisitions. |

Tasks that a job kind owns are sent by declaring the job, never by hand. Example:

```python
from apps.tasks.contract import declare

declare("files.ocr", acquisition.pk, spec={"engine": "rapidocr"})
```

The router sends each task to its queue because of the matching rule in `CELERY_TASK_ROUTES`, for
example `evilflowers_ocr_worker.*`.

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

The job ledger (next section) is filled by the publish hook and by the event listener. Run the listener alongside the workers:

```bash
python manage.py celery_event_handler
```

See the [Management Commands page](Management-commands.md#celery_event_handler) for details.

---

## Background jobs (IP-031)

Jobs are **declarative**. A client states what it wants for a kind of work on a subject (a `spec` and
a `desired_state`); a reconciler drives the job through one state machine until the observed `state`
matches. There is one resource, `/api/v1/jobs`, and one facade, `JobFacade`
(`apps/tasks/application/facade.py`); apps never add job endpoints.

- **Job vs run.** A **job** (table `jobs`) exists once per kind and subject (once per kind for
  maintenance kinds). A **run** (table `job_protocols`) is one Celery task execution: facts only.
- **Contributing a kind.** An app subclasses `JobDefinition` in `apps/<app>/jobs.py`, importing only
  `apps.tasks.contract`. It sets the Celery task, the subject model and a pydantic spec, and implements
  `check` (`Ready` / `Blocked(reason)` / `Refused(reason)`), optionally `dispatch`, `observe`,
  `discover` and, for `outcome_file` kinds, `outcome_path`, `leftovers` and `on_report`. Every catalog task has a definition (a test enforces it). Run-only kinds
  (`notifications.send`, `core.embed_entries`, `dataverse.resume_workflow`) record runs without jobs.
- **Facts.** A `before_task_publish` hook records every task the catalog sends, as a queued run with
  its exact arguments (secrets redacted). `manage.py celery_event_handler` applies every `task-*` event
  of every worker. It holds events in memory while the database is down. Providers that own domain
  state (`readium.encrypt` → `EncryptedContent`, `extraction.run` → `ExtractionRun`) report it through
  `observe()`. The domain may hold back a run's success, never mask its failure.
- **Reconciler.** An apply reconciles at once. Beat ticks every minute (`reconcile_jobs`): blocked jobs
  are re-checked, retries run, cancels are carried out. Also on beat: `sweep_jobs` (silent runs become
  `lost`), `prune_jobs` (run retention) and `sync_jobs` (`discover()`, also `manage.py sync_jobs`).

Job states: `pending`, `blocked`, `queued`, `running`, `cancelling`, `succeeded`, `failed`,
`cancelled` (see the state diagrams below). Run statuses: `queued`, `received`, `started`, `retrying`,
`succeeded`, `failed`, `revoked`, `rejected`, `lost`.

| Method | Path | |
|---|---|---|
| GET | `/api/v1/jobs` | filters `kind`, `state`, `desired_state`, `stale`, `catalog_id`, `entry_id`, `subject_type`, `subject_id`, `cause_id`, `query` |
| POST | `/api/v1/jobs` | apply `{kind, subject_id, spec, desired_state}`; `?dry_run=true` for a plan |
| GET · PATCH | `/api/v1/jobs/{id}` | runs, run counts per task (#150), transitions, declared consequences · change `spec` / `desired_state` |
| GET | `/api/v1/jobs/kinds`, `/api/v1/jobs/summary` | definitions; counts per kind × state |
| GET | `/api/v1/jobs/runs` | every run, with or without a job |

Workers never call the catalog to report a job. A kind with `outcome_file` (today only `files.ocr`) sends
two extra kwargs: `outcome`, a storage path, and `token`, a single-use capability token bound to the run
(scope `job_run_outcome`). The worker writes its outcome as JSON to that path, last and atomically, with
the token inside. The run's `task-succeeded` / `task-failed` event makes the catalog read and apply the
file (`JobFacade.apply_outcome`). The reconcile tick applies files whose event was lost. Before applying,
the catalog checks the file's `run_id`, the token (same run, not expired) and the definition's own checks.
A file that fails a check fails the job, with reason `outcome rejected: …`. A file from a revoked or
replaced run is discarded. Either way the catalog deletes the outcome file and any output that no
acquisition serves. If a worker ever needs an HTTP callback again, it authenticates with its run's token,
never with a static service API key (#169).

Retry is applying again: an unchanged spec on a job still on its way changes nothing, and on a finished
job it runs again. Cancel is `desired_state: cancelled`. Re-encrypting is applying `readium.encrypt` with
`{reencrypt: true}`; active loans block it until they end, unless `force`. Re-running only the
unfinished steps of a failed extraction run is applying `extraction.run` with `{"steps": ["paragraphs",
"tables"]}` (#183, behind `EVILFLOWERS_EXTRACTION_STEP_RERUN`): every step that is not done must be named,
the finished steps keep their results, and `?dry_run=true` lists the step jobs that are sent again; the job
detail's `extraction_run.missing_steps` names the steps to pass. Administrators only. The MCP
server offers `list_jobs`, `get_job`, `list_job_kinds` and `apply_job`.
`GET/POST /readium/v1/entries/{id}/encryption` and the MCP encryption tools are deprecated adapters
over the facade (IP-031 Q11).

**OCR (#146)** is the kind `files.ocr`, served by
[evilflowers-ocr-service](https://github.com/EvilFlowersCatalog/evilflowers-ocr-service) (task
`evilflowers_ocr_worker.ocr`). It is blocked until that worker runs (`EVILFLOWERS_OCR_ENABLED`); an
upload declares it when the entry has `evilflowers_ocr_enabled`. Only PDFs on local storage are OCR'd.
The worker writes `…/ocr/<run>.pdf`, then the outcome `…/ocr/<run>.json`. With `evilflowers_ocr_rewrite`
the file replaces the acquisition's, and LCP re-encryption and extraction are declared as follow-up jobs
(`cause_id`); otherwise it is added as a new acquisition. The engine is the spec's `engine` (`tesseract`,
`rapidocr`), else the entry's `evilflowers_ocr_engine`, else the worker's default (#156).

Settings: `EVILFLOWERS_JOBS_STALE_MINUTES`, `_LOST_GRACE_MINUTES`, `_SERVICE_TIME_LIMIT_HOURS`,
`_QUEUED_LOST_HOURS`, `_RETENTION_DAYS`, `_RETENTION_FAILED_DAYS`, `_IGNORE_TASKS`,
`_OUTCOME_TOKEN_TTL_SECONDS` (0: queued-lost hours + the kind's time limit + the lost grace);
`EVILFLOWERS_OCR_ENABLED`, `_QUEUE`, `_TIME_LIMIT`. Design and decisions:
[IP-031](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/develop/docs/proposals/posts/ip-031-background-jobs.md).

| Layer | Diagram |
|---|---|
| Job state machine | [state-job.svg](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/develop/docs/diagrams/state-job.svg) |
| Run state machine | [state-job-run.svg](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/develop/docs/diagrams/state-job-run.svg) |
| Deployment (dev, k8s) | [deployment-background-jobs-dev.svg](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/develop/docs/diagrams/deployment-background-jobs-dev.svg) |
| Components (catalog) | [component-background-jobs.svg](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/develop/docs/diagrams/component-background-jobs.svg) |
| Sequence (one OCR job) | [sequence-ocr-job-lifecycle.svg](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/develop/docs/diagrams/sequence-ocr-job-lifecycle.svg) |

Sources (`.puml`) and the ELVIRA theme copy (`elvira.iuml`) live in `docs/diagrams/` of the main repository.

---

## Operations checklist

- **Celery worker** running the default queue (`celery -A evil_flowers_catalog worker -l info`).
- **Celery beat** running (`celery -A evil_flowers_catalog beat -l info`) so the readium sweep, expiring-soon reminder, lapsed-license transition, and (optionally) backup jobs fire on schedule.
- **Dedicated workers** for `evilflowers_lcpencrypt_worker` and `evilflowers_ocr_worker` queues when LCP / OCR features are enabled.
- **`celery_event_handler`** running: without it jobs stay `queued` and turn `stale`.
- **Service workers with task events on** (`-E`); the catalog worker has them on in settings.
- **Redis** reachable on the URL from `CELERY_BROKER_URL`. Default: `redis://{REDIS_HOST}:{REDIS_PORT}/{REDIS_DATABASE}`.
