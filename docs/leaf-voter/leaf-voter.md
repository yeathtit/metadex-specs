# Idea Draft: LeafVoter

---

## Background

### How It Works Today (v2)

The Voter on Base manages all voting, emission distribution, and gauge lifecycle
in a single contract. Votes are static (no decay), emissions are epoch-based
(weekly lump sums), and a keeper distributes to gauges. Voting is restricted to
once per epoch, a distribute window blocks voting at epoch start, and a special
window restricts late-epoch voting to whitelisted NFTs.

### Why Change

> _From this point, the draft uses v3 terminology: votes → allocations, voting →
> allocating. See [Terminology](../overview.md#terminology) for the full
> mapping._

The monolithic Voter is being **split into two contracts**: the **Voter** (on
root, where users assign allocations across chains) and the **LeafVoter** (on
each chain, managing local gauges and reward rates). This idea draft covers the
LeafVoter; the Voter is covered separately.

The split serves two purposes:

- **Gradual feature rollout.** Continuous allocation can ship immediately — the
  Voter on root updates chain-level reward rates on the LeafVoter whenever
  allocations change, and the LeafVoter rebalances gauges locally. Local
  allocation (users allocating directly on-chain) is a separate feature that can
  be toggled on per chain later, without changing the LeafVoter's core logic.
- **Multi-chain support.** Each chain gets a LeafVoter that is self-contained
  for accrual — managing its own gauges, distributing fees and incentives, and
  accruing emissions without querying root. The Voter on root coordinates
  emission allocation across chains. The LeafVoter receives everything it needs
  (allocations, staking weight, decay schedules, chain reward rate) from the
  Voter. Settlement (xTOKEN redemption) sends a message to root, where TOKEN is
  minted and delivered.

---

## What Changes

### 1. Per-Chain Voter in the Federated Model

A LeafVoter is deployed on every chain as part of its leaf deployment (pool
factory, gauge factory, rewards factory, LeafVoter, etc.). The Voter on root
treats all LeafVoters identically — including the one on root itself.

The LeafVoter manages only the gauges and allocations on its own chain. It does
not interact with the Minter or VotingEscrow directly — those remain on root,
coordinated by the Voter.

Onboarding a new chain has no deployer dependency — the leaf deployment is
deployed independently, then the LeafVoter (and its orchestrator) is registered
on the Voter. Once registered, allocations and reward rates flow automatically.

### 2. Dual Entry Path for Allocation

Allocations reach the LeafVoter through two paths:

- **Root allocation (default):** Users allocate on root via the Voter. The Voter
  propagates the allocation to the appropriate LeafVoter via cross-chain
  message. This is the only path at launch.
- **Local allocation (future, per-chain toggle):** When enabled for a chain,
  users allocate directly on the LeafVoter. Both paths can be active
  simultaneously — root allocation from root remains available when local
  allocation is enabled, as some use cases (e.g. multisig allocators) may find
  root-based allocation logistically simpler.

In either case, the LeafVoter stores the allocator's token ID, operator address,
staking weight, and decay schedule locally. The operator is specified during
allocation propagation — this accommodates multisigs and other contracts that
may not share the same address across chains and need to nominate a
chain-specific operator. This makes the LeafVoter self-contained — it can
evaluate staking weight and authorize operators at any future time without
querying the VotingEscrow.

### 3. Chain Reward Rate Replaces Emission Distribution

The LeafVoter does not receive emission tokens or interact with the Minter
directly. Instead, it maintains local state — `chainWeight`, `totalVoteWeight`,
and `minterRate` — received as deltas and updates from the Voter via cross-chain
messages. From these, it computes the **chain reward rate**
(`chainRate = chainWeight / totalVoteWeight × minterRate`) locally. This rate
represents the amount of emissions per second allocated to this chain. The
Voter's per-chain accumulator on root independently tracks total TOKEN owed to
each chain using the same inputs (see Voter idea draft). Gauges on the leaf
chain mint xTOKEN (a local receipt token) to LPs on claim; real TOKEN is
redeemed on root via the Voter (see xTOKEN and Voter idea drafts).

When allocations change, the LeafVoter rebalances this rate among its gauges in
proportion to their allocation weight. The core invariant: **the sum of all
gauge reward rates must not exceed the chain reward rate.** If no allocations
exist on a chain, it simply receives no emissions — the rate is proportional to
allocations.

**Rate consistency.** Every weight or `minterRate` change on root is immediately
followed by dispatch. The leaf computes the same rate as root from identical
inputs, so rates converge exactly once all in-flight messages are delivered. See
Voter idea draft, section 3 (propagation invariant).

**Delta-based updates.** Messages carry weight deltas rather than absolute
values. Since deltas are commutative, message order does not affect the final
state — all messages are applied regardless of arrival order, and no messages
are ever skipped. If messages arrive out of order, the faster message applies
partial state. When the slower message lands, both deltas are applied and the
state is complete. Messages whose activation timestamp falls at or behind
`lastUpdate` still apply their deltas without triggering settlement. See
[synchronization.md](../synchronization/synchronization.md) section 2.

### 4. Fee Collection on Allocation State Change

The LeafVoter triggers fee collection on every allocation state change. When an
allocation arrives (from root or locally), the LeafVoter collects fees from
affected gauges and deposits them into the corresponding fee reward contracts
before processing the allocation. This ensures fees are attributed to the
correct set of allocators at the time they were earned.

Fee collection is decoupled from rate updates — the trigger comes from
allocation processing, not from emission notification. This is a change from v2
where fee collection was bundled with the gauge's reward notification.

### 5. Gauge Creation via Modules

Gauge creation is initiated through the LeafVoter, but validation is delegated
to registered **GaugeCreationModules**. Multiple modules can be registered on a
single LeafVoter, each handling different gauge types (e.g. standard HQLA pairs,
launchpad-specific rules). The caller specifies which module to use; the module
validates the request and returns approval. The LeafVoter then handles contract
deployment and registration itself. See the gauge creation idea draft for
details.

### 6. xTOKEN Redemption

The LeafVoter handles xTOKEN redemption for its chain. When a user calls
`redeem(amount, recipient)`, the LeafVoter burns xTOKEN from the user and sends
a REDEEM message to the Voter on root via the leaf adapter. On root, the Voter
settles the chain's accumulator, verifies the ceiling, mints TOKEN, and delivers
it to the recipient.

On root, LeafVoter redemption follows the same interface but executes via the
local adapter — same-transaction call, no Hyperlane.

### 7. Emission Pausing Proxied from Root

The emergency council on root can stop emissions to any gauge by proxying a cap
update through the Voter to the LeafVoter via cross-chain message. On receipt,
the LeafVoter sets the per-gauge emission cap on the gauge factory to the value
in the delivered message (zero to pause the emissions).

There is no separate pause state — a zero emission cap is the condition. The
gauge continues to accept deposits, withdrawals, and fee collection. Its full
allocation-derived share accumulates as unused emissions on the LeafVoter (see
section 10).

### 7b. Reward Claims Proxied from Root

The LeafVoter proxies reward claim messages from the Voter. When a user claims
fees or incentives on root for a gauge on another chain, the Voter sends a
cross-chain message to the LeafVoter, which forwards the claim to the
appropriate reward contract. This allows users to collect rewards from any chain
without leaving root.

### 8. Allocation Cooldown

The allocation cooldown duration is set on the Voter and propagated to the
LeafVoter via cross-chain message. The LeafVoter applies the new cooldown
immediately when the message lands. There is no per-chain override — all chains
use the value set on root.

### 8b. Chain-Level Pause

The LeafVoter supports a chain-level pause (distinct from per-gauge emission
caps). When the chain is paused on the leaf side, the LeafVoter blocks xTOKEN
redemptions and any other outbound messages. LP operations continue normally —
staking, swapping, claiming emissions, collecting fees are all unaffected.

Pause is applied independently on the leaf (not via cross-chain message from
root) because the adapter itself may be the component being replaced. See Voter
idea draft, section 8 for the root-side pause behavior.

### 9. Rate Activation and Settlement

Allocation update messages from the Voter carry weight deltas, `minterRate`, and
an activation timestamp `T_act = root block.timestamp + latency(messageType)`.
The latency is governance-settable on the Voter per message type: allocation
updates have `latency` initially set to `0` (rate applies on arrival), while
minter rate updates and settle-all use a non-zero latency (e.g. 60s) so that all
chains receive the message before the activation time. When triggered by an
allocation, the message also carries allocation details (bundled so the rate
change and staking weight update arrive atomically). Same-chain reassignments
send allocation details only (no rate component). The LeafVoter processes
messages on arrival using a "settle into the future" model — no queue, no
pending storage.

On message arrival with activation `T_act` and weight deltas:

1. If `T_act > lastUpdate`: settle `[lastUpdate, T_act]` at the old rate
   (pre-settling a future period), apply deltas and update `minterRate`, set
   `lastUpdate = T_act`
2. If `T_act <= lastUpdate`: apply deltas and update `minterRate` immediately
   without settling — that period has already been accounted for

After applying deltas, the LeafVoter recomputes
`chainRate = chainWeight / totalVoteWeight × minterRate`.

`lastUpdate` may now be ahead of `block.timestamp`. On any user interaction at
`block.timestamp`:

- If `block.timestamp > lastUpdate`: settle `[lastUpdate, block.timestamp]` at
  the current rate
- If `block.timestamp <= lastUpdate`: no settlement needed — the period is
  already covered

Root's LeafVoter also defers activation to `T_act`, keeping all chains in sync.
See [synchronization.md](../synchronization/synchronization.md) sections 1–2.

### 9b. Lazy Gauge Settlement

The v2 Voter tracks a global index across all gauges. The LeafVoter replaces
this with a two-level lazy accumulator: a chain-level index (updated on rate
update in O(1)) and per-gauge settlement against that index (on the gauge's next
interaction, O(1)). Each gauge then runs its own Synthetix-style accumulator to
track per-LP rewards. There is no batch distribution step and no O(gauges) loop
on rate update arrival.

**Chain-level update (O(1)).** When an allocation update arrives with activation
`T_act` and weight deltas, the LeafVoter:

1. Settles the chain accumulator:
   `chainIndex += oldRate × (T_act - lastUpdate) / totalGaugeWeight` (if
   `T_act > lastUpdate` and `totalGaugeWeight > 0`)
2. Applies weight deltas, updates `minterRate`, recomputes
   `chainRate = chainWeight / totalVoteWeight × minterRate`
3. Stores `lastUpdate = T_act`

No per-gauge storage is touched. Gauges settle lazily.

**Lazy per-gauge settlement (O(1)).** Individual gauges settle against the chain
accumulator on their next interaction (claim, deposit, withdraw, or allocation
change). When a gauge settles, the LeafVoter:

1. Computes the gauge's proportional share of the chain delta since its last
   settlement: `gaugeShare = (chainIndex - gauge.lastIndex) × gaugeWeight`
2. Calls the gauge with a rate update (passing the proposed allocated rate). The
   gauge evaluates its own cap (fetched from the factory during the call),
   settles the LP accumulator at the old rate, stores the new effective rate
   internally, and returns the effective rate to the LeafVoter.
3. Computes `unusedDelta = (allocatedRate - returnedEffectiveRate) × elapsed`
   and adds it to the chain-level unused emissions accumulator (see section 10)
4. Stores the returned `effectiveRate` alongside `allocatedRate` and
   `lastGaugeAllocationTimestamp` per gauge

Each gauge settlement is O(1).

**Allocation change settlement.** When an allocation arrives that changes gauge
weights, only the affected gauges settle before their weights change — this is
already handled by the fee-flush-and-rate-update flow (section 4). Unaffected
gauges continue to settle lazily on their next interaction at their unchanged
weight.

**Allocation weights to unregistered gauges** are mapped to an internal "zero"
gauge address. The zero gauge behaves identically to a zero-capped gauge: its
allocated rate reflects the full allocation-derived share, its effective rate is
always zero, and the entire allocated rate accrues as unused emissions in the
chain-level accumulator on each settlement (see section 10). No fee flush, no
reward contracts, no LP interactions occur — the weight is tracked purely for
unused emission accounting.

### 10. Unused Emissions

The LeafVoter maintains the **chain-level unused emissions accumulator** — the
authoritative record of emissions allocated to this chain that will never be
redeemed as xTOKEN. Two sources feed it:

- **Cap gaps.** On every gauge settlement (section 9b), the LeafVoter computes
  `unusedDelta = (allocatedRate - effectiveRate) × elapsed` and adds it to the
  accumulator. This covers zero-capped (paused) gauges and any gauge where the
  allocation-derived rate exceeds the factory cap. For gauges with no active
  cap, the delta is zero.
- **Early unstake forfeits.** On any withdraw or emission claim while an LP is
  within the early unstake window, the gauge reports the forfeited amounts to
  the LeafVoter that updates the unused emissions accumulator.

**Per-gauge tracking.** The LeafVoter stores three values per gauge — last time
a gauge received an allocation, allocated reward rate (allocation-derived,
before cap), and the effective reward rate (the lower of the allocated rate and
the factory cap). Before updating these values on any new allocation or
settlement, any accrued unused delta is flushed to the accumulator first.

**Root-triggered claim or burn.** The root Voter can settle the unused total in
two ways by sending a message to the LeafVoter:

- **Claim:** The LeafVoter deducts from its accumulator when the root Voter
  sends a message to redeem an amount (fetched offchain). The LeafVoter
  processes this identically to an LP redemption through xTOKEN. The message
  includes a specified recipient (e.g. the protocol treasury). This reduces the
  chain's redemption ceiling by the claimed amount.
- **Burn:** The root Voter sends a message to the LeafVoter to burn an amount.
  This reduces the chain's ceiling by that amount without minting TOKEN.
  Emissions are discarded.

Both actions keep the chain's ceiling accurate. The Voter can allow unused to
accumulate and settle periodically. See [voter.md](../voter/voter.md) §5.

### What Stays the Same

- **Token whitelisting** for incentive programs — managed locally on each chain.
- **Gauge mappings** — pool-to-gauge, gauge-to-fees, gauge-to-incentive.
- **Reward contract integration** — the LeafVoter calls checkpoint/reset on fee
  and incentive reward contracts (see rewards idea draft).
- **Claim routing** — the LeafVoter provides batch claim helpers for fees and
  incentives, both locally and as a proxy for cross-chain claims from the Voter.

---

## How the Changes Interact

The v2 Voter's responsibilities are split: the Voter on root handles cross-chain
allocation coordination and chain-level emission allocation, while the LeafVoter
on each chain translates allocation weights into gauge reward rates and keeps
reward contracts in sync. This separation means continuous allocation works at
launch (the Voter pushes rate updates to LeafVoters), and local allocation can
be enabled later without changing the LeafVoter's internal logic.

```mermaid
graph TD
    subgraph Root
        GV[Voter]
        M[Minter]
    end

    subgraph "Leaf Chain (any chain, including root)"
        LV[LeafVoter]
        FR[Fees Reward]
        IR[Incentive Reward]
        G[Gauge]
        P[Pool]
    end

    M -- "sets chain reward rate" --> GV
    GV -- "allocation + staking weight + decay" --> LV
    LV -- "gauge effective rate" --> G
    LV -- "flush fees" --> G
    G -- "fees" --> FR
    G -- "unused emissions" --> LV
    LV -- "checkpoint / reset" --> FR
    LV -- "checkpoint / reset" --> IR
    GV -- "claim or burn unused" --> LV
    P -- "swap fees" --> G
    G -- "mint xTOKEN to LPs" --> LP[LPs]
```

### Allocation Flow

Whether an allocation arrives from the Voter (via cross-chain message) or from a
local user (when enabled), the LeafVoter follows the same internal flow.

```mermaid
sequenceDiagram
    autonumber
    participant S as Source (Voter or User)
    participant LV as LeafVoter
    participant G as Gauge
    participant P as Pool
    participant FR as Fees Reward
    participant IR as Incentive Reward

    S->>LV: vote(tokenId, pools[], weights[], power, decay, data)

    note over LV: Reset old allocations (if any)
    loop For each previously allocated pool
        LV->>G: collect fees
        G->>P: claim swap fees
        P-->>G: fees
        G->>FR: deposit fees
        LV->>FR: reset(tokenId)
        LV->>IR: reset(tokenId)
        note over LV: Subtract old weight, recalculate gauge rate
    end

    note over LV: Apply new allocations
    loop For each new pool
        LV->>G: collect fees
        G->>P: claim swap fees
        P-->>G: fees
        G->>FR: deposit fees
        LV->>FR: checkpoint(tokenId, weight, decayParams, data)
        LV->>IR: checkpoint(tokenId, weight, decayParams, data)
        note over LV: Add new weight, recalculate gauge rate
    end

    note over LV: Invariant: sum(gauge rates) ≤ chain rate
```

### Rate Update Flow (O(1))

```mermaid
sequenceDiagram
    autonumber
    participant GV as Voter
    participant LV as LeafVoter

    GV->>LV: allocation update (T_act, deltas, minterRate) + allocation details
    note over LV: Process allocation details immediately (fee flush, checkpoint, rebalance)
    alt T_act > lastUpdate
        note over LV: Settle [lastUpdate, T_act] at old rate (may pre-settle future)
        note over LV: delta = oldRate × (T_act - lastUpdate)
        note over LV: chainIndex += delta / totalGaugeWeight
        note over LV: Apply deltas, recompute chainRate, lastUpdate = T_act
    else T_act <= lastUpdate
        note over LV: Apply deltas, recompute chainRate (no settlement, period covered)
    end
    note over LV: No per-gauge work, no pending storage
```

### LP Claim Flow (Lazy Gauge Settlement)

```mermaid
sequenceDiagram
    autonumber
    participant LP as LP
    participant G as Gauge
    participant LV as LeafVoter

    LP->>G: claim emissions
    note over G: Settle gauge against chain accumulator
    G->>LV: read chain index
    note over G: gaugeShare = (chainIndex - gauge.lastIndex) × gaugeWeight
    note over G: rewardPerTokenStored += gaugeShare / totalSupply
    note over G: Accrue LP reward up to block.timestamp
    G-->>LP: xTOKEN
```

### Allocation Change with Checkpoint

```mermaid
sequenceDiagram
    autonumber
    participant GV as Voter
    participant LV as LeafVoter
    participant G1 as Gauge A (affected)

    GV->>LV: allocation update (T_act, deltas, minterRate) + allocation details
    note over LV: Update chain state (O(1))
    note over LV: Settle ONLY affected gauges at old weights
    LV->>G1: rate update (proposedRate)
    G1->>GF: query cap
    GF-->>G1: cap
    note over G1: effectiveRate = min(proposedRate, cap)<br/>Settle LP accumulator at old rate<br/>Store new effective rate
    G1-->>LV: effectiveRate
    note over LV: unusedDelta = (allocatedRate - effectiveRate) × elapsed<br/>Add to chain unused accumulator<br/>Store effectiveRate, allocatedRate, timestamp for gauge
    note over LV: Unaffected gauges settle lazily later
```
