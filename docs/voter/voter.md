# Idea Draft: Voter (v3)

---

## Background

### How It Works Today (v2)

The Voter is a monolithic contract on Base. It manages veNFT votes, distributes
emissions to gauges, and handles gauge lifecycle. Emissions use a per-gauge
accumulator: the Minter deposits a weekly lump sum of AERO, the Voter computes a
global index, and each gauge lazily accrues its share. A keeper pushes
accumulated AERO to each gauge weekly.

Vote weights are static — once cast, they do not decay even as the underlying
veNFT's voting power decreases over time. This means stale votes can give
certain gauges a disproportionate share of emissions.

### Why Change

> _From this point, the draft uses v3 terminology: veNFTs → sTOKENs, votes →
> allocations, voting power → staking weight. See
> [Terminology](../overview.md#terminology) for the full mapping._

- **Multi-chain:** The Voter needs to allocate emissions across chains, not just
  local gauges.
- **Pull over push:** Pushing emissions cross-chain is expensive and fragile. A
  pull model keeps TOKEN on root and lets leaf chains mint receipt tokens
  locally.
- **Per-chain, not per-gauge:** The Voter no longer needs to track individual
  gauges. It tracks chains. Each LeafVoter handles gauge-level allocation
  locally.
- **Decaying allocations:** Static allocation weights cause unfair emission
  distribution as sTOKEN power decays. The Voter must track decay to keep
  allocation accurate, especially as local chain allocation is enabled in the
  future.
- **Continuous emissions:** Weekly lump-sum distribution is replaced by a
  per-second emission rate from the Minter, matching the continuous allocation
  model.

---

## What Changes

### 1. Decaying Allocation Weights

The Voter stores staking weight with its decay schedule — not just a static
weight. As time passes, allocation weights decay naturally, and this is
reflected in emission allocation. Decay is resolved on the next state change
(allocate, reset).

This prevents the v2 problem where a user could allocate and walk away, keeping
their full weight even as their sTOKEN power decreased. Now, stale allocations
correctly lose influence over time.

### 2. Per-Chain Emission Accumulator

The Voter tracks total allocation weight per chain, not per gauge. The Minter
sets a global emission rate (tokens per second). The Voter computes a rate per
unit of staking weight, and each chain's accumulator accrues proportionally to
its decaying allocation weight.

This is the same index/supplyIndex pattern as v2 — just keyed by chain. The
Voter does not know about individual gauges. The LeafVoter on each chain
maintains its own per-gauge accumulator using the local reward rate, ensuring
each chain always has a real record of correct per-gauge emissions.

### 3. Chain Reward Rate Propagation

When allocations change for a chain, the Voter:

1. Resolves decay on old allocations.
2. Settles that chain's accrued emissions in the accumulator (at the old
   weights), advancing the ceiling.
3. Updates the chain's allocation weights (with new decay schedule).
4. Computes the chain's new reward rate based on its share of total (decaying)
   staking weight.
5. Dispatches allocation weight deltas, `minterRate`, and activation timestamp
   to the LeafVoter with the allocation details (see section 4 for dispatch and
   activation rules).

When a single allocation spans pools on multiple chains, all affected chains are
processed in the same transaction.

**Propagation invariant.** Any transaction on the Voter that changes a chain's
effective emission rate (allocation weights or `minterRate`) must settle all
affected chains AND dispatch weight deltas to those chains in the same
transaction. If a chain's weights change on root but no update is dispatched,
subsequent checkpoints can overwrite the unsent one — the leaf misses the
intermediate state and accrues incorrectly. Eager dispatch ensures the leaf
always converges to root.

**Settle-all on total weight change.** If `totalVoteWeight` changes (new
allocations added or allocations removed without reassignment), the Voter
settles **all** chains, recomputes all rates against the new total, and
dispatches weight deltas to all chains. This is necessary because each chain's
rate depends on `totalVoteWeight` — stale totals produce real over- or
under-emission (unlike v2, where a shared index over a fixed deposited pool
guarantees conservation). Minter rate updates follow the same pattern: settle
all, recompute all, dispatch all.

Pure allocation reassignments (same `totalVoteWeight`) only settle and dispatch
to the affected chains — other chains' rates are unchanged. This is a gas
optimization: one comparison avoids O(chains) work when the total is unchanged.

**Same-chain reassignment** (moving allocations between pools on the same chain)
is a further special case: neither `totalVoteWeight` nor the chain's allocation
weight changes, so the chain's reward rate is unchanged. The weight deltas are
zero, and root settlement is technically unnecessary since the accumulator is
continuous — the ceiling advances identically regardless of when settlement
occurs. Allocation details still need to reach the LeafVoter (so it can
redistribute among gauges). Settling on root anyway is a liveness choice: it
keeps the ceiling fresh, but is not required for correctness.

The LeafVoter then distributes the rate among its local gauges (see LeafVoter
idea draft).

### 4. Cross-Chain Synchronization

The Voter communicates with LeafVoters via **allocation update messages** —
cross-chain messages carrying weight deltas (`deltaChainWeight`,
`deltaTotalVoteWeight`), `minterRate`, and an activation timestamp
`T_act = root block.timestamp + latency(messageType)`. When triggered by an
allocation, the message additionally carries the allocation details (tokenId,
pools, weights, power, decay, calldata) for the LeafVoter to process locally.
The calldata is an opaque `bytes` per chain — the Voter passes it through
without interpretation. See Rewards idea draft, section 7. Allocation details
are bundled with the rate update so both the reward rate change and the
underlying staking weight update arrive atomically. Same-chain reassignments (no
rate change) send allocation details only.

**Dispatch rules.** Any transaction that changes a chain's reward rate
dispatches weight deltas to that chain in the same transaction (see invariant in
section 3). When `totalVoteWeight` changes (or the Minter rate changes), all
chains receive their weight deltas. For pure cross-chain reassignments (same
`totalVoteWeight`), only affected chains receive updates. Same-chain
reassignments dispatch allocation details only. Gauge cap updates do not trigger
dispatches.

**Per-message-type latency.** The Voter has governance-settable latency values
per message type: `T_act = root block.timestamp + latency(messageType)`.

- **Allocation updates** have `latency` initially set to `0`. The rate change
  applies on arrival at the leaf's `block.timestamp`. Any transit delay creates
  transient drift — the leaf accrues at the old rate during the message's flight
  — but this is acceptable for targeted, frequent operations (see
  [synchronization.md](../synchronization/synchronization.md)).
- **Minter rate updates** (and settle-all from `totalVoteWeight` changes) use a
  non-zero latency (e.g. 60s). Since these are global operations dispatched to
  all chains simultaneously, the latency window gives every chain time to
  receive the message before activation. When all messages arrive before
  `T_act`, all chains transition at the same logical moment — zero drift on a
  global rate change.

Root's LeafVoter also defers activation to `T_act`, keeping all chains in sync.
See [synchronization.md](../synchronization/synchronization.md) sections 1–2.

**Delta-based updates.** Messages carry weight deltas rather than absolute
values. Since deltas are commutative, message order does not affect the final
state — all messages are applied regardless of arrival order, and no messages
are ever skipped. If messages arrive out of order, the faster message applies
partial state (not all deltas reflected yet). When the slower message lands,
both deltas are applied and the state is complete. Messages whose activation
timestamp falls at or behind `lastUpdate` still apply their deltas without
triggering settlement, since that period has already been accounted for.

**Rate computation on leaf.** The LeafVoter computes
`chainRate = chainWeight / totalVoteWeight × minterRate` locally from its own
state. Since the leaf receives the same weight deltas and `minterRate` as root
dispatches, rates converge exactly once all in-flight messages are delivered.

**Replay protection.** Hyperlane guarantees exactly-once delivery — critical
because replaying a delta would double its effect. No application-level replay
protection is needed.

### 5. Per-Chain Accumulator as Safety Ceiling and Redemption

The Voter's per-chain accumulator tracks the **maximum TOKEN mintable** for that
chain (the ceiling). It also tracks **total redeemed** per chain. The Voter owns
redemption accounting directly.

When a REDEEM message arrives from a LeafVoter, the Voter settles the chain's
accumulator (ensuring the ceiling is current), checks that
`totalRedeemed + amount <= ceiling`, then calls the Minter to mint exactly the
redeemed amount (plus the Splitter share). TOKEN is delivered to the user's
specified recipient address on root. The Voter does not hold TOKEN — it flows
through from Minter to recipient. If the ceiling check fails, the message
reverts — Hyperlane retries it. Since REDEEM is an unordered message, the revert
does not block other messages.

**Allocated vs redeemed.** The ceiling will typically exceed actual redemptions
because of gauge caps, non-active gauges, and zero-capped gauges on leaf chains.

**Settling unused emissions.** The LeafVoter on each chain maintains a
chain-level unused emissions accumulator — fed by emission cap gaps on gauge
settlement and early unstake penalties (see
[leaf-voter.md](../leaf-voter/leaf-voter.md) §14). The Voter can settle this
accumulator on any chain in two ways by sending a message to the LeafVoter:

- **Claim:** The Voter sends a redeem message to the LeafVoter. The LeafVoter
  deducts from its accumulator processes identically to an LP redemption —
  minting TOKEN via the Minter and delivering it to a specified recipient (e.g.
  the protocol treasury). This reduces the chain's ceiling by the claimed
  amount.
- **Burn:** The Voter sends a burn message to the LeafVoter. The LeafVoter
  deducts from its accumulator and reduces the chain's ceiling by that amount
  without minting TOKEN. Emissions are discarded.

Both actions keep the ceiling accurate for chains where allocated emissions will
not be redeemed.

**Splitter share is outside the ceiling.** The ceiling tracks the per-chain
emission allocation. The Splitter share is additional inflation minted on top of
each redemption by the Minter — it does not count against the ceiling and is not
tracked per chain.

**Zero total allocation weight.** When no allocations exist
(`totalVoteWeight == 0`), all chain rates are zero. No emissions accrue. The
Minter's global rate is still active but produces no per-chain allocation until
allocations are placed.

**Global conservation:** Each chain can only mint up to its ceiling. The leaf
can never over-accrue — its rate always matches root (see section 4). Solvency
relies on the rate propagation invariant — every rate change on root is
immediately dispatched. Settle-all on `totalVoteWeight` change (section 3)
ensures the sum of chain accrual rates always equals the global Minter rate — so
cumulative ceilings cannot exceed cumulative emissions. See
[synchronization.md](../synchronization/synchronization.md) section 6.

### 6. Trigger on Allocation Assignment

Accumulator updates happen when allocations are assigned, reassigned, or fully
reset — not when sTOKEN balances change. A user can increase their stake, merge,
or split without affecting the accumulator. Allocating and resetting are the
intentional acts that trigger state changes.

A pure reset (removing allocations without reassigning) triggers the same
settlement flow: the Voter resolves decay, settles the accumulator (advancing
the ceiling), and sets the chain's allocation weight to reflect the removal. If
the chain has no remaining allocations after the reset, its reward rate drops to
zero.

This avoids unnecessary recalculations: a stake extension doesn't change where
emissions go, only how much power backs the existing allocations. That decay is
handled naturally by the decaying weights.

### 7. Continuous Emission Rate from Minter

The Minter sets a global emission rate (tokens per second) on the Voter,
replacing the weekly lump-sum deposit. The Voter uses this rate to compute
per-chain rates. No keeper, no distribute window, no weekly cadence.

When the Minter updates the global rate, the Voter settles all chains and
propagates new rates via rate update messages (see section 4).

### 8. Chain Pause and Suspension

Two governance tools handle abnormal situations, differing in severity,
permission level, and allocation behavior:

**`pauseChain(chainId)`** — For planned operational work (e.g. adapter updates,
messaging maintenance). The ceiling **continues advancing** — the chain is
operational and LPs continue earning. Lower permission threshold (governance).

Pause is applied independently on each side (not synchronized via cross-chain
message, since the adapter itself may be the component being replaced):

- **Root (Voter):** Blocks all allocation changes for the chain (no assignments,
  no removals) and blocks cross-chain reward claims. No messages dispatch to the
  paused chain — the adapter may be offline. Any operation that triggers
  settle-all (minter rate updates or any `totalVoteWeight` change) is also
  blocked while any chain is paused, since settle-all would dispatch to the
  paused chain.
- **Leaf (LeafVoter):** Blocks xTOKEN redemptions and any other outbound
  messages.

**`suspendChain(chainId)`** — For emergencies (e.g. chain halt, compromise). The
ceiling **stops advancing** on root. New allocation assignments are blocked;
allocation removals are allowed — stakers can redirect elsewhere. Rate updates
still dispatch on allocation removals (the rate propagation invariant still
applies). Root-side only. Higher permission threshold (governance or emergency
council).

Existing allocations on a suspended chain continue to decay naturally. The leaf
doesn't know it's suspended — it continues operating at its last-known rate,
accruing and minting xTOKEN normally. However, since the ceiling has stopped
advancing on root, xTOKEN minted during suspension accumulates as unbacked —
redemptions that exceed the frozen ceiling will revert until the chain resumes
(ceiling catches up) or is topped up via permissionless deposit (see
[synchronization.md](../synchronization/synchronization.md) section 5). The
system does not force-reset allocations on behalf of users.

**Resume.** Unpausing on each side re-enables the blocked operations (allocation
changes and cross-chain reward claims on root, redemptions on leaf).
Unsuspending re-enables allocation assignments and resumes ceiling advancement
from where it stopped — the suspension period is excluded from accumulation.

### 9. Allocation Cooldown

The allocation cooldown duration is set on the Voter and propagated to each
LeafVoter via cross-chain message. The LeafVoter applies the new cooldown
immediately when the message lands. There is no per-chain override — all chains
use the value set on root.

### What Stays the Same

- **VotingEscrow integration** — sTOKEN holders allocate through the Voter on
  root.
- **Accumulator pattern** — same lazy index/supplyIndex math, keyed by chain.
- **Governor/emergency council roles** — governance actions originate from the
  Voter.
- **Allocate/reset flow** — users still allocate to pools and reset, though now
  with decay.

---

## How the Changes Interact

```mermaid
graph TD
    M[Minter] -- "global emission rate" --> V[Voter]
    U[sTOKEN Holder] -- "allocate with decay" --> V
    V -- "chain reward rate" --> LV1[LeafVoter Chain A]
    V -- "chain reward rate" --> LV2[LeafVoter Chain B]
    LV1 -- "REDEEM message" --> V
    LV2 -- "REDEEM message" --> V
    V -- "mint on redeem" --> M
    M -- "TOKEN" --> V
    M -- "Splitter share" --> S[Splitter]
    V -- "TOKEN" --> R[Redeemer on Root]
```

### Allocation and Emission Flow

```mermaid
sequenceDiagram
    autonumber
    participant U as sTOKEN Holder
    participant V as Voter
    participant LV as LeafVoter

    U->>V: vote(tokenId, pools on chains, calldata per chain)
    loop For each affected chain
        note over V: Resolve decay on old allocations for this chain
        note over V: Settle this chain's accumulator (advance ceiling)
        note over V: Update this chain's allocation weights (with decay)
        note over V: Compute this chain's new reward rate
        note over V: Dispatch rate update with allocation details
        V->>LV: allocation update (T_act, deltas, minterRate) + allocation details + calldata
        note over LV: Update chain state, process allocation, settle affected gauges
    end
```

### Redemption Flow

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
