---
operation: POST /servers/{serverId}/secrets/{name}/remove
title: Remove a secret
risk: delete
idempotent: true
---

Removes one of the server's secrets, from what's running too. Its value can't be read back, so it is gone for good: putting it back with `setSecret` needs the value again. `listSecrets` gives the names a server has. Removing one it doesn't have changes nothing. `live` says what production did, as for `setSecret`. On a public server, or one open to its API's users, a key is refused, as for `setSecret`. Needs `secrets:write`.
