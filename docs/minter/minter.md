# Idea Draft: Minter (v3)

---

## Background

### How It Works Today (v2)

The Minter emits AERO on a fixed weekly schedule. It starts at 15M AERO/week and
decays by 1% per epoch. Once total supply drops below a threshold, it switches
to tail emissions (0.30% of total supply per week, adjustable by governance via
nudge).

Each epoch, a keeper calls `updatePeriod()`. The Minter calculates the weekly
emission, mints AERO, and distributes it three ways: team allocation (5%),
ve(3,3) rebases to the RewardsDistributor, and the remaining emission to the
Voter via `notifyRewardAmount`. The Voter receives a lump sum and distributes it
across gauges via its accumulator.

The emission schedule is fully autonomous — no human input determines the rate
beyond the initial constants and the ±1 bps tail nudge.

### Why Change

- **Continuous emissions:** The v3 Voter operates on a per-second reward rate,
  not weekly lump sums. The Minter must match.
- **Fee-responsive stimulus:** The fixed decay schedule ignores protocol
  revenue. Emissions should track actual fee generation — overpaying for fees to
  retain liquidity while managing inflation. The rate is computed off-chain
  (multiplier × observed fees) and set on the Minter. Future automation can be
  handled by a separate contract for modularity.
- **Manual control initially:** The optimal emission formula is unknown. Rather
  than locking in a formula, the rate should be manually adjustable, with a path
  to automation via a separate rate-setting contract later.
- **Pull model:** TOKEN no longer moves eagerly from Minter to Voter. The Minter
  mints on demand when triggered by redemptions.

---

## What Changes

### 1. Per-Second Emission Rate

The Minter maintains a global emission rate (tokens per second) instead of a
weekly lump sum. This rate goes entirely to the Voter for liquidity emissions —
the Voter is not shafted. The Voter's accumulators track this full rate.

There is no epoch boundary, no `updatePeriod()`, and no keeper. The rate is
continuous and open-ended until explicitly changed. The Minter has no knowledge
of fees or multipliers — it only stores and enforces a rate.

### 2. Manual Rate Updates (Initially)

Rate updates are triggered manually by an authorized operator role. Governance
assigns the operator; the operator computes the desired rate off-chain (based on
observed fees, a stimulus multiplier, or any other methodology) and sets it on
the Minter. Rate changes are immediate — no smoothing or ramping. Each update is
bounded by a governance-settable maximum percentage change (initially 20%) to
prevent accidental or malicious spikes, and a governance-settable minimum
cooldown between updates prevents rapid successive changes from compounding past
the bound. The Minter propagates the new rate to the Voter, which settles all
chains, applies the new rate, recomputes per-chain rates, and dispatches rate
updates to each LeafVoter. The number of supported chains is small and the
update is paid for by the team (see Voter idea draft, section 4).

The update cadence is flexible — it could be daily, weekly, or as-needed. There
is no fixed schedule. If no update occurs, the current rate persists
indefinitely. Future automation would be a separate contract that calls the
Minter to set the rate — the Minter itself stays simple and immutable.

### 3. Mint on Redeem

The Minter no longer actively transfers TOKEN. Instead, when xTOKEN is redeemed,
the Voter settles the chain's accumulator (updating the ceiling) and calls the
Minter to mint exactly the amount being redeemed — not the full accumulated
delta. The Voter's accumulator serves as a safety ceiling; actual minting tracks
real demand.

The Minter mints two portions: the **redeemed amount** (sent to the redeemer's
recipient address on root) and the **Splitter share** (minted on top, sent to
the Splitter). This is the same behavior as v2 — the Splitter share is additive
and the Voter's accumulators are never reduced. Divergence between allocated
(ceiling) and redeemed (actual) is expected — gauge caps, non-active gauges, and
zero stakers mean claims are typically less than allocations.

### 4. Removal of Fixed Decay and Rebases

The autonomous weekly decay (99% per week) and tail emission mode are removed.
The emission rate is set explicitly, not computed from a formula.

ve(3,3) rebases (growth distributed to the RewardsDistributor) are removed. The
Minter no longer calculates or distributes rebases.

### 5. Team Rate Sends to Splitter

The Minter's team rate mechanism is unchanged from v2 — same percentage, same
guard rails, same implementation. The only difference is the recipient: instead
of sending to a team address, the Minter sends to the **Splitter** contract,
which can distribute the allocation further (team, grants, partnerships, etc.).
See the Splitter idea draft.

### What Stays the Same

- **TOKEN** — the emission token is unchanged.
- **On root** — the Minter remains a root chain contract.

---

## How the Changes Interact

```mermaid
graph TD
    O[Operator] -- "set emission rate" --> MI[Minter]
    MI -- "global emission rate" --> V[Voter]
    V -- "per-chain rates" --> LV1[LeafVoter A]
    V -- "per-chain rates" --> LV2[LeafVoter B]
    LV1 -- "REDEEM" --> V
    LV2 -- "REDEEM" --> V
    V -- "mint on redeem" --> MI
    MI -- "TOKEN" --> V
    MI -- "Splitter share" --> S[Splitter]
    V -- "TOKEN" --> R[Redeemer]
```

### Rate Update Flow

```mermaid
sequenceDiagram
    autonumber
    participant O as Operator
    participant MI as Minter
    participant V as Voter

    O->>MI: setEmissionRate(newRate)
    MI->>V: updateGlobalRate(newRate)
    note over V: Settle all chains at old rate
    note over V: Apply new global rate
    note over V: Recompute per-chain rates
```

### Redemption and Mint Flow

```mermaid
sequenceDiagram
    autonumber
    participant LV as LeafVoter (Leaf)
    participant V as Voter (Root)
    participant MI as Minter
    participant S as Splitter
    participant R as Recipient

    LV-->>V: REDEEM message (amount, recipient)
    note over V: Settle chain accumulator (advance ceiling)
    note over V: Check: totalRedeemed + amount lte ceiling
    V->>MI: mint(amount + splitterShare)
    MI-->>V: TOKEN (redeemed amount)
    MI-->>S: TOKEN (splitter share)
    V->>R: TOKEN
```
