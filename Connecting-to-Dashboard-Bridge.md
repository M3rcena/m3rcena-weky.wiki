# 🌐 Connecting @m3rcena/weky to a Web Dashboard Bridge

`@m3rcena/weky` is designed from the ground up to support **crossplay** between Discord and external Web Dashboards (built in React, Vue, Next.js, or vanilla JavaScript).

---

## 🏗️ Architecture

```
┌─────────────────────────┐             ┌─────────────────────────┐
│     Discord Channel     │             │      Web Dashboard      │
│  (Buttons & Components) │             │ (Canvas / HTML5 / React)│
└────────────┬────────────┘             └────────────┬────────────┘
             │                                       │
             ▼                                       ▼
┌─────────────────────────┐             ┌─────────────────────────┐
│      WekyManager        │             │   Bridge WebSocket/REST │
│   (Discord.js Bot)      │             │     Gateway Client      │
└────────────┬────────────┘             └────────────┬────────────┘
             │                                       │
             └───────────────────┬───────────────────┘
                                 ▼
                     ┌───────────────────────┐
                     │      WekyBridge       │
                     │  (Headless Orchestrator)
                     └───────────────────────┘
```

---

## 🔌 Attaching to `@m3rcena/bridge`

Pass your shared bridge instance to `WekyManager` upon initialization:

```typescript
import { Client } from "discord.js";
import { WekyManager } from "@m3rcena/weky";
import { M3rcenaBridge } from "@m3rcena/bridge";

const bridge = new M3rcenaBridge();

// Pattern A: Initialize Weky with bridge connection in constructor
export const weky = new WekyManager(client, {
  bridge,
  embedColor: "#5865F2",
});

// Pattern B: Or mount directly via fluent bridge.use()
// bridge.use(weky);
```

When connected:
1. `WekyBridgeRouter` mounts itself at `/api/weky`.
2. All game moves made on Discord broadcast their updated state over WebSockets in real time.
3. Moves dispatched from web dashboards mutate Discord match messages automatically.

---

## 📡 REST API Gateway for Web Developers (`/api/weky`)

When mounted to a bridge server, web developers can use the following endpoints:

| Endpoint | Method | Purpose |
| :--- | :---: | :--- |
| `/api/weky/games` | `GET` | List available games, rules, player limits, and control schemes. |
| `/api/weky/games/start` | `POST` | Spawn a headless game session (`{ game: "2048", playerId: "..." }`). |
| `/api/weky/games/action` | `POST` | Dispatch a move from the dashboard (`{ sessionId, action, payload }`). |
| `/api/weky/games/:sessionId` | `GET` | Retrieve the live session state tree. |
| `/api/weky/cards/render` | `GET` | Generate an on-demand high-resolution PNG image card for any game. |

---

## 🎨 Rendering Custom Dashboards

Because the engine state is completely decoupled:
- **Option A**: Build your own custom HTML/CSS board using the JSON state from `/api/weky/games/:sessionId`.
- **Option B**: Display pre-rendered canvas card images from `GET /api/weky/cards/render?card=2048&score=...`.
