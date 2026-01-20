# Security Scan

Perform security analysis on the codebase.

## Instructions

1. Scan for common security issues:
   - Hardcoded secrets/credentials
   - SQL injection vulnerabilities
   - XSS vulnerabilities
   - Insecure dependencies
   - OWASP Top 10 issues
2. Check for sensitive files that shouldn't be committed:
   - .env files with secrets
   - Private keys
   - API tokens
3. Review dependency vulnerabilities if package manager available:
   - `npm audit` for Node.js
   - `pip-audit` for Python
   - `go vuln` for Go
4. Report findings with severity levels

## Arguments

- `$ARGUMENTS` - Optional: `--deps` for dependency-only scan, or specific file/directory

## Output Format

```markdown
## Security Scan Results

### Critical
- Finding with location and remediation

### High
- Finding with location and remediation

### Medium/Low
- Finding with location and remediation

### Dependencies
- Vulnerable package details
```

## Examples

- `/security` - Full security scan
- `/security --deps` - Only check dependencies
- `/security src/auth/` - Scan specific directory
