# 📦 Installation & Environment Setup

This page covers installation requirements, package installation, TypeScript configuration, and Discord bot intent configuration for the **M3rcena Ecosystem**.

---

## ⚡ System Requirements

* **Node.js**: `>= 22.0.0` (LTS 22, 24, 26). Node 20 and below are end-of-life and unsupported.
* **Discord.js**: `^14.28.0`
* **TypeScript** (Recommended): `^5.0.0` or `^7.0.0`

---

## 📥 Installation

Install all three packages or pick only the ones your project requires:

### Full Ecosystem (Recommended)

```bash
# npm
npm install @m3rcena/weky @m3rcena/eco @m3rcena/bridge @napi-rs/canvas discord.js

# pnpm
pnpm add @m3rcena/weky @m3rcena/eco @m3rcena/bridge @napi-rs/canvas discord.js

# yarn
yarn add @m3rcena/weky @m3rcena/eco @m3rcena/bridge @napi-rs/canvas discord.js

# bun
bun add @m3rcena/weky @m3rcena/eco @m3rcena/bridge @napi-rs/canvas discord.js
```

### Standalone Installations

* **Minigames only**:
  ```bash
  npm install @m3rcena/weky @napi-rs/canvas discord.js
  ```
* **Economy only**:
  ```bash
  npm install @m3rcena/eco @napi-rs/canvas discord.js
  ```
* **Dashboard Bridge only**:
  ```bash
  npm install @m3rcena/bridge ws
  ```

---

## 🤖 Discord Bot Gateway Intents

For text-based minigames (`FastType`, `ChaosWords`, `GuessThePokemon`) and economy user tracking, configure the following intents when initializing your Discord `Client`:

```typescript
import { Client, GatewayIntentBits, Partials } from "discord.js";

export const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent,       // Required for chat-based minigame answers
    GatewayIntentBits.GuildMembers,          // Required for member lookups & balance cards
    GatewayIntentBits.GuildMessageTyping,    // Optional: anti-cheat detection in FastType
  ],
  partials: [Partials.Channel, Partials.Message],
});
```

---

## ⚙️ TypeScript Configuration (`tsconfig.json`)

All `@m3rcena` packages ship dual CommonJS and ESM builds with complete `.d.ts`, `.d.cts`, and `.d.mts` declarations. Ensure your `tsconfig.json` has `moduleResolution` set to `NodeNext` or `Bundler`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

---

## 🔑 Environment Variables (`.env`)

```ini
# Discord Bot Credentials
DISCORD_TOKEN=your_discord_bot_token
CLIENT_ID=your_discord_application_client_id
CLIENT_SECRET=your_discord_oauth2_client_secret
GUILD_ID=your_primary_test_guild_id

# Dashboard Bridge Configuration
PORT=3001
BRIDGE_SECRET=your_shared_bridge_secret_token
REDIRECT_URI=http://localhost:3001/auth/discord/callback
```
