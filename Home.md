# Welcome to the Evil Flowers Catalog Wiki

Evil Flowers Catalog is a self-hosted publication catalog and lending server. It stores publications and their
metadata, organises them into catalogs and feeds, and makes them available through
[OPDS 1.2](https://specs.opds.io/opds-1.2), [OPDS 2.0](https://drafts.opds.io/opds-2.0), a REST API and the
[Model Context Protocol](Model-Context-Protocol.md). Copyrighted titles can be lent with
[Readium LCP](https://readium.org/lcp-specs/) DRM.

It is a backend built with Django, [django-api-forms](https://github.com/Sibyx/django_api_forms) and
[pydantic](https://docs.pydantic.dev/latest/). It does not ship an end-user web interface; the
[elvira-portal](https://github.com/EvilFlowersCatalog/elvira-portal) frontend and any OPDS reading app can be used
with it. The catalog is general-purpose, although so far it has been used mostly by academic libraries.

## Features

**Publishing and access**

- OPDS 1.2 (Atom) and [OPDS 2.0](OPDS-2.md) (JSON) feeds with navigation, search, facets and pagination. They work
  with e-readers and reading apps such as [Thorium Reader](../readium/thorium-setup-guide.md).
- Multiple catalogs on one instance, with per-catalog access levels (`read`, `write`, `manage`).
- Custom feeds and hierarchical categories for curating collections.
- Rich [entry](Entries.md) metadata: authors, languages, identifiers (ISBN, DOI), BibTeX import, covers and tables
  of contents.
- Several acquisitions per entry (formats, open access or restricted), with HTTP Range downloads.

**Lending**

- End-to-end [Readium LCP](Readium-LCP-Integration.md) pipeline: encrypt, license, borrow, renew and return.
- Limited copies, a reservation queue and automatic license expiry.
- E-mail notifications for loans, reservations and reminders.

**Discovery**

- Full-text search in PostgreSQL with stemming, highlighting and "did you mean" suggestions.
- Optional hybrid ranking (BM25 + semantic embeddings) when an embedding service is configured.
- Search inside publications at the passage level, type-ahead suggestions and facet counts.
- Similar publications, ratings and reviews, reading history.

**Reading companions**

- Storage for annotations and highlights, used by the
  [EvilFlowersViewer](https://github.com/EvilFlowersCatalog/EvilFlowersViewer).
- Per-download PDF modifiers, for example personalised or sliced copies.
- An optional reading assistant that answers questions about the collection and cites pages. It runs on a
  self-hosted model, and LCP-protected titles are never passed to it.

**Integration**

- REST API with an auto-generated [OpenAPI specification](https://elvira.digital/EvilFlowersCatalog/) and
  RFC 7807 error responses.
- A [Model Context Protocol](Model-Context-Protocol.md) server, so LLM agents can search and, with permission,
  curate the catalog.
- Import from [Dataverse](https://dataverse.org/) through its publish workflow.
- Domain events through Celery or Kafka.

**Operations**

- [Authentication](Security.md) with local accounts, LDAP, JWT (access and refresh tokens) and long-lived API keys.
- [File storage](Storage.md) on the local filesystem or any S3-compatible object store.
- [Background work](Asynchronous-Tasks.md) on Celery: OCR, LCP encryption, content extraction, scheduled sweeps
  and backups.
- OpenTelemetry traces, metrics and structured JSON logs, plus optional continuous profiling.

## Getting Started

Follow the [installation instructions in the README](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/master/README.md#getting-started).
Every environment variable is described in [Settings & Enumerations](Settings-&-Enumerations.md). For Readium LCP
deployments, the [Readium LCP Deployment](Readium-LCP-Deployment.md) guide is the canonical starting point.

## API Reference

- The OpenAPI specification is generated automatically (`python manage.py openapi`) and published for `master` at
  [elvira.digital/EvilFlowersCatalog/](https://elvira.digital/EvilFlowersCatalog/).
- Endpoint examples are available as an [Insomnia collection](https://insomnia.rest/run/?label=Evil%20Flowers%20Catalog%20API&uri=https%3A%2F%2Fraw.githubusercontent.com%2FEvilFlowersCatalog%2FEvilFlowersCatalog%2Fmaster%2Fdocs%2FInsomniaCollection.json)
  (or [view the file on GitHub](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/master/docs/InsomniaCollection.json)).

## Collaboration Tools

- **GitHub Issues**: Bug reports, enhancement proposals, and feature requests.
- **GitHub Discussions**: Questions and deployment plans.
- **Implementation Proposals**: All feature work is preceded by an `IP-XXX` proposal under [`docs/proposals/posts/`](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/tree/develop/docs/proposals/posts).

## Contributing

Contributions are welcome — see the [Contributing Guidelines](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/master/CONTRIBUTING.md).

## License

Evil Flowers Catalog is distributed under the [MIT License](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/blob/master/LICENSE).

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
