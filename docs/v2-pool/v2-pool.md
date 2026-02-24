# Idea Draft: V2 Pool

---

## Background

### How It Works Today

V2 pools are constant-product (volatile) or stable-swap AMMs that double as
ERC20 LP tokens. Each pool:

- Holds reserves of two tokens and executes swaps against the appropriate curve
- Collects swap fees determined by the factory (static rate via fee module or
  default)
- Distributes fees to LPs via a per-LP fee index — LPs claim accrued fees on
  demand
- Maintains a TWAP oracle via cumulative reserve snapshots recorded every 30
  minutes
- Supports flash loans via a callback pattern during swaps

The swap path: pool receives input tokens, queries the factory for the fee rate,
deducts the fee, verifies the invariant holds, and updates reserves. Fees are
transferred to a companion fee-custody contract and accrued to LPs
proportionally.

### Why Change

The single Pool contract currently handles both stable and volatile curves.
Stable pools are being phased out and won't be deployed everywhere — splitting
into separate contracts avoids shipping dead code to chains that don't need it.

The TWAP oracle's 30-minute observation period is too coarse for downstream
consumers. Increasing frequency to once per minute and switching to a fixed-size
circular buffer improves data resolution without unbounded storage growth.

---

## What Changes

### 1. Pool Split: VolatilePool and StablePool

The single Pool contract and its PoolFactory split along the stable/volatile
boundary into fully separate contract pairs:

- **VolatilePool + VolatilePoolFactory** — constant-product pools (xy ≥ k).
  Deployed on all chains
- **StablePool + StablePoolFactory** — stable-swap pools (x³y + y³x ≥ k).
  Deployed only where needed

Each factory creates only its pool type and registers as a separate factory in
the FactoryRegistry. The `stable` boolean parameter is removed from the pool and
factory interfaces — each contract inherently knows its type. Pool creation
takes just the two token addresses; the factory determines the curve.

Stable pools are being phased out. The split avoids shipping stable curve logic
to chains that will never use it, reduces deployed bytecode, and allows each
contract to evolve independently. Chains that don't need stable pools simply
don't register the StablePoolFactory.

Both pool contracts share the same external interface — swaps, liquidity, fee
claiming, and oracle queries behave identically from a caller's perspective. The
difference is purely in the invariant math.

### 2. TWAP Oracle: Higher Frequency, Bounded Storage

The observation period decreases from 30 minutes to 1 minute, and the unbounded
observation array is replaced with a fixed-size circular buffer.

- Observation cadence: one entry per minute (down from every 30 minutes)
- Buffer size: 65,535 slots (~45 days at 1-minute cadence)
- Cumulative reserve accounting is unchanged — same time-weighted average
  calculation, just sampled more frequently
- Existing query functions (`sample`, `quote`, `currentCumulativePrices`)
  continue to work against the new buffer

The current unbounded array grows ~17,500 entries per year at 30-minute
intervals. At 1-minute intervals that would be ~525,600/year — a circular buffer
is necessary.

### What Stays the Same

- **Swap curves** — stable and volatile invariant math unchanged (just housed in
  separate contracts)
- **Fee model** — static fees queried from factory via fee module or default; no
  dynamic fee formula for v2
- **Liquidity** — mint/burn flow unchanged
- **Fee custody** — companion contract holds accrued fees; per-LP index
  accounting unchanged
- **Flash loans** — callback pattern during swaps unchanged
- **Fee collection interface** — gauges call the same endpoint to collect fees;
  collection is triggered more frequently by the LeafVoter (on every vote state
  change) but the pool interface is unchanged

---

## How the Changes Interact

The pool split is transparent to callers — VolatilePool and StablePool expose
the same interface. Each has its own factory registered separately in the
FactoryRegistry. The TWAP buffer change applies to both contracts identically.

```mermaid
graph TD
    FR[FactoryRegistry] -->|registered| VF[VolatilePoolFactory]
    FR -->|registered| SF[StablePoolFactory]
    VF -->|clone| VP[VolatilePool]
    SF -->|clone| SP[StablePool]

    U[Caller] -->|swap| VP
    VP -->|"1. query fee rate"| FM[Fee Module]
    FM -->|rate| VP
    VP -->|"2. execute swap, verify invariant"| VP
    VP -->|"3. write observation"| OB[TWAP Buffer]
```

### Swap Flow

```mermaid
sequenceDiagram
    participant C as Caller
    participant P as V2 Pool
    participant FM as Fee Module

    C->>P: swap(amount0Out, amount1Out, to, data)
    P->>P: calculate input amount from balances

    P->>FM: getFee(pool)
    FM-->>P: feeRate
    P->>P: deduct swap fee from remaining input
    P->>P: verify K invariant
    P->>P: update reserves
```
