# Code Review

Perform a thorough code review on staged changes, a PR, or specific files.

## Instructions

### For staged changes (default)
1. Run `git diff --staged` to get changes
2. Analyze each change for:
   - Code quality and best practices
   - Potential bugs or edge cases
   - Security vulnerabilities
   - Performance concerns
   - Test coverage gaps
3. Provide structured feedback

### For a specific PR
1. Fetch PR details with `gh pr view <number>`
2. Get the diff with `gh pr diff <number>`
3. Review and provide feedback

### For specific files
1. Read the specified files
2. Perform comprehensive review
3. Suggest improvements

## Review Categories

- **Critical**: Security issues, bugs, data loss risks
- **Important**: Performance, maintainability, best practices
- **Suggestions**: Style, minor improvements, nice-to-haves

## Arguments

- `$ARGUMENTS` - Optional: PR number, file path, or `--staged` (default)

## Output Format

```markdown
## Code Review Summary

### Critical Issues
- Issue description and location
- Suggested fix

### Important Notes
- Observation and recommendation

### Suggestions
- Minor improvement ideas

### Approved
- Things done well
```

## Examples

- `/review` - Review staged changes
- `/review #42` - Review PR #42
- `/review src/auth.ts` - Review specific file
