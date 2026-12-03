---
operation: POST /servers
title: Create a server
risk: write
idempotent: false
---

Makes an empty server, open only to its workspace, with the `serverId`, `slug` and address (`url`) it keeps. Deploy to it with `createUpload`, then `deploy`. To find a server that already exists, use `listServers` or `getServer`. A key must be one given every server. Needs `servers:write` and `deploys:write`.
