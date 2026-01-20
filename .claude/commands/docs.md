# Generate Documentation

Generate or update documentation for code, functions, or the entire project.

## Instructions

Based on arguments:

### For specific files/functions
1. Read the target code
2. Analyze its purpose, parameters, return values
3. Generate appropriate documentation:
   - JSDoc for JavaScript/TypeScript
   - Docstrings for Python
   - GoDoc for Go
   - XML comments for C#
4. Apply the documentation to the code

### For README generation
1. Analyze the project structure
2. Detect frameworks, dependencies, key files
3. Generate a comprehensive README with:
   - Project description
   - Installation instructions
   - Usage examples
   - Configuration options
   - Contributing guidelines

### For API documentation
1. Find all API endpoints/routes
2. Document request/response formats
3. Generate OpenAPI/Swagger spec if applicable

## Arguments

- `$ARGUMENTS` - Target: file path, `readme`, `api`, or function name

## Examples

- `/docs src/utils/auth.ts` - Document the auth utility
- `/docs readme` - Generate/update README.md
- `/docs api` - Generate API documentation
- `/docs UserService` - Document the UserService class
