# Model Context Protocol (MCP) Server

The catalog speaks the [Model Context Protocol](https://modelcontextprotocol.io) at
`POST /mcp/v1`, so an LLM agent — Claude, an IDE assistant, a custom client — can search the
library, read publication metadata, inspect the signed-in user's shelf and loans, and curate
the collection itself, without anyone writing integration code against the REST API.

Introduced by [IP-014](../proposals/posts/ip-014-model-context-protocol-server.md).
Implementation lives in `apps/mcp/`.

## At a glance

| | |
|---|---|
| Endpoint | `POST /mcp/v1` |
| Transport | Streamable HTTP, JSON responses only (no SSE, no sessions) |
| Protocol revisions | `2025-06-18`, `2025-03-26`, `2024-11-05` |
| Authentication | `Authorization: Bearer <api key>` or `Basic <username:password>`; anonymous allowed by default |
| Surfaces | tools, resources, resource templates, prompts, completions |
| Tools | 38 (16 read, 22 write) |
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

For a client that only knows how to attach a username and a password, HTTP Basic works too:

```json
{
  "mcpServers": {
    "elvira": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://elvira.stuba.sk/mcp/v1",
        "--header", "Authorization: Basic ${ELVIRA_BASIC}"
      ],
      "env": { "ELVIRA_BASIC": "<base64 of username:password>" }
    }
  }
}
```

Prefer the API key where the client supports it — see [What the endpoint
accepts](#what-the-endpoint-accepts) for why.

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
project's `SecuredView`.

| Scheme | Credential | Notes |
|---|---|---|
| `Bearer` | API key JWT | **Prefer this.** Revocable on its own, scoped to one credential, carries no password. Mint with `POST /api/v1/api_keys` or the `create_api_key` tool. |
| `Basic` | `username:password`, base64 | Resolved through the configured `AuthSource` chain — the local database or LDAP, exactly as the REST API and OPDS feeds do. |

Both are enabled by default (`EVILFLOWERS_MCP_AUTHENTICATION_SCHEMAS=Bearer,Basic`). Basic is
there because many MCP clients can only attach a username and a password, and because a
librarian curating the catalog through an agent should not have to mint an API key first — but
it costs something real: with an LDAP-backed user it puts the directory password in an agent's
config file, and it cannot be revoked without changing that password. A deployment that would
rather agents never hold a reusable password sets:

```bash
EVILFLOWERS_MCP_AUTHENTICATION_SCHEMAS=Bearer
```

Two further restrictions apply to both schemes:

| | |
|---|---|
| **No credentials in the URL** | `SecuredView` honours `?access_token=`; this endpoint refuses it with `400`. URLs reach access logs, proxy logs and history, and no MCP client needs one. The parent behaviour is untouched for REST and OPDS, which depend on it for notification links. |
| **Anonymous is optional** | No `Authorization` header is a valid session limited to public catalogs — that is what makes an open OPDS catalog useful to an agent before anyone provisions a credential. Set `EVILFLOWERS_MCP_REQUIRE_AUTHENTICATION=1` to refuse it, in which case even `initialize` returns `401`. |

Refusal messages name only the schemes the deployment actually accepts, so an agent is never
told to retry with a credential this endpoint will never take.

### Discovery (RFC 9728)

A `401` carries one challenge per accepted scheme, Bearer first —
`WWW-Authenticate: Bearer realm="…", resource_metadata="…", Basic realm="…"` — pointing at an
OAuth 2.0 Protected Resource Metadata document served at:

```
/.well-known/oauth-protected-resource/mcp/v1
/.well-known/oauth-protected-resource
```

It declares the resource identifier, that bearer tokens go in the header, which access levels
the deployment offers, and — in a non-standard `authentication_schemes_supported` member, since
RFC 9728 describes bearer tokens only — every scheme the endpoint accepts. It deliberately does
**not** advertise an `authorization_servers` list: this catalog issues its own API keys and runs
no OAuth authorization server, and pointing at one that does not exist would send clients into a
discovery flow that cannot complete. A client that requires full OAuth 2.1 will therefore not
connect — see IP-014 Q3.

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

**`list_catalogs`**, **`get_catalog`**, **`list_authors`**, **`list_categories`**,
**`get_category`**, **`list_feeds`**, **`get_feed`** — resolve a name, subject or collection to
an id before filtering. `list_feeds` accepts `parent_id: "null"` for top-level feeds, so an
agent can walk the navigation tree.

`list_catalogs` tags every result with an `access` level (`read` / `write` / `manage`) and takes
`manageable_only`, so an agent planning curation work learns its limits in one call instead of
discovering them through refusals. `get_catalog` adds the counts — entries, feeds, categories —
that tell a human what a destructive call would actually affect.

### The caller's own library

**`whoami`** — who this session authenticates as, how many catalogs it can read, how many it
can **manage**, and whether writes are available at all (`can_write`). Worth calling before
planning curation work.
**`get_my_shelf`** — saved publications (bookmarks, not loans). Requires authentication.
**`list_my_loans`** — Readium LCP licences with loan windows and renewal counts. Defaults to
live loans (`ready`, `active`); pass `states` for history. Requires authentication.

### Management

All of them require an authenticated session with `manage` access on the catalog in question,
and are unmounted entirely when `EVILFLOWERS_MCP_ALLOW_WRITE=0` — not refused, *unadvertised*,
so a model cannot plan around a capability it was never told about.

**Catalogs**

| Tool | Notes |
|---|---|
| `create_catalog` | **Administrators only.** `Catalog.Meta` sets `default_permissions = ()`, so `core.add_catalog` resolves for superusers alone — mirroring `POST /api/v1/catalogs`. A catalog is a tenant boundary; `manage` on an existing one does not confer the right to mint another. The creator is granted `manage` on what they create. |
| `update_catalog` | Partial: title, `url_name`, `is_public`. Never touches the access list — who may read a catalog stays a portal action. |
| `delete_catalog` | Destroys every publication, file, feed, category and loan record inside. Requires `confirm_title` echoing the exact current title; the result reports `deleted_entries`. |

**Feeds**

| Tool | Notes |
|---|---|
| `create_feed` | `catalog_id`, `title`, `url_name`, `kind`, `content` required; optional `per_page`, `entry_ids`, `parent_ids`. A `navigation` feed groups other feeds and may not hold entries; an `acquisition` feed holds publications. |
| `update_feed` | Partial: only the arguments you pass change. Passing `entry_ids` or `parent_ids` **replaces** that whole set. Moving between catalogs requires `manage` on both. |
| `add_entries_to_feed` | Incremental: adds without disturbing what is already there. Prefer it over `update_feed`'s `entry_ids` when curating — it cannot silently drop entries somebody else filed. Acquisition feeds only. |
| `remove_entries_from_feed` | Detaches. The publications themselves survive, with every other feed and category intact. |
| `delete_feed` | Deletes the feed only; the publications inside survive and child feeds are detached. |

**Categories and classification**

| Tool | Notes |
|---|---|
| `create_category` | `catalog_id` and `term` required; optional `label`, `scheme`. `term` is unique per catalog. |
| `create_categories` | Bulk import of a whole vocabulary (a UDC/MDT selection, a faculty subject list). Terms that already exist are **skipped and still returned with their ids**, so re-running an import after adding a few terms creates only the new ones. `skip_existing: false` makes the first clash fail the call instead. |
| `update_category` | Partial. Renaming a `term` re-labels every publication filed under it. |
| `delete_category` | Publications keep existing, they just lose the classification. The result reports `unfiled_entries` — how many were affected. |
| `classify_entries` | Files a batch of publications under categories. `mode`: `add` (default, keeps existing), `remove` (detaches only what you name), `replace` (discards the rest). Reports per publication whether anything changed, so re-running is safe and reports zero changes. |

**`classify_entries` does not classify.** There is no model behind it — it records the decision
the connected agent made from each publication's own metadata. The `classify_collection` prompt
spells that workflow out.

**Publications and files** (IP-014 Phase 11)

| Tool | Notes |
|---|---|
| `create_entry` | `catalog_id`, `title`, `language_code` (ISO 639-1/-2T — `sk`, not MARC `slo`) required; optional `authors` (`[{name, surname}]`), `publisher`, `published_at` (partial dates), `summary`, `identifiers` (`isbn`, `doi`, …), `category_ids`, `feed_ids`, `lcp_enabled` + `lcp_copies`. Validated by `EntryForm` and written by `EntryService`, exactly as REST. The catalog refuses a second entry with the same title, ISBN or DOI — the error names the existing entry's id. |
| `update_entry` | Partial. `identifiers` merge key by key (`null` removes one); `authors`, `category_ids`, `feed_ids` replace their set. Turning `lcp_enabled` on for an entry that already has a PDF queues encryption immediately; `lcp_copies` cannot drop below the loans currently out, and must be passed whenever a call enables LCP. A call with **only** `lcp_enabled` / `lcp_copies` changes those two settings and nothing else — no title, language, metadata, file or relation is rewritten — which is how existing publications are put under DRM. |
| `create_upload_link` | Returns a signed, **single-use** URL valid for `EVILFLOWERS_MCP_UPLOAD_TTL` (15 min). POST the file there as multipart `content` — no `Authorization` header; the URL is the credential. Refused if the entry already has a file, unless `allow_additional: true`. |

Only the LCP lending keys of `config` are reachable — not OCR, annotations, printing or IP
blocking — and there is no cover-image or inline-file argument. A file never travels inside
JSON-RPC:

```bash
# 1. create_entry  → entry.id          (lcp_enabled: true, lcp_copies: 1 for © titles)
# 2. create_upload_link {entry_id}     → upload_url
curl -sS -F 'content=@book.pdf;type=application/pdf' "$UPLOAD_URL"
# → 201 {"acquisition_id": …, "encryption": {"status": "pending", …}}   (null for open titles)
# 3. list_encryption_jobs {entry_ids: [...], status: ["registered"]}   — lendable once registered
```

The upload endpoint re-checks `manage` access when the file arrives, sniffs the first bytes
(`%PDF` / `PK\x03\x04`), and burns the link only once the upload is accepted, so a mistyped
command does not cost a new link. The reverse proxy must accept bodies up to
`EVILFLOWERS_MCP_UPLOAD_MAX_BYTES`.

**Accounts and API keys** (IP-014 Phase 12)

| Tool | Who | Notes |
|---|---|---|
| `list_users` / `get_user` | anyone signed in | `core.view_user` sees everyone; anyone else sees only themselves. Another account outside your view is "does not exist", never 403. `get_user` lists catalog grants only for catalogs you can read. |
| `create_user` | `core.add_user` | Local (database) account, username stored lower-case. **Omit `password`** for an API-key-only service account — the intended way to provision an agent. Only a superuser may create a superuser. |
| `update_user` | self / `core.change_user` | Partial. Anyone may edit their own name, surname and LCP hint. Role changes: superuser only, never on yourself. Nobody deactivates themselves or sets their own password here (use the portal). Administrator accounts can be changed only by a superuser. |
| `delete_user` | `core.delete_user` | Cascades keys, shelf, annotations, loans. Requires `confirm_username`. No self-deletion; administrators only by a superuser. Prefer `is_active: false`. |
| `list_api_keys` | anyone signed in | Own keys (all keys for a superuser). Metadata only — **never a token**. `is_current` marks the key of this session. |
| `create_api_key` | anyone signed in | Returns `token` **once**. `user_id` (a key for someone else = impersonation) is superuser-only. |
| `revoke_api_key` | key owner / superuser | Deactivates (keeps the row for auditing); effective on the next request. Idempotent. |

Provisioning an agent end to end, as a superuser:

```text
create_user    {username: "ingest-bot", name: "Ingest", surname: "Bot"}   → user.id (no password)
create_api_key {name: "STU import", user_id: <user.id>}                   → token (shown once)
# grant the account catalog access in the portal, then configure the client with Bearer <token>
```

Each tool is annotated so a client can prompt the human before calling: creates carry
`destructiveHint: false, idempotentHint: false`; anything that overwrites or removes carries
`destructiveHint: true`.

**Rules that apply across the write surface**

- **One catalog per write.** Every entry, category and feed named in a single call must belong
  to the same catalog. Nothing in the schema prevents pairing an entry in catalog A with a
  category from catalog B, and the write would otherwise succeed and produce a classification no
  OPDS feed will ever render.
- **Bulk writes are all-or-nothing.** An id the caller cannot read, or an entry they cannot
  manage, fails the whole batch rather than half-succeeding. A partial write reports a success
  the caller cannot verify — and silently dropping unreadable ids would hide a permission
  boundary the model needs to see.
- **Bulk writes are bounded** by `EVILFLOWERS_MCP_MAX_BULK_ITEMS` (default 100), which keeps one
  call cheap and, more usefully, keeps a wrong call small enough to notice.

Three places where these are deliberately **stricter** than the equivalent REST endpoint:

1. `update_feed` checks `manage` on the destination catalog as well as the source. The REST
   `PUT /api/v1/feeds/{id}` checks only the source, so a manager of catalog A can push a feed
   into catalog B they do not manage.
2. `create_feed` / `update_feed` check both halves of the `(catalog, title)` /
   `(catalog, url_name)` uniqueness constraint, and `create_catalog` / `update_catalog` check
   `(creator, title)` as well as `url_name`. REST checks `url_name` only in both cases, so a
   duplicate title reaches the database and surfaces as a 500.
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
| `classify_collection` | `catalog` (required), `scheme`, `scope` |
| `catalog_overview` | — |

`organise_catalog` and `classify_collection` both instruct the model to survey, propose, and
**wait for approval** before calling any write tool. `classify_collection` encodes the whole
cataloguing sequence — resolve the catalog, read the existing vocabulary, import the missing
terms with `create_categories`, then page through `search_entries` filing batches with
`classify_entries` in `add` mode — and tells the model to leave anything it cannot place
unclassified and report it, rather than guess.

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
| `EVILFLOWERS_MCP_ALLOW_WRITE` | `1` | `0` removes every management tool from `tools/list` |
| `EVILFLOWERS_MCP_REQUIRE_AUTHENTICATION` | `0` | `1` refuses anonymous sessions with a 401 challenge |
| `EVILFLOWERS_MCP_AUTHENTICATION_SCHEMAS` | `Bearer,Basic` | Accepted auth schemes; narrow to `Bearer` to keep passwords out of agent configs |
| `EVILFLOWERS_MCP_DEFAULT_LIMIT` | `10` | Page size when the caller does not ask |
| `EVILFLOWERS_MCP_MAX_LIMIT` | `50` | Ceiling; below the REST one, because results cost context |
| `EVILFLOWERS_MCP_MAX_BULK_ITEMS` | `100` | Records one bulk write may touch |
| `EVILFLOWERS_MCP_SUMMARY_MAX_CHARS` | `600` | Summary truncation in search hits |
| `EVILFLOWERS_MCP_CONTENT_MAX_CHARS` | `4000` | Description truncation in `get_entry` |
| `EVILFLOWERS_MCP_MAX_REQUEST_BYTES` | `1048576` | Ceiling on one JSON-RPC request body |
| `EVILFLOWERS_MCP_UPLOAD_TTL` | `900` | Seconds an upload link stays valid |
| `EVILFLOWERS_MCP_UPLOAD_MAX_BYTES` | `209715200` | Largest file one upload link accepts; keep the proxy's body limit at least this high |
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

186 tests: transport and JSON-RPC conformance (`test_transport.py`, which asserts the
negotiation path touches no database at all), tool behaviour and read access control
(`test_tools.py`), feed and category management with their refusals (`test_management.py`),
catalog management, bulk classification and feed membership (`test_curation.py`),
authentication over both schemes plus RFC 9728 discovery (`test_authentication.py`), and the
resource / prompt / completion surfaces (`test_protocol_surfaces.py`).

`test_curation.py` carries two registry-driven sweeps: every `ToolAccess.WRITE` tool must refuse
an anonymous session, and every one must refuse a mere reader of the catalog. The second keeps a
fixture of well-formed arguments per tool and asserts it covers the whole write surface — so a
tool added later without a case fails the sweep rather than quietly escaping it.

## See also

- [IP-014](../proposals/posts/ip-014-model-context-protocol-server.md) — design rationale,
  alternatives, open review questions
- [Security](Security.md) — API keys, JWT, LDAP
- [Entries](Entries.md) — the underlying data model
- [Readium LCP Integration](Readium-LCP-Integration.md) — what the availability fields mean
