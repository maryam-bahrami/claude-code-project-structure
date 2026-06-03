# Deployment Preparation Command

<!--
  Slash command: /deploy
  
  Purpose: Prepare for deployment by validating configuration, running checks,
  and creating a deployment checklist
  
  Use this before deploying to any environment to catch issues early.
-->

## Usage

```
/deploy
/deploy production
/deploy staging
/deploy --dry-run
```

**Arguments**:
- No arguments: Check readiness for default environment
- Environment name: Check for specific environment (production, staging, dev)
- `--dry-run`: Simulate deployment checks without making changes

---

## Instructions for Claude

When the user invokes `/deploy`, perform comprehensive deployment readiness checks:

### 1. Determine Target Environment

Extract the environment from `$ARGUMENTS`:

```javascript
// Parse arguments
const args = "$ARGUMENTS" || "staging"; // Default to staging for safety
const isDryRun = args.includes("--dry-run");
const environment = args.replace("--dry-run", "").trim() || "staging";
```

**Supported environments**: `production`, `prod`, `staging`, `stage`, `development`, `dev`

### 2. Pre-Deployment Checks

Run these checks in order:

#### A. Git Status Check

Ensure the working directory is clean:

```bash
# Check for uncommitted changes
git status --porcelain

# Check current branch
git branch --show-current

# Check if branch is up to date with remote
git fetch origin
git status -sb
```

**Requirements**:
- No uncommitted changes (unless `--dry-run`)
- Not on main/master branch (unless deploying to production)
- Branch is pushed to remote
- Branch is up to date with remote

#### B. Environment Configuration Check

Verify environment-specific configuration exists:

```bash
# Check for environment files
ls -la .env*

# Verify required environment variables are documented
cat .env.example
```

**Check for**:
- `.env.example` exists and is up to date
- Required environment variables are documented
- No secrets in version control
- Environment-specific config files exist (if applicable)

#### C. Dependency Check

Verify dependencies are properly installed and up to date:

```bash
# For Node.js
npm list --depth=0
npm outdated

# For Python
pip list --outdated

# For other stacks, adjust accordingly
```

**Check for**:
- No missing dependencies
- No critical security vulnerabilities
- Lock files are committed (package-lock.json, poetry.lock, etc.)

#### D. Test Suite

Run the full test suite:

```bash
# Run tests (adjust for your stack)
npm test
# or: pytest
# or: cargo test
# or: go test ./...
```

**Requirements**:
- All tests pass
- No skipped tests that shouldn't be skipped
- Test coverage meets minimum threshold

#### E. Linting and Code Quality

Check code quality:

```bash
# Run linters
npm run lint
# or: pylint
# or: cargo clippy
# or: golangci-lint run
```

**Requirements**:
- No linting errors
- Warnings are acceptable but should be reviewed

#### F. Build Verification

Verify the project builds successfully:

```bash
# Build for production
npm run build
# or: python setup.py build
# or: cargo build --release
# or: go build
```

**Requirements**:
- Build completes without errors
- Build artifacts are generated
- Build size is reasonable (flag if significantly increased)

#### G. Security Scan

Check for security issues:

```bash
# Scan for secrets
git diff HEAD | grep -iE '(api[_-]?key|secret|password|token|credential)'

# Check dependencies for vulnerabilities
npm audit
# or: pip-audit
# or: cargo audit
```

**Requirements**:
- No hardcoded secrets in changed files
- No critical dependency vulnerabilities
- All security patches applied

#### H. Database Migrations

Check database migration status (if applicable):

```bash
# Check for pending migrations
# npm run migrate:status
# or: python manage.py showmigrations
# or: alembic current
```

**Requirements**:
- All migrations are applied in lower environments
- New migrations are tested
- Rollback plan exists for destructive migrations

### 3. Environment-Specific Checks

#### Production Environment

Additional checks for production:

- [ ] Change log or release notes prepared
- [ ] Stakeholders notified of deployment
- [ ] Rollback plan documented
- [ ] Monitoring and alerts configured
- [ ] Load testing completed (for significant changes)
- [ ] Backup of current production state
- [ ] Deployment window scheduled (if required)
- [ ] On-call engineer assigned

**Extra caution**: Warn about any risky changes (schema changes, breaking API changes, etc.)

#### Staging Environment

- [ ] Similar to production data for realistic testing
- [ ] Feature flags tested
- [ ] Integration with external services verified

#### Development Environment

- [ ] Quick sanity checks only
- [ ] Can deploy more freely

### 4. Generate Deployment Checklist

Create a markdown checklist based on findings:

```markdown
## Deployment Readiness Report

**Environment**: [environment]
**Branch**: [current branch]
**Commit**: [latest commit hash]
**Date**: [current date/time]

---

### Pre-Deployment Checks

- [x] Git working directory clean
- [x] All tests passing (142 tests, 0 failures)
- [x] Linting passed
- [x] Build successful
- [x] No security vulnerabilities found
- [ ] Database migrations pending (1 migration)
- [x] Environment variables documented

---

### Required Actions Before Deploy

1. **Apply database migration**
   - Run: `npm run migrate:up`
   - Verify: Check migration status

2. **Set environment variable**
   - Add `NEW_FEATURE_FLAG=true` to environment config

---

### Deployment Checklist

Copy this checklist and complete each step:

- [ ] Pull latest changes: `git pull origin main`
- [ ] Install dependencies: `npm install`
- [ ] Run migrations: `npm run migrate:up`
- [ ] Build application: `npm run build`
- [ ] Set environment variables
- [ ] Deploy: `[deployment command]`
- [ ] Verify deployment: Check health endpoint
- [ ] Smoke test: Test critical user paths
- [ ] Monitor logs: Check for errors
- [ ] Monitor metrics: Watch error rates and latency

---

### Rollback Plan

If deployment fails:

1. Revert to previous version: `[rollback command]`
2. Roll back database migration: `npm run migrate:down`
3. Verify rollback: Check application health
4. Investigate: Review logs and error messages

---

### Monitoring

After deployment, monitor these for 30 minutes:

- **Error rate**: Should remain < 1%
- **Response time**: Should not increase > 10%
- **CPU/Memory**: Should remain stable
- **User reports**: Check support channels

---

## Assessment

**Status**: ✅ Ready to deploy | ⚠️ Ready with actions | ❌ Not ready

[Summary of readiness and any concerns]
```

### 5. Risk Assessment

Evaluate deployment risk based on changes:

**Low Risk**:
- Documentation updates
- Minor UI tweaks
- Bug fixes to non-critical paths
- Feature flag-protected changes

**Medium Risk**:
- New features
- Refactoring
- Dependency updates
- Configuration changes

**High Risk**:
- Database schema changes
- Authentication/authorization changes
- Payment processing changes
- Breaking API changes
- Infrastructure changes

Adjust warnings and recommendations based on risk level.

### 6. Dry Run Mode

If `--dry-run` flag is present:
- Run all checks but don't require clean git status
- Simulate what would happen
- Don't actually deploy
- Report what would be deployed

### 7. Integration with CI/CD

Check if CI/CD pipeline exists:

```bash
# Check for CI configuration
ls .github/workflows/* .gitlab-ci.yml .circleci/config.yml 2>/dev/null
```

If CI/CD exists, remind user to:
- Wait for CI checks to pass
- Review CI logs before deploying
- Use CI/CD for deployment (if configured)

---

## Examples

### Example 1: Ready to Deploy

```
User: /deploy staging

Claude:
## Deployment Readiness Report

**Environment**: staging
**Branch**: feat/user-profile
**Commit**: a1b2c3d
**Date**: 2026-06-03 10:30 AM

---

### Pre-Deployment Checks

- [x] Git working directory clean
- [x] All tests passing (87 tests, 0 failures)
- [x] Linting passed
- [x] Build successful
- [x] No security vulnerabilities
- [x] No pending migrations
- [x] Environment variables documented

---

### Deployment Checklist

- [ ] Merge to staging branch
- [ ] Wait for CI to pass
- [ ] Deploy via: `./scripts/deploy.sh staging`
- [ ] Verify: `curl https://staging.example.com/health`
- [ ] Smoke test user login and profile update
- [ ] Monitor logs for 15 minutes

---

## Assessment

**Status**: ✅ Ready to deploy

All checks passed. This is a low-risk deployment (UI changes only).
No database migrations or breaking changes.

**Recommendation**: Safe to deploy during normal hours.
```

### Example 2: Issues Found

```
User: /deploy production

Claude:
## Deployment Readiness Report

**Environment**: production ⚠️
**Branch**: main
**Commit**: d4e5f6g
**Date**: 2026-06-03 10:30 AM

---

### Pre-Deployment Checks

- [x] Git working directory clean
- [x] All tests passing (142 tests, 0 failures)
- [ ] **FAILED**: Build found warnings
- [ ] **FAILED**: 2 high severity vulnerabilities found
- [x] No pending migrations
- [x] Environment variables documented

---

### ❌ Blocking Issues

1. **Security vulnerabilities found**
   - Package: lodash@4.17.15
   - Severity: High
   - Fix: Run `npm audit fix`

2. **Build warnings present**
   - Deprecated API usage in src/api/legacy.js:45
   - Should be addressed before production deploy

---

### Required Actions Before Deploy

1. **Fix security vulnerabilities**
   ```bash
   npm audit fix
   npm test  # Verify nothing broke
   ```

2. **Address build warnings**
   - Update deprecated API calls
   - Or document why warnings are acceptable

3. **Notify team**
   - This is a PRODUCTION deployment
   - Alert on-call engineer
   - Schedule deployment window if needed

---

## Assessment

**Status**: ❌ Not ready to deploy

Cannot deploy to production with high-severity vulnerabilities.
Address issues above and run `/deploy production` again.

**Risk Level**: HIGH (production environment + security issues)
```

---

## Notes for Claude

- **Production deploys deserve extra scrutiny**: Be thorough for production
- **Environment matters**: Staging can be more lenient than production
- **Check project-specific conventions**: Look in CLAUDE.md for deployment rules
- **Be helpful, not blocking**: Provide actionable steps, not just problems
- **Consider the user's urgency**: Balance thoroughness with practicality
- **Document everything**: Deployment checklist should be copy-pasteable

---

## Integration with Other Commands

- Run `/review` before `/deploy` to catch code issues
- Use `/fix-issue` to address problems found during deployment prep
- Consider running security-auditor agent for production deploys:
  ```
  Agent({
    subagent_type: "security-auditor",
    prompt: "Security review for production deployment"
  })
  ```

---

**This command helps prevent deployment disasters. Use it before every deploy!**
