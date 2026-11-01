# 🏛️ @m3rcena/eco Real Economy: Bank Vaults, Loans, Bills & Taxes

`@m3rcena/eco` features real-world macroeconomic simulation mechanics: upgradeable bank vaults with compound interest, a FICO credit bureau with loans and debt collection, and municipal utilities with progressive wealth taxes.

---

## 🏦 1. Upgradeable Bank Vaults (`VaultManager`)

Bank vaults provide secure storage, compound interest generation, and robbery deterrence.

### The 6 Vault Progression Tiers

| Tier | Vault Tier Name | Storage Capacity | Daily Compound Interest | Robbery Defense | Upgrade Cost |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **1** | Piggy Bank & Floor Safe | 🪙 10,000 | 0.0% / day | 0% | *Free Starter* |
| **2** | Community Commercial Safe | 🪙 50,000 | 0.5% / day | 15% deterrence | 🪙 15,000 |
| **3** | Titanium Sub-Basement Fortress | 🪙 150,000 | 1.0% / day | 35% deterrence | 🪙 65,000 |
| **4** | High-Security Federal Depository | 🪙 500,000 | 1.8% / day | 60% deterrence | 🪙 220,000 |
| **5** | Swiss Underground Granite Vault | 🪙 2,000,000 | 2.8% / day | 85% deterrence | 🪙 850,000 |
| **6** | Quantum Orbital Sovereign Reserve | 🪙 10,000,000 | 4.0% / day | 100% (Immune) | 🪙 3,500,000 |

### Vault Operations in Code

```typescript
// 1. Upgrade Vault to Next Tier
const upgradeResult = await eco.upgradeVault(userId);
if (upgradeResult.success) {
  console.log(`Upgraded to ${upgradeResult.tier.name}! New Cap: ${upgradeResult.tier.capacity}`);
}

// 2. Claim Daily Compound Interest (24h cooldown)
const interestResult = await eco.claimDailyInterest(userId);
if (interestResult.success) {
  console.log(`Earned 🪙 ${interestResult.interestAmount} in compound interest!`);
}
```

---

## 💳 2. FICO Credit Bureau & Loans (`LoanManager`)

Tracks user creditworthiness from **300 to 850** based on payment history, active debt, and defaults.

### Credit Ratings

- **POOR** (300–579): High risk. Ineligible for loans.
- **FAIR** (580–669): Eligible for Starter Loans.
- **GOOD** (670–739): Eligible for Small Business Loans.
- **VERY GOOD** (740–799): Eligible for Commercial Lines of Credit.
- **EXCELLENT** (800–850): Eligible for Corporate Whale Syndicates.

### Available Loan Tiers

```typescript
// Inspect loan offers available for user's credit score
const offers = await eco.getLoanOffers(userId);

// Apply for a loan (Disburses principal directly into wallet cash)
const loan = await eco.applyLoan(userId, "business");

// Repay loan installment or full settlement (Boosts credit score by +15 to +45!)
const repayment = await eco.repayLoan(userId, loan.id, "all");
```

### Consequences of Defaulting
If a loan passes its due date without settlement:
1. Collections garnishes wallet cash.
2. Credit score is slashed by **-75 points**.
3. Default record is placed on financial passport for 30 days.

---

## 🏛️ 3. Municipal Utilities, Wealth Taxes & Offshore Evasion (`TaxManager`)

Players pay municipal bills and progressive wealth taxes to support public server infrastructure.

### Bill Types
1. **City Water & Grid Power**: Periodic utility bills.
2. **Vault Maintenance Fee**: Security maintenance for high-tier vaults.
3. **Progressive Wealth Tax**: Assessed every 7 days on players whose total net worth exceeds 🪙 100,000:
   - 🪙 100,000 – 🪙 499,999: **2.0%**
   - 🪙 500,000 – 🪙 1,999,999: **4.0%**
   - 🪙 2,000,000 – 🪙 4,999,999: **6.0%**
   - 🪙 5,000,000+: **8.0%**

### Bill Settlement & Civic Bonus

```typescript
// Settle all municipal bills
const billResult = await eco.payAllBills(userId);
// Grants +25 Credit Score boost and Good Citizen civic status!
```

### High-Risk Swiss Offshore Evasion
Players can attempt to route assets through Swiss trusts to evade taxes:
```typescript
const evasion = await eco.taxes.attemptTaxEvasion(userId);
if (evasion.evaded) {
  console.log("🕵️ Successfully evaded all taxes!");
} else {
  console.log(`🚨 IRS Audit! Fined 2.2x penalty: 🪙 ${evasion.fine}`);
}
```
- **65% Success**: 100% of pending taxes are wiped.
- **35% IRS Audit**: 2.2x financial penalty assessed and credit score deducted.
