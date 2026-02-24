# Idea Draft: MetaRouter

---

## Background

### How It Works Today

The deployed MetaRouter handles swaps and cross-chain bridging via command
dispatch (`execute(bytes commands, bytes[] inputs)`). It supports V2/CL/Uniswap
pool types and Hyperlane-based superswaps (cross-chain swaps via ICA
commit-reveal). It supports multiple bridge types (HypXERC20, XVELO).

Separately, the V2 Router handles liquidity operations (add/remove) for CPMM and
stable pools, and the NonfungiblePositionManager handles CL position lifecycle
(mint, increase, decrease, collect, burn).

Users interact with three contracts depending on the operation. Gauge staking
and reward claiming are entirely separate interactions. There is no way to
compose these atomically — e.g. swap into an LP position and stake it in one
transaction.

---

## What Changes

### 1. Unified Entry Point

One router address for all user-facing operations: swaps, liquidity, CL
positions, gauge staking, reward claiming, bridging, and Metaswaps.

### 2. Extended Command Set

A command dispatch pattern: `execute(bytes commands, bytes[] inputs)`. Users
submit a sequence of single-byte commands with encoded inputs. The router
dispatches each command to the appropriate handler. Commands compose in any
order (callers must sequence funding before spending). The command set covers
the full user lifecycle — from token acquisition through staking and reward
collection:

| Category          | Commands                                                                                          |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| **Swaps**         | V2_SWAP_EXACT_IN, V2_SWAP_EXACT_OUT, V3_SWAP_EXACT_IN, V3_SWAP_EXACT_OUT                          |
| **V2 Liquidity**  | ADD_LIQUIDITY, REMOVE_LIQUIDITY                                                                   |
| **CL Positions**  | MINT_CL_POSITION, INCREASE_CL_LIQUIDITY, DECREASE_CL_LIQUIDITY, COLLECT_CL_FEES, BURN_CL_POSITION |
| **Gauge Staking** | STAKE_GAUGE, UNSTAKE_GAUGE                                                                        |
| **Rewards**       | CLAIM_GAUGE_REWARDS, CLAIM_REWARDS                                                                |
| **Payments**      | TRANSFER, SWEEP, PAY_PORTION, WRAP_ETH, UNWRAP_WETH                                               |
| **Bridging**      | BRIDGE_TOKEN                                                                                      |
| **Cross-chain**   | EXECUTE_CROSS_CHAIN                                                                               |
| **Control flow**  | EXECUTE_SUB_PLAN, BALANCE_CHECK_ERC20                                                             |

Example composed flows:

- `SWAP → ADD_LIQUIDITY → STAKE_GAUGE` (zap into staked LP)
- `UNSTAKE_GAUGE → REMOVE_LIQUIDITY → SWAP → UNWRAP_WETH` (unzap from staked LP
  to ETH)
- `REMOVE_LIQUIDITY → SWAP → UNWRAP_WETH` (unzap from unstaked LP to ETH)
- `SWAP → MINT_CL_POSITION → STAKE_GAUGE` (swap into a staked CL position)
- `UNSTAKE_GAUGE → DECREASE_CL_LIQUIDITY → COLLECT_CL_FEES → SWAP` (exit staked
  CL to single token)
- `DECREASE_CL_LIQUIDITY → COLLECT_CL_FEES → SWAP` (exit unstaked CL to single
  token)
- `CLAIM_GAUGE_REWARDS → SWAP → ADD_LIQUIDITY → STAKE_GAUGE` (compound
  emissions)
- `CLAIM_REWARDS → SWAP → ADD_LIQUIDITY → STAKE_GAUGE` (compound staker rewards
  into LP)

### 3. Router as Transient Custodian

The router holds tokens and NFTs transiently within a single `execute()` call.
This is the key enabler for composed flows — intermediate assets live on the
router between commands, then land at the final destination (user, gauge, pool)
by the end of execution.

Each command that produces output accepts a recipient: `ADDRESS_THIS` (the
router, for chaining into the next command) or an actual address (for terminal
commands that send directly to the user). This avoids unnecessary transfers.

**Auto-sweep:** At the end of every `execute()`, the router returns all
remaining token balances to `msg.sender`. The router tracks which tokens were
touched during execution (via transient storage) and sweeps them automatically.
This guarantees users never lose dust from rounding in liquidity operations,
partial swaps, etc. — no explicit SWEEP command needed in the common case.

SWEEP is still available as an explicit command for edge cases: sending to a
different recipient than `msg.sender`, or sweeping mid-flow to a specific
address.

**V2 staking flow:** Router receives LP tokens from the pool mint, then deposits
them into the gauge on behalf of the user. The gauge pulls LP tokens from the
router and credits the user as the staker.

**CL staking flow:** Router mints a CL position NFT to itself, then deposits the
NFT into the CL gauge on behalf of the user.

**Unstaking flow:** The gauge must support router-authorized withdrawals so the
router can pull assets back into its transient balance for further composition
(e.g. remove liquidity → swap → send).

### 4. V2 Liquidity Commands

**ADD_LIQUIDITY:** The caller passes a pool address. The router validates it via
`isPool()` on the known factories, computes optimal token amounts, transfers
tokens to the pool, and mints LP tokens. The mint recipient is either the user
(direct LP) or the router itself (for chaining into STAKE_GAUGE).

**REMOVE_LIQUIDITY:** Supports two sources for LP tokens:

- **From router balance** (after UNSTAKE_GAUGE) — the LP tokens are already on
  the router from a prior command.
- **Directly from user** — the router pulls LP tokens from `msg.sender` via
  `transferFrom`. User must have approved the router for their LP tokens.

In both cases, the router burns the LP tokens on the pool and receives the
underlying tokens into its transient balance for further composition (e.g. swap
to single token) or auto-sweep to the user.

ETH variants handled via WRAP_ETH/UNWRAP_WETH commands in the sequence rather
than dedicated functions.

### 5. CL Position Commands

The router manages CL position lifecycle via the NonfungiblePositionManager:

- **MINT_CL_POSITION**: Mints a new CL position NFT directly to the user. For
  staking flows, the user approves the router on the NonfungiblePositionManager,
  and a subsequent STAKE_GAUGE transfers the NFT into the gauge.
- **INCREASE_CL_LIQUIDITY**: Adds liquidity to an existing position. User
  approves router as operator on the NonfungiblePositionManager.
- **DECREASE_CL_LIQUIDITY**: Removes liquidity. Tokens land in the router's
  balance for further composition (e.g. swap, unwrap).
- **COLLECT_CL_FEES**: Collects accrued fees to the router's balance or directly
  to the user.
- **BURN_CL_POSITION**: Burns an empty position NFT.

For staked positions, the router unstakes → operates → restakes atomically. No
passthrough functions needed in the gauge. This also enables rebalancing and
compounding as composed flows:

- `UNSTAKE_GAUGE → DECREASE_CL_LIQUIDITY → COLLECT_CL_FEES → SWAP → MINT_CL_POSITION → STAKE_GAUGE`
  (rebalance to new range)
- `UNSTAKE_GAUGE → COLLECT_CL_FEES → INCREASE_CL_LIQUIDITY → STAKE_GAUGE`
  (compound fees)

### 6. Gauge Staking Commands

**STAKE_GAUGE:** The router deposits LP tokens or CL position NFTs into a gauge
on behalf of a recipient. The router is `msg.sender`; the user is credited as
the staker. Requires gauges to support a `deposit(amount/tokenId, recipient)`
pattern.

**UNSTAKE_GAUGE:** The router withdraws staked assets from a gauge on behalf of
the user into its transient balance for further composition. Requires gauges to
support operator approvals — the user approves the router once (bounded), and
the router can pull staked assets via a `transferFrom`-style withdrawal. See
[gauge.md](../gauge/gauge.md) section 10.

### 7. Reward Claiming Commands

**CLAIM_GAUGE_REWARDS:** Claims emission rewards (xTOKEN) from a gauge on behalf
of the user into the router's transient balance. Uses gauge operator approval.
See [gauge.md](../gauge/gauge.md) section 10.

**CLAIM_REWARDS:** Claims fee and incentive rewards from staker reward contracts
into the router's transient balance. Stakers often receive rewards in multiple
tokens — this command collects them so they can be swapped and compounded in one
flow. Particularly useful for relay compounding
(`CLAIM_REWARDS → SWAP → ADD_LIQUIDITY → STAKE`).

### 9. Caller Validation on Operator Commands

Any command that acts on assets belonging to an `owner` enforces
**`owner == msg.sender`**. The router only acts on behalf of its caller — nobody
else can use your approvals. This applies to:

- **Gauge commands:** UNSTAKE_GAUGE, CLAIM_GAUGE_REWARDS, CLAIM_REWARDS — the
  `owner` being withdrawn from or claimed for must be `msg.sender`.
- **CL position commands:** DECREASE_CL_LIQUIDITY, COLLECT_CL_FEES,
  BURN_CL_POSITION — the NFT owner must be `msg.sender` (or the router itself,
  for transient custody flows).
- **Liquidity commands:** REMOVE_LIQUIDITY, when pulling LP tokens directly from
  an owner (not from router balance), enforces `owner == msg.sender`.
- **Token pulls:** Swap commands that pull tokens always use `msg.sender` as the
  source.

Without this, an attacker could call
`execute([UNSTAKE_GAUGE(victim), SWAP(bad_rate)])` or
`execute([DECREASE_CL_LIQUIDITY(victim's tokenId), COLLECT_CL_FEES, SWAP])` and
drain assets, because the gauge/NonfungiblePositionManager would see the router
(an approved operator) as `msg.sender` and release the tokens. The attacker
controls the subsequent commands and can direct output anywhere.

### 8. Cross-Chain Bridging

Carried over from the existing MetaRouter. `BRIDGE_TOKEN` bridges HypERC20
tokens cross-chain via Hyperlane. XVELO bridge support is dropped — the new
TOKEN is a HypERC20 natively, so only a single bridge type is needed.

### What Stays the Same

- Stateless — no persistent state between transactions
- No protocol fees — fees handled by underlying pools
- No interaction with voting or emissions internals
- Deadline parameter reverts stale transactions
- Sub-plans with allow-revert for fallback paths
- Superswaps via Hyperlane ICA commit-reveal (unchanged from existing
  MetaRouter)

**New interactions:** The router now touches gauges (staking/unstaking/claiming)
and the NonfungiblePositionManager (CL positions), but does not interact with
the emissions coordination layer (Voter, LeafVoter, reward distribution
contracts).

---

## How the Changes Interact

```mermaid
graph TD
    U[User] -->|execute| R[Router]
    R --> V2[V2 Pools - swap + LP]
    R --> CL[CL Pools - swap]
    R --> NPM[NonfungiblePositionManager - CL positions]
    R --> UV[Uniswap V2/V3/V4]
    R --> G[Gauges - stake/unstake/claim]
    R --> BR[HypERC20 Bridge]
    R -->|commit-reveal| ICA[Hyperlane ICA]
    ICA -.->|relay| R2[Router - Dest]
    BR -->|bridge tokens| MB[Hyperlane Mailbox]
    MB -.-> R2
```

### Transient Custody Flow (Zap Example)

```mermaid
sequenceDiagram
    participant User
    participant Router
    participant Pool as V2 Pool
    participant Gauge

    User->>Router: execute([SWAP, ADD_LIQUIDITY, STAKE_GAUGE])
    Note over User,Router: user pre-approved router for tokenA
    Router->>Pool: SWAP — pull tokenA from user, swap partial → tokenB
    Router->>Pool: ADD_LIQUIDITY — send tokenA + tokenB, mint LP to router
    Pool->>Router: LP tokens minted to router
    Router->>Gauge: STAKE_GAUGE — deposit LP, credit user
    Gauge->>Router: pulls LP tokens from router
    Note over Gauge: user credited as staker
    Router->>User: auto-sweep — return dust tokenA/tokenB
```

---

## Required Changes in Other Contracts

The router needs the following from other contracts. Implementation details
belong in the respective idea drafts.

| Contract           | What the router needs                                                                                                                                                                                             | Detail                                       |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| **V2 Gauge**       | Deposit-for-recipient, operator-approved withdrawal, operator-approved claim                                                                                                                                      | See [gauge.md](../gauge/gauge.md) section 10 |
| **CL Gauge** (new) | Same as V2 gauge but for NFT positions: deposit-for-recipient with NFT, operator-approved withdrawal, operator-approved claim. No passthrough functions needed — router unstakes → operates → restakes atomically | See [gauge.md](../gauge/gauge.md) section 10 |
