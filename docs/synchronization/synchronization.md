# Idea Draft: Root / Leaf Synchronization

---

## Background

The protocol runs across multiple chains. The Voter on Base allocates a chain
reward rate to each chain based on staking weight. When allocations change, the
rate changes on Base immediately and must propagate to each LeafVoter via
cross-chain messages. During propagation, leaf chains continue emitting at the
stale rate.

### Prior Approaches Considered

- **Accrual freezing.** The LeafVoter freezes accrual between messages —
  eliminating misallocation but freezing claims on quiet chains, requiring
  heartbeats, and forcing all downstream contracts to read time from the
  LeafVoter instead of the block.
- **Nonce ordering.** Per-chain sequence numbers enforce strict message ordering
  — eliminating out-of-order delivery but permanently blocking all subsequent
  messages for a chain if a single nonce gets stuck.
- **Timestamp-based replay protection.** The LeafVoter tracks the last processed
  activation timestamp and ignores messages with older timestamps — handling
  out-of-order delivery but discarding allocation details from skipped messages,
  requiring strictly increasing timestamps, and adding complexity.
- **Allocation suspension.** Global allocation pause on large weight changes —
  creating clean synchronization points but freezing all chains for a per-chain
  concern, griefable via deliberate threshold-triggering allocations.

### Why They're Unnecessary

Stress testing with deliberately extreme parameters shows the misallocation from
stale rates is economically negligible. A 5% VP reassignment at 75s degraded
Ethereum delay produces **24 AERO** of
over-emission — 0.0006% of the 3.87M AERO weekly budget. Sustained cycling
doesn't break even after gas: at 2% VP (~17M veAERO, $5.8M staked), the weekly
extraction ceiling is $658 against $806 of gas — a net loss even with 100% LP
ownership of the top gauge and perfect timing on every cycle.

The per-chain ceiling is the hard backstop: no chain can redeem more AERO than
its ceiling regardless of leaf state divergence.

---

## What Changes

### 1. Rate Activation Timestamps

Rate update messages carry weight deltas, `minterRate`, and an activation
timestamp `T = root block.timestamp + latency(messageType)`. The latency is a
governance-settable parameter on the Voter, **per message type**.

Rate updates are dispatched by the Voter on any event that changes chain reward
rates: allocation changes, Minter rate updates, and settle-all on
`totalVoteWeight` change. See Voter idea draft, sections 3--4.

**Allocation updates (`latency = 0`).** No activation delay. The leaf applies
the rate change at the leaf's own `block.timestamp` when the message is
processed — the rate takes effect on arrival. The delay window between root
dispatch and leaf arrival is accrued at the old rate, which is what actually
happened on the leaf during that window. This is acceptable for targeted,
frequent operations where transient drift is economically negligible.

**Minter rate updates and settle-all (`latency > 0`, e.g. 60s).** The message
carries `T = root block.timestamp + latency`. On arrival, the LeafVoter
pre-settles the period up to `T` at the old rate and applies the new rate
immediately — `lastUpdate` advances to `T` even though `T` may be in the future
(see section 2). Since these are global operations dispatched to all chains
simultaneously, the latency window gives every chain time to receive the message
before activation. When all messages arrive before `T`, all chains transition at
the same logical moment — zero drift on a global rate change.

The latency is uniform across all chains for a given message type.

### 2. Process on Arrival, Settle into the Future

The LeafVoter processes rate changes the moment they arrive by using the
activation timestamp as a settlement point — even when it lies in the future. No
queue, no pending storage, no drain loop.

On message arrival with activation `T` and weight deltas:

1. If `T > lastUpdate`: settle `[lastUpdate, T]` at the old rate (pre-settling a
   future period), apply deltas and update `minterRate`, set `lastUpdate = T`
2. If `T <= lastUpdate`: apply deltas and update `minterRate` immediately
   without settling or advancing `lastUpdate` — that period has already been
   accounted for

`lastUpdate` may now be ahead of `block.timestamp`. On any user interaction at
`block.timestamp`:

- If `block.timestamp > lastUpdate`: settle `[lastUpdate, block.timestamp]` at
  the current rate
- If `block.timestamp <= lastUpdate`: no settlement needed — the period is
  already covered

**Out-of-order and same-timestamp handling.** No messages are ever skipped. When
`T <= lastUpdate`, the deltas are still applied — only the settlement step is
omitted since that period has already been accounted for. Same-timestamp
messages both apply their deltas. Out-of-order messages apply their deltas at
the current point, producing bounded drift for the already-settled period.

For allocation updates (`latency = 0`), the leaf uses its own `block.timestamp`
as `T`, so `T` is never in the future and the fast path always applies. For
minter rate updates (`latency > 0`), `T` may be in the future — the
pre-settlement path applies.

**Properties:**

- **Gas:** O(1) per message — no queue, no pending slots, no loops
- **Storage:** zero additional storage beyond current state (`currentRate`,
  `lastUpdate`)
- **Drift:** when messages arrive out of order, the intermediate settlement
  period uses the wrong rate. Bounded by
  `|rate_difference| × (T_later - T_earlier)`, typically seconds of emissions
  within a latency window
- **Complexity:** minimal — conceptually unusual (pre-settling a future period)
  but mechanically simple

### 3. Allocations Processed Immediately, Rates Deferred

When a rate update message carries allocation details (tokenId, pools, weights,
power, decay, calldata), the allocation is processed on arrival:

- Fee flush on affected gauges
- Checkpoint/reset on reward contracts
- Gauge weight rebalancing

Only the chain reward rate change is deferred to T. Stakers see their changes
take effect immediately. The two-level lazy accumulator handles the split
cleanly — gauge weights change now, and when the rate activates at T, the
accumulator advances at the new rate from T onward. Gauges settle correctly on
their next interaction.

**Out-of-order delivery.** Hyperlane does not guarantee per-sender-receiver
ordering. Since messages carry weight deltas and deltas are commutative, message
order does not affect the final state. If messages arrive out of order, the
faster message applies partial state (not all deltas reflected yet). When the
slower message lands, both deltas are applied and the state is complete. Any
misallocation during the interim is economically negligible and can be corrected
via ceiling top-up if needed.

**Never-revert allocation processing.** The LeafVoter must not revert when
processing an allocation message. If an allocation references a gauge that
doesn't exist or is in a bad state, the LeafVoter skips that gauge's allocation
rather than reverting. The weight deltas still apply.

### 4. Chain Pause and Suspension

Two governance tools handle abnormal situations, differing in severity,
permission level, and allocation behavior:

**`pauseChain(chainId)`** — For planned operational work (e.g. adapter updates,
messaging maintenance). The ceiling **continues advancing** — the chain is
operational and LPs continue earning. Expected to be telegraphed in advance.
Lower permission threshold (governance).

Pause exists on both sides and is applied independently (not synchronized via
cross-chain message, since the adapter itself may be the component being
replaced):

- **Root (Voter):** Blocks all allocation changes for the chain (no assignments,
  no removals) and blocks cross-chain reward claims. No messages dispatch to the
  paused chain — the adapter may be offline. Any operation that triggers
  settle-all (minter rate updates or any `totalVoteWeight` change) is also
  blocked while any chain is paused, since settle-all would dispatch to the
  paused chain.
- **Leaf (LeafVoter):** Blocks xTOKEN redemptions and any other outbound
  messages.

**`suspendChain(chainId)`** — For emergencies (e.g. chain halt). The ceiling
stops advancing. New allocation assignments are blocked; allocation removals are
allowed — stakers can redirect elsewhere. Rate updates still dispatch on
allocation removals (the rate propagation invariant still applies). Higher
permission threshold (governance or emergency council).

**Leaf-side impact.** Suspension is a root-side operation — the leaf doesn't
know it's suspended and continues operating at its last-known rate. xAERO minted
during suspension is unbacked until the chain resumes or is topped up via
permissionless deposit (section 5). Pause is applied on both sides independently
— the leaf continues normal LP operations (staking, swapping, claiming locally)
but outbound messages are blocked.

**Resume.** Unpausing on each side re-enables the blocked operations (allocation
changes and cross-chain reward claims on root, redemptions on leaf).
Unsuspending re-enables allocation assignments and resumes ceiling advancement
from where it stopped — the suspension period is excluded from accumulation.

### 5. Permissionless Deposit for Ceiling Top-Up

The Voter exposes a permissionless function to deposit AERO that increases a
chain's redemption ceiling without affecting rate state. This is a fallback
redemption balance.

When a stale-rate window causes a leaf to over-accrue xAERO beyond the root's
ceiling, anyone can deposit AERO to close the gap and allow redemptions to
proceed. The protocol absorbs the cost of the desync.

### 6. Per-Chain Ceiling as Hard Backstop

The Voter's per-chain accumulator tracks the maximum AERO redeemable for each
chain. `totalRedeemed + amount <= ceiling` is enforced on every redemption. Even
if leaf state diverges from root, no chain can redeem more than its ceiling
allows. Over-accrued xAERO fails at redemption — self-correcting. Governance can
top up via section 5.

---

## How the Changes Interact

### Rate Update Flow

```mermaid
sequenceDiagram
    autonumber
    participant V as Voter (Base)
    participant LV as LeafVoter (leaf)

    V->>LV: allocation update (T, deltas, minterRate) + allocation details
    note over LV: Process allocation immediately
    note over LV: Fee flush, checkpoint, gauge rebalance
    alt Allocation update (latency = 0)
        note over LV: T = leaf block.timestamp
    else Minter rate update / settle-all (latency > 0)
        note over LV: T = root block.timestamp + latency
    end
    alt T > lastUpdate
        note over LV: Settle [lastUpdate, T] at old rate
        note over LV: delta = oldRate × (T - lastUpdate)
        note over LV: chainIndex += delta / totalWeight
        note over LV: Apply deltas, update minterRate, lastUpdate = T
    else T <= lastUpdate
        note over LV: Apply deltas, update minterRate (no settlement)
    end
```

### User Interaction with Pre-Settled State

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant LV as LeafVoter

    U->>LV: any interaction (allocate, claim, deposit, withdraw)
    alt block.timestamp > lastUpdate
        note over LV: Settle [lastUpdate, block.timestamp] at current rate
        note over LV: delta = currentRate × (block.timestamp - lastUpdate)
        note over LV: chainIndex += delta / totalWeight
        note over LV: lastUpdate = block.timestamp
    else block.timestamp <= lastUpdate
        note over LV: No settlement needed (period already pre-settled)
    end
    note over LV: Continue with user interaction
```

### Stress Test Summary

Key results at 75s degraded Ethereum delay:

| VP reassigned | Over-emission per event | % of weekly budget |
| ------------- | ----------------------- | ------------------ |
| 1%            | 4.80 AERO               | 0.0001%            |
| 5%            | 24.00 AERO              | 0.0006%            |
| 10%           | 48.00 AERO              | 0.0012%            |

Sustained cycling at 2% VP (4,032 cycles/week): extraction ceiling $658/wk vs
gas $806/wk — net loss. The design is economically secure.
