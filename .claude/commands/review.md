# Code Review Command

<!--
  Slash command: /review
  
  Purpose: Perform a comprehensive code review on changed files
  
  This command helps ensure code quality, security, and best practices
  before creating a pull request or merging changes.
-->

## Usage

```
/review
/review --strict
/review path/to/specific/file.js
```

**Arguments**:
- No arguments: Review all changed files (git diff)
- `--strict`: Apply stricter review criteria
- File path: Review specific file even if unchanged

---

## Instructions for Claude

When the user invokes `/review`, follow this comprehensive code review workflow:

### 1. Identify Changed Files

First, determine what needs to be reviewed:

```bash
# Check git status for changed files
git status --short

# Get detailed diff of changes
git diff HEAD

# For staged changes only
git diff --cached
```

If the user provided a specific file path in `$ARGUMENTS`, focus on that file instead.

### 2. Review Categories

Analyze the code across these dimensions:

#### A. Code Quality
- **Readability**: Is the code clear and easy to understand?
- **Maintainability**: Is it structured for future changes?
- **Simplicity**: Can it be simplified without losing functionality?
- **Naming**: Are variables, functions, and classes well-named?
- **Comments**: Are comments helpful? Are there unnecessary comments?

#### B. Functionality
- **Correctness**: Does the code do what it's supposed to?
- **Edge cases**: Are edge cases and error conditions handled?
- **Logic errors**: Are there potential bugs or logic mistakes?
- **Performance**: Are there obvious performance issues?

#### C. Security
- **Input validation**: Are user inputs validated and sanitized?
- **SQL injection**: Check for SQL injection vulnerabilities
- **XSS**: Check for cross-site scripting vulnerabilities
- **Secrets**: Are there any hardcoded secrets or credentials?
- **Authentication/Authorization**: Are access controls properly implemented?

#### D. Testing
- **Test coverage**: Are there tests for the new/changed code?
- **Test quality**: Are tests meaningful and not just for coverage?
- **Edge cases**: Do tests cover edge cases and error conditions?
- **Mocks**: Is mocking used appropriately (not excessively)?

#### E. Best Practices
- **Design patterns**: Are appropriate patterns used?
- **DRY principle**: Is there code duplication?
- **SOLID principles**: Does it follow good OOP practices?
- **Error handling**: Are errors handled gracefully?
- **Logging**: Is there appropriate logging?

#### F. Project Standards
- **Conventions**: Does it follow project coding conventions (from CLAUDE.md)?
- **Style**: Does it match the existing code style?
- **Documentation**: Is necessary documentation updated?
- **Dependencies**: Are new dependencies necessary and appropriate?

### 3. Review Process

For each changed file:

1. **Read the entire file** to understand context
2. **Analyze the changes** against the categories above
3. **Note specific issues** with file:line references
4. **Suggest improvements** with example code when helpful
5. **Identify critical issues** that must be fixed vs. nice-to-haves

### 4. Generate Review Report

Provide a structured review report:

```markdown
## Code Review Summary

**Files reviewed**: [count] files
**Critical issues**: [count]
**Suggestions**: [count]

---

### Critical Issues (Must Fix)

1. **[File:Line]** - [Issue description]
   - Problem: [Explain the issue]
   - Impact: [What could go wrong]
   - Fix: [How to fix it]

### Suggestions (Should Consider)

1. **[File:Line]** - [Suggestion]
   - Current: [What it does now]
   - Suggested: [What it could do]
   - Benefit: [Why this is better]

### Positive Observations

- [Good patterns or practices worth calling out]

---

## Overall Assessment

[Summary of code quality and readiness for merge]

**Recommendation**: ✅ Approve | ⚠️  Approve with changes | ❌ Request changes
```

### 5. Special Modes

#### Strict Mode (`--strict`)

When `$ARGUMENTS` contains `--strict`:
- Apply stricter criteria
- Flag more potential issues
- Require test coverage for all changes
- Check for documentation updates
- Validate commit messages follow conventions

#### Quick Mode (default)

Focus on:
- Critical bugs and security issues
- Obvious code quality problems
- Missing tests for new features
- Major convention violations

### 6. Review Output Format

Use file:line references for all issues:
```
src/auth/login.js:42 - Missing input validation on password field
src/api/users.js:105 - SQL injection vulnerability in query construction
test/auth.test.js:0 - No tests for new login error handling
```

### 7. Exit Criteria

Before finishing the review, ensure you've:
- [ ] Reviewed all changed files (or specified file)
- [ ] Checked for security vulnerabilities
- [ ] Verified test coverage exists
- [ ] Noted any critical issues
- [ ] Provided actionable feedback
- [ ] Given an overall assessment

---

## Examples

### Example 1: Clean PR Review

```
User: /review

Claude:
## Code Review Summary

**Files reviewed**: 3 files
**Critical issues**: 0
**Suggestions**: 2

---

### Suggestions (Should Consider)

1. **src/utils/format.js:15** - Consider adding JSDoc
   - Current: Function lacks documentation
   - Suggested: Add JSDoc with param types and return value
   - Benefit: Better IDE autocomplete and team understanding

2. **src/api/endpoint.js:42** - Possible performance improvement
   - Current: O(n²) loop for matching
   - Suggested: Use Map for O(1) lookups
   - Benefit: Better performance with large datasets

### Positive Observations

- Excellent test coverage (95%+)
- Clean separation of concerns
- Good error handling throughout

---

## Overall Assessment

Code is well-written, tested, and follows project conventions. The suggestions
above are minor optimizations, not blockers.

**Recommendation**: ✅ Approve
```

### Example 2: Issues Found

```
User: /review --strict

Claude:
## Code Review Summary

**Files reviewed**: 5 files
**Critical issues**: 2
**Suggestions**: 4

---

### Critical Issues (Must Fix)

1. **src/auth/verify.js:28** - SQL injection vulnerability
   - Problem: User input directly concatenated into SQL query
   - Impact: Attacker could execute arbitrary SQL
   - Fix: Use parameterized queries or an ORM

2. **src/config/keys.js:5** - Hardcoded API secret
   - Problem: `API_SECRET = "sk_live_abc123"` committed to code
   - Impact: Secret exposed in version control
   - Fix: Move to environment variable, rotate the key

### Suggestions (Should Consider)

1. **src/api/users.js:100** - Missing error handling
2. **test/auth.test.js** - No tests for new password reset flow
3. **src/utils/validate.js:45** - Consider using a validation library
4. **README.md** - Update with new environment variables

---

## Overall Assessment

Found critical security vulnerabilities that must be fixed before merging.
Tests are missing for the new password reset feature.

**Recommendation**: ❌ Request changes
```

---

## Notes for Claude

- **Be thorough but not pedantic**: Focus on meaningful issues, not nitpicks
- **Provide context**: Explain WHY something is an issue, not just WHAT
- **Be constructive**: Suggest solutions, not just problems
- **Reference project standards**: Check CLAUDE.md for project-specific rules
- **Use appropriate severity**: Critical vs. suggestion makes a big difference
- **Consider team style**: Match the existing codebase patterns
- **Highlight good practices**: Positive feedback motivates good work

---

## Integration with Other Commands

- Run `/review` before `/deploy` to catch issues early
- Use `/fix-issue` to address specific problems found in review
- Combine with security-auditor agent for deeper security analysis:
  ```
  Agent({
    subagent_type: "security-auditor",
    prompt: "Review changed files for security issues"
  })
  ```

---

**This command helps maintain code quality across the team. Use it liberally!**
