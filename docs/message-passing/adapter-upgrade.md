# Adapter Upgrade Procedure

---

## Background

Each chain has one adapter pair (root adapter + leaf adapter) that handles all
cross-chain messaging. When the transport layer changes (e.g. Hyperlane → native
interop), the adapter pair must be swapped without losing in-flight messages.

Messages flow both directions:

- **Root → Leaf:** Allocation updates, gauge cap updates, claim rewards
- **Leaf → Root:** REDEEM messages

The challenge is that swapping one side first can leave messages in-flight on
the old adapter from the other side. The procedure must drain both directions
before swapping.

---

## Procedure

### 1. Pause Chain on Root

Call `pauseChain(chainId)` on the Voter. This blocks all allocation changes for
the chain, cross-chain reward claims, and all message dispatch to the paused
chain. Operations that trigger settle-all (minter rate updates,
`totalVoteWeight` changes) are also blocked while any chain is paused. No new
root→leaf messages enter the pipeline.

### 2. Pause Chain on Leaf

Block xTOKEN redemptions and any other outbound messages on the LeafVoter. No
new leaf→root messages enter the pipeline.

### 3. Drain In-Flight Messages

Wait for all in-flight messages (dispatched before pause) to deliver on both
sides. Verify via the Hyperlane mailbox that no unprocessed messages remain for
either direction.

### 4. Swap Adapters

Update the registered adapter on both the Voter (root) and LeafVoter (leaf).
Both sides now point to the new adapter pair.

### 5. Unpause Both Sides

Unpause on root and leaf. The next operation that triggers dispatch converges
the leaf to the current state.

---

## Considerations

- **Root must be paused first.** If leaf is paused first, root can still
  dispatch messages that target the old leaf adapter after the swap.
- **Blocked operations during pause.** Minter rate updates and staking weight
  changes (increaseAmount, burn) are blocked because they trigger settle-all,
  which would dispatch to the paused chain. Pause is intended for short
  maintenance windows (30–60 minutes). If the pause is prolonged, the chain
  should be suspended instead.
- **Stale leaf rate.** The leaf continues accruing at its last-known rate during
  the pause. Drift is accepted as a cost of the maintenance window.
- **Drain verification.** Requires off-chain monitoring of the Hyperlane mailbox
  to confirm all dispatched messages have been processed. The drain wait is
  bounded by Hyperlane's delivery time under normal conditions.
- **Stuck messages.** If a message is permanently stuck (relayer down, gas
  issues), the drain wait is indefinite. This is the same class of problem as
  general message non-delivery — if the transport is degraded enough to require
  adapter swapping, some messages may be lost on the old adapter.
- **No dual-adapter support.** Only one adapter is active per chain at a time.
  The pause-drain-swap procedure avoids the complexity of running two adapters
  simultaneously.
