# Idea Draft: Slipstream (CL Pool)

---

## Background

### How It Works Today

Slipstream pools are concentrated liquidity AMMs with tick-based pricing. The
swap loop iterates through tick ranges, computing amounts and fees per step.
Fees are queried once at swap entry via the factory's fee module and applied
uniformly across all steps.

The pool maintains a dual liquidity model — staked (gauge) and unstaked — with
fee splitting between them. A per-tick reward growth accumulator tracks gauge
emissions, and in-range staked liquidity is updated on each tick crossing.

The oracle is a 65,535-slot circular buffer of tick cumulatives, used by the
dynamic fee module to compute TWAVG volatility surcharges.

### What Stays the Same

- **Tick cumulative oracle** — already a 65,535-slot circular buffer; no changes
  needed
- **Tick math and swap loop structure** — step computation, tick crossing,
  liquidity tracking unchanged
- **Staked/unstaked fee splitting** — dual liquidity model and fee distribution
  unchanged
- **Gauge integration** — per-tick reward growth accumulator and in-range staked
  liquidity tracking unchanged
- **Position management** — NonfungiblePositionManager and position lifecycle
  unchanged
- **Flash loans** — callback pattern unchanged
- **Pool creation** — CLFactory deterministic cloning unchanged
