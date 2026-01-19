# Agentic Coding Mastery: Master Plan Document

> **CRITICAL: All agents MUST read this document completely before creating any content.**

## Document Purpose

This is the master reference document for building the Agentic Coding Mastery curriculum. It contains:
- Learner profile and requirements
- Official documentation sources to reference
- Complete curriculum structure
- Content standards and templates
- Platform mapping requirements
- Agent handoff protocol

---

## Learner Profile

| Attribute | Value |
|-----------|-------|
| **Primary Platform** | OpenCode (terminal-first, multi-provider) |
| **Secondary Reference** | Claude Code (for terminology mapping) |
| **Skill Level** | Beginner (comfortable with GUIs, basic terminal commands) |
| **Work Context** | General Software Engineering |
| **IDE** | Neovim (bonus module for opencode.nvim integration) |
| **LLM Providers** | Multiple (Anthropic, OpenAI, local models) |
| **CI/CD Priority** | CRITICAL (GitHub Actions, GitLab CI) |
| **Enterprise Needs** | Future consideration (cover basics, not priority) |
| **Time Commitment** | 5-10 hours/week (moderate pace) |
| **Learning Style** | Balanced theory + hands-on practice |

---

## Official Documentation Sources

### Primary Sources (Agents MUST reference these)

| Platform | URL | Notes |
|----------|-----|-------|
| **Claude Code** | https://code.claude.com/docs/en/overview | Anthropic's official agentic coding tool |
| **OpenCode** | https://opencode.ai/docs | Open source, multi-provider alternative |

### Claude Code Documentation Structure

**Getting Started:**
- Overview: `/docs/en/overview`
- Quickstart: `/docs/en/quickstart`
- Common workflows: `/docs/en/common-workflows`

**Outside of Terminal:**
- Claude Code on the web: `/docs/en/claude-code-on-the-web`
- Claude Code on desktop: `/docs/en/desktop`
- Chrome extension: `/docs/en/chrome`
- Visual Studio Code: `/docs/en/vs-code`
- JetBrains IDEs: `/docs/en/jetbrains`
- GitHub Actions: `/docs/en/github-actions`
- GitLab CI/CD: `/docs/en/gitlab-ci-cd`
- Claude Code in Slack: `/docs/en/slack`

**Build with Claude Code:**
- Create custom subagents: `/docs/en/sub-agents`
- Create plugins: `/docs/en/plugins`
- Discover and install plugins: `/docs/en/discover-plugins`
- Agent Skills: `/docs/en/skills`
- Output styles: `/docs/en/output-styles`
- Hooks: `/docs/en/hooks-guide`
- Programmatic usage: `/docs/en/headless`
- Model Context Protocol (MCP): `/docs/en/mcp`
- Troubleshooting: `/docs/en/troubleshooting`

**Deployment:**
- Third-party integrations: `/docs/en/third-party-integrations`

**Administration:**
- Setup: `/docs/en/setup`

**Configuration:**
- Settings: `/docs/en/settings`

**Reference:**
- CLI reference: `/docs/en/cli-reference`

**Resources:**
- Legal and compliance: `/docs/en/legal-and-compliance`
- Security: `/docs/en/security`
- Data usage: `/docs/en/data-usage`

### OpenCode Documentation Structure

**Main:**
- Intro: `/docs/`
- Config: `/docs/config/`
- Providers: `/docs/providers/`
- Network: `/docs/network/`
- Enterprise: `/docs/enterprise/`
- Troubleshooting: `/docs/troubleshooting/`
- Migrating to 1.0: `/docs/1-0/`

**Usage:**
- TUI: `/docs/tui/`
- CLI: `/docs/cli/`
- Web: `/docs/web/`
- IDE: `/docs/ide/`
- Zen: `/docs/zen/`
- Share: `/docs/share/`
- GitHub: `/docs/github/`
- GitLab: `/docs/gitlab/`

**Configure:**
- Tools: `/docs/tools/`
- Rules: `/docs/rules/`
- Agents: `/docs/agents/`
- Models: `/docs/models/`
- Themes: `/docs/themes/`
- Keybinds: `/docs/keybinds/`
- Commands: `/docs/commands/`
- Formatters: `/docs/formatters/`
- Permissions: `/docs/permissions/`
- LSP Servers: `/docs/lsp/`
- MCP servers: `/docs/mcp-servers/`
- ACP Support: `/docs/acp/`
- Agent Skills: `/docs/skills/`
- Custom Tools: `/docs/custom-tools/`

**Develop:**
- SDK: `/docs/sdk/`
- Server: `/docs/server/`
- Plugins: `/docs/plugins/`
- Ecosystem: `/docs/ecosystem/`

---

## Directory Structure

```
learning-guide/
├── PLAN.md                           # THIS DOCUMENT - Master reference
├── README.md                         # Curriculum overview and navigation
├── platform-map.md                   # Claude Code ↔ OpenCode terminology
│
├── 00-foundation/
│   └── README.md                     # How LLMs work, what is agentic coding
│
├── 01-terminal-fundamentals/
│   └── README.md                     # Terminal basics for beginners
│
├── 02-getting-started/
│   └── README.md                     # Installation, authentication, first session
│
├── 03-core-tools/
│   └── README.md                     # Read, Write, Edit, Shell, Search tools
│
├── 04-effective-prompting/
│   └── README.md                     # Prompt engineering for agents
│
├── 05-memory-and-context/
│   └── README.md                     # Context windows, AGENTS.md, caching
│
├── 06-commands/
│   └── README.md                     # Slash commands, custom commands
│
├── 07-permissions-and-security/
│   └── README.md                     # Permission modes, secrets, safety
│
├── 08-skills/
│   └── README.md                     # Agent skills, creating custom skills
│
├── 09-agents-and-subagents/
│   └── README.md                     # Sub-agents, coordination patterns
│
├── 10-hooks-and-automation/
│   └── README.md                     # Lifecycle hooks, custom scripts
│
├── 11-mcp-integrations/
│   └── README.md                     # Model Context Protocol servers
│
├── 12-plugins/
│   └── README.md                     # Creating and using plugins
│
├── 13-programmatic-usage/
│   └── README.md                     # Headless mode, SDK, scripting
│
├── 14-cicd-integration/
│   └── README.md                     # GitHub Actions, GitLab CI (CRITICAL)
│
├── 15-providers-and-models/
│   └── README.md                     # Multi-provider setup, model selection
│
├── 16-troubleshooting/
│   └── README.md                     # Debugging, recovery, cost management
│
├── 17-advanced-patterns/
│   └── README.md                     # Enterprise, teams, scaling
│
├── bonus-neovim/
│   └── README.md                     # opencode.nvim integration
│
├── bonus-local-llm/
│   └── README.md                     # Running local models (Ollama, etc.)
│
├── project/
│   └── README.md                     # Guided capstone project
│
├── exercises/
│   └── README.md                     # Practice problems by module
│
├── reference/
│   ├── quick-cards.md                # One-page summaries per module
│   ├── troubleshooting-playbook.md   # Common problems and solutions
│   ├── security-checklist.md         # Pre-flight safety checks
│   ├── cost-calculator.md            # Budget planning guide
│   └── glossary.md                   # Terms and definitions
│
└── .ai/
    └── HANDOFF.md                    # Agent handoff document
```

---

## Module Specifications

### Module 00: Foundation
**Duration:** 3-4 hours | **Type:** Theory + Mental Models | **Prerequisites:** None

**Topics to Cover:**
- How LLMs work (tokens, embeddings, attention, transformers)
- Context windows and the "lost middle" problem
- What makes "agentic" different from chat AI
- The agent loop (perceive → think → plan → act → observe → reflect)
- When NOT to use agentic coding (safety-critical, regulatory, security)
- First principles for agentic workflows

**Platform Mapping:** N/A (conceptual)

**Required Exercises:** Token counting, chat vs agent comparison, identify inappropriate use cases

---

### Module 01: Terminal Fundamentals
**Duration:** 2-3 hours | **Type:** Practical Foundations | **Prerequisites:** None

**Topics to Cover:**
- Why terminal matters for agentic coding
- Essential commands (cd, ls, pwd, mkdir, rm, cp, mv)
- Environment variables and PATH
- Shell basics (bash/zsh)
- Working with pipes and redirection
- Reading command output and error messages
- Terminal emulator recommendations (WezTerm, Alacritty, Ghostty, Kitty)

**Platform Mapping:** N/A (foundational)

**Required Exercises:** Navigate a project, set environment variables, pipe commands

---

### Module 02: Getting Started
**Duration:** 2-3 hours | **Type:** Setup + First Steps | **Prerequisites:** Module 01

**Topics to Cover:**
- System requirements
- Installation methods (curl script, npm, Homebrew, Chocolatey, Scoop)
- Authentication and provider setup
- First session walkthrough
- Project initialization (/init command, AGENTS.md creation)
- Basic interaction patterns

**Platform Mapping:**

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| CLI command | `claude` | `opencode` |
| Project memory file | CLAUDE.md | AGENTS.md |
| Authentication | Claude subscription | Provider API keys |
| Provider connection | N/A | /connect command |
| Managed service | N/A | OpenCode Zen |

**Required Exercises:** Install OpenCode, configure a provider, initialize a project

---

### Module 03: Core Tools
**Duration:** 3-4 hours | **Type:** Core Skills | **Prerequisites:** Module 02

**Topics to Cover:**
- File system tools: Read, Write, Edit, LS
- Search tools: Glob, Grep, SemanticSearch
- Execution tools: Shell/Bash
- Information tools: WebSearch
- Tool selection strategy (when to use which)
- Understanding tool permissions and restrictions

**Platform Mapping:**

| Tool | Claude Code | OpenCode |
|------|-------------|----------|
| Read files | Read | Read |
| Write files | Write | Write |
| Edit files | Edit | Edit |
| Run commands | Bash | Shell |
| Find files | Glob | Glob |
| Search content | Grep | Grep |
| Web search | WebSearch | WebSearch |

**Required Exercises:** Read and edit files, search codebase, run shell commands

---

### Module 04: Effective Prompting
**Duration:** 4-5 hours | **Type:** Core Skills | **Prerequisites:** Module 03

**Topics to Cover:**
- Prompting fundamentals for agents (not chat)
- The CRISP framework (Context, Role, Instructions, Specifics, Perspective)
- Prompt patterns: Surgical Edit, Scaffold, Bug Hunt, Refactor, Explain
- Anti-patterns and common mistakes
- Iterative prompting and refinement
- Using @-mentions for file references
- Plan mode vs Build mode

**Platform Mapping:**

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Planning mode | Implicit/flag | Tab to toggle Plan/Build mode |
| File reference | @file | @file |
| Mode indicator | N/A | Lower right corner |

**Required Exercises:** Write prompts for different scenarios, convert bad prompts to good ones

---

### Module 05: Memory and Context
**Duration:** 5-6 hours | **Type:** Critical Skill | **Prerequisites:** Module 04

**Topics to Cover:**
- Understanding context windows deeply
- Project memory files (AGENTS.md structure)
- Hierarchical memory (project, directory, file level)
- Context optimization techniques
- Prompt caching (how it works, how to leverage it)
- Session management and hand-offs
- The "lost middle" problem and mitigation
- Context compression and compaction

**Platform Mapping:**

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Project memory | CLAUDE.md | AGENTS.md |
| Memory command | /memory | Project config |
| Compact context | /compact | /compact |
| Clear context | /clear | /clear |

**Required Exercises:** Create AGENTS.md, optimize context, practice session hand-offs

---

### Module 06: Commands
**Duration:** 2-3 hours | **Type:** Practical Reference | **Prerequisites:** Module 05

**Topics to Cover:**
- Built-in slash commands (/help, /clear, /undo, /redo, /share, etc.)
- Session commands (/status, /cost, /model)
- Git integration commands
- Creating custom commands
- Command patterns and best practices

**Platform Mapping:**

| Command | Claude Code | OpenCode |
|---------|-------------|----------|
| Help | /help | /help |
| Clear | /clear | /clear |
| Compact | /compact | /compact |
| Bug report | /bug | N/A |
| Initialize | N/A | /init |
| Connect provider | N/A | /connect |
| Share session | N/A | /share |

**Required Exercises:** Explore all commands, create custom commands

---

### Module 07: Permissions and Security
**Duration:** 4-5 hours | **Type:** Critical Skill | **Prerequisites:** Module 06

**Topics to Cover:**
- Permission modes (ask, auto-approve, deny)
- Tool-level permissions
- File and directory restrictions
- Secrets management (what NEVER to expose)
- Security best practices
- Audit logging
- When to use restrictive vs permissive modes

**Platform Mapping:**

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Permissions UI | /permissions | opencode.json config |
| Tool allowlist | Settings | tools.allowed |
| Tool denylist | Settings | tools.disabled |
| Permission rules | Settings | Detailed permission config |

**Required Exercises:** Configure permissions, test restrictions, audit a session

---

### Module 08: Skills
**Duration:** 4-5 hours | **Type:** Advanced Feature | **Prerequisites:** Module 07

**Topics to Cover:**
- Understanding skills (agent-invoked capabilities)
- Skills vs Commands vs Tools distinction
- Built-in skills
- Creating custom skills
- Skill patterns: Analysis, Generation, Transformation, Verification, Workflow
- Skill organization and management

**Platform Mapping:**

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Skills feature | Agent Skills | Agent Skills |
| Skills location | .claude/skills/ | Config or .opencode/skills/ |
| Skills docs | /docs/en/skills | /docs/skills/ |

**Required Exercises:** Create analysis skill, generation skill, workflow skill

---

### Module 09: Agents and Sub-Agents
**Duration:** 5-6 hours | **Type:** Advanced Feature | **Prerequisites:** Module 08

**Topics to Cover:**
- Agent architecture (goals, tools, context, autonomy)
- Built-in sub-agents (Explore, Plan, General-purpose)
- Creating custom sub-agents
- Sub-agent configuration (frontmatter, tools, permissions)
- Coordination patterns: Sequential, Parallel, Hierarchical, Consultation
- Sub-agent context management
- Auto-compaction for sub-agents

**Platform Mapping:**

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Sub-agents | Subagents | Agents |
| Config location | .claude/agents/ | opencode.json agents config |
| Management | /agents command | Configuration |
| Explore agent | Built-in Explore | Similar concept |
| Plan agent | Built-in Plan | Plan mode |

**Required Exercises:** Create specialized agents, design coordination patterns

---

### Module 10: Hooks and Automation
**Duration:** 4-5 hours | **Type:** Advanced Feature | **Prerequisites:** Module 09

**Topics to Cover:**
- Lifecycle hooks (PreToolUse, PostToolUse, etc.)
- Hook configuration
- Creating custom hook scripts
- Hooks in sub-agent frontmatter
- Project-level hooks
- Common hook patterns (logging, validation, notification)

**Platform Mapping:**

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Hooks feature | Hooks | Hooks |
| Hook types | PreToolUse, PostToolUse, etc. | Similar |
| Config location | settings.json | opencode.json |
| Docs | /docs/en/hooks-guide | Similar |

**Required Exercises:** Create pre-commit hook, tool validation hook, notification hook

---

### Module 11: MCP Integrations
**Duration:** 5-6 hours | **Type:** Advanced Feature | **Prerequisites:** Module 10

**Topics to Cover:**
- What is Model Context Protocol (MCP)
- MCP architecture (servers, tools, resources)
- Installing and configuring MCP servers
- Popular MCP servers (filesystem, GitHub, Slack, databases)
- Creating custom MCP servers
- MCP security considerations
- Debugging MCP connections

**Platform Mapping:**

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| MCP feature | MCP | MCP servers |
| Config location | mcp config | mcpServers in opencode.json |
| Docs | /docs/en/mcp | /docs/mcp-servers/ |

**Required Exercises:** Install MCP server, configure resources, create simple MCP server

---

### Module 12: Plugins
**Duration:** 3-4 hours | **Type:** Advanced Feature | **Prerequisites:** Module 11

**Topics to Cover:**
- Plugin architecture
- Discovering and installing plugins
- Creating custom plugins
- Plugin vs MCP vs Skills distinction
- Plugin security and permissions
- Plugin ecosystem

**Platform Mapping:**

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Plugins | Plugins | Plugins |
| Discovery | /docs/en/discover-plugins | /docs/plugins/ |
| Creation | /docs/en/plugins | /docs/plugins/ |

**Required Exercises:** Install plugin, create simple plugin

---

### Module 13: Programmatic Usage
**Duration:** 4-5 hours | **Type:** Advanced Feature | **Prerequisites:** Module 12

**Topics to Cover:**
- Headless/non-interactive mode
- SDK usage (JavaScript/TypeScript)
- Piping input/output
- Scripting with agents
- Building automation workflows
- Output formats (JSON, streaming)

**Platform Mapping:**

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Headless mode | claude -p "prompt" | opencode --prompt |
| Print mode | --print flag | CLI output modes |
| SDK | SDK | SDK |
| Docs | /docs/en/headless | /docs/sdk/ |

**Required Exercises:** Run headless commands, build automation script, pipe to agent

---

### Module 14: CI/CD Integration (CRITICAL PRIORITY)
**Duration:** 6-7 hours | **Type:** Critical Skill | **Prerequisites:** Module 13

**Topics to Cover:**
- Why CI/CD integration matters
- GitHub Actions setup and configuration
- GitLab CI/CD setup and configuration
- Authentication in CI environments
- Common CI/CD patterns:
  - Automated code review
  - Translation updates
  - Documentation generation
  - Test generation
  - Release notes
- Cost management in CI
- Security considerations for CI
- Debugging CI failures

**Platform Mapping:**

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| GitHub Actions | /docs/en/github-actions | /docs/github/ |
| GitLab CI | /docs/en/gitlab-ci-cd | /docs/gitlab/ |
| Auth secret | ANTHROPIC_API_KEY | Provider API key |

**Required Exercises:** Set up GitHub Action, create PR review workflow, cost-optimize CI

---

### Module 15: Providers and Models
**Duration:** 3-4 hours | **Type:** Configuration | **Prerequisites:** Module 02

**Topics to Cover:**
- Understanding LLM providers
- Anthropic (Claude) setup
- OpenAI setup
- AWS Bedrock setup
- Google Vertex AI setup
- Local models (Ollama)
- OpenCode Zen (managed service)
- Model selection strategy (cost vs capability)
- Switching models mid-session

**Platform Mapping:**

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Default provider | Anthropic | Configurable |
| Cloud providers | Bedrock, Vertex | Multiple |
| Local models | N/A | Ollama, etc. |
| Managed service | N/A | OpenCode Zen |
| Connect command | N/A | /connect |

**Required Exercises:** Configure multiple providers, switch models, compare outputs

---

### Module 16: Troubleshooting
**Duration:** 5-6 hours | **Type:** Reference | **Prerequisites:** All previous

**Topics to Cover:**
- Common error patterns and solutions
- Authentication issues
- Context exhaustion symptoms and recovery
- Tool failures and debugging
- Cost runaway prevention
- Performance issues
- Network/proxy issues
- When to restart vs recover
- Debugging MCP connections
- Log analysis

**Platform Mapping:** Combined troubleshooting from both platforms

**Required Exercises:** Debug simulated failures, recover from context exhaustion

---

### Module 17: Advanced Patterns
**Duration:** 4-5 hours | **Type:** Advanced | **Prerequisites:** All previous

**Topics to Cover:**
- Enterprise deployment considerations
- Team workflows and shared configurations
- Network and proxy configuration
- Scaling patterns
- Multi-project management
- Custom tool creation
- LSP server integration
- ACP (Agent Communication Protocol)

**Platform Mapping:**

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Enterprise | Enterprise docs | /docs/enterprise/ |
| Network config | N/A | /docs/network/ |
| LSP servers | N/A | /docs/lsp/ |
| ACP | N/A | /docs/acp/ |
| Custom tools | N/A | /docs/custom-tools/ |

**Required Exercises:** Configure for team, set up network proxy

---

### Bonus: Neovim Integration
**Duration:** 3-4 hours | **Type:** Optional | **Prerequisites:** Module 02

**Topics to Cover:**
- opencode.nvim plugin installation
- Configuration and keybindings
- Workflow integration
- Tips and tricks

**Required Exercises:** Set up opencode.nvim, configure keybindings

---

### Bonus: Local LLM Independence
**Duration:** 4-5 hours | **Type:** Optional | **Prerequisites:** Module 15

**Topics to Cover:**
- Why local models matter (privacy, cost, offline)
- Ollama setup
- Model selection for coding tasks
- Performance tuning
- Trade-offs vs cloud models

**Required Exercises:** Install Ollama, run local model, compare with cloud

---

## Content Standards

### Document Structure Template

Every module README.md MUST include these sections in this order:

```markdown
# Module [Number]: [Title]

> *"[Inspirational quote related to the topic]"*

**Duration:** [X-Y hours]  
**Type:** [Theory/Practical/Reference/Advanced]  
**Prerequisites:** [List or "None"]

---

## Overview

[2-3 paragraph description of what this module covers and why it matters]

**What you will learn:**
- [Learning objective 1]
- [Learning objective 2]
- [Learning objective 3]

---

## Table of Contents

- [Part 1: Topic Name](#part-1-topic-name)
- [Part 2: Topic Name](#part-2-topic-name)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: [Topic Name]

[Content with explanations, examples, code blocks, ASCII diagrams]

---

## Part 2: [Topic Name]

[Content...]

---

## Exercises

### Exercise [Module].[Number]: [Title]
[Clear instructions for hands-on practice]

[Minimum 5 exercises per module]

---

## Knowledge Check

Answer these questions to confirm your understanding:

1. [Question 1]
2. [Question 2]
...
[Minimum 8 questions per module]

---

## Platform Comparison

| Concept | Claude Code | OpenCode | Notes |
|---------|-------------|----------|-------|
| [Concept] | [CC implementation] | [OC implementation] | [Additional context] |

---

## Quick Reference

[Tables, cheatsheets, command summaries for this module]

---

## Summary

In this module, you learned:
- [Key takeaway 1]
- [Key takeaway 2]
- [Key takeaway 3]

---

## Next Steps

[Transition text to next module with link]

Continue to [Module X: Title](../XX-module-name/README.md).
```

### Content Guidelines

1. **Write for beginners** - Assume the reader needs context and explanation
2. **Include practical examples** - Every concept should have a code example
3. **Use ASCII diagrams** - Visualize workflows and architectures
4. **Include comparison tables** - Help readers understand differences
5. **Make exercises actionable** - Readers should be able to complete them
6. **Reference official docs** - Link to source documentation
7. **Keep platform mapping current** - Every module needs the comparison table

### Platform Mapping Requirements

Every module MUST include a Platform Comparison section showing:
- Equivalent concepts between Claude Code and OpenCode
- Command/syntax differences
- Feature availability (use "N/A" for platform-specific features)
- Configuration location differences

---

## Agent Handoff Protocol

### When to Hand Off

Agents should initiate handoff when:
- Context usage approaches 60% capacity
- A natural breakpoint is reached (module completion)
- Complex research is needed that would benefit from fresh context

### Handoff Document Location

`learning-guide/.ai/HANDOFF.md`

### Handoff Process

1. **Before stopping:**
   - Update HANDOFF.md with current progress
   - List exactly what was completed
   - List exactly what remains
   - Note any issues or decisions made

2. **Handoff document must include:**
   - Last updated timestamp
   - Modules completed (with quality checklist)
   - Current module in progress (with section details)
   - Remaining work prioritized
   - Critical notes for next agent
   - Specific instructions on where to continue

### Quality Checklist for Each Module

Before marking a module complete, verify:
- [ ] All sections from template present
- [ ] Platform comparison table included
- [ ] Minimum 5 exercises included
- [ ] Minimum 8 knowledge check questions
- [ ] Quick reference section populated
- [ ] Links to next/previous modules work
- [ ] Code examples are accurate and tested
- [ ] Official documentation referenced where appropriate

---

## Estimated Timeline

At 5-10 hours/week learner pace:

| Weeks | Modules | Milestone |
|-------|---------|-----------|
| 1-2 | 00-02 | Foundation through Getting Started |
| 3-4 | 03-05 | Core Tools through Memory/Context |
| 5-6 | 06-08 | Commands through Skills |
| 7-8 | 09-11 | Agents through MCP |
| 9-10 | 12-14 | Plugins through CI/CD |
| 11-12 | 15-17 | Providers through Advanced |
| 13 | Bonus | Neovim, Local LLM |
| 14 | Project | Capstone completion |

**Total: ~14 weeks for complete curriculum**

---

## Revision History

| Date | Author | Changes |
|------|--------|---------|
| 2026-01-19 | Initial Agent | Created master plan document |

---

## Final Notes for Agents

1. **Always read this document first** before creating any content
2. **Check HANDOFF.md** for current progress before starting work
3. **Reference official documentation** for accuracy
4. **Follow the template exactly** for consistency
5. **Update HANDOFF.md** when stopping work
6. **Prioritize CI/CD module** - it's marked as CRITICAL for this learner
