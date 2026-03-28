# Bridge System

The bridge system allows Scatter code to call into Nim functions. Since Scatter transpiles to Nim, bridges provide access to the full Nim ecosystem, operating system APIs, and performance-critical native code.

## The @bridge Annotation

Use `@bridge("nimFunctionName")` to declare that a Scatter function is implemented in Nim:

```scatter
@bridge("nimCryptoSign")
func sign(data string, key PrivateKey) Signature

@bridge("nimNetworkSend")
func sendMessage(dest string, msg string) bool
```

The function body in Scatter is empty (or contains a placeholder return). At transpilation time, the compiler generates a call to the named Nim function instead.

## How It Works

1. You declare a Scatter function with `@bridge("nimFuncName")`
2. The transpiler generates Nim code that calls `nimFuncName` with the appropriate parameters
3. You provide the Nim implementation in a `_bridge.nim` file
4. The Nim compiler links everything together

### Scatter Side

```scatter
# In mymodule.sct
@bridge("myNimHelper")
pub func computeHash(data string) string {
    return ""  # Placeholder — Nim implementation is called instead
}
```

### Nim Side

```nim
# In mymodule_bridge.nim
proc myNimHelper*(data: string): string =
    # Actual implementation using Nim's standard library
    import std/hashes
    return $hash(data)
```

## Standard Library Bridges

Most of Scatter's standard library uses bridges to call Nim code. Here are some examples from the stdlib:

### Testing Framework

```scatter
# From stdlib/core/testing.sct

@bridge("testSuite")
pub func testSuite(name string) {
    # Bridge to Nim
}

@bridge("testCase")
pub func testCase(name string) {
    # Bridge to Nim
}

@bridge("assertEqual")
pub func assertEqual(actual int, expected int) {
    # Bridge to Nim
}
```

### JSON Module

```scatter
# From stdlib/core/json.sct

@bridge("jsonParse")
pub func jsonParse(str string) Json {
    return Json{}
}

@bridge("jsonGetStr")
pub func jsonGetStr(node Json, key string) string {
    return ""
}
```

### Cryptographic Operations

```scatter
# From stdlib/crypto/keys.sct

@bridge("generateKeyPair")
pub func generateKeyPair() Identity {
    # Bridge to Nim — generates real Ed25519 keys
}

@bridge("sign")
pub func sign(data string, key PrivateKey) Signature {
    # Bridge to Nim — Ed25519 signing
}
```

## Creating a Bridge Module

To create your own bridge:

1. **Define the Scatter interface** in a `.sct` file:

```scatter
# mylib.sct
@bridge("myLibInit")
pub func initialize(config string) bool {
    return false
}

@bridge("myLibProcess")
pub func process(input string) string {
    return ""
}
```

2. **Implement the Nim functions** in a `_bridge.nim` file:

```nim
# mylib_bridge.nim
proc myLibInit*(config: string): bool =
    # Initialize your library
    echo "Initializing with: ", config
    return true

proc myLibProcess*(input: string): string =
    # Process the input
    return "Processed: " & input
```

3. **Use the bridge functions** from Scatter code:

```scatter
import mylib

func main() {
    ok := initialize("default")
    if ok {
        result := process("hello")
        print(result)
    }
}
```

## Type Mapping

Scatter types map to Nim types across the bridge:

| Scatter Type | Nim Type |
|-------------|----------|
| `int` | `int64` |
| `float` | `float64` |
| `string` | `string` |
| `bool` | `bool` |
| `byte` | `byte` |
| `[]T` | `seq[T]` |
| `{K: V}` | `Table[K, V]` |
| `?T` | `Option[T]` |

## When to Use Bridges

Bridges are appropriate when you need to:

- Access OS-level APIs (file system, networking, processes)
- Use existing Nim libraries
- Implement performance-critical code in Nim
- Interface with C libraries through Nim's FFI
- Implement functionality that cannot be expressed in pure Scatter

Most application code should be written in Scatter. Bridges are primarily for the standard library and for integration with native code.

## See also

- [[Standard-Library]] — Modules built on the bridge system
- [[Build-System]] — How bridge files are compiled
- [[Testing]] — Testing bridge functions
