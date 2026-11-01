# 🖼️ @m3rcena/weky Headless Engine & Canvas Card APIs

`@m3rcena/weky` features a completely decoupled architecture. Game engines run headlessly without touching Discord messages, exposing state machines through REST and WebSockets.

---

## 🌐 Dynamic Bridge Package Router (`/api/weky`)

When connected to `@m3rcena/bridge`, `WekyBridgeRouter` mounts itself automatically at `/api/weky`.

### REST Endpoints Reference

| Method & Route | Query / Body | Description | Output |
| :--- | :--- | :--- | :--- |
| `GET /api/weky/games` | *None* | Catalog of games, player rules, control schemes | JSON (`games: [...]`) |
| `POST /api/weky/games/start` | `{ game: "2048", playerId: "..." }` | Spawns a headless game session | JSON raw initial state (`sessionId`, `board`) |
| `POST /api/weky/games/action` | `{ sessionId, action, payload }` | Executes an in-game move | JSON mutated state, sound cues |
| `GET /api/weky/games/:sessionId` | *None* | Retrieves live game session state | JSON session data |
| `GET /api/weky/cards/render` | `?card=2048&score=4096` | On-demand PNG card renderer | `image/png` Buffer |

---

## 🎨 On-Demand Canvas Card Generator (`GET /api/weky/cards/render`)

Developers can request high-resolution image cards directly over HTTP without installing or configuring `@napi-rs/canvas` on their client applications:

### Available Card Parameters

#### 1. 2048 Card
```http
GET /api/weky/cards/render?card=2048&score=8192&username=M3rcena
```
- `card`: `"2048"`
- `score`: Number
- `username`: String
- `avatarUrl`: Optional image URL

#### 2. Snake Card
```http
GET /api/weky/cards/render?card=snake&score=350&username=M3rcena
```
- `card`: `"snake"`
- `score`: Number

#### 3. Fight Battle Arena Card
```http
GET /api/weky/cards/render?card=fight&p1=Hero&p2=Dragon&p1Hp=95&p2Hp=40&action=Heavy+Strike
```
- `card`: `"fight"`
- `p1`, `p2`: Fighter names
- `p1Hp`, `p2Hp`: Health integers (0–100)
- `action`: Battle announcement text

#### 4. Hangman Gallows Card
```http
GET /api/weky/cards/render?card=hangman&word=DEVELOPER&mistakes=2
```
- `card`: `"hangman"`
- `word`: Display word
- `mistakes`: Incorrect guess count (0–6)

#### 5. Pokémon Silhouette Card
```http
GET /api/weky/cards/render?card=pokemon&pokemon=Pikachu&revealed=true
```
- `card`: `"pokemon"`
- `pokemon`: Name of Pokémon
- `revealed`: `"true"` or `"false"`

#### 6. Share & Flex Victory Card
```http
GET /api/weky/cards/render?card=share&game=2048&score=8192&outcome=VICTORY
```
- `card`: `"share"`
- `game`: Game name
- `score`: Score string

---

## 🕹️ Direct Headless Engines in Code (`WekyEngine`)

You can also import and instantiate headless engines directly in Node.js, Express, or Next.js:

```typescript
import { Game2048Engine, FightEngine, SnakeEngine } from "@m3rcena/weky";

// 1. Initialize Headless 2048
const engine = new Game2048Engine();
console.log(engine.getBoard()); // 4x4 array

// 2. Execute move
const moved = engine.move("UP");
console.log(`Score: ${engine.getScore()}, Over: ${engine.isGameOver()}`);

// 3. Render raw state to Buffer whenever needed
const imageBuffer = await engine.renderCanvas("Player1", "https://avatar.url");
```

