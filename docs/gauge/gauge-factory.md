# Idea Draft: Gauge Factory

---

## Background

### How It Works Today

Gauge factories proliferated along two axes — **pool type** (v2, CL) and **chain
role** (root vs leaf). Pre-superchain, all factories were root-only (Base). The
superchain extension added root + leaf factory pairs for cross-chain deployment,
but only for v2 pools — CL was never supported cross-chain. Each variant has an
incompatible interface:

- **GaugeFactory** (v2, root) — deploys a new gauge via constructor. Minimal:
  stores a `notifyAdmin` for admin top-ups. No pool-specific initialization
  beyond passing the staking token.
- **CLGaugeFactory** (CL, root) — deploys a gauge via clone proxy pattern. Reads
  pool metadata (token0, token1, tickSpacing) from the pool and passes it to the
  gauge's initializer. Binds the gauge and NFPM to the pool via
  `setGaugeAndPositionManager`.
- **LeafGaugeFactory** (v2, leaf) — deploys via CREATE3 with a deterministic
  salt derived from pool params. Stores `voter`, `xerc20`, and `bridge`
  references. Only creates v2-pool gauges.
- **RootGaugeFactory** (v2, root — cross-chain orchestration) — deploys root
  gauges via CREATE3. Manages emission cap state (`emissionCaps`, `defaultCap`,
  `calculateMaxEmissions`) — per-gauge caps were bolted on as an incremental
  improvement. Sends a cross-chain `CREATE_GAUGE` message to the leaf chain to
  deploy the matching leaf gauge.

Key problems:

- **Different `createGauge` signatures.** The LeafVoter must know which factory
  type it's calling — branches on factory type internally.
- **No type identification.** Neither the factory nor the gauge it creates
  expose what type of gauge it is. Sugar must probe for type-specific methods
  (e.g. `nft()` on the gauge factory) via `raw_call` to detect the type at
  runtime.
- **Emission cap state in the factory.** The RootGaugeFactory manages per-gauge
  emission caps, weekly emissions tracking, and max emissions calculation —
  responsibilities that belong at the Voter/Minter level, not in a deployment
  contract.

### Why Change

> _From this point, the draft uses v3 terminology: votes → allocations, voting →
> allocating. See [Terminology](../overview.md#terminology) for the full
> mapping._

- **Uniform caller interface.** The LeafVoter should call any gauge factory the
  same way. Type-specific initialization (CL pool metadata, NFPM binding) should
  be handled internally by the factory, invisible to the caller.
- **On-chain type identification.** Sugar and integrators need to know what kind
  of gauge they're looking at without runtime probing. The factory is the
  natural place to define this — it knows what it creates.
- **Factory as per-gauge configuration.** Weekly emission tracking and max
  emissions calculation don't belong in the factory — those belong at the
  Voter/Minter level. Per-gauge configuration emission caps, general staking
  requirements is the factory's natural domain.

---

## What Changes

### 1. Gauge Type Tag

Each gauge factory stores an immutable short string identifying the type of
gauge it produces (e.g. `"v2"`, `"cl"`), exposed via `gaugeType()`. The type
lives on the factory, not the gauge — Sugar already reads gauge metadata by
resolving the factory (via `gauge.gaugeFactory()`), so one extra view call on
the factory is no overhead.

Sugar reads `gauge.gaugeFactory()` → `factory.gaugeType()` → branches once. No
probing for `nft()`, no checking factory capabilities, no `raw_call`.

The factory's type string is immutable — set at deployment, never changes. New
gauge types (future pool models) get their own factory with their own type
string — no enum to maintain, no shared constant to coordinate.

### 2. Uniform `createGauge` Interface

All gauge factories expose the same creation interface:
`createGauge(pool, feesReward, isPool, params)`. The first three arguments cover
common concerns — pool address, fee reward address, and the `isPool` flag
(metadata stored on the gauge indicating whether the pool was created by the
corresponding approved pool factory — not a gate for creation). The fourth
argument, `bytes calldata params`, carries type-specific initialization data
opaque to the LeafVoter.

Type-specific initialization happens inside the factory:

- A v2 factory creates a v2 gauge, passing the pool as the staking token.
  Ignores `params`.
- A CL factory reads pool metadata (token pair, tick spacing) from the pool,
  clones a gauge implementation, initializes it with the metadata, and binds the
  gauge to the pool. Ignores `params`.
- A future factory can decode `params` for configuration not derivable from the
  pool itself.

For current pool types, every factory can read what it needs directly from the
pool (`stable()` for v2, `tickSpacing()` for CL). `params` exists as a
forward-compatible extension point — new pool or gauge types can define their
own parameter encoding without changing the LeafVoter or factory interface.

The LeafVoter doesn't decode `params` — it passes them straight through, first
to the GaugeCreationModule for validation (see
[gauge-creation.md](../gauge-creation/gauge-creation.md)), then to the factory
for deployment. The LeafVoter doesn't know or care which factory type it's
calling.

### 3. Emission Cap State

The factory stores the cap values that govern the maximum emission rate for the
gauges it deploys.

**Default cap:** A single rate ceiling that applies to all gauges unless a
per-gauge override is set. Governance can update the default at any time. The
default can be set to unlimited, effectively disabling the cap for all gauges
without a per-gauge override. New gauges are subject to the current default on
creation — no per-gauge action is required.

**Per-gauge override:** Governance can set an absolute emission rate ceiling on
any individual gauge, fully replacing the default for that gauge. Clearing the
per-gauge override restores the default. A per-gauge cap of zero halts emissions
on that gauge without pausing it.

The factory exposes a rate query called by each gauge on every rate update. The
factory returns the lower of the applicable cap (per-gauge override if set,
otherwise the default) and the uncapped rate. If the cap does not bind, the
uncapped rate passes through unchanged.

A per-gauge cap of zero halts emissions on that gauge. This is the mechanism
used by governance and the emergency council to deactivate a gauge — no separate
pause state exists.

The v2 `notifyAdmin` path is removed — reward notification on the gauge is
permissionless in v3, so the factory needs no admin reference.

### 4. Emission Cap Operator

Governance can designate a cap operator — an address authorized to update
per-gauge emission caps on the factory. The operator role creates an on-chain
automation path: a contract reading the fee-to-emissions signal (LeafVoter
effectiveRate per gauge) can act as the operator, adjusting caps in response to
observed incentive efficiency without requiring a governance vote for each
change.

**Authority bounds:** The operator can raise or lower per-gauge caps within a
governance-set range, but cannot zero-cap a gauge — halting emissions on a gauge
remains exclusive to governance and the emergency council. Governance can
override any operator-set cap, update the permitted range, reassign or remove
the operator at any time.

**Automation path:** The intended use is a smart contract acting as the
operator, reading the fee-to-emissions signal locally and adjusting caps toward
efficiency targets — tightening caps on gauges receiving disproportionate
emissions relative to their fee generation, and relaxing caps on gauges where
the signal indicates under-incentivization. Because the LeafVoter effectiveRate
and the factory are local to the chain, this automation requires no cross-chain
coordination.

### 5. Early Unstake Penalty Configuration

The factory stores a minimum staking duration (in blocks) and the early unstake
penalty rate.

Default values apply to all gauges from this factory. Governance can update
these values at any time. A default of zero (either minimum blocks or penalty
rate) disables the early unstake penalty for all gauges.

Gauges read the applicable minimum and the rate from the factory at withdrawal
or claim time to determine whether a penalty applies.

### 6. Referral Address and Share Configuration

The factory stores the referral address and share for each gauge it deploys.

**Maximum share cap:** A protocol-wide ceiling on the referral share for all
gauges from this factory. Defaults to 5%. Governance can update it at any time.
Per-gauge shares are bounded by this cap.

**Per-gauge state:** Governance can update or clear the referral address and
share for any individual gauge at any time. A gauge with no share set pays no
referral — there is no factory-wide default.

See [gauge-creation.md](../gauge-creation/gauge-creation.md) for how values are
initialized at creation and [gauge.md](gauge.md) for claim-time behavior.

### 7. No Root Gauge Factory

In v3, gauge creation is entirely leaf-centric (see
[gauge-creation.md](../gauge-creation/gauge-creation.md)). The root gauge
factory is removed. The root Voter does not need per-gauge contracts on Base —
it tracks per-chain state only, not per-gauge state. Cross-chain coordination
(rate updates, allocation checkpoints) flows through the Voter and
message-passing layer, not through root-side gauge contracts.

### What Stays the Same

- **Factory set structure.** The FactoryRegistry still groups a PoolFactory,
  GaugeFactory, and VotingRewardsFactory into approved sets. The gauge factory
  is still resolved via the registry.
- **One gauge per pool.** Each factory call produces one gauge for one pool. The
  LeafVoter enforces uniqueness — calling `createGauge` for an already-gauged
  pool reverts. The factory does not track previous deployments.
- **Voter-only creation.** Only the LeafVoter can call `createGauge`. The
  factory enforces this.

---

## How the Changes Interact

```mermaid
graph LR
    LV[LeafVoter] -- "createGauge" --> GF[Gauge Factory]
    GF -- "deploy" --> G[Gauge]
    GF -- "type-specific init" --> P[Pool]
    FR[FactoryRegistry] -- "resolve factory set" --> LV
    GOV[Governance] -- "set caps + staking + referral config\ndesignate cap operator" --> GF
    CAP[Cap Operator] -- "update per-gauge caps\nwithin governance bounds" --> GF
    GF -- "rate cap + staking config + referral share" --> G
```

The LeafVoter resolves the factory set from the FactoryRegistry, then calls the
gauge factory with a uniform interface. The factory handles all type-specific
initialization internally. The gauge type tag lives on the factory — external
readers query `factory.gaugeType()`.

### Cap Operator Flow

```mermaid
flowchart LR
    LV_EFF["LeafVoter\neffectiveRate per gauge"] --> SIG["Fee-to-Emissions Signal\nemissions / fees per gauge"]
    SIG --> CAP["Cap Operator Contract"]
    CAP -- "raise or lower per-gauge cap\nwithin governance bounds" --> GF["Gauge Factory"]
    GF -- "updated cap applied on\nnext gauge settlement" --> G["Gauge"]
```

### Creation Flow (Uniform Interface)

```mermaid
sequenceDiagram
    autonumber
    participant LV as LeafVoter
    participant FR as FactoryRegistry
    participant GF as Gauge Factory
    participant G as Gauge
    participant P as Pool

    LV->>FR: resolve factory set for pool factory
    FR-->>LV: gaugeFactory, votingRewardsFactory

    LV->>GF: createGauge(pool, feesReward, isPool, params)
    Note over GF: Factory knows its own type.<br/>Decodes params if needed.

    alt V2 Factory
        GF->>G: deploy with pool as staking token
    else CL Factory
        GF->>P: read token0, token1, tickSpacing
        P-->>GF: pool metadata
        GF->>G: clone + initialize with metadata
        GF->>P: bind gauge + NFPM
    else Future Factory
        Note over GF: decode params for<br/>type-specific config
        GF->>G: deploy + initialize
    end

    Note over GF: factory.gaugeType() = "v2" / "cl" / ...

    GF-->>LV: gauge address
```
