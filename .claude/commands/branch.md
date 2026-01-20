# Branch Management

Create, switch, or manage git branches with smart naming conventions.

## Instructions

Based on the arguments provided:

### Creating a new branch
1. Parse the branch purpose from arguments
2. Generate a branch name following the pattern: `type/description`
   - `feat/` for features
   - `fix/` for bug fixes
   - `refactor/` for refactoring
   - `docs/` for documentation
   - `test/` for test additions
3. Create and checkout the new branch
4. Confirm the switch

### Listing branches
- If no arguments, show current branch and recent branches
- Use `git branch -vv` for detailed view

### Cleaning up
- If `clean` argument, offer to delete merged branches

## Arguments

- `$ARGUMENTS` - Branch action: name for new branch, `list`, `clean`, or branch to switch to

## Examples

- `/branch user authentication` - Creates `feat/user-authentication`
- `/branch fix login bug` - Creates `fix/login-bug`
- `/branch list` - Show all branches
- `/branch clean` - Clean up merged branches
- `/branch main` - Switch to main
