# 🎲 @m3rcena/eco Casino & Gambling Suite

`@m3rcena/eco` features an interactive casino suite with fair RNG odds, configurable payout multipliers, and Components V2 native table runners.

---

## 🃏 1. Interactive Blackjack (`EcoBlackjackUI` / `CasinoManager`)

Full 52-card shoe Blackjack with standard casino rules (Dealer stands on soft 17, Blackjack pays 3:2). Includes live Discord button components (**Hit**, **Stand**, **Double Down**):

```typescript
import { EcoBlackjackUI } from "@m3rcena/eco";

// Launch interactive Blackjack table
await new EcoBlackjackUI(eco, {
  context: interaction,
  betAmount: 500,
}).start();
```

---

## 🪙 2. Coinflip (`coinflip`)

Double-or-nothing 50/50 prediction bet:

```typescript
const result = await eco.coinflip(userId, 250, "heads");
if (result.won) {
  console.log(`Won 🪙 ${result.payout}! Flipped: ${result.outcome}`);
} else {
  console.log(`Lost 🪙 ${result.amount}. Better luck next time!`);
}
```

---

## 🎰 3. Slot Machine Reels (`slots`)

Traditional 3-reel slot machine with animated spinning visual reels and combo payout multipliers:

```typescript
const spin = await eco.slots(userId, 100);
console.log(spin.details);
// Example: [ 💎 | 💎 | 💎 ] -> 10x JACKPOT! Payout: 🪙 1,000
```

### Payout Table
- `💎 💎 💎` (Diamonds): **10x**
- `7️⃣ 7️⃣ 7️⃣` (Lucky Sevens): **7x**
- `🔔 🔔 🔔` (Bells): **5x**
- `🍒 🍒 🍒` (Cherries): **3x**
- Any two matching: **1.5x**

---

## 🎯 4. European Roulette (`roulette`)

Supports red/black color bets, odd/even, and high-payout single-number bets (35:1):

```typescript
// Bet on Color (Pays 2:1)
const colorBet = await eco.roulette(userId, 300, "red");

// Bet on Exact Number (Pays 36:1)
const numberBet = await eco.roulette(userId, 100, 17);
```

---

## 📈 5. Crash Multiplier Simulator (`crash`)

High-stakes crash multiplier simulator. Cash out before the multiplier crashes to zero:

```typescript
const crashBet = await eco.crash(userId, 200, 2.5); // Target: 2.5x
if (crashBet.outcome === "win") {
  console.log(`Cashed out at ${crashBet.targetMultiplier}x! Won 🪙 ${crashBet.payout}`);
} else {
  console.log(`Crashed at ${crashBet.crashedAt}x! Lost 🪙 ${crashBet.betAmount}`);
}
```

---

## 🎲 6. Dice Prediction (`dice`)

Predict high (4–6), low (1–3), or exact die value:

```typescript
// Predict High (Pays 2x)
const highRoll = await eco.dice(userId, 100, "high");

// Predict Exact 6 (Pays 6x)
const exactRoll = await eco.dice(userId, 50, 6);
```
