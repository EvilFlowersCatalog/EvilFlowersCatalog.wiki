# OPDS 2.0 Server

EvilFlowers Catalog implements an [OPDS 2.0](https://drafts.opds.io/opds-2.0) server with native [Readium LCP](https://readium.org/lcp-specs/) borrowing support. All feeds are JSON-based and compatible with Thorium Reader, Aldiko Next, and other Readium-based reading applications.

Implemented as part of [IP-001](../proposals/posts/ip-001-lcp-opds2-integration.md).

## Table of Contents

- [Architecture](#architecture)
- [Endpoints](#endpoints)
- [Catalog Feed](#catalog-feed)
- [Publication Feeds](#publication-feeds)
- [Navigation](#navigation)
- [Search](#search)
- [Shelf](#shelf)
- [Borrowing Workflow](#borrowing-workflow)
- [Authentication](#authentication)
- [Pydantic Schema Layer](#pydantic-schema-layer)
- [Configuration](#configuration)

---

## Architecture

```mermaid
graph TD
    subgraph "Reading App"
        A[OPDS 2.0 Client<br/>Thorium / Aldiko]
    end

    subgraph "EvilFlowers Catalog"
        subgraph "OPDS 2.0  /opds/v2/"
            C[CatalogView]
            D[PublicationFeedView]
            E[PublicationDetailView]
            F[SearchView]
            G[ShelfView]
            H[BorrowView / ReturnView / RenewView]
            I[AuthenticationDocumentView]
        end

        subgraph "Services"
            J[FeedBuilder]
            K[ManifestBuilder]
        end

        subgraph "Schema Layer  Pydantic"
            L["RWPM Models<br/>(Metadata, Link, Publication, ...)"]
            M["OPDS Models<br/>(OpdsFeed, Availability, ...)"]
        end

        subgraph "Readium LCP  /readium/v1/"
            N[License Gateway .lcpl]
            O[LSD Proxy]
            P[Hint Page]
            Q[Manifest Endpoint]
        end
    end

    A -->|Browse| C
    A -->|List Publications| D
    A -->|View Details| E
    A -->|Search| F
    A -->|My Loans| G
    A -->|Borrow / Return| H
    A -->|Auth| I
    A -->|Download License| N
    A -->|Device Register / Return / Renew| O

    C --> J
    D --> J
    E --> K
    H --> K

    J --> L
    J --> M
    K --> L
```

### Content Types

| Content-Type | Used By |
|---|---|
| `application/opds+json` | All OPDS 2.0 feed endpoints |
| `application/webpub+json` | Readium Web Publication Manifest endpoints |
| `application/opds-authentication+json` | Authentication Document |
| `application/vnd.readium.lcp.license.v1.0+json` | LCP license files (.lcpl) |

---

## Endpoints

All OPDS 2.0 endpoints are mounted under `/opds/v2/`.

### Catalog Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/opds/v2/auth` | No | OPDS Authentication Document |
| GET | `/opds/v2/{catalog}/` | Catalog | Root catalog feed (navigation) |
| GET | `/opds/v2/{catalog}/publications` | Catalog | Paginated publication feed |
| GET | `/opds/v2/{catalog}/publications/{id}` | Catalog | Single publication with metadata |
| GET | `/opds/v2/{catalog}/publications/{id}/manifest.json` | Catalog | RWPM manifest |
| GET | `/opds/v2/{catalog}/new` | Catalog | Latest publications |
| GET | `/opds/v2/{catalog}/popular` | Catalog | Popular publications |
| GET | `/opds/v2/{catalog}/navigation` | Catalog | Custom feed navigation |
| GET | `/opds/v2/{catalog}/feed/{name}` | Catalog | Custom feed content |
| GET | `/opds/v2/{catalog}/search?query=...` | Catalog | Full-text search |
| GET | `/opds/v2/{catalog}/shelf` | Bearer | User's active loans |
| POST | `/opds/v2/{catalog}/publications/{id}/borrow` | Bearer | Borrow a publication |
| POST | `/opds/v2/{catalog}/publications/{id}/return` | Bearer | Return a loan |
| POST | `/opds/v2/{catalog}/publications/{id}/renew` | Bearer | Renew a loan |

**Auth column key:**
- **No** - No authentication required
- **Catalog** - Public catalogs: no auth. Private catalogs: Basic or Bearer required
- **Bearer** - Authenticated user required (Basic or Bearer)

### Query Parameters

**Pagination** (on publication feeds):

| Parameter | Default | Description |
|---|---|---|
| `page` | `1` | Page number |
| `per_page` | `50` | Items per page (max: `100`) |

**Search** (on `/search`):

All [EntryFilter](../catalog-wiki/Entries.md) parameters are supported: `query`, `title`, `author`, `category_term`, `language_code`, `published_at__gte`, `published_at__lte`, etc.

---

## Catalog Feed

`GET /opds/v2/{catalog_name}/`

The root catalog feed returns a **navigation feed** with links to all available sub-feeds. This is the entry point Thorium Reader uses when you add a new OPDS catalog.

```mermaid
graph LR
    A[Root Feed] --> B[All Publications]
    A --> C[New Publications]
    A --> D[Popular]
    A --> E[My Shelf]
    A --> F[Custom Feeds...]
    A --> G["Search (templated)"]
```

The root feed includes:
- **Navigation entries** for each built-in feed (new, popular, shelf) and each custom feed in the catalog
- **Self link** pointing back to the root feed
- **Search link** with a URI template (`{?query}`) for full-text search
- **Auth link** to the Authentication Document (if user is not authenticated)

---

## Publication Feeds

### All Publications

`GET /opds/v2/{catalog_name}/publications`

Returns a paginated feed of all publications in the catalog, ordered by creation date (newest first). Each publication includes full metadata, cover images, and acquisition links.

### Publication Detail

`GET /opds/v2/{catalog_name}/publications/{entry_id}`

Returns a single publication object with:
- Full RWPM metadata (title, author, publisher, language, description, subjects, identifiers)
- Cover and thumbnail image links
- Acquisition links with availability information (for readium-enabled entries)
- Self link

### Publication Manifest

`GET /opds/v2/{catalog_name}/publications/{entry_id}/manifest.json`

Returns a standalone [Readium Web Publication Manifest](https://readium.org/webpub-manifest/) (RWPM). This is what LCP readers use to understand the publication structure. Includes `reading_order` with links to the actual content files.

### Acquisition Links

For **readium-enabled publications**, the acquisition link includes the full borrowing metadata:

- **`rel`**: `http://opds-spec.org/acquisition/borrow`
- **`type`**: `application/vnd.readium.lcp.license.v1.0+json`
- **`properties.availability`**: `available` or `unavailable` (based on encryption readiness and concurrent license slots)
- **`properties.copies`**: `total` (max concurrent) and `available` (remaining slots)
- **`properties.indirectAcquisition`**: The final content type (e.g., `application/epub+zip`)

For **non-readium publications**, standard acquisition or open-access links are generated pointing directly to the content files.

---

## Navigation

### Navigation Feed

`GET /opds/v2/{catalog_name}/navigation`

Lists all top-level custom feeds as navigation entries. Child feeds are resolved when you navigate into a navigation-type feed.

### Custom Feeds

`GET /opds/v2/{catalog_name}/feed/{feed_name}`

Serves the content of a custom feed. Behavior depends on the feed's `kind`:

- **`acquisition`**: Returns a publication feed with the entries assigned to this feed
- **`navigation`**: Returns a navigation feed with child feeds as entries

### New / Popular

`GET /opds/v2/{catalog_name}/new` and `GET /opds/v2/{catalog_name}/popular`

Shortcut feeds with pre-defined ordering: `-created_at` for new, `-popularity` for popular.

---

## Search

`GET /opds/v2/{catalog_name}/search?query={term}`

Uses the existing `EntryFilter` from the REST API. Supports all filter parameters.

The search link in the catalog root feed uses a URI template:

```
/opds/v2/{catalog}/search{?query}
```

Thorium Reader fills in the `query` parameter from the search box.

---

## Shelf

`GET /opds/v2/{catalog_name}/shelf`

**Requires authentication.** Returns the authenticated user's active loans (licenses in `READY` or `ACTIVE` state) as a publication feed. Each publication includes a direct link to download the `.lcpl` license file.

---

## Borrowing Workflow

```mermaid
sequenceDiagram
    participant App as Reading App
    participant OPDS as OPDS 2.0 Server
    participant LCP as Readium LCP
    participant LSD as LSD Proxy

    App->>OPDS: GET /opds/v2/{catalog}/
    OPDS-->>App: Catalog feed with navigation

    App->>OPDS: GET /opds/v2/{catalog}/publications
    OPDS-->>App: Publications with availability info

    Note over App: User taps Borrow

    App->>OPDS: POST /opds/v2/{catalog}/publications/{id}/borrow
    Note over OPDS: Validates passphrase hash on profile<br/>Creates license via LicenseService<br/>Registers with LCP License Server
    OPDS-->>App: Publication with .lcpl download link

    App->>LCP: GET /readium/v1/licenses/{id}.lcpl
    LCP-->>App: LCP License file

    App->>LCP: GET /readium/v1/content/{content_id}
    LCP-->>App: Encrypted EPUB/PDF

    App->>LSD: POST /readium/v1/licenses/{id}/register
    LSD-->>App: Status Document (status: active)

    Note over App: User enters passphrase and reads

    App->>LSD: PUT /readium/v1/licenses/{id}/return
    LSD-->>App: Status Document (status: returned)
```

### Borrow

`POST /opds/v2/{catalog_name}/publications/{entry_id}/borrow`

**Prerequisites:**
1. User must be authenticated
2. User must have `lcp_passphrase_hash` set on their profile (set via `PUT /api/v1/profile` or admin)
3. Entry must have `readium_enabled=True` in its config
4. At least one available slot (based on `readium_amount` concurrent license limit)
5. Acquisition must be encrypted and registered with the LCP Server

**Process:**
1. Validates the user's `lcp_passphrase_hash` exists (returns HTTP 400 if missing)
2. Calls `LicenseService.create_license()` with the global default borrow duration
3. LicenseService generates the license on the LCP License Server
4. LicenseService registers the license with the LCP Status Server
5. Returns the publication with a direct `.lcpl` download link

**Duration:** Controlled by `EVILFLOWERS_READIUM_DEFAULT_BORROW_DURATION_DAYS` (default: 14 days).

### Return

`POST /opds/v2/{catalog_name}/publications/{entry_id}/return`

Returns the active loan immediately. Sets `expires_at` to now and updates the LCP License Server.

### Renew

`POST /opds/v2/{catalog_name}/publications/{entry_id}/renew`

Extends the loan by the default duration from the current expiration date.

---

## Authentication

### OPDS Authentication Document

`GET /opds/v2/auth`

Returns an [OPDS Authentication Document 1.0](https://drafts.opds.io/authentication-for-opds-1.0) describing the available authentication methods. Reading apps use this to present login UI.

Two authentication flows are advertised:

1. **HTTP Basic** (`http://opds-spec.org/auth/basic`) - Username and password sent in the `Authorization` header
2. **Bearer Token** (`http://opds-spec.org/auth/bearer`) - JWT access token obtained from `POST /api/v1/token`

### How Authentication Works in Thorium

1. Thorium discovers the auth document via the catalog's auth link
2. Thorium shows a login dialog (username + password fields)
3. User enters credentials
4. Thorium uses HTTP Basic authentication for subsequent requests
5. For borrowing operations, Thorium sends the Basic auth header with each request

See the [Thorium Reader Setup Guide](../readium/thorium-setup-guide.md) for step-by-step instructions.

---

## Pydantic Schema Layer

All OPDS 2.0 and RWPM data structures are implemented as Pydantic v2 models in `apps/opds2/schema/`.

### RWPM Models (`apps/opds2/schema/rwpm/`)

| Model | File | Description |
|---|---|---|
| `Link` | `link.py` | Universal link object with `rel`, `href`, `type`, `properties`, `children` |
| `Properties` | `link.py` | Acquisition properties: `availability`, `copies`, `indirectAcquisition` |
| `Contributor` | `contributor.py` | Author/publisher/translator with `name`, `sortAs`, `role`, `position` |
| `Subject` | `subject.py` | Category/classification with `name`, `scheme`, `code` |
| `BelongsTo` | `belongs_to.py` | Series/collection membership |
| `Metadata` | `metadata.py` | Full publication metadata (title, author, language, publisher, description, etc.) |
| `Publication` | `publication.py` | Complete RWPM document: metadata + links + reading order + resources |

### OPDS 2.0 Models (`apps/opds2/schema/opds/`)

| Model | File | Description |
|---|---|---|
| `OpdsFeed` | `feed.py` | Top-level feed: metadata + links + navigation/publications/groups/facets |
| `NavigationEntry` | `navigation.py` | Navigation link: `href`, `title`, `type`, `rel` |
| `Availability` | `availability.py` | Borrow state: `available`, `unavailable`, `reserved` + date range |
| `Copies` | `availability.py` | Concurrent license info: `total`, `available` |
| `Price` | `price.py` | Price with `currency` (ISO 4217) and `value` |
| `Facet` | `facet.py` | Search facet with metadata and links |
| `Group` | `group.py` | Publication/navigation grouping |
| `AuthenticationDocument` | `authentication.py` | OPDS Authentication Document 1.0 |
| `AuthenticationFlow` | `authentication.py` | Single auth method (basic, bearer) |

### LCP Models (`apps/opds2/schema/lcp/`)

| Model | File | Description |
|---|---|---|
| `LcpLicense` | `license.py` | Typed LCP License document (id, issued, provider, encryption, links, rights) |
| `ReadiumLcpStatusDocument` | `status.py` | License Status Document (status, events, links) |

### JSON Serialization

All models use `model_dump(exclude_none=True, by_alias=True)` for clean JSON output. Aliases handle the Python-to-JSON naming convention mapping:

| Python Field | JSON Key | Defined In |
|---|---|---|
| `sort_as` | `sortAs` | `Contributor`, `Metadata` |
| `number_of_pages` | `numberOfPages` | `Metadata` |
| `belongs_to` | `belongsTo` | `Metadata` |
| `indirect_acquisition` | `indirectAcquisition` | `Properties` |
| `number_of_items` | `numberOfItems` | `Facet`, `Properties` |
| `reading_order` | `readingOrder` | `Publication` |

### Services

| Service | File | Description |
|---|---|---|
| `ManifestBuilder` | `services/manifest_builder.py` | Converts `Entry` model to RWPM `Publication`. Handles metadata mapping, acquisition links with availability, cover images |
| `FeedBuilder` | `services/feed_builder.py` | Builds `OpdsFeed` objects for catalog/publication/navigation/search/shelf feeds with pagination |

### Entry to Metadata Mapping

`ManifestBuilder.build_metadata()` maps Django `Entry` fields to RWPM `Metadata`:

| Entry Field | RWPM Field | Transformation |
|---|---|---|
| `title` | `title` | Direct |
| `summary` | `description` | Direct |
| `publisher` | `publisher` | Wrapped as `Contributor(name=...)` |
| `published_at` | `published` | `str(partial_date)` |
| `language.alpha2` | `language` | `["en"]` (BCP 47 list) |
| `entry_authors` | `author` | `Contributor` with `name`, `sortAs`, `position` |
| `categories` | `subject` | `Subject` with `name`, `scheme`, `code` |
| `identifiers["isbn"]` | `identifier` | `urn:isbn:{value}` |
| `identifiers["doi"]` | `identifier` | `https://doi.org/{value}` |
| `image` | `images` (link) | Cover link with `rel: http://opds-spec.org/image` |
| `thumbnail` | `images` (link) | Thumbnail link with `rel: http://opds-spec.org/image/thumbnail` |

---

## Configuration

### Settings

| Setting | Default | Env Variable | Description |
|---|---|---|---|
| `EVILFLOWERS_OPDS2_PAGE_SIZE` | `50` | `EVILFLOWERS_OPDS2_PAGE_SIZE` | Default publications per page |
| `EVILFLOWERS_OPDS2_MAX_PAGE_SIZE` | `100` | `EVILFLOWERS_OPDS2_MAX_PAGE_SIZE` | Maximum allowed page size |
| `EVILFLOWERS_READIUM_DEFAULT_BORROW_DURATION_DAYS` | `14` | `EVILFLOWERS_READIUM_DEFAULT_BORROW_DURATION_DAYS` | Default loan duration in days |

### LCP Server Configuration

For the borrowing workflow to function end-to-end, the LCP Server's `config.yaml` must point link URLs back to the EvilFlowers server:

```yaml
# LCP License Server config.yaml
lsd:
  public_base_url: "https://your-catalog.example.com/readium/v1"

# LCP Status Server config.yaml  
license_link_url: "https://your-catalog.example.com/readium/v1/licenses/{license_id}.lcpl"
```

The LSD (License Status Server) must **not** be publicly accessible. All reading app traffic goes through the EvilFlowers proxy at `/readium/v1/licenses/{id}/status|register|return|renew`.

---

## Related Documentation

- [Readium LCP Integration](Readium-LCP-Integration.md) - LCP architecture, services, encryption workflow
- [Readium LCP Deployment](Readium-LCP-Deployment.md) - Docker Compose setup for LCP servers
- [Security](Security.md) - Authentication methods (Basic, Bearer JWT)
- [Thorium Reader Setup Guide](../readium/thorium-setup-guide.md) - Step-by-step guide for end users
- [IP-001 Proposal](../proposals/posts/ip-001-lcp-opds2-integration.md) - Design document for this implementation
