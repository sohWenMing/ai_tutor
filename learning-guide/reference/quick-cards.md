# Quick Reference Cards

> One-page summaries for rapid lookup during daily work

---

## Card 1: Core Tools

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CORE TOOLS REFERENCE                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  FILE OPERATIONS                                                    │
│  ─────────────────                                                  │
│  Read     - View file contents (line numbers, ranges)               │
│  Write    - Create new files or overwrite existing                  │
│  Edit     - Modify specific parts of existing files                 │
│  LS       - List directory contents                                 │
│                                                                     │
│  SEARCH OPERATIONS                                                  │
│  ─────────────────                                                  │
│  Grep     - Search file contents (regex supported)                  │
│  Glob     - Find files by name pattern                              │
│  Semantic - Search by meaning/concept                               │
│                                                                     │
│  EXECUTION                                                          │
│  ─────────────────                                                  │
│  Shell    - Run terminal commands                                   │
│  WebSearch - Search the internet                                    │
│                                                                     │
│  TOOL SELECTION GUIDE                                               │
│  ─────────────────────                                              │
│  "Find file by name"     → Glob                                     │
│  "Search content"        → Grep (exact), Semantic (concept)         │
│  "View file"            → Read                                      │
│  "Create/replace file"   → Write                                    │
│  "Modify part of file"   → Edit                                     │
│  "Run command"          → Shell                                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Card 2: Prompt Patterns (CRISP Framework)

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CRISP PROMPTING FRAMEWORK                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  C - CONTEXT                                                        │
│      What's the situation? Project, language, constraints           │
│                                                                     │
│  R - ROLE                                                           │
│      Who should the AI be? Expert, reviewer, mentor                 │
│                                                                     │
│  I - INSTRUCTIONS                                                   │
│      What should be done? Clear, specific actions                   │
│                                                                     │
│  S - SPECIFICS                                                      │
│      Details: file paths, function names, requirements              │
│                                                                     │
│  P - PERSPECTIVE                                                    │
│      Output format, style, constraints                              │
│                                                                     │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  COMMON PATTERNS                                                    │
│                                                                     │
│  Surgical Edit:  "In @file.py, change X to Y in the Z function"    │
│  Scaffold:       "Create a new [type] that [does X] with [tech]"   │
│  Bug Hunt:       "Debug why [symptom] when [trigger]"              │
│  Refactor:       "Refactor [target] to [improvement]"              │
│  Explain:        "Explain how [thing] works in [context]"          │
│                                                                     │
│  ANTI-PATTERNS (avoid)                                              │
│  × "Fix my code" (too vague)                                        │
│  × "Make it better" (no criteria)                                   │
│  × "Do everything" (too broad)                                      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Card 3: Memory and Context

```
┌─────────────────────────────────────────────────────────────────────┐
│                     MEMORY & CONTEXT MANAGEMENT                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  AGENTS.MD STRUCTURE                                                │
│  ─────────────────────                                              │
│  # Project Name                                                     │
│  Brief description                                                  │
│                                                                     │
│  ## Tech Stack                                                      │
│  - Language, frameworks, tools                                      │
│                                                                     │
│  ## Architecture                                                    │
│  - Key directories and their purpose                                │
│                                                                     │
│  ## Conventions                                                     │
│  - Coding standards, patterns used                                  │
│                                                                     │
│  ## Current Focus                                                   │
│  - What you're working on now                                       │
│                                                                     │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  CONTEXT OPTIMIZATION                                               │
│                                                                     │
│  ✓ Front-load important info (beginning of context)                 │
│  ✓ Repeat key constraints at end of prompt                          │
│  ✓ Use /compact when approaching limits                             │
│  ✓ Reference @files instead of pasting code                         │
│  ✓ Clear irrelevant context with /clear                             │
│                                                                     │
│  WARNING SIGNS (context exhaustion)                                 │
│  • Agent forgets earlier instructions                               │
│  • Repeated questions about already-discussed topics                │
│  • Quality degradation in responses                                 │
│                                                                     │
│  COMMANDS                                                           │
│  /clear    - Reset conversation                                     │
│  /compact  - Summarize and compress context                         │
│  /status   - Check current usage                                    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Card 4: Commands Quick Reference

```
┌─────────────────────────────────────────────────────────────────────┐
│                      COMMANDS QUICK REFERENCE                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  SESSION COMMANDS                                                   │
│  ─────────────────                                                  │
│  /help           Show available commands                            │
│  /clear          Clear conversation history                         │
│  /compact        Compress context                                   │
│  /status         Show session status                                │
│  /cost           Show token usage and cost                          │
│  /model          Show or change model                               │
│  /undo           Undo last action                                   │
│  /redo           Redo undone action                                 │
│                                                                     │
│  PROJECT COMMANDS                                                   │
│  ─────────────────                                                  │
│  /init           Initialize project with AGENTS.md                  │
│  /share          Share conversation                                 │
│                                                                     │
│  MODE COMMANDS                                                      │
│  ─────────────────                                                  │
│  Tab             Toggle Plan/Build mode                             │
│  Plan mode       Read-only, focused planning                        │
│  Build mode      Full tool access, execution                        │
│                                                                     │
│  FILE REFERENCES                                                    │
│  ─────────────────                                                  │
│  @filename       Reference a file                                   │
│  @folder/        Reference a directory                              │
│                                                                     │
│  PROVIDER COMMANDS (OpenCode)                                       │
│  ─────────────────                                                  │
│  /connect        Connect to a provider                              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Card 5: Permissions and Security

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PERMISSIONS & SECURITY                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  PERMISSION MODES                                                   │
│  ─────────────────                                                  │
│  ask         - Prompt before each action (safest)                   │
│  auto-approve - Execute without confirmation                        │
│  deny        - Block specific tools/paths                           │
│                                                                     │
│  CONFIGURATION (opencode.json)                                      │
│  ─────────────────                                                  │
│  {                                                                  │
│    "permissions": {                                                 │
│      "tools": {                                                     │
│        "allowed": ["Read", "Edit", "Grep"],                        │
│        "disabled": ["Shell"]                                        │
│      },                                                             │
│      "paths": {                                                     │
│        "deny": ["secrets/", ".env"]                                 │
│      }                                                              │
│    }                                                                │
│  }                                                                  │
│                                                                     │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  NEVER EXPOSE IN PROMPTS                                            │
│  × API keys                   × Database passwords                  │
│  × Private keys              × Auth tokens                          │
│  × Customer data             × Internal URLs                        │
│                                                                     │
│  SAFETY CHECKLIST                                                   │
│  ☐ Reviewed permissions before starting                             │
│  ☐ Sensitive paths excluded                                         │
│  ☐ .env files in deny list                                          │
│  ☐ Review mode on for destructive operations                        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Card 6: CI/CD Integration

```
┌─────────────────────────────────────────────────────────────────────┐
│                       CI/CD INTEGRATION                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  GITHUB ACTIONS BASIC WORKFLOW                                      │
│  ─────────────────────────────                                      │
│  name: AI Code Review                                               │
│  on:                                                                │
│    pull_request:                                                    │
│      types: [opened, synchronize]                                   │
│  jobs:                                                              │
│    review:                                                          │
│      runs-on: ubuntu-latest                                         │
│      steps:                                                         │
│        - uses: actions/checkout@v4                                  │
│          with:                                                      │
│            fetch-depth: 0                                           │
│        - name: Run review                                           │
│          env:                                                       │
│            ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}     │
│          run: |                                                     │
│            opencode --prompt "Review the PR changes"                │
│                                                                     │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  COMMON USE CASES                                                   │
│  ─────────────────                                                  │
│  • Automated code review on PRs                                     │
│  • Test generation for new code                                     │
│  • Documentation updates                                            │
│  • Release notes generation                                         │
│  • Dependency update PRs                                            │
│                                                                     │
│  COST CONTROL                                                       │
│  ─────────────────                                                  │
│  • Skip on [skip-ai] in commit message                              │
│  • Limit to specific file patterns                                  │
│  • Use smaller models for simple tasks                              │
│  • Set monthly budget limits                                        │
│  • Cache prompt prefixes when possible                              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Card 7: Provider Configuration

```
┌─────────────────────────────────────────────────────────────────────┐
│                     PROVIDER CONFIGURATION                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ANTHROPIC                                                          │
│  ─────────────────                                                  │
│  export ANTHROPIC_API_KEY="sk-ant-..."                              │
│  Models: claude-sonnet-4-20250514, claude-opus-4-20250514           │
│                                                                     │
│  OPENAI                                                             │
│  ─────────────────                                                  │
│  export OPENAI_API_KEY="sk-..."                                     │
│  Models: gpt-4o, gpt-4-turbo                                        │
│                                                                     │
│  OLLAMA (Local)                                                     │
│  ─────────────────                                                  │
│  ollama serve                                                       │
│  Models: codellama:7b, qwen2.5-coder:7b                            │
│                                                                     │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  opencode.json CONFIG                                               │
│  ─────────────────                                                  │
│  {                                                                  │
│    "provider": "anthropic",                                         │
│    "providers": {                                                   │
│      "anthropic": { "apiKey": "${ANTHROPIC_API_KEY}" },            │
│      "openai": { "apiKey": "${OPENAI_API_KEY}" },                  │
│      "ollama": { "apiBase": "http://localhost:11434" }             │
│    }                                                                │
│  }                                                                  │
│                                                                     │
│  MODEL SELECTION GUIDE                                              │
│  ─────────────────────                                              │
│  Complex reasoning  → Claude Opus / GPT-4                           │
│  Daily coding       → Claude Sonnet / GPT-4o                        │
│  Simple tasks       → Local models (cost-free)                      │
│  Speed critical     → Smaller/local models                          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Card 8: Troubleshooting Quick Reference

```
┌─────────────────────────────────────────────────────────────────────┐
│                   TROUBLESHOOTING QUICK REFERENCE                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  COMMON ISSUES                                                      │
│                                                                     │
│  "Authentication failed"                                            │
│  → Check API key is set: echo $ANTHROPIC_API_KEY                    │
│  → Verify key is valid (not expired)                                │
│  → Check for typos in environment variable name                     │
│                                                                     │
│  "Context limit exceeded"                                           │
│  → Use /compact to compress context                                 │
│  → Start fresh with /clear                                          │
│  → Reference @files instead of pasting code                         │
│                                                                     │
│  "Tool execution failed"                                            │
│  → Check file/path permissions                                      │
│  → Verify path exists                                               │
│  → Check tool is not in disabled list                               │
│                                                                     │
│  "Agent seems confused/forgets"                                     │
│  → You're hitting context limits                                    │
│  → /compact or /clear and restart                                   │
│  → Update AGENTS.md with current context                            │
│                                                                     │
│  "Responses are slow"                                               │
│  → Large files in context? Reference @file                          │
│  → Complex prompt? Break into smaller steps                         │
│  → Network issues? Check connectivity                               │
│                                                                     │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  RECOVERY COMMANDS                                                  │
│  /clear   - Reset conversation                                      │
│  /undo    - Undo last action                                        │
│  /status  - Check current state                                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Card 9: Skills and Agents

```
┌─────────────────────────────────────────────────────────────────────┐
│                       SKILLS & AGENTS                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  SKILLS = Agent-invoked capabilities                                │
│  ──────                                                             │
│  • Analysis skills (code review, security scan)                     │
│  • Generation skills (docs, tests, boilerplate)                     │
│  • Transformation skills (refactor, format, migrate)                │
│  • Verification skills (lint, type-check, validate)                 │
│                                                                     │
│  SUB-AGENTS = Specialized task executors                            │
│  ──────────                                                         │
│  • Explore agent - Codebase navigation                              │
│  • Plan agent - Task decomposition                                  │
│  • Custom agents - Your specialized workers                         │
│                                                                     │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  WHEN TO USE WHAT                                                   │
│                                                                     │
│  Commands  → User-triggered, immediate action                       │
│  Skills    → Agent-triggered, context-aware                         │
│  Sub-agents → Delegated work, focused context                       │
│  Hooks     → Automated triggers on events                           │
│                                                                     │
│  COORDINATION PATTERNS                                              │
│                                                                     │
│  Sequential:   A → B → C                                            │
│  Parallel:     A, B, C (concurrent)                                 │
│  Hierarchical: Main → Sub1, Sub2                                    │
│  Consultation: Ask specialist, return                               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Card 10: Platform Comparison (Claude Code vs OpenCode)

```
┌─────────────────────────────────────────────────────────────────────┐
│                CLAUDE CODE vs OPENCODE COMPARISON                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  CONCEPT              │ CLAUDE CODE      │ OPENCODE                 │
│  ─────────────────────┼──────────────────┼────────────────────      │
│  CLI command          │ claude           │ opencode                 │
│  Project memory       │ CLAUDE.md        │ AGENTS.md                │
│  Configuration        │ .claude/         │ opencode.json            │
│  Authentication       │ Anthropic only   │ Multi-provider           │
│  Local models         │ No               │ Yes (Ollama)             │
│  Managed service      │ N/A              │ OpenCode Zen             │
│                                                                     │
│  Shell tool           │ Bash             │ Shell                    │
│  Sub-agents           │ Subagents        │ Agents                   │
│  Connect provider     │ N/A              │ /connect                 │
│                                                                     │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  KEY DIFFERENCES                                                    │
│                                                                     │
│  OpenCode advantages:                                               │
│  ✓ Multi-provider support (Anthropic, OpenAI, local)               │
│  ✓ Open source                                                      │
│  ✓ Neovim integration (opencode.nvim)                               │
│  ✓ More configuration options                                       │
│                                                                     │
│  Claude Code advantages:                                            │
│  ✓ Deep Anthropic integration                                       │
│  ✓ Enterprise features                                              │
│  ✓ Official support                                                 │
│                                                                     │
│  Both share: Core tools, MCP, Skills, Hooks                         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Usage Tips

1. **Print these cards** - Keep physical copies at your desk
2. **Digital access** - Bookmark for quick lookup
3. **Customize** - Add your own notes and shortcuts
4. **Update** - Refresh as you learn new patterns
5. **Share** - Help teammates ramp up quickly

---

## See Also

- [Troubleshooting Playbook](troubleshooting-playbook.md) - Detailed problem solving
- [Security Checklist](security-checklist.md) - Safety verification
- [Cost Calculator](cost-calculator.md) - Budget planning
- [Glossary](glossary.md) - Term definitions
