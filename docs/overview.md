# System Overview: MetaDEX — Federated Multi-Chain

This document summarizes how all v3 components fit together. Each component has
its own idea draft with full behavioral detail.

The v3 design supports continuous allocation and is structured to enable future
protocol upgrades gradually — features can be toggled on per chain while
contracts remain immutable.

---

## Terminology

v3 updates the system terminology to be more accessible. The "How It Works
Today" sections in each idea draft use v2 terms; "What Changes" onward uses v3
terms.

| v2 Term                          | v3 Term                                  |
| -------------------------------- | ---------------------------------------- |
| Lock, escrow, vote-escrow        | **Stake / staking**                      |
| veAERO, veNFT                    | **sAERO / sTOKEN (generic)**             |
| Voter, locker                    | **Staker / sTOKEN holder**               |
| Lock period, lock duration       | **Staking period**                       |
| Voting power, voting weight      | **sAERO weight / staking weight**        |
| Vote, voting (directing rewards) | **Allocate / allocating**                |
| Emissions, weekly emissions      | **AERO rewards** (emissions still valid) |
| Voting rewards, voter rewards    | **Exchange revenue / protocol revenue**  |

Governance voting is unchanged — "voting" in the Governor context still means
voting on proposals.

---

## Glossary

| Term                      | Meaning                                                                                                                                                                                                                                                           |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Root**                  | The Base chain side of the federation. Root contracts (Voter, VotingEscrow, Minter) live on Base and coordinate the system. "Root allocation" = allocating on Base via the Voter, with results propagated cross-chain to leaf chains.                             |
| **Leaf**                  | Any chain running a leaf deployment — including Base itself. Leaf contracts (LeafVoter, Gauge, Rewards) operate locally. When "leaf" modifies a contract name (e.g. LeafVoter), it means the per-chain instance as opposed to the root coordinator.               |
| **Core contracts**        | The root-only coordination layer: Minter, VotingEscrow, Voter, Governor. These manage emissions, staking weight, cross-chain allocation, and governance.                                                                                                          |
| **Metadex contracts**     | The per-chain contract set that forms the DEX: LeafVoter, pools, gauges, reward contracts, factories, and modules. Deployed identically on every chain (including root). Each leaf deployment operates independently, coordinated by the root Voter via messages. |
| **xTOKEN**                | Per-chain ERC20 receipt token — not a XERC20 or bridged token. Minted locally by gauges when LPs claim emissions, burned locally on redemption. A cross-chain message (not a token transfer) triggers TOKEN release on root. 1:1 redeemable.                      |
| **Chain reward rate**     | The per-second emission rate allocated to a chain by the Voter. Computed as `chainWeight / totalVoteWeight × minterRate`. The LeafVoter distributes this rate among its gauges in proportion to allocation weight.                                                |
| **Activation timestamp**  | `T_act = root block.timestamp + latency(messageType)`. The timestamp at which a rate update takes effect on the leaf. Allocation updates use `latency = 0`; minter rate updates use `latency > 0` so all chains activate simultaneously.                          |
| **Ceiling**               | Per-chain accumulator on the Voter that tracks total emissions allocated to a chain over time. Redemptions are bounded by the ceiling — no chain can redeem more TOKEN than its ceiling allows. The hard backstop against over-emission.                          |
| **Settle-all**            | When `totalVoteWeight` changes (affecting all chains' rates), the Voter settles every chain's accumulator at the old rate before applying new rates. Ensures the sum of chain accruals matches global emissions.                                                  |
| **Adapter pair**          | A pair of contracts (one on root, one on leaf) that handle cross-chain message transport. Currently Hyperlane. Root uses a local adapter for same-tx calls. The Voter and LeafVoter are the sole endpoints — adapters are pure transport.                         |
| **Decay**                 | Allocation weights decline over time following the sTOKEN's staking schedule. Resolved lazily on the next state change. Prevents stale allocations from holding disproportionate influence.                                                                       |
| **Continuous allocation** | Allocations can change at any time (subject to cooldowns). No epochs, no distribute window. The Minter drips per second. Rate updates propagate immediately on allocation changes. Replaces v2's weekly epoch model.                                              |
| **pauseChain**            | Governance tool on the Voter. Blocks message dispatch to a chain — its leaf rate becomes stale. The ceiling continues to accrue. Used for temporary disruptions. On unpause, accumulated deltas converge the leaf.                                                |
| **suspendChain**          | Governance tool on the Voter. Freezes the chain's ceiling, blocks new allocation assignment. Existing allocations decay naturally. Used for prolonged or severe disruptions. Does not propagate cross-chain — applied independently on each side.                 |

---

## Architecture

The monolithic v2 system (single Voter managing all gauges, emissions, and
allocations) is being replaced by a federated model where each chain runs its
own leaf deployment, coordinated from root.

**Root is not special.** It runs the same leaf deployment as every other chain.

**Core contracts** remain on root: Minter, VotingEscrow, Voter, Governor. These
manage the core TOKEN system — emissions, staking weight, cross-chain
allocation, and governance. Actions requiring multi-entity coordination
originate on root. The emergency council deactivates gauge emissions by setting
the per-gauge cap to zero on the factory, using the same path as governance
does.

**Metadex contracts** are deployed on each chain (including root):
FactoryRegistry, Pool + PoolFactory, Gauge + GaugeFactory, Rewards +
RewardsFactory, LeafVoter, TokenRegistry, and modules (GaugeCreation, etc.).
Protocol actions that previously took place on root now happen locally on each
chain within the leaf deployment.

### Components

| Component                | Location          | Idea Draft                                                  | Role                                                                                                                                                                                                                                                                                                                                                                            |
| ------------------------ | ----------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Voter**                | Root              | [voter.md](voter/voter.md)                                  | Cross-chain emission allocation, per-chain accumulators, decaying allocation weights, message dispatch/receipt, redemption accounting, chain suspend/resume                                                                                                                                                                                                                     |
| **LeafVoter**            | Each chain        | [leaf-voter.md](leaf-voter/leaf-voter.md)                   | Per-gauge allocation, fee flush, cooldowns, gauge creation, reward proxying, xTOKEN redemption; per-gauge effective/allocated rate tracking; chain-level unused emissions accumulator; proxies unused claim/burn to root                                                                                                                                                        |
| **Gauge**                | Each chain        | [gauge.md](gauge/gauge.md)                                  | LP staking (v2-pool + CL-pool), xTOKEN minting, fee collection, LP incentives; receives effective (cap-applied) rate from LeafVoter; reports early unstake forfeits to LeafVoter                                                                                                                                                                                                |
| **GaugeFactory**         | Each chain        | [gauge-factory.md](gauge/gauge-factory.md)                  | Deployment: uniform createGauge interface, type tag, type-specific init; early unstake penalty; stores and manages default and per-gauge emission rate caps; governance-designated cap operator authorized to adjust per-gauge caps within governance-set bounds in response to the fee-to-emissions signal; per-gauge referral shares bounded by a maximum cap                 |
| **Rewards**              | Each chain        | [rewards.md](rewards/rewards.md)                            | Continuous fee/incentive accrual for stakers, self-contained decay                                                                                                                                                                                                                                                                                                              |
| **xTOKEN**               | Each chain        | [xtoken.md](xtoken/xtoken.md)                               | Per-chain receipt token, minted by gauges, burned on redemption, 1:1 redeemable for TOKEN on root                                                                                                                                                                                                                                                                               |
| **Message Passing**      | Root + each chain | [message-passing.md](message-passing/message-passing.md)    | Bidirectional cross-chain messaging via adapter pairs, Voter/LeafVoter as sole endpoints                                                                                                                                                                                                                                                                                        |
| **FactoryRegistry**      | Each chain        | [factory-registry.md](factory-registry/factory-registry.md) | Approved factory sets (pool, gauge, rewards factories)                                                                                                                                                                                                                                                                                                                          |
| **GaugeCreationModule**  | Each chain        | [gauge-creation.md](gauge-creation/gauge-creation.md)       | Validation-only gate for gauge creation, multiple modules per chain. Validates referral address and share at creation. Gauges created as not-active; activated via permissionless `activateGauge` when both tokens are listed                                                                                                                                                   |
| **Minter**               | Root              | [minter.md](minter/minter.md)                               | Per-second emission rate, mints on redeem, operator-set rate                                                                                                                                                                                                                                                                                                                    |
| **Splitter**             | Root              | [splitter.md](splitter/splitter.md)                         | Receives additional % on top of each mint, splits to team/grants/ecosystem                                                                                                                                                                                                                                                                                                      |
| **VotingEscrow**         | Root              | [voting-escrow.md](voting-escrow/voting-escrow.md)          | sTOKEN staking, staking weight with decay, source of truth for sTOKEN state; stake creation accepts integer weeks or a permanent opt-in flag to create directly in permanent (non-decaying) mode in a single step                                                                                                                                                               |
| **Governor**             | Root              | [governor.md](governor/governor.md)                         | sTOKEN-native governance: per-tokenId voting, fractional counting for custodial contracts, timelock, veto, late quorum extension, on-chain proposal comments                                                                                                                                                                                                           |
| **PoolFactory**          | Each chain        | [pool-factory.md](pool-factory/pool-factory.md)             | Per-type factories (VolatilePoolFactory, StablePoolFactory, CL); maintains pageable on-chain indexes: all pools in creation order, all tokens seen across pools, and per-token pool lists — no off-chain infrastructure required                                                                                                                                                |
| **TokenRegistry**        | Each chain        | [token-registry.md](token-registry/token-registry.md)       | Per-chain ERC721 token registry: NFT minted per token for on-chain metadata (description, logo, links); token listing is a separate governance action gating gauge activation and incentive eligibility — minting an NFT does not list a token; governance-assigned numeric tiers for token classification (stablecoins, bluechips, LSTs, etc.) readable by any on-chain module |
| **MetaRouter**           | Each chain        | [metarouter.md](metarouter/metarouter.md)                   | Clean-room command-dispatch router: swaps (V2/CL), V2 liquidity, CL position management, gauge staking/unstaking/claiming via operator approvals, cross-chain bridging, superswaps. Single entry point for all user operations                                                                                                                                                  |
| **Quoter**               | Each chain        | [quoter.md](metarouter/quoter.md)                           | Extends MixedRouteQuoterV2 with V2 liquidity quoting (quoteAddLiquidity, quoteRemoveLiquidity). Swap quoting (V2, CL, mixed paths) already covered by existing MixedRouteQuoterV2                                                                                                                                                                                               |
| **Synchronization**      | Cross-cutting     | [synchronization.md](synchronization/synchronization.md)    | Rate activation timestamps, settle-into-the-future processing, process-as-they-land delivery, pauseChain/suspendChain, ceiling top-up                                                                                                                                                                                                                                           |
| **Slipstream**           | Each chain        | [slipstream.md](slipstream/slipstream.md)                   | Concentrated liquidity AMM with tick-based pricing, dual staked/unstaked liquidity model, per-tick reward growth accumulator                                                                                                                                                                                                                                                    |
| **V2 Pool**              | Each chain        | [v2-pool.md](v2-pool/v2-pool.md)                            | Split into VolatilePool (volatile, all chains) and StablePool (stable, selective). TWAP oracle moves to 1-minute circular buffer. Curves, liquidity, fee custody unchanged                                                                                                                                                                                                      |
| **V2 Custom Fee Module** | Each chain        | [custom-fee-module.md](v2-pool/custom-fee-module.md)        | Per-pool custom fee overrides for V2 pools; single default fee per module (no stable/volatile branching)                                                                                                                                                                                                                                                                        |

### Allocation Model

Staking weight is managed on root via VotingEscrow. Allocations reach leaf
chains through two paths:

- **Root allocation (default).** Users allocate on root via the Voter for pools
  across any chain. Cross-chain messages propagate rate updates and allocation
  details to LeafVoters.
- **Local allocation (future, per-chain toggle).** When enabled, users allocate
  directly on the leaf chain's LeafVoter for instant same-transaction rate
  updates. Both paths can be active simultaneously — root allocation remains
  available when local allocation is enabled. Local allocation will be initially
  disabled until the frontend supports it.

The LeafVoter stores the sTOKEN ID, operator address, staking weight, and decay
schedule locally — making it self-contained for allocation and reward accrual
without querying the VotingEscrow. The operator address accommodates multisigs
and other contracts with different addresses across chains.

Allocation cooldown duration is set on the root Voter and propagated to each
LeafVoter. All chains use the same value.

Allocations carry extensible calldata per gauge, encoded into one `bytes` per
chain for cross-chain transport. The Voter and LeafVoter are structural
passthroughs — reward contracts interpret the content. See
[rewards.md](rewards/rewards.md) section 7.

---

## How Components Interact

```mermaid
graph TD
    O[Operator] -- "set emission rate" --> M[Minter]
    M -- "global emission rate" --> V[Voter]
    U[sTOKEN Holder] -- "allocate with decay" --> V

    V -- "rate update + allocations" --> A1[Adapter - Root]
    A1 -- "Hyperlane" --> A2[Adapter - Leaf]
    A2 --> LV1[LeafVoter Chain A]
    A2b[Adapter - Leaf] --> LV2[LeafVoter Chain B]

    V -- "mint on redeem" --> M
    M -- "TOKEN" --> V
    M -- "Splitter share" --> S[Splitter]
    V -- "TOKEN" --> R[Redeemer on Root]

    subgraph "Each Chain (leaf deployment)"
        LV[LeafVoter]
        G[Gauge]
        GF[GaugeFactory]
        FR[Fees Reward]
        IR[Incentive Reward]
        P[Pool]
        GCM[GaugeCreationModule]
        TR[TokenRegistry]

        LV -- "gauge reward rate" --> G
        LV -- "flush fees" --> G
        LV -- "checkpoint / reset" --> FR
        LV -- "checkpoint / reset" --> IR
        LV -- "check listing on activateGauge" --> TR
        GCM -- "validate" --> LV
        GF -- "deploy" --> G
        P -- "swap fees" --> G
        G -- "fees" --> FR
        G -- "mint xTOKEN" --> LP[LPs]
    end

    LV -- "REDEEM message" --> A2c[Adapter - Leaf]
    A2c -- "Hyperlane" --> A1
    A1 --> V
```

---

## Key Flows

### 1. Emission Rate Setting

1. Operator computes desired rate off-chain (based on fees × multiplier or other
   methodology)
2. Operator sets new emission rate on the Minter
3. Minter propagates to Voter, which settles all chains at the old rate before
   applying the new one
4. Voter recomputes per-chain rates and dispatches rate updates to each chain in
   the same transaction

### 2. Allocation and Reward Distribution

1. sTOKEN holder allocates on root via the Voter for pools across chains, with
   optional per-gauge calldata (e.g. per-token fee direction)
2. If `totalVoteWeight` changed, Voter settles all chains (not just affected
   ones) to prevent rate drift — see Voter idea draft, section 3
3. Voter resolves decay, advances per-chain ceilings, computes new chain reward
   rates
4. Voter dispatches rate update + allocation checkpoints to affected LeafVoters
   via adapter pair
5. LeafVoter updates chain-level state and settles only affected gauges;
   unaffected gauges settle lazily on their next interaction

### 3. Cross-Chain Message Passing

Messages flow bidirectionally through adapter pairs. The Voter and LeafVoter are
the sole endpoints — no other contract sends or receives cross-chain messages.
See [message-passing.md](message-passing/message-passing.md).

**Root → Leaf:** rate updates (+ allocation checkpoints), gauge cap updates,
claim rewards. **Leaf → Root:** xTOKEN redemption.

Key properties:

1. **No ordering enforcement.** Messages are processed as they arrive.
   Out-of-order delivery is an accepted cost — economically negligible per
   stress test.
2. **Never-revert execution.** The message handler must not revert on valid
   messages — unknown gauges or bad state cause a graceful skip, not a revert.
3. **Voter dispatches directly to the adapter** — no intermediate bridge
   contract. The adapter is a pure transport wrapper (Hyperlane today, swappable
   later). Root uses a local adapter that forwards as same-tx calls.
4. **Trusted sender pairs.** Each adapter pair (one per chain) is linked by
   configured addresses. The leaf adapter validates that messages originate from
   its trusted counterpart on root, and vice versa.
5. **Static command set.** No extensibility mechanism. New message types require
   a new adapter.
6. **Native ETH fees.** All cross-chain functions are payable. Callers send ETH;
   excess is refunded.

### 4. LP Staking and Claiming

1. LPs deposit pool tokens into gauges on any chain
2. Gauge accrues rewards at the rate set by the LeafVoter (Synthetix
   accumulator)
3. LP claims — gauge mints xTOKEN based on emission rate. xTOKEN is a standard
   ERC20 — LPs can hold, trade locally, or use in DeFi before redeeming
4. LP redeems xTOKEN via the LeafVoter — xTOKEN is burned on the leaf, a REDEEM
   message is sent to root
5. Voter settles the chain's accumulator, verifies the ceiling, and mints TOKEN
   via the Minter
6. TOKEN is delivered to the user's recipient address on root

### 5. Fee and Incentive Rewards for Stakers

1. On every allocation state change, LeafVoter flushes fees from affected gauges
   to fee reward contracts
2. Fee reward contracts distribute to stakers proportionally by decaying staking
   weight — fees accrue for the duration allocations are active, not from a
   snapshot
3. Incentive programs stream tokens at a constant rate over a specified
   duration. Programs are created ahead of time with amount + duration. Multiple
   programs can run concurrently. Accrual is continuous at `block.timestamp`.
   Incentives are pro-rata across all stakers
4. **Cross-chain allocation settlement ordering:** departing stakers are settled
   at `block.timestamp`, removed, THEN rate update is processed and fees flush —
   prevents departing stakers from earning post-departure fees
5. If no stakers are active, fees are buffered in the gauge until a new staker
   arrives
6. Claims can originate from root (proxied via cross-chain message) or locally.
   Claims are O(1) per reward token — no epoch iteration

### 6. Gauge Creation and Activation

1. Anyone calls LeafVoter with a GaugeCreationModule reference
2. Module validates pool composition (e.g. HQLA base asset) and returns
   approve/reject
3. LeafVoter deploys gauge + reward contracts via factories from local
   FactoryRegistry
4. Gauge is created as **not-active** — LP staking and incentives work.
   Allocations are accepted but produce no emissions (weight tracked as wasted
   allocation)
5. After both tokens are listed in the TokenRegistry, anyone calls
   `activateGauge` — LeafVoter checks the TokenRegistry, marks gauge active
6. Governance or the emergency council can halt emissions on any active gauge by
   setting its per-gauge emission cap to zero on the factory

---

## Key Design Principles

- **Pull over push.** Real TOKEN stays on root. Leaf chains mint receipt tokens.
  TOKEN only moves when someone redeems.
- **Mint on redeem.** The Minter mints exactly the amount of xTOKEN being
  redeemed, not the full accumulated allocation. The Voter's per-chain
  accumulator is a safety ceiling, not a mint trigger. Divergence between
  allocated and redeemed is expected (gauge caps, non-active gauges, zero
  stakers) and harmless — unused ceiling is wasted allocation weight, not wasted
  TOKEN.
- **Lazy settlement.** Per-gauge accumulators settle on state changes, not
  eagerly. Stale gauges drift until their next interaction. Chain-level
  settlement is eager — when `totalVoteWeight` changes, the Voter settles all
  chains before applying new rates to maintain the global conservation
  invariant.
- **Continuous, not epoch-based.** Minter drips per second. Allocations can
  change anytime (subject to cooldowns). No distribute window.
- **Fee-responsive stimulus.** Emission rate computed as a multiplier of
  protocol fees. Ties inflation to revenue.
- **Decaying allocations.** Allocation weights decay with sTOKEN staking
  schedules. Stale allocations lose influence over time.
- **Self-contained leaf chains for accrual.** Each leaf deployment operates
  independently for day-to-day accrual — LeafVoters cache all needed data
  (allocations, weight, decay), gauges accrue emissions, and reward contracts
  distribute fees and incentives without querying root. Settlement (xTOKEN
  redemption) sends a message to root, where TOKEN is minted and delivered.
- **Chain-level rate updates minimize delay impact.** The Voter updates reward
  rates at the chain level, not per gauge. This spreads the impact of
  cross-chain message delays across all gauges on a chain rather than
  concentrating it on individual gauges.
- **Rate propagation invariant.** Any transaction on the Voter that changes
  chain reward rates must dispatch rate updates to all affected chains in the
  same transaction. This ensures the leaf's rate always matches root —
  `oldRate × elapsed` on the leaf exactly matches root's accrual. Without eager
  dispatch, unsent checkpoints can be overwritten by subsequent rate changes,
  causing leaf-root mismatch.
- **Global conservation.** Total minted across all chains cannot exceed total
  emissions. Settle-all on `totalVoteWeight` change ensures the sum of chain
  accrual rates always equals the global Minter rate — so cumulative ceilings
  cannot exceed cumulative emissions. Each chain's redemptions are bounded by
  its ceiling in the Voter. Actual minting is strictly less (only redeemed
  xTOKEN triggers minting).
- **Modular and immutable.** Contracts are simple and focused. Complex logic
  (rate automation, split rules) lives in separate, replaceable contracts.
- **No message ordering enforcement.** Messages are processed as they arrive.
  Out-of-order delivery is an accepted cost — economically negligible per stress
  test. The per-chain ceiling is the backstop against over-emission.
- **No accrual freezing.** All contracts accrue at `block.timestamp` naturally.
  No freezing of emissions, fees, or incentives. Rate updates are processed on
  arrival — with `activationDelay > 0`, the leaf pre-settles up to the
  activation timestamp even if it lies in the future, avoiding any pending
  queue. See [synchronization.md](synchronization/synchronization.md).
