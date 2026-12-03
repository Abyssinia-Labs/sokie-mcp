---
operation: POST /servers/{serverId}/uploads
title: Get an upload URL
risk: write
idempotent: false
---

A deploy's first step, for deploying new files: to build what's live again use `redeploy`, and to go back to an earlier deploy `restoreDeploy`. PUT the server's folder to `url` as one JSON object of each file's path and text, `{"files": {"sokie.json": "…", "openapi.yaml": "…"}}`, exactly `bytes` long. Then send `key` to `deploy` as `sourceKey`. Needs `deploys:write`.
