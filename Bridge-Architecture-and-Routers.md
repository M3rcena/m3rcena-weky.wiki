# 🌐 @m3rcena/bridge Architecture & Dynamic Package Routers

`@m3rcena/bridge` is the universal cross-platform gateway connecting Discord bots, headless microservices, and web dashboards with unified state synchronization, presence tracking, and targeted browser sound cues.

---

## 🏛️ 1. Decoupled Architecture

Instead of hardcoding route handlers or coupling game logic to Discord messages, the Bridge uses an **inversion-of-control** model:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            M3rcenaBridge                                    │
│   • Central Session Store (Active game matches, state trees, players)       │
│   • Client Presence Registry (Track which users are browsing the dashboard) │
│   • Scoped Audio Synthesizer (Dispatch sound cues to specific users)        │
│   • Dynamic Package Routers Registry (mountPackage)                         │
└───────────────▲─────────────────────────────────────────────▲───────────────┘
                │                                             │
      mountPackage(router)                          mountPackage(router)
                │                                             │
┌───────────────┴──────────────┐               ┌──────────────┴──────────────┐
│       WekyBridgeRouter       │               │       EcoBridgeRouter       │
│      Mounted at /api/weky    │               │      Mounted at /api/eco    │
│  • /games                    │               │  • /account/:userId         │
│  • /games/start              │               │  • /vault/upgrade           │
│  • /games/action             │               │  • /loans/apply             │
│  • /cards/render             │               │  • /cards/debit/:userId     │
└──────────────────────────────┘               └─────────────────────────────┘
```

---

## 🔌 2. The `BridgePackageRouter` Interface

Any package can create a router and attach its REST routes directly to the bridge:

```typescript
import { BridgePackageRouter, BridgeRequest, BridgeResponse } from "@m3rcena/bridge";

export class CustomPackageRouter implements BridgePackageRouter {
  public name = "custom";
  public basePath = "/api/custom";

  public async handleRequest(req: BridgeRequest): Promise<BridgeResponse | null> {
    const path = req.subPath;
    const method = req.method;

    if (path === "/status" && method === "GET") {
      return {
        status: 200,
        body: { ok: true, uptime: process.uptime() },
      };
    }

    return null; // Not handled by this router
  }
}

// Mount the package into bridge
bridge.mountPackage(new CustomPackageRouter());
```

---

## ⚙️ 3. Request Dispatching & Middleware

The bridge can dispatch incoming HTTP requests using `dispatchHttpRequest` or by generating standard middleware for Express, Connect, Fastify, or Node's `http.createServer`:

### Using `bridge.dispatchHttpRequest(req)`:
```typescript
const bridgeRes = await bridge.dispatchHttpRequest({
  method: "GET",
  url: req.url,
  path: pathname,
  subPath: pathname,
  params: {},
  query: queryObj,
  headers: req.headers,
  body: req.body,
});

if (bridgeRes) {
  res.writeHead(bridgeRes.status, bridgeRes.headers);
  if (bridgeRes.isBuffer) {
    res.end(bridgeRes.body);
  } else {
    res.end(JSON.stringify(bridgeRes.body));
  }
}
```

### Using `bridge.createMiddleware()`:
```typescript
import express from "express";

const app = express();
app.use(express.json());

// Mount bridge package routes automatically
app.use(bridge.createMiddleware());
```
