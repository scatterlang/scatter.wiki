# Type System

Scatter has a static type system with type inference for local variables. Function parameters and return types are always explicitly annotated.

## Primitive Types

| Type | Description | Example | Nim Mapping |
|------|-------------|---------|-------------|
| `int` | 64-bit signed integer | `42` | `int64` |
| `int32` | 32-bit signed integer | `42` | `int64` |
| `int64` | 64-bit signed integer | `42` | `int64` |
| `float` | 64-bit IEEE 754 float | `3.14` | `float64` |
| `float32` | 32-bit float | `3.14` | `float64` |
| `float64` | 64-bit float | `3.14` | `float64` |
| `string` | UTF-8 text | `"hello"` | `string` |
| `bool` | Boolean | `true`, `false` | `bool` |
| `byte` | Unsigned 8-bit integer | `0x42` | `byte` |

Case-insensitive aliases are accepted: `Int`, `String`, `Bool`, `Float`, `Byte`.

All integer sizes normalize to `int64` and all float sizes normalize to `float64` in the transpiled Nim code.

## Type Inference

Local variables infer their type from the right-hand side:

```scatter
x := 42          # x is int
name := "alice"  # name is string
items := [1, 2]  # items is []int
pi := 3.14       # pi is float
```

Function parameters and return types must always be explicitly annotated:

```scatter
func add(a int, b int) int {
    return a + b
}
```

## Structs

Define custom composite types:

```scatter
type User struct {
    name  string
    email string
    age   int
}

u := User{name: "Alice", email: "alice@example.com", age: 30}
print(u.name)
```

Fields support both `name Type` and `name: Type` syntax.

### Embedded Structs

A field with only a type name (no explicit field name) is an embedded struct. The embedded struct's fields are promoted:

```scatter
type Admin struct {
    User              # embedded -- Admin gets all User fields
    permissions []string
}

a := Admin{name: "Bob", email: "bob@ex.com", age: 35, permissions: ["admin"]}
print(a.name)  # Access promoted field directly
```

### Methods

Methods are functions with a receiver:

```scatter
type Point struct {
    x float
    y float
}

func (p Point) distance() float {
    return sqrt(p.x * p.x + p.y * p.y)
}

# Pointer receiver allows mutation
func (p *Point) scale(factor float) {
    p.x = p.x * factor
    p.y = p.y * factor
}
```

## Arrays

Dynamic arrays with a single element type:

```scatter
numbers := [1, 2, 3, 4, 5]       # []int
names := ["Alice", "Bob"]          # []string
empty := []int{}                   # empty int array
nested := [[1, 2], [3, 4]]       # [][]int

n := len(numbers)                  # 5
first := numbers[0]                # 1
numbers = append(numbers, 6)       # [1, 2, 3, 4, 5, 6]
```

Array type syntax: `[]int`, `[]string`, `[]MyStruct`, `[][]byte`.

## Maps

Key-value collections:

```scatter
scores := {"alice": 95, "bob": 87}   # {string: int}
```

Map type syntax: `{string: int}`, `{int: []User}`.

## Optional Types

Handle nullable values with `?T`:

```scatter
mut found ?string = nil

if condition {
    found = "result"
}

if isSome(found) {
    value := unwrap(found)
}

value := unwrapOr(found, "default")
```

`?string` is equivalent to `Option[string]`. `nil` is the zero value.

## Enums

Enumerations with optional explicit values:

```scatter
type Color = enum { Red, Green, Blue }

type HttpStatus = enum { OK = 200, NotFound = 404, InternalError = 500 }

type Status = enum { Unknown, Active = 10, Inactive = 20 }
```

Enums without explicit values are auto-assigned starting from 0.

## Sum Types (Tagged Unions)

Sum types define a closed set of variants. Each variant can carry fields or be fieldless:

```scatter
type Shape = Circle { radius float }
           | Rectangle { width float, height float }
           | Point
```

Match on variants with destructuring:

```scatter
func area(s Shape) float {
    match s {
        case Circle { radius }           => { return radius * radius * 3.14159 }
        case Rectangle { width, height } => { return width * height }
        case Point                       => { return 0.0 }
    }
    return 0.0
}

# Construct variants
c := Circle{radius: 5.0}
r := Rectangle{width: 3.0, height: 4.0}
p := Point
```

## Generics

Types and functions support generic parameters:

```scatter
# Generic struct
type SortedPair[T: Comparable] struct {
    lo T
    hi T
}

# Generic function (unconstrained)
func identity[T](x T) T {
    return x
}

# Generic function (constrained)
func findMax[T: Comparable](a T, b T) T {
    if a > b { return a }
    return b
}

# Multi-parameter generics
func taggedMax[T: Comparable, U](a T, b T, tag U) string {
    if a >= b { return toString(a) }
    return toString(b)
}
```

### Constraints

- **Unconstrained:** `[T]` -- any type
- **Comparable:** `[T: Comparable]` -- types that support `==`, `!=`, `<`, `>`, `<=`, `>=`
- **Ordered:** `[T: Ordered]` -- types that support ordering operations
- **Numeric:** `[T: Numeric]` -- numeric types

The compiler monomorphizes generic types: `Result[int, string]` becomes a concrete type at compile time.

## Interfaces

Interfaces define behavior contracts using structural typing:

```scatter
type Stringer interface {
    func toString() string
}
```

A struct satisfies an interface if it implements all declared methods. No explicit `implements` keyword is needed.

## Type Aliases

Create interchangeable aliases:

```scatter
type Timestamp = float
type Handler = func(string) string
type Coordinates = []float
```

A type alias is fully interchangeable with its base type at zero runtime cost.

## Distinct Types

Create non-interchangeable wrapper types:

```scatter
type NodeId = distinct string
```

A distinct type wraps its base type but is NOT interchangeable. Passing a `string` where `NodeId` is expected is a compile error.

## Function Types

Functions are first-class values:

```scatter
type IntMapper = func(int) int

func applyTwice(f func(int) int, x int) int {
    return f(f(x))
}

func double(x int) int { return x * 2 }

result := applyTwice(double, 5)  # 20
```

## Tuple Types

Tuples are used for multiple return values:

```scatter
func divide(a int, b int) -> (quotient int, remainder int) {
    return (a / b, a % b)
}

q, r := divide(10, 3)
```

## Built-in Crypto Types

| Type | Description |
|------|-------------|
| `PrivateKey` | Ed25519 private key |
| `PublicKey` | Ed25519 public key |
| `Identity` | Key pair wrapper |
| `Signature` | Digital signature |
| `DelegationToken` | Access delegation token |

## Owned[T]

Wraps data with a cryptographic signature:

```scatter
@owned
type Document struct {
    content string
}

owned := own(doc, privateKey)        # Sign
data := unwrap(owned)                # Verify and extract
```

See [[Ownership]] for full documentation.

## Result[T, E] and Option[T]

Generic types for error handling:

```scatter
func divide(a int, b int) Result[int, string] {
    if b == 0 {
        return err[int, string]("division by zero")
    }
    return ok[int, string](a / b)
}
```

See [[Error-Handling]] for full documentation.

## Type Conversion

```scatter
i := toInt(3.14)       # 3
f := toFloat(42)       # 42.0
s := toString(123)     # "123"
s2 := toString(true)   # "true"
```

## Privacy on Types

Types can carry privacy annotations that affect how they may be used:

```scatter
@privacy:secret
type Credentials struct {
    apiKey string
}
```

Privacy propagates transitively through struct fields, arrays, and optionals. See [[Privacy-Annotations]].

## See also

- [[Language-Tour]] — Quick syntax overview
- [[Error-Handling]] — Result and Option usage patterns
- [[Ownership]] — Owned[T] and cryptographic types
- [[Privacy-Annotations]] — Privacy levels on types
