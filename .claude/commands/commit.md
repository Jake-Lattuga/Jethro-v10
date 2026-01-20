# Smart Commit

Create a well-structured git commit with an intelligent commit message.

## Instructions

1. Run `git status` to see all changes
2. Run `git diff --staged` to see staged changes (if any)
3. If nothing is staged, ask the user what to stage or suggest staging all changes
4. Analyze the changes and generate a commit message following conventional commits format:
   - `feat:` for new features
   - `fix:` for bug fixes
   - `docs:` for documentation changes
   - `refactor:` for code refactoring
   - `test:` for adding/updating tests
   - `chore:` for maintenance tasks
5. Show the proposed commit message and ask for confirmation
6. Create the commit

## Arguments

- `$ARGUMENTS` - Optional: specific files to commit or a custom message hint

## Example Usage

- `/commit` - Analyze all changes and commit
- `/commit feat: user auth` - Commit with hint for message
- `/commit src/` - Only commit changes in src/
