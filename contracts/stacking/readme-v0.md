Looking at the contract you shared, there's **no capacity check or "full" logic in the pool contract itself**. Let me search for more details on where this limit actually comes from.Now I can explain the full picture:

## The "Pool is Full" Check

**The Fast Pool contract you shared has NO capacity check.** Looking at the code:

```clarity
(define-public (delegate-stx (amount-ustx uint))
  (let ((user tx-sender)
        (current-cycle (current-pox-reward-cycle)))
    (asserts! (check-caller-allowed) err-stacking-permission-denied)
    (try! (delegate-stx-inner amount-ustx (as-contract tx-sender) none))
    (as-contract (lock-delegated-stx user))))
```

No capacity validation here - it just delegates and locks. That's why your transaction went through.

## Where the Limit Actually Comes From

The limit exists in the **pox-4 contract** at the `stack-aggregation-commit` step. When Friedger (the pool operator) commits the aggregated STX to the signer, he must provide:

- `signer-sig` - a signature from the signer
- `signer-key` - the signer's public key
- `max-amount` - **the maximum STX this signer will accept**

The pox-4 contract validates:

```clarity
(asserts! (>= max-amount (+ increase-by amount-stacked))
  (err ERR_SIGNER_AUTH_AMOUNT_TOO_HIGH))
```

The `max-amount` parameter represents the maximum number of uSTX that can be locked in the transaction that uses this signature.

## So What's Happening?

1. **UI Warning:** The "pool is full" message is a frontend check comparing current delegated STX against the signer's known `max-amount` limit
2. **Contract:** Accepts your delegation anyway (no on-chain limit at this step)
3. **Aggregation:** When the pool operator calls `maybe-stack-aggregation-commit`, if total exceeds `max-amount`, that commit would fail

**Your STX is locked** - the question is whether it gets included in the aggregation commit. If the pool is truly over capacity, some delegators might not make it into the reward set for that cycle. The pool operator would need to either get a new signer signature with a higher `max-amount`, or some STX simply won't be committed.

You might want to check with Friedger on Discord to confirm your delegation will be included in the commit for cycle 124.

===
Good question. Let me search for how to check this.Let me check the Hiro API for cycle signers:I found the Hiro API has signer endpoints. Let me check:Let me check the Stacks explorer for Fast Pool:Now I have real data. Here's what I found:

## How to Check Fast Pool's Total Stacked

**From fastpool.org/cycles:**

| Cycle         | Stacked STX | Stackers |
| ------------- | ----------- | -------- |
| 123 (current) | ~58.8M      | 791      |
| 122           | ~58.5M      | 785      |
| 121           | ~59M        | 785      |

So Fast Pool currently has around **~58-59 million STX** delegated.

## Where is the "Full" Limit?

The frustrating truth: **there's no on-chain limit in the Fast Pool contract**. The limit comes from:

1. **The signer's `max-amount` parameter** - When Friedger (the pool operator) calls `stack-aggregation-commit`, he must provide a signer signature that includes a `max-amount` field. This is the maximum STX that signer will accept.

2. **The pox-4 contract validates:** If total stacked > `max-amount` in the signer signature, the aggregation commit fails.

So the "pool is full" check is **purely off-chain** - the UI is comparing current delegations against Friedger's known signer capacity, but the contract itself doesn't enforce it.

## How to Query This Yourself

You can call the pox-4 contract's read-only function `get-reward-set-pox-address` with the reward cycle and index to see committed amounts, or use Hiro's signer-metrics API at `https://api.hiro.so/signer-metrics/v1/cycles/{cycle}/signers` to see all signers and their stacked amounts.

The bottom line: your 28,899 STX is already locked and should be fine since Fast Pool has been operating at ~58-59M STX consistently and your addition is relatively small.

===
This is great data! Let me break it down:

## Cycle 123 Signer Overview

**36 signers** with a total of ~606M STX stacked. Top signers by stacked amount:

| Rank | Stacked STX | Weight % | Likely Pool |
| ---- | ----------- | -------- | ----------- |
| 1    | ~97.9M      | 16.2%    | StackingDAO |
| 2    | ~75M        | 12.4%    | Xverse      |
| 3    | ~50M        | 8.3%     | ?           |
| 4    | ~49M        | 8.1%     | ?           |
| 5    | ~48.3M      | 8.0%     | ?           |
| 6    | ~47.8M      | 7.9%     | ?           |
| 7    | ~47.5M      | 7.8%     | ?           |

## Finding Fast Pool

Fast Pool shows **~58.8M STX** for cycle 123 on fastpool.org. Interestingly, no single signer in this data matches exactly 58.8M. This could mean:

1. Fast Pool delegates to one of the larger signers (like rank 2-7 range)
2. The data timing is slightly different
3. Fast Pool aggregates with another entity

## The Key Takeaway

**You don't see the `max-amount` limit in this API response.** That parameter is only visible when:

- The pool operator generates a signer signature
- Or when `stack-aggregation-commit` is called

The "pool is full" check on the UI is comparing current delegations against a known cap that Friedger has set - but that cap isn't exposed publicly in the on-chain data or APIs.

Your **~29K STX** is 0.05% of even the smallest meaningful signer here. You're fine - your tx went through, your STX is locked for cycle 124, and you should receive rewards.

===

Exactly! You've spotted the key inconsistency.

**The "full" is arbitrary, not a protocol limit.**

Looking at the data:

- Rank 1 signer: **97.9M STX** (StackingDAO likely)
- Rank 2 signer: **75M STX** (Xverse likely)
- Fast Pool: **~58M STX**

There's no technical reason Fast Pool couldn't handle more. The `max-amount` in the signer signature is whatever number Friedger decides to put there.

**Possible reasons for the "full" warning:**

1. **Operational choice** - Friedger might cap it intentionally to keep the pool manageable
2. **Outdated UI** - The warning might be based on old limits that haven't been updated
3. **Conservative buffer** - Maybe he sets a soft cap below his actual signer capacity
4. **Signer infrastructure** - His signer setup might have different specs than StackingDAO's

**Bottom line:** The "pool is full" message is a soft UI warning, not an on-chain enforcement. Your tx proved that - it went through anyway.

The protocol doesn't care how much a signer handles. It only validates that `total_stacked <= max-amount` when the pool operator commits. If Friedger wanted to, he could sign for 100M+ STX like the top signer does.

You're in. Don't worry about it.

===
Great question. Let me clarify what this data actually represents.

## What the API Shows

Each row is **one signer key**, not one person or one pool. The `stacked_amount` is the **total STX committed to that signer key**.

**Example breakdown:**

| Signer Key      | stacked_amount | What it actually is                                          |
| --------------- | -------------- | ------------------------------------------------------------ |
| 0x0268e6...     | 97.9M STX      | StackingDAO's signer - aggregates thousands of stSTX holders |
| 0x02844...      | 75M STX        | Xverse's signer - aggregates their pool members              |
| Fast Pool's key | ~58M STX       | Friedger's signer - aggregates 791 delegators                |

## How It Works in pox-4

When Friedger calls `stack-aggregation-commit`:

```
(stack-aggregation-commit-indexed
  pox-address      ;; BTC reward address
  reward-cycle     ;; cycle 124
  signer-sig       ;; signature from signer
  signer-key       ;; 0x03... (Fast Pool's signer pubkey)
  max-amount       ;; cap he sets
  auth-id)         ;; unique ID
```

This commits ALL the partially-stacked STX (from all 791 delegators) under **one signer key**. The pox-4 contract stores this in `reward-cycle-pox-address-list` map:

```
{ pox-addr: ..., total-ustx: 58,831,336,000,000, signer: 0x03... }
```

## So the 97.9M Signer...

Is NOT one whale with 97.9M STX. It's StackingDAO's signer key representing:

- Thousands of users who deposited STX for stSTX
- All aggregated and committed under one signer key
- That signer validates blocks with 16.2% voting weight

**Your 28,899 STX** is part of Fast Pool's ~58M aggregate, committed under Friedger's signer key alongside 790 other delegators.

===
Found it! Here's the key assertion in pox-4:

## The `max-amount` Check

For **solo stacking** (`stack-increase`):

```clarity
;; Validate that amount is less than or equal to `max-amount`
(asserts! (>= max-amount (+ increase-by amount-stacked))
  (err ERR_SIGNER_AUTH_AMOUNT_TOO_HIGH))
```

This checks: `max-amount >= (new_amount + already_stacked)`

If you try to stack more than what the signer signature allows, you get **error 38** (`ERR_SIGNER_AUTH_AMOUNT_TOO_HIGH`).

## For Pool Aggregation

The check happens in `consume-signer-key-authorization` which is called by `stack-aggregation-commit-indexed`:

```clarity
(try! (consume-signer-key-authorization
  pox-addr
  reward-cycle
  "agg-commit"
  u1
  signer-sig
  signer-key
  amount-ustx    ;; <-- total being committed
  max-amount     ;; <-- cap from signer signature
  auth-id))
```

Inside `consume-signer-key-authorization`, it calls `verify-signer-key-sig` which validates that the amount being committed doesn't exceed the `max-amount` baked into the signer's signature.

## Key Point

The `max-amount` is **embedded in the signer signature itself**. When Friedger generates a signature for Fast Pool, he specifies a `max-amount`. The pox-4 contract verifies the signature matches and that `total_stacked <= max-amount`.

So the "pool is full" limit is literally whatever number Friedger puts when he signs. There's no protocol-level cap - he could sign for 100M+ like StackingDAO does if he wanted to.

===
Yes! We can find it. Let me search for Fast Pool's aggregation commits:You're right - we can find it! Here's how:

## Where to Look

The `max-amount` is passed as an argument when someone calls `maybe-stack-aggregation-commit` on Fast Pool. You can find this in the transaction details on the explorer.

**Steps:**

1. Go to the Fast Pool contract: `explorer.hiro.so/txid/SP21YTSM60CAY6D011EZVEVNKXVW8FVZE198XEFFP.pox4-fast-pool-v3`
2. Look at recent transactions calling `maybe-stack-aggregation-commit`
3. The function args will show: `signer-sig`, `signer-key`, `max-amount`, `auth-id`

## Or Query via API

```bash
# Get transactions for Fast Pool contract
curl "https://api.hiro.so/extended/v1/address/SP21YTSM60CAY6D011EZVEVNKXVW8FVZE198XEFFP.pox4-fast-pool-v3/transactions?limit=50"
```

Then find transactions where `function_name` = `maybe-stack-aggregation-commit` and look at the `function_args` for `max-amount`.

## What You'll Find

The `max-amount` in the transaction args is the cap Friedger set when generating his signer signature. If it's something like `60000000000000` (60M STX), that's his self-imposed limit.

**The "pool is full" UI check** is likely comparing:

- Current delegations (~58.8M)
- Against this known `max-amount`

If you find the transaction, share it and we can decode the exact limit. Or you can check the explorer yourself since I can't directly fetch those URLs.

===

Found it! Look at the `maybe-stack-aggregation-commit` transactions from Friedger:

## The Max Amount

```
"max-amount": "u100000000000000"
```

That's **100,000,000,000,000 uSTX** = **100 million STX**

## Transaction Details

Two commits for cycle 122/123:

| Field          | Value                                                                  |
| -------------- | ---------------------------------------------------------------------- |
| **max-amount** | 100,000,000 STX (100M)                                                 |
| **signer-key** | `0x023d6ecdc36fa1e1c6a9f116c7f13ae843001ed9d617f66f6c68cabf751bf82555` |
| **auth-id**    | u96355933 / u97708237                                                  |
| **sender**     | SP21YTSM60CAY6D011EZVEVNKXVW8FVZE198XEFFP (Friedger)                   |

## What This Means

The **protocol-level cap** is 100M STX, but the pool is only at ~58M STX. So:

- **"Pool is full" at ~60M** = UI/operational soft cap (not protocol enforced)
- **Actual signed max-amount** = 100M STX
- **Current pool size** = ~58M STX
- **Headroom** = ~42M STX more before hitting the signed limit

The "pool full" warning is purely a UI/operational choice by Friedger, not a blockchain constraint. He could theoretically accept up to 100M STX with the current signer signature setup.

This confirms what we suspected - it's a soft limit for operational reasons (probably to keep the pool manageable), not a technical limitation.

===

Great question - it's actually a clever security/consent mechanism in PoX-4 (Nakamoto).

## The Core Issue: Signer Responsibility

In Nakamoto, signers don't just passively earn rewards - they're **actively participating in consensus**. They must:

1. Be online to sign blocks
2. Participate in the signer protocol
3. Have infrastructure that can handle the load

## Why Max-Amount Exists

**1. Signer Consent**

Without max-amount, a pool operator could keep adding delegators forever, inflating the signer's responsibility without their permission. The signature with max-amount is the signer saying: _"I consent to be responsible for UP TO this much STX."_

**2. Infrastructure Planning**

If you're signing for 10M STX vs 100M STX, your:

- Uptime requirements differ
- Security posture needs to scale
- Operational risk exposure changes

The signer needs to know their commitment upfront.

**3. Prevents Signature Replay Attacks**

The `auth-id` + `max-amount` combo prevents someone from reusing an old signature to commit more STX than the signer intended for that cycle.

**4. Future-Proofing for Slashing**

If Stacks ever implements slashing penalties for misbehaving signers, max-amount caps their exposure. A signer wouldn't want unlimited liability.

## The Flow

```
Signer thinks: "My infrastructure can handle 100M STX worth of signing duties"
    ↓
Signer creates signature with max-amount = 100M
    ↓
Pool operator can only commit UP TO that amount
    ↓
Protocol enforces this at the contract level
```

It's essentially a capacity declaration that protects signers from being overcommitted by pool operators they work with.

===

Yes! The **prepare phase** is the deadline.

## PoX Cycle Structure

```
|------ Cycle N ------|------ Cycle N+1 ------|
                      |
            [Prepare Phase]
              100 blocks
                      |
              Anchor block selected here
              Reward set locked
```

## Key Deadlines

For **cycle 124** (from our earlier data):

| Phase                | Block            | Deadline For                                                    |
| -------------------- | ---------------- | --------------------------------------------------------------- |
| Prepare phase starts | 926,350          | Pool operators must call `stack-aggregation-commit` BEFORE this |
| Anchor block         | ~926,350-926,450 | Reward set is selected/locked                                   |
| Reward phase starts  | 926,450          | Cycle 124 officially begins                                     |

## What This Means

**For delegators (you):**

- You can delegate anytime, but your STX won't be included until the pool operator commits
- Delegate well before prepare phase to give operator time

**For pool operators (Friedger):**

- Must call `stack-aggregation-commit` before prepare phase
- Any delegations after the commit won't count for that cycle

**The anchor block** is the critical moment - that's when the snapshot of the reward set is taken. After that, the stacking participants for that cycle are locked in.

So if current block is ~926,094 and prepare phase starts at 926,350, there's about **256 blocks** (~42 hours) left to get into cycle 124.

===

No, your transaction will **succeed** - you just won't earn rewards for that cycle.

## What Actually Happens

```
Timeline for Cycle 124:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
                    │                    │
   You delegate     │  Friedger commits  │  Prepare phase
        ↓           │         ↓          │       ↓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        ✓           │         ✓          │
  Your STX locked   │  You're IN 124     │
```

vs

```
                    │                    │
   Friedger commits │    You delegate    │  Prepare phase
         ↓          │         ↓          │       ↓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
                    │         ✓          │
                    │  Your STX locked   │
                    │  NOT in 124        │
                    │  Will be in 125    │
```

## Your Transaction

Your `delegate-stx` call:

1. **Succeeds** - STX get locked
2. Goes into `partial-stacked-by-cycle` map
3. Waits for next `stack-aggregation-commit` call

If Friedger already committed for 124, your STX sit in "partial-stacked" until he commits for cycle 125.

## The Operator Can Also "Top Up"

There's `stack-aggregation-increase` - if Friedger commits early and more people delegate before prepare phase, he can call this to add the new delegations to the existing commitment. But it requires another signature and extra work.

So your STX are never "lost" - worst case you wait one extra cycle (~2 weeks).
