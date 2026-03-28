# Changelog

## v0.2.0 (March 2026)

This release represents a major milestone for the Scatter language, with significant additions to the type system, error handling, standard library, and distribution primitives.

### Language Features

- **Sum types (tagged unions)** — Define closed variant types with `type Shape = Circle { radius float } | Rectangle { width float, height float } | Point`. Pattern match with `match` and variant destructuring.

- **Generics with constraints** — Generic types and functions support constraint bounds: `func findMax[T: Comparable](a T, b T) T`. Supported constraints include `Comparable`, `Ordered`, and `Numeric`.

- **Enum types with explicit values** — Enums support auto-assigned or explicit integer values: `type HttpStatus = enum { OK = 200, NotFound = 404 }`.

- **Result[T, E] with typed errors** — The `Result` type now supports custom error types, not just strings: `Result[int, ParseError]`. The `?` operator propagates typed errors automatically.

- **? operator for error propagation** — Write `n := parseInt(s)?` to unwrap the `Ok` value or return the `Err` from the enclosing function. Eliminates verbose error-checking boilerplate.

- **Multiple return values** — Functions can return named tuples: `func divide(a int, b int) -> (quotient int, remainder int)`. Callers destructure with `q, r := divide(10, 3)`.

- **Arrow return type syntax** — Optional `->` syntax for return types: `func add(a int, b int) -> int`.

- **Embedded structs** — Struct composition via embedding: `type Admin struct { User; permissions []string }`. The embedded struct's fields are promoted.

- **Distinct types** — Create non-interchangeable wrapper types: `type NodeId = distinct string`.

- **Interfaces** — Structural typing with interface declarations: `type Stringer interface { func toString() string }`.

- **String interpolation** — `"Hello ${name}, age ${age}"` with full expression support inside `${}`.

- **Parameter validation** — `@validate` annotations on function parameters for declarative input validation.

- **Async/await** — `async func` and `await` keywords for asynchronous operations.

### Privacy and Security

- **Transitive privacy propagation** — If a struct contains a `@privacy:secret` field, the entire struct is implicitly secret. Propagates through arrays and optionals.

- **Privacy enforcement hardening** — Improved compile-time checks for privacy boundary violations.

- **Capability requirements** — `@requires:admin` and `@requires:owner` annotations for function-level access control.

### Distribution

- **CRDT replicated variables** — Six CRDT types with `@replicated` annotation: `gcounter`, `pncounter`, `register` (LWW), `gset`, `orset`, `ormap`. Automatic conflict-free state synchronization across mesh nodes.

- **Scope groups** — `scopegroup` blocks for compile-time multi-tenant code isolation.

- **Tier hierarchy** — `@prefer` and `@require` annotations for tier-based routing (wearable < device < edge < cloud).

- **Placement hints** — `@near`, `@lowLatency`, `@lowPower`, `@gpu`, `@capability` annotations for fine-grained routing control.

- **Discovery mechanisms** — Support for mDNS (local network), Consul (data center), and Kubernetes (container orchestration) node discovery.

- **Circuit breakers** — Automatic fault tolerance with circuit breaker pattern (closed/open/half-open states).

### Standard Library

- **90+ embedded modules** organized across 8 categories: core, collections, io, crypto, distributed, cognitive, ml, and security.

- **Testing framework** (`stdlib/core/testing`) — `testSuite`, `testCase`, `testSummary`, and 30+ assertion functions including `assertEqual`, `assertContains`, `assertIsOk`, timing utilities, and more.

- **JSON module** (`stdlib/core/json`) — Parsing, field access, construction, and serialization.

- **HTTP client and server** (`stdlib/io/http`, `stdlib/io/http_server`) — HTTP request/response handling.

- **Collections** — `list` (map/filter/reduce), `set`, `queue`, `priority_queue`.

- **Compression** (`stdlib/io/compress`) — Gzip and deflate support.

- **UUID generation** (`stdlib/core/uuid`).

- **Regex** (`stdlib/core/regex`) — Regular expression support.

- **Stdlib version pinning** — Pin module versions in `scatter.toml` and verify with `scatter stdlib verify`.

### Build System

- **scatter.toml project configuration** — Comprehensive project metadata, build settings, scope groups, runtime configuration, and dependency management.

- **Scope-filtered compilation** — Build binaries for specific scopes with `scatter build app.sct -s device`.

- **Debug and release builds** — `scatter build -r` for optimized release builds.

- **CLI improvements** — `scatter stdlib list`, `scatter stdlib pin`, `scatter doc` commands.

### Compiler

- **Improved error messages** — Clearer diagnostics for type mismatches, privacy violations, and scope errors.

- **Block comment nesting** — `/* outer /* inner */ still outer */` is valid.

- **Compound assignments** — `+=`, `-=`, `*=`, `/=`, `%=` operators.

- **Increment/decrement** — `++` and `--` operators.

### Experimental

- **ML modules** — Tensor operations, neural network layers, transformer architecture, GGUF model loading, distributed inference. APIs are experimental and may change.

- **Cognitive modules** — LLM confidence scoring, smart caching, feedback loops, vector memory.

---

## See also

- [[Home]] — Project overview
- [[Getting-Started]] — Installation and setup
- [[Standard-Library]] — Full module reference
