# Idea Draft: Quoter

---

## Background

The existing MixedRouteQuoterV2 already handles swap quoting for both V2 and CL
pools, including mixed-family paths (V2 hop → CL hop in one quote). It supports
exact-input and exact-output for CL, and exact-input for V2.

V2 **liquidity** quoting (`quoteAddLiquidity`, `quoteRemoveLiquidity`) currently
lives on the V2 Router, which the new Router replaces. The new Router is
execution-only — no view functions.

CL liquidity quoting is pure math (`LiquidityAmounts` library) — done off-chain,
no on-chain quoter needed.

---

## What Changes

### 1. Add V2 Liquidity Quoting to MixedRouteQuoterV2

Extend MixedRouteQuoterV2 with V2 liquidity quoting functions. These are the
only view functions lost when the V2 Router is retired:

- `quoteAddLiquidity(address pool, uint256 amountADesired, uint256 amountBDesired)`
  → `(uint256 amountA, uint256 amountB, uint256 liquidity)` — given desired
  amounts, returns the actual amounts the pool will accept and the LP tokens
  minted. The caller passes the pool address directly; the quoter validates it
  via `isPool()` on the known factories.
- `quoteRemoveLiquidity(address pool, uint256 liquidity)` →
  `(uint256 amountA, uint256 amountB)` — given LP tokens, returns the underlying
  amounts.

### What Stays the Same

All existing quoting functions are unchanged:

- **CL swap quoting:** `quoteExactInputSingle` / `quoteExactInput`,
  `quoteExactOutputSingle` / `quoteExactOutput`
- **V2 swap quoting:** `quoteExactInputSingleV2` (single-hop), mixed V2+CL paths
  via `quoteExactInput`
- **CL liquidity quoting:** Off-chain via `LiquidityAmounts` library

---

## How the Changes Interact

```mermaid
graph TD
    FE[Frontend / Integrator] -->|quote| Q[MixedRouteQuoterV2]
    FE -->|execute| R[Router]
    Q -->|read| V2P[V2 Pools]
    Q -->|simulate| CLP[CL Pools]
    R -->|swap / LP / stake| V2P
    R -->|swap| CLP
```

The quoter is read-only — it queries pool state but never modifies it. The
router is execution-only. Clean separation.
