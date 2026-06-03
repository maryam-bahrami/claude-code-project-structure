# Personal Claude Code Preferences

<!--
  This is an EXAMPLE file showing what to put in your personal CLAUDE.local.md
  
  To use this:
  1. Copy this file: cp CLAUDE.local.example.md CLAUDE.local.md
  2. Customize CLAUDE.local.md with your personal preferences
  3. Never commit CLAUDE.local.md to git (it's in .gitignore)
  
  CLAUDE.local.md is loaded alongside CLAUDE.md but takes precedence for local overrides.
  Use it for personal workflow notes, shortcuts, and preferences that don't apply to the team.
-->

## My Development Environment

**Machine**: MacBook Pro M2 / Windows 11 / Linux  
**Shell**: bash / zsh / fish  
**Terminal**: iTerm2 / Windows Terminal / Alacritty  
**Editor**: VS Code / Vim / JetBrains IDE

**Local paths**:
- Projects: `~/projects/` or `C:\Users\YourName\projects\`
- Tools: Custom scripts in `~/bin/`

---

## My Preferred Commands

### Development

```bash
# Start local development
npm run dev

# Run tests with watch mode
npm test -- --watch

# Build for local testing
npm run build:dev

# Check code before committing
npm run lint && npm test
```

### Git Workflow

```bash
# My branch naming: initials/type/description
git checkout -b jd/feat/add-login-page

# Quick commit workflow
git add . && git commit -m "feat: message" && git push

# Sync with main
git fetch origin && git rebase origin/main
```

### Database

```bash
# Connect to local database
psql -U myuser -d mydb

# Run migrations
npm run migrate:up

# Seed test data
npm run db:seed
```

---

## Personal Coding Preferences

### Style Choices

When you have flexibility, I prefer:

- **Quotes**: Single quotes `'` for strings (unless interpolation needed)
- **Semicolons**: Yes, always use them
- **Indentation**: 2 spaces (already in EditorConfig)
- **Line length**: 100 characters max
- **Comments**: Add them for complex logic, skip for obvious code

### Testing

- I like to see test coverage reports: `npm run test:coverage`
- Prefer integration tests over excessive mocking
- When writing tests, include edge cases I might miss

### Error Handling

- Prefer explicit error handling over silent failures
- Use descriptive error messages that help debugging
- Log errors with context (not just error.message)

---

## My Workflow Notes

### Before Starting Work

1. Check for updates: `git pull origin main`
2. Check CI status: `gh run list`
3. Review open PRs that might conflict: `gh pr list`

### Before Creating PR

1. Run full test suite: `npm test`
2. Run linter: `npm run lint`
3. Check for console.logs: `git diff | grep console.log`
4. Use `/review` command in Claude Code

### Deployment Checklist

- [ ] All tests passing locally
- [ ] No TODO or FIXME comments in changed files
- [ ] Updated relevant documentation
- [ ] Checked environment variables needed
- [ ] Database migrations tested
- [ ] Ran `/deploy` command in Claude Code

---

## Personal Shortcuts and Reminders

### Things I Often Forget

- API endpoint: `http://localhost:3000/api/v1`
- Test database: `testdb` (auto-created)
- Redis cache runs on port `6379`
- Feature flags checked via: `GET /api/feature-flags`

### Custom Scripts

```bash
# Quick reset of local environment
alias reset-local='docker-compose down -v && docker-compose up -d && npm run migrate:latest && npm run db:seed'

# Open PR for current branch
alias pr='gh pr create --web'

# Jump to project
alias cdp='cd ~/projects/my-main-project'
```

---

## Communication Preferences

### How I Like to Work with Claude

**Be concise**: I prefer short summaries over long explanations  
**Show, don't tell**: Code examples > descriptions  
**Ask when unsure**: Better to ask than guess wrong  
**Think security**: Always consider security implications

**Proactive help appreciated**:
- Catch potential bugs before I commit
- Suggest optimizations when obvious
- Flag security issues immediately

**Wait for my OK before**:
- Deleting files or code
- Force-pushing to remote
- Making large architectural changes
- Adding new dependencies

---

## Project-Specific Context

### Current Focus Areas

*Update this section as your priorities shift*

**This Sprint**:
- Working on authentication refactor (branch: `jd/feat/oauth-integration`)
- Focus: OAuth2 integration with existing session management
- Blockers: Waiting for design approval on login UI

**Known Issues I'm Tracking**:
- Slow test suite (need to optimize database fixtures)
- Flaky integration test in `auth.test.js` (investigating)

**Learning Goals**:
- Better understanding of OAuth2 flow
- Improve async/await patterns
- Optimize database queries

---

## Team Context (Not in Shared Docs)

### People

*Personal notes about working with teammates*

- **Sarah (Tech Lead)**: Prefers detailed PR descriptions, cares about performance
- **Mike (Backend)**: Ask him about database optimization
- **Lisa (Frontend)**: Great at React patterns, review UI code with her

### Unwritten Rules

*Things the team does but aren't documented*

- We demo on Fridays at 2pm (optional but encouraged)
- Post in #dev-team channel when you push to staging
- Don't merge PRs after 4pm on Friday
- Use 🚀 emoji in Slack when deploying

---

## External Tools & Access

*Reminder of what I have access to and where to find it*

### Services

- **GitHub**: My main account - `@myusername`
- **Jira**: Project key `PROJ` - https://company.atlassian.net
- **Slack**: #dev-team, #deploy-notifications, #incidents
- **AWS Console**: Dev environment access only
- **Datadog**: Read access to dashboards

### Credentials

*Never put actual credentials here - this is just location notes*

- AWS credentials: `~/.aws/credentials`
- GitHub token: `~/.github-token` (for CLI automation)
- MCP config: `.mcp.json` in project root (not committed)

---

## Personal Command Reference

### Commands I Created

I have a few local commands in `.claude/commands/` that aren't committed:

- `/my-daily` - My daily standup summary generator
- `/my-pr` - Creates PR with my preferred template
- `/my-debug` - My debugging workflow helper

*These are in .gitignore so only I have them*

---

## Experimentation Notes

### Things I'm Trying

*Temporary notes about experiments or new approaches*

- Testing new caching strategy for API calls
- Experimenting with GitHub Copilot alongside Claude Code
- Trying out Raycast scripts for quick project switching

### Ideas to Explore Later

- Automate changelog generation from commits
- Set up pre-commit hook for secret scanning
- Create custom skill for our specific API patterns
- Build agent for dependency update reviews

---

## Personal TODOs

*Not project tasks - personal improvement items*

- [ ] Read team's architecture decision records (ADRs)
- [ ] Set up better git aliases
- [ ] Learn more about our deployment pipeline
- [ ] Improve my TypeScript types knowledge
- [ ] Document the weird bug I found in the payment flow

---

## Notes for Future Me

### Things That Tripped Me Up

*So I don't make the same mistake twice*

- Remember to restart Redis after schema changes
- Environment variables need quotes in .env file if they contain spaces
- Test database auto-resets between test files
- Feature flags cached for 5 minutes, restart dev server to see changes

### Useful Debugging Commands

```bash
# Check what's running on port 3000
lsof -i :3000

# Clear all Docker volumes (nuclear option)
docker system prune -a --volumes

# Watch logs from all containers
docker-compose logs -f

# Check which Node version is active
node --version && which node
```

---

## Reflection and Feedback

### What's Working Well

*Positive patterns I want to maintain*

- Using `/review` before every PR has caught several bugs
- Claude's security suggestions have been helpful
- Slash commands save time on repetitive tasks

### What Could Be Better

*Areas for improvement in my workflow or Claude usage*

- Need to write better commit messages
- Should run tests more frequently while coding
- Could benefit from more granular commits

---

**Remember**: This file is just for me. It loads alongside `CLAUDE.md` and helps Claude understand my personal preferences and workflow. Keep it updated as my needs change.

**Pro tip**: Use this file to build up a personal knowledge base about the project that complements the team documentation.
