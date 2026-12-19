---
description: Build Venduo's report on this ad account, the first one too. Where little is enriched yet, it builds what it can and offers an enrichment scope. It writes to Venduo only an enrichment scope the user accepts, and never to Meta; it schedules nothing.
---
Build Venduo's report on this ad account; on a new account it is the first report. Where little is enriched yet, the report draws what it can and your reply after it offers an enrichment scope. If the user named a campaign (by name or id) or an ad set with this command, the method says what the report covers for it; if they named nothing, the method decides the scope.

1. Call get_workspace_brain with pluginVersion: "1.0.17", once per chat.
2. Read venduo://reference/report with Venduo's read_resource tool and follow it. Read it even if you believe you know the method: Venduo updates it, and this command does not carry it. If it cannot be read, say so and stop.
3. Schedule nothing, and save nothing in Venduo but an enrichment scope, through write_workspace_brain and only on the user's yes. Change nothing on Meta.
