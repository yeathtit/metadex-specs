# Idea Draft: Pool Factory

---

## Background

### How It Works Today

There is one factory per pool type — a V2 factory and a CL factory. Each creates
pools on demand and records whether a pool exists for a given token pair and fee
tier, but neither maintains a queryable index of all created pools or all tokens
seen across pools. Discovering pools or tokens requires crawling events
off-chain or relying on Sugar contracts — neither is available to on-chain
callers.

In v3, the single V2 factory splits into a VolatilePoolFactory and a
StablePoolFactory — see [v2-pool.md](../v2-pool/v2-pool.md). The `stable`
boolean parameter is removed; each factory creates only its pool type.

### Why Change

On-chain consumers — token registry population, gauge creation modules, agents,
and frontends — need to enumerate pools and tokens without external
infrastructure. Each factory is the canonical source of truth for the pool type
it manages; it is the right place to maintain these indexes.

---

## What Changes

Each factory type (Volatile, Stable, CL) independently implements the same
indexing behavior. The indexes are scoped per factory — a VolatilePoolFactory
index covers only volatile V2 pools, a StablePoolFactory index covers only
stable V2 pools, and a CL factory index covers only CL pools.

### 1. Token Index

On every pool creation, the factory records both token addresses in a
deduplicated token index. A token appears in the index once regardless of how
many pools it participates in. The index is pageable on-chain, giving any caller
the full list of tokens that have ever appeared in a pool of that type.

### 2. Pool-by-Token Index

The factory maintains a per-token list of all pools the token appears in, in
creation order. Given a token address, any caller can paginate through every
pool of that type that includes that token. Updated atomically with pool
creation — no off-chain processing required.

### 3. All-Pools Pagination

Each factory exposes a pageable list of all pools it has created, in creation
order. Each entry includes the pool address and its creation timestamp. Callers
iterate the full set on-chain using an offset and limit.

### 4. Single Default Fee Per Factory

Each V2 factory stores one default fee. With the stable/volatile split, the
factory no longer branches on pool type — the default applies uniformly to all
pools it creates. The fee module reads this default when no per-pool override is
set.

### What Stays the Same

- The V2 factories (Volatile, Stable) and CL factory remain separate contracts —
  this adds indexing behavior and module references to each, it does not merge
  them.
- Pool creation mechanics, fee tiers, and pool configuration are unchanged.
- The existing pool existence check is unchanged.
- Pool swap logic, liquidity management, and oracle behavior are unchanged.

---

## How the Changes Interact

Each factory populates its indexes atomically at pool creation. The Token
Registry reads either factory's token index to discover tokens for NFT minting.

```mermaid
graph TD
    CALLER[Anyone] -- "createPool" --> VF[VolatilePoolFactory]
    CALLER -- "createPool" --> SF[StablePoolFactory]
    CALLER -- "createPool" --> CLF[CL Factory]

    VF -- "deploy + index" --> VIDX[Volatile Indexes\nall pools · tokens · pools-by-token]
    SF -- "deploy + index" --> SIDX[Stable Indexes\nall pools · tokens · pools-by-token]
    CLF -- "deploy + index" --> CLIDX[CL Indexes\nall pools · tokens · pools-by-token]

    TR[Token Registry] -- "paginate tokens" --> VIDX
    TR -- "paginate tokens" --> SIDX
    TR -- "paginate tokens" --> CLIDX
    AGENT[On-chain readers\nfrontends, agents] -- "pools by token" --> VIDX
    AGENT -- "pools by token" --> SIDX
    AGENT -- "pools by token" --> CLIDX
```

### Pool Creation and Index Update Flow

This flow applies identically to all factories (Volatile, Stable, CL).

```mermaid
flowchart TD
    C[Caller] --> CP[createPool]
    CP --> EXISTS{Pool already\nexists?}
    EXISTS -- yes --> REVERT[Revert]
    EXISTS -- no --> DEPLOY[Deploy pool contract]
    DEPLOY --> RIDX[Append pool + creation timestamp\nto all-pools list]
    DEPLOY --> T0NEW{token0 new\nto this factory?}
    T0NEW -- yes --> ADDT0[Add token0 to token index]
    T0NEW -- no --> PT0[Append pool to token0 pool list]
    ADDT0 --> PT0
    DEPLOY --> T1NEW{token1 new\nto this factory?}
    T1NEW -- yes --> ADDT1[Add token1 to token index]
    T1NEW -- no --> PT1[Append pool to token1 pool list]
    ADDT1 --> PT1
    PT0 --> DONE[Done]
    PT1 --> DONE
    RIDX --> DONE
```
