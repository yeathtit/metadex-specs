# Idea Draft: Message Passing

---

## Background

### How It Works Today (v2)

Cross-chain messaging uses a three-layer stack: a **RootMessageBridge** on Base
that authorizes and routes messages, a **message module** (currently Hyperlane)
that handles transport, and a **LeafHLMessageModule** on each leaf chain that
receives and executes commands.

Multiple contracts send messages independently — root gauges, root fee/incentive
contracts, the gauge factory, and the emergency council each call the bridge
directly. The bridge validates each sender against its command type (e.g. only
the gauge factory can send CREATE_GAUGE, only the emergency council can send
KILL_GAUGE). Fees are paid in WETH, pulled from `tx.origin`.

On the leaf side, the message module is a monolithic handler — it validates the
Hyperlane message, decodes the command, and directly executes the action
(creating gauges, minting xERC20, depositing into reward contracts, etc.).

The v2 design requires the root and leaf Hyperlane modules to share the same
address (the leaf validates `sender == address(this)`), which couples deployment
across chains.

### Why Change

- **Single sender.** In v3, the Voter is the sole originator of all cross-chain
  messages. The distributed sender pattern (gauges, fees, incentives, factory)
  is gone — root-side counterpart contracts no longer exist. The bridge's
  per-command authorization against multiple senders is unnecessary.
- **Different message set.** v2 commands (DEPOSIT, WITHDRAW, NOTIFY,
  CREATE_GAUGE, GET_FEES, GET_INCENTIVES) reflect the old architecture. v3 has
  different needs: rate updates, vote checkpoints, and xTOKEN redemption.
- **Bidirectional messaging.** v2 is root → leaf only. v3 needs leaf → root for
  xTOKEN redemption — the LeafVoter burns xTOKEN locally and sends a message to
  release TOKEN on root.
- **Native ETH fees.** WETH payment adds unnecessary wrapping/unwrapping.
  Payable functions with native ETH are simpler.
- **Federated deployment.** The same-address constraint between root and leaf
  modules creates a deployment dependency. A trusted-sender model allows
  independent deployment.
- **Unordered delivery tolerated.** The transport layer (Hyperlane) does not
  guarantee ordering. The protocol accepts out-of-order delivery as an
  economically negligible cost rather than enforcing ordering.

---

## What Changes

### 1. Voter Absorbs the Bridge

The Voter on root is the sole sender of cross-chain messages and the sole
receiver of messages from leaf chains. Since the Voter already tracks per-chain
state (accumulators, allocation weights, redemption accounting, chain
registration), it absorbs the bridge's responsibilities directly:

- **Chain-to-adapter mapping.** The Voter stores which message adapter handles
  each chain. Registering a chain means creating its per-chain accumulator and
  assigning an adapter.
- **Direct dispatch.** The Voter calls the adapter directly — no intermediate
  bridge contract. The adapter checks that its caller is the Voter.
- **No command-level authorization.** Authorization is implicit: only the Voter
  can send, and the Voter only sends messages that result from legitimate
  protocol operations (allocations, governance actions).

### 2. Symmetric Adapter Pair

Each chain has a **message adapter** deployed on both root and the leaf. The
adapter is a bidirectional transport wrapper — it sends messages via the
underlying transport layer (Hyperlane) and receives messages from it. The
adapter knows nothing about protocol semantics; it handles dispatch, gas
estimation, fee forwarding, and sender validation.

The two adapters in a pair are linked by a **trusted sender** configuration: the
root adapter stores the leaf adapter's address, and vice versa. On receive, the
adapter validates that the message originates from its trusted counterpart. This
replaces the v2 same-address constraint and allows independent deployment.

On root, the adapter delivers received messages to the Voter. On the leaf, the
adapter delivers to the LeafVoter. The Voter and LeafVoter never reference each
other directly — they are fully decoupled by the adapter layer. Registration is
adapters-only: the Voter registers a root adapter per chain, each adapter pair
stores its trusted counterpart, and each LeafVoter registers its leaf adapter.

```mermaid
graph LR
    subgraph Root
        V[Voter]
        BA[Root Adapter]
    end

    subgraph Leaf
        LA[Leaf Adapter]
        LV[LeafVoter]
    end

    V -- "stores per chain" --> BA
    BA -- "delivers to" --> V
    BA -- "trusted sender" --> LA
    LA -- "trusted sender" --> BA
    LA -- "delivers to" --> LV
    LV -- "stores" --> LA
```

### 3. LeafVoter as Sole Leaf Endpoint

All messages arriving on the leaf are delivered to the LeafVoter. The LeafVoter
routes internally to the appropriate contracts (gauges, reward contracts) based
on the command. This mirrors the Voter's role on root.

The LeafVoter is also the sole sender of leaf → root messages (currently only
xTOKEN redemption). It calls the leaf adapter directly.

The LeafVoter stores the address of its registered adapter. Swapping the adapter
(e.g. from Hyperlane to native interop) means deploying a new adapter and
updating the LeafVoter's registration.

### 4. Message Set

**Root → Leaf (from Voter):**

| Command          | Trigger                                           | What It Carries                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ---------------- | ------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rate update      | Allocation change, Minter rate update, settle-all | Weight deltas (`deltaChainWeight`, `deltaTotalVoteWeight`), `minterRate`, and activation timestamp `T_act = root block.timestamp + latency(messageType)`. Allocation updates use `latency = 0` (rate applies on arrival); minter rate updates and settle-all use a non-zero latency (e.g. 60s) so all chains activate simultaneously. When triggered by an allocation, additionally carries allocation details (tokenId, pools, weights, power, decay, operator, calldata) — bundled so rate change and staking weight update arrive atomically. Same-chain reassignments send allocation details only (no rate component). Calldata is one opaque `bytes` per chain, forwarded to reward contracts. |
| Gauge cap update | Emergency council sets cap to zero on root        | Pool identifier, cap value.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Claim rewards    | User claims on root for remote-chain rewards      | Token ID, recipient, pool, reward tokens.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

Allocation details are bundled with rate updates when triggered by an allocation
(an allocation always changes the rate for the affected chain). Rate updates can
also be sent standalone (Minter rate changes, settle-all) without allocation
details.

**Leaf → Root (from LeafVoter):**

| Command | Trigger                     | What It Carries                    |
| ------- | --------------------------- | ---------------------------------- |
| Redeem  | User redeems xTOKEN on leaf | Amount, recipient address on root. |

### 5. Batched Dispatch

When a single transaction affects multiple chains (e.g. an allocation spanning
pools on three chains), the Voter batches and dispatches one message per
affected chain. Each message may contain multiple actions (rate update +
allocation checkpoints for several gauges/stakers on that chain).

Dispatch is all-or-nothing within a transaction. If the Voter must dispatch to N
chains (e.g. settle-all on total weight change), all N dispatches must succeed
or the entire transaction reverts. This preserves the rate propagation invariant
— partial dispatch would leave some chains with stale rates.

Gas limits for cross-chain execution are estimated off-chain and passed to the
adapter, removing the v2 problem of static per-command gas limits that
underestimated dynamic payloads.

### 6. Native ETH Fees

All Voter and LeafVoter functions that trigger cross-chain messages are payable.
The caller sends ETH with the transaction; the Voter forwards the required fee
to the adapter, which forwards to the transport layer. Excess ETH is refunded to
the caller. The caller must provide enough ETH to cover all dispatches in the
transaction — insufficient ETH causes a revert, not partial dispatch. WETH is
not used.

### 7. Static Command Set

The command set is fixed. There is no extensibility mechanism for adding new
commands to an existing adapter. If new message types are needed in the future,
a new adapter is deployed and registered.

### 8. Message Handling

Allocation update messages carry weight deltas, `minterRate`, and an activation
timestamp `T_act = root block.timestamp + latency(messageType)`. Allocation
updates use `latency = 0`; minter rate updates and settle-all use a non-zero
latency. Messages are processed as they arrive — the LeafVoter does not enforce
ordering or reject messages. Since deltas are commutative, message order does
not affect the final state. If messages arrive out of order, the faster message
applies partial state; when the slower message lands, both deltas are applied
and the state is complete. See
[synchronization.md](../synchronization/synchronization.md) section 3.

Other messages (gauge cap updates, claim rewards, redeem) have no ordering
dependency — they are designed to be idempotent or stateless.

**Never-revert allocation processing.** The LeafVoter must not revert when
processing an allocation message. If an allocation references a gauge that
doesn't exist or is in a bad state, the LeafVoter skips that gauge's allocation
rather than reverting. The weight deltas still apply. The unallocated portion is
wasted allocation weight, not a system failure.

**Retry on revert.** Hyperlane retries messages that fail to execute on-chain
(gas-insufficient, malformed). These messages never landed, so the retry is the
first execution. A successfully-executed message is never replayed.

**Reverts on the sending side are invisible.** If a Voter transaction on root
reverts, no message was dispatched. If a leaf → root transaction reverts, the
xTOKEN burn and message dispatch both revert atomically.

### 9. Root-Local Path

Root runs the same leaf deployment as every other chain, and the root LeafVoter
exposes the same interface as any remote LeafVoter. To avoid special-casing the
Voter or LeafVoter code, root uses a **local adapter** — a thin wrapper that
implements the same adapter interface but forwards messages as same-transaction
function calls instead of cross-chain dispatch.

When the Voter sends a message to root's chain ID, it calls the root adapter
like any other chain's adapter. The root adapter calls the root LeafVoter
directly. In the reverse direction, the root LeafVoter calls the root adapter
for redemption, and the adapter calls the Voter directly. No Hyperlane, no
delivery delay — but the calling convention is identical from the Voter's and
LeafVoter's perspective.

This keeps the Voter's dispatch loop branch-free — every chain goes through an
adapter. The special behavior (local call vs cross-chain) is encapsulated
entirely in the adapter implementation. The metadex contracts (LeafVoter,
gauges, reward contracts) are identical on root and leaf chains.

### What Stays the Same

- **Hyperlane as transport.** The initial adapter implementation uses Hyperlane.
  The adapter abstraction allows future replacement without protocol changes.
- **Voter ceiling check as solvency backstop.** The Voter's per-chain ceiling
  check (`totalRedeemed + amount <= ceiling`) prevents over-minting regardless
  of messaging behavior.

---

## How the Changes Interact

The Voter and LeafVoter are symmetric coordination hubs — each is the sole
sender and receiver on its chain. The adapter pair handles transport between
them. All protocol logic lives in the Voter/LeafVoter; the adapter is a pure
transport wrapper.

```mermaid
graph LR
    subgraph Root
        V[Voter]
    end

    subgraph "Leaf Chain"
        LV[LeafVoter]
        G[Gauge]
        FR[Fees Reward]
        IR[Incentive Reward]
    end

    V -- "rate update, allocation checkpoint,\ngauge cap update, claim rewards" --> RA[Adapter - Root]
    RA -- "Hyperlane" --> LA[Adapter - Leaf]
    LA --> LV
    LV --> G
    LV --> FR
    LV --> IR

    LV -- "redeem" --> LA
    LA -- "Hyperlane" --> RA
    RA --> V
```

### Rate Update Flow (Root → Leaf)

The primary message type. Dispatched on every allocation change, Minter rate
update, and settle-all.

```mermaid
sequenceDiagram
    autonumber
    participant V as Voter (Root)
    participant RA as Adapter (Root)
    participant LA as Adapter (Leaf)
    participant LV as LeafVoter

    V->>RA: sendMessage(chainId, rateUpdate + allocationCheckpoints)
    Note over RA: Dispatch via Hyperlane Mailbox
    RA-->>LA: Hyperlane delivery
    Note over LA: Validate origin + trustedSender
    LA->>LV: handleMessage(rateUpdate)
    Note over LV: Settle chain accumulator at old rate
    Note over LV: Process allocation immediately, store/apply rate change
    Note over LV: Settle only affected gauges
```

### xTOKEN Redemption Flow (Leaf → Root)

User burns xTOKEN on the leaf and receives TOKEN on root.

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant LV as LeafVoter (Leaf)
    participant LA as Adapter (Leaf)
    participant RA as Adapter (Root)
    participant V as Voter (Root)
    participant MI as Minter

    U->>LV: redeem(amount, recipient)
    LV->>LV: burn xTOKEN from user
    LV->>LA: sendMessage(REDEEM, amount, recipient)
    LA-->>RA: Hyperlane delivery
    RA->>V: handleMessage(REDEEM, chainId, amount, recipient)
    Note over V: Settle chain accumulator (advance ceiling)
    Note over V: Verify totalRedeemed + amount lte ceiling
    V->>MI: mint(amount + splitterShare)
    MI-->>V: TOKEN
    V-->>U: TOKEN to recipient on root
```

### Batched Allocation Dispatch

A single allocation spanning multiple chains dispatches one message per affected
chain.

```mermaid
sequenceDiagram
    autonumber
    participant U as sTOKEN Holder
    participant V as Voter (Root)
    participant RA as Adapter (Root)
    participant LV1 as LeafVoter (Chain A)
    participant LV2 as LeafVoter (Chain B)

    U->>V: vote(tokenId, pools on Chain A + Chain B)
    Note over V: Settle all affected chains
    Note over V: Compute new rates and proportions

    par Dispatch to Chain A
        V->>RA: sendMessage(chainA, rateUpdate + allocationCheckpoints)
        RA-->>LV1: Hyperlane delivery
        Note over LV1: Update chain state
    and Dispatch to Chain B
        V->>RA: sendMessage(chainB, rateUpdate + allocationCheckpoints)
        RA-->>LV2: Hyperlane delivery
        Note over LV2: Update chain state
    end
```
