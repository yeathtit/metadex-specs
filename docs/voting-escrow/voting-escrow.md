# Idea Draft: VotingEscrow (v3)

---

## Background

### How It Works Today

VotingEscrow is where users lock AERO to create veNFTs — ERC-721 tokens
representing locked positions. Voting power decays linearly from the locked
amount to zero over the lock duration (up to 4 years). Permanent locks maintain
constant power with no decay.

The contract handles veNFT lifecycle: creating locks, depositing more tokens,
extending duration, merging two veNFTs, splitting a veNFT, converting to/from
permanent locks, and withdrawing expired locks.

VotingEscrow also supports **managed NFTs (mveNFTs)** — a pooling mechanism
where users deposit their veNFTs into a managed position controlled by a relay
operator. This requires an escrow type system (normal, locked, managed),
per-managed-NFT reward contracts, and several dedicated functions. The managed
NFT subsystem accounts for a significant share of the contract's complexity.

Voting power serves two purposes: directing emissions via gauge votes (through
the Voter) and DAO governance proposals (through the Governor). Delegation is
supported for governance only — a permanent-lock veNFT can delegate its
governance power to another permanent-lock veNFT.

Access control uses a single `team` address for all admin functions (art proxy,
split permissions, allowed manager). A `voted` mapping tracks whether a veNFT
has voted, set by the Voter.

### Why Change

> _From this point, the draft uses v3 terminology: veNFTs → sTOKENs, locks →
> stakes, voting power → staking weight, votes → allocations. See
> [Terminology](../overview.md#terminology) for the full mapping._

- **Managed NFT removal.** The managed NFT system (relays) will be rebuilt as an
  external composition layer using the new withdraw-to-NFT and deposit-into-NFT
  operations — removing a large chunk of complexity from VotingEscrow.
- **Flexible sTOKEN operations.** Split and merge are too rigid. The split
  replacement needs permissioning, fee support, and the option to transfer into
  an existing sTOKEN. The merge replacement should preserve the source token ID
  at zero balance so the owner can still claim pending rewards.
- **Token supply control.** New burn operations allow sTOKEN-denominated burns,
  enabling buyback-and-burn programs and sTOKEN-denominated fees in peripheral
  contracts.
- **Access control modernization.** The monolithic `team` address is replaced
  with granular roles.
- **Dead code removal.** ERC2771 forwarder, interface registry, distributor
  integration, and factory registry reference are all unused or retired.

---

## What Changes

### Managed NFT Removal

All managed NFT functionality is removed — the escrow type system, all
managed-NFT-specific functions (create, deposit, withdraw, deactivate), and the
associated reward contract plumbing. Every sTOKEN is now a simple stake with no
type distinctions.

Protocol-level sTOKEN pooling (relays) will be built externally using the new
withdraw-to-NFT and deposit-into-NFT operations described below.

### Withdraw-to-NFT (Replaces Split)

A permissioned operation that withdraws a specified amount of staking weight
from one sTOKEN into another. Requires both a dedicated role (only authorized
contracts can call it) and approval from the source sTOKEN owner. The dual gate
ensures that even a buggy or compromised role-holder cannot withdraw from
arbitrary sTOKENs — only ones whose owners have opted in.

Two modes:

- **Mint new sTOKEN:** a new sTOKEN is created for a specified recipient,
  inheriting the source stake's duration and permanent status.
- **Transfer to existing sTOKEN:** the withdrawn amount is added to an existing
  sTOKEN. The resulting stake uses the longer of the two durations; if either
  stake is permanent, the destination becomes permanent.

A separate **withdraw fee manager** contract computes an optional fee (in sTOKEN
balance units) on each withdrawal. The fee is deducted from the source before
the remaining amount reaches the destination — i.e. the destination receives
`amount - fee`. The fee manager is an external, replaceable contract — keeping
fee logic out of VotingEscrow.

If the source sTOKEN has active allocations, VotingEscrow automatically resets
them before the withdrawal proceeds.

### Deposit-into-NFT (Replaces Merge)

Transfers all staking weight from one sTOKEN into another. The source sTOKEN's
balance becomes zero, but ownership of the token ID is preserved (the NFT is not
burned). This ensures the owner can still claim any pending rewards associated
with the source token ID.

Staking duration is set to the maximum of the two sTOKENs; if either stake is
permanent, the destination becomes permanent. Active allocations on the source
are automatically reset. Unlike v2 merge, permanent source sTOKENs are allowed.

### Burn Operations

Two new operations for reducing sTOKEN-staked TOKEN supply:

- **Full burn** — wipes the entire staked balance. The underlying TOKEN is
  burned. The token ID remains owned at zero balance.
- **Partial burn** — reduces the staked balance by a specified amount. The
  underlying TOKEN is burned.

Both automatically reset active allocations if present. Both are owner-only.

Use cases: staked-TOKEN buyback-and-burn programs, sTOKEN-denominated fees in
peripheral contracts (e.g. relay deposit tax).

### Role-Based Access Control

The monolithic `team` address is replaced with granular roles — separate
permissions for art proxy administration, withdraw fee manager administration,
and the withdraw-to-NFT operation. Roles are granted and revoked via a standard
access control system.

### Minimum Stake Amount

Stake creation and deposit-into-NFT both enforce a minimum amount (e.g. 1 TOKEN)
to prevent dust-stake griefing — sending tiny sTOKENs to pollute a user's NFT
list in the UI. Enforcing on deposit-into-NFT ensures the minimum is respected
even when it's increased after the source sTOKEN was created. The Voter also
enforces a minimum allocation weight to prevent griefing there (especially
important if transactions are subsidized).

### Staking Duration in Weeks

Stake creation and extension accept an integer number of weeks instead of a
duration in seconds. Stakes are already rounded to week boundaries internally —
this makes the interface match the underlying granularity.

Stake creation also accepts a **permanent stake opt-in** flag. When set, the
duration input is ignored and the stake is created directly in permanent stake
mode — constant staking weight with no decay. This is equivalent to creating a
time-staked sTOKEN and immediately calling `lock permanent`, but in a single
step. Useful for frontends, relays, and contracts that always want non-decaying
staking weight from the moment of creation.

### Timestamp Standardization

All timestamps are standardized to `uint48`. This matches the ERC6372 governance
clock (VotingEscrow's `clock()` already returns `uint48`), aligns with
OpenZeppelin's governance conventions, and has no practical overflow risk (~8.9
million years). The v2 `uint256` timestamps are wasteful; `uint32` (used in
Slipstream) overflows in 2106 which is too close for a long-lived protocol.

### Allocation State via the Voter

The internal `voted` mapping and the function the Voter calls to set it are
removed. All allocation-state checks query the Voter directly, which is the
authoritative source of truth for whether a sTOKEN has active allocations.

### Ownership-Preserving Burns

Internal burns no longer destroy the NFT. The token's balance is zeroed but
ownership is preserved. This applies to deposit-into-NFT, burn operations, and
expired-stake withdrawal. Zero-balance sTOKENs remain fully functional — the
owner can claim pending rewards, re-deposit tokens, or use the token ID as a
destination for deposit-into-NFT or withdraw-to-NFT.

### Removed Dependencies

- **ERC2771 forwarder** — removed, constructor simplified.
- **Factory registry** — no longer needed without managed NFT reward contract
  creation.
- **Distributor** — the redistributor contract is retired.
- **Voter setter** — Voter is set in constructor (deployed deterministically).
  No runtime setter.
- **Interface registry** — removed.

### What Stays the Same

- **Staking weight model.** Linear decay for time-staked sTOKENs, constant
  weight for permanent stakes. The same checkpoint system powers v3's decaying
  allocation weights in the Voter and reward contracts.
- **Checkpoint mechanism.** Global points, user points, slope changes at week
  boundaries — unchanged. This is the data the Voter reads for cross-chain decay
  propagation.
- **Delegation.** Permanent stakes can delegate governance voting power to other
  permanent stakes. Delegation checkpoints for DAO voting are unchanged.
- **ERC-721 behavior.** Transfer, approve, ownership, metadata — all unchanged.
- **Core staking functions** — create lock, deposit for, increase amount,
  increase unlock time, withdraw, lock permanent, unlock permanent. Same
  behavior, just simplified by removing escrow-type branching.
- **Flash-loan protection** — the ownership-change guard that zeroes voting
  power in the same block as a transfer is preserved. Still relevant for
  governance voting defense-in-depth; cheap (one SSTORE per transfer).

---

## How the Changes Interact

### VotingEscrow in the v3 System

```mermaid
graph TD
    U[User] -- "stake TOKEN" --> VE[VotingEscrow]
    VE -- "staking weight + decay" --> V[Voter]
    V -- "decaying allocation weights" --> LV[LeafVoters]
    V -- "checkpoint / reset" --> R[Reward Contracts]

    P[Peripheral Contracts] -- "withdraw-to-NFT\ndeposit-into-NFT" --> VE

    WFM[Withdraw Fee Manager] -. "compute fee" .-> VE
    VE -- "burn" --> TKN[TOKEN]
```

VotingEscrow is the **source of truth for sTOKEN staking weight and decay**. The
Voter reads decay schedules from VotingEscrow to compute decaying allocation
weights for cross-chain emission allocation. Reward contracts receive decay
parameters via checkpoint calls from the Voter — they do not query VotingEscrow
directly.

Peripheral contracts (relay operators, marketplace contracts) use
withdraw-to-NFT and deposit-into-NFT to compose sTOKEN positions. The withdraw
fee manager is a separate, replaceable contract that the team can update without
modifying VotingEscrow.

### Withdraw-to-NFT Flow

```mermaid
sequenceDiagram
    autonumber
    participant I as Authorized Initiator
    participant VE as VotingEscrow
    participant WFM as Withdraw Fee Manager
    participant V as Voter

    I->>VE: withdraw-to-NFT(from, to, recipient, amount)
    note over VE: Verify caller is authorized
    alt source has active allocations
        VE->>V: reset allocations on source
    end
    VE->>WFM: compute fee
    WFM-->>VE: fee amount
    note over VE: Burn fee from source
    alt minting new sTOKEN
        note over VE: Mint new sTOKEN to recipient
    else transferring to existing sTOKEN
        note over VE: Add amount to destination
    end
```

### Deposit-into-NFT Flow

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant VE as VotingEscrow
    participant V as Voter

    U->>VE: deposit-into-NFT(from, to)
    note over VE: Verify approved/owner of both
    alt source has active allocations
        VE->>V: reset allocations on source
    end
    note over VE: Zero source balance (preserve token ID)
    note over VE: Add source amount to destination
    note over VE: Lock duration = max(from, to)
```
