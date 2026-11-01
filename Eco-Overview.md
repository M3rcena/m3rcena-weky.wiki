# 🪙 @m3rcena/eco Overview & Core Architecture

**`@m3rcena/eco`** (v14.28.0) is the enterprise-grade Discord.js v14 economy, progression, and central banking engine.

---

## 🏗️ Architectural Overview

`@m3rcena/eco` organizes financial systems into specialized managers coordinated through the central `EcoManager`:

```
                                  ┌───────────────────────────┐
                                  │        EcoManager         │
                                  └─────────────┬─────────────┘
                                                │
         ┌──────────────┬──────────────┬────────┼──────────────┬──────────────┬──────────────┐
         ▼              ▼              ▼        ▼              ▼              ▼              ▼
  ┌─────────────┐ ┌─────────────┐ ┌─────────┐ ┌────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐
  │ BankManager │ │RewardManager│ │ Careers │ │Shop│ │ Businesses │ │CasinoSuite │ │StockMarket │
  └──────┬──────┘ └─────────────┘ └─────────┘ └────┘ └────────────┘ └────────────┘ └────────────┘
         │
         ├──────────────────────────────┬─────────────────────────────┐
         ▼                              ▼                             ▼
  ┌─────────────┐                ┌─────────────┐               ┌─────────────┐
  │VaultManager │                │ LoanManager │               │ TaxManager  │
  │6 Vault Tiers│                │FICO 300–850 │               │Bills & Taxes│
  └─────────────┘                └─────────────┘               └─────────────┘
```

---

## 🚀 Initializing `EcoManager`

```typescript
import { EcoManager, JsonEcoStorage } from "@m3rcena/eco";
import { M3rcenaBridge } from "@m3rcena/bridge";

const bridge = new M3rcenaBridge();

export const eco = new EcoManager({
  bridge,                                   // Automatically mounts router at /api/eco
  currencySymbol: "🪙",
  currencyName: "Coins",
  defaultWalletBalance: 1500,
  defaultBankCapacity: 20000,
  transactionFeePercentage: 0.02,           // 2% tax on inter-player transfers
  storage: new JsonEcoStorage("./data/economy.json"),
});
```

---

## 💾 Storage Adapters

`@m3rcena/eco` features an abstract storage interface (`EcoStorageAdapter`):

1. **`MemoryEcoStorage`**: In-memory storage ideal for test suites and ephemeral bots.
2. **`JsonEcoStorage`**: High-performance JSON file storage with atomic writes on disk.
3. **Custom Adapters**: Extend `EcoStorageAdapter` to connect MongoDB, PostgreSQL, Redis, or SQLite:

```typescript
import { EcoStorageAdapter, UserAccount } from "@m3rcena/eco";

export class MongoEcoStorage extends EcoStorageAdapter {
  async getAccount(userId: string): Promise<UserAccount | null> {
    // Return MongoDB document
  }
  async saveAccount(account: UserAccount): Promise<void> {
    // Upsert into MongoDB collection
  }
}
```

---

## 💰 Dual-Currency Architecture

Balances are segregated between liquid wallet cash and secure bank vault deposits:
- **Wallet (Cash)**: Used for daily spending, casino bets, shop purchases, and robbery vulnerability.
- **Bank (Vault)**: Protected storage. Earns daily compound interest, protected by vault robbery shields.

```typescript
// Deposit to bank
await eco.deposit(userId, 500);

// Withdraw from bank
await eco.withdraw(userId, 200);

// Transfer between players (applies transaction fees)
const transfer = await eco.transfer(senderId, receiverId, 1000);
```
