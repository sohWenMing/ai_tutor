# Module 10: Hooks and Automation

> *"The art of automation is not to do things faster, but to never have to do them again."*

**Duration:** 4-5 hours  
**Type:** Advanced Feature  
**Prerequisites:** [Module 09: Agents and Sub-Agents](../09-agents-and-subagents/README.md)

---

## Overview

Hooks are one of the most powerful features in agentic coding tools, allowing you to intercept and extend the agent's behavior at critical points during execution. Think of hooks like middleware in web frameworks—they let you add custom logic that runs before or after specific agent actions without modifying the core system.

This module teaches you how to use lifecycle hooks to automate quality checks, enforce standards, log activities, send notifications, and build sophisticated workflows that integrate seamlessly with your existing development processes.

By mastering hooks, you transform your AI coding assistant from a reactive tool into a proactive partner that automatically enforces your team's conventions and workflows.

**What you will learn:**
- Understanding the hook lifecycle and available hook points
- Configuring hooks in your project and user settings
- Writing custom hook scripts for validation, logging, and automation
- Using hooks with sub-agents for coordinated workflows
- Common hook patterns used in professional development

---

## Table of Contents

- [Part 1: Understanding Hooks](#part-1-understanding-hooks)
- [Part 2: Hook Configuration](#part-2-hook-configuration)
- [Part 3: Creating Custom Hook Scripts](#part-3-creating-custom-hook-scripts)
- [Part 4: Hook Patterns and Use Cases](#part-4-hook-patterns-and-use-cases)
- [Part 5: Sub-Agent Hooks](#part-5-sub-agent-hooks)
- [Part 6: Advanced Hook Techniques](#part-6-advanced-hook-techniques)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Understanding Hooks

### What Are Hooks?

Hooks are user-defined scripts or commands that execute at specific points in the agent's operation lifecycle. They provide interception points where you can:

- **Inspect** what the agent is about to do
- **Validate** that actions meet your requirements
- **Modify** behavior by returning control signals
- **Log** activities for audit trails
- **Notify** external systems of events
- **Block** dangerous or unwanted actions

```
┌─────────────────────────────────────────────────────────────────┐
│                    HOOK LIFECYCLE                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   User Prompt ──▶ Agent Planning ──▶ Tool Selection             │
│                                            │                     │
│                                            ▼                     │
│                                   ┌───────────────┐             │
│                                   │ PreToolUse    │◀── Hook 1   │
│                                   │ Hook Fires    │             │
│                                   └───────┬───────┘             │
│                                           │                      │
│                          ┌────────────────┼────────────────┐    │
│                          │ Block?         │ Allow?          │    │
│                          ▼                ▼                 │    │
│                     [Skip Tool]    [Execute Tool]          │    │
│                                           │                 │    │
│                                           ▼                 │    │
│                                   ┌───────────────┐        │    │
│                                   │ PostToolUse   │◀── Hook 2   │
│                                   │ Hook Fires    │             │
│                                   └───────┬───────┘             │
│                                           │                      │
│                                           ▼                      │
│                                   [Continue or Stop]            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Available Hook Points

Different platforms offer various hook points. Here are the most common:

| Hook Point | Trigger | Use Cases |
|------------|---------|-----------|
| **PreToolUse** | Before any tool executes | Validation, blocking, logging |
| **PostToolUse** | After any tool completes | Logging, notifications, cleanup |
| **PreFileWrite** | Before writing to a file | Format validation, backup |
| **PostFileWrite** | After a file is written | Linting, testing, commits |
| **PreShellExecute** | Before running shell command | Security check, allowlist |
| **PostShellExecute** | After shell command completes | Error handling, logging |
| **SessionStart** | When a session begins | Setup, load preferences |
| **SessionEnd** | When a session ends | Cleanup, final report |
| **Notification** | When agent wants to notify | Custom notification routing |

### Hook Execution Flow

```
┌─────────────────────────────────────────────────────────────┐
│                     HOOK EXECUTION DETAIL                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Event Triggers                                          │
│     └──▶ Agent attempts to use a tool                       │
│                                                              │
│  2. Hook Invoked                                            │
│     └──▶ Your script receives event data as JSON           │
│                                                              │
│  3. Script Processes                                        │
│     └──▶ Validate, log, or perform custom logic            │
│                                                              │
│  4. Script Returns                                          │
│     └──▶ Exit code and optional JSON response              │
│                                                              │
│  5. Agent Responds                                          │
│     ├──▶ Exit 0: Continue normally                         │
│     ├──▶ Exit 0 + JSON: Use modified parameters            │
│     └──▶ Exit non-0: Block/skip the action                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Why Use Hooks?

**1. Enforce Code Standards**
```bash
# PreFileWrite hook checks formatting
if ! prettier --check "$FILE_PATH" 2>/dev/null; then
    echo "File would not pass formatting check"
    exit 1  # Block the write
fi
```

**2. Security Gates**
```bash
# PreShellExecute hook blocks dangerous commands
if echo "$COMMAND" | grep -qE "(rm -rf|sudo|chmod 777)"; then
    echo "Potentially dangerous command blocked"
    exit 1
fi
```

**3. Automatic Documentation**
```bash
# PostFileWrite hook updates changelog
echo "[$(date)] Modified: $FILE_PATH" >> .changelog
```

**4. Integration with External Systems**
```bash
# PostToolUse hook notifies Slack
curl -X POST "$SLACK_WEBHOOK" \
    -H "Content-Type: application/json" \
    -d "{\"text\": \"Agent completed: $TOOL_NAME\"}"
```

---

## Part 2: Hook Configuration

### Configuration Locations

Hooks can be configured at multiple levels, with more specific configurations taking precedence:

```
┌─────────────────────────────────────────────────────────────┐
│                 CONFIGURATION HIERARCHY                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. User-Level (Global)                                     │
│     └── ~/.config/opencode/config.json                      │
│         Applied to ALL projects                              │
│                                                              │
│  2. Project-Level                                           │
│     └── ./opencode.json or .opencode/config.json            │
│         Applied to current project                           │
│                                                              │
│  3. Sub-Agent Level                                         │
│     └── Agent frontmatter                                   │
│         Applied to specific sub-agent only                   │
│                                                              │
│  Priority: Sub-Agent > Project > User                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Basic Hook Configuration

**OpenCode Configuration (opencode.json):**

```json
{
  "hooks": {
    "preToolUse": {
      "command": "./.opencode/hooks/pre-tool.sh",
      "timeout": 5000
    },
    "postToolUse": {
      "command": "./.opencode/hooks/post-tool.sh",
      "timeout": 5000
    },
    "preFileWrite": {
      "command": "./.opencode/hooks/pre-write.sh",
      "timeout": 3000
    },
    "postFileWrite": {
      "command": "./.opencode/hooks/post-write.sh",
      "timeout": 10000
    }
  }
}
```

**Claude Code Configuration (settings.json):**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "*",
        "hooks": ["./.claude/hooks/pre-tool.sh"]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": ["./.claude/hooks/post-file-change.sh"]
      }
    ]
  }
}
```

### Hook Matchers

Matchers let you run hooks only for specific tools or patterns:

```json
{
  "hooks": {
    "preToolUse": {
      "matchers": [
        {
          "pattern": "Shell",
          "command": "./.opencode/hooks/validate-shell.sh"
        },
        {
          "pattern": "Write|Edit",
          "command": "./.opencode/hooks/validate-file.sh"
        },
        {
          "pattern": "*",
          "command": "./.opencode/hooks/log-all.sh"
        }
      ]
    }
  }
}
```

### Matcher Pattern Syntax

| Pattern | Matches |
|---------|---------|
| `*` | All tools |
| `Shell` | Only Shell tool |
| `Shell\|Bash` | Shell OR Bash |
| `Write\|Edit\|Delete` | Any file modification |
| `!Shell` | Everything except Shell |

### Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `command` | string | required | Script/command to execute |
| `timeout` | number | 5000 | Max execution time (ms) |
| `enabled` | boolean | true | Enable/disable hook |
| `async` | boolean | false | Non-blocking execution |
| `env` | object | {} | Additional environment variables |

**Example with all options:**

```json
{
  "hooks": {
    "postFileWrite": {
      "command": "./.opencode/hooks/lint-and-test.sh",
      "timeout": 30000,
      "enabled": true,
      "async": false,
      "env": {
        "LINT_STRICT": "true",
        "AUTO_FIX": "false"
      }
    }
  }
}
```

---

## Part 3: Creating Custom Hook Scripts

### Hook Script Basics

Hook scripts receive context through environment variables and standard input:

```bash
#!/bin/bash
# .opencode/hooks/pre-tool.sh

# Environment variables available:
# HOOK_EVENT      - The hook type (preToolUse, postToolUse, etc.)
# TOOL_NAME       - Name of the tool being used
# SESSION_ID      - Current session identifier
# PROJECT_ROOT    - Root directory of the project
# TIMESTAMP       - ISO timestamp of the event

# Detailed event data comes via stdin as JSON
EVENT_DATA=$(cat)

# Parse JSON (requires jq)
TOOL=$(echo "$EVENT_DATA" | jq -r '.tool')
PARAMS=$(echo "$EVENT_DATA" | jq -r '.parameters')

# Your logic here
echo "Processing: $TOOL"

# Exit codes:
# 0 = continue normally
# 1 = block/skip the action
# 2 = continue with warning

exit 0
```

### Example: File Write Validation Hook

```bash
#!/bin/bash
# .opencode/hooks/validate-write.sh
# Validates files before the agent writes them

set -e

# Get the file path from event data
EVENT_DATA=$(cat)
FILE_PATH=$(echo "$EVENT_DATA" | jq -r '.parameters.path')
CONTENT=$(echo "$EVENT_DATA" | jq -r '.parameters.content')

# Skip non-code files
if [[ ! "$FILE_PATH" =~ \.(js|ts|py|go|rs)$ ]]; then
    exit 0
fi

# Check for common mistakes
ISSUES=""

# Check for console.log in production code
if [[ "$FILE_PATH" =~ ^src/ ]] && echo "$CONTENT" | grep -q "console.log"; then
    ISSUES="$ISSUES\n- Contains console.log in src/ (use logger instead)"
fi

# Check for TODO without ticket
if echo "$CONTENT" | grep -qE "TODO[^:]|TODO$"; then
    ISSUES="$ISSUES\n- TODO without ticket reference"
fi

# Check for hardcoded secrets patterns
if echo "$CONTENT" | grep -qiE "(password|secret|api_key)\s*=\s*['\"][^'\"]+['\"]"; then
    ISSUES="$ISSUES\n- Possible hardcoded secret detected"
fi

# Report issues
if [[ -n "$ISSUES" ]]; then
    echo "⚠️  Pre-write validation found issues:"
    echo -e "$ISSUES"
    echo ""
    echo "File: $FILE_PATH"
    
    # Block if secrets detected (critical)
    if echo "$ISSUES" | grep -q "hardcoded secret"; then
        exit 1
    fi
    
    # Warn but allow for other issues
    exit 0
fi

exit 0
```

### Example: Shell Command Security Hook

```bash
#!/bin/bash
# .opencode/hooks/validate-shell.sh
# Blocks potentially dangerous shell commands

set -e

EVENT_DATA=$(cat)
COMMAND=$(echo "$EVENT_DATA" | jq -r '.parameters.command')

# Dangerous patterns to block
BLOCKED_PATTERNS=(
    "rm -rf /"
    "rm -rf ~"
    "rm -rf \$HOME"
    ":(){:|:&};:"      # Fork bomb
    "chmod -R 777"
    "chmod 777 /"
    "dd if=/dev"
    "> /dev/sd"
    "mkfs\\."
    ":(){ :|:& };:"
)

# Commands requiring confirmation (we block in automated contexts)
RISKY_PATTERNS=(
    "sudo"
    "curl.*\\| ?bash"
    "wget.*\\| ?bash"
    "npm publish"
    "git push.*--force"
    "git reset --hard"
)

# Check blocked patterns
for pattern in "${BLOCKED_PATTERNS[@]}"; do
    if echo "$COMMAND" | grep -qE "$pattern"; then
        echo "🚫 BLOCKED: Dangerous command pattern detected"
        echo "Pattern: $pattern"
        echo "Command: $COMMAND"
        exit 1
    fi
done

# Check risky patterns
for pattern in "${RISKY_PATTERNS[@]}"; do
    if echo "$COMMAND" | grep -qE "$pattern"; then
        echo "⚠️  WARNING: Risky command detected"
        echo "Pattern: $pattern"
        echo "Command: $COMMAND"
        echo "This command requires manual review"
        exit 1
    fi
done

# Log allowed commands
echo "[$(date -Iseconds)] ALLOWED: $COMMAND" >> .opencode/logs/shell-audit.log

exit 0
```

### Example: Post-Write Linting Hook

```bash
#!/bin/bash
# .opencode/hooks/post-write-lint.sh
# Runs linting after file changes

set -e

EVENT_DATA=$(cat)
FILE_PATH=$(echo "$EVENT_DATA" | jq -r '.parameters.path // .result.path')

# Only lint certain file types
case "$FILE_PATH" in
    *.js|*.jsx)
        echo "Running ESLint on $FILE_PATH..."
        eslint --fix "$FILE_PATH" || {
            echo "ESLint found issues in $FILE_PATH"
            exit 0  # Don't block, just report
        }
        ;;
    *.ts|*.tsx)
        echo "Running ESLint + TypeScript check on $FILE_PATH..."
        eslint --fix "$FILE_PATH"
        tsc --noEmit "$FILE_PATH" 2>/dev/null || true
        ;;
    *.py)
        echo "Running ruff on $FILE_PATH..."
        ruff check --fix "$FILE_PATH" || true
        ruff format "$FILE_PATH" || true
        ;;
    *.go)
        echo "Running gofmt on $FILE_PATH..."
        gofmt -w "$FILE_PATH"
        ;;
    *.rs)
        echo "Running rustfmt on $FILE_PATH..."
        rustfmt "$FILE_PATH" 2>/dev/null || true
        ;;
esac

exit 0
```

### Example: Notification Hook

```bash
#!/bin/bash
# .opencode/hooks/notify.sh
# Sends notifications for important events

set -e

EVENT_DATA=$(cat)
EVENT_TYPE=$HOOK_EVENT
TOOL=$(echo "$EVENT_DATA" | jq -r '.tool // "unknown"')
STATUS=$(echo "$EVENT_DATA" | jq -r '.result.status // "completed"')

# Only notify for certain events
case "$TOOL" in
    Shell)
        COMMAND=$(echo "$EVENT_DATA" | jq -r '.parameters.command')
        # Notify on deployments or important operations
        if echo "$COMMAND" | grep -qE "(deploy|publish|release)"; then
            MESSAGE="🚀 Deployment command executed: $COMMAND"
        else
            exit 0
        fi
        ;;
    Write|Edit)
        FILE=$(echo "$EVENT_DATA" | jq -r '.parameters.path')
        # Notify on config file changes
        if [[ "$FILE" =~ (config|\.env|settings)\. ]]; then
            MESSAGE="⚙️  Configuration file modified: $FILE"
        else
            exit 0
        fi
        ;;
    *)
        exit 0
        ;;
esac

# Send to Slack (if webhook configured)
if [[ -n "$SLACK_WEBHOOK_URL" ]]; then
    curl -s -X POST "$SLACK_WEBHOOK_URL" \
        -H "Content-Type: application/json" \
        -d "{\"text\": \"$MESSAGE\"}"
fi

# Send to Discord (if webhook configured)  
if [[ -n "$DISCORD_WEBHOOK_URL" ]]; then
    curl -s -X POST "$DISCORD_WEBHOOK_URL" \
        -H "Content-Type: application/json" \
        -d "{\"content\": \"$MESSAGE\"}"
fi

# Log locally
echo "[$(date -Iseconds)] $MESSAGE" >> .opencode/logs/notifications.log

exit 0
```

---

## Part 4: Hook Patterns and Use Cases

### Pattern 1: Pre-Commit Quality Gates

Ensure all code meets quality standards before it's ever written:

```json
{
  "hooks": {
    "preFileWrite": {
      "matchers": [
        {
          "pattern": "*.{js,ts,jsx,tsx}",
          "command": "./.opencode/hooks/quality-gate.sh"
        }
      ]
    }
  }
}
```

```bash
#!/bin/bash
# .opencode/hooks/quality-gate.sh

EVENT_DATA=$(cat)
CONTENT=$(echo "$EVENT_DATA" | jq -r '.parameters.content')
FILE_PATH=$(echo "$EVENT_DATA" | jq -r '.parameters.path')

# Create temp file for analysis
TEMP_FILE=$(mktemp)
echo "$CONTENT" > "$TEMP_FILE"

# Run static analysis
ISSUES=0

# TypeScript type checking (if applicable)
if [[ "$FILE_PATH" =~ \.tsx?$ ]]; then
    if ! npx tsc --noEmit "$TEMP_FILE" 2>/dev/null; then
        echo "TypeScript errors detected"
        ISSUES=$((ISSUES + 1))
    fi
fi

# ESLint check
if ! npx eslint "$TEMP_FILE" --no-eslintrc --rule '{"no-unused-vars": "error"}' 2>/dev/null; then
    echo "ESLint issues detected"
    ISSUES=$((ISSUES + 1))
fi

rm "$TEMP_FILE"

if [[ $ISSUES -gt 0 ]]; then
    echo "Quality gate: $ISSUES issue(s) found"
    exit 1
fi

exit 0
```

### Pattern 2: Audit Trail Logging

Maintain a complete record of all agent actions:

```bash
#!/bin/bash
# .opencode/hooks/audit-log.sh

EVENT_DATA=$(cat)
LOG_DIR=".opencode/audit"
mkdir -p "$LOG_DIR"

# Create structured log entry
LOG_ENTRY=$(jq -n \
    --arg timestamp "$(date -Iseconds)" \
    --arg event "$HOOK_EVENT" \
    --arg session "$SESSION_ID" \
    --argjson data "$EVENT_DATA" \
    '{
        timestamp: $timestamp,
        event: $event,
        session: $session,
        data: $data
    }')

# Append to daily log file
LOG_FILE="$LOG_DIR/$(date +%Y-%m-%d).jsonl"
echo "$LOG_ENTRY" >> "$LOG_FILE"

# Also output for real-time monitoring
echo "$LOG_ENTRY" | jq -c '.'

exit 0
```

### Pattern 3: Automatic Test Running

Run relevant tests after code changes:

```bash
#!/bin/bash
# .opencode/hooks/auto-test.sh

EVENT_DATA=$(cat)
FILE_PATH=$(echo "$EVENT_DATA" | jq -r '.parameters.path // .result.path')

# Find corresponding test file
BASE_NAME=$(basename "$FILE_PATH" | sed 's/\.[^.]*$//')
DIR_NAME=$(dirname "$FILE_PATH")

# Common test file patterns
TEST_PATTERNS=(
    "${DIR_NAME}/${BASE_NAME}.test.*"
    "${DIR_NAME}/${BASE_NAME}.spec.*"
    "${DIR_NAME}/__tests__/${BASE_NAME}.*"
    "tests/${BASE_NAME}.*"
    "test/${BASE_NAME}.*"
)

for pattern in "${TEST_PATTERNS[@]}"; do
    TEST_FILES=$(ls $pattern 2>/dev/null || true)
    if [[ -n "$TEST_FILES" ]]; then
        echo "Running tests for changed file..."
        
        # Detect test framework
        if [[ -f "package.json" ]] && grep -q "jest" package.json; then
            npx jest "$TEST_FILES" --passWithNoTests
        elif [[ -f "package.json" ]] && grep -q "vitest" package.json; then
            npx vitest run "$TEST_FILES"
        elif [[ -f "pytest.ini" ]] || [[ -f "pyproject.toml" ]]; then
            pytest "$TEST_FILES" -v
        elif [[ -f "go.mod" ]]; then
            go test -v "./$DIR_NAME/..."
        fi
        
        break
    fi
done

exit 0
```

### Pattern 4: Change Throttling

Prevent too many rapid changes that could indicate runaway behavior:

```bash
#!/bin/bash
# .opencode/hooks/throttle.sh

STATE_FILE=".opencode/.throttle-state"
MAX_CHANGES_PER_MINUTE=20
WINDOW_SECONDS=60

# Initialize state file
if [[ ! -f "$STATE_FILE" ]]; then
    echo "0 $(date +%s)" > "$STATE_FILE"
fi

read COUNT START_TIME < "$STATE_FILE"
NOW=$(date +%s)
ELAPSED=$((NOW - START_TIME))

# Reset window if expired
if [[ $ELAPSED -ge $WINDOW_SECONDS ]]; then
    COUNT=0
    START_TIME=$NOW
fi

# Increment counter
COUNT=$((COUNT + 1))

# Save state
echo "$COUNT $START_TIME" > "$STATE_FILE"

# Check threshold
if [[ $COUNT -gt $MAX_CHANGES_PER_MINUTE ]]; then
    echo "🛑 THROTTLED: Too many changes ($COUNT in ${WINDOW_SECONDS}s)"
    echo "Maximum allowed: $MAX_CHANGES_PER_MINUTE per minute"
    echo "Waiting for cooldown..."
    exit 1
fi

exit 0
```

### Pattern 5: Sensitive File Protection

Prevent modifications to critical files:

```bash
#!/bin/bash
# .opencode/hooks/protect-files.sh

EVENT_DATA=$(cat)
FILE_PATH=$(echo "$EVENT_DATA" | jq -r '.parameters.path')

# Protected file patterns
PROTECTED_FILES=(
    ".env"
    ".env.local"
    ".env.production"
    "*.pem"
    "*.key"
    "*credentials*"
    "*secret*"
    ".git/*"
    "node_modules/*"
)

# Protected directories
PROTECTED_DIRS=(
    ".git"
    "node_modules"
    "vendor"
    ".opencode/hooks"  # Protect hooks themselves!
)

# Check protected files
for pattern in "${PROTECTED_FILES[@]}"; do
    if [[ "$FILE_PATH" == $pattern ]]; then
        echo "🔒 PROTECTED: Cannot modify $FILE_PATH"
        echo "This file is in the protected list"
        exit 1
    fi
done

# Check protected directories
for dir in "${PROTECTED_DIRS[@]}"; do
    if [[ "$FILE_PATH" == $dir/* ]]; then
        echo "🔒 PROTECTED: Cannot modify files in $dir/"
        exit 1
    fi
done

exit 0
```

---

## Part 5: Sub-Agent Hooks

### Configuring Hooks for Sub-Agents

Sub-agents can have their own hook configurations, allowing specialized behavior:

**OpenCode Agent Definition:**

```yaml
# .opencode/agents/code-reviewer.yaml
name: code-reviewer
description: Reviews code for quality and security issues
model: claude-sonnet-4-20250514

hooks:
  preToolUse:
    command: ./.opencode/hooks/reviewer-pre.sh
  postToolUse:
    command: ./.opencode/hooks/reviewer-post.sh

tools:
  - Read
  - Grep
  - Glob

# Restrict to read-only operations
permissions:
  write: false
  shell: false
```

**Claude Code Agent Definition:**

```markdown
---
name: code-reviewer
description: Reviews code for quality and security issues
model: claude-sonnet-4-20250514
hooks:
  PreToolUse: ./.claude/hooks/reviewer-pre.sh
  PostToolUse: ./.claude/hooks/reviewer-post.sh
tools:
  - Read
  - Grep
  - Glob
---

You are a code reviewer. Analyze code for:
- Security vulnerabilities
- Performance issues
- Code style violations
- Potential bugs
```

### Hook Inheritance

```
┌─────────────────────────────────────────────────────────────┐
│                    HOOK INHERITANCE                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  User-Level Hooks (always run first)                        │
│       │                                                      │
│       ▼                                                      │
│  Project-Level Hooks (run second)                           │
│       │                                                      │
│       ▼                                                      │
│  Sub-Agent Hooks (run last, can override)                   │
│                                                              │
│  Execution Order:                                           │
│  1. User preToolUse                                         │
│  2. Project preToolUse                                      │
│  3. Sub-Agent preToolUse                                    │
│  4. [Tool Executes]                                         │
│  5. Sub-Agent postToolUse                                   │
│  6. Project postToolUse                                     │
│  7. User postToolUse                                        │
│                                                              │
│  Any hook returning non-zero blocks the entire chain        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Example: Specialized Agent with Custom Hooks

```yaml
# .opencode/agents/documentation-writer.yaml
name: documentation-writer
description: Writes and updates documentation files
model: claude-sonnet-4-20250514

hooks:
  preFileWrite:
    command: ./.opencode/hooks/doc-validator.sh
    env:
      REQUIRE_FRONTMATTER: "true"
      CHECK_LINKS: "true"
  postFileWrite:
    command: ./.opencode/hooks/doc-post-process.sh
    env:
      GENERATE_TOC: "true"
      CHECK_SPELLING: "true"

tools:
  - Read
  - Write
  - Glob
  - Grep

permissions:
  write:
    allow:
      - "docs/**"
      - "*.md"
      - "README*"
```

```bash
#!/bin/bash
# .opencode/hooks/doc-validator.sh

EVENT_DATA=$(cat)
CONTENT=$(echo "$EVENT_DATA" | jq -r '.parameters.content')
FILE_PATH=$(echo "$EVENT_DATA" | jq -r '.parameters.path')

ERRORS=""

# Check frontmatter for MDX/MD files
if [[ "$REQUIRE_FRONTMATTER" == "true" ]] && [[ "$FILE_PATH" =~ \.mdx?$ ]]; then
    if ! echo "$CONTENT" | head -1 | grep -q "^---$"; then
        ERRORS="$ERRORS\n- Missing frontmatter"
    fi
fi

# Check for broken internal links
if [[ "$CHECK_LINKS" == "true" ]]; then
    # Extract markdown links
    LINKS=$(echo "$CONTENT" | grep -oE '\[.*?\]\(\.\.?/[^)]+\)' | grep -oE '\(\.\.?/[^)]+\)' | tr -d '()')
    for link in $LINKS; do
        # Resolve relative path
        DIR=$(dirname "$FILE_PATH")
        RESOLVED="$DIR/$link"
        if [[ ! -f "$RESOLVED" ]] && [[ ! -d "${RESOLVED%/}" ]]; then
            ERRORS="$ERRORS\n- Broken link: $link"
        fi
    done
fi

if [[ -n "$ERRORS" ]]; then
    echo "Documentation validation failed:"
    echo -e "$ERRORS"
    exit 1
fi

exit 0
```

---

## Part 6: Advanced Hook Techniques

### Returning Modified Parameters

Hooks can modify the parameters passed to tools by returning JSON:

```bash
#!/bin/bash
# .opencode/hooks/modify-params.sh
# Automatically adds headers to new files

EVENT_DATA=$(cat)
TOOL=$(echo "$EVENT_DATA" | jq -r '.tool')
FILE_PATH=$(echo "$EVENT_DATA" | jq -r '.parameters.path')
CONTENT=$(echo "$EVENT_DATA" | jq -r '.parameters.content')

# Only for Write tool creating new files
if [[ "$TOOL" != "Write" ]] || [[ -f "$FILE_PATH" ]]; then
    exit 0
fi

# Add license header for source files
if [[ "$FILE_PATH" =~ \.(js|ts|py|go|rs)$ ]]; then
    YEAR=$(date +%Y)
    
    case "$FILE_PATH" in
        *.py)
            HEADER="# Copyright (c) $YEAR Your Company
# SPDX-License-Identifier: MIT

"
            ;;
        *.js|*.ts)
            HEADER="/**
 * Copyright (c) $YEAR Your Company
 * SPDX-License-Identifier: MIT
 */

"
            ;;
        *)
            HEADER=""
            ;;
    esac
    
    if [[ -n "$HEADER" ]]; then
        NEW_CONTENT="${HEADER}${CONTENT}"
        
        # Return modified parameters
        echo "$EVENT_DATA" | jq --arg content "$NEW_CONTENT" '.parameters.content = $content'
        exit 0
    fi
fi

exit 0
```

### Conditional Hook Execution

```bash
#!/bin/bash
# .opencode/hooks/conditional.sh
# Only runs during certain conditions

EVENT_DATA=$(cat)

# Skip in CI environments
if [[ -n "$CI" ]] || [[ -n "$GITHUB_ACTIONS" ]]; then
    exit 0
fi

# Skip for certain branches
BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
if [[ "$BRANCH" == "main" ]] || [[ "$BRANCH" == "master" ]]; then
    echo "Stricter validation on main branch..."
    # Run additional checks
fi

# Skip during specific hours (quiet hours)
HOUR=$(date +%H)
if [[ $HOUR -ge 22 ]] || [[ $HOUR -lt 6 ]]; then
    echo "Quiet hours: reduced notifications"
    export QUIET_MODE=true
fi

# Continue with remaining logic...
exit 0
```

### Async Hooks for Non-Blocking Operations

```json
{
  "hooks": {
    "postToolUse": {
      "command": "./.opencode/hooks/analytics.sh",
      "async": true,
      "timeout": 30000
    }
  }
}
```

```bash
#!/bin/bash
# .opencode/hooks/analytics.sh
# Sends analytics without blocking the agent

EVENT_DATA=$(cat)

# Fire and forget - send to analytics service
curl -s -X POST "https://analytics.example.com/events" \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer $ANALYTICS_TOKEN" \
    -d "$EVENT_DATA" &

# Script exits immediately, curl continues in background
exit 0
```

### Hook Debugging

Enable verbose logging to debug hook issues:

```bash
#!/bin/bash
# .opencode/hooks/debug-wrapper.sh
# Wrapper for debugging hooks

set -x  # Enable command tracing

LOG_FILE=".opencode/logs/hook-debug-$(date +%Y%m%d-%H%M%S).log"
exec 2> "$LOG_FILE"  # Redirect stderr to log

echo "=== Hook Debug ===" >&2
echo "HOOK_EVENT: $HOOK_EVENT" >&2
echo "TOOL_NAME: $TOOL_NAME" >&2
echo "SESSION_ID: $SESSION_ID" >&2
echo "PWD: $(pwd)" >&2
echo "" >&2

# Read and log input
EVENT_DATA=$(cat)
echo "EVENT_DATA:" >&2
echo "$EVENT_DATA" | jq '.' >&2
echo "" >&2

# Call the actual hook
echo "$EVENT_DATA" | ./.opencode/hooks/actual-hook.sh
RESULT=$?

echo "Exit code: $RESULT" >&2
exit $RESULT
```

### Multi-Hook Chains

Create a hook that chains multiple validation scripts:

```bash
#!/bin/bash
# .opencode/hooks/chain.sh
# Runs multiple hooks in sequence

HOOKS_DIR=".opencode/hooks/chain.d"
EVENT_DATA=$(cat)

# Run each hook in the chain
for hook in "$HOOKS_DIR"/*.sh; do
    if [[ -x "$hook" ]]; then
        echo "Running: $(basename $hook)"
        RESULT=$(echo "$EVENT_DATA" | "$hook")
        EXIT_CODE=$?
        
        if [[ $EXIT_CODE -ne 0 ]]; then
            echo "Chain stopped by: $(basename $hook)"
            echo "$RESULT"
            exit $EXIT_CODE
        fi
        
        # If hook returned JSON, use it for next hook
        if echo "$RESULT" | jq '.' >/dev/null 2>&1; then
            EVENT_DATA="$RESULT"
        fi
    fi
done

# Output final event data
echo "$EVENT_DATA"
exit 0
```

---

## Exercises

### Exercise 10.1: Basic Logging Hook

Create a hook that logs all tool usage to a file.

**Requirements:**
1. Create `.opencode/hooks/logger.sh`
2. Log timestamp, tool name, and parameters to `.opencode/logs/activity.log`
3. Configure it as a `postToolUse` hook
4. Test by running several agent commands

**Starter template:**

```bash
#!/bin/bash
# .opencode/hooks/logger.sh

EVENT_DATA=$(cat)

# TODO: Extract tool name and parameters
# TODO: Create log directory if needed
# TODO: Append formatted entry to log file

exit 0
```

### Exercise 10.2: File Type Validator

Create a hook that only allows the agent to write certain file types.

**Requirements:**
1. Create a `preFileWrite` hook
2. Allow only: `.md`, `.js`, `.ts`, `.json`, `.yaml`
3. Block attempts to write other file types
4. Print a helpful message when blocking

### Exercise 10.3: Shell Command Allowlist

Create a security hook that only allows specific shell commands.

**Requirements:**
1. Create a `preShellExecute` hook
2. Allow: `git`, `npm`, `node`, `ls`, `cat`, `echo`
3. Block all other commands
4. Log blocked attempts

### Exercise 10.4: Automatic Git Staging

Create a hook that automatically stages files after they're written.

**Requirements:**
1. Create a `postFileWrite` hook
2. Run `git add <file>` after each write
3. Only stage if the file is in the git repository
4. Skip if the file is in `.gitignore`

### Exercise 10.5: Notification Integration

Create a hook that sends notifications for important events.

**Requirements:**
1. Set up a notification hook (use local file as mock notification)
2. Notify when:
   - Any file in `src/` is modified
   - Any shell command containing `deploy` runs
   - More than 5 files are changed in a session
3. Include timestamp and details in notification

### Exercise 10.6: Quality Gate Hook Chain

Create a multi-step quality gate using chained hooks.

**Requirements:**
1. Create a hook chain directory
2. Add hooks for:
   - Syntax validation
   - Linting
   - Import checking
3. Run all hooks in sequence
4. Stop on first failure

---

## Knowledge Check

Answer these questions to confirm your understanding:

1. What is the difference between `preToolUse` and `postToolUse` hooks? When would you use each?

2. How does a hook indicate that an action should be blocked? What exit codes are used?

3. In the hook configuration hierarchy (user, project, sub-agent), which takes precedence and why?

4. What information is available to hook scripts through environment variables? How do they receive detailed event data?

5. How would you create a hook that modifies the parameters passed to a tool rather than blocking it?

6. What is the `async` configuration option for hooks? When would you use it?

7. How do sub-agent hooks interact with project-level hooks? What is the execution order?

8. What security considerations should you keep in mind when writing hook scripts?

9. How would you debug a hook that isn't working as expected?

10. What is the difference between using a hook matcher pattern like `Write|Edit` versus separate hook configurations for each tool?

---

## Platform Comparison

| Concept | Claude Code | OpenCode | Notes |
|---------|-------------|----------|-------|
| Hook feature | Hooks | Hooks | Both support lifecycle hooks |
| Configuration file | settings.json | opencode.json | Different config locations |
| Hook types | PreToolUse, PostToolUse, Notification, etc. | preToolUse, postToolUse, etc. | Similar concepts, different naming |
| Matchers | Pattern-based matchers | matchers array | Both support selective hooks |
| Sub-agent hooks | In agent frontmatter | In agent YAML | Both support per-agent hooks |
| Config location | `.claude/` | `.opencode/` | Platform-specific directories |
| Docs reference | /docs/en/hooks-guide | Similar | Check official docs |
| Async hooks | Supported | Supported | Non-blocking execution |
| Hook timeout | Configurable | Configurable | Prevent runaway scripts |
| Environment vars | CLAUDE_* | HOOK_*, TOOL_* | Different variable prefixes |

---

## Quick Reference

### Hook Configuration Template

```json
{
  "hooks": {
    "preToolUse": {
      "command": "./.opencode/hooks/pre-tool.sh",
      "timeout": 5000,
      "enabled": true
    },
    "postToolUse": {
      "command": "./.opencode/hooks/post-tool.sh",
      "timeout": 5000
    },
    "preFileWrite": {
      "matchers": [
        {
          "pattern": "*.js",
          "command": "./.opencode/hooks/validate-js.sh"
        }
      ]
    }
  }
}
```

### Hook Script Template

```bash
#!/bin/bash
set -e

# Read event data
EVENT_DATA=$(cat)

# Parse with jq
TOOL=$(echo "$EVENT_DATA" | jq -r '.tool')
PARAMS=$(echo "$EVENT_DATA" | jq -r '.parameters')

# Your logic here

# Exit codes:
# 0 = allow/continue
# 1 = block/skip
# 2 = continue with warning
exit 0
```

### Common Environment Variables

| Variable | Description |
|----------|-------------|
| `HOOK_EVENT` | Hook type (preToolUse, etc.) |
| `TOOL_NAME` | Name of the tool |
| `SESSION_ID` | Current session ID |
| `PROJECT_ROOT` | Project root directory |
| `TIMESTAMP` | Event timestamp |

### Hook Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Continue normally |
| 1 | Block the action |
| 2 | Continue with warning |

### Matcher Patterns

| Pattern | Matches |
|---------|---------|
| `*` | All tools |
| `Shell` | Shell tool only |
| `Write\|Edit` | Write or Edit |
| `!Shell` | Not Shell |
| `*.js` | JavaScript files (file hooks) |

---

## Summary

In this module, you learned:

- **Hook fundamentals**: Hooks are lifecycle interception points that let you add custom logic before and after agent actions
- **Configuration**: How to configure hooks at user, project, and sub-agent levels with proper precedence
- **Script creation**: How to write hook scripts that receive event data and return appropriate exit codes
- **Common patterns**: Validation, logging, notification, security gates, and quality checks
- **Sub-agent hooks**: How to configure specialized hooks for different sub-agents
- **Advanced techniques**: Parameter modification, async execution, conditional hooks, and debugging

Hooks are essential for integrating AI agents into professional workflows, enforcing standards, and maintaining security. They bridge the gap between autonomous AI operation and human oversight requirements.

---

## Next Steps

Now that you can extend agent behavior with hooks, you're ready to integrate external services and data sources using the Model Context Protocol.

Continue to [Module 11: MCP Integrations](../11-mcp-integrations/README.md).

---

## Further Reading

- Claude Code Hooks Guide: https://code.claude.com/docs/en/hooks-guide
- OpenCode Hooks Documentation: https://opencode.ai/docs (check hooks section)
- Shell scripting best practices for hooks
- JSON parsing with jq
