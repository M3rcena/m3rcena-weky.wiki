# 🕹️ @m3rcena/weky Next-Gen Arcade Suite (v14.28.0)

Version `14.28.0` of `@m3rcena/weky` introduces the **Arcade Suite**, a complete ecosystem designed for competitive gaming, server tournaments, and audio feedback.

---

## 1. The Arcade Hub Launcher (`ArcadeHub`)

A visual select menu dashboard allowing players to browse, select, and launch any minigame from a single unified message.

```typescript
import { ArcadeHub } from "@m3rcena/weky";

await new ArcadeHub(weky, {
  context: interaction,
  timeout: 180_000,
  title: "🎮 Cyber Arcade Game Center",
  description: "Select any game below to launch into Discord immediately!",
}).start();
```

---

## 2. Automated Tournaments & Canvas Brackets (`TournamentManager`)

Run 4-player, 8-player, or 16-player single-elimination tournaments. Automatically progresses matches and renders a high-definition visual bracket image buffer using Rust canvas:

```typescript
import { TournamentManager } from "@m3rcena/weky";

const tournament = new TournamentManager(weky, {
  game: "tictactoe",
  participants: [user1, user2, user3, user4],
  context: interaction,
});

await tournament.start();
```

---

## 3. Intelligent AI Opponents & RPG Bosses

Every solo player can battle computer opponents powered by algorithmic decision trees:
- **Tic-Tac-Toe Minimax AI**: Explores game states using the minimax algorithm with alpha-beta pruning.
- **Fight RPG Bosses**:
  - *Infernal Dragon*: Massive health pool with fiery critical strikes.
  - *Obsidian Golem*: High armor defense with seismic smash.
  - *Necromancer*: Drains player health and summons skeletal minions.
- **Psychological RPS Predictor**: Tracks the player's recent move history (Markov chains) to predict and counter their next throw.

---

## 4. Web Audio & MP3 Soundboard Engine (`SoundboardManager`)

Provides audio cues streamed over WebSockets to dashboards and triggered during gameplay:

```typescript
// Custom soundboard configuration
const weky = new WekyManager(client, {
  soundboard: {
    enabled: true,
    volume: 0.8,
  },
});
```

### Supported Sound Keys:
- `coin_drop`: Financial transaction or reward claim
- `win`: Match victory
- `defeat`: Player loss or knockout
- `hit` / `punch`: Combat attack
- `heal`: Health restoration
- `shield`: Defensive shield activation
- `rob_siren`: Crime detection / police sirens
- `purchase`: Store checkout

---

## 5. Plug-and-Play ELO & Canvas Leaderboards (`LeaderboardManager`)

Calculates FIDE/chess-style ELO rating updates after competitive matches and renders custom leaderboard posters:

```typescript
import { LeaderboardManager, RenderLeaderboard } from "@m3rcena/weky";

// Calculate new ELOs
const { newWinnerElo, newLoserElo } = LeaderboardManager.calculateElo(1200, 1150);

// Generate Leaderboard Image Buffer
const buffer = await RenderLeaderboard.render({
  title: "Arcade Server Championship",
  gameName: "Tic Tac Toe",
  entries: [
    { rank: 1, username: "MasterGamer", scoreOrElo: 1850 },
    { rank: 2, username: "PixelNinja", scoreOrElo: 1720 },
    { rank: 3, username: "CyberViper", scoreOrElo: 1640 },
  ],
});
```

---

## 6. 'Share & Flex' Gamer Score Cards (`RenderShareCard`)

Generates photorealistic achievement cards for players to share in chat or download to social media:

```typescript
import { RenderShareCard } from "@m3rcena/weky";

const cardBuffer = await RenderShareCard.render({
  title: "2048 Champion",
  username: interaction.user.username,
  avatarUrl: interaction.user.displayAvatarURL({ extension: "png" }),
  stats: [
    { label: "High Score", value: "8,192" },
    { label: "Moves", value: "342" },
    { label: "Rank", value: "#1 Global" },
  ],
});
```

