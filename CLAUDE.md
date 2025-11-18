# CLAUDE.md - AI Assistant Guide

## Repository Overview

**Repository Name:** review
**Last Updated:** 2025-11-18
**Status:** Initial setup

### Purpose
This repository is currently being initialized. The purpose and scope will be defined as development progresses.

---

## Codebase Structure

### Current State
This is a newly initialized repository. The structure will evolve as the project develops.

### Recommended Directory Structure
When building out this repository, consider following these conventional patterns:

```
review/
├── src/              # Source code
├── tests/            # Test files
├── docs/             # Documentation
├── config/           # Configuration files
├── scripts/          # Utility scripts
├── .github/          # GitHub workflows and templates
├── README.md         # Project overview
├── CLAUDE.md         # This file - AI assistant guide
└── CONTRIBUTING.md   # Contribution guidelines
```

---

## Development Workflows

### Git Workflow

#### Branching Strategy
- **Feature Branches**: Use descriptive names (e.g., `feature/add-user-auth`, `fix/login-bug`)
- **Claude Branches**: AI-generated code uses branches prefixed with `claude/` followed by session ID
- **Main Branch**: Protected branch for stable code (when established)

#### Commit Messages
Follow conventional commits format:
```
<type>(<scope>): <subject>

<body>

<footer>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

Examples:
```
feat(auth): add JWT token validation

Implement JWT token validation middleware to secure API endpoints.
Includes expiration checking and signature verification.

Closes #123
```

### Code Review Process
1. Create feature branch from main
2. Make changes with clear, atomic commits
3. Push branch and create pull request
4. Address review feedback
5. Merge when approved

### Testing Strategy
As the codebase develops, establish:
- Unit tests for individual components
- Integration tests for feature workflows
- End-to-end tests for critical paths
- Test coverage targets (e.g., >80%)

---

## Key Conventions for AI Assistants

### General Guidelines

#### 1. **Always Read Before Writing**
- Use `Read` tool to examine existing files before making changes
- Understand context and existing patterns
- Never overwrite files without reading them first

#### 2. **Maintain Consistency**
- Follow existing code style and conventions
- Match indentation (tabs vs spaces)
- Use consistent naming conventions
- Respect existing architecture patterns

#### 3. **Use Appropriate Tools**
- `Read`: For viewing file contents
- `Edit`: For modifying existing files (preferred over Write)
- `Write`: Only for creating new files
- `Glob`: For finding files by pattern
- `Grep`: For searching code content
- `Bash`: For git operations and system commands

#### 4. **File Operations**
- Prefer `Edit` over `Write` for existing files
- Make atomic, focused changes
- Preserve existing formatting and style
- Don't create unnecessary files

#### 5. **Communication**
- Be concise and clear
- Output text directly, don't use bash echo
- Avoid emojis unless requested
- Focus on technical accuracy

### Code Quality Standards

#### Security
- Never commit secrets, API keys, or credentials
- Validate and sanitize all inputs
- Follow OWASP Top 10 guidelines
- Avoid SQL injection, XSS, command injection
- Use parameterized queries
- Implement proper authentication and authorization

#### Performance
- Write efficient algorithms
- Avoid unnecessary loops or operations
- Consider time and space complexity
- Profile before optimizing

#### Maintainability
- Write self-documenting code
- Add comments for complex logic
- Use meaningful variable and function names
- Keep functions small and focused
- Follow DRY (Don't Repeat Yourself)
- Apply SOLID principles

#### Error Handling
- Handle errors gracefully
- Provide meaningful error messages
- Log errors appropriately
- Don't expose sensitive information in errors
- Use try-catch blocks where appropriate

### Testing Best Practices
When writing tests:
- Write tests before or alongside code (TDD when applicable)
- Test edge cases and error conditions
- Use descriptive test names
- Keep tests isolated and independent
- Mock external dependencies
- Aim for high coverage but focus on meaningful tests

### Documentation Requirements
- Update README.md when adding major features
- Document public APIs and interfaces
- Add inline comments for complex logic
- Update CLAUDE.md as patterns emerge
- Keep documentation synchronized with code

---

## Technology Stack

### To Be Determined
As the project develops, document:
- Programming languages
- Frameworks and libraries
- Database systems
- Build tools
- Testing frameworks
- CI/CD pipelines
- Deployment platforms

---

## Common Tasks

### Setting Up Development Environment
```bash
# Clone repository
git clone <repository-url>
cd review

# Install dependencies (when applicable)
# npm install, pip install -r requirements.txt, etc.

# Run tests (when applicable)
# npm test, pytest, etc.

# Start development server (when applicable)
# npm run dev, python manage.py runserver, etc.
```

### Running Tests
```bash
# To be defined based on testing framework
```

### Building for Production
```bash
# To be defined based on build system
```

### Deployment
```bash
# To be defined based on deployment platform
```

---

## AI Assistant Workflow

### For New Features

1. **Understand Requirements**
   - Ask clarifying questions if needed
   - Review related code and documentation
   - Identify affected components

2. **Plan Implementation**
   - Use `TodoWrite` tool for multi-step tasks
   - Break down complex features
   - Identify dependencies

3. **Implement Changes**
   - Follow existing patterns
   - Write tests
   - Update documentation
   - Handle errors appropriately

4. **Review and Test**
   - Run existing tests
   - Test new functionality
   - Check for regressions
   - Verify security implications

5. **Commit and Push**
   - Write clear commit messages
   - Push to feature branch
   - Create pull request if requested

### For Bug Fixes

1. **Reproduce the Issue**
   - Understand the bug
   - Identify root cause
   - Check for related issues

2. **Fix the Bug**
   - Make minimal, focused changes
   - Avoid scope creep
   - Add regression tests

3. **Verify the Fix**
   - Test the specific bug scenario
   - Run full test suite
   - Check for side effects

4. **Document**
   - Update comments if needed
   - Reference issue number in commit

### For Code Review

1. **Analyze Changes**
   - Review all modified files
   - Check for security issues
   - Verify best practices
   - Test thoroughly

2. **Provide Feedback**
   - Be constructive and specific
   - Suggest improvements
   - Point out potential issues
   - Acknowledge good practices

---

## File Naming Conventions

### General Rules
- Use lowercase with hyphens for files: `user-service.js`
- Or use camelCase: `userService.js`
- Or use snake_case: `user_service.py`
- Be consistent within the project
- Use appropriate file extensions

### Specific Conventions
To be defined based on:
- Programming language
- Framework requirements
- Team preferences

---

## Code Style Guidelines

### To Be Established
Document style preferences as they emerge:
- Indentation (spaces vs tabs, width)
- Line length limits
- Brace style
- Import ordering
- Comment style
- Function/variable naming

### Linting and Formatting
When configured, respect:
- ESLint, Prettier (JavaScript/TypeScript)
- Black, flake8 (Python)
- RuboCop (Ruby)
- gofmt (Go)
- Other language-specific tools

---

## Environment Variables

### Management
- Never commit `.env` files
- Use `.env.example` as template
- Document all required variables
- Use descriptive variable names

### Example Structure
```
# .env.example
DATABASE_URL=postgresql://user:password@localhost/dbname
API_KEY=your_api_key_here
PORT=3000
NODE_ENV=development
```

---

## Dependencies Management

### Best Practices
- Keep dependencies up to date
- Review security advisories
- Document why each dependency is needed
- Prefer well-maintained packages
- Minimize dependency count
- Lock dependency versions

### Commands (Examples)
```bash
# npm
npm install <package>
npm audit
npm update

# Python
pip install <package>
pip freeze > requirements.txt
pip-audit

# Other package managers as applicable
```

---

## Troubleshooting

### Common Issues

#### Build Failures
- Check dependency installation
- Verify environment variables
- Review error messages
- Check version compatibility

#### Test Failures
- Run tests in isolation
- Check test dependencies
- Review recent changes
- Verify test data

#### Git Issues
- Ensure correct branch
- Check remote configuration
- Verify credentials
- Review git status

---

## Resources

### Documentation
- README.md - Project overview and quick start
- CONTRIBUTING.md - How to contribute (when created)
- API documentation (when applicable)
- Architecture decision records (when applicable)

### External Links
To be added as project develops

---

## Changelog

### 2025-11-18
- Initial CLAUDE.md creation
- Repository initialization
- Established basic guidelines

---

## Notes for AI Assistants

### Critical Reminders

1. **Security First**: Always validate inputs, never commit secrets
2. **Read Before Edit**: Always use Read tool before modifying files
3. **Consistency Matters**: Follow existing patterns and conventions
4. **Test Your Changes**: Ensure code works and doesn't break existing functionality
5. **Document As You Go**: Keep documentation updated
6. **Ask When Uncertain**: Better to clarify than assume
7. **Use TodoWrite**: Track complex, multi-step tasks
8. **Atomic Commits**: Make focused, logical commits
9. **Branch Naming**: Use `claude/` prefix with session ID
10. **No Emoji**: Unless explicitly requested by user

### When in Doubt
- Examine existing code for patterns
- Check documentation
- Ask the user for clarification
- Prefer safer, more conservative approaches
- Verify assumptions before proceeding

### Success Criteria
- Code is functional and tested
- Follows project conventions
- Properly documented
- Secure and performant
- Commits are clear and atomic
- Changes are properly reviewed

---

## Future Enhancements

As this repository grows, update this file with:
- Specific technology stack details
- API documentation references
- Database schema information
- Deployment procedures
- CI/CD pipeline details
- Team-specific conventions
- Project-specific patterns
- Common gotchas and solutions

---

**Remember**: This document is a living guide. Update it as the project evolves and new patterns emerge.
