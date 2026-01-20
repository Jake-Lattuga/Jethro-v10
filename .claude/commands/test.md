# Run Tests

Intelligently run tests with coverage analysis and failure diagnosis.

## Instructions

1. Detect the project's test framework by checking:
   - `package.json` for Jest, Vitest, Mocha, etc.
   - `pytest.ini`, `pyproject.toml` for Python
   - `go.mod` for Go
   - Other common test configs
2. Run the appropriate test command
3. If tests fail:
   - Analyze the failure output
   - Identify the failing tests
   - Suggest potential fixes
4. If tests pass, summarize coverage if available

## Arguments

- `$ARGUMENTS` - Optional: specific test file, pattern, or `--coverage` flag

## Framework Detection

| File | Framework | Command |
|------|-----------|---------|
| package.json (jest) | Jest | `npm test` or `npx jest` |
| package.json (vitest) | Vitest | `npm test` or `npx vitest` |
| pytest.ini | Pytest | `pytest` |
| go.mod | Go | `go test ./...` |

## Examples

- `/test` - Run all tests
- `/test --coverage` - Run with coverage report
- `/test src/utils` - Run tests in specific directory
- `/test auth` - Run tests matching "auth"
