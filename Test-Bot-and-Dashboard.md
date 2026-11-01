# 🛠️ Test Bot & Live Web Dashboard

The local `test-bot` project provides an end-to-end interactive test suite to verify `@m3rcena/weky`, `@m3rcena/eco`, and `@m3rcena/bridge` in real time.

---

## 🚀 Launching the Test Environment

From the root directory:

```bash
cd test-bot
npm install
npm start
```

This starts:
1. The **Discord Bot Client** connected to Discord gateway.
2. The **Bridge WebSocket Gateway** on `ws://localhost:3001/bridge`.
3. The **Interactive Test Dashboard** on `http://localhost:3001`.

---

## 🌐 Dashboard Features (`http://localhost:3001`)

```
┌────────────────────────────────────────────────────────────────────────┐
│ [M3] @m3rcena    [Live Gateway • 1 ms]        [🔊 80%] [👤 d4rk.s0ul]  │
├──────────────┬─────────────────────────────────────────────────────────┤
│ 🎮 Games     │  [Active Arena]                                         │
│ 🪙 Economy   │  Tic-Tac-Toe / Fight / 2048 Live Crossplay Board        │
│ 📡 Soundboard│                                                         │
│ 🛠️ Dev API   │  [Dynamic Card Studio]    [Raw Headless Engine JSON]    │
│              │  Render PNG cards live    Inspect live state tree       │
└──────────────┴─────────────────────────────────────────────────────────┘
```

### 1. Games & Crossplay Tab
- **Real-Time Crossplay**: Play Tic-Tac-Toe, Fight, or 2048 directly in the browser while watching the Discord message update simultaneously in 0 seconds.
- **On-Demand Canvas Card Generator Studio**: Test on-demand PNG card rendering for 2048, Snake, Fight, Hangman, Pokemon, Leaderboard, and ShareCards.
- **Raw Headless Engine JSON Inspector**: Inspect the live state tree emitted from `/api/weky/games/:sessionId`.

### 2. Economy & Banking Tab
- **Financial Dossier**: View wallet cash, bank vault savings, total net worth, FICO credit scores (300–850), active debt, and pending municipal bills.
- **Bank Vault Showroom**: Upgrade through 6 vault tiers and claim daily compound interest.
- **FICO Credit Bureau**: Apply for loans, view repayment terms, and settle active debt.
- **Municipal Utilities & Taxes**: Settle city utility bills and progressive wealth taxes, or attempt high-risk Swiss offshore tax evasion.
- **Custom Visual Debit Card Studio**: Select gradient themes (*Cyber Obsidian, Gold Velvet, Neon Emerald, Royal Indigo, Crimson Blaze*) and customize bank institution branding.

### 3. Bridge Monitor & Web Audio Soundboard Tab
- Synthesizes real-time sound cues (`coin_drop`, `win`, `purchase`, `rob_siren`, `hit`, `heal`) directly in your browser using the Web Audio API whenever events trigger on Discord.
- Inspects real-time WebSocket telemetry and action streams.

### 4. Dev API Console
- Dispatches raw JSON actions directly to `@m3rcena/bridge` and inspects response payloads.

---

## 🤖 Discord Slash & Prefix Commands

| Slash Command | Prefix Equivalent | Action |
| :--- | :--- | :--- |
| `/play game:<name>` | `!play <game>` | Launch any of the 17 minigames |
| `/vault` or `/eco vault` | `!vault` | Interactive Bank Vault showroom & compound interest |
| `/loan` or `/eco loan` | `!loan` | FICO credit bureau & loan application |
| `/bills` or `/eco bills` | `!bills` | Municipal utilities & progressive wealth taxes |
| `/profile` or `/eco profile` | `!profile` | View financial passport and debit card |
| `/eco stocks` | `!stocks` | Live stock exchange terminal |
| `/eco heist` | `!heist` | Multiplayer syndicate crew bank heist |
| `/eco crate` | `!crate` | Mystery quantum loot unboxing |
| `/eco blackjack` | `!blackjack <bet>` | Interactive Blackjack table |
| `/dashboard` | `!dashboard` | Status and overview of bridge |
| `/resync` | `!resync` | Wipe old slash commands and instantly reapply fresh commands |
