# Build System

Scatter's build system compiles `.sct` source files to native binaries through a transpilation pipeline: Scatter -> Nim -> C -> native binary.

## CLI Commands

### scatter build

Compile a Scatter file to an executable:

```bash
scatter build <file.sct> [options]
```

| Option | Description |
|--------|-------------|
| `-o, --output <file>` | Output file name |
| `-r, --release` | Optimized release build |
| `-s, --scopes <list>` | Scopes to compile (comma-separated) |
| `--keep-nim` | Keep intermediate Nim file |

Examples:

```bash
# Basic build
scatter build hello.sct

# Custom output name
scatter build hello.sct -o myapp

# Release build with optimizations
scatter build hello.sct -r

# Build for specific scopes (excludes other scope code)
scatter build app.sct -s device,edge

# Build all files in a directory
scatter build ./... -o myapp
```

### scatter run

Build and immediately run:

```bash
scatter run <file.sct>
```

### scatter transpile

Convert Scatter to Nim without compiling to binary:

```bash
scatter transpile <file.sct> [options]
```

| Option | Description |
|--------|-------------|
| `-o, --output <file>` | Output Nim file name |
| `-p, --print` | Print to stdout instead of file |
| `-t, --tokens` | Show lexer tokens (debug) |
| `-a, --ast` | Show parsed AST (debug) |

Examples:

```bash
# Output generated Nim code to a file
scatter transpile hello.sct -o hello.nim

# Print generated code to stdout
scatter transpile hello.sct -p

# Debug: show lexer tokens
scatter transpile hello.sct -t

# Debug: show the AST
scatter transpile hello.sct -a
```

### scatter node

Start a Scatter runtime node for distributed execution:

```bash
scatter node [options]
```

| Option | Description |
|--------|-------------|
| `--id <name>` | Node identifier |
| `--scopes <list>` | Node capabilities (comma-separated) |
| `--port <number>` | Listen port |
| `--peers <list>` | Initial peer addresses |
| `--discovery <method>` | Discovery method (mdns, consul, kubernetes) |

Examples:

```bash
scatter node --id worker1 --scopes worker --port 8001
scatter node --id worker2 --scopes worker --port 8002 --peers 127.0.0.1:8001
scatter node --id cloud1 --scopes cloud,distributed --port 9000
```

### scatter stdlib

Manage standard library modules:

```bash
# List all stdlib modules
scatter stdlib list

# Filter by category
scatter stdlib list --filter core

# JSON output
scatter stdlib list --json

# Pin a module version
scatter stdlib pin core/strings 1.0.0

# Verify all pins
scatter stdlib verify
```

### scatter doc

Generate documentation from source:

```bash
scatter doc <file.sct>
```

## Compilation Pipeline

```
hello.sct
    |
    v
[Lexer] -- tokenize source
    |
    v
[Parser] -- build AST
    |
    v
[Type Checker] -- verify types, privacy, scopes
    |
    v
[Codegen] -- transpile to Nim
    |
    v
hello.nim
    |
    v
[Nim Compiler] -- compile Nim to C
    |
    v
hello.c
    |
    v
[C Compiler] -- compile to native binary
    |
    v
hello (native executable)
```

## scatter.toml

The project configuration file controls build settings, dependencies, and metadata.

### [project]

```toml
[project]
name = "myapp"
version = "1.0.0"
description = "My Scatter application"
authors = ["Alice <alice@example.com>"]
license = "MIT"
scatter_version = ">=0.2.0"
```

### [module]

Go-style module identification:

```toml
[module]
path = "github.com/myorg/myproject"
version = "0.1.0"
```

### [build]

```toml
[build]
src_dir = "src/"
output_dir = ".scatter/"
main = "main.sct"
output = ".scatter/bin/myapp"
release = false
allow_experimental = false
```

### [build.scopes]

Named scope groups:

```toml
[build.scopes]
edge = ["device", "lan"]
cloud = ["backend", "api"]
all = ["device", "lan", "backend", "api"]
```

### [build.runtime]

```toml
[build.runtime]
crypto = "nimcrypto"      # or "libsodium", "subprocess"
crdt_auth = false
```

### [dependencies]

```toml
[dependencies]
mylib = { path = "../libs/mylib" }
remotelib = { git = "https://github.com/org/repo", version = "^1.0.0" }
```

### [stdlib.pins]

Pin specific stdlib module versions:

```toml
[stdlib.pins]
"core/strings" = "1.0.0"
"ml/tensor" = "2.1.0"
```

If a pin is not satisfied, the build aborts before transpilation:

```
error: stdlib pin validation failed:
  stdlib module 'ml/tensor' is at version 1.0.0 but scatter.toml pins it
  to 2.1.0 -- update the pin or upgrade the Scatter compiler
```

## Debug vs Release Builds

**Debug builds** (default):
- Debug symbols included
- Runtime checks enabled
- Verbose error messages

**Release builds** (`-r` or `release = true` in scatter.toml):
- Optimizations enabled
- Symbols stripped
- Faster execution

## Scope Compilation

When building for specific scopes, code marked for other scopes is excluded from the binary:

```bash
# Device build -- @scopes:cloud functions are not compiled
scatter build app.sct -s device

# Cloud build -- @scopes:device functions are not compiled
scatter build app.sct -s cloud
```

This enables deploying different binaries to different node types from the same source code.

## Environment Variables

| Variable | Description |
|----------|-------------|
| `SCATTER_PEERS` | Comma-separated list of peer addresses |
| `SCATTER_NODE_ID` | Default node identifier |
| `SCATTER_SCOPES` | Default node scopes |
| `SCATTER_PORT` | Listen port |
| `SCATTER_DISCOVERY` | Discovery method |
| `SCATTER_CONSUL_ADDR` | Consul address |

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Compilation error |
| 2 | File not found |
| 3 | Invalid arguments |

## See also

- [[Getting-Started]] — Installation and first build
- [[Distribution]] — Running distributed nodes
- [[Standard-Library]] — Module version pinning
