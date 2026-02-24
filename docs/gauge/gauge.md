# Idea Draft: Gauge

---

## Background

### How It Works Today

**V2-pool gauge:** LPs deposit ERC20 pool tokens. The Voter pushes a lump sum of
AERO once per epoch. The gauge computes a reward rate that drains the amount by
epoch end. Fee collection is bundled into the same call. Rewards accrue via a
Synthetix accumulator — pro-rata to staked balance over time.

**CL-pool gauge (Slipstream):** LPs stake NFT positions. The Voter pushes AERO
the same way. The gauge delegates reward distribution to the pool, which tracks
a per-tick reward growth accumulator. Only in-range staked liquidity earns
emissions. The pool updates in-range staked liquidity on every tick crossing
during swaps. Fee collection is also bundled with emission notification.

**Both gauge types:** Single reward token (AERO). No LP incentive mechanism.
Epoch-driven reward rates. Fee forwarding bundled with emission notification.

### Why Change

> _From this point, the draft uses v3 terminology: votes → allocations, voting →
> allocating. See [Terminology](../overview.md#terminology) for the full
> mapping._

- **Continuous voting replaces epochs.** The gauge's reward rate can change at
  any time as votes shift, not just once per epoch.
- **Rate-based emissions.** The LeafVoter assigns a reward rate (tokens/sec)
  rather than transferring a lump sum.
- **Fee collection decoupled.** Fees are flushed by the LeafVoter on every vote
  state change, not bundled into the emission notification.

---

## What Changes

### 1. LeafVoter Sets the Reward Rate Directly

The gauge no longer receives a lump sum and computes its own rate. Rate updates
from root update the LeafVoter's chain-level state. Individual gauges settle
lazily against this state on their next interaction (claim, deposit, withdraw),
picking up whatever rate the LeafVoter currently assigns them.

When the LeafVoter calls the gauge with a rate update (passing the proposed
allocated rate), the gauge evaluates its own cap — fetched from the factory
during the call — and returns the resulting effective rate to the LeafVoter. The
LeafVoter stores this returned value internally alongside the allocated rate.
The gauge has no internal unused emissions accumulator; unused emission tracking
remains entirely at the LeafVoter level.

There is no epoch-aligned period finish and no rate recalculation. Emissions
accrue continuously.

Applies to both gauge types.

### 2. LPs Receive xTOKEN, Not TOKEN

When LPs claim emissions, the gauge mints **xTOKEN** (a local receipt token)
instead of transferring real TOKEN. xTOKEN is 1:1 redeemable for TOKEN on root
via the Voter (see xTOKEN and Voter idea drafts). The gauge does not hold or
receive TOKEN.

Applies to both gauge types.

### 3. Fee Collection Is Triggered Externally

The LeafVoter triggers fee collection on every allocation state change. The
gauge collects fees from its pool and forwards them to the fee reward contract —
but the trigger comes from outside rather than being bundled with the reward
rate update. Fees are settled more frequently.

Applies to both gauge types.

### 4. No Epoch Alignment

All epoch-related behavior is removed: period finish, historical reward rate
tracking by epoch, and epoch-boundary rate calculation. The reward rate is
continuous and open-ended.

Applies to both gauge types.

### 5. Nominated Recipient on Claim

When an LP claims emissions, they can specify a destination address to receive
the xTOKEN. This matches the pattern used by the v3 reward contracts.

Applies to both gauge types.

### 6. Referral Fee on Emissions

When an LP claims xTOKEN emissions, the gauge queries the factory for the
gauge's current referral address and share. If both are set and the share is
non-zero, that portion is split off and minted directly to the referral address
— the LP receives the remainder. If no referral is configured, the full amount
goes to the LP.

See [gauge-creation.md](../gauge-creation/gauge-creation.md) for how values are
set at creation and [gauge-factory.md](gauge-factory.md) for post-creation state
management.

Applies to both gauge types.

### 7. CL-Pool Emission Distribution

Unchanged from Slipstream. The pool tracks a per-tick reward growth accumulator.
Only in-range staked liquidity earns emissions. The pool updates in-range staked
liquidity on tick crossings during swaps.

### 8. Early Unstake Penalty

LPs who withdraw before a minimum number of blocks have elapsed since their
deposit forfeit a portion of their accrued emissions. The gauge reads the
applicable minimum block count and penalty rate from its factory at withdrawal
and emissions claim.

If the LP meets or exceeds the minimum, the full accrued amount accrues. If not,
the penalty rate is applied and the gauge reports the forfeited share to the
LeafVoter as an unused emissions amount.

Setting the number of blocks or the rate to zero disables the penalty.

Applies to both gauge types. New LP deposits always reset the counter
(previously accrued rewards are preserved before the reset).

### 9. Operator Approval for Router Composability

Both gauge types add ERC20-style operator approvals so external contracts
(primarily the Router) can withdraw staked assets and claim rewards on behalf of
users:

- `approve(address operator, uint256 amount)` /
  `allowance(address owner, address operator)` — bounded approval for staked
  balance, identical to ERC20.
- `withdraw(uint256 amount, address owner)` — when called by an approved
  operator, deducts from `owner`'s staked balance, decrements allowance, and
  sends tokens/NFT to `msg.sender`. When called by the owner, sends to
  `msg.sender` as today.
- `getReward(address account)` — extended authorization. In addition to
  `account` and `voter`, an approved operator can call this. Rewards are sent to
  `msg.sender` (the operator) rather than `account`, enabling the Router to
  receive rewards into its transient balance for further composition (e.g.
  compound into LP).

This enables atomic composed flows through the Router:
`UNSTAKE → REMOVE_LIQUIDITY → SWAP` or `CLAIM → SWAP → ADD_LIQUIDITY → STAKE`.
See the [Router idea draft](../metarouter/metarouter.md) for the full design.

Both V2 and CL gauges share the same `approve`/`withdraw`/`getReward` interface
so the Router (and other integrators) doesn't need to know which gauge type it's
talking to. For CL gauges, `amount` in `approve` is not meaningful (positions
are NFTs, not fungible balances) — any non-zero value authorizes the operator
for all positions owned by the approver.

### What Stays the Same

- **LP staking mechanics** — deposit/withdraw for v2 (ERC20), deposit/withdraw
  for CL (NFT). Unchanged per type.
- **Emission accumulators** — Synthetix for v2, pool-delegated reward growth for
  CL. Unchanged per type.
- **Withdrawals always allowed** — deposits and withdrawals are never blocked,
  regardless of emission rate or cap.
- **Pool fee collection** — the gauge still pulls fees and forwards them to the
  fee reward contract. Only the trigger changes.

---

## How the Changes Interact

```mermaid
graph LR
    LV[LeafVoter] -- "updateRewardRate (effective)" --> G[Gauge]
    GF[GaugeFactory] -- "staking config + referral share" --> G
    LV -- "collectFees" --> G
    G -- "fees" --> FR[Fees Reward]
    G -- "mint xTOKEN" --> LP[LP Stakers]
    G -- "report forfeit" --> LV
    LP -- "deposit / withdraw" --> G
    R[Router] -- "deposit / withdraw / claim<br/>(as approved operator)" --> G
    P[Pool] -- "swap fees" --> G
```

### Allocation Change Settles a Gauge

When an allocation changes on a specific gauge, the LeafVoter eagerly settles
that gauge before applying the new weights. Unaffected gauges settle lazily on
their next interaction.

```mermaid
sequenceDiagram
    autonumber
    participant LV as LeafVoter
    participant G as Gauge
    participant GF as GaugeFactory
    participant FR as Fees Reward
    participant P as Pool

    note over LV: Allocation arrives affecting this gauge

    LV->>G: collectFees()
    G->>P: claimFees()
    P-->>G: token0 + token1 fees
    G->>FR: deposit fees
    note over FR: Fees split among stakers<br/>by current weight

    LV->>G: rate update (proposedRate)
    G->>GF: query cap
    GF-->>G: cap
    note over G: effectiveRate = min(proposedRate, cap)<br/>Settle LP accumulator at old rate<br/>Store new effective rate
    G-->>LV: effectiveRate
    note over LV: unusedDelta = (allocatedRate - effectiveRate) × elapsed<br/>Add to chain unused accumulator<br/>Store effectiveRate, allocatedRate, timestamp for gauge
    note over G: LPs now accrue xTOKEN at effectiveRate
```
