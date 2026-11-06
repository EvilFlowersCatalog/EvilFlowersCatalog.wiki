# Welcome to the EvilFlowers OPDS Catalog Wiki

The EvilFlowers OPDS Catalog is a publication catalog server, developed using Python and compatible with the OPDS 1.2 and OPDS 2.0 specifications. The project is built with Django, leveraging [django-api-forms](https://github.com/Sibyx/django_api_forms) and [pydantic](https://docs.pydantic.dev/latest/), and is crafted by students from [FIIT STU](https://www.fiit.stuba.sk/).

## Features

- **OPDS 2.0**: Full [OPDS 2.0](https://drafts.opds.io/opds-2.0) JSON server with Readium LCP borrowing support — compatible with Thorium Reader and other modern reading apps.
- **OPDS 1.2**: Browse publications using the classic [OPDS 1.2](https://specs.opds.io/opds-1.2) feed format — suitable for e-book readers.
- **Readium LCP**: End-to-end DRM lending pipeline (encrypt → license → borrow → reserve → renew → return) with a reservation queue, oversharing detection, capability tokens, and full LSD proxying.
- **REST API**: Comprehensive CRUD endpoints with an auto-generated [OpenAPI spec](https://elvira.digital/EvilFlowersCatalog/).
- **Multiple storage backends**: Local filesystem or any S3-compatible object store.
- **Multi-tenant catalogs**: One server instance can host many catalogs with per-catalog ACLs (`read` / `write` / `manage`).
- **Authentication**: Local users, LDAP, JWT access/refresh tokens, and long-lived API keys.
- **Custom feeds**: Organize entries into themed feeds (acquisition or navigation kinds).
- **Annotation storage**: Companion to the EvilFlowers Viewer for notes and highlights.
- **PDF slicing & editing**: Per-acquisition modifiers (e.g. `apps.core.modifiers.pdf.PDFModifier`) plug into the download pipeline.
- **External integrations**: Optional Dataverse synchronization, Kafka-based event broker, and an external search service (keyword + semantic).
- **Asynchronous tasks**: Celery-backed pipeline with dedicated workers for OCR, LCP encryption, data extraction, and recurring beat jobs (license expiry sweep, reservation queue, daily expiring-soon reminders, backups).
- **Notifications**: MJML email templates dispatched through a notification service gated by `EVILFLOWERS_NOTIFICATIONS_ENABLED`.
- **Observability**: OpenTelemetry traces and metrics over OTLP (collector found automatically),
  JSON logs on stdout (IP-019).

## Getting Started

Follow the setup instructions in the [README.md](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/master/README.md#installation). For Readium LCP deployments, the [Readium LCP Deployment](Readium-LCP-Deployment.md) guide is the canonical starting point.

## API Reference

- The OpenAPI specification is generated automatically (`python manage.py openapi`) and published for `master` at [elvira.digital/EvilFlowersCatalog/](https://elvira.digital/EvilFlowersCatalog/).
- Endpoint examples are available as an [Insomnia collection](https://insomnia.rest/run/?label=Evil%20Flowers%20Catalog%20API&uri=https%3A%2F%2Fgithub.com%2FSibyx%2FEvilFlowersCatalog%2Fblob%2Fmaster%2Fdocs%2FInsomnia_EvilFlowers.json).

## Collaboration Tools

- **GitHub Issues**: Bug reports, enhancement proposals, and feature requests.
- **GitHub Projects**: Roadmap and current sprint tracking.
- **Implementation Proposals**: All feature work is preceded by an `IP-XXX` proposal under [`docs/proposals/posts/`](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/tree/develop/docs/proposals/posts).

## Contributing

Contributions are welcome — see the [Contributing Guidelines](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/master/CONTRIBUTING.md).

## License

EvilFlowers OPDS is distributed under the [MIT License](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/master/LICENSE).

## Table of Contents

### Foundations

- [Home](Home.md)
- [Settings & Enumerations](Settings-&-Enumerations.md)
- [Security](Security.md)
- [Storage](Storage.md)
- [Caching](Caching.md)
- [Entries](Entries.md)
- [Management Commands](Management-commands.md)
- [Asynchronous Tasks](Asynchronous-Tasks.md)
- [Model Context Protocol](Model-Context-Protocol.md) — the MCP server for LLM agents

### OPDS & Readium

- [OPDS 2.0 Server](OPDS-2.md)
- [Readium LCP Integration](Readium-LCP-Integration.md) — architecture, services, encryption pipeline
- [Readium LCP Deployment](Readium-LCP-Deployment.md) — production deployment & shared-mount setup
- [Readium LCP Client Integration](Readium-LCP-Client-Integration.md) — frontend integration guide
- [Thorium Reader Setup Guide](../readium/thorium-setup-guide.md)

### External

- [Contributing](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/master/CONTRIBUTING.md)
- [License](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/master/LICENSE)
