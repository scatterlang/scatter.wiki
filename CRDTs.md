# CRDTs

Scatter provides six built-in **Conflict-free Replicated Data Types** (CRDTs) for distributed state that automatically merges across nodes without locks or consensus protocols.

## What are CRDTs?

CRDTs are data structures that are mathematically guaranteed to converge to the same state on all replicas, regardless of the order in which updates are received. They satisfy three properties:

1. **Commutativity** — `merge(A, B) == merge(B, A)`. The order of merges does not matter.
2. **Associativity** — `merge(merge(A, B), C) == merge(A, merge(B, C))`. Grouping does not matter.
3. **Idempotence** — `merge(A, A) == A`. Duplicate messages are harmless.

These properties guarantee **eventual consistency**: all replicas converge to identical state without centralized coordination.

## The @replicated Annotation

Use `@replicated` on module-level mutable variables to declare CRDT state:

```scatter
@replicated:gcounter
mut pageViews := 0
```

The runtime automatically propagates updates to all mesh nodes and merges them using the CRDT's merge function.

## CRDT Types

### GCounter (Grow-only Counter)

A counter that can only increase. Each node tracks its own increments; the merged value is the sum.

```scatter
@replicated:gcounter
mut pageViews := 0

@replicated:gcounter
mut totalLikes := 0
```

**Use cases:** Page views, download counts, like counts, event counters.

**Merge strategy:** Sum of all node increments. If node A increments by 5 and node B increments by 3, the merged value is 8.

### PNCounter (Positive-Negative Counter)

A counter that supports both increment and decrement. Internally tracks positive and negative components separately.

```scatter
@replicated:pncounter
mut inventoryLevel := 100

@replicated:pncounter
mut accountBalance := 5000
```

**Use cases:** Inventory levels, account balances, scores, stock quantities.

**Merge strategy:** Sum of positive increments minus sum of negative decrements across all nodes.

### LWWRegister (Last-Write-Wins Register)

A single value where conflicts are resolved by timestamp. The most recent write wins.

```scatter
@replicated:register
mut userStatus := "offline"

@replicated:register
mut appConfig := "production"
```

**Use cases:** User status, configuration values, metadata fields, any single-value setting.

**Merge strategy:** Compare timestamps; keep the value with the highest timestamp.

### GSet (Grow-only Set)

A set that only supports additions. Elements can never be removed.

```scatter
@replicated:gset
mut enabledFeatures := []string{}

@replicated:gset
mut subscribedTopics := []string{}
```

**Use cases:** Feature flags, permissions granted, subscriptions, audit logs.

**Merge strategy:** Set union. If node A adds "featureX" and node B adds "featureY", the merged set contains both.

### ORSet (Observed-Remove Set)

A set that supports both add and remove operations. Uses causal history to resolve conflicts with **add-wins** semantics.

```scatter
@replicated:orset
mut shoppingCart := []string{}

@replicated:orset
mut teamMembers := []string{}
```

**Use cases:** Shopping carts, to-do lists, team member lists, tag collections.

**Merge strategy:** Tracks the causal history of add and remove events. An element is present if it was added after its last removal. Concurrent add and remove results in the element being present (add wins).

### ORMap (Observed-Remove Map)

A key-value map with add/remove semantics and add-wins conflict resolution.

```scatter
type StringMap map[string]string

@replicated:ormap
mut userPreferences := StringMap{}

@replicated:ormap
mut projectMetadata := StringMap{}
```

**Use cases:** User preferences, configuration maps, metadata stores, distributed caches.

**Merge strategy:** Tracks causal history per key. Add-wins semantics apply per entry.

## CRDT Summary Table

| Annotation | Type | Operations | Merge |
|------------|------|------------|-------|
| `@replicated:gcounter` | Grow-only counter | Increment | Sum |
| `@replicated:pncounter` | PN counter | Increment, decrement | Sum of pos/neg |
| `@replicated:register` | LWW register | Set value | Last write wins |
| `@replicated:gset` | Grow-only set | Add | Union |
| `@replicated:orset` | OR set | Add, remove | Observed-remove (add wins) |
| `@replicated:ormap` | OR map | Put, delete | Observed-remove (add wins) |

## Multi-Node Example

Consider two nodes (N1 and N2) with these replicated variables:

```
Initial state (both nodes):
  pageViews = 0
  accountBalance = 0
  userStatus = ""

Node N1 performs:
  pageViews += 5
  accountBalance += 100
  userStatus = "online"    (timestamp: T1)

Node N2 (offline, then reconnects) performs:
  pageViews += 3
  accountBalance -= 50
  userStatus = "away"      (timestamp: T2, where T2 > T1)

After sync (merge on both nodes):
  pageViews = 8            (5 + 3)
  accountBalance = 50      (+100 - 50)
  userStatus = "away"      (T2 > T1, so "away" wins)
```

Both nodes converge to identical state without any coordination protocol.

## Using CRDTs with Distribution

CRDTs work seamlessly with Scatter's distribution system:

```scatter
@replicated:gcounter
mut viewCount := 0

@scopes:worker
@parallel
func handleRequest(path string) string {
    viewCount = viewCount + 1  # Automatically syncs across nodes
    return "OK"
}
```

The runtime synchronizes CRDT state using a gossip protocol with vector clocks for causality tracking.

## See also

- [[Distribution]] — Mesh networking and node management
- [[Privacy-Annotations]] — Privacy constraints on distributed state
- [[Standard-Library]] — Additional distributed primitives in `stdlib/distributed/`
