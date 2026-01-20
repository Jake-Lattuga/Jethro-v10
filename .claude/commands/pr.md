# Create Pull Request

Create a well-documented pull request with automatic description generation.

## Instructions

1. Check current branch with `git branch --show-current`
2. Ensure we're not on main/master
3. Run `git log main..HEAD --oneline` to see commits in this branch
4. Run `git diff main...HEAD --stat` to see changed files summary
5. Analyze all changes to generate a comprehensive PR description including:
   - Summary of changes
   - Key modifications
   - Testing notes (if applicable)
   - Breaking changes (if any)
6. Push the branch if not already pushed
7. Create PR using `gh pr create` with the generated description
8. Return the PR URL

## Arguments

- `$ARGUMENTS` - Optional: PR title or additional context

## PR Description Template

```markdown
## Summary
Brief description of what this PR does

## Changes
- List of key changes

## Testing
How to test these changes

## Notes
Any additional context
```
