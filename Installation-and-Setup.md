# 📦 @m3rcena/weky Installation & Environment Setup

This page covers installation requirements, package installation, TypeScript configuration, and Discord bot intent configuration specifically for **`@m3rcena/weky`**.

---

## ⚡ System Requirements

* **Node.js**: `>= 22.0.0` (LTS 22, 24, 26). Node 20 and below are end-of-life and unsupported.
* **Discord.js**: `^14.28.0`
* **Rust Canvas**: `@napi-rs/canvas` (Used for blazingly fast high-resolution board rendering)

---

## 📥 Installation

```bash
# npm
npm install @m3rcena/weky @napi-rs/canvas discord.js

# pnpm
pnpm add @m3rcena/weky @napi-rs/canvas discord.js

# yarn
yarn add @m3rcena/weky @napi-rs/canvas discord.js

# bun
bun add @m3rcena/weky @napi-rs/canvas discord.js
```

---

## 🤖 Discord Bot Gateway Intents

For chat-based minigames (`FastType`, `ChaosWords`, `GuessThePokemon`), your bot requires `MessageContent` intent enabled in the [Discord Developer Portal](https://discord.com/developers/applications):

```typescript
import { Client, GatewayIntentBits, Partials } from "discord.js";
import { WekyManager } from "@m3rcena/weky";

export const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent,       // Required for chat-based minigame answers
    GatewayIntentBits.GuildMessageTyping,    // Optional: anti-cheat detection in FastType
  ],
  partials: [Partials.Channel, Partials.Message],
});

export const weky = new WekyManager(client, {
  embedColor: "#5865F2",
});
```

---

## ⚙️ TypeScript Configuration (`tsconfig.json`)

`@m3rcena/weky` ships dual CommonJS and ESM builds with complete `.d.ts`, `.d.cts`, and `.d.mts` declarations. Ensure your `tsconfig.json` has `moduleResolution` set to `NodeNext` or `Bundler`:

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
