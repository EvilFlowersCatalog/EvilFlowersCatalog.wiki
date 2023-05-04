# Redis keys

- `evilflowers:popularity:<entry_uuid>`: HyperLogLog (check [Entries - Popularity](https://github.com/EvilFlowersCatalog/EvilFlowersCatalog/wiki/Entries#popularity)): 
- `evilflowers:refresh_token:<refresh_token>`: Key with expiration

# Permissions

- `core.add_user`: create new user
- `core.view_user`: list other users than self
- `core.change_user`: edit other users than self
- `core.delete_user`: delete other users
- `core.add_catalog`: create new catalog
- `core.add_apikey`: create API key (long-live access token without expiration)