# Distribution

Distribution is Scatter's core differentiator. The `distribute` keyword, scope annotations, and placement hints make it straightforward to write code that executes across a mesh network of heterogeneous nodes.

## The `distribute` Keyword

The `distribute` keyword routes a function call to a remote node:

```scatter
@scopes:worker
@parallel
func processData(input string) string {
    return "Processed: " + input
}

func main() {
    # Local execution
    local := processData("test")

    # Distributed execution — routed to a worker node
    remote := distribute processData("test")
}
```

## How Distribution Works

1. **Compile time** — Functions marked `@parallel` are prepared for distribution. The compiler verifies privacy constraints and scope compatibility.
2. **Runtime** — The `distribute` keyword triggers remote execution.
3. **Discovery** — The runtime finds compatible nodes via mDNS, Consul, or Kubernetes.
4. **Routing** — The best node is selected based on scope compatibility, resource availability, placement hints, and network latency.
5. **Execution** — Transparent RPC with automatic serialization.
6. **Fault tolerance** — Retry with exponential backoff and circuit breakers.

## Node Scopes

Nodes declare their capabilities when they start:

```bash
# Worker node
scatter node --id worker1 --scopes worker,compute --port 8001

# Cloud node
scatter node --id cloud1 --scopes cloud,distributed --port 9000

# Edge node
scatter node --id edge1 --scopes edge,device --port 7000
```

Functions declare which scopes they require:

```scatter
@scopes:worker
func workerTask() { }

@scopes:cloud,edge
func cloudOrEdge() { }
```

Available built-in scopes: `cloud`, `edge`, `device`, `wearable`, `worker`, `distributed`.

When building for specific scopes, code marked for other scopes is excluded from the binary:

```bash
# Device build — @scopes:cloud code is not compiled
scatter build app.sct -s device

# Cloud build — @scopes:device code is not compiled
scatter build app.sct -s cloud
```

## Tier Hierarchy

Scatter defines a tier hierarchy used for routing decisions:

```
cloud     (tier 4)
  ^
edge      (tier 3)
  ^
device    (tier 2)
  ^
wearable  (tier 1)
```

### Tier Preferences

```scatter
@prefer:edge
func preferEdge() {
    # Try edge first, then cloud, then device
}

@require:cloud
func needsCloud() {
    # Must run on cloud tier or higher
}
```

## Placement Hints

Placement hints guide the runtime's routing decisions without making hard requirements.

### Data Affinity

Route to nodes that have specific data cached:

```scatter
@near:userData,sessionCache
func processUser(userId string) {
    # Routes to node with userData or sessionCache
}
```

### Performance Hints

```scatter
@lowLatency
func realtime() {
    # Minimize network hops
}

@lowPower
func batteryFriendly() {
    # Prefer power-efficient nodes
}
```

### Hardware Requirements

```scatter
@gpu
func mlInference(data []float) []float {
    # Requires GPU hardware
}

@capability:database
func queryData() {
    # Node must have database capability
}
```

## Parallel Execution

### Automatic Chunking

For array operations, the runtime can automatically distribute work:

```scatter
@parallel
@scopes:worker
func processItems(items []string) []string {
    results := []string{}
    for item in items {
        results = append(results, transform(item))
    }
    return results
}

func main() {
    largeArray := loadData()  # 10000 items
    # Runtime chunks across available workers
    results := distribute processItems(largeArray)
}
```

### Manual Distribution

For fine-grained control, distribute individual calls in a loop:

```scatter
func main() {
    items := ["a", "b", "c", "d"]

    results := []string{}
    for item in items {
        result := distribute processItem(item)
        results = append(results, result)
    }
}
```

## Multi-Node Mesh Setup

```bash
# Terminal 1: Start the first worker
scatter node --id worker1 --scopes worker --port 8001

# Terminal 2: Join the mesh
scatter node --id worker2 --scopes worker --port 8002 --peers 127.0.0.1:8001

# Terminal 3: Start a cloud node
scatter node --id cloud1 --scopes cloud,distributed --port 9000 --peers 127.0.0.1:8001

# Terminal 4: Run your app
SCATTER_PEERS=127.0.0.1:8001,127.0.0.1:8002 scatter run myapp.sct
```

## Discovery Mechanisms

| Method | Use Case | Configuration |
|--------|----------|---------------|
| **mDNS** | Local network, development | Automatic, no configuration needed |
| **Consul** | Data center deployments | `scatter node --discovery consul --consul-addr 127.0.0.1:8500` |
| **Kubernetes** | Container orchestration | `scatter node --discovery kubernetes --namespace scatter` |
| **Manual** | Explicit topology | `SCATTER_PEERS=host1:port,host2:port` or `--peers` flag |

## Fault Tolerance

### Retry Logic

```scatter
# Automatic retry with exponential backoff
result := distribute processItem(data)
# If the target node fails, the runtime automatically retries on another node
```

### Circuit Breaker

The runtime implements circuit breakers per node:

- **Closed** — Normal operation, requests flow through
- **Open** — Node is failing, stop sending requests
- **Half-open** — Periodically test if the node has recovered

### Health Checks

Nodes regularly ping each other. Unhealthy nodes are automatically removed from routing.

## Scope Groups

Scope groups provide compile-time isolation for multi-tenant scenarios:

```scatter
scopegroup tenant_acme {
    @parallel
    func process(data string) string {
        return "acme:" + data
    }
}

scopegroup tenant_globex {
    @parallel
    func process(data string) string {
        return "globex:" + data
    }
}
```

Each tenant's code is compiled separately and isolated at runtime.

## Environment Variables

| Variable | Description |
|----------|-------------|
| `SCATTER_PEERS` | Comma-separated list of peer addresses |
| `SCATTER_NODE_ID` | Default node identifier |
| `SCATTER_SCOPES` | Default node scopes |
| `SCATTER_PORT` | Listen port |
| `SCATTER_DISCOVERY` | Discovery method (`mdns`, `consul`, `kubernetes`) |
| `SCATTER_CONSUL_ADDR` | Consul address for service discovery |

## See also

- [[Privacy-Annotations]] — Compile-time privacy enforcement
- [[CRDTs]] — Distributed state without locks
- [[Ownership]] — Cryptographic data ownership
- [[Build-System]] — Scope-filtered compilation
