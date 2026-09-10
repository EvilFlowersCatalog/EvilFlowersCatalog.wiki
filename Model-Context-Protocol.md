# Model Context Protocol (MCP) Server

The catalog speaks the [Model Context Protocol](https://modelcontextprotocol.io) at
`POST /mcp/v1`, so an LLM agent — Claude, an IDE assistant, a custom client — can search the
library, read publication metadata, inspect the signed-in user's shelf and loans, and curate
feeds and categories, without anyone writing integration code against the REST API.

Introduced by [IP-014](../proposals/posts/ip-014-model-context-protocol-server.md).
Implementation lives in `apps/mcp/`.

## At a glance

| | |
|---|---|
| Endpoint | `POST /mcp/v1` |
| Transport | Streamable HTTP, JSON responses only (no SSE, no sessions) |
| Protocol revisions | `2025-06-18`, `2025-03-26`, `2024-11-05` |
| Authentication | `Authorization: Bearer <api key>`; anonymous allowed by default |
| Surfaces | tools, resources, resource templates, prompts, completions |
| Tools | 17 (11 read, 6 management) |
| Dependencies | None beyond what the catalog already installs |

## Connecting a client

### Claude Code / Claude Desktop

Clients with native Streamable HTTP support point straight at the URL. For those that do not,
`mcp-remote` bridges stdio to HTTP:

```json
{
  "mcpServers": {
    "elvira": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://elvira.stuba.sk/mcp/v1",
        "--header", "Authorization: Bearer ${ELVIRA_API_KEY}"
      ],
      "env": { "ELVIRA_API_KEY": "eyJhbGciOiJSUzI1NiIs..." }
    }
  }
}
```

Mint the API key the usual way — `POST /api/v1/api_keys` — and treat it like any other
credential. See [Security](Security.md).

### Verifying by hand

```bash
curl -sS https://elvira.stuba.sk/mcp/v1 \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize",
       "params":{"protocolVersion":"2025-06-18","capabilities":{},
                 "clientInfo":{"name":"curl","version":"1"}}}'
```

```bash
curl -sS https://elvira.stuba.sk/mcp/v1 \
  -H 'Content-Type: application/json' \
  -H 'MCP-Protocol-Version: 2025-06-18' \
  -H "Authorization: Bearer $ELVIRA_API_KEY" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call",
       "params":{"name":"search_entries",
                 "arguments":{"query":"numerická matematika","limit":3}}}'
```

## Authentication

### What the endpoint accepts

An MCP client presents the same credential a REST client does — the endpoint extends the
project's `SecuredView` — with three deliberate restrictions layered on top.

| | |
|---|---|
| **Bearer only** | `EVILFLOWERS_MCP_AUTHENTICATION_SCHEMAS` defaults to `Bearer`. Basic is excluded because it would put a reusable password — an LDAP directory password, for LDAP-backed users — in an agent's config file. An API key is independently revocable. |
| **No tokens in the URL** | `SecuredView` honours `?access_token=`; this endpoint refuses it with `400`. URLs reach access logs, proxy logs and history, and no MCP client needs one. The parent behaviour is untouched for REST and OPDS, which depend on it for notification links. |
| **Anonymous is optional** | No `Authorization` header is a valid session limited to public catalogs — that is what makes an open OPDS catalog useful to an agent before anyone provisions a credential. Set `EVILFLOWERS_MCP_REQUIRE_AUTHENTICATION=1` to refuse it, in which case even `initialize` returns `401`. |

### Discovery (RFC 9728)

A `401` carries `WWW-Authenticate: Bearer realm="…", resource_metadata="…"`, pointing at an
OAuth 2.0 Protected Resource Metadata document served at:

```
/.well-known/oauth-protected-resource/mcp/v1
/.well-known/oauth-protected-resource
```

It declares the resource identifier, that bearer tokens go in the header, and which access
levels the deployment offers. It deliberately does **not** advertise an `authorization_servers`
list: this catalog issues its own API keys and runs no OAuth authorization server, and pointing
at one that does not exist would send clients into a discovery flow that cannot complete. A
client that requires full OAuth 2.1 will therefore not connect — see IP-014 Q3.

### Who can see what

**MCP never widens what a credential can see.** Every tool composes the same `apps.api` filter
the REST API uses, so catalog scoping has one implementation:

| Caller | Reads | Manages |
|---|---|---|
| Anonymous | Public catalogs | Nothing |
| Authenticated user | Public catalogs + catalogs granted via `UserCatalog` | Catalogs granted with `mode=manage` |
| Superuser | Everything | Everything |

`get_my_shelf` and `list_my_loans` take no user argument — they are scoped to `request.user` by
construction, so there is no path by which a model can ask about someone else's borrowing.

Two behaviours worth knowing:

- **Refusals do not leak existence.** A caller who cannot *read* a record is told it "does not
  exist or is not readable"; only a caller who can read it but not manage it gets "insufficient
  permissions". Otherwise the tools would be an existence oracle for other tenants' catalogs.
- **Superusers bypass every object check.** That comes from `has_object_permission` in the
  object-checker library short-circuiting on `is_superuser`, not from anything visible in
  `apps/core/checkers.py`. MCP inherits it exactly as REST does.

Every management call is written to the `apps.mcp.audit` logger with the user id, the action
and the affected object.

## Tools

### Discovery

**`search_entries`** — the primary entry point. Combines free-text search with structured
filters and returns a page of compact records.

| Argument | Type | Notes |
|---|---|---|
| `query` | string | Full-text over title, summary, publisher, author names, category labels |
| `title` | string | Substring on the title alone (accent-insensitive) |
| `author` | string | Substring over name / surname / full name |
| `author_ids` | uuid[] | Exact author match — get ids from `list_authors` |
| `catalog_id` | uuid | Restrict to one collection |
| `catalog_title` | string | Restrict by catalog title substring |
| `category_ids` | uuid[] | Exact category match — get ids from `list_categories` |
| `category_term` | string | Exact category term |
| `language_codes` | string[] | ISO 639 alpha-2 or alpha-3 |
| `published_from`, `published_to` | string | Partial dates: `YYYY`, `YYYY-MM`, `YYYY-MM-DD` |
| `lcp_states` | enum[] | `not_lcp`, `available_now`, `available_in_days`, `active_loan_for_user`, `fully_borrowed` |
| `readium_only` | boolean | Only DRM-protected, borrowable titles |
| `order_by` | enum | `title`, `-popularity`, `-published_at`, `-created_at`, … |
| `page`, `limit` | integer | `limit` capped by `EVILFLOWERS_MCP_MAX_LIMIT` (default 50) |

With `query` set and `order_by` omitted, results keep their relevance ranking.

**`get_entry`** — one publication in full: complete summary, description, identifiers (ISBN,
DOI, …), table of contents, citation, cover URL, downloadable files, availability.

### Vocabulary and structure

**`list_catalogs`**, **`list_authors`**, **`list_categories`**, **`get_category`**,
**`list_feeds`**, **`get_feed`** — resolve a name, subject or collection to an id before
filtering. `list_feeds` accepts `parent_id: "null"` for top-level feeds, so an agent can walk
the navigation tree.

### The caller's own library

**`whoami`** — who this session authenticates as, how many catalogs it can read, how many it
can **manage**, and whether writes are available at all (`can_write`). Worth calling before
planning curation work.
**`get_my_shelf`** — saved publications (bookmarks, not loans). Requires authentication.
**`list_my_loans`** — Readium LCP licences with loan windows and renewal counts. Defaults to
live loans (`ready`, `active`); pass `states` for history. Requires authentication.

### Management

All six require an authenticated session with `manage` access on the catalog, and are
unmounted entirely when `EVILFLOWERS_MCP_ALLOW_WRITE=0`.

| Tool | Notes |
|---|---|
| `create_feed` | `catalog_id`, `title`, `url_name`, `kind`, `content` required; optional `per_page`, `entry_ids`, `parent_ids`. A `navigation` feed groups other feeds and may not hold entries; an `acquisition` feed holds publications. |
| `update_feed` | Partial: only the arguments you pass change. Passing `entry_ids` or `parent_ids` **replaces** that whole set. Moving between catalogs requires `manage` on both. |
| `delete_feed` | Deletes the feed only; the publications inside survive and child feeds are detached. |
| `create_category` | `catalog_id` and `term` required; optional `label`, `scheme`. `term` is unique per catalog. |
| `update_category` | Partial. Renaming a `term` re-labels every publication filed under it. |
| `delete_category` | Publications keep existing, they just lose the classification. The result reports `unfiled_entries` — how many were affected. |

Each is annotated so a client can prompt the human before calling: creates carry
`destructiveHint: false, idempotentHint: false`; updates and deletes carry
`destructiveHint: true`.

Three places where these are deliberately **stricter** than the equivalent REST endpoint:

1. `update_feed` checks `manage` on the destination catalog as well as the source. The REST
   `PUT /api/v1/feeds/{id}` checks only the source, so a manager of catalog A can push a feed
   into catalog B they do not manage.
2. `create_feed` / `update_feed` check both halves of the `(catalog, title)` /
   `(catalog, url_name)` uniqueness constraint. REST checks `url_name` only, so a duplicate
   title reaches the database and surfaces as a 500.
3. `create_feed` sets `source = relation`. `FeedForm` carries no `source`, so the REST endpoint
   stores an empty string in a `choices` column.

## Resources

Tools are verbs the model chooses to call. Resources are nouns a *client* can browse, attach
to a conversation, or let a human pick from a list.

| | |
|---|---|
| `resources/list` | Enumerates catalogs, with `nextCursor` pagination |
| `resources/templates/list` | `evilflowers://entry/{id}`, `evilflowers://feed/{id}`, `evilflowers://catalog/{id}` |
| `resources/read` | Resolves any `evilflowers://` URI |

Entries are addressed by template rather than enumerated: a thousand of them would flood a
picker, and `search_entries` is the right way to find one. Reading a catalog resource returns
its `entry_count` and `feed_count` alongside the metadata.

Every read goes through the same filters the tools use, so **a resource can never reveal what
a tool would refuse**. On protocol revision `2025-06-18` and later, tool results also carry
`resource_link` content blocks pointing into the same URI space, so a client can offer "attach
this publication" straight from a search hit.

## Prompts

Client-invoked workflows (usually surfaced as slash commands) that encode the sequences which
get good answers out of this catalog:

| Prompt | Arguments |
|---|---|
| `reading_list` | `topic` (required), `audience`, `size` |
| `availability_report` | `catalog` |
| `organise_catalog` | `catalog` (required), `goal` |
| `catalog_overview` | — |

`organise_catalog` explicitly instructs the model to survey, propose, and **wait for approval**
before calling any write tool.

## Completions

`completion/complete` autocompletes arguments with a bounded domain against live data:
`catalog_id`, `catalog_title`, `category_term`, `category_ids`, `term`, `author`,
`language_codes`. Free-text arguments such as `query` correctly return nothing.

Completions run under the caller's own access control — they cannot suggest a category term
from a catalog the caller may not read. Language codes are drawn from languages actually
present in the readable corpus, not the whole ISO register, so a completion never points at a
filter that would return nothing.

## Result shape

Every `tools/call` result carries the payload as pretty-printed JSON in a text block. On
`2025-06-18` and later it also carries `structuredContent` (validated against the tool's
advertised `outputSchema`) and any `resource_link` blocks. Older revisions get the text block
only — both fields postdate them, and a strict client would be entitled to reject an unknown
content-block type.

```json
{
  "items": [
    {
      "id": "3f2a…",
      "catalog_id": "d780…",
      "title": "Numerická matematika",
      "authors": ["Ján Novák"],
      "published_at": "2019",
      "publisher": "STU",
      "language": "sk",
      "categories": ["matematika"],
      "summary": "Učebnica pokrýva…",
      "page_count": 248,
      "availability": {
        "state": "available_now",
        "available_slots": 2,
        "total_slots": 3,
        "queue_length": 0
      },
      "resource_uri": "evilflowers://entry/3f2a…"
    }
  ],
  "metadata": { "page": 1, "limit": 10, "pages": 4, "total": 37, "has_next_page": true }
}
```

Fields that have nothing to say are **omitted**, not emitted as null — an `availability` block
appears only for DRM-protected titles. Long prose is truncated at
`EVILFLOWERS_MCP_SUMMARY_MAX_CHARS` / `EVILFLOWERS_MCP_CONTENT_MAX_CHARS` and flagged with
`summary_truncated` / `content_truncated`.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `EVILFLOWERS_MCP_ENABLED` | `1` | `0` unmounts the route entirely — a probe gets 404 |
| `EVILFLOWERS_MCP_ALLOW_WRITE` | `1` | `0` removes the six management tools from `tools/list` |
| `EVILFLOWERS_MCP_REQUIRE_AUTHENTICATION` | `0` | `1` refuses anonymous sessions with a 401 challenge |
| `EVILFLOWERS_MCP_AUTHENTICATION_SCHEMAS` | `Bearer` | Accepted auth schemes |
| `EVILFLOWERS_MCP_DEFAULT_LIMIT` | `10` | Page size when the caller does not ask |
| `EVILFLOWERS_MCP_MAX_LIMIT` | `50` | Ceiling; below the REST one, because results cost context |
| `EVILFLOWERS_MCP_SUMMARY_MAX_CHARS` | `600` | Summary truncation in search hits |
| `EVILFLOWERS_MCP_CONTENT_MAX_CHARS` | `4000` | Description truncation in `get_entry` |
| `EVILFLOWERS_MCP_MAX_REQUEST_BYTES` | `1048576` | Ceiling on one JSON-RPC request body |
| `EVILFLOWERS_MCP_ALLOWED_ORIGINS` | unset | Comma-separated browser origins (DNS-rebinding guard) |

## Operating notes

- **Stateless.** No session id is issued and none is required. The endpoint scales like every
  other view, behind the same gunicorn workers.
- **`GET` and `DELETE` return 405.** There is no SSE stream to open and no session to tear
  down; the transport permits a server to offer neither.
- **Errors.** A malformed envelope or unknown tool is a JSON-RPC error. A failure inside a tool
  comes back as a normal result with `isError: true` and a message the model can act on.
  Unexpected exceptions are logged under `apps.mcp.server` with a stack trace and reported
  generically.
- **Audit.** Management calls log to `apps.mcp.audit` — successes, refusals, and denied
  attempts. Route that logger wherever the deployment keeps its audit trail.
- **Untrusted content.** Publication summaries and descriptions are library content flowing
  into a connected agent's context. Treat it as data, not instructions — the usual
  prompt-injection caution applies to whatever consumes these results. This matters more now
  that the same session can also write: a curation agent acting on catalog text it just read
  is the shape of injection to worry about, which is why `organise_catalog` insists on human
  approval and why `EVILFLOWERS_MCP_ALLOW_WRITE` exists.

## Testing

```bash
python manage.py test apps.mcp
```

129 tests: transport and JSON-RPC conformance (`test_transport.py`, which asserts the
negotiation path touches no database at all), tool behaviour and read access control
(`test_tools.py`), management tools and their refusals (`test_management.py`), authentication
including scheme restriction and RFC 9728 discovery (`test_authentication.py`), and the
resource / prompt / completion surfaces (`test_protocol_surfaces.py`).

## See also

- [IP-014](../proposals/posts/ip-014-model-context-protocol-server.md) — design rationale,
  alternatives, open review questions
- [Security](Security.md) — API keys, JWT, LDAP
- [Entries](Entries.md) — the underlying data model
- [Readium LCP Integration](Readium-LCP-Integration.md) — what the availability fields mean
