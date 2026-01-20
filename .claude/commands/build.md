# Build Project

Build the project and handle any build errors intelligently.

## Instructions

1. Detect the build system:
   - `package.json` with build script -> `npm run build`
   - `Makefile` -> `make`
   - `Cargo.toml` -> `cargo build`
   - `go.mod` -> `go build ./...`
   - `pyproject.toml` -> appropriate Python build
2. Run the build command
3. If build fails:
   - Parse error messages
   - Identify the root cause
   - Suggest or apply fixes
4. Report build success with any warnings

## Arguments

- `$ARGUMENTS` - Optional: `--release`/`--prod` for production build, or specific target

## Examples

- `/build` - Development build
- `/build --prod` - Production build
- `/build --watch` - Watch mode if supported
