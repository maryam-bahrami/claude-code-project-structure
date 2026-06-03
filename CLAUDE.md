# Project Documentation for Claude Code

<!-- 
  This file is automatically loaded at the start of every Claude Code session.
  It provides essential context about the project structure, conventions, and rules.
  
  Think of this as onboarding documentation that helps Claude understand your project
  and follow your team's standards consistently.
-->

## What This File Is For

This `CLAUDE.md` file serves as **persistent project knowledge** for Claude Code. Every time you start a session, Claude reads this file to understand:

- What this project does and how it's structured
- What conventions and standards to follow
- How to write code that fits the existing codebase
- What testing, security, and documentation practices to use
- How the team works together (git workflow, review process, etc.)

**This is a shared file** that the whole team commits to version control. Everyone benefits from the same context.

For **personal preferences** and local workflow notes, use `CLAUDE.local.md` instead (not committed to git).

---

## Project Overview

**Project Name**: Claude Code Project Structure Example  
**Purpose**: Educational repository demonstrating optimal file organization for Claude Code projects

**Project Type**: Documentation and templates

**Goal**: Help developers understand how to structure Claude Code projects for maximum productivity, team collaboration, and consistent AI-assisted development.

---

## Repository Structure

This is a **template/example repository** organized as follows:

```
/
├── README.md                    # Public-facing documentation
├── CLAUDE.md                    # This file - project context for Claude
├── CLAUDE.local.example.md      # Example local preferences (copy to CLAUDE.local.md)
├── .mcp.example.json            # Example MCP server config
├── .gitignore                   # Protects secrets and local files
│
└── .claude/                     # Claude Code configuration
    ├── settings.json            # Shared project settings
    ├── settings.local.example.json
    │
    ├── commands/                # Reusable slash commands
    │   ├── review.md
    │   ├── deploy.md
    │   └── fix-issue.md
    │
    ├── skills/                  # Domain knowledge modules
    │   └── testing-patterns/
    │       └── SKILL.md
    │
    └── agents/                  # Specialized sub-agents
        ├── code-reviewer.md
        └── security-auditor.md
```

---

## Tech Stack

This is a **documentation project**, but it demonstrates patterns applicable to any stack:

- **Languages**: Markdown, JSON
- **Target Users**: Developers using Claude Code (CLI, desktop, web, or IDE extensions)
- **Dependencies**: None (pure documentation)

For your own project, list your actual tech stack here:
- Programming languages and versions
- Frameworks and libraries
- Build tools and package managers
- Testing frameworks
- Databases and infrastructure

---

## Architecture Guidelines

### Core Principles

1. **Clarity over cleverness** - Write code that's easy to understand
2. **Convention over configuration** - Follow established patterns
3. **Security by default** - Never commit secrets, validate inputs
4. **Test what matters** - Focus on behavior, not implementation details
5. **Document decisions** - Explain the "why" when it's not obvious

### File Organization

**Shared Configuration** (committed to git):
- `CLAUDE.md` - Project knowledge
- `.claude/settings.json` - Team workflows
- `.claude/commands/` - Reusable workflows
- `.claude/skills/` - Domain expertise
- `.claude/agents/` - Specialized agents

**Local Configuration** (not committed):
- `CLAUDE.local.md` - Personal preferences
- `.claude/settings.local.json` - Local overrides
- `.mcp.json` - Your credentials

### Naming Conventions

**Files and Directories**:
- Use kebab-case for command files: `fix-issue.md`, `deploy-staging.md`
- Use descriptive directory names: `testing-patterns/`, `code-reviewer/`
- Use `.example` suffix for template files with secrets

**Commands**:
- Slash commands match their filename: `/review` → `commands/review.md`
- Use verbs for actions: `/deploy`, `/fix-issue`, `/review`

---

## Coding Conventions

### Markdown Files

- Use `#` for main title (H1 - only one per file)
- Use `##` for major sections (H2)
- Use `###` for subsections (H3)
- Include code examples in fenced blocks with language hints:
  ````markdown
  ```bash
  echo "Example command"
  ```
  ````

### JSON Configuration Files

- Use 2-space indentation
- Include comments where JSON supports them (e.g., JSON5 or JSONC)
- For standard JSON, document in adjacent markdown or README
- Always use `.example` suffix for files with credentials

### Command Files (`.claude/commands/*.md`)

Commands should include:
1. **Purpose** - What the command does
2. **Usage** - How to invoke it
3. **Arguments** - What `$ARGUMENTS` contains
4. **Instructions** - Step-by-step what Claude should do

Example structure:
```markdown
# Command Name

Purpose: What this does

Usage:
- /command
- /command with arguments

Instructions for Claude:
1. Step one
2. Step two
3. Return results
```

### Skill Files (`.claude/skills/*/SKILL.md`)

Skills should include:
1. **When to use** - Trigger conditions
2. **Domain knowledge** - Patterns and practices
3. **Examples** - Concrete illustrations
4. **Anti-patterns** - What to avoid

### Agent Files (`.claude/agents/*.md`)

Agents should define:
1. **Role** - What the agent specializes in
2. **Scope** - What to focus on
3. **Process** - How to approach the work
4. **Output format** - How to report findings

---

## Testing Expectations

Since this is a documentation project, testing means:

1. **Accuracy** - All instructions and examples work as described
2. **Completeness** - All necessary files are present
3. **Clarity** - Documentation is understandable to target audience
4. **Consistency** - Terminology and style are consistent throughout

For code projects, specify your testing standards here:
- Test framework and conventions
- Coverage expectations
- What requires tests (new features, bug fixes, etc.)
- How to run tests locally
- CI/CD test requirements

---

## Git Workflow

### Branch Strategy

For this repository:
- `main` - stable, release-ready documentation
- Feature branches: `feature/description` or `docs/description`
- Bug fixes: `fix/description`

### Commit Messages

Follow conventional commits format:

```
<type>: <description>

[optional body]

[optional footer]
```

**Types**:
- `feat:` - New feature or capability
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Formatting, no code change
- `refactor:` - Code restructuring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

**Examples**:
```
docs: add explanation of slash commands

feat: add security-auditor agent

fix: correct example in settings.json
```

### Pull Request Process

1. Create a feature branch
2. Make your changes
3. Test that examples work as described
4. Update relevant documentation
5. Create PR with clear description
6. Use `/review` command for AI-assisted review
7. Address feedback
8. Merge when approved

---

## Security Rules

### Never Commit

**Secrets and credentials**:
- API keys
- Database passwords
- OAuth tokens
- Private keys
- Environment variables with sensitive data

**Personal files**:
- `CLAUDE.local.md`
- `.claude/settings.local.json`
- `.mcp.json`
- `.env` or `.env.*`

### Always Use

**Example files** for templates:
- `.mcp.example.json` (not `.mcp.json`)
- `CLAUDE.local.example.md` (not `CLAUDE.local.md`)
- `.env.example` (not `.env`)

**Documentation** explaining what goes where:
- README instructions for setup
- Comments in example files
- Security warnings where appropriate

### Validation

Use `.claude/settings.json` hooks to validate:
- No secrets in committed code
- No accidental commits of local files
- Proper `.gitignore` coverage

Example hook (for real projects):
```json
{
  "hooks": {
    "preCommit": "git diff --cached | grep -E '(API_KEY|SECRET|PASSWORD)' && exit 1 || exit 0"
  }
}
```

---

## Documentation Standards

### File Headers

Every significant file should start with:
- Title (H1)
- Purpose statement
- Optional: Usage instructions or context

### Code Examples

Include examples for:
- Configuration files
- Command usage
- Common workflows
- Expected outputs

Make examples:
- **Realistic** - Based on actual use cases
- **Safe** - No real credentials or sensitive data
- **Complete** - Copy-pasteable when possible
- **Explained** - Include comments or surrounding context

### Inline Comments

Use comments to explain:
- **Why** something exists (not what it does)
- Non-obvious design decisions
- Edge cases or gotchas
- Links to related documentation

Avoid comments that just restate the obvious.

### README Updates

When adding new features:
1. Update the table of contents if structure changes
2. Add usage examples
3. Update the "How to Use" section
4. Document any new dependencies or setup steps

---

## Working with Claude Code

### When Claude Should Be Proactive

**Do automatically**:
- Follow conventions documented in this file
- Apply security rules without asking
- Use proper formatting and style
- Run validations configured in settings

**Ask first**:
- Making destructive changes (deleting files, force-pushing)
- Adding new dependencies
- Changing core architecture
- Modifying team workflows

### When to Use Slash Commands

- `/review` - Before creating a pull request
- `/deploy` - Before deploying to any environment
- `/fix-issue` - When working on a bug report or issue

### When to Use Skills

Skills are loaded automatically when relevant:
- `testing-patterns` - When writing or reviewing tests

### When to Use Agents

Spawn agents for focused, independent work:
- `code-reviewer` - For thorough code quality review
- `security-auditor` - For security-focused analysis

Example:
```
Agent({
  description: "Security audit",
  subagent_type: "security-auditor",
  prompt: "Review all changed files for security issues"
})
```

---

## Team Collaboration

### Shared Understanding

Everyone on the team gets the same Claude Code experience because:
- We all have the same `CLAUDE.md`
- We all use the same `.claude/settings.json`
- We all have access to the same commands, skills, and agents

### Personal Flexibility

Each developer can customize their workflow with:
- `CLAUDE.local.md` - Personal notes and preferences
- `.claude/settings.local.json` - Local overrides
- Local commands in `.claude/commands/` (not committed)

### Onboarding New Team Members

New developers should:
1. Clone the repository
2. Read `README.md` for project overview
3. Copy example files to create local versions:
   ```bash
   cp CLAUDE.local.example.md CLAUDE.local.md
   cp .claude/settings.local.example.json .claude/settings.local.json
   cp .mcp.example.json .mcp.json
   ```
4. Configure `.mcp.json` with their credentials
5. Start using Claude Code - all context is already loaded

---

## Maintenance and Updates

### Keeping This File Current

Update `CLAUDE.md` when:
- Adding new technologies to the stack
- Changing coding conventions or standards
- Adding new commands, skills, or agents
- Updating security policies
- Changing git workflow or branch strategy
- Making architectural decisions

### Version History

Consider adding a changelog section when making significant updates:

```markdown
## Changelog

### 2026-06-03
- Initial version
- Added core commands: review, deploy, fix-issue
- Added testing-patterns skill
- Added code-reviewer and security-auditor agents
```

---

## Questions or Issues?

If something in this documentation is unclear or incomplete:
1. Ask in the team chat
2. Open an issue in the repository
3. Submit a pull request with improvements

**Remember**: This file helps Claude help you. The more context you provide, the better the results.

---

*This documentation structure is designed for Claude Code. Adapt it for your specific project needs.*
