# Idea Draft: Token Registry

---

## Background

### How It Works Today

There is no per-chain token registry. Token data is derived off-chain by
crawling pool factories. Sugar contracts enumerate pools and extract token
metadata for frontends. There is no on-chain aggregation of token metadata,
classification, or eligibility state.

Token listing for gauge activation and incentive programs exists on the
LeafVoter. There is no centralized, queryable record of token classification
across pools.

### Why Change

- **Agentic and frontend needs** — token metadata, listing status, and
  classification queryable on-chain without external APIs or subgraphs
- **Gauge activation gating** — a single registry to check token eligibility
  before activating gauges, decoupled from creation-time module validation
- **Token classification** — a structured, governance-curated tier system
  enables other modules (dynamic fees, emission strategies, gauge creation
  gates) to behave differently based on token type without hardcoding addresses

---

## What Changes

### Token NFT (ERC721)

The Token Registry is linked to an ERC721 factory. Each registered token can get
an NFT ID from this factory mapped to its address. NFT ID ownership is managed
by the NFT factory — the token registry does not control it.

The NFT holder can update the metadata fields on their token's registry NFT —
description, links, logo URI, and other fields useful for frontends and agents.

Governance can seize any NFT — forcibly transferring ownership to a designated
address — directly on the NFT factory. This ensures the registry remains
trustworthy if a holder sets misleading metadata or acts against protocol
integrity.

Governance can suspend the NFT factory to block new mints — for example, in
preparation for a migration to a new factory. Suspension does not affect
existing NFTs or metadata reads.

Governance can also migrate to a new NFT Factory by mapping its new address.
When a migration takes place, two invariants are preserved:

- **ID sequence continuity.** The new factory continues the ID sequence from the
  old factory's last minted ID — it does not restart from zero. Existing NFT IDs
  remain unique and no ID is ever reused across factories.
- **Old ID proxying.** NFT IDs minted before the migration boundary remain
  accessible. Reads for those IDs are proxied to the previous factory. Callers
  use the registry as the single access point for all token NFTs regardless of
  which factory originally minted them.

The registry provides a standard, agent-readable interface for token
information. Any on-chain caller — including AI agents and automated systems —
can enumerate tokens via ERC721 and read structured data without crawling pool
factories.

Minting an NFT registers a token's metadata identity — it does not list the
token or grant any eligibility for gauge activation or incentive programs.
Listing is a separate, independent governance action.

### NFT Minting Fee and Escrow

Every NFT mint requires specifying the token address it maps to — there is no
unmapped NFT. Minting requires paying a fee set by governance on the token
registry.

Governance maintains an exemption list of addresses that bypass the fee and
escrow entirely, receiving a direct mapping on mint. This is intended for
trusted on-chain actors such as gauge creation modules and token launchers.

All other minters pay an escrow fee and enter an escrow queue. Their NFT ID and
token address mapping are held pending review. The escrow fee is intentionally
high (e.g., 1 ETH) to deter spam registrations. Three outcomes are possible:

- **Approval** — the mapping is confirmed and the escrow fee is refunded to the
  original minter.
- **Rejection** — the mapping is erased and the escrow fee is not refunded.
- **Cancellation** — the original minter can cancel their own pending submission
  at any time before a governance decision. The mapping is erased and the escrow
  fee is refunded in full. This covers mistakes, outdated mappings, or a change
  of intent before review completes.

Governance can designate a delegated wallet to process escrow approvals and
rejections. This distributes the operational load of reviewing submissions
without requiring full governance votes for each decision.

Governance can claim any tokens accumulated in the token registry — both from
rejection fees and any other tokens amounts — to a designated recipient.

### Canonical Chain Reference

Many tokens are native to a specific chain and bridged to others. Their
authoritative metadata — description, logo, links — belongs on their home
chain's token registry, not on each leaf chain independently.

For any token, governance can record a canonical chain reference: the chain ID
where that token's authoritative NFT lives, together with the NFT ID on that
chain. Setting this reference is exclusively a governance action — NFT holders
cannot set it, as misdirection to an unrelated chain's registry would undermine
metadata integrity. When a canonical chain reference is set:

- The local NFT entry is not the authority — consumers must read the token's
  metadata from the referenced chain's token registry.
- The applicable NFT factory is the one registered on the target chain's token
  registry, not the local factory. The local factory is superseded.
- Listing status and tier remain local — they are per-chain governance decisions
  and are not sourced from the canonical chain.

A token with no canonical chain reference is treated as native to the current
chain, and its local NFT entry is authoritative.

### Token Listing

Listing is exclusively for gauge activation and incentive eligibility gating. A
listed token can have its gauge activated and can receive incentive programs.
Listing is a governance action independent of NFT minting — a token can be
listed without ever having an NFT minted, and minting an NFT does not list the
token.

Listing is also distinct from tier assignment — a token can be listed without a
tier, and a tier can be assigned independently of listing. De-listing a token
does not deactivate existing gauges; the list is only checked at activation
time.

### Token Tiers

Governance assigns each token a numeric tier — a classification that groups
tokens into categories. Tiers are protocol-defined labels, not arbitrary
numbers; the full tier set is published and maintained by governance and is
applicable to all chains.

Example tiers:

| Tier | Category              |
| ---- | --------------------- |
| 10   | Stablecoins           |
| 11   | Yield-bearing stables |
| 20   | Bluechip assets       |
| 21   | Liquid staking tokens |

A tier of zero (the default) means unclassified. Tier assignment is exclusively
a governance action — NFT holders cannot set or propose tiers. Governance can
assign, update, or remove a tier at any time, independently of listing status.
Tier reads are available on-chain, allowing any module to branch on token type
without hardcoding addresses.

Use cases:

- **Dynamic fees** — apply different base fee curves per tier
- **Gauge creation modules** — require one pool token to be in a specific tier
- **Frontend and agents** — display tokens grouped by classification

### View Functions

The registry exposes on-chain queryable state for:

- Listed / unlisted status per token
- Tier per token
- Token NFT metadata (description, logo, links) — for local chain tokens
- Canonical chain reference per token (chain ID + NFT ID), if set
- Enumeration of all registered tokens
- Escrow queue — pending mappings with their minter address and token address,
  readable by any caller for optimistic listing. Pending mappings are unverified
  — consumers act on them at their own discretion and must not treat them as
  confirmed registry entries.
- Exemption list — addresses that bypass fee and escrow

The canonical chain reference is readable on-chain. Resolving the metadata it
points to requires reading from the target chain — either via a cross-chain view
or off-chain. Listing and tier are always local and require no cross-chain
resolution.

### What Stays the Same

- Pool swap mechanics and gauge reward logic are unchanged.
- The LeafVoter calls the registry to check listing at `activateGauge`; that
  interface is unchanged.
- Token listing and tier assignment are independent governance actions —
  existing listed tokens are not affected by adding tiers.

---

## How the Changes Interact

```mermaid
graph TD
    GOV[Governance] -- "list tokens, assign tiers,\nset canonical chain ref,\nset fee + exemption list,\ndesignate delegated wallet" --> TR[Token Registry]
    GOV -- "seize NFT" --> NFTF[NFT Factory]
    DW[Delegated Wallet] -- "approve / reject escrow" --> TR
    MINTER[NFT Minter] -- "mint + pay escrow fee" --> TR
    TR -- "direct mapping\n(exempt)" --> NFTF
    TR -- "escrow queue\n(non-exempt)" --> ESC[Escrow]
    ESC -- "approved → confirm mapping,\nrefund fee" --> NFTF
    ESC -- "rejected → erase mapping,\nkeep fee" --> ESC
    LV[LeafVoter] -- "check listing on activateGauge" --> TR
    GCM[GaugeCreationModule] -- "check tier on validation" --> TR
    DYNFEE[Dynamic Fee Module] -- "read tier" --> TR
    TR -- "tier + listing\n(always local)" --> AGENT[On-chain readers\nfrontends, agents]
    TR -- "canonical chain ref\n(chain ID + NFT ID)" --> AGENT
    AGENT -- "resolve metadata\nfrom canonical chain" --> REMOTE[Remote chain\nToken Registry]
```

### NFT Mint and Escrow Flow

```mermaid
flowchart TD
    MINT[Mint NFT for token address] --> EXEMPT{Minter on\nexemption list?}
    EXEMPT -- yes --> DIRECT[Direct mapping confirmed]
    EXEMPT -- no --> FEE[Pay escrow fee]
    FEE --> QUEUE[Enter escrow queue]
    QUEUE --> CANCEL{Minter cancels\nbefore decision?}
    CANCEL -- yes --> REFUND_C[Erase mapping\nRefund fee to minter]
    CANCEL -- no --> DECISION{Governance or\ndelegated wallet decision}
    DECISION -- approve --> REFUND[Confirm mapping\nRefund fee to minter]
    DECISION -- reject --> ERASE[Erase mapping\nFee not refunded]
```

### NFT Metadata Read Flow

```mermaid
flowchart TD
    READ[Read token metadata] --> CANON{Canonical chain\nreference set?}
    CANON -- no --> LOCAL[Read local NFT\nfrom local factory]
    CANON -- yes --> REF[Read chain ID + NFT ID\nfrom canonical chain reference]
    REF --> REMOTE[Read NFT metadata from\ntarget chain token registry\nusing target chain NFT factory]
    LOCAL --> DONE[Metadata resolved]
    REMOTE --> DONE
```

### Tier Assignment Flow

```mermaid
flowchart TD
    GOV[Governance] --> ASSIGN[Assign tier to token]
    ASSIGN --> STORE[Token tier recorded in registry]
    STORE --> READ{Who reads?}
    READ --> GCM[GaugeCreationModule\nvalidation gate]
    READ --> FEE[Dynamic Fee Module\nfee curve selection]
    READ --> FRONT[Frontend / Agent\ntoken grouping]
```
