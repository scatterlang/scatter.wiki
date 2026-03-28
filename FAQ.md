# FAQ

## Why not just use Go?

Go excels at single-machine concurrency with goroutines, but it stops at process boundaries. Scatter is designed for **multi-machine, multi-tier distribution**:

- Go's concurrency model is local: goroutines share memory within one process. Scatter's `distribute` keyword routes function calls across a network of heterogeneous nodes.
- Go has no concept of compile-time privacy enforcement. Scatter's `@privacy:secret` annotation guarantees that sensitive data never crosses a serialization boundary, checked at compile time.
- Go has no built-in CRDT types. Scatter's `@replicated` annotation gives you six CRDT types with automatic conflict-free state synchronization.
- Go has no concept of cryptographic data ownership. Scatter's `Owned[T]` provides Ed25519-signed data with delegation tokens.

If your code runs on a single server, Go is a great choice. If your code needs to span cloud, edge, and device nodes with built-in privacy guarantees, Scatter was designed for that.

## Why not Rust?

Rust's ownership model is about **memory safety** — preventing use-after-free, data races, and dangling pointers. Scatter's ownership model is about **data provenance and identity**:

- Rust's `Owned<T>` (via `Box<T>`, move semantics) is about heap allocation and lifetime management. Scatter's `Owned[T]` wraps data with Ed25519 cryptographic signatures proving who created it.
- Rust does not have built-in distribution primitives. Scatter's `distribute` keyword and `@scopes` annotations make distributed execution a first-class language concern.
- Rust's type system does not encode privacy constraints. Scatter's `@privacy` annotations are enforced by the compiler.
- Rust has a steep learning curve due to the borrow checker. Scatter aims for Go-level simplicity with distribution and security built in.

Scatter and Rust solve different problems. Rust guarantees memory safety within a single binary. Scatter guarantees privacy, ownership, and distribution across a network.

## Why transpile to Nim?

Nim was chosen as the transpilation target for several reasons:

- **Native compilation** — Nim compiles to C, which compiles to fast native binaries on any platform with a C compiler.
- **Readable intermediate code** — The generated Nim code is human-readable, which simplifies debugging and auditing.
- **Mature C backend** — Nim's C code generation is battle-tested and produces efficient binaries.
- **Rich standard library** — Nim provides OS interfaces, networking, and cryptography that Scatter can bridge into via `@bridge`.
- **Low overhead** — Nim has minimal runtime overhead, which is important for edge and device deployments.

The transpilation pipeline is: `.sct` -> Nim -> C -> native binary. Users never need to write or read Nim code; it is an implementation detail.

## Is Scatter production-ready?

Scatter is at **v0.2.0**. Here is the current status:

**Stable and shipped:**
- Core language (variables, functions, structs, enums, sum types, generics, interfaces)
- Type system with inference
- Error handling (Result[T, E], Option[T], ? operator)
- Privacy annotations with compile-time enforcement
- Cryptographic ownership (Owned[T], Ed25519)
- CRDT state synchronization (6 types)
- Distribution primitives (distribute keyword, scopes, tiers)
- Standard library (90+ modules)
- Transpiler and build system
- Testing framework

**Functional but maturing:**
- Distributed runtime (node discovery, routing, fault tolerance)
- Multi-node mesh networking
- ML/cognitive modules

**Not recommended for production yet:**
- APIs may change before v1.0
- Limited production deployments
- Ecosystem is still growing

Scatter is suitable for prototyping, research, internal tools, and early adopters who are comfortable with evolving APIs.

## What platforms are supported?

- **Linux** — x86_64 and ARM64
- **macOS** — Apple Silicon (M1/M2/M3/M4) and Intel
- **Windows** — Cross-compilation is possible but not regularly tested

The Scatter compiler requires Nim 2.2+ and OpenSSL. The native binaries it produces are standalone with no runtime dependencies.

## How does Scatter handle errors?

Scatter uses explicit error handling with `Result[T, E]` and `Option[T]` instead of exceptions. The `?` operator provides concise error propagation:

```scatter
func parseAndDouble(s string) Result[int, ParseError] {
    n := parseInt(s)?     # unwraps Ok or propagates Err
    return ok[int, ParseError](n * 2)
}
```

See [[Error-Handling]] for the full guide.

## What does "distributed-first" mean?

It means that distribution is a core language feature, not a library add-on:

- The `distribute` keyword is part of the language syntax
- `@scopes` annotations control where code runs, enforced at compile time
- `@replicated` variables use CRDTs for automatic conflict-free state sync
- `@privacy` annotations control data flow across network boundaries
- The runtime handles node discovery, routing, retries, and failover

You write code that looks like normal function calls. The compiler and runtime handle the complexity of running it across a network.

## Can I use Scatter without distribution?

Yes. Scatter works as a standalone compiled language without any networking. If you never use `distribute`, `@scopes`, or `@replicated`, your program compiles to a single native binary with no runtime networking.

Distribution features are opt-in: they activate when you use the corresponding syntax.

## How does privacy enforcement work?

Privacy is checked at compile time, not at runtime:

1. You annotate types with `@privacy:secret`, `@privacy:confidential`, or `@privacy:public`
2. Privacy propagates transitively through struct fields, arrays, and optionals
3. The compiler rejects any code path that would serialize or transmit `@privacy:secret` data
4. `@privacy:confidential` data is automatically encrypted when transmitted

This means privacy violations are caught before the program runs, not in production.

## How do CRDTs compare to a database?

CRDTs and databases solve different consistency problems:

- **Databases** typically use locks, transactions, or consensus (Raft, Paxos) to maintain strong consistency. They require a central coordinator and network connectivity.
- **CRDTs** guarantee eventual consistency without coordination. Each node can operate independently (including offline), and states merge deterministically when nodes reconnect.

CRDTs are ideal for:
- Metrics and counters across distributed nodes
- Offline-capable applications
- Low-latency scenarios where consensus would add too much overhead
- Edge computing where network partitions are common

For strong consistency requirements (financial transactions, inventory with hard limits), use a database. For eventually-consistent distributed state, CRDTs are simpler and more resilient.

## How do I contribute?

See [[Contributing]] for details on code style, PR process, and testing requirements.

## See also

- [[Home]] — Project overview
- [[Getting-Started]] — Installation guide
- [[Language-Tour]] — Quick feature overview
