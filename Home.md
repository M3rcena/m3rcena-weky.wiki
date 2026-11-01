# 🌌 Welcome to the M3rcena Ecosystem Documentation Wiki

Welcome to the central documentation hub for the **M3rcena Unified Ecosystem** (`v14.28.0`).

The M3rcena ecosystem is a suite of three enterprise-grade TypeScript packages engineered for Discord bots, headless microservices, and real-time web dashboards.

---

## 📦 The Three Core Packages

```
                         ┌───────────────────────────────────────────────┐
                         │               @m3rcena/bridge                 │
                         │   Universal Cross-Platform Gateway & Routers  │
                         └───────▲───────────────────────────────▲───────┘
                                 │                               │
                ┌────────────────┴──────────────┐ ┌──────────────┴──────────────┐
                │        @m3rcena/weky          │ │         @m3rcena/eco        │
                │ 17 Minigames & Arcade Engine  │ │  Real Economy & Banking     │
                └───────────────────────────────┘ └─────────────────────────────┘
```

| Package | Version | Description | Quick Link |
| :--- | :---: | :--- | :--- |
| **`@m3rcena/weky`** | `14.28.0` | 17 multiplayer/solo Discord minigames, Components V2 native, Rust-powered canvas renderers (`@napi-rs/canvas`), Minimax AI, automated tournaments, and headless engines. | [Read Weky Docs](Weky-Overview) |
| **`@m3rcena/eco`** | `14.28.0` | Comprehensive economy engine: upgradeable bank vaults (6 tiers), daily compound interest, FICO credit scores (300–850), loans & debt, municipal utility bills, progressive wealth taxes (2%–8%), stocks, casino, heists, and pets. | [Read Eco Docs](Eco-Overview) |
| **`@m3rcena/bridge`** | `14.28.0` | Decoupled headless gateway providing dynamic HTTP REST routers (`/api/weky`, `/api/eco`), WebSocket state sync, presence tracking, and synchronized browser audio cues. | [Read Bridge Docs](Bridge-Architecture-and-Routers) |

---

## 🚀 Key Architectural Highlights

1. **Version Parity (`14.28.0`)**: All three packages share the same version number matching Discord.js v14 releases, ensuring zero peer-dependency conflicts and instant feature compatibility.
2. **Components V2 Native**: Fully built using Discord's modern component architecture (`ContainerBuilder`, `MediaGalleryBuilder`, `MessageFlags.IsComponentsV2`).
3. **Decoupled Headless Design**: Game rules and economic calculations run independently of Discord messages. Developers can render their own custom HTML, CSS, React, or 3D visuals on a web dashboard while the Bridge manages turns, states, and transactions.
4. **On-Demand Visual Cards**: Integrated Rust canvas (`@napi-rs/canvas`) renders cards for minigames, financial passports, debit cards, and candlestick market charts in memory in under 15ms.
5. **Node.js LTS Support**: Strict compatibility with modern Node.js versions (`>= 22.0.0` - LTS 22, 24, 26).

---

## 🧭 Navigation Matrix

### 🎮 [@m3rcena/weky](Weky-Overview)
* [Overview & Architecture](Weky-Overview)
* [All 17 Minigames Catalog](Weky-Minigames-Catalog)
* [Next-Gen Arcade Suite](Weky-Arcade-Suite) (Arcade Hub, Tournaments, AI & RPG Bosses, Soundboard, ELO Leaderboards, Gamer Cards)
* [Headless Engine & Canvas Card APIs](Weky-Headless-and-Canvas-APIs)

### 🪙 [@m3rcena/eco](Eco-Overview)
* [Overview & Architecture](Eco-Overview)
* [Real Economy: Bank Vaults, Loans, Bills & Taxes](Eco-Real-Economy)
* [Careers, Job Shifts, Shop & Passive Businesses](Eco-Careers-Shop-and-Businesses)
* [Casino Suite (Blackjack, Coinflip, Slots, Crash, Roulette, Dice)](Eco-Casino-and-Gambling)
* [Stock Exchange, Multiplayer Heists & Companion Pets](Eco-Stocks-Heists-and-Pets)

### 🌐 [@m3rcena/bridge](Bridge-Architecture-and-Routers)
* [Universal Bridge Architecture & Dynamic Package Routers](Bridge-Architecture-and-Routers)
* [REST Endpoints & WebSocket Protocol](Bridge-REST-and-WebSocket-API)
* [Client SDK for Web Dashboards (React, Vue, Vanilla)](Bridge-Client-SDK)

### 🛠️ Developer Testing
* [Test Bot & Live Interactive Dashboard](Test-Bot-and-Dashboard)
