# 📈 @m3rcena/eco Stocks, Heists, Pets & Loot Crates

Beyond traditional balance commands, `@m3rcena/eco` features investment markets, cooperative crime, companion pets, and mystery loot unboxing.

---

## 📊 1. Stock & Crypto Market Exchange (`StockMarketManager`)

Simulated real-time financial market with automated market volatility, price history, 24h highs/lows, and Rust-rendered candlestick charts:

```typescript
// 1. List active stocks
const stocks = eco.getStocks();

// 2. Buy shares (Deducts wallet cash and adds to portfolio)
const buy = await eco.buyStock(userId, "$AETH", 10);

// 3. Sell shares (Calculates realized profit / loss)
const sell = await eco.sellStock(userId, "$AETH", 5);

// 4. View User Portfolio
const portfolio = await eco.getStockPortfolio(userId);
console.log(`Total Value: 🪙 ${portfolio.totalPortfolioValue}`);
```

### On-Demand Candlestick Chart Renderer (`RenderMarketChart`)
```typescript
import { RenderMarketChart } from "@m3rcena/eco";

const chartBuffer = await RenderMarketChart.renderChart({
  symbol: "$AETH",
  name: "Aether AI Robotics",
  currentPrice: 145.5,
  change24h: 3.75,
  history: [138, 140, 142, 141, 144, 145.5],
});
```

---

## 🦹 2. Multiplayer Syndicate Crew Heists (`HeistManager`)

Cooperative bank heist lobbies where players form a crew with dedicated roles (**Mastermind**, **Hacker**, **Driller**, **Driver**) to crack high-security vaults:

```typescript
import { EcoHeistUI } from "@m3rcena/eco";

// Launch interactive Heist lobby with Components V2
await new EcoHeistUI(eco, {
  context: interaction,
}).start();
```

### Heist Targets

| Target ID | Vault Name | Difficulty | Required Crew | Max Bounty |
| :--- | :--- | :---: | :---: | :---: |
| `corner_store` | 24/7 SuperMart Safe | EASY | 1–2 | 🪙 15,000 |
| `suburban_bank` | Regional Savings Vault | MEDIUM | 2–3 | 🪙 75,000 |
| `central_depository`| Federal Bullion Reserve | HARD | 3–4 | 🪙 350,000 |
| `orbital_casino` | Monte Carlo Orbital Penthouse | EXTREME | 4 | 🪙 1,500,000 |

---

## 🐾 3. Companion Pets & Foraging (`PetManager`)

Players can adopt companion pets, feed them, level them up, and dispatch them on expeditions to forage for rare loot:

```typescript
// Adopt a companion
await eco.adoptPet(userId, "cyber_hound", "Bolt");

// Feed pet to restore energy
await eco.feedPet(userId, "cyber_hound");

// Dispatch pet on foraging expedition
const expedition = await eco.sendPetExpedition(userId, "cyber_hound");

// Claim expedition loot after duration finishes
const loot = await eco.claimPetExpedition(userId, "cyber_hound");
console.log(`Pet returned with 🪙 ${loot.coinsReward} and XP!`);
```

---

## 🎁 4. Mystery Quantum Loot Crates (`CrateManager`)

Unbox randomized loot crates for instant coin jackpots, rare collectible items, and XP bonuses:

```typescript
import { EcoCrateUI } from "@m3rcena/eco";

// Open unboxing showroom
await new EcoCrateUI(eco, {
  context: interaction,
}).start();

// Or programmatically unbox:
const reward = await eco.openCrate(userId, "rare");
console.log(`Unboxed 🪙 ${reward.coins} and +${reward.xp} XP!`);
```
