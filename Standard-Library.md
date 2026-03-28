# Standard Library

Scatter's standard library contains 90+ modules embedded directly in the compiler binary. No external dependencies are needed — all modules are available out of the box.

## Importing Modules

```scatter
import stdlib/core/math
import stdlib/core/strings
import stdlib/collections/list
```

## Listing and Pinning Modules

```bash
# List all available modules
scatter stdlib list

# Filter by path
scatter stdlib list --filter core

# Machine-readable output
scatter stdlib list --json

# Pin a module version in scatter.toml
scatter stdlib pin core/strings 1.0.0

# Verify all pins
scatter stdlib verify
```

Version pins are recorded in `scatter.toml`:

```toml
[stdlib.pins]
"core/strings" = "1.0.0"
"ml/tensor"    = "2.1.0"
```

---

## Core Modules

### stdlib/core/math

Mathematical operations.

```scatter
import stdlib/core/math

x := sqrt(16.0)       # 4.0
y := abs(-5)           # 5
z := pow(2.0, 8.0)    # 256.0
minimum := min(3, 7)  # 3
maximum := max(3, 7)  # 7
```

| Function | Description |
|----------|-------------|
| `sqrt(x)` | Square root |
| `abs(x)` | Absolute value |
| `pow(base, exp)` | Exponentiation |
| `min(a, b)` | Minimum |
| `max(a, b)` | Maximum |
| `floor(x)` | Round down |
| `ceil(x)` | Round up |
| `sin(x)`, `cos(x)`, `tan(x)` | Trigonometric functions |
| `log(x)`, `log10(x)` | Logarithms |

### stdlib/core/strings

String manipulation.

```scatter
import stdlib/core/strings

trimmed := trim("  hello  ")         # "hello"
parts := split("a,b,c", ",")        # ["a", "b", "c"]
joined := join(["a", "b"], "-")     # "a-b"
has := contains("hello world", "world")  # true
upper := toUpper("hello")           # "HELLO"
lower := toLower("HELLO")           # "hello"
```

| Function | Description |
|----------|-------------|
| `trim(s)` | Remove leading/trailing whitespace |
| `split(s, sep)` | Split into array |
| `join(arr, sep)` | Join array into string |
| `contains(s, sub)` | Check for substring |
| `toUpper(s)` | Convert to uppercase |
| `toLower(s)` | Convert to lowercase |
| `replace(s, old, new)` | Replace occurrences |
| `startsWith(s, prefix)` | Check prefix |
| `endsWith(s, suffix)` | Check suffix |

### stdlib/core/arrays

Array operations.

```scatter
import stdlib/core/arrays

arr := [1, 2, 3, 4, 5]
n := len(arr)             # 5
first := first(arr)       # 1
last := last(arr)         # 5
has := contains(arr, 3)   # true
arr2 := append(arr, 6)   # [1, 2, 3, 4, 5, 6]
```

| Function | Description |
|----------|-------------|
| `len(arr)` | Array length |
| `first(arr)` | First element |
| `last(arr)` | Last element |
| `contains(arr, item)` | Check membership |
| `append(arr, item)` | Add element |
| `concat(arr1, arr2)` | Combine arrays |
| `reverse(arr)` | Reverse order |
| `slice(arr, start, end)` | Sub-array |

### stdlib/core/result

Error handling with `Result[T, E]`. See [[Error-Handling]] for full documentation.

| Function | Description |
|----------|-------------|
| `ok[T, E](val)` | Create success result |
| `err[T, E](e)` | Create error result |
| `isOk(r)` | Check if success |
| `isErr(r)` | Check if error |
| `unwrap(r)` | Get value (check isOk first) |
| `unwrapOr(r, default)` | Get value or fallback |
| `unwrapOrElse(r, fn)` | Get value or call fn(error) |
| `getError(r)` | Get error value |
| `map(r, fn)` | Transform success value |
| `flatMap(r, fn)` | Chain result-returning functions |

### stdlib/core/option

Optional value handling. See [[Error-Handling]] for usage patterns.

| Function | Description |
|----------|-------------|
| `some[T](val)` | Create option with value |
| `none[T]()` | Create empty option |
| `isSome(opt)` | Check if has value |
| `isNone(opt)` | Check if empty |
| `unwrap(opt)` | Get value (check isSome first) |
| `unwrapOr(opt, default)` | Get value or default |
| `map(opt, fn)` | Transform contained value |
| `flatMap(opt, fn)` | Chain optional operations |

### stdlib/core/json

JSON parsing, querying, and serialization.

```scatter
import stdlib/core/json

node := jsonParse("{\"name\": \"Alice\", \"age\": 30}")
name := jsonGetStr(node, "name")     # "Alice"
age := jsonGetInt(node, "age")       # 30
```

| Function | Description |
|----------|-------------|
| `jsonParse(str)` | Parse JSON string |
| `jsonGet(node, key)` | Get field as JSON node |
| `jsonGetStr(node, key)` | Get string field |
| `jsonGetInt(node, key)` | Get integer field |
| `jsonGetFloat(node, key)` | Get float field |
| `jsonGetBool(node, key)` | Get boolean field |
| `jsonToString(node)` | Serialize to string |

### stdlib/core/testing

Test framework. See [[Testing]] for full documentation.

### stdlib/core/time

Time operations.

```scatter
import stdlib/core/time

current := now()
sleep(1.0)
elapsed := now() - current
```

### stdlib/core/random

Random number generation.

```scatter
import stdlib/core/random

n := randomInt(1, 100)
f := randomFloat()
b := randomBool()
item := randomChoice(items)
```

### Other Core Modules

| Module | Description |
|--------|-------------|
| `stdlib/core/sort` | Sorting algorithms |
| `stdlib/core/regex` | Regular expressions |
| `stdlib/core/uuid` | UUID generation |
| `stdlib/core/log` | Structured logging |
| `stdlib/core/base64` | Base64 encoding/decoding |
| `stdlib/core/hex` | Hexadecimal encoding/decoding |
| `stdlib/core/bitwise` | Bitwise operations |
| `stdlib/core/os` | Operating system interface |
| `stdlib/core/system` | System utilities |
| `stdlib/core/types` | Type utilities |
| `stdlib/core/utils` | General helpers |

---

## Collections

| Module | Description |
|--------|-------------|
| `stdlib/collections/list` | Functional list operations (map, filter, reduce) |
| `stdlib/collections/set` | Set data structure |
| `stdlib/collections/queue` | FIFO queue |
| `stdlib/collections/priority_queue` | Priority queue |

### stdlib/collections/list

```scatter
import stdlib/collections/list

numbers := [1, 2, 3, 4, 5]

doubled := mapInts(numbers, func(x int) int { return x * 2 })
# [2, 4, 6, 8, 10]

evens := filterInts(numbers, func(x int) bool { return x % 2 == 0 })
# [2, 4]

sum := reduceInts(numbers, func(acc int, x int) int { return acc + x }, 0)
# 15
```

---

## I/O

| Module | Description |
|--------|-------------|
| `stdlib/io/file` | File read/write operations |
| `stdlib/io/files` | Advanced file system operations |
| `stdlib/io/http` | HTTP client |
| `stdlib/io/http_server` | HTTP server |
| `stdlib/io/stream` | Stream processing |
| `stdlib/io/compress` | Compression (gzip, deflate) |
| `stdlib/io/siem` | Security event logging |
| `stdlib/io/tsdb` | Time-series database interface |

### stdlib/io/file

```scatter
import stdlib/io/file

content := readFile("data.txt")
writeFile("output.txt", "Hello, World!")

handle := openRead("large.txt")
line := readLine(handle)
close(handle)
```

### stdlib/io/http

```scatter
import stdlib/io/http

response := httpGet("https://api.example.com/data")
result := httpPost("https://api.example.com/submit", body)
```

---

## Crypto

| Module | Description |
|--------|-------------|
| `stdlib/crypto/keys` | Ed25519 key generation, signing, verification |
| `stdlib/crypto/random` | Cryptographically secure random numbers |

### stdlib/crypto/keys

```scatter
import stdlib/crypto/keys

identity := generateKeyPair()
sig := sign("message", identity.privateKey)
valid := verify("message", sig, identity.publicKey)

pubBytes := serializePublicKey(identity.publicKey)
restored := deserializePublicKey(pubBytes)
```

---

## Distributed

| Module | Description |
|--------|-------------|
| `stdlib/distributed/task` | Task distribution helpers |
| `stdlib/distributed/mesh` | Mesh networking primitives |

---

## Cognitive

| Module | Description |
|--------|-------------|
| `stdlib/cognitive/confidence` | LLM confidence scoring |
| `stdlib/cognitive/smart_cache` | Intelligent query caching |
| `stdlib/cognitive/feedback` | Feedback loop for ML models |
| `stdlib/cognitive/auto_lora` | Automatic LoRA fine-tuning |
| `stdlib/cognitive/vector_memory` | Vector-based memory store |

---

## ML (Machine Learning) -- Experimental

| Module | Description |
|--------|-------------|
| `stdlib/ml/tensor` | Tensor data structure |
| `stdlib/ml/tensor_ops` | Tensor operations |
| `stdlib/ml/tensor_gpu` | GPU-accelerated tensors |
| `stdlib/ml/nn` | Neural network layers |
| `stdlib/ml/transformer` | Transformer architecture |
| `stdlib/ml/transformer_ops` | Transformer operations |
| `stdlib/ml/attention` | Attention mechanisms |
| `stdlib/ml/autograd` | Automatic differentiation |
| `stdlib/ml/forward_pass` | Forward pass computation |
| `stdlib/ml/recurrent` | Recurrent neural networks |
| `stdlib/ml/rl` | Reinforcement learning |
| `stdlib/ml/tokenizer` | Text tokenization |
| `stdlib/ml/llm` | LLM interface |
| `stdlib/ml/llm_core` | LLM core operations |
| `stdlib/ml/llm_distributed` | Distributed LLM inference |
| `stdlib/ml/loader` | Model loading |
| `stdlib/ml/gguf_loader` | GGUF model format loader |
| `stdlib/ml/gguf_bridge` | GGUF native bridge |
| `stdlib/ml/ggml` | GGML backend |
| `stdlib/ml/gpu_tensor` | GPU tensor operations |
| `stdlib/ml/blas_bridge` | BLAS linear algebra bridge |
| `stdlib/ml/inference_bridge` | Inference engine bridge |
| `stdlib/ml/distributed` | Distributed ML primitives |
| `stdlib/ml/reactive_balance` | Reactive load balancing |
| `stdlib/ml/serialization` | Model serialization |
| `stdlib/ml/async_pipeline` | Async inference pipeline |
| `stdlib/ml/agent_orchestrator` | Agent orchestration |
| `stdlib/ml/helpers` | ML helper utilities |
| `stdlib/ml/utils` | ML utility functions |

> The ML modules are experimental. APIs may change significantly between releases.

---

## Security

| Module | Description |
|--------|-------------|
| `stdlib/security/attestation` | Binary and TEE attestation |
| `stdlib/security/firewall` | Network firewall rules |
| `stdlib/security/pcap` | Packet capture |
| `stdlib/security/proto_parse` | Protocol parsing |
| `stdlib/security/rules` | Security rule engine |
| `stdlib/security/sysmon` | System monitoring |

---

## Math

| Module | Description |
|--------|-------------|
| `stdlib/math/ops` | Extended math operations |

---

## Built-in Functions

These functions are available without any imports:

```scatter
# Output
print(msg)              # Print to stdout
println(msg)            # Print with newline
echo(value)             # Alias for print

# Conversion
toString(value)         # Convert to string
toInt(value)            # Convert to int
toFloat(value)          # Convert to float

# Array basics
len(arr)                # Array length
append(arr, item)       # Add element to array
```

## See also

- [[Testing]] — Testing framework details
- [[Error-Handling]] — Result and Option usage
- [[Bridge-System]] — How stdlib modules interface with Nim
