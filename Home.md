# Scatter Programming Language

**Scatter** is a statically-typed, distributed-first programming language that compiles to native binaries via Nim. It is designed to make writing code that runs across heterogeneous networks — cloud, edge, device, and wearable nodes — as natural as writing code for a single machine.

Scatter is open source under the MIT license.

## Key Features

- **Distribution as a language primitive** — The `distribute` keyword routes function calls across a mesh network. Scope annotations (`@scopes`) control where code runs at compile time.
- **Compile-time privacy enforcement** — `@privacy:secret` data never crosses a serialization boundary. The compiler rejects programs that attempt to transmit secret types. `@privacy:confidential` data is automatically encrypted in transit.
- **Cryptographic ownership** — `Owned[T]` wraps data with Ed25519 signatures. Delegation tokens grant time-limited access to owned data.
- **CRDT state synchronization** — Six conflict-free replicated data types (GCounter, PNCounter, LWWRegister, GSet, ORSet, ORMap) enable distributed state without locks or consensus protocols.
- **Familiar syntax** — Go-inspired syntax with type inference, immutable-by-default variables, and pattern matching.
- **Native compilation** — `.sct` source files transpile to Nim, then compile to C, producing fast native binaries.

## Quick Example

```scatter
@privacy:secret
type UserData struct {
    personalInfo string
}

@scopes:cloud
@gpu
@parallel
func runInference(prompt string) string {
    return generateLLM(prompt, 100)
}

@scopes:device
func processQuery(user UserData, query string) string {
    # User data stays on device (compiler-enforced), only query goes to cloud
    return distribute runInference(query)
}

func main() {
    user := UserData{personalInfo: "sensitive"}
    result := processQuery(user, "What is machine learning?")
    print(result)
}
```

## Quick Links

| Resource | Description |
|----------|-------------|
| [[Getting-Started]] | Install Scatter and write your first program |
| [[Language-Tour]] | 10-minute overview of language features |
| [[Standard-Library]] | 90+ embedded stdlib modules |
| [[Examples]] | Annotated code examples |
| [[FAQ]] | Common questions about Scatter |

## Project Status

Scatter is under active development (**v0.2.0**). The core language, transpiler, and standard library are stable. The distributed runtime is functional but not yet battle-hardened. APIs may evolve before v1.0.

## Requirements

- Nim 2.2 or later
- OpenSSL development headers
- macOS (Apple Silicon or Intel) or Linux (x86_64 or ARM64)
