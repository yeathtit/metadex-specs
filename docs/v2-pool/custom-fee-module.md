# Idea Draft: V2 Custom Fee Module

---

## Background

### How It Works Today

Each V2 pool queries its factory for the swap fee rate. The factory delegates to
a fee module that supports per-pool custom fee overrides. The module's fee
resolution:

1. If a custom fee is set for the pool, return it
2. Otherwise, check whether the pool is stable or volatile and return the
   corresponding factory default

The fee manager (a governance role) sets per-pool overrides. A special sentinel
value represents an explicit 0% fee, since the default value of zero means "no
override set." Fees are capped at 3%.

### Why Change

**Pool split removes type detection.** With the split into VolatilePool and
StablePool (each with its own factory and fee module), the module no longer
needs to ask the pool which curve it uses. Each module instance serves exactly
one pool type — the default fee is a single value, not a stable/volatile branch.

### What Stays the Same

- **Per-pool custom fee overrides** — the fee manager sets per-pool fees, capped
  at 3%
- **Explicit zero-fee support** — sentinel value for 0% fee (distinct from "no
  override")
- **Single query interface** — pools call the module with their address, receive
  a fee rate in bps
- **Fee manager access control** — all configuration gated by the fee manager
  role
- **Bulk operations** — fee manager can update multiple pool fees in a single
  call

---

## How the Changes Interact

The fee module sits between the pool and the factory. The pool queries the
module on every swap; the module resolves the fee from custom overrides or the
factory default, then applies any applicable discount.

```mermaid
graph TD
    VP[VolatilePool] -->|getFee| VFM[Volatile Fee Module]
    SP[StablePool] -->|getFee| SFM[Stable Fee Module]
    VFM -->|default fee| VF[VolatilePoolFactory]
    SFM -->|default fee| SF[StablePoolFactory]
    FM[Fee Manager] -->|set custom fees| VFM
    FM -->|set custom fees| SFM
```

### Fee Resolution Flow

```mermaid
flowchart TD
    Q[Pool queries fee] --> C{Custom fee\nset for pool?}
    C -- yes --> CF[Use custom fee]
    C -- no --> DF[Use factory default]
    CF --> ZERO{Sentinel\nzero-fee value?}
    DF --> RET[Return fee]
    ZERO -- yes --> RET0[Return 0%]
    ZERO -- no --> RET
```
