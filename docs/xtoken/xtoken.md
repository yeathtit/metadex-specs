# Idea Draft: xTOKEN (Emission Receipt Token)

---

## Background

### Why This Exists

In the federated model, emissions are allocated per-chain but real TOKEN stays
on Base. LPs on leaf chains need something to receive when they claim gauge
emissions. The receipt token — **xTOKEN** — fills this role: a local ERC20 on
each leaf chain, minted 1:1 against emissions owed, redeemable for real TOKEN on
Base.

---

## What Changes

### 1. Local Receipt Token per Chain

Each chain (including root) has its own xTOKEN token. When an LP claims
emissions from a gauge, the gauge mints xTOKEN to the LP instead of transferring
TOKEN. This is true on every chain — root is not a special case.

Minting is permissioned to gauges registered on the LeafVoter and the LeafVoter
itself (for early unstake penalty net payouts). No other address can mint.

### 2. Message-Based Redemption

Redemption is a single-step operation initiated on the leaf chain. The user
calls redeem on the LeafVoter, which burns xTOKEN locally and sends a
cross-chain message to the Voter on root. The Voter settles the chain's
accumulator, verifies the ceiling, mints TOKEN via the Minter, and delivers
TOKEN to the user's recipient address on root.

On remote chains, this uses a cross-chain REDEEM message via the adapter pair.
On root, the same flow executes via a local adapter — same-transaction call, no
Hyperlane.

xTOKEN is minted on each chain by gauges and burned on the same chain on
redemption. The cross-chain message (or same-tx call on root) — not a token
transfer — triggers the TOKEN release. See the
[message passing idea draft](../message-passing/message-passing.md) for the
REDEEM message flow.

### 3. Redeemable 1:1 for TOKEN

The exchange rate is always 1:1. The Voter's per-chain ceiling ensures total
redemptions for a chain never exceed what the Voter has accrued. See
[Voter idea draft](../voter/voter.md) section 5.

### 4. Local Tradability

xTOKEN is a standard ERC20 on each leaf chain. LPs can hold it, trade it on
local DEXes, or use it in DeFi before redeeming. Its value should track TOKEN
1:1 given the redemption guarantee, but local market pricing may vary.

### What Stays the Same

- **LP claiming mechanics** — LPs still call the gauge to claim. The only
  difference is the token they receive.
- **Reward accumulator** — the gauge's Synthetix-style accumulator is unchanged.
  The "how much" is the same; only the "what token" changes.

---

## How the Changes Interact

```mermaid
graph LR
    G[Gauge] -- "mint xTOKEN" --> LP[LP]
    LP -- "trade locally" --> DEX[Local DEX]
    LP -- "redeem" --> LV[LeafVoter]
    LV -- "burn xTOKEN" --> X[xTOKEN]
    LV -- "REDEEM message" --> V[Voter - Root]
    V -- "TOKEN" --> LP2[LP on Root]
```

### Claim and Redeem Flow

```mermaid
sequenceDiagram
    autonumber
    participant LP as LP (Leaf Chain)
    participant G as Gauge
    participant LV as LeafVoter
    participant X as xTOKEN
    participant V as Voter (Root)
    participant MI as Minter

    LP->>G: claim emissions
    G->>X: mint xTOKEN to LP
    note over LP: LP holds xTOKEN on leaf chain

    LP->>LV: redeem(amount, recipient)
    LV->>X: burn xTOKEN from LP
    LV-->>V: REDEEM message via adapter
    note over V: Settle chain accumulator
    note over V: Verify totalRedeemed + amount lte ceiling
    V->>MI: mint(amount + splitterShare)
    MI-->>V: TOKEN
    V-->>LP: TOKEN to recipient on root
```
