# Idea Draft: Splitter

---

## Background

### Why This Exists

In v2, the Minter sends the team rate allocation to a single hardcoded address.
This is rigid — there's no way to direct a share toward ecosystem alignment,
grants, or partnerships without modifying the Minter.

The **Splitter** is a new contract that sits at the team rate recipient address.
The Minter's team rate mechanism is unchanged (same percentage, same guard
rails). The Splitter simply takes what arrives and splits it according to
configurable rules.

---

## What Changes

### 1. Configurable Emission Splits

The Splitter receives TOKEN from the Minter on every mint and distributes it to
one or more recipients according to configured shares. Shares must sum to 100% —
there is no unallocated remainder. All recipients and shares are updated
atomically (the full list is replaced in one operation). The recipient list is
hardcoded to a maximum of 50 entries.

Examples of split targets:

- Team vesting or multisig
- Ecosystem grants program
- Partnership alignment
- Protocol-owned liquidity

### 2. Lazy Accrual with Pull-Based Claims

The Splitter does not distribute immediately on receipt. Instead, emissions
accrue per-recipient using a Synthetix-style accumulator (similar to gauges on
the Voter). Recipients claim their accrued share by calling the Splitter
directly — pull model, no push distribution. This keeps LP redemption calls
cheap (the Minter sends to the Splitter, but no fan-out occurs at mint time).

Recipients can be EOAs or contracts (e.g., vesting, streaming, multisig). Since
the model is pull-based, there are no safe-transfer concerns — recipients claim
when ready.

### 3. Minter Sends to Splitter on Every Mint

The Minter's team rate mechanism is unchanged — on every mint, the team rate
allocation is sent to the Splitter (as the configured recipient address).

### What Stays the Same

- **Team continues to receive emissions** — the team is one of the Splitter's
  recipients. The mechanism changes, not the outcome.
- **Minter unchanged** — the Minter's team rate logic is identical to v2. It
  just sends to the Splitter address instead of the team address.

---

## How the Changes Interact

```mermaid
graph LR
    MI[Minter] -- "Splitter share" --> SP[Splitter]
    SP -- "team %" --> T[Team]
    SP -- "grants %" --> G[Grants]
    SP -- "other %" --> O[Other]
```

### Mint and Split Flow

```mermaid
sequenceDiagram
    autonumber
    participant V as Voter
    participant MI as Minter
    participant SP as Splitter
    participant R as Recipient

    V->>MI: mint(amount)
    MI-->>V: TOKEN (redeemed amount)
    V->>R: TOKEN
    MI-->>SP: TOKEN (splitter portion)
    note over SP: TOKEN accrues per-recipient via accumulator
    note over SP: Recipients claim individually (pull model)
```
