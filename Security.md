# Authentication

The server supports the [Basic](https://datatracker.ietf.org/doc/html/rfc7617) and [Bearer](https://datatracker.ietf.org/doc/html/rfc6750) HTTP authentication schemes. Always run behind TLS in production (`SECURE_SSL_REDIRECT=1`). OPDS 2.0 surfaces the same two flows through an [OPDS Authentication Document](OPDS-2.md#authentication) — Thorium and other LCP-capable readers discover the flows automatically.

## Basic

Example for username `user@evil_flowers` with password `douglas`.

```
Authorization: Basic dXNlckBldmlsX2Zsb3dlcnM6ZG91Z2xhcw==
```

## Bearer

You can choose from the two authentication flows (both of them uses [JWT](https://datatracker.ietf.org/doc/html/rfc7519) tokens):

- long-live (API keys - better for automated usage - plugins, bots),
- short-live (Access tokens - more suitable for the interactive usage - webpage etc.).

### Access Token

You can create short-live `5min` **access** token which can be renewed by **refresh** token which expires after `24h`.

#### Create access and refresh token

```shell
curl --request POST \
  --url http://127.0.0.1:8000/api/v1/token \
  --header 'Content-Type: application/json' \
  --data '{
	"username": "arthur.dent@example.com",
	"password": "admin"
}'
```

```json
{
	"response": {
		"access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJodHRwOi8vMTI3LjAuMC4xOjgwMDAiLCJzdWIiOiIwZDg3ZjZkOS00ZjExLTQwNmMtYTcxMi01OGM5YmYxNjk2ODIiLCJpYXQiOjE2NDQ2ODI3MTYsInR5cGUiOiJhY2Nlc3MiLCJleHAiOjE2NDQ2ODMwMTZ9.gaO-8fWFskOLLQYeF_DPQMqGuAyPjNXA-mkvyRjdXh-CAkjsiXLgbHjWsS8P39wX2sDorHVOGHfTcOt9wUcpkwYUeuJ4GYeYRx1sLr9QIcf3XuJMYOJaobQXgcB_oUsRA8mK83jJ9dBurKxL6kXao8HqYE5kprp4dKMTzQNcNjluPQQEqYkKkvIwLOCfgjANSwn5NrvslyBsiVaKPE04bWAzFWYgutLRyyYKOyFSYWUgh1wki3KEVuLl1_jh4gzX3FbZKlYq1bJp8PpDRK3GLnq7o_vtWJOsiMCFZATrFjdE4SnAneulTqMU0l2-TQ8_t8l9kIHN6M6iEH4hw1RFiA",
		"refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJodHRwOi8vMTI3LjAuMC4xOjgwMDAiLCJzdWIiOiIwZDg3ZjZkOS00ZjExLTQwNmMtYTcxMi01OGM5YmYxNjk2ODIiLCJpYXQiOjE2NDQ2ODI3MTYsInR5cGUiOiJyZWZyZXNoIiwianRpIjoiNDJiOGUxZjQtYjIwYi00YWYxLTk5YjQtZmIzZGVmNzA0MDZmIiwiZXhwIjoxNjQ0Njg4NzE2fQ.PmF7rA8W-OFPdpB2KDp4i1yDItpLmxVqKkT4--L090QurYXDHglvmvpwvv56Q9C1m0MCN-j063MlFsInrLSY3Wm164TAqUzmSlBNd4cDofpv9jeANGbezP2_jMH4DlJMeX2vkd7XaoTQTRIoAlBLJpMsuWUewXUnZbhUqqoK4KGDeWD7d-ulDLBylzWPdcF9ddSV6nhhktK2uIL0qMRH9O-OwHo2nxe7RFCZzsdl_mYNsI0j0Y61Ojfou02iSEa_CumiKqzgK1Xecx9nGPVvFebCfgdxoQjuulG4pWpnVyJWMVFbnOxvUuXbpXNIKPW9tdmPQdH_h86AXfzOmjLsZQ"
	}
}
```

#### Refresh access token

```shell
curl --request POST \
  --url http://127.0.0.1:8000/api/v1/token/refresh \
  --header 'Content-Type: application/json' \
  --data '{
	"refresh": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJodHRwOi8vMTI3LjAuMC4xOjgwMDAiLCJzdWIiOiIwZDg3ZjZkOS00ZjExLTQwNmMtYTcxMi01OGM5YmYxNjk2ODIiLCJpYXQiOjE2NDQ2ODI3MTYsInR5cGUiOiJyZWZyZXNoIiwianRpIjoiNDJiOGUxZjQtYjIwYi00YWYxLTk5YjQtZmIzZGVmNzA0MDZmIiwiZXhwIjoxNjQ0Njg4NzE2fQ.PmF7rA8W-OFPdpB2KDp4i1yDItpLmxVqKkT4--L090QurYXDHglvmvpwvv56Q9C1m0MCN-j063MlFsInrLSY3Wm164TAqUzmSlBNd4cDofpv9jeANGbezP2_jMH4DlJMeX2vkd7XaoTQTRIoAlBLJpMsuWUewXUnZbhUqqoK4KGDeWD7d-ulDLBylzWPdcF9ddSV6nhhktK2uIL0qMRH9O-OwHo2nxe7RFCZzsdl_mYNsI0j0Y61Ojfou02iSEa_CumiKqzgK1Xecx9nGPVvFebCfgdxoQjuulG4pWpnVyJWMVFbnOxvUuXbpXNIKPW9tdmPQdH_h86AXfzOmjLsZQ"
}'
```

```json
{
	"response": {
		"access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJodHRwOi8vMTI3LjAuMC4xOjgwMDAiLCJzdWIiOiIwZDg3ZjZkOS00ZjExLTQwNmMtYTcxMi01OGM5YmYxNjk2ODIiLCJpYXQiOjE2NDQ2ODI3MjQsInR5cGUiOiJhY2Nlc3MiLCJleHAiOjE2NDQ2ODMwMjR9.NvgY5A4q-M1XTD1pZHVmTpii2Jgmccstv0nrolqwje8ZNecMSSGksTbdD3m3k58QJ4OKq3CDZdaN3eUybIZxxx3f9Ovr2LqichGIjC13sFC6M0gV2lVggMF13QiiaqIPgGyR1svNHKdF8Li4AlNJJLWKEGiNtVfwAcTZ-nFNtMOlJKhWNfrwzjSMJioL-tyoxYI-UikkqF0OSaTinfaf6JNED2X5jEn0trUwWkRBkXKnAocDi7I4jVClwi4NDEkueT1RaTrXgo5fG4Gojw1d0ugWZsTcpau5PsC7Kvc7HRyxWyjpbgySwEUZF-um_tuT0vA9W-3gN-FvsHMXW-F7cA"
	}
}
```

### API Keys

You can create `POST /api/v1/api_keys` revocable long-live **API keys** with no expiration.

```shell
curl --request POST \
  --url http://127.0.0.1:8000/api/v1/api_keys \
  --header 'Authorization: Basic YXJ0aHVyLmRlbnRAZXhhbXBsZS5jb206YWRtaW4=' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "My API key"
}'
```

```json
{
	"response": {
		"id": "33b3e34a-23fe-4310-a161-9087d7afd258",
		"user_id": "d35ccc4b-5562-4011-9a64-101c1ea50b7e",
		"name": "My API key",
		"is_active": true,
		"last_seen_at": null,
		"created_at": "2022-02-12T15:52:56.730Z",
		"updated_at": "2022-02-12T15:52:56.730Z",
		"token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJodHRwOi8vMTI3LjAuMC4xOjgwMDAiLCJzdWIiOiJkMzVjY2M0Yi01NTYyLTQwMTEtOWE2NC0xMDFjMWVhNTBiN2UiLCJpYXQiOjE2NDQ2ODExNzYsInR5cGUiOiJhcGlfa2V5IiwianRpIjoiMzNiM2UzNGEtMjNmZS00MzEwLWExNjEtOTA4N2Q3YWZkMjU4In0.RlFOMB7R8WpsxLDQEqASC4JoQaAqMq0PtVBAb6OadfSHTCNawsSrva2DfIXwZPwSZsOE4DLAywbDFiy6y7NqZb32s9cr_s5wBcVGOpThjqLPRb86f5zwLkbq-5Bg8ILkgRF0EL5MGHbBTNsf_9pcS3UXOxZOSy5WTDoziUY6h74g3H9H2gCkVmravOBC9MzZs3bTdifbvnP-_O-kd3C5pU7AzTt2qZjIqUvU05l_TcZiaSbunUM3fBcWuB0Ga83WnbE0vHdsLXbT8nXTzjJtLMeMF5bgu7XzOykjbwbaJHtLrce1hX_whF_Ur87ugaCEFxAfH-sS0_IkP66Qqh33ug"
	}
}
```

# Authorization model

There is a m:n relationship between `User` and `Catalog` entities which is described using `UserCatalog` model which contain authorization `level` property which these possibly values:

- `read`: read-only access to **all** `Entry` objects inside of the `Catalog`,
- `write`: user can create and manage it's own `Entry` objects inside the `Catalog`
- `manage`: user can manage all `Entries` inside the `Catalog`

# JWT settings

JWT issuance is configured through the `SECURED_VIEW_*` family of settings (see [Settings — Authentication](Settings-&-Enumerations.md#authentication)):

| Setting | Default | Notes |
|---|---|---|
| `SECURED_VIEW_JWT_ALGORITHM` | `RS256` | Fixed; RS256 + JWK is the only supported configuration. |
| `SECURED_VIEW_JWK` | — | JSON-encoded JWK (required). |
| `SECURED_VIEW_JWT_ACCESS_TOKEN_EXPIRATION` | 5 minutes | Access-token lifetime. |
| `SECURED_VIEW_JWT_REFRESH_TOKEN_EXPIRATION` | 1440 minutes (24 h) | Refresh-token lifetime. Refresh-token `jti` is tracked in Redis (`evilflowers:refresh_token:{jti}`). |

# Authentication sources

Server currently supports two authentication sources which are configured in `auth_sources` database table:

- `database`: users from `users` database table,
- `ldap`: LDAPv3 compatible source.

## LDAP

Configuration is stored inside of the `auth_sources`.`content` database column. Example configuration is listed bellow. All groups and properties are mapped according to the LDAP server. **If you change values manually they will be overwritten on the next user login**.

```json
{
  "URI": "ldap://ldap.example.com",
  "FILTER": "(&(objectClass=user)(userPrincipalName={username}))",
  "BIND": "{username}",
  "ROOT_DN": "ou=EvilFlowers,dc=example,dc=com",
  "GROUP_MAP": {
    "CN=EvilFlowersAssistant,OU=EvilFlowers,DC=example,DC=com": "assistant"
  },
  "USER_ATTR_MAP": {
    "name": "givenName",
    "surname": "sn"
  },
  "SUPERADMIN_GROUP": "CN=EvilFlowersAdmin,OU=EvilFlowers,DC=example,DC=com",
  "CATALOGS": {
    "c606c64d-0bf1-4f2b-a760-f58683113096": "read"
  }
}
```

**Properties**:

- `URI`: server URI,
- `FILTER`: filter which is used to retrieve user profile from LDAP tree using his username,
- `BIND`: string used for LDAP [binding](https://www.python-ldap.org/en/python-ldap-3.4.2/reference/ldap.html#ldap.LDAPObject.bind),
- `ROOT_DN`: root DN,
- `GROUP_MAP`: mapping between LDAP groups and `auth_groups`,
- `USER_ATTR_MAP`: mapping between LDAP user and `users`,
- `SUPERADMIN_GROUP`: if LDAP user is member of this group, the `users.is_superadmin` is set to `true`.
- `CATALOGS`: dictionary of catalogs (key) with access mode (value) - creates records in `user_catalogs` table.
- `GROUP_ATTR` (optional, default `memberOf`): attribute **of the user entry** whose values are the user's groups.
- `PROXY_USER_DN`, `PROXY_USER_PASSWORD` (optional): service account. The user's DN is looked up with it, the
  password is checked by a bind as that DN, and the profile is read on the service account again.
- `GROUP_SEARCH` (optional): groups read from the **group entries**, see below.
- `SUPERADMIN_REVOKE` (optional, default `false`): see below.

Every group key is optional. A source without `GROUP_MAP` or `SUPERADMIN_GROUP` simply grants nothing.

### Groups kept on the group entry (`GROUP_SEARCH`)

Some directories have no `memberOf` overlay, and membership is stored only on the group entry, as
`groupOfNames`/`member` or `posixGroup`/`memberUid`. For those, add `GROUP_SEARCH`. At login the catalog
runs a subtree search of `BASE` with `FILTER` and takes the DNs of the matching entries as the user's groups.
Only DNs are requested, no attributes.

```json
"GROUP_SEARCH": {
  "BASE": "ou=Groups,dc=ku,dc=sk",
  "FILTER": "(&(objectClass=groupOfNames)(member={user_dn}))"
}
```

```json
"GROUP_SEARCH": {
  "BASE": "ou=Groups,dc=example,dc=com",
  "FILTER": "(&(objectClass=posixGroup)(memberUid={username}))"
}
```

- **Placeholders:** `{user_dn}` is the user's DN, from the profile entry or, in proxy mode, from the DN lookup.
  `{username}` is the login name. Both are escaped (`ldap.filter.escape_filter_chars`).
- **Connection:** the search runs on the connection already bound for the profile search. That is the service
  account in proxy mode and the user in direct mode, so the bound identity must be allowed to read the groups.
- **Which groups count:** the user's groups are the union of the `GROUP_ATTR` values and the found group DNs.
  `GROUP_MAP` and `SUPERADMIN_GROUP` are applied to both.
- **Matching:** `GROUP_ATTR` values match `GROUP_MAP` keys and `SUPERADMIN_GROUP` exactly, as before. Found
  group DNs match ignoring case and spacing, so `CN=Admins, DC=SK` matches `cn=admins,dc=sk`.
- **Failures:** if the search fails (directory error, timeout, a `GROUP_SEARCH` without `BASE`/`FILTER`, an
  unknown placeholder), the failure is logged as a warning and the login continues with the `GROUP_ATTR`
  groups only.
- **Tracing:** the search appears as an `ldap search` CLIENT span with `evilflowers.ldap.purpose=groups` and
  the number of groups found in `evilflowers.ldap.groups`. Group DNs are never recorded.
- **Login-time only:** the nightly `sync_ldap_profiles` never searches groups and never changes roles.

Without `GROUP_SEARCH`, nothing changes.

### Revoking superuser (`SUPERADMIN_REVOKE`)

By default a login only ever **grants** superuser: someone removed from `SUPERADMIN_GROUP` keeps the flag, and
a superuser promoted by hand is never demoted. With `"SUPERADMIN_REVOKE": true`, a login whose groups do not
contain `SUPERADMIN_GROUP` clears `is_superuser`. It never revokes:

- when `SUPERADMIN_GROUP` is not set;
- when the `GROUP_SEARCH` lookup failed, so a directory outage never demotes an administrator.

Turn it on only when every superuser of the source is meant to come from the directory.

# LCP passphrase

For Readium-protected entries every user must additionally configure an **LCP passphrase** on their profile (`PUT /api/v1/users/{id}` with `lcp_passphrase` / `lcp_passphrase_hint`). The server stores only the SHA-256 hash (uppercase hex), which is embedded in every `.lcpl` license issued to the user. See [Readium LCP Client Integration — Passphrase setup](Readium-LCP-Client-Integration.md#passphrase-setup) for the end-to-end flow.

---
Full HTTP examples are available in the [Insomnia collection](https://insomnia.rest/run/?label=EvilFlowers%20Catalog&uri=https%3A%2F%2Fraw.githubusercontent.com%2FEvilFlowersCatalog%2FEvilFlowersCatalog%2Fmaster%2Fdocs%2FInsomniaCollection.json) and the auto-generated [OpenAPI specification](https://elvira.digital/EvilFlowersCatalog/).