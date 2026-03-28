# Examples

This page presents curated code examples from the Scatter `examples/` directory, with explanations for each.

## Hello World

The simplest Scatter program:

```scatter
func greet(name string) string {
    return "Hello, " + name + "!"
}

func main() {
    message := greet("Scatter")
    print(message)
}
```

Run it:

```bash
scatter run hello.sct
# Hello, Scatter!
```

## Error Handling with Result[T, E] and ?

Demonstrates `Result[T, E]`, `ok()`, `err()`, and the `?` operator for error propagation:

```scatter
import stdlib/core/result

type ParseError struct {
    msg string
}

func parseInt(s string) Result[int, ParseError] {
    if s == "" {
        return err[int, ParseError](ParseError{msg: "empty string"})
    }
    return ok[int, ParseError](42)
}

# ? unwraps Ok or propagates the Err automatically
func parseAndDouble(s string) Result[int, ParseError] {
    n := parseInt(s)?
    return ok[int, ParseError](n + n)
}

func main() {
    # Success path
    r1 := parseAndDouble("21")
    if r1.success {
        println("parseAndDouble ok: " + toString(r1.value))
    }

    # Error path -- ? propagates the error
    r2 := parseAndDouble("")
    if !r2.success {
        println("parseAndDouble propagated error: " + r2.error.msg)
    }
}
```

## Distributed Compute with Scopes

Functions annotated with `@scopes` and `@parallel` can be distributed to matching nodes:

```scatter
@scopes:worker
@parallel
func computeSum(numbers []float) float {
    mut total := 0.0
    for n in numbers {
        total = total + n
    }
    return total
}

@scopes:worker
@parallel
func computeStats(numbers []float) []float {
    count := len(numbers)
    if count == 0 {
        return []
    }

    mut sum := 0.0
    mut min := numbers[0]
    mut max := numbers[0]

    for n in numbers {
        sum = sum + n
        if n < min { min = n }
        if n > max { max = n }
    }

    mean := sum / toFloat(count)
    return [sum, mean, min, max]
}

func main() {
    numbers := [1.0, 2.0, 3.0, 4.0, 5.0]
    result := computeSum(numbers)
    print("Sum: " + toString(result))
}
```

## Enums and Pattern Matching

Enum types with explicit values and `match` expressions:

```scatter
type Color = enum { Red, Green, Blue }

type HttpStatus = enum { OK = 200, NotFound = 404, InternalError = 500 }

func colorName(c Color) string {
    match c {
        case Red   => { return "red" }
        case Green => { return "green" }
        case Blue  => { return "blue" }
    }
    return ""
}

func main() {
    c := Red
    println(colorName(c))        # red
    println(colorName(Green))    # green
}
```

## Sum Types (Tagged Unions)

Sum types with variant destructuring:

```scatter
type Shape = Circle { radius float }
           | Rectangle { width float, height float }
           | Point

func area(s Shape) float {
    match s {
        case Circle { radius }           => { return radius * radius * 3.14159 }
        case Rectangle { width, height } => { return width * height }
        case Point                       => { return 0.0 }
    }
    return 0.0
}

func describeShape(s Shape) string {
    match s {
        case Circle { radius }           => { return "circle with radius " + floatToString(radius) }
        case Rectangle { width, height } => { return "rectangle " + floatToString(width) + "x" + floatToString(height) }
        case Point                       => { return "point" }
    }
    return ""
}

func main() {
    c := Circle{radius: 5.0}
    r := Rectangle{width: 3.0, height: 4.0}
    p := Point

    println(describeShape(c))                                  # circle with radius 5.0
    println("area of circle: " + floatToString(area(c)))       # area of circle: 78.53975
    println("area of rectangle: " + floatToString(area(r)))    # area of rectangle: 12.0
}
```

## Constrained Generics

Generic functions with type constraints:

```scatter
type SortedPair[T: Comparable] struct {
    lo T
    hi T
}

func findMax[T: Comparable](a T, b T) T {
    if a > b { return a }
    return b
}

func clamp[T: Ordered](value T, lo T, hi T) T {
    if value < lo { return lo }
    if value > hi { return hi }
    return value
}

func identity[T](x T) T {
    return x
}

func main() {
    println(toString(findMax(3, 7)))       # 7
    println(toString(findMax(2.71, 3.14))) # 3.14
    println(findMax("apple", "mango"))     # mango

    println(toString(clamp(15, 0, 10)))    # 10
    println(toString(clamp(-5, 0, 10)))    # 0

    println(toString(identity(42)))        # 42
    println(identity("hello"))             # hello
}
```

## CRDT Replicated Variables

All six CRDT types with `@replicated`:

```scatter
# Grow-only counter -- metrics that only increase
@replicated:gcounter
mut pageViews := 0

# Positive-negative counter -- values that increase or decrease
@replicated:pncounter
mut inventoryLevel := 100

# Last-write-wins register -- single values with timestamp resolution
@replicated:register
mut userStatus := "offline"

# Grow-only set -- collections that only grow
@replicated:gset
mut enabledFeatures := []string{}

# Observed-remove set -- sets with add and remove (add wins)
@replicated:orset
mut shoppingCart := []string{}

# Observed-remove map -- key-value stores with add-wins semantics
type StringMap map[string]string

@replicated:ormap
mut userPreferences := StringMap{}

func main() {
    print("CRDT types enable distributed state without locks or consensus")
}
```

## Cryptographic Ownership

Data ownership with Ed25519 signatures:

```scatter
@owned
type UserProfile struct {
    name  string
    email string
    age   int
}

func main() {
    # In production:
    #   kp := generateKeyPair()
    #   profile := UserProfile{name: "Alice", email: "alice@example.com", age: 30}
    #   owned := own(profile, kp.privateKey)
    #   data := unwrap(owned)
    print("Ownership wraps data with cryptographic identity")
}
```

## Hello, Distributed World

The simplest distributed program:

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

    # Distributed call -- automatic routing
    distributed := distribute sayHello("Distributed")
    println(distributed)

    # Multiple distributed calls (load balanced)
    for i in 0..4 {
        result := distribute sayHello("Request " + toString(i))
        println("  " + result)
    }
}
```

Run locally or with a mesh:

```bash
# Single node
scatter run hello_distributed.sct

# Multi-node
scatter node --id node1 --scopes distributed --port 8001
scatter node --id node2 --scopes distributed --port 8002 --peers 127.0.0.1:8001
SCATTER_PEERS=127.0.0.1:8001,127.0.0.1:8002 scatter run hello_distributed.sct
```

## More Examples

The `examples/` directory contains 40+ programs covering:

| File | Topics |
|------|--------|
| `control_flow.sct` | If/else, for, while, match |
| `for_loops.sct` | Range loops, array iteration |
| `types.sct` | Structs, privacy, annotations |
| `type_aliases.sct` | Type aliases and distinct types |
| `parallel.sct` | Parallel execution patterns |
| `placement.sct` | Placement hints and routing |
| `replication.sct` | CRDT replication |
| `sensor.sct` | IoT sensor simulation |
| `streams_demo.sct` | Stream processing |
| `stdlib_test.sct` | Standard library usage |
| `validate_example.sct` | Parameter validation |
| `io/` | File I/O examples |
| `ml/` | Machine learning examples |
| `security/` | Security and privacy examples |
| `stdlib/` | Standard library module examples |

Run any example:

```bash
scatter run examples/<filename>.sct
```

## See also

- [[Language-Tour]] — Language feature overview
- [[Standard-Library]] — Available modules
- [[Distribution]] — Distributed execution details
- [[Error-Handling]] — Result and Option patterns
