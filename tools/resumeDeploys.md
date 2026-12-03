---
operation: POST /servers/{serverId}/resume
title: Follow the default branch again
risk: write
---

After a restore on a server linked to a repository: production follows the default branch again and its newest commit deploys. `pin` on getServer says whether production is held on a restore. A server that isn't answers `NOT_PINNED`. To start a paused server answering again, use `resumeServer` instead. Needs `deploys:write`.
