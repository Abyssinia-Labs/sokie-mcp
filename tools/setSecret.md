---
operation: POST /servers/{serverId}/secrets/{name}
title: Set a secret
risk: write
---

Sets one of the server's secrets, and hands it to what's running. Setting a name it already has replaces the old value, which can't be read back. `listSecrets` gives the names a server has; `removeSecret` takes one away. The value is never returned or logged. `live` is `updated` when production has it now, `not_deployed` when nothing is deployed yet, and `failed` when production couldn't take it now: its next deploy will. On a public server, or one open to its API's users, a key is refused: a person sets it in the app or with `sokie`. Needs `secrets:write`.
