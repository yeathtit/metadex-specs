# Idea Draft: Gauge Creation

---

## Background

### How It Works Today

Gauge creation is a single-chain operation managed by the Voter on Base. Anyone
calls `createGauge(poolFactory, pool)` — the Voter validates inputs, creates the
gauge and its associated voting reward contracts, and registers everything
locally.

The flow:

1. **Validate factory:** FactoryRegistry confirms the pool factory is approved
   and resolves its GaugeFactory and VotingRewardsFactory.
2. **Validate pool:** PoolFactory confirms the pool is legitimate.
3. **Check whitelist:** Both pool tokens must be whitelisted — unless the caller
   is governance, which can bypass this check.
4. **Create contracts:** VotingRewardsFactory creates a FeesVotingReward and
   IncentiveVotingReward. GaugeFactory creates the Gauge.
5. **Register:** Voter stores gauge-to-pool mappings, marks the gauge as alive,
   and initializes emission accounting.

Gauge creation is permissionless (subject to the token whitelist) and produces
three new contracts per gauge.

### Why Change

> _From this point, the draft uses v3 terminology: voting (emission direction) →
> allocating. See [Terminology](../overview.md#terminology) for the full
> mapping._

- **Root-chain only:** Gauge creation only works on Base. Multi-chain deployment
  requires each chain to create gauges for its local pools.
- **Per-chain whitelisting:** Different chains have different high-quality
  liquid assets. A single global whitelist doesn't work when each chain has its
  own token ecosystem.
- **Flexible validation:** Different gauge types need different creation rules.
  A modular validation system lets each chain support multiple gauge types (e.g.
  standard HQLA pairs, launchpad-specific rules) without modifying the voter.
- **Pre-emission bootstrapping:** Gauge creation is currently blocked until both
  tokens are whitelisted. This prevents projects from using LP incentives to
  bootstrap liquidity before their token qualifies for emissions. Gauge creation
  and emission eligibility should be separate.

---

## What Changes

### 1. Leaf-Centric Creation and Activation via Modules

Gauge creation and activation happen locally on the chain where the pool lives,
initiated through the LeafVoter. Both operations are delegated to registered
**GaugeCreationModules** — the caller specifies which module to use, and the
module validates the request. For creation, the module enforces pool composition
rules (e.g. at least one base asset). For activation, the module decides whether
the gauge may begin receiving allocations and emissions (e.g. both tokens
whitelisted). The LeafVoter handles contract deployment, registration, and state
transitions — the module is the sole decision-maker for both gates.

Multiple modules can be registered on a single LeafVoter, each enforcing
different rules for different gauge types. There is no cross-chain messaging in
the creation or activation flow.

Modules allow more dynamic rules, e.g. allowing launchers to integrate directly
by having a module for their token factory and referral share needs, or a module
that activates based on external conditions rather than a token registry.

### 2. Referral Address and Share at Creation

The gauge creator can optionally supply a referral address and initial referral
share as part of the creation call. These are passed to the module for
validation — the module can reject shares that exceed a threshold or enforce
module-specific referral rules. On approval, the factory stores the initial
values for the gauge.

The creator cannot modify the referral address or share after creation. See
[gauge-factory.md](../gauge/gauge-factory.md) for how governance manages these
values post-creation.

### 3. Gauge Activation — Separating Creation from Emissions

Gauges are created in a **not-active** state. A not-active gauge is fully
functional for LP staking and incentives, but does not receive emissions.
Allocations for not-active gauges are accepted but produce no emissions — the
weight counts toward `totalVoteWeight` and is tracked as wasted allocation.

Activation is a separate, permissionless call. Anyone can call
`activateGauge(_module, _gauge)` on the LeafVoter. The LeafVoter calls the
specified module, which decides whether the gauge may be activated — if
approved, the gauge becomes active; otherwise the call reverts. Calling
`activateGauge` on an already-active gauge reverts.

This makes activation a predictable event — typically called right after a token
gets listed, by governance, a keeper, or the frontend.

### Two Gauge States

- **Not-active** — created, LP staking and incentives work. Allocations are
  accepted but produce no emissions — allocated weight is tracked as wasted.
- **Active** — module approved activation, allocations flow, emissions accrue at
  the rate set by the LeafVoter. A zero emission cap on the factory pauses
  emissions while the gauge remains active.

**Transitions:**

- Not-active → active: permissionless `activateGauge` call, requires module
  approval.
- Once active, the module's activation conditions are never re-checked. Changes
  in those conditions (e.g. a token being de-whitelisted) do not affect
  already-activated gauges.

### What Stays the Same

- **Factory set resolution:** The LeafVoter consults its local FactoryRegistry
  to validate the pool factory and resolve associated factories.
- **Pool validation:** Pool must be created by the referenced PoolFactory.
- **Voting reward creation:** VotingRewardsFactory creates both fee and
  incentive reward contracts per gauge.
- **Gauge registration:** LeafVoter stores gauge-to-pool mappings, initializes
  accounting.
- **Permissionless creation:** Anyone can create gauges, subject to module
  validation.
- **Three contracts per gauge:** Gauge + FeesVotingReward +
  IncentiveVotingReward.

---

## How the Changes Interact

### Gauge Creation Flow

```mermaid
sequenceDiagram
    participant Caller
    participant LV as LeafVoter
    participant GCM as GaugeCreationModule
    participant FR as FactoryRegistry
    participant PF as PoolFactory
    participant VRF as VotingRewardsFactory
    participant GF as GaugeFactory

    Caller->>LV: createGauge(_module, _poolFactory, _pool, _params)
    LV->>GCM: validate(_poolFactory, _pool, _params)
    GCM->>PF: isPool(_pool)?
    PF-->>GCM: yes
    GCM-->>LV: approved

    LV->>FR: factoriesToPoolFactory(_poolFactory)
    FR-->>LV: votingRewardsFactory, gaugeFactory
    LV->>VRF: createRewards([token0, token1])
    VRF-->>LV: feesReward, incentivesReward
    LV->>GF: createGauge(_pool, feesReward, isPool, _params)
    GF-->>LV: gauge
    Note over LV: Store gauge mappings,<br/>mark as not-active
```

### Activation Flow (Using Token Registry Module)

```mermaid
sequenceDiagram
    participant C as Caller
    participant LV as LeafVoter
    participant GCM as GaugeCreationModule
    participant TR as Token Registry

    Note over C: Token just whitelisted
    C->>LV: activateGauge(_module, _gauge)
    LV->>GCM: canActivate(_gauge)
    GCM->>TR: isWhitelisted(token0)?
    TR-->>GCM: yes
    GCM->>TR: isWhitelisted(token1)?
    TR-->>GCM: yes
    GCM-->>LV: approved
    Note over LV: Mark gauge as active —<br/>can now receive allocations
```

Modules govern both creation and activation. Creation rules (e.g. HQLA
composition, referral share) and activation rules (e.g. token listing) are both
defined by the module — the LeafVoter delegates both decisions entirely. The
module with the TokenRegistry support is the a good example: it enforces
base-asset composition on creation and token list status on activation. These
are separate checks; a module may apply different criteria for each.
