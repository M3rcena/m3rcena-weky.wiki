# 🎮 @m3rcena/weky Minigames Catalog (All 17 Minigames)

This document provides a reference for all 17 minigames available in `@m3rcena/weky` v14.28.0. Every minigame can be started either with classes (e.g. `new Snake(weky, options).start()`) or factory functions (e.g. `createSnake(weky, options)`).

---

## 1. 2048 (`Game2048` / `create2048`)

Slide and merge matching numbered tiles on a 4x4 grid to reach the 2048 tile. Renders photorealistic canvas boards on every slide.

```typescript
import { Game2048 } from "@m3rcena/weky";

await new Game2048(weky, {
  context: interaction,
  timeout: 120_000,
  embedColor: "#5865F2",
  buttons: {
    up: "⬆️",
    down: "⬇️",
    left: "⬅️",
    right: "➡️",
    quit: "🛑",
  },
}).start();
```

---

## 2. Retro Snake (`Snake` / `createSnake`)

Classic retro arcade snake on a configurable grid. Collect food, avoid walls and tail self-collisions.

```typescript
import { Snake } from "@m3rcena/weky";

await new Snake(weky, {
  context: interaction,
  gridSize: 15,                     // 15x15 board
  snakeColor: "#10B981",
  foodColor: "#EF4444",
  speed: 1000,                      // Move step in ms
}).start();
```

---

## 3. Fight RPG Duel (`Fight` / `createFight`)

Turn-based RPG combat system. Supports **Player vs Player (PvP)**, **Solo vs Intelligent Minimax AI**, and **Solo vs RPG Bosses** (Dragon, Golem, Necromancer).

```typescript
import { Fight } from "@m3rcena/weky";

await new Fight(weky, {
  context: interaction,
  opponent: opponentUser,           // Omit for AI / Boss match
  ai: !opponentUser,                // Automatically activate AI if solo
  boss: "dragon",                   // "dragon" | "golem" | "necromancer"
  startHealth: 100,
  damageMin: 8,
  damageMax: 24,
  healAmount: 20,
}).start();
```

---

## 4. Tic-Tac-Toe (`TicTacToe` / `createTicTacToe`)

Strategic 3x3 grid duel with button components. Features unbeatable Minimax AI mode or PvP.

```typescript
import { TicTacToe } from "@m3rcena/weky";

await new TicTacToe(weky, {
  context: interaction,
  opponent: opponentUser,
  ai: !opponentUser,
  difficulty: "hard",               // "easy" | "medium" | "hard"
  xEmoji: "❌",
  oEmoji: "⭕",
}).start();
```

---

## 5. Scientific Calculator (`Calculator` / `createCalculator`)

Interactive full-button calculator evaluating expressions safely with `MathEvaluator` (supports trigonometry, exponents, square roots, factorials).

```typescript
import { Calculator } from "@m3rcena/weky";

await new Calculator(weky, {
  context: interaction,
  timeout: 60_000,
}).start();
```

---

## 6. Hangman (`Hangman` / `createHangman`)

Word guessing game featuring on-demand canvas gallows rendering for every missed letter.

```typescript
import { Hangman } from "@m3rcena/weky";

await new Hangman(weky, {
  context: interaction,
  maxMistakes: 6,
  customWord: "ANTIGRAVITY",        // Omit to use random built-in word
}).start();
```

---

## 7. Guess The Pokémon (`GuessThePokemon` / `createGuessThePokemon`)

Displays a silhouette Pokémon canvas card; players guess the name in chat or via modal. Unveils the full color artwork when solved.

```typescript
import { GuessThePokemon } from "@m3rcena/weky";

await new GuessThePokemon(weky, {
  context: interaction,
  timeout: 60_000,
}).start();
```

---

## 8. Chaos Words (`ChaosWords` / `createChaosWords`)

Scrambles a series of randomized words; players unscramble and type them into chat under a time constraint.

```typescript
import { ChaosWords } from "@m3rcena/weky";

await new ChaosWords(weky, {
  context: interaction,
  maxWords: 5,
  charCount: 8,
  timeLimit: 30_000,
}).start();
```

---

## 9. Fast Type (`FastType` / `createFastType`)

Typing speed and accuracy test. Measures Words Per Minute (WPM), accuracy percentage, and provides anti-cheat paste detection.

```typescript
import { FastType } from "@m3rcena/weky";

await new FastType(weky, {
  context: interaction,
  difficulty: "hard",               // "easy" | "medium" | "hard"
  timeout: 45_000,
}).start();
```

---

## 10. Guess The Number (`GuessTheNumber` / `createGuessTheNumber`)

Interactive high-low number guessing game with live range indicators.

```typescript
import { GuessTheNumber } from "@m3rcena/weky";

await new GuessTheNumber(weky, {
  context: interaction,
  min: 1,
  max: 100,
  maxTries: 7,
}).start();
```

---

## 11. Lie Swatter (`LieSwatter` / `createLieSwatter`)

Displays a random trivia statement; players must swat the statement as TRUE or LIE before the timer expires.

```typescript
import { LieSwatter } from "@m3rcena/weky";

await new LieSwatter(weky, {
  context: interaction,
  timeout: 30_000,
}).start();
```

---

## 12. Never Have I Ever (`NeverHaveIEver` / `createNeverHaveIEver`)

Party game dilemma card. Tracks server consensus with "I have" vs "I have never" voting buttons.

```typescript
import { NeverHaveIEver } from "@m3rcena/weky";

await new NeverHaveIEver(weky, {
  context: interaction,
}).start();
```

---

## 13. Quick Click (`QuickClick` / `createQuickClick`)

Reaction speed challenge. A grid of decoy buttons appears with randomized delays; first player to click the correct target button wins.

```typescript
import { QuickClick } from "@m3rcena/weky";

await new QuickClick(weky, {
  context: interaction,
  buttonCount: 15,
  minDelay: 2000,
  maxDelay: 6000,
}).start();
```

---

## 14. Rock Paper Scissors (`RockPaperScissors` / `createRPS`)

Classic RPS with psychological AI predictor or PvP mode.

```typescript
import { RockPaperScissors } from "@m3rcena/weky";

await new RockPaperScissors(weky, {
  context: interaction,
  opponent: opponentUser,
  ai: !opponentUser,
}).start();
```

---

## 15. Shuffle Guess (`ShuffleGuess` / `createShuffleGuess`)

A word's letters are shuffled into a word puzzle. Players submit guesses to solve the anagram.

```typescript
import { ShuffleGuess } from "@m3rcena/weky";

await new ShuffleGuess(weky, {
  context: interaction,
}).start();
```

---

## 16. Will You Press The Button? (`WillYouPressTheButton` / `createWillYouPressTheButton`)

Moral dilemma card featuring a superpower perk paired with an awkward consequence.

```typescript
import { WillYouPressTheButton } from "@m3rcena/weky";

await new WillYouPressTheButton(weky, {
  context: interaction,
}).start();
```

---

## 17. Would You Rather? (`WouldYouRather` / `createWouldYouRather`)

Vote between two tough dilemmas with live server percentage bars.

```typescript
import { WouldYouRather } from "@m3rcena/weky";

await new WouldYouRather(weky, {
  context: interaction,
}).start();
```

