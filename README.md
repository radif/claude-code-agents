# Claude Code Custom Agents & Commands

A collection of custom slash commands, agents, automation scripts, and developer tools for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) - Anthropic's official CLI for AI-assisted software development.

This repository demonstrates how to extend Claude Code's capabilities through custom configurations, enabling automated workflows for bug fixing, code reviews, parallel development, and JIRA integration.

## Repository Structure

```
.
├── .claude/
│   ├── agents/                    # Custom agent definitions
│   │   └── code-reviewer-critic.md
│   ├── commands/                  # Slash commands (invoked via /command-name)
│   │   ├── blockers.md
│   │   ├── bugs.md
│   │   ├── easy-fix.md
│   │   ├── execute-parallel.md
│   │   ├── fix-bug.md
│   │   ├── fix-bug-ultra.md
│   │   ├── prep-parallel.md
│   │   ├── primer.md
│   │   ├── review-critic-last-commit.md
│   │   ├── review-critic-local-changes.md
│   │   └── review-critic-whole-code.md
│   └── scripts/                   # Shell scripts called by commands
│       ├── blockers.sh
│       ├── bugs.sh
│       ├── review-critic.sh
│       └── review-critic-last-commit.sh
│
└── dev-tools/
    └── jira-integration/          # JIRA API integration for issue tracking
        ├── src/                   # Node.js source files
        ├── .env.example           # Environment configuration template
        └── package.json
```

## Custom Agents

### Code Reviewer Critic (`agents/code-reviewer-critic.md`)

A specialized code review agent that acts as a senior software engineer providing thorough, critical analysis. Features include:

- **Architectural Analysis** - Validates design patterns, separation of concerns, and project conventions
- **Code Quality Assessment** - Identifies performance bottlenecks, memory leaks, and code smells
- **Structured Review Format** - Delivers organized feedback: Critical Issues, Performance Concerns, Code Quality, Recommendations

**Usage:** Automatically invoked by review commands or manually via `Task` tool.

## Slash Commands

### Bug Tracking & Fixing

| Command | Description |
|---------|-------------|
| `/bugs` | Lists all open and reopened JIRA issues assigned to you |
| `/blockers` | Lists JIRA issues sorted by priority (Blocker → High → Medium → Low) |
| `/fix-bug <ISSUE-ID>` | Analyzes and fixes a specific JIRA issue with complexity assessment |
| `/fix-bug-ultra <ISSUE-ID>` | Enhanced bug fixing with maximum analytical rigor and edge case analysis |
| `/easy-fix` | Automatically identifies and fixes the simplest bug from your queue |

**Example:**
```bash
> /fix-bug PROJ-1234

# Claude will:
# 1. Fetch issue details from JIRA
# 2. Assess complexity (simple/medium/complex)
# 3. Search codebase for relevant files
# 4. Implement the fix following project standards
# 5. Launch peer review via code-reviewer-critic
# 6. Suggest a commit message
```

### Code Review

| Command | Description |
|---------|-------------|
| `/review-critic-local-changes` | Reviews all uncommitted changes (staged, modified, untracked) |
| `/review-critic-last-commit` | Reviews the most recent git commit |
| `/review-critic-whole-code` | Comprehensive review of the entire codebase |

**Example:**
```bash
> /review-critic-local-changes

# Output includes:
# - Overall Assessment
# - Critical Issues (bugs, security vulnerabilities)
# - Performance Concerns
# - Code Quality violations
# - Specific recommendations with code examples
```

### Parallel Development

| Command | Description |
|---------|-------------|
| `/prep-parallel <feature-name> <count>` | Creates N git worktrees for parallel implementation |
| `/execute-parallel <feature-name> <plan-file> <count>` | Spawns N agents to implement the same feature in parallel |

**Example:**
```bash
# Prepare 3 parallel workspaces
> /prep-parallel user-auth 3

# Creates:
# trees/user-auth-1/
# trees/user-auth-2/
# trees/user-auth-3/

# Execute parallel implementation
> /execute-parallel user-auth ./IMPLEMENTATION_PLAN.md 3

# Each agent independently implements the plan
# Results saved to RESULTS.md in each workspace
# Compare and cherry-pick the best implementation
```

### Onboarding

| Command | Description |
|---------|-------------|
| `/primer` | Analyzes project structure and explains architecture, key files, and dependencies |

## Dev Tools

### JIRA Integration (`dev-tools/jira-integration/`)

A Node.js tool that fetches JIRA issues and formats them for Claude Code analysis. This powers the `/bugs`, `/blockers`, and bug-fixing commands.

#### Features

- Fetches issues from JIRA via REST API
- Formats output in Claude-friendly markdown
- Supports filtering by status, assignee, issue type, and priority
- Interactive configuration wizard
- Outputs both markdown (for Claude) and JSON (raw data)

#### Quick Setup

```bash
cd dev-tools/jira-integration
npm install
npm run config  # Interactive setup wizard
```

#### Configuration

Create a `.env` file (or use `npm run config`):

```env
JIRA_DOMAIN=yourcompany.atlassian.net
JIRA_EMAIL=your-email@example.com
JIRA_API_TOKEN=your-api-token-here
PROJECT_KEY=PROJ
ASSIGNEE=                    # Optional: filter by assignee
STATUS_FILTERS=Open,Reopened # Optional: comma-separated statuses
ISSUE_TYPE_FILTER=Bug        # Optional: Bug, Story, Task, etc.
MAX_RESULTS=50               # Optional: limit results
```

#### Available Scripts

| Script | Description |
|--------|-------------|
| `npm start` | Interactive menu mode |
| `npm run fetch` | Fetch issues and save to `output/` directory |
| `npm run print` | Fetch and print issues to console (used by `/bugs`) |
| `npm run blockers` | Print issues sorted by priority (used by `/blockers`) |
| `npm run config` | Configure JIRA connection interactively |

#### Getting a JIRA API Token

1. Go to [Atlassian API Tokens](https://id.atlassian.com/manage-profile/security/api-tokens)
2. Click "Create API token"
3. Name it (e.g., "Claude Integration")
4. Copy the token to your `.env` file

## Setup

1. **Clone this repository** or copy the folders to your project:
   ```bash
   # Copy Claude Code configuration
   cp -r .claude /path/to/your/project/

   # Copy dev tools (optional, for JIRA integration)
   cp -r dev-tools /path/to/your/project/
   ```

2. **Configure JIRA integration** (if using bug tracking commands):
   ```bash
   cd dev-tools/jira-integration
   npm install
   npm run config
   ```

3. **Start Claude Code** in your project directory:
   ```bash
   claude
   ```

4. **Use commands** with the `/` prefix:
   ```bash
   > /primer
   > /bugs
   > /review-critic-local-changes
   ```

## Customization

### Adding New Commands

Create a markdown file in `.claude/commands/`:

```markdown
# .claude/commands/my-command.md

Description of what this command does.

Variables available:
- $ARGUMENTS - User-provided arguments after command name

Steps:
1. First action
2. Second action
3. ...
```

### Adding New Agents

Create a markdown file in `.claude/agents/` with YAML frontmatter:

```markdown
---
name: my-agent
description: When to use this agent
tools: Glob, Grep, Read, Edit, Write
---

System prompt defining the agent's expertise and behavior...
```

## Use Cases

- **Solo developers** - Automated code review before commits
- **Teams** - Consistent code quality standards via custom agents
- **Bug triage** - Rapid identification and fixing of simple issues
- **Feature development** - Parallel implementation for comparing approaches
- **Onboarding** - Quick project understanding via `/primer`

## Requirements

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) installed
- Git (for review and parallel development features)
- Node.js 18+ (for JIRA integration)

## Contributing

Contributions welcome! Feel free to submit PRs for new commands, agents, or improvements.

## License

MIT License

Copyright (c) 2024

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
