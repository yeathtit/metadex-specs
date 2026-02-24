# Idea Draft: Governor

---

## Background

### How It Works Today

Standard governance frameworks (OpenZeppelin Governor) are built around ERC-20
token voting. A token holder delegates their balance to an address, that address
proposes and votes with weight equal to the delegated balance at a snapshot
timestamp. Voting is per-address — one address, one vote call per proposal.

This model doesn't fit veNFT-based protocols. Voting power lives in individual
veNFTs (ERC-721), not in fungible balances. A single address can own multiple
veNFTs with different lock amounts and durations, each with its own voting
power. And when users deposit veNFTs into custodial contracts (vaults and other
pooling contracts), the custodian must be able to vote on behalf of its
depositors — potentially splitting its aggregate voting power across For,
Against, and Abstain according to depositor preferences.

### Why Change

> _From this point, the draft uses v3 terminology: veNFTs → sTOKENs, locks →
> stakes. See [Terminology](../overview.md#terminology) for the full mapping._

The protocol needs general-purpose on-chain governance (parameter changes,
treasury operations, upgrades) with:

- **sTOKEN-native voting** — voting power sourced from VotingEscrow per token
  ID, not per address
- **Fractional voting** — custodial contracts must split their pooled voting
  power to reflect depositor preferences
- **Timelock** — proposals must queue through a delay before execution, giving
  participants time to react
- **Veto** — a safety mechanism against hostile governance captures

---

## What Changes

### 1. Per-TokenId Voting

All vote operations accept a token ID. Voting power is resolved from
VotingEscrow at the proposal's snapshot timestamp — the same historical voting
power used for gauge allocations. A voter calls once per sTOKEN they want to
vote with.

Double-vote prevention is per token ID, not per address. An address that owns
three sTOKENs can cast three separate votes on the same proposal, each weighted
by that sTOKEN's voting power at the snapshot.

Ownership is checked at vote time: the caller must be the current owner of the
token ID. If ownership transfers between the snapshot and the vote, the new
owner votes (with the power the sTOKEN had at the snapshot). The previous owner
cannot.

### 2. Fractional Vote Counting

Each vote can be cast in one of two modes:

- **Nominal:** Full weight to a single option — Against, For, or Abstain. This
  is the standard path for individual sTOKEN holders.
- **Fractional:** Weight split across Against, For, and Abstain in arbitrary
  proportions. The voter specifies how much weight to assign to each option.
  Partial votes are allowed — unused weight can be cast later in a subsequent
  call.

Both modes use the same counting system. Nominal voting is just fractional
voting where 100% goes to one option.

This is primarily useful for custodial contracts. When a custodian holds pooled
voting power from many depositors, it collects individual preferences off-chain
or on-chain, aggregates them, and casts a single fractional vote that reflects
the distribution of depositor preferences. The Governor doesn't need to know
about the custodian's internal structure — it just sees a fractional vote from a
token ID.

Custodial contracts can implement a **flexible voting client** pattern: collect
depositor vote preferences, aggregate them, and cast fractional votes on the
Governor. This is out of scope for the Governor itself — the fractional counting
module is the only enabler needed.

### 3. Timelock

Proposals that pass do not execute immediately. They queue through a timelock
controller with a configurable delay. During the delay, participants can exit
positions or organize a response if they disagree with the outcome.

The timelock controller is the actual executor of governance actions. The
Governor proposes and votes; the timelock queues and executes. Governance
parameter changes (quorum, thresholds, voting periods) route through the same
timelock.

### 4. Veto

The foundation is the vetoer. It can veto any proposal in its Pending or Active
state. This is a safety mechanism against hostile governance captures (e.g. 51%
attacks, flash-loan-driven proposals).

The vetoer role supports two-step transfer (set pending vetoer, accept) and
permanent renunciation. Renouncing the vetoer is irreversible — it signals that
the protocol is confident in its governance security.

### 5. Proposal Comments

Token holders with sufficient voting power can post on-chain comments on
proposals in their Pending or Active state. The minimum weight to comment is
configurable (as a fraction of total supply at the snapshot).

The goal is fully on-chain governance — proposals, votes, and discussion all
happen on-chain without requiring off-chain forums or snapshot tools. Comments
are emitted as events, making the full governance discourse readable directly
from chain data.

### 6. Late Quorum Extension

If a proposal reaches quorum late in its voting period, the deadline extends to
ensure a minimum window remains for other participants to react. This prevents
last-minute quorum manipulation — a large voter cannot push a proposal to quorum
just before the deadline, leaving no time for opposition.

### 7. Proposal Lifecycle

| Phase         | Description                                                                                                                                                                        |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Propose**   | Any sTOKEN holder meeting the proposal threshold (% of total voting supply) submits a proposal. Frontrunning protection optionally restricts submission to the proposer's address. |
| **Pending**   | Voting delay period. Vetoer can veto. Proposer can cancel.                                                                                                                         |
| **Active**    | Voting period. Vetoer can veto. Votes are cast per token ID.                                                                                                                       |
| **Succeeded** | Quorum reached and For > Against. Proposal moves to queue.                                                                                                                         |
| **Queued**    | Proposal sits in the timelock for the configured delay.                                                                                                                            |
| **Executed**  | Timelock delay elapsed. Anyone can trigger execution.                                                                                                                              |
| **Defeated**  | Quorum not reached, or Against >= For. Terminal.                                                                                                                                   |
| **Vetoed**    | Vetoer intervened. Terminal.                                                                                                                                                       |
| **Canceled**  | Proposer withdrew during Pending. Terminal.                                                                                                                                        |

### 8. Quorum

Quorum is a percentage of total voting supply at the proposal's snapshot
timestamp. Only For and Abstain votes count toward quorum — Against votes do
not. The quorum percentage is governance-updatable (through the timelock) and
checkpointed so historical proposals use the quorum that was in effect when they
were created.

### 9. Voter Whitelist

A global whitelist restricts who can vote. Enabled by default. When enabled,
only whitelisted addresses can cast votes. The owner manages the whitelist
(add/remove addresses). When disabled, any address with voting power can vote
(permissionless, standard behavior).

Quorum remains against total voting supply regardless of whitelist state.

### 10. Proposer Whitelist

A separate global whitelist restricts who can create proposals, keyed by
address. Enabled by default. When enabled, only whitelisted addresses can
propose. The owner manages the whitelist. When disabled, any address with a
sTOKEN meeting the proposal threshold can propose.

### 11. Proposal Discovery

Proposal IDs are hash-based
(`keccak256(targets, values, calldatas, descriptionHash)`), not sequential. The
Governor maintains an on-chain array of all proposal IDs, appended on
`propose()`. A view function supports paginated retrieval by offset and limit.

### What Stays the Same

- Voting power sourced from VotingEscrow — no new token or voting power
  mechanism
- EIP-712 signature voting (vote by sig) for gasless/delegated submission
- Proposal ID computed from targets, values, calldatas, and description hash
- Standard proposal format: arrays of targets, values, and calldatas for
  arbitrary multi-call execution

---

## How the Changes Interact

```mermaid
graph TD
    U[sTOKEN Holder] -->|propose / vote| G[Governor]
    R[Custodial Contract] -->|fractional vote| G
    G -->|queue| TL[Timelock Controller]
    TL -->|execute after delay| T[Target Contracts]
    V[Vetoer] -->|veto| G
    G -->|read voting power| VE[VotingEscrow]
```

### Proposal Flow

```mermaid
sequenceDiagram
    participant P as Proposer
    participant G as Governor
    participant VE as VotingEscrow
    participant TL as Timelock
    participant T as Target

    P->>G: propose(tokenId, targets, values, calldatas, description)
    G->>VE: check proposer voting power >= threshold
    Note over G: Pending (voting delay)
    Note over G: Active (voting period)
    P->>G: castVote(proposalId, tokenId, support)
    G->>VE: getPastVotes(account, tokenId, snapshot)
    Note over G: Succeeded (quorum + majority)
    P->>G: queue(targets, values, calldatas, descriptionHash)
    G->>TL: schedule operations with delay
    Note over TL: Queued (timelock delay)
    P->>G: execute(targets, values, calldatas, descriptionHash)
    G->>TL: execute operations
    TL->>T: call targets
```

### Custodial Contract Fractional Voting Flow

```mermaid
sequenceDiagram
    participant D1 as Depositor A
    participant D2 as Depositor B
    participant R as Custodial Contract
    participant G as Governor

    Note over D1,D2: Depositors express preferences
    D1->>R: votePreference(proposalId, For)
    D2->>R: votePreference(proposalId, Against)
    R->>R: aggregate: 60% For, 40% Against
    R->>G: castVoteWithReasonAndParams(proposalId, tokenId, 255, params)
    Note over G: Fractional vote recorded proportionally
```

---

## Parameters

| Parameter             | Value                                                      |
| --------------------- | ---------------------------------------------------------- |
| Voting delay          | 2 days                                                     |
| Voting period         | 5 days                                                     |
| Quorum                | 25% of total voting supply                                 |
| Proposal threshold    | 1% of total voting supply (owner-adjustable, capped at 5%) |
| Late quorum extension | 2 days                                                     |
| Timelock delay        | 2 days                                                     |