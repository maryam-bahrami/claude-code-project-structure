# Fix Issue Command

<!--
  Slash command: /fix-issue
  
  Purpose: Structured workflow for fixing bugs and addressing issues
  
  Ensures bugs are properly understood, fixed minimally, tested,
  and documented before marking as complete.
-->

## Usage

```
/fix-issue "User login fails on mobile browsers"
/fix-issue #123
/fix-issue Bug: Checkout button not clickable
```

**Arguments**:
- `$ARGUMENTS` should contain the issue description, issue number, or bug report
- Can be a GitHub issue number (#123), Jira ticket (PROJ-123), or plain text description

---

## Instructions for Claude

When the user invokes `/fix-issue`, follow this structured bug-fixing workflow:

### 1. Understand the Issue

Parse `$ARGUMENTS` to understand what needs to be fixed.

#### If Issue Number Provided

If `$ARGUMENTS` contains an issue reference like `#123` or `PROJ-123`:

```bash
# For GitHub issues (if gh CLI available)
gh issue view 123

# For Jira issues (if MCP Jira server configured)
# Use Jira MCP tools to fetch issue details
```

Extract from issue:
- Issue title and description
- Steps to reproduce
- Expected vs. actual behavior
- Affected environment (browser, OS, version)
- Error messages or stack traces
- Related issues or PRs

#### If Plain Text Description

If `$ARGUMENTS` is a text description, clarify if needed:
- What's the expected behavior?
- What's actually happening?
- How to reproduce?
- Any error messages?

**If information is insufficient**, ask the user:
```markdown
To fix this issue effectively, I need:

1. **Steps to reproduce**: How do I trigger this bug?
2. **Expected behavior**: What should happen?
3. **Actual behavior**: What's happening instead?
4. **Environment**: Browser/OS/version where it occurs?
5. **Error messages**: Any console errors or stack traces?

Please provide missing details, or I can start investigating with what we have.
```

### 2. Investigate

Locate the relevant code and understand the problem:

#### A. Find Related Files

Search for files likely involved:

```bash
# Search for relevant keywords from the issue
grep -r "login" --include="*.js" --include="*.jsx"
grep -r "checkout" --include="*.py"

# Find recently changed files in relevant areas
git log --oneline --name-only -20 | grep -i "auth\|login\|checkout"
```

#### B. Read Relevant Code

Read the files you identified:
- Understand the current implementation
- Look for obvious bugs or issues
- Check error handling
- Review related tests

#### C. Look for Patterns

Check if similar issues exist elsewhere:
- Same pattern in other files?
- Known issue in dependencies?
- Recent changes that might have caused it?

```bash
# Check recent commits
git log --oneline -20 --grep="login"

# Check blame for suspicious lines
git blame path/to/suspicious/file.js
```

#### D. Reproduce (if possible)

If you can run the code:
- Try to reproduce the bug
- Verify the error message matches
- Test edge cases
- Note exact conditions that trigger it

### 3. Develop a Fix

#### A. Plan the Fix

Before changing code, explain:
1. **Root cause**: What's causing the bug?
2. **Proposed fix**: What changes will fix it?
3. **Impact**: What else might be affected?
4. **Alternative approaches**: Are there other ways to fix it?

**Example**:
```markdown
## Root Cause

The login form doesn't preventDefault() on mobile, causing the page
to reload before the async login request completes.

## Proposed Fix

Add event.preventDefault() at the start of the handleLogin function
in src/components/LoginForm.jsx:42

## Impact

- Only affects login form behavior
- Should not break any existing functionality
- Needs testing on mobile Safari and Chrome

## Alternative

Could use <form onSubmit> instead of <button onClick>, which
handles preventDefault automatically. But current fix is smaller.
```

Wait for user approval if the fix is complex or risky.

#### B. Implement the Fix

Make **minimal changes** that fix the issue:
- Fix the bug, don't refactor unrelated code
- Keep changes focused and reviewable
- Add comments if the fix is non-obvious
- Follow project coding standards (from CLAUDE.md)

**Principles**:
- ✅ Fix the bug with minimal changes
- ✅ Make code clearer if it helps prevent similar bugs
- ❌ Don't refactor unrelated code
- ❌ Don't add features or optimizations unrelated to the fix
- ❌ Don't change formatting in unrelated files

#### C. Add or Update Tests

**Always add tests** for the bug fix:

```javascript
// Test the specific bug that was fixed
test('login form prevents page reload on submit', () => {
  const mockEvent = { preventDefault: jest.fn() };
  const { getByRole } = render(<LoginForm />);
  
  fireEvent.click(getByRole('button', { name: 'Login' }));
  
  expect(mockEvent.preventDefault).toHaveBeenCalled();
});
```

**Test requirements**:
- Test that reproduces the original bug (should pass after fix)
- Test edge cases related to the bug
- Ensure existing tests still pass

### 4. Verify the Fix

Before declaring victory:

#### A. Run Tests

```bash
# Run full test suite
npm test

# Run specific test file
npm test -- path/to/test/file
```

**Requirements**:
- All existing tests still pass
- New tests pass
- No unexpected failures

#### B. Check for Side Effects

Verify the fix doesn't break related functionality:
- Read code that calls the fixed function
- Check for similar patterns elsewhere
- Consider edge cases

#### C. Manual Testing (if applicable)

If you can run the application:
- Test the specific bug is fixed
- Test related functionality still works
- Test on mentioned environments (mobile, specific browsers)

### 5. Document the Fix

#### A. Create Clear Commit Message

```bash
git add [affected files]
git commit -m "$(cat <<'EOF'
fix: prevent login form page reload on mobile

The login form wasn't calling preventDefault() on the submit event,
causing mobile browsers to reload the page before the async login
request completed.

Added preventDefault() call and test coverage for submit behavior.

Fixes #123

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>
EOF
)"
```

**Commit message format**:
```
<type>: <short description>

[optional body explaining why the change was needed]

[optional footer with references]
```

#### B. Update Issue/Ticket

If this was from an issue tracker, update it:
- Comment with explanation of fix
- Link to commit or PR
- Request testing if needed
- Close issue (or leave open pending verification)

### 6. Summary Report

Provide a summary for the user:

```markdown
## Issue Fixed: [Issue Title]

### Problem
[Brief description of the bug and its impact]

### Root Cause
[What was causing the bug]

### Solution
[What was changed to fix it]

**Files changed**:
- `src/components/LoginForm.jsx` - Added preventDefault() call
- `src/components/LoginForm.test.jsx` - Added test for submit behavior

### Testing
- [x] All existing tests pass
- [x] Added new test for bug scenario
- [x] Manually tested on mobile browsers

### Next Steps
- [ ] Create PR for review
- [ ] Test in staging environment
- [ ] Verify fix in production after deploy

---

**Commit**: [commit hash]
**Branch**: [branch name]
**Ready for**: Review and PR
```

---

## Examples

### Example 1: Simple Bug Fix

```
User: /fix-issue "Date picker shows wrong month"

Claude:
Let me investigate the date picker issue.

[searches for date picker code]
[reads DatePicker.jsx]
[identifies the bug - off-by-one error in month index]

## Root Cause

JavaScript Date months are 0-indexed (0 = January), but the component
was displaying `month + 1`, making January show as February.

## Proposed Fix

Change line 34 in DatePicker.jsx from:
```js
setDisplayMonth(currentDate.getMonth() + 1)
```

to:
```js
setDisplayMonth(currentDate.getMonth())
```

Should I proceed with this fix?

User: Yes

Claude:
[implements fix]
[adds test]
[commits]

## Issue Fixed: Date picker shows wrong month

### Problem
Date picker displayed February when January was selected due to
incorrect month index handling.

### Solution
Removed incorrect +1 offset in month display logic.

**Files changed**:
- `src/components/DatePicker.jsx` - Fixed month index
- `src/components/DatePicker.test.jsx` - Added regression test

### Testing
- [x] All tests pass (23 tests)
- [x] Added test verifying correct month display
- [x] Checked all month boundaries (Dec-Jan, leap years)

**Ready for review**
```

### Example 2: Complex Investigation

```
User: /fix-issue #456

Claude:
[fetches GitHub issue #456]

Issue #456: "API returns 500 error for some user IDs"

Let me investigate this issue.

[searches for API endpoint code]
[reads error logs]
[identifies pattern - happens with user IDs > 2^31]

## Root Cause

The database column `user_id` is defined as INT (32-bit), but the
application is generating 64-bit IDs. When IDs exceed 2^31, they
overflow and cause database errors.

## Proposed Fix

**Option 1** (Recommended): Migrate `user_id` column to BIGINT
- Pros: Fixes root cause, prevents future issues
- Cons: Requires database migration

**Option 2**: Validate IDs before queries
- Pros: Quick fix, no migration
- Cons: Doesn't fix root cause, will eventually fail

I recommend Option 1. This requires:
1. Creating a migration to alter the column type
2. Testing on staging database first
3. Planning rollout to avoid downtime

Should I proceed with Option 1, or do you prefer Option 2?

User: Option 1, but let's test on staging first

Claude:
[creates migration file]
[adds validation to prevent future issues]
[writes tests]
[creates deployment plan]

## Issue Fixed: API 500 errors for large user IDs

### Problem
Database integer overflow when user IDs exceeded 32-bit max value,
causing 500 errors on API calls.

### Root Cause
`user_id` column defined as INT (32-bit) but application generates
BIGINT (64-bit) IDs.

### Solution
- Created migration to change `user_id` to BIGINT
- Added validation to prevent ID overflow
- Updated tests to cover large ID values

**Files changed**:
- `migrations/002_bigint_user_ids.sql` - Column type migration
- `src/models/user.js` - ID validation
- `test/models/user.test.js` - Large ID test cases

### Testing
- [x] Migration tested on local database
- [x] All tests pass with new column type
- [x] Validated with ID values > 2^31

### Next Steps
- [ ] Apply migration to staging database
- [ ] Test on staging for 24 hours
- [ ] Schedule production migration (low-traffic window)
- [ ] Monitor for issues after deploy

---

**Migration command**: `npm run migrate:up`
**Rollback command**: `npm run migrate:down`
**Estimated downtime**: < 5 seconds (non-blocking migration)
```

---

## Notes for Claude

- **Understand before fixing**: Don't guess, investigate thoroughly
- **Minimal changes**: Fix the bug, don't rewrite unrelated code
- **Always add tests**: Prevent regression of the same bug
- **Document the why**: Explain root cause, not just what changed
- **Verify thoroughly**: Run tests, check side effects, test manually
- **Consider impact**: Especially for production-critical code
- **Ask if unsure**: Better to clarify than fix the wrong thing

---

## Integration with Other Commands

- Use `/review` after fixing to ensure quality
- Use `/deploy` before pushing fix to production
- Chain with Agent tool for complex investigations:
  ```
  Agent({
    subagent_type: "general-purpose",
    prompt: "Investigate root cause of bug: [description]"
  })
  ```

---

**This command provides structure to bug fixing and prevents incomplete fixes.**
