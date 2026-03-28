# Getting Started

This guide takes you from zero to running your first Scatter program in about five minutes.

## Prerequisites

- **Nim 2.2.0 or later** — Scatter transpiles to Nim, which compiles to C
- **OpenSSL development headers** — required for cryptographic operations
- **Git** — to clone the repository
- **Make** — to build the compiler

### Installing Nim

The recommended approach is [choosenim](https://github.com/dom96/choosenim):

```bash
# macOS / Linux
curl https://nim-lang.org/choosenim/init.sh -sSf | sh
```

Alternatively, on macOS with Homebrew:

```bash
brew install nim
```

Verify your Nim version:

```bash
nim --version
# Should show 2.2.0 or later
```

### Installing OpenSSL

On macOS:

```bash
brew install openssl
```

On Ubuntu/Debian:

```bash
sudo apt install libssl-dev
```

## Build from Source

```bash
git clone https://github.com/scatterlang/scatter.git
cd scatter/scatter
make build
```

This builds the Scatter transpiler and places the binary at `bin/scatter`. The compilation pipeline is automatic: `.sct` source -> Nim source -> C -> native binary.

Verify the build:

```bash
./bin/scatter --help
```

## Hello World

Create a file called `hello.sct`:

```scatter
func greet(name string) string {
    return "Hello, " + name + "!"
}

func main() {
    message := greet("Scatter")
    print(message)
}
```

Build and run:

```bash
./bin/scatter run hello.sct
# Output: Hello, Scatter!
```

Or compile to a standalone binary:

```bash
./bin/scatter build hello.sct -o hello
./hello
```

## Understanding the Pipeline

When you run `scatter build hello.sct`, the following steps happen:

1. **Lexing & Parsing** — `hello.sct` is parsed into an AST
2. **Type checking** — Types, annotations, and privacy constraints are verified
3. **Transpilation** — The AST is converted to Nim source code
4. **Nim compilation** — Nim compiles the generated code to C, then to a native binary

You can inspect intermediate steps:

```bash
# Show lexer tokens
./bin/scatter transpile hello.sct -t

# Show the parsed AST
./bin/scatter transpile hello.sct -a

# Output the generated Nim code
./bin/scatter transpile hello.sct -p
```

## Your First Distributed Program

Create `hello_distributed.sct`:

```scatter
@scopes:distributed
@parallel
func sayHello(name string) string {
    return "Hello, " + name + " from a distributed node!"
}

func main() {
    # Local call
    local := sayHello("Local")
    println(local)

    # Distributed call — routes to an available mesh node
    distributed := distribute sayHello("Distributed")
    println(distributed)
}
```

Run on a single node (local only):

```bash
./bin/scatter run hello_distributed.sct
```

Run with a multi-node mesh:

```bash
# Terminal 1 — start node 1
scatter node --id node1 --scopes distributed --port 8001

# Terminal 2 — start node 2 and join the mesh
scatter node --id node2 --scopes distributed --port 8002 --peers 127.0.0.1:8001

# Terminal 3 — run the client
SCATTER_PEERS=127.0.0.1:8001,127.0.0.1:8002 scatter run hello_distributed.sct
```

The runtime handles node discovery, load-based routing, retries, and failover transparently.

## Project Structure

A typical Scatter project looks like this:

```
myproject/
  scatter.toml        # Project configuration
  src/
    main.sct          # Entry point
    utils.sct         # Helper modules
  examples/
    demo.sct
```

The `scatter.toml` file defines project metadata and build settings. See [[Build-System]] for the full format reference.

## Next Steps

| Resource | Description |
|----------|-------------|
| [[Language-Tour]] | Quick overview of all language features |
| [[Examples]] | Annotated code examples |
| [[Standard-Library]] | Available stdlib modules |
| [[Build-System]] | CLI commands and project configuration |

## See also

- [[Distribution]] — Detailed guide to distributed execution
- [[Privacy-Annotations]] — Compile-time privacy enforcement
- [[CRDTs]] — Conflict-free distributed state
