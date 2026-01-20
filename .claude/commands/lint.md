# Lint and Format

Run linters and formatters on the codebase or specific files.

## Instructions

1. Detect the project's linting/formatting tools:
   - ESLint, Prettier for JS/TS
   - Black, Ruff, Flake8 for Python
   - gofmt for Go
   - rustfmt for Rust
2. Run the appropriate commands
3. Report any issues found
4. Optionally auto-fix fixable issues

## Arguments

- `$ARGUMENTS` - Optional: `--fix` to auto-fix, or specific file/directory

## Examples

- `/lint` - Check all files
- `/lint --fix` - Fix all auto-fixable issues
- `/lint src/` - Lint specific directory
