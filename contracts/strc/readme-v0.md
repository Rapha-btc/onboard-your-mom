Got it. Let me break this down for you like we're whiteboarding it in the structuring desk.

---

## STRC Profile: The Financial Engineering

**What it is:** STRC ("Stretch") is Strategy's (fka MicroStrategy) Variable Rate Series A Perpetual Stretch Preferred Stock. It's a variable-rate, perpetual preferred stock designed to offer a stable yield while providing indirect exposure to Bitcoin. Unlike traditional preferred stocks, STRC is engineered to deliver a consistent monthly dividend—initially set at 9% annualized—based on a par value of $100.

### The Capital Stack (seniority, top to bottom):

| Instrument                 | Ticker   | Yield           | Structure                         |
| -------------------------- | -------- | --------------- | --------------------------------- |
| Senior Debt / Convertibles | —        | Various         | Senior secured/unsecured          |
| Strife                     | STRF     | 10% fixed       | Cumulative pref, no conversion    |
| **Stretch**                | **STRC** | **9% variable** | **Cumulative, monthly pay**       |
| Strike                     | STRK     | 8% fixed        | Convertible to MSTR @ $1,000      |
| Stride                     | STRD     | 10%             | Non-cumulative, highest risk pref |
| Common Equity              | MSTR     | —               | Leveraged BTC exposure            |

Strategy raised $2.521 billion through Stretch (STRC), launched July 21, 2025. Stretch offers a 9% target yield, monthly dividends, and built-in price control mechanisms to maintain stability around $100.

---

### The Mechanics (Structurer View)

**1. Price Stability Mechanism:**
STRC is engineered to stay close to its $100 issue price, much like a stablecoin. Strategy can adjust the dividend rate up or down to keep the market price close to $100, even in volatile conditions.

These adjustments are tied to the SOFR. Dividend reductions are capped: Strategy can't lower the rate by more than 0.25% per month or reduce it below current SOFR unless all prior dividends have been paid.

**2. Issuer Call Protection:**
In the event STRC trades significantly above its par value, Strategy can redeem shares at $101, plus accrued dividends, providing an additional mechanism to keep the price stable within the target range.

**3. Dividend Stopper:**
Dividends paid to STRC shareholders are cumulative, meaning if a payment is missed, a "dividend stopper" is activated, preventing any payouts to junior securities until STRC is made whole.

**4. Collateralization:**
Strategy assigns Stretch a proprietary overcollateralization score of 7x covered by the company's BTC holdings at launch. As of August 2025, Strategy's BTC stack of 628,791 Bitcoin forms the core asset base backing all securities.

---

### The Funding Loop (This is Where It Gets Spicy)

This strategy lies at the heart of Strategy's model: issue securities on favorable terms, use proceeds to buy more Bitcoin and fund prior payouts, then lean on investor confidence to repeat the cycle.

By offering securities that vary in duration, yield, and seniority, Strategy is able to continuously fund its Bitcoin accumulation at competitive rates, creating a self-reinforcing cycle that benefits both its capital stack and long-term Bitcoin treasury strategy.

Saylor calls it a **"Bitcoin-backed yield curve"** — each pref serves a different investor archetype on the risk/return spectrum.

---

## Can You Build STRC Purely On-Chain? (Non-RWA)

Short answer: **Partially, but you lose the core value proposition.**

Here's the problem:

### What Makes STRC Work Off-Chain:

| Feature            | STRC Relies On                              | On-Chain Equivalent                             |
| ------------------ | ------------------------------------------- | ----------------------------------------------- |
| Yield source       | Perpetual capital raises + BTC appreciation | No natural source — DeFi yields are unstable    |
| Price stability    | Board-adjusted dividend rate + SOFR peg     | Algorithmic adjustments (unstable, see UST)     |
| Legal seniority    | Corporate law enforces waterfall            | Smart contract can mimic, but no legal recourse |
| Collateral custody | Unencumbered BTC on corporate balance sheet | Protocol-held BTC in multisig/vault             |
| Dividend payout    | Board discretion, monthly                   | Automated, but funded by what?                  |

### The Core Structural Tension:

**STRC pays 9-10% yield.** Where does that come from?

1. **New issuance (Ponzi-adjacent mechanics):** They issue STRC/STRD/STRK → buy more BTC → BTC appreciates → issue more. STRK, STRF, STRD, and STRC together have created a situation of negative cashflow on Strategy, whereby the dividend payments on those securities (in addition to existing debt) exceed Strategy's ability to generate cash flow from operating activities.

2. **BTC appreciation implicit assumption:** The whole structure works if BTC goes up long-term. If BTC dumps 80%, the dividend coverage collapses.

**On-chain, you'd need to solve:**

- **Yield source:** Either (a) lending income from deposited BTC, (b) protocol emissions (inflationary), or (c) trading fees. None of these naturally produce 9% stable yield.
- **Price stability without a treasury:** STRC uses board discretion + callable mechanics. On-chain, you'd need an algorithmic stabilizer, and we've seen how that ends (UST/LUNA).
- **No legal subordination:** Smart contracts can enforce payment waterfalls, but there's no "bankruptcy court" to adjudicate claims in a black swan.

### What You Could Build:

A **DeFi structured note** with these features:

1. **BTC collateral in a vault** (overcollateralized, say 3-5x)
2. **Variable yield** funded by lending income (e.g., via Aave/Compound) or options premium selling
3. **Algorithmic rebase** mechanism to target $100 token value
4. **Tiered tranches** (senior/mezzanine/equity) with automated waterfall in the smart contract

But here's the catch: **your yield source is endogenous** (comes from the same volatile asset), so you're not creating stability — you're just redistributing risk. STRC's "magic" is that Strategy can perpetually raise external capital because they're a listed company with institutional access.

---

## Bottom Line for the Desk

STRC is a **synthetic money-market fund** for BTC-bulls who want yield without direct volatility exposure. The financial engineering is clever:

- Monthly dividend = liquidity profile of MMF
- Variable rate tied to SOFR = institutional comfort
- Overcollateralized by BTC = asset-backed narrative
- Cumulative + dividend stopper = seniority protection

But **it's fundamentally a TradFi instrument**. The yield comes from continuous capital formation and BTC appreciation expectations. You can't replicate that purely on-chain without either (a) endogenous yield sources (unstable) or (b) some off-chain entity guaranteeing cash flows (which makes it RWA again).

If you wanted to pitch a "DeFi STRC," you'd need to explain where the 9% yield comes from that doesn't collapse in a BTC drawdown. That's the structuring puzzle.
