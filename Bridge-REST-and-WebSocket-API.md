# 📡 @m3rcena/bridge REST & WebSocket Protocol Reference

`@m3rcena/bridge` exposes built-in HTTP REST endpoints and a real-time WebSocket protocol for bi-directional state synchronization.

---

## 🌐 1. Built-in REST Endpoints

Mounted on the bridge server (default path `/bridge` or root `/api`):

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/overview` | Retrieves server uptime, online users count, active sessions, and dispatched action telemetry. |
| `GET` | `/api/sessions` | Lists all active game/economic sessions across modules. |
| `GET` | `/api/sessions/:id`| Retrieves raw state of a specific session. |
| `POST`| `/api/action` | Dispatches an action (`{ module, action, sessionId, playerId, payload }`) to the bridge. |
| `POST`| `/api/presence` | Updates client presence status (`{ userId, isOnline }`). |

---

## ⚡ 2. WebSocket Protocol (`/bridge`)

Connect to the WebSocket gateway using the shared secret token:

```
ws://localhost:3001/bridge?token=your_shared_bridge_secret
```

### Client-to-Server Messages

#### 1. Subscribe to Module
Subscribes the connection to broadcast events from a specific module:
```json
{
  "type": "subscribe_module",
  "module": "games"
}
```

#### 2. Subscribe to Specific Session Room
```json
{
  "type": "subscribe_session",
  "sessionId": "weky_2048_abc123"
}
```

#### 3. Update User Presence
Notifies the bridge that a user is actively browsing the web dashboard:
```json
{
  "type": "presence",
  "userId": "123456789012345678",
  "username": "d4rk.s0ul",
  "platform": "dashboard"
}
```

#### 4. Heartbeat Ping / Pong
```json
{
  "type": "ping",
  "timestamp": 1793563000000
}
```

---

### Server-to-Client Messages

#### 1. State Mutation (`session_updated`)
Broadcast when an in-game move or financial change modifies session state:
```json
{
  "type": "session_updated",
  "data": {
    "sessionId": "weky_2048_abc123",
    "module": "games",
    "state": { "score": 2048, "isGameOver": false },
    "lastAction": { "action": "move", "playerId": "user_1" }
  }
}
```

#### 2. Target Audio Cue (`audio_cue`)
Synthesizes a sound effect directly in the user's browser:
```json
{
  "type": "audio_cue",
  "data": {
    "soundKey": "coin_drop",
    "soundUrl": "https://raw.githubusercontent.com/.../coin_drop.mp3",
    "userId": "123456789012345678",
    "volume": 0.8
  }
}
```

#### 3. Toast Notification (`notification`)
```json
{
  "type": "notification",
  "data": {
    "title": "Loan Approved",
    "message": "Disbursed $10,000 into your wallet cash!",
    "type": "success"
  }
}
```
