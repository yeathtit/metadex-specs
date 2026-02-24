# Idea Draft: Fees + Incentive Rewards

---

## Background

These contracts escrow fees (earned via swaps) or incentives (deposited by
protocols). These rewards go to voters at the end of each epoch, as compensation
for directing protocol emissions towards the gauges. The rewards are escrowed
separately.

### How It Works Today (Version 2)

Each pool's gauge has two associated reward contracts: **FeesVotingReward**
(trading fees) and **IncentiveVotingReward** (third-party incentives). Both
distribute rewards to veNFT holders who vote on that gauge.

Both use **epoch-bucketed distribution**. A voter's share of an epoch's rewards
is determined by their voting power at the **end of the epoch** relative to
total supply at the same moment. Only completed epochs count.

Fees earned in epoch X-1 are distributed to the rewards contract in epoch X, to
be collected by voters in epoch X+1.

```mermaid
sequenceDiagram
  autonumber
  %% Participants
  participant U as User
  participant V as Voter
  participant VE as VotingEscrow
  participant G as Gauge
  participant FR as Fees Reward
  participant IR as Incentives Reward
  participant P as Pool
  participant PR as Protocol
  participant K as Keeper

  %% =========================
  %% Epoch X
  %% =========================
  note over U,K: Epoch X
  par Keeper distributes emissions and deposits fees from epoch X-1 into fees reward (first hour of epoch)
    %% (1) Weekly emissions distribution
    K->>V: distribute(_gauge)
    V->>G: notifyRewardAmount(_token, _amount)
    G->>P: claimFees()
    P-->>G: fee amounts
    G->>FR: notifyRewardAmount(_token, _amount)
  and User voting (any time before last hour of epoch)
    %% (2) User votes -> updates reward positions
    U->>V: vote(_tokenId, _poolVote[], _weights[])
    V->>VE: isApprovedOrOwner(_spender, _tokenId)?
    VE-->>V: ok
    loop for each i in _poolVote
      V->>FR: _withdraw(_poolWeight, _tokenId)
      V->>IR: _withdraw(_poolWeight, _tokenId)
      V->>FR: _deposit(_poolWeight, _tokenId)
      V->>IR: _deposit(_poolWeight, _tokenId)
    end
  and Protocol deposits incentives (optional within epoch)
    %% (3) Protocol deposits incentives
    PR->>IR: notifyRewardAmount(_token, _amount)
  end

  %% =========================
  %% Epoch X+1 (user claims rewards from Epoch X)
  %% =========================
  note over U,K: Epoch X+1

  par User claims rewards + fees (after first hour of epoch)
    %% (4) User claims incentives
    U->>V: claimIncentives(_incentives, _tokens, _tokenId)
    loop for each incentives reward
      V->>IR: getReward(_tokenId, _tokens[i])
      IR-->>V: rewards
    end
    V-->>U: rewards

    %% (5) User claims fees
    U->>V: claimFees(_fees, _tokens, _tokenId)
    loop for each fees reward
      V->>FR: getReward(_tokenId, _tokens[i])
      FR-->>V: rewards
    end
    V-->>U: rewards
  end
```

**V2 Functionality:**

- **`notifyRewardAmount`** — deposits rewards (pool fees or protocol incentives)
  into the contract for collection in the following epoch.
- **`_deposit`** — deposits veNFT votes as weights to determine reward split.
  Weights are static and do not decay (note: true for v2 deploy commit, but
  latest v2 has decaying weights).
- **`_withdraw`** — withdraws previously deposited veNFT votes.
- **`getReward`** — collects rewards from past epochs proportionally based on
  voting power contribution at the end of each epoch.

### Why Change

> _From this point, the draft uses v3 terminology: veNFTs → sTOKENs, voters →
> stakers, voting power → staking weight, votes → allocations. See
> [Terminology](../overview.md#terminology) for the full mapping._

- **Gaming:** A voter can place votes late in the epoch and earn the same as one
  who voted for the full 7 days.
- **Duration-blind:** Voting for 1 day and 7 days yields the same share if both
  are active at the end-of-epoch snapshot.
- **Delayed emission assignment:** Voters assign emissions based on historical
  rewards instead of anticipated future fees, resulting in inefficient
  allocation.

The goal is to make rewards proportional to **how long votes are active and how
much voting power is present**, with continuous accrual and constant-cost
claims.

---

## What Changes

### 1. Continuous Reward Accrual

Rewards accrue proportionally to the duration that allocations are active, not
from a single snapshot. A staker active for 3 of 7 days earns ~3/7 of the share
they'd earn over the full period (adjusted for relative staking weight).

The system tracks a running tally of reward earned per unit of staking weight.
On any state change (allocate, reset, claim), the tally updates and pending
rewards are computed from the delta since last interaction, multiplied by the
staker's weight.

### 2. Fees Accrue While Voting

Fees accrue to stakers **for the duration they are allocating on the gauge**,
not based on historical snapshots from prior epochs. Fees are flushed from the
gauge into the reward contract on every state change (allocate, reset). At the
moment fees arrive, they are distributed among active stakers proportionally to
their current staking weight — this is exact since total supply is known
precisely at that moment.

If no stakers are active on a gauge (total staking weight is zero), fees are
**buffered in the gauge** rather than flushed. The gauge only flushes fees when
there are active stakers to receive them. When a new staker checkpoints in, the
next fee flush distributes the buffered fees to that staker (and any others
present).

### 3. Self-Contained Decaying Allocation Weights

Allocation weights in reward contracts **decay over time**, matching sTOKEN
staking decay. Instead of `deposit`/`withdraw`, the Voter calls checkpoint or
reset on the reward contract, which records the staker's weight along with all
information needed for decay calculation.

Reward contracts make **no external calls** — they receive everything needed for
decay on checkpoint. This is critical for cross-chain reward contracts, which
must operate independently without access to the voting escrow.

Before recording a new checkpoint, the system settles the staker's pending
rewards under their **old** decayed weight, then records the new weight.
Permanent stakes maintain constant weight with no decay.

### 4. Incentive Programs Stream at a Constant Rate

Incentives shift from epoch-bucketed lump sums to **streaming programs**. A
depositor specifies a total token amount and duration; tokens stream at a
constant rate over that period.

Key properties:

- **Created ahead of time** with token, amount, start time, and duration. Tokens
  transfer on creation.
- **Constant rate:** tokens per second from start to end, no epoch bucketing.
- **Multiple programs per token** are supported. Overlapping programs are
  allowed — each program is independent with its own duration and rate.
- **Sweepable:** Unspent incentive tokens (e.g. from zero-staker periods) can be
  recovered by the program creator.
- **Gauge must be alive** and token must be whitelisted.
- **No cap on reward tokens.** Claims use a reward ID, so gas costs are bounded
  per claim regardless of total active reward tokens.

Streaming is accounted for on each state change — the system computes tokens
streamed since the last update and distributes them among stakers by current
staking weight.

### 5. Cross-Chain Allocation Settlement Ordering

When a cross-chain allocation change arrives on the leaf (e.g. staker reassigns
from this chain to another), the order of operations in the reward contracts
prevents departing stakers from earning rewards they shouldn't:

1. **Settle and remove staker.** The reward contract settles accrued rewards and
   removes the staker's weight.
2. **Fee flush.** Accumulated fees from the gauge are deposited into the reward
   contract and distributed among remaining stakers (the departing staker is
   already gone).

The ordering ensures departing stakers are settled and removed before fees
flush, so they don't earn fees they shouldn't. During the propagation delay, the
departing staker earns fees and incentives up to `block.timestamp` — they were
legitimately allocating during that window. The misallocation from the stale
rate during propagation is economically negligible (see
[synchronization.md](../synchronization/synchronization.md)).

### 6. Simplified Claims with Nominated Recipient

Claims require a **nominated recipient address** passed directly to `getReward`.
This replaces the current `setRecipient` pattern and is necessary to remove the
`setRecipient` requirement for superchain claims.

Fee claims do not require a token list — the contract knows its fee tokens (pool
pair tokens). Incentive claims supply which tokens to collect.

### 7. Extensible Calldata on Checkpoint

The `checkpoint` call accepts an additional `bytes calldata` parameter,
forwarded from the Voter through the LeafVoter. The Voter and LeafVoter do not
interpret it — each reward contract decides whether and how to use it. This
keeps the voting interface extensible: new pool, gauge, or reward types can
define custom checkpoint behavior without changing the Voter or LeafVoter.

Users specify calldata per gauge at allocation time. For cross-chain transport,
per-gauge calldata is encoded into a single `bytes` per chain. The LeafVoter
structurally splits the chain-level payload into per-gauge segments and forwards
each to the corresponding reward contracts — it does not interpret the content.

**Empty or malformed calldata** is silently ignored — the checkpoint proceeds
with no additional behavior. This ensures the LeafVoter's message handler never
reverts due to calldata parsing (see never-revert requirement in message-passing
section 8).

**Calldata state persists until changed by a new allocation.** If a reward
contract stores per-staker state from calldata, only a new allocation (with new
calldata) updates it.

### What Stays the Same

- **LeafVoter orchestration:** The LeafVoter on each chain orchestrates
  allocating and resetting, triggering checkpoint and reset on the reward
  contract. On root, the Voter acts as the LeafVoter. See
  [LeafVoter idea draft](../leaf-voter/leaf-voter.md).
- **Gauge association:** Each reward contract is tied to a specific gauge. Fee
  deposits come exclusively from the gauge.
- **Token whitelisting** is managed by the Voter for incentive programs.
- **sTOKEN authorization:** Claiming requires sTOKEN owner, approved operator,
  or the Voter contract.
- **VotingRewardsFactory** continues to create reward contracts.

---

## Version 3 Flow

```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant V as Voter
  participant VE as VotingEscrow
  participant LV as LeafVoter
  participant G as Gauge
  participant FR as Fees Reward
  participant IR as Incentives Reward
  participant P as Pool
  participant PR as Protocol
  participant K as Keeper

  note over U,K: Allocating (fees flush on every state change)
  U->>V: vote(_tokenId, ChainVotes[], calldata per chain)
  V->>VE: isApprovedOrOwner(_spender, _tokenId)?
  VE-->>V: ok
  loop For each chainId in _votes
    Note over V,LV: Cross-chain message to LeafVoter
    loop For each pool on this chain
      LV->>G: claimFees()
      P-->>G: pool fees
      G->>FR: deposit fees
      Note over FR: Fees split among active<br/>stakers by current weight
      LV->>FR: checkpoint(_tokenId, _weight, _decayParams, _data)
      LV->>IR: checkpoint(_tokenId, _weight, _decayParams, _data)
    end
  end

  note over U,K: Incentive Program Creation (anytime)
  PR->>IR: createIncentiveProgram(_token, _amount, _start, _duration)
  Note over IR: Tokens stream at constant rate<br/>over the program duration

  note over U,K: Claiming (anytime, O(1) per reward token)
  par Fee claims (no token list needed)
    U->>V: claimFees(_tokenId, ClaimRewards[])
    loop Each chainId / each fees reward
      LV->>FR: getReward(_tokenId, _recipient)
      FR-->>U: fees
    end
  and Incentive claims
    U->>V: claimIncentives(_tokenId, ClaimRewards[])
    loop Each chainId / each incentives reward
      LV->>IR: getReward(_tokenId, _recipient, _tokens[])
      IR-->>U: incentive rewards
    end
  end

```

**Key changes from v2 flow:**

- **`checkpoint/reset`** replaces `_deposit`/`_withdraw` — records weight with
  decay parameters and calldata, no external calls
- **Fee flush on every allocate/reset** — not just at epoch start via keeper
- **`getReward` takes `_recipient`** — removes `setRecipient` requirement for
  superchain claims
- **Fee claims omit `_tokens[]`** — contract knows its fee tokens
- **`createIncentiveProgram`** replaces `notifyRewardAmount` for incentives —
  streaming, not epoch-bucketed
- **Claims anytime** at O(1) cost per reward token — no epoch iteration, no
  distribute window restriction
- **Cross-chain batching** via `ChainVotes[]` and `ClaimRewards[]` structs

### Cross-Chain Allocation Settlement

```mermaid
sequenceDiagram
  autonumber
  participant V as Voter (Root)
  participant LV as LeafVoter
  participant FR as Fees Reward
  participant IR as Incentives Reward
  participant G as Gauge

  note over V,G: Message arrives: allocation removal + rate update (T, R)
  V->>LV: allocation change + rate update(T, R)

  note over LV: Step 1 - Settle and remove staker
  LV->>FR: reset(tokenId)
  LV->>IR: reset(tokenId)

  note over LV: Step 2 - Fee flush
  LV->>G: claimFees()
  G->>FR: deposit fees
  note over FR: Fees go to remaining stakers only
```

### Continuous Accrual with Decaying Weight

Between interactions, staking weight decays for non-permanent stakes. The reward
tally updates at discrete state-change points:

- **Fees:** Exact distribution — total supply is known precisely at deposit
  time.
- **Incentives:** Small approximation — supply decays between state changes but
  is only snapshotted at each one. With reasonable staker activity, error is
  well under 0.1%.
- **Permanent stakes:** Zero approximation error.
