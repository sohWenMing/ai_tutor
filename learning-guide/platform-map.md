# Platform Map: Claude Code ↔ OpenCode

> This reference document maps terminology and features between Claude Code and OpenCode.

---

## Quick Reference Table

| Concept | Claude Code | OpenCode | Notes |
|---------|-------------|----------|-------|
| **CLI Command** | `claude` | `opencode` | Main entry point |
| **Project Memory File** | CLAUDE.md | AGENTS.md | Persistent instructions |
| **Provider** | Anthropic only | Multiple providers | OpenCode supports Anthropic, OpenAI, Bedrock, etc. |
| **Managed Service** | N/A | OpenCode Zen | Hosted option |
| **Connect Provider** | N/A | `/connect` | OpenCode multi-provider feature |

---

## Installation

| Method | Claude Code | OpenCode |
|--------|-------------|----------|
| npm | `npm install -g @anthropic-ai/claude-code` | `npm install -g opencode` |
| Homebrew | N/A | `brew install opencode-cli/tap/opencode` |
| Curl script | Anthropic installer | `curl -fsSL https://opencode.ai/install.sh \| sh` |

---

## Authentication

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| API Key Variable | `ANTHROPIC_API_KEY` | `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, etc. |
| Auth Command | Built-in auth flow | `/connect` command |
| Multiple Providers | No | Yes |

---

## Core Tools

| Tool | Claude Code | OpenCode | Purpose |
|------|-------------|----------|---------|
| Read files | `Read` | `Read` | View file contents |
| Write files | `Write` | `Write` | Create/overwrite files |
| Edit files | `Edit` | `Edit` | Modify existing files |
| Run commands | `Bash` | `Shell` | Execute terminal commands |
| Find files | `Glob` | `Glob` | Pattern-based file search |
| Search content | `Grep` | `Grep` | Search file contents |
| Semantic search | `SemanticSearch` | `SemanticSearch` | AI-powered code search |
| Web search | `WebSearch` | `WebSearch` | Search the internet |
| List files | `LS` | `LS` | Directory listing |

---

## Commands

| Command | Claude Code | OpenCode | Purpose |
|---------|-------------|----------|---------|
| Help | `/help` | `/help` | Show available commands |
| Clear context | `/clear` | `/clear` | Reset conversation |
| Compact context | `/compact` | `/compact` | Compress conversation history |
| Initialize project | N/A | `/init` | Create AGENTS.md |
| Connect provider | N/A | `/connect` | Set up LLM provider |
| Bug report | `/bug` | N/A | Report issues |
| Share session | N/A | `/share` | Share conversation |
| Cost/usage | `/cost` | `/cost` | View token usage |
| Model selection | `/model` | `/model` | Change active model |
| Undo | `/undo` | `/undo` | Revert last change |
| Redo | `/redo` | `/redo` | Restore undone change |

---

## Modes

| Mode | Claude Code | OpenCode | Description |
|------|-------------|----------|-------------|
| Plan Mode | Implicit/flag | Tab to toggle | Thinking without executing |
| Build Mode | Default | Default | Active code changes |
| Mode Indicator | N/A | Lower right corner | Visual mode display |

---

## Project Memory

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Main memory file | `CLAUDE.md` | `AGENTS.md` |
| Location | Project root | Project root |
| Memory command | `/memory` | Project config |
| Hierarchical memory | Yes (directory-level) | Yes (directory-level) |

---

## Permissions

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Permissions UI | `/permissions` | `opencode.json` config |
| Tool allowlist | Settings | `tools.allowed` |
| Tool denylist | Settings | `tools.disabled` |
| Permission rules | Settings | Detailed permission config |
| Auto-approve | Settings | Config file |

---

## Skills

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Skills feature | Agent Skills | Agent Skills |
| Skills location | `.claude/skills/` | `.opencode/skills/` or config |
| Documentation | `/docs/en/skills` | `/docs/skills/` |

---

## Agents and Sub-Agents

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Sub-agents | Subagents | Agents |
| Config location | `.claude/agents/` | `opencode.json` agents config |
| Management | `/agents` command | Configuration |
| Built-in Explore | Yes | Similar concept |
| Built-in Plan | Yes | Plan mode |

---

## Hooks

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Hooks feature | Hooks | Hooks |
| Hook types | PreToolUse, PostToolUse, etc. | Similar |
| Config location | `settings.json` | `opencode.json` |

---

## MCP (Model Context Protocol)

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| MCP feature | MCP | MCP servers |
| Config location | MCP config | `mcpServers` in `opencode.json` |
| Documentation | `/docs/en/mcp` | `/docs/mcp-servers/` |

---

## Plugins

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Plugins | Plugins | Plugins |
| Discovery | `/docs/en/discover-plugins` | `/docs/plugins/` |
| Creation docs | `/docs/en/plugins` | `/docs/plugins/` |

---

## Programmatic Usage

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Headless mode | `claude -p "prompt"` | `opencode --prompt` |
| Print mode | `--print` flag | CLI output modes |
| SDK | SDK available | SDK available |
| Documentation | `/docs/en/headless` | `/docs/sdk/` |

---

## CI/CD Integration

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| GitHub Actions | `/docs/en/github-actions` | `/docs/github/` |
| GitLab CI | `/docs/en/gitlab-ci-cd` | `/docs/gitlab/` |
| Auth secret | `ANTHROPIC_API_KEY` | Provider-specific API key |

---

## Providers and Models

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Default provider | Anthropic | Configurable |
| Cloud providers | Bedrock, Vertex | Multiple (Anthropic, OpenAI, Bedrock, Vertex, etc.) |
| Local models | N/A | Ollama, LM Studio, etc. |
| Managed service | N/A | OpenCode Zen |
| Connect command | N/A | `/connect` |

---

## Configuration Files

| Purpose | Claude Code | OpenCode |
|---------|-------------|----------|
| Main config | `settings.json` | `opencode.json` |
| Project memory | `CLAUDE.md` | `AGENTS.md` |
| Skills | `.claude/skills/` | `.opencode/skills/` |
| Agents | `.claude/agents/` | Config or `.opencode/agents/` |

---

## Documentation URLs

| Platform | Base URL |
|----------|----------|
| Claude Code | https://code.claude.com/docs/en/overview |
| OpenCode | https://opencode.ai/docs |

---

## Feature Availability Matrix

| Feature | Claude Code | OpenCode |
|---------|:-----------:|:--------:|
| Multi-provider support | ❌ | ✅ |
| Local LLM support | ❌ | ✅ |
| Managed service option | ❌ | ✅ (Zen) |
| Web interface | ✅ | ✅ |
| Desktop app | ✅ | ❌ |
| VS Code extension | ✅ | ❌ |
| JetBrains plugin | ✅ | ❌ |
| Neovim integration | ❌ | ✅ |
| TUI (Terminal UI) | ❌ | ✅ |
| Chrome extension | ✅ | ❌ |
| Slack integration | ✅ | ❌ |
| Custom tools | ❌ | ✅ |
| LSP server support | ❌ | ✅ |
| ACP support | ❌ | ✅ |
| Session sharing | ❌ | ✅ |

---

## When to Use Which

### Use Claude Code When:
- You want tight integration with Anthropic's ecosystem
- You need VS Code or JetBrains integration
- You prefer a desktop application
- You use Slack for team communication

### Use OpenCode When:
- You want multi-provider flexibility
- You need local LLM support for privacy/cost
- You prefer terminal-first workflows
- You use Neovim as your editor
- You need custom tools or LSP integration
- You want to share sessions easily

---

## Migration Tips

### From Claude Code to OpenCode:
1. Rename `CLAUDE.md` to `AGENTS.md`
2. Convert `settings.json` to `opencode.json` format
3. Move `.claude/` directory contents to `.opencode/`
4. Update any scripts using `claude` command to `opencode`
5. Set up provider connections with `/connect`

### From OpenCode to Claude Code:
1. Rename `AGENTS.md` to `CLAUDE.md`
2. Convert `opencode.json` to `settings.json` format
3. Move `.opencode/` directory contents to `.claude/`
4. Update any scripts using `opencode` command to `claude`
5. Ensure Anthropic API key is configured
