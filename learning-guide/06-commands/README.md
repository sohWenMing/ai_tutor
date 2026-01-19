# Module 06: Commands

> *"With great power comes great slash commands."*

**Duration:** 2-3 hours  
**Type:** Practical Reference  
**Prerequisites:** Module 05 (Memory and Context)

---

## Overview

Slash commands give you direct control over your agentic coding session. They let you manage context, undo changes, check costs, and configure behavior without writing natural language prompts.

This module covers all built-in commands and teaches you how to create custom commands for your workflow.

**What you will learn:**
- Built-in slash commands
- Session management commands
- Git integration commands
- Creating custom commands
- Command patterns and best practices

---

## Table of Contents

- [Part 1: Command Basics](#part-1-command-basics)
- [Part 2: Context Commands](#part-2-context-commands)
- [Part 3: Session Commands](#part-3-session-commands)
- [Part 4: Git Commands](#part-4-git-commands)
- [Part 5: Custom Commands](#part-5-custom-commands)
- [Part 6: Command Patterns](#part-6-command-patterns)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Command Basics

### What Are Slash Commands?

Slash commands start with `/` and provide direct control:

```
> /help              ← Command
> Fix the bug        ← Natural language prompt
> /undo              ← Command
> Add tests          ← Natural language prompt
```

### Command vs. Prompt

| Type | Purpose | Example |
|------|---------|---------|
| **Command** | Control the session | `/clear`, `/undo` |
| **Prompt** | Give instructions to agent | "Fix the authentication" |

### Getting Help

```
> /help

Available commands:
  /help          Show this help message
  /clear         Clear conversation history
  /compact       Compress conversation history
  /undo          Undo last file change
  /redo          Redo undone change
  /cost          Show token usage and cost
  /model         Show or change current model
  ...
```

---

## Part 2: Context Commands

### /clear - Reset Context

Completely clears the conversation history:

```
> /clear

Conversation cleared. Starting fresh.

> [New prompt starts with clean context]
```

**When to use:**
- Starting a completely new task
- Context is polluted with irrelevant history
- Agent is confused by contradictory past messages
- You want to "start over"

**Note:** AGENTS.md/CLAUDE.md is still loaded after clear.

### /compact - Compress History

Summarizes conversation history to save context:

```
> /compact

Compressing conversation history...

Summary of session:
- Fixed null pointer in auth.js (line 47)
- Added input validation to form handlers
- Created tests for ValidationService
- Remaining: Update API documentation

Context reduced from 45K to 8K tokens.
```

**When to use:**
- Context is filling up but you want to continue
- You want to preserve important information
- Session has evolved through many iterations
- Before starting a related but distinct subtask

### /clear vs /compact Decision Tree

```
Need to continue current work?
├── Yes → Use /compact
│         Preserves context summary
│         Reduces token usage
│         Maintains continuity
│
└── No → Use /clear
         Fresh start
         No prior context
         Clean slate
```

---

## Part 3: Session Commands

### /cost - Token Usage

Shows how many tokens you've used and estimated cost:

```
> /cost

Session Statistics:
─────────────────────────────────
Input tokens:      45,234
Output tokens:     12,456
Total tokens:      57,690
Estimated cost:    $0.42

Context usage:     28% (57K / 200K)
─────────────────────────────────
```

**Why it matters:**
- Track spending on API calls
- Monitor context usage
- Know when to clear/compact
- Budget planning

### /model - Model Selection

View or change the active model:

```
> /model

Current model: claude-3-5-sonnet-20241022

Available models:
- claude-3-5-sonnet-20241022 (current)
- claude-3-opus-20240229
- claude-3-haiku-20240307
```

Change models:

```
> /model claude-3-opus-20240229

Model changed to claude-3-opus-20240229
```

**When to change models:**
| Situation | Recommended Model |
|-----------|------------------|
| Complex reasoning | Opus (more capable) |
| Fast simple tasks | Haiku (faster, cheaper) |
| Balanced work | Sonnet (default) |

### /status - Session Status

Shows current session state:

```
> /status

Session Status:
─────────────────────────────────
Working directory: ~/projects/myapp
Model:             claude-3-5-sonnet
Provider:          anthropic
Mode:              Build
Context:           28% used
Session duration:  45 minutes
Files modified:    3
─────────────────────────────────
```

---

## Part 4: Git Commands

### /undo - Revert Changes

Reverts the last file change made by the agent:

```
> Add error handling to processOrder

[Agent modifies src/services/order.js]

> Actually, I don't like that approach

> /undo

Reverted changes to src/services/order.js
```

**Important notes:**
- Only undoes file system changes
- Doesn't undo shell commands (npm install, git commit, etc.)
- May undo multiple files if last action touched multiple files
- Works like a stack (multiple undos possible)

### /redo - Restore Changes

Restores changes that were undone:

```
> /undo
Reverted changes to order.js

> Wait, actually that was fine

> /redo
Restored changes to order.js
```

### Git Integration

The agent can use git commands via Shell, but understanding git state helps:

```
> What's the current git status?

[Agent runs: git status]

On branch feature/auth
Changes not staged for commit:
  modified:   src/auth.js
  modified:   src/middleware.js

Untracked files:
  src/utils/validation.js
```

**Useful git-related prompts:**

```
# Review changes before commit
> Show me all the changes we've made this session

# Commit with good message
> Commit these changes with an appropriate commit message

# Create a branch for experimental work
> Create a new branch called experiment/new-cache
```

---

## Part 5: Custom Commands

### Why Custom Commands?

Repetitive prompts can become custom commands:

```
Before (repetitive):
> Run tests and show me only failures
> Run tests and show me only failures
> Run tests and show me only failures

After (custom command):
> /test-failures
```

### Creating Custom Commands

**OpenCode (opencode.json):**

```json
{
  "commands": {
    "test-failures": {
      "description": "Run tests showing only failures",
      "command": "npm test -- --onlyFailures"
    },
    "lint-fix": {
      "description": "Run linter with auto-fix",
      "command": "npm run lint -- --fix"
    },
    "review": {
      "description": "Show git diff for review",
      "prompt": "Show me git diff for all changed files and summarize the changes"
    }
  }
}
```

**Claude Code (settings):**

```json
{
  "customCommands": [
    {
      "name": "test-failures",
      "description": "Run tests showing only failures",
      "action": "shell",
      "command": "npm test -- --onlyFailures"
    }
  ]
}
```

### Command Types

| Type | Purpose | Example |
|------|---------|---------|
| **Shell** | Run terminal command | `npm test` |
| **Prompt** | Send prompt to agent | "Summarize changes" |
| **Macro** | Multiple actions | Shell + Prompt |

### Advanced Custom Commands

**Parameterized commands:**

```json
{
  "commands": {
    "component": {
      "description": "Create a new React component",
      "prompt": "Create a new React component called $1 with props: $2"
    }
  }
}
```

Usage:
```
> /component UserProfile "name: string, avatar: string"
```

**Multi-step commands:**

```json
{
  "commands": {
    "prepare-pr": {
      "description": "Prepare a pull request",
      "steps": [
        { "type": "shell", "command": "npm test" },
        { "type": "shell", "command": "npm run lint" },
        { "type": "prompt", "text": "Summarize all changes for a PR description" }
      ]
    }
  }
}
```

---

## Part 6: Command Patterns

### Pattern 1: Start of Session

```
> /status              # Check current state
> /cost               # Note starting cost
> [Start working]
```

### Pattern 2: Context Management

```
[Work for a while...]
> /cost               # Check context usage

If > 60%:
> /compact            # Compress history

If > 80%:
> /clear              # Start fresh with summary
```

### Pattern 3: Experimental Changes

```
> /status             # Note current state
> Let's try a different approach to the cache

[Agent makes changes]

> Hmm, doesn't work well
> /undo               # Revert experimental change

> Let's try another approach instead
```

### Pattern 4: Review and Commit

```
> Show me the git diff

[Review changes]

> /review             # Custom command for summarized review
> Commit these changes with message "[type]: description"
```

### Pattern 5: End of Session

```
> /cost               # Check final cost
> /compact            # Save context summary

> Create a handoff note summarizing:
> - What we accomplished
> - What's left to do
> - Any blockers or notes

[End session]
```

### Common Command Sequences

**Quick bug fix:**
```
/clear → [fix bug] → /undo if needed → [commit]
```

**Long refactoring:**
```
[work] → /compact → [work] → /compact → [work] → /clear
```

**Exploration:**
```
[explore] → /undo → [try again] → /undo → [try again] → [keep]
```

---

## Exercises

### Exercise 6.1: Basic Commands

Practice each basic command:

1. Start a session and use `/help` to see all commands
2. Use `/status` to check session state
3. Use `/cost` to check token usage
4. Use `/model` to see available models

### Exercise 6.2: Context Management

1. Start a session and work until context is 30%+ used
2. Use `/compact` and observe the summary
3. Continue working
4. Use `/clear` and compare the experience
5. Document when each felt more appropriate

### Exercise 6.3: Undo/Redo Practice

1. Ask the agent to make a change
2. Use `/undo` to revert it
3. Use `/redo` to restore it
4. Make another change
5. Practice multiple levels of undo
6. Document the limits you discover

### Exercise 6.4: Create Custom Commands

Create these custom commands for your workflow:

1. `/test` - Run your test suite
2. `/lint` - Run your linter
3. `/status-all` - Show git status and branch info
4. `/review` - Summarize changes made this session
5. `/todo` - Find all TODO comments in the codebase

Test each command and refine as needed.

### Exercise 6.5: Command Sequences

Practice these command sequences:

1. **Session start sequence**: Status check, cost baseline, begin work
2. **Context management sequence**: Work until 50%, compact, continue
3. **Experimental sequence**: Try change, undo, try different approach
4. **Session end sequence**: Review, cost check, create handoff

### Exercise 6.6: Custom Workflow

Design a custom command workflow for your specific project:

1. Identify 5 repetitive tasks in your workflow
2. Create custom commands for each
3. Test them in real scenarios
4. Document and share with your team

---

## Knowledge Check

1. What's the difference between `/clear` and `/compact`?

2. When should you use `/undo` vs. git revert?

3. How do you check your current token usage?

4. What does `/model` do?

5. Name three situations where you should use `/compact`.

6. How do you create a custom command in OpenCode?

7. What's the difference between a shell command and a prompt command?

8. What's the recommended context percentage to trigger `/compact`?

9. Can `/undo` revert a `git commit`? Why or why not?

10. What information should you check at the end of a session?

---

## Platform Comparison

| Command | Claude Code | OpenCode | Notes |
|---------|-------------|----------|-------|
| Help | `/help` | `/help` | Same |
| Clear | `/clear` | `/clear` | Same |
| Compact | `/compact` | `/compact` | Same |
| Undo | `/undo` | `/undo` | Same |
| Redo | `/redo` | `/redo` | Same |
| Cost | `/cost` | `/cost` | Same |
| Model | `/model` | `/model` | Same |
| Init | N/A | `/init` | OpenCode only |
| Connect | N/A | `/connect` | OpenCode only |
| Share | N/A | `/share` | OpenCode only |
| Bug report | `/bug` | N/A | Claude Code only |
| Custom commands | settings.json | opencode.json | Different config |

---

## Quick Reference

### Essential Commands

| Command | Purpose |
|---------|---------|
| `/help` | Show available commands |
| `/clear` | Reset conversation |
| `/compact` | Compress history |
| `/undo` | Revert last change |
| `/redo` | Restore undone change |
| `/cost` | Show token usage |
| `/model` | View/change model |
| `/status` | Session information |

### Context Decision Guide

| Context % | Recommended Action |
|-----------|-------------------|
| 0-40% | Continue working |
| 40-60% | Consider `/compact` |
| 60-80% | Use `/compact` |
| 80%+ | Use `/clear` or new session |

### Custom Command Template

```json
{
  "commands": {
    "name": {
      "description": "What it does",
      "command": "shell command"
    }
  }
}
```

### Session Workflow

```
Start:   /status → /cost → [work]
During:  [work] → /cost → /compact (if needed) → [work]
End:     /cost → /compact → [handoff]
```

---

## Summary

In this module, you learned:

- **Command basics**: Slash commands for direct session control
- **Context commands**: `/clear` vs `/compact` for managing context
- **Session commands**: `/cost`, `/model`, `/status` for monitoring
- **Git integration**: `/undo`, `/redo`, and git-related workflows
- **Custom commands**: Creating reusable commands for your workflow
- **Command patterns**: Common sequences for different scenarios

Commands are your control panel for agentic sessions. Master them to maintain efficient, cost-effective, and productive coding sessions.

---

## Next Steps

Now that you can control your sessions, let's learn how to work safely with proper permissions and security practices.

Continue to [Module 07: Permissions and Security](../07-permissions-and-security/README.md).
