# Authentication

Server supports [Basic](https://datatracker.ietf.org/doc/html/rfc7617) and [Bearer](https://datatracker.ietf.org/doc/html/rfc6750) HTTP authentication schemes. We strongly advice you to use encrypted (HTTPS) communication.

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

You can create short-live `5min` **access** which can be renewed by **refresh** token which expires after `24h`.

### API Keys

You can create `POST /api/v1/api_keys` revocable long-live **API keys** with no expiration.

# Authorization model

There is a m:n relationship between `User` and `Catalog` entities which is described using `UserCatalog` model which contain authorization `level` property which these possibly values:

- `read`: read-only access to **all** `Entry` objects inside of the `Catalog`,
- `write`: user can create and manage it's own `Entry` objects inside the `Catalog`
- `manage`: 

---
Full HTTP examples are present in the [Insomnia collection](https://insomnia.rest/run/?label=EvilFlowers%20Catalog&uri=https%3A%2F%2Fgithub.com%2FEvilFlowersCatalog%2FEvilFlowersCatalog%2Fblob%2Fmaster%2Fdocs%2FInsomnia_EvilFlowers.json)