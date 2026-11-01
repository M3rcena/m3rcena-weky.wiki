# 💼 @m3rcena/eco Careers, Jobs, Shop & Passive Businesses

`@m3rcena/eco` provides complete career progression, inventory item mechanics, and business empire management.

---

## 👔 1. Career Progression & Job Shifts (`CareerManager`)

Players can apply for jobs, work shifts for XP and cash, and earn career promotions:

```typescript
// List available career positions
const jobs = eco.careers.getJobs();

// Apply for a job (Checks player level requirement)
const applied = await eco.applyJob(userId, "software_engineer");

// Work a shift (Grants salary + XP, subject to cooldown)
const shift = await eco.work(userId);
console.log(`Earned 🪙 ${shift.earned} as a ${shift.jobTitle}! XP: +${shift.xp}`);
```

### Promotions
Completing shifts advances the user towards career promotions. Each promotion grants:
- Higher base salary per shift.
- Higher XP multipliers.
- Exclusive title and prestige badges on their financial profile card.

---

## 🛒 2. Shop, Inventory & Consumable Buffs (`ShopManager`)

Interactive store with permanent items, defensive shields, and consumable buffs:

```typescript
// Browse shop items
const items = eco.shop.getItems();

// Buy an item (Checks wallet balance & transfers item to backpack)
const purchase = await eco.buyItem(userId, "padlock", 1);

// Use a consumable item
const used = await eco.useItem(userId, "energy_drink");
```

### Core Built-in Items

| Item ID | Name | Cost | Type | Effect |
| :--- | :--- | :---: | :--- | :--- |
| `padlock` | Titanium Padlock | 🪙 500 | Defense | Blocks 1 wallet robbery attempt |
| `energy_drink` | Quantum Energy Drink | 🪙 250 | Consumable | Resets work fatigue cooldown instantly |
| `lucky_clover` | Lucky Clover | 🪙 1,000 | Passive | +10% casino payout multiplier for 1 hour |
| `swiss_vault_key` | Swiss Vault Key | 🪙 25,000 | Permanent | Permanently expands bank capacity by +$50,000 |

---

## 🏢 3. Passive Business Investments (`BusinessManager`)

Players can purchase business enterprises, hire workers, upgrade facilities, and collect hourly passive income:

```typescript
// Purchase a business
await eco.buyBusiness(userId, "lemonade_stand");

// Upgrade facility level (Increases revenue output)
await eco.upgradeBusiness(userId, "lemonade_stand");

// Hire employees to boost productivity
await eco.hireEmployees(userId, "lemonade_stand", 2);

// Collect accumulated passive revenue
const revenue = await eco.collectBusinessRevenue(userId);
console.log(`Collected 🪙 ${revenue.collected} in passive profits!`);
```

### Enterprise Catalog

| Business ID | Name | Purchase Cost | Base Hourly Revenue | Max Employees |
| :--- | :--- | :---: | :---: | :---: |
| `lemonade_stand` | Lemonade Stand | 🪙 5,000 | 🪙 250 / hr | 3 |
| `coffee_shop` | Artisanal Coffee Roastery | 🪙 25,000 | 🪙 1,400 / hr | 8 |
| `crypto_mining_rig` | GPU Mining Cluster | 🪙 100,000 | 🪙 6,500 / hr | 15 |
| `tech_startup` | AI Robotics Incubator | 🪙 500,000 | 🪙 35,000 / hr | 50 |
