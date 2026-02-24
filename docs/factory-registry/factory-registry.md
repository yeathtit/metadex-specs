# Idea Draft: Factory Registry

---

## Background

### How It Works Today

The **FactoryRegistry** is a single contract deployed on Base that tracks
approved "factory sets" — groupings of a PoolFactory, VotingRewardsFactory, and
GaugeFactory. The Voter consults the registry during gauge creation to resolve
which factories to use for a given pool type. This ensures that malicious
contracts do not receive emissions / cannot participate in the Aero ecosystem.

Key behaviors:

- **Factory sets are permanent:** Once a PoolFactory is approved with a specific
  VotingRewardsFactory and GaugeFactory, that mapping can never change. It can
  be unapproved and re-approved, but always with the same set.
- **Fallback factory:** An immutable `fallbackPoolFactory` is set at deployment
  and cannot be unapproved. This ensures the core v2 pool type is always
  available.
- **Managed rewards factory:** A separate `managedRewardsFactory` creates reward
  contracts for managed veNFTs (locked/free rewards). It's settable by the owner
  and unrelated to the factory set mechanism.
- **Iteration views:** `poolFactories()` and `poolFactoriesLength()` return all
  approved factories for Sugar (the off-chain indexer) to enumerate.

### Why Change

- **Single-chain only:** The registry exists only on Base. As the protocol
  expands to multiple chains under the federated model, each chain needs its own
  registry.
- **Fallback factory is unnecessary:** The immutable fallback was a safety
  measure for v2. In v3, all factory sets are managed equally — there is no
  distinguished "core" pool type that must always exist.
- **Managed rewards factory doesn't belong here:** It serves a different purpose
  (managed veNFT rewards) and is unrelated to the pool → gauge → voting rewards
  pipeline. It should live elsewhere.

---

## What Changes

### 1. Per-Chain Deployment

Each chain in the federated model gets its own standalone FactoryRegistry. There
is no cross-chain awareness — each registry is a self-contained source of truth
for its chain's approved factory sets. Sugar on each chain queries its local
registry.

### 2. Remove Fallback Pool Factory

The immutable `fallbackPoolFactory` and its special protections (cannot be
unapproved) are removed. All factory sets are treated equally — any can be
approved or unapproved by the owner.

### 3. Remove Managed Rewards Factory

The `managedRewardsFactory` and its getter/setter are removed from the registry.
Managed veNFT rewards are being removed from VotingEscrow.

### What Stays the Same

- **Factory set structure:** A PoolFactory maps to exactly one
  VotingRewardsFactory and one GaugeFactory.
- **Permanent mapping:** Once a PoolFactory is approved with a factory set, that
  set cannot change.
- **Approve/unapprove lifecycle:** Owner approves or unapproves factory sets.
  Unapproved sets stop working for new gauge creation but the mapping is
  retained.
- **Voter integration:** The Voter calls `isPoolFactoryApproved()` and
  `factoriesToPoolFactory()` during gauge creation — this flow is unchanged.
- **Iteration views:** `poolFactories()` and `poolFactoriesLength()` remain for
  Sugar compatibility.
