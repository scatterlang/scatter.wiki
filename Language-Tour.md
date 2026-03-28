# Language Tour

A quick tour of Scatter's core language features. This page covers the syntax and semantics you need to start writing programs.

## Variables

Variables are **immutable by default**. Use `mut` to opt into mutability:

```scatter
name := "Alice"       # immutable string — reassignment is a compile error
age := 30             # immutable int
pi := 3.14159         # immutable float
active := true        # immutable bool

mut counter := 0      # mutable
counter = counter + 1 # OK
counter += 1          # compound assignment also works
```

Type inference applies to local variables. You rarely need to write types on the left side of `:=`.

### Constants

Module-level constants are declared with `const`:

```scatter
const PI = 3.14159
const MAX_SIZE = 1000
const APP_NAME = "MyApp"
```

## Functions

Function parameters and return types are always explicitly typed:

```scatter
func add(a int, b int) int {
    return a + b
}

func greet(name string) string {
    return "Hello, " + name + "!"
}

# No return value
func logMessage(msg string) {
    print("[LOG] " + msg)
}
```

### Multiple Return Values

Functions can return tuples:

```scatter
func divide(a int, b int) -> (quotient int, remainder int) {
    return (a / b, a % b)
}

q, r := divide(10, 3)  # q = 3, r = 1
```

### Anonymous Functions

Functions are first-class values:

```scatter
numbers := [1, 2, 3, 4, 5]

doubled := mapInts(numbers, func(x int) int {
    return x * 2
})
```

### Methods

Methods are functions with a receiver:

```scatter
type Circle struct {
    radius float
}

func (c Circle) area() float {
    return 3.14159 * c.radius * c.radius
}

# Pointer receiver allows mutation
func (c *Circle) scale(factor float) {
    c.radius = c.radius * factor
}

func main() {
    c := Circle{radius: 5.0}
    print(toString(c.area()))  # 78.53975
}
```

## Types

### Primitive Types

| Type | Description | Example |
|------|-------------|---------|
| `int` | 64-bit signed integer | `42` |
| `float` | 64-bit IEEE 754 float | `3.14` |
| `string` | UTF-8 text | `"hello"` |
| `bool` | Boolean | `true`, `false` |
| `byte` | Unsigned 8-bit integer | `0x42` |

Sized variants `int32`, `int64`, `float32`, `float64` are also available.

### Structs

```scatter
type User struct {
    name  string
    email string
    age   int
}

u := User{name: "Alice", email: "alice@example.com", age: 30}
print(u.name)
```

### Enums

```scatter
type Color = enum { Red, Green, Blue }

type HttpStatus = enum { OK = 200, NotFound = 404, InternalError = 500 }

c := Red
```

### Sum Types (Tagged Unions)

Sum types define a closed set of variants:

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
```

### Generics

Types and functions support generic parameters:

```scatter
type SortedPair[T: Comparable] struct {
    lo T
    hi T
}

func findMax[T: Comparable](a T, b T) T {
    if a > b {
        return a
    }
    return b
}

func identity[T](x T) T {
    return x
}
```

Constraints like `Comparable` and `Ordered` restrict what types can be used.

### Interfaces

Interfaces define behavior contracts using structural typing:

```scatter
type Stringer interface {
    func toString() string
}
```

A struct satisfies an interface if it implements all declared methods.

### Type Aliases and Distinct Types

```scatter
# Alias — fully interchangeable with the base type
type Timestamp = float

# Distinct — NOT interchangeable, requires explicit conversion
type NodeId = distinct string
```

## Arrays and Maps

```scatter
# Arrays
numbers := [1, 2, 3, 4, 5]
first := numbers[0]
n := len(numbers)
numbers = append(numbers, 6)

# Maps
scores := {"alice": 95, "bob": 87}
```

## Control Flow

### If/Else

```scatter
if temperature > 30 {
    print("Hot")
} else if temperature > 20 {
    print("Warm")
} else {
    print("Cold")
}
```

### For Loops

```scatter
# Range (inclusive)
for i in 1..10 {
    print(toString(i))
}

# Array iteration
items := ["a", "b", "c"]
for item in items {
    print(item)
}
```

### While Loops

```scatter
mut count := 10
while count > 0 {
    print(toString(count))
    count = count - 1
}
```

### Match Expression

```scatter
match value {
    case 1 => result = "one"
    case 2 => result = "two"
    case 3 => {
        result = "three"
        print("Got three!")
    }
    default => result = "unknown"
}
```

### Break and Continue

```scatter
for item in items {
    if item == "" {
        continue
    }
    if item == "stop" {
        break
    }
    process(item)
}
```

## Error Handling

Scatter uses `Result[T, E]` for explicit error handling and the `?` operator for propagation:

```scatter
import stdlib/core/result

func parseInt(s string) Result[int, string] {
    if s == "" {
        return err[int, string]("empty string")
    }
    return ok[int, string](42)
}

# ? unwraps Ok or propagates the error
func parseAndDouble(s string) Result[int, string] {
    n := parseInt(s)?
    return ok[int, string](n * 2)
}
```

See [[Error-Handling]] for full details.

## Optional Types

Handle nullable values safely:

```scatter
import stdlib/core/option

mut found ?string = nil

if condition {
    found = "result"
}

if isSome(found) {
    print(unwrap(found))
}

# Or with a default
value := unwrapOr(found, "default")
```

## String Interpolation

Scatter supports `${}` string interpolation:

```scatter
name := "Alice"
age := 30
greeting := "Hello ${name}, you are ${age} years old"
```

## Imports

```scatter
import stdlib/core/math
import stdlib/core/strings
import stdlib/collections/list

func main() {
    result := sqrt(16.0)
}
```

## Comments

```scatter
# Single-line comment (hash style)
// Single-line comment (slash style)

/* Block comment
   can span multiple lines
   /* and they nest */ */
```

## Annotations

Annotations control distribution, privacy, and behavior:

```scatter
@privacy:secret        # Data never leaves the node
@scopes:cloud          # Code only runs on cloud nodes
@parallel              # Function can be distributed
@replicated:gcounter   # CRDT distributed state
@bridge("nimFunc")     # Calls a Nim function
@owned                 # Requires cryptographic ownership
```

See [[Privacy-Annotations]], [[Distribution]], [[CRDTs]], [[Bridge-System]], and [[Ownership]] for details.

## See also

- [[Type-System]] — Full type system reference
- [[Error-Handling]] — Result[T,E] and the ? operator
- [[Standard-Library]] — Available stdlib modules
- [[Examples]] — Complete working programs
