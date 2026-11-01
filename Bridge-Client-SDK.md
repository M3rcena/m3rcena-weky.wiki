# 💻 @m3rcena/bridge Client SDK Reference

The `@m3rcena/bridge/client` package provides an isomorphic client SDK for interacting with the bridge from web dashboards, React apps, Vue apps, or Node.js microservices.

---

## 📥 Installation

```bash
npm install @m3rcena/bridge
```

---

## 🚀 Quickstart in Vanilla JavaScript / Browser

```typescript
import { BridgeClient } from "@m3rcena/bridge/client";

const client = new BridgeClient({
  url: "ws://localhost:3001/bridge",
  secretToken: "your_bridge_secret",
  autoReconnect: true,
  enableAudio: true,                // Automatically plays synthesized Web Audio cues
});

// 1. Connect
await client.connect();

// 2. Set Current User Presence
client.setPresence("123456789", "d4rk.s0ul");

// 3. Listen to Live Game Moves
client.onSession("games", (session) => {
  console.log(`Live Game Update: ${session.game} | Turn: ${session.currentTurnId}`);
});

// 4. Listen to Financial Changes
client.onAction("economy", (action) => {
  console.log(`Financial Action: ${action.action} by ${action.playerId}`);
});

// 5. Dispatch a Move from the Web Dashboard to Discord
await client.dispatchAction({
  module: "games",
  sessionId: "session_123",
  action: "move",
  playerId: "123456789",
  payload: { cellIndex: 4 },
});
```

---

## ⚛️ React Integration Example (`useBridgeSession`)

```tsx
import React, { useEffect, useState } from "react";
import { BridgeClient } from "@m3rcena/bridge/client";

const bridge = new BridgeClient({ url: "ws://localhost:3001/bridge" });

export function LiveMatchArena({ sessionId }: { sessionId: string }) {
  const [session, setSession] = useState<any>(null);

  useEffect(() => {
    bridge.subscribeSession(sessionId);

    const unsubscribe = bridge.onSessionUpdated((updated) => {
      if (updated.id === sessionId) {
        setSession(updated);
      }
    });

    return () => {
      unsubscribe();
      bridge.unsubscribeSession(sessionId);
    };
  }, [sessionId]);

  if (!session) return <div>Waiting for Discord match...</div>;

  return (
    <div className="arena">
      <h2>{session.game.toUpperCase()} Live Match</h2>
      <div className="turn">Current Turn: {session.currentTurnId}</div>
      <pre>{JSON.stringify(session.state, null, 2)}</pre>
    </div>
  );
}
```
