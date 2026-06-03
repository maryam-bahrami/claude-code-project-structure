# Claude Code Quick Reference

A cheat sheet for using the files in this repository.

## 📁 File Purpose Overview

| File | Purpose | Committed to Git? |
|------|---------|------------------|
| `CLAUDE.md` | Project documentation loaded every session | ✅ Yes |
| `CLAUDE.local.md` | Personal preferences (copy from .example) | ❌ No |
| `.mcp.json` | MCP server credentials (copy from .example) | ❌ No |
| `.claude/settings.json` | Team-wide settings and permissions | ✅ Yes |
| `.claude/settings.local.json` | Personal settings (copy from .example) | ❌ No |
| `.claude/commands/*.md` | Reusable slash commands | ✅ Yes |
| `.claude/skills/*/SKILL.md` | Domain knowledge modules | ✅ Yes |
| `.claude/agents/*.md` | Specialized sub-agents | ✅ Yes |

## 🎯 Slash Commands

### `/review`
**Purpose**: Code review workflow  
**Usage**: 
```
/review
/review --strict
/review path/to/file.js
```
**What it does**:
- Reviews changed files for quality, security, tests
- Provides structured feedback
- Suggests improvements

### `/deploy`
**Purpose**: Deployment preparation checklist  
**Usage**:
```
/deploy
/deploy production
/deploy staging --dry-run
```
**What it does**:
- Runs pre-deployment checks
- Verifies tests pass
- Creates deployment checklist
- Assesses deployment risk

### `/fix-issue`
**Purpose**: Structured bug fixing workflow  
**Usage**:
```
/fix-issue "Bug description"
/fix-issue #123
```
**What it does**:
- Investigates the issue
- Proposes a fix
- Makes minimal changes
- Adds tests
- Documents the fix

## 🤖 Agents

### code-reviewer
**Purpose**: Comprehensive code quality review  
**When to use**: Before creating PR, for independent review  
**Invoke**:
```javascript
Agent({
  subagent_type: "code-reviewer",
  description: "Independent code review",
  prompt: "Review all changed files for code quality"
})
```

### security-auditor
**Purpose**: Security vulnerability scanning  
**When to use**: Before production deploy, security reviews  
**Invoke**:
```javascript
Agent({
  subagent_type: "security-auditor",
  description: "Security audit",
  prompt: "Perform security audit of changed files"
})
```

## 🎓 Skills

### testing-patterns
**Purpose**: Testing best practices and patterns  
**When loaded**: Automatically when writing or reviewing tests  
**Covers**:
- Unit test patterns
- Integration testing
- Mocking strategies
- Test naming conventions
- Edge case handling

## ⚙️ Configuration

### settings.json Structure

```json
{
  "permissions": {
    "bash": [
      {
        "description": "Allow read operations",
        "patterns": ["ls *", "cat *", "git status"]
      }
    ]
  },
  "hooks": {
    "preToolUse": {
      "Bash": {
        "command": "bash",
        "args": ["-c", "validation script"]
      }
    },
    "postToolUse": {
      "Write": {
        "command": "prettier",
        "args": ["--write", "{{file_path}}"]
      }
    }
  }
}
```

### MCP Servers

Common MCP servers to add to `.mcp.json`:

| Service | Purpose | Package |
|---------|---------|---------|
| GitHub | PR management, issues | `mcp-server-github` |
| Slack | Send messages, read channels | `@modelcontextprotocol/server-slack` |
| PostgreSQL | Query databases | `@modelcontextprotocol/server-postgres` |
| Jira | Issue tracking | `mcp-server-jira` |
| Filesystem | Extended file operations | `@modelcontextprotocol/server-filesystem` |

## 🔧 Setup Steps

### For Your Own Project

1. **Copy the structure**:
   ```bash
   cp -r .claude/ /path/to/your/project/
   cp CLAUDE.md /path/to/your/project/
   ```

2. **Customize `CLAUDE.md`**:
   - Update project overview
   - Add your tech stack
   - Document your conventions
   - Add security rules

3. **Create local files**:
   ```bash
   cp CLAUDE.local.example.md CLAUDE.local.md
   cp .claude/settings.local.example.json .claude/settings.local.json
   cp .mcp.example.json .mcp.json
   ```

4. **Update `.gitignore`**:
   ```bash
   cp .gitignore /path/to/your/project/
   ```

5. **Commit team files**:
   ```bash
   git add CLAUDE.md .claude/
   git commit -m "Add Claude Code project structure"
   ```

## 💡 Best Practices

### What to Put in CLAUDE.md

✅ **Include**:
- Project overview and architecture
- Tech stack and dependencies
- Coding conventions and style
- Testing requirements
- Security guidelines
- Git workflow
- How Claude should behave

❌ **Don't include**:
- Personal preferences (use CLAUDE.local.md)
- Secrets or credentials
- Machine-specific paths
- Temporary notes

### What to Put in Commands

**Good command ideas**:
- `/review` - Code review
- `/deploy` - Deployment prep
- `/fix-issue` - Bug fixing workflow
- `/test` - Run tests with specific configuration
- `/migrate` - Database migration workflow
- `/docs` - Generate/update documentation
- `/refactor` - Safe refactoring workflow

**Command template**:
```markdown
# Command Name

Purpose: What this command does

Usage:
- /command
- /command with args

Instructions for Claude:
1. Step one
2. Step two
3. Return results

Use $ARGUMENTS for user input.
```

### What to Put in Skills

**Good skill topics**:
- Testing patterns (already included)
- API design conventions
- Database patterns
- Security best practices
- Error handling patterns
- Logging standards
- Documentation style

**Skill template**:
```markdown
# Skill Name

## When to Use This Skill
[Describe trigger conditions]

## Domain Knowledge
[Patterns, practices, principles]

## Examples
[Concrete code examples]

## Anti-Patterns
[What to avoid]
```

### What to Put in Agents

**Good agent roles**:
- code-reviewer (already included)
- security-auditor (already included)
- performance-analyzer
- accessibility-checker
- documentation-reviewer
- dependency-updater

**Agent template**:
```markdown
# Agent Name

## Role
[What this agent specializes in]

## Scope
[What to focus on]

## Process
[How to approach the work]

## Output Format
[How to report findings]
```

## 🚨 Common Mistakes to Avoid

### ❌ Don't Do This

1. **Don't commit secrets**
   - Never commit `.mcp.json`, `CLAUDE.local.md`, or `.env` files
   - Always use `.example` files for templates

2. **Don't over-configure**
   - Start minimal, add settings as needed
   - Too many permissions defeat the purpose

3. **Don't ignore local files**
   - `.gitignore` is crucial
   - Verify local files are properly ignored

4. **Don't write too much**
   - Keep CLAUDE.md focused and relevant
   - Long docs won't be read thoroughly

5. **Don't forget to update**
   - Keep CLAUDE.md current as project evolves
   - Remove outdated information

### ✅ Do This

1. **Use example files**
   - Provide `.example` versions of secret files
   - Document what goes where

2. **Start simple**
   - Begin with just CLAUDE.md
   - Add commands/skills/agents as needed

3. **Document conventions**
   - Make implicit knowledge explicit
   - Help future developers (and Claude)

4. **Test your setup**
   - Verify commands work as expected
   - Ensure agents are properly invoked

5. **Iterate and improve**
   - Refine based on what works
   - Get team feedback

## 🔍 Troubleshooting

### Claude doesn't follow conventions in CLAUDE.md

**Possible causes**:
- CLAUDE.md not in project root
- File too long (keep under 10,000 words)
- Instructions unclear or contradictory

**Solutions**:
- Verify file location: `ls CLAUDE.md`
- Make instructions specific and actionable
- Test by asking Claude "What are our coding conventions?"

### Slash command doesn't work

**Possible causes**:
- Command file not in `.claude/commands/`
- File doesn't end in `.md`
- Syntax error in command file

**Solutions**:
- Check file location: `ls .claude/commands/`
- Verify filename matches command: `/review` → `review.md`
- Test command by typing `/` and seeing autocomplete

### Agent not available

**Possible causes**:
- Agent file not in `.claude/agents/`
- Wrong subagent_type name
- File syntax error

**Solutions**:
- Check file location: `ls .claude/agents/`
- Use exact filename without `.md`: `code-reviewer.md` → `code-reviewer`
- Verify agent file has proper markdown structure

### Permissions prompt for every command

**Possible causes**:
- No permissions configured in settings.json
- Permission patterns too narrow
- Settings file not loaded

**Solutions**:
- Add common patterns to `settings.json` permissions
- Use wildcard patterns: `git *` instead of `git status`
- Verify settings location: `ls .claude/settings.json`

## 📚 Additional Resources

- **Claude Code Documentation**: https://docs.anthropic.com/claude-code
- **MCP Specification**: https://modelcontextprotocol.io/
- **Claude API Docs**: https://docs.anthropic.com/
- **This Repository**: [Add your GitHub URL here]

## 🤔 FAQ

**Q: Do I need all these files?**  
A: No. Start with just `CLAUDE.md` and add others as needed.

**Q: Can I have multiple CLAUDE.md files?**  
A: Claude loads the one in your project root. Use sections for organization.

**Q: How do I share settings with my team?**  
A: Commit `CLAUDE.md` and `.claude/settings.json` to git.

**Q: How do I keep personal settings?**  
A: Use `CLAUDE.local.md` and `.claude/settings.local.json` (not committed).

**Q: Can I customize the built-in commands?**  
A: Yes, create a file in `.claude/commands/` with the same name.

**Q: How do I know if my setup is working?**  
A: Ask Claude "What are our project conventions?" It should cite your CLAUDE.md.

---

**Quick Start**: Copy `.example` files, customize `CLAUDE.md`, and start coding with Claude! 🚀
