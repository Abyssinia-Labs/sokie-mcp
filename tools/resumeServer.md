---
operation: POST /servers/{serverId}/unpause
title: Resume a server
risk: write
---

Starts a server paused with `pauseServer` answering again. `active` on getServer says whether it's running. A server past its plan's server limit stays paused and answers `PLAN_LIMIT_SERVERS`. After a restore, following the default branch again is `resumeDeploys`. Needs `servers:write`.
