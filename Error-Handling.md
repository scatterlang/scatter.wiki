# Error Handling

Scatter uses explicit error handling with `Result[T, E]` and `Option[T]`. There are no exceptions. The `?` operator provides concise error propagation.

## Result[T, E]

`Result[T, E]` represents either a success value of type `T` or an error of type `E`:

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
```

### Creating Results

```scatter
# Success
result := ok[int, string](42)

# Error
result := err[int, string]("something went wrong")
```

### Checking and Unwrapping

```scatter
result := parseInt("42")

if isOk(result) {
    value := unwrap(result)
    print("Got: " + toString(value))
} else {
    error := getError(result)
    print("Error: " + error.msg)
}
```

### Safe Unwrapping with Defaults

```scatter
# Returns the value if Ok, or the default if Err
value := unwrapOr(result, 0)

# Returns the value if Ok, or calls the function with the error
value := unwrapOrElse(result, func(e ParseError) int {
    print("Falling back due to: " + e.msg)
    return -1
})
```

## The ? Operator

The `?` operator is the idiomatic way to handle errors in Scatter. It unwraps the `Ok` value or immediately returns the error from the enclosing function:

```scatter
# Without ? -- verbose
func parseAndDouble(s string) Result[int, ParseError] {
    result := parseInt(s)
    if isErr(result) {
        return err[int, ParseError](getError(result))
    }
    n := unwrap(result)
    return ok[int, ParseError](n * 2)
}

# With ? -- concise
func parseAndDouble(s string) Result[int, ParseError] {
    n := parseInt(s)?     # unwraps Ok or propagates Err
    return ok[int, ParseError](n * 2)
}
```

The `?` operator works on any expression that returns `Result[T, E]`. If the result is `Ok`, `?` extracts the value. If the result is `Err`, the enclosing function returns immediately with that error.

### Chaining with ?

```scatter
func parseAndIncrement(s string) Result[int, ParseError] {
    n := parseInt(s)?                    # propagates error if s is invalid
    return ok[int, ParseError](n + 1)
}

func processInput(raw string) Result[string, ParseError] {
    value := parseAndIncrement(raw)?     # propagates from parseAndIncrement
    return ok[string, ParseError](toString(value))
}
```

## Result Combinators

### map

Transform the success value without unwrapping:

```scatter
result := parseInt("42")
doubled := map(result, func(n int) int { return n * 2 })
# If result is Ok(42), doubled is Ok(84)
# If result is Err, doubled is the same Err
```

### flatMap

Chain operations that themselves return Results:

```scatter
func parseAndValidate(s string) Result[int, ParseError] {
    return flatMap(parseInt(s), func(n int) Result[int, ParseError] {
        if n < 0 {
            return err[int, ParseError](ParseError{msg: "negative"})
        }
        return ok[int, ParseError](n)
    })
}
```

## Option[T]

`Option[T]` represents a value that may or may not exist. It is used instead of null/nil:

```scatter
import stdlib/core/option

func find(items []string, target string) Option[string] {
    for item in items {
        if item == target {
            return some(item)
        }
    }
    return none[string]()
}
```

### Using Options

```scatter
maybe := find(["a", "b", "c"], "b")

if isSome(maybe) {
    value := unwrap(maybe)
    print("Found: " + value)
}

# With default
value := unwrapOr(maybe, "not found")
```

### Option Combinators

```scatter
# map -- transform the contained value
mapped := map(maybe, func(s string) int { return len(s) })

# flatMap -- chain optional operations
result := flatMap(maybe, func(s string) Option[int] {
    if len(s) > 0 {
        return some(len(s))
    }
    return none[int]()
})
```

## Optional Shorthand Syntax

Scatter also supports the `?T` shorthand for optional types:

```scatter
mut found ?string = nil

if condition {
    found = "result"
}

if isSome(found) {
    value := unwrap(found)
    print(value)
}
```

`?string` is equivalent to `Option[string]`.

## Accessing Result Fields Directly

Result has `success`, `value`, and `error` fields that can be accessed directly:

```scatter
result := parseInt("42")

if result.success {
    print(toString(result.value))
} else {
    print(result.error.msg)
}
```

This is sometimes more concise than using `isOk`/`unwrap`, but the helper functions are preferred for clarity.

## Error Handling Patterns

### Guard Clause Pattern

```scatter
func processFile(path string) Result[string, string] {
    content := readFile(path)?
    parsed := parseJSON(content)?
    validated := validate(parsed)?
    return ok[string, string](process(validated))
}
```

Each `?` acts as a guard: if any step fails, the function returns the error immediately.

### Fallback Pattern

```scatter
func getConfig(key string) string {
    # Try environment, then file, then default
    envVal := getEnvVar(key)
    if isSome(envVal) {
        return unwrap(envVal)
    }

    fileVal := readConfigFile(key)
    return unwrapOr(fileVal, "default_value")
}
```

### Error Conversion Pattern

```scatter
type AppError struct {
    code int
    msg  string
}

func wrapError(result Result[int, ParseError]) Result[int, AppError] {
    if isErr(result) {
        pe := getError(result)
        return err[int, AppError](AppError{code: 400, msg: pe.msg})
    }
    return ok[int, AppError](unwrap(result))
}
```

## See also

- [[Type-System]] — Result[T,E] and Option[T] as generic types
- [[Standard-Library]] — Full Result and Option API reference
- [[Testing]] — Testing error cases
