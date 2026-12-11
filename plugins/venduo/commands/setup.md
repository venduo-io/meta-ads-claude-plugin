---
description: Set up or refresh this workspace's Venduo brain with the user, one area or all of it. It writes to the Venduo brain only what the user accepts, and never to Meta.
---
Set up or refresh this workspace's Venduo brain with the user. If they named an area with this command (company, products, ICPs, messaging, brand, vocabulary), work on that area only; if they named none, cover the whole brain.

1. Call get_workspace_brain with pluginVersion: "1.0.15", once per chat.
2. Read venduo://reference/brain-setup with Venduo's read_resource tool and follow it from its first step. Read it even if you believe you know the method: Venduo updates it, and this command does not carry it. If it cannot be read, say so and stop.
3. Write only through write_workspace_brain, and only facts with a named source whose text the user saw and accepted in this chat. Change nothing on Meta.
