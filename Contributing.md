# Contributing

Scatter is an open-source project under the MIT license. Contributions are welcome.

## Getting Set Up

### Prerequisites

- Nim 2.2.0 or later
- OpenSSL development headers
- Git
- Make

### Building from Source

```bash
git clone https://github.com/scatterlang/scatter.git
cd scatter/scatter
make build
```

This builds the `bin/scatter` compiler binary.

### Running Tests

```bash
# Run the test suite
make test

# Run a specific test
./bin/scatter run tests/test_math.sct
```

## Repository Structure

```
scatter/
  scatter/              # Main compiler and language
    src/
      transpiler/       # Lexer, parser, AST, codegen
      cli/              # CLI commands and configuration
      runtime/          # Runtime modules (crypto, transport, CRDT, etc.)
    stdlib/             # Standard library (.sct modules)
      core/             # Core modules (math, strings, result, option, etc.)
      collections/      # Data structures (list, set, queue)
      io/               # I/O modules (file, http, streams)
      crypto/           # Cryptographic operations
      distributed/      # Distribution helpers
      cognitive/        # ML/AI modules
      ml/               # Machine learning modules
      security/         # Security modules
    examples/           # Example programs
    docs/               # Internal documentation
    tests/              # Test suite
    bin/                # Build output
```

## Code Style

### Scatter Code (.sct)

- Use `#` for comments (preferred over `//`)
- Immutable by default; use `mut` only when needed
- Explicit types on function signatures
- Descriptive variable and function names
- One blank line between top-level declarations

### Nim Code (.nim)

- Follow standard Nim style conventions
- Bridge files are named `<module>_bridge.nim`
- Use `*` export marker for public symbols
- Document public APIs with `##` doc comments

### General

- No trailing whitespace
- Files end with a newline
- Lines should not exceed 100 characters when practical

## Writing Tests

All new features should include tests. Tests use the `stdlib/core/testing` framework:

```scatter
import stdlib/core/testing

func main() {
    testSuite("Feature Name")

    testCase("nominal case")
    # ... assertions ...

    testCase("edge case")
    # ... assertions ...

    testSummary()
}
```

Place test files in `tests/` and name them `test_<feature>.sct`.

See [[Testing]] for the full list of available assertions.

## Submitting Changes

### Pull Request Process

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes with complete implementations (no placeholders or stubs)
4. Add tests for new functionality
5. Verify the build succeeds: `make build`
6. Run tests: `make test`
7. Submit a pull request against `main`

### PR Guidelines

- Keep PRs focused on a single feature or fix
- Write a clear title and description
- Reference any related issues
- Ensure all tests pass
- Do not include unrelated changes

### Commit Messages

- Use the imperative mood: "Add feature" not "Added feature"
- Keep the first line under 72 characters
- Reference ticket numbers when applicable: `feat: add sum type support (TK-0115)`

## What to Contribute

### Good First Issues

- Adding examples to the `examples/` directory
- Improving documentation
- Writing tests for existing functionality
- Fixing compiler error messages

### Feature Contributions

If you want to contribute a larger feature:

1. Check the project roadmap and open issues
2. Open an issue describing the feature
3. Discuss the design before implementing
4. Follow the existing architecture patterns

### Stdlib Modules

New standard library modules should:

- Be written in `.sct` with `@bridge` for Nim interop
- Include a version comment: `// @version 1.0.0`
- Have a corresponding test file
- Be documented with function-level comments

## Reporting Issues

When filing a bug report, include:

- Scatter compiler version (`scatter --version`)
- Nim version (`nim --version`)
- Operating system and architecture
- Minimal `.sct` file that reproduces the issue
- Expected vs actual behavior
- Compiler error output (if applicable)

## License

By contributing to Scatter, you agree that your contributions will be licensed under the MIT license.

## See also

- [[Getting-Started]] — Build setup
- [[Build-System]] — CLI and build configuration
- [[Testing]] — Writing tests
