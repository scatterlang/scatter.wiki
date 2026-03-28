# Testing

Scatter provides a built-in testing framework through `stdlib/core/testing`. Tests are written in `.sct` files using the `testSuite`, `testCase`, and assertion functions.

## Basic Test Structure

```scatter
import stdlib/core/testing

func main() {
    testSuite("My Module")

    testCase("addition works correctly")
    assertEqual(2 + 2, 4)

    testCase("string operations")
    assertEqualStr("hello" + " world", "hello world")

    testCase("boolean logic")
    assertTrue(10 > 5)
    assertFalse(3 > 7)

    testSummary()
}
```

## Test Lifecycle

| Function | Purpose |
|----------|---------|
| `testSuite(name)` | Start a test suite, reset counters |
| `testCase(name)` | Start a new test case |
| `testSummary()` | Print results summary |
| `failedCount()` | Get number of failed tests (for exit codes) |

## Assertions

### Equality Assertions

| Function | Description |
|----------|-------------|
| `assertEqual(actual, expected)` | Compare two integers |
| `assertEqualStr(actual, expected)` | Compare two strings |
| `assertEqualFloat(actual, expected, tolerance)` | Compare floats within tolerance |
| `assertEqualBool(actual, expected)` | Compare two booleans |
| `assertNotEqual(actual, expected)` | Assert integers are not equal |
| `assertNotEqualStr(actual, expected)` | Assert strings are not equal |

### Boolean Assertions

| Function | Description |
|----------|-------------|
| `assertTrue(condition)` | Assert condition is true |
| `assertFalse(condition)` | Assert condition is false |

### Comparison Assertions

| Function | Description |
|----------|-------------|
| `assertGreaterThan(a, b)` | Assert a > b |
| `assertLessThan(a, b)` | Assert a < b |
| `assertGreaterOrEqual(a, b)` | Assert a >= b |
| `assertLessOrEqual(a, b)` | Assert a <= b |
| `assertInRange(val, lo, hi)` | Assert lo <= val <= hi |
| `assertInRangeFloat(val, lo, hi)` | Float version of range check |

### String Assertions

| Function | Description |
|----------|-------------|
| `assertContains(haystack, needle)` | Assert string contains substring |
| `assertNotContains(haystack, needle)` | Assert string does not contain substring |
| `assertStartsWith(s, prefix)` | Assert string starts with prefix |
| `assertEndsWith(s, suffix)` | Assert string ends with suffix |
| `assertNotEmpty(s)` | Assert string is not empty |

### Collection Assertions

| Function | Description |
|----------|-------------|
| `assertLength(arr, expected)` | Assert array length |
| `assertLengthStr(s, expected)` | Assert string length |

### Nil Assertions

| Function | Description |
|----------|-------------|
| `assertNil(val)` | Assert value is nil/zero |
| `assertNilStr(s)` | Assert string is empty |

### Result/Error Assertions

| Function | Description |
|----------|-------------|
| `assertIsOk(result)` | Assert Result is Ok |
| `assertIsError(result)` | Assert Result is Err |
| `assertErrorContains(result, substring)` | Assert error message contains text |

### Timing Utilities

| Function | Description |
|----------|-------------|
| `testStartTimer()` | Start a performance timer |
| `testElapsedMs()` | Get elapsed milliseconds since timer start |
| `testElapsedSec()` | Get elapsed seconds since timer start |

## Complete Example

```scatter
import stdlib/core/testing
import stdlib/core/result

type MathError struct {
    msg string
}

func safeDivide(a int, b int) Result[int, MathError] {
    if b == 0 {
        return err[int, MathError](MathError{msg: "division by zero"})
    }
    return ok[int, MathError](a / b)
}

func main() {
    testSuite("Math Operations")

    testCase("division: nominal case")
    result := safeDivide(10, 2)
    assertIsOk(result)
    assertEqual(unwrap(result), 5)

    testCase("division: by zero")
    errResult := safeDivide(10, 0)
    assertIsError(errResult)
    assertErrorContains(errResult, "zero")

    testCase("division: negative numbers")
    negResult := safeDivide(-10, 2)
    assertIsOk(negResult)
    assertEqual(unwrap(negResult), -5)

    testCase("performance: fast enough")
    testStartTimer()
    for i in 0..1000 {
        safeDivide(i, 1)
    }
    assertLessThan(testElapsedMs(), 100)

    testSummary()
}
```

## Running Tests

Build and run test files like any Scatter program:

```bash
# Run a single test file
./bin/scatter run tests/test_math.sct

# Build and run
./bin/scatter build tests/test_math.sct -o test_math && ./test_math
```

## Test File Conventions

- Test files are placed in a `tests/` directory
- Test files are named `test_<module>.sct`
- Each test file has a `main()` function that calls `testSuite`, `testCase`, and `testSummary`
- Use descriptive test case names: `"feature: scenario"`

## Test Annotations

Scatter also supports the `@test` annotation for marking test functions:

```scatter
@test
func testAddition() {
    assertEqual(add(2, 2), 4)
}

@test("should handle negative numbers")
func testNegative() {
    assertEqual(add(-1, 1), 0)
}
```

## See also

- [[Error-Handling]] — Testing Result types
- [[Standard-Library]] — Full stdlib reference
- [[Build-System]] — Building and running tests
