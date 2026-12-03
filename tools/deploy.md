---
operation: POST /servers/{serverId}/deploys
title: Deploy uploaded files
risk: write
idempotent: false
---

A deploy's second step: deploys the files at `sourceKey` and answers with the deploy, queued. Follow it with `getDeploy` until it settles. To build what's live again without new files use `redeploy`; to go back to an earlier deploy, `restoreDeploy`. It's held for an owner or admin whenever the same person's deploy from the CLI would be. On a server linked to a repository, the next push to its default branch replaces it. Needs `deploys:write`.
