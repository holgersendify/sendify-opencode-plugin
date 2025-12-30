# OpenCode Plugin for Sendify

Internal OpenCode configuration for Sendify employees. Provides MCP servers, custom commands, and specialized agents for Go and TypeScript development.

## Models & API Access

This plugin is configured to work with Google models by default, utilizing our enterprise account for the easiest setup.

We also have an OpenRouter API available. Please ask the team for access if you need to use it.

## Installation

```bash
cd ~/sendify/opencode-plugin
./install.sh
```

This installs the configuration to `~/.config/opencode/`, making it available globally.

### Manual Installation

If you prefer manual installation:

```bash
# Create config directory
mkdir -p ~/.config/opencode/{agent,command,skill}

# Copy files
cp opencode.json ~/.config/opencode/
cp agent/*.md ~/.config/opencode/agent/
cp command/*.md ~/.config/opencode/command/
cp -r skill/* ~/.config/opencode/skill/
```

## Post-Installation Setup

### 1. Install GitLab CLI (Recommended)

The GitLab CLI (`glab`) is recommended for full integration with the `/build` and `/review` commands, enabling automatic merge request creation and review comments.

```bash
brew install glab
```

Then authenticate:

```bash
glab auth login
```

This will guide you through selecting your GitLab instance and authentication method.

### 2. Authenticate with Sendify MCP

```bash
opencode mcp auth sendify
```

This opens a browser to authenticate with the Sendify MCP server.

### 3. Create Project-Specific AGENTS.md

Each Sendify project should have its own `AGENTS.md` in the project root with project-specific instructions. Example:

```markdown
# AGENTS.md

## Project: Sendify Backend

This is the Go backend for Sendify's logistics platform.

## Tech Stack
- Go 1.21+
- PostgreSQL
- Redis

## Conventions
- Use `internal/` for private packages
- All handlers must have tests
- Use `context.Context` for cancellation
...
```

## Usage

### Commands

| Command | Description |
|---------|-------------|
| `/blueprint <description>` | Create implementation plans with parallel research agents |
| `/build <file>` | Execute a blueprint or spec file |
| `/review [files]` | Multi-agent code review (staged changes or specified files) |

### Example Workflow

```bash
# 1. Plan a feature
/blueprint Add webhook notifications for shipment status changes

# 2. Review and iterate on the blueprint
# (blueprint saved to .blueprint/webhook-notifications.md)

# 3. Build the feature
/build .blueprint/webhook-notifications.md

# 4. Review before committing
/review
```

### Agents

These agents are available globally via `@mention`:

| Agent | Model | Purpose |
|-------|-------|---------|
| `@codebase-explorer` | Gemini 3 Pro | Find patterns and conventions in codebase |
| `@best-practices-researcher` | Gemini 3 Pro | Research industry best practices |
| `@stdlib-researcher` | Gemini 3 Pro | Find standard library solutions |
| `@bug-scanner` | Gemini 3 Pro | High-confidence bug detection |
| `@logic-security-reviewer` | Gemini 3 Pro | Security and logic analysis |
| `@issue-validator` | Gemini 3 Pro | Validate reported issues |
| `@agents-compliance` | Gemini 3 Pro | AGENTS.md compliance audit |
| `@code-simplicity-reviewer` | Gemini 2.0 Flash | YAGNI and simplicity review |
| `@power-of-ten-reviewer` | Gemini 2.0 Flash | NASA safety rules review |

### Skills

Skills are loaded on-demand by agents:

| Skill | Description |
|-------|-------------|
| `power-of-ten-go` | NASA/JPL rules adapted for Go |
| `power-of-ten-ts` | NASA/JPL rules adapted for TypeScript |

## MCP Servers

| Server | Description |
|--------|-------------|
| `sendify` | Sendify logistics API (OAuth) |
| `context7` | Library documentation lookup |
| `playwright` | Browser automation |

### Sendify MCP Capabilities

- Create, manage, and book shipments
- Compare carrier rates
- Print shipping labels and documents
- Track shipments
- Debug tools: `get_search_log`, `get_failed_booking_logs`

## Directory Structure

```
~/.config/opencode/
├── opencode.json           # MCP servers config
├── agent/
│   ├── bug-scanner.md
│   ├── best-practices-researcher.md
│   ├── agents-compliance.md
│   ├── code-simplicity-reviewer.md
│   ├── codebase-explorer.md
│   ├── issue-validator.md
│   ├── logic-security-reviewer.md
│   ├── power-of-ten-reviewer.md
│   └── stdlib-researcher.md
├── command/
│   ├── blueprint.md
│   ├── build.md
│   └── review.md
└── skill/
    ├── power-of-ten-go/
    │   └── SKILL.md
    └── power-of-ten-ts/
        └── SKILL.md
```

## Updating

To update the plugin:

```bash
cd ~/sendify/opencode-plugin
git pull
./install.sh
```

## Differences from Claude Code Plugin

| Feature | Claude Code | OpenCode |
|---------|-------------|----------|
| Config file | Multiple JSON files | Single `opencode.json` |
| Instructions | `CLAUDE.md` | `AGENTS.md` |
| Commands location | `.claude-plugin/commands/` | `~/.config/opencode/command/` |
| Agents location | `.claude-plugin/agents/` | `~/.config/opencode/agent/` |
| MCP auth | `/mcp` command | `opencode mcp auth <server>` |
| Multi-agent | Inline in prompts | `@agent-name` mentions |

## Troubleshooting

### MCP Authentication Failed

```bash
# Re-authenticate
opencode mcp auth sendify

# Check auth status
opencode mcp list
```

### Commands Not Found

Ensure installation completed:

```bash
ls ~/.config/opencode/command/
# Should show: blueprint.md  build.md  review.md
```

### Agents Not Available

Ensure installation completed:

```bash
ls ~/.config/opencode/agent/
# Should show 9 agent files
```
