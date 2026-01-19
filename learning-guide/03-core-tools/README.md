# Module 03: Core Tools

> *"A craftsman is only as good as their understanding of their tools."*

**Duration:** 3-4 hours  
**Type:** Core Skills  
**Prerequisites:** Module 02 (Getting Started)

---

## Overview

Agentic coding tools interact with your codebase through a set of core tools. Understanding what each tool does, when to use it, and how it can fail is essential for effective collaboration with your AI assistant.

This module covers every tool category: file operations, search, execution, and information gathering.

**What you will learn:**
- File system tools: Read, Write, Edit, LS
- Search tools: Glob, Grep, SemanticSearch
- Execution tools: Shell/Bash
- Information tools: WebSearch
- Tool selection strategy
- Understanding tool permissions and restrictions

---

## Table of Contents

- [Part 1: File System Tools](#part-1-file-system-tools)
- [Part 2: Search Tools](#part-2-search-tools)
- [Part 3: Execution Tools](#part-3-execution-tools)
- [Part 4: Information Tools](#part-4-information-tools)
- [Part 5: Tool Selection Strategy](#part-5-tool-selection-strategy)
- [Part 6: Permissions and Restrictions](#part-6-permissions-and-restrictions)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: File System Tools

### Read Tool

**Purpose:** View the contents of files.

**How it works:**
```
┌─────────────────────────────────────────────────┐
│ Agent Request                                   │
│ Tool: Read                                      │
│ Path: src/utils/helpers.js                      │
└─────────────────────┬───────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────┐
│ File System                                     │
│ Read file contents from disk                    │
└─────────────────────┬───────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────┐
│ Result                                          │
│ Returns file contents as text                   │
│ (with line numbers for reference)               │
└─────────────────────────────────────────────────┘
```

**Example tool call:**
```
[Tool: Read]
Path: src/utils/helpers.js
Lines: 1-50 (optional: specific line range)

Result:
  1 | import { format } from 'date-fns';
  2 | 
  3 | export function formatDate(date) {
  4 |   return format(date, 'yyyy-MM-dd');
  5 | }
  ...
```

**When to use:**
- Understanding existing code
- Before making edits (always read first!)
- Checking file contents after changes

**Limitations:**
- Large files consume context tokens
- Binary files can't be read meaningfully
- Some files may be permission-restricted

### Write Tool

**Purpose:** Create new files or completely replace file contents.

**How it works:**
```
[Tool: Write]
Path: src/newfile.js
Contents:
export function hello() {
  return 'Hello, World!';
}
```

**When to use:**
- Creating new files
- Completely rewriting a file
- Generating boilerplate

**When NOT to use:**
- Modifying existing files (use Edit instead)
- The file you want to write already exists with content you want to keep

**Warning:** Write overwrites the entire file. If the file exists, all previous content is lost.

### Edit Tool

**Purpose:** Make targeted changes to existing files.

**How it works:**
```
[Tool: Edit]
Path: src/utils/helpers.js
Old content: (exact text to find)
  return format(date, 'yyyy-MM-dd');
New content: (replacement text)
  return format(date, 'MMMM d, yyyy');
```

**Edit strategies:**

1. **Search and Replace:** Find exact text, replace with new text
2. **Line-based:** Specify line numbers to modify
3. **Block replacement:** Replace entire functions or sections

**Example - Adding a function:**
```
[Tool: Edit]
Path: src/utils/helpers.js
Old content:
export function formatDate(date) {
  return format(date, 'yyyy-MM-dd');
}
New content:
export function formatDate(date) {
  return format(date, 'yyyy-MM-dd');
}

export function formatTime(date) {
  return format(date, 'HH:mm:ss');
}
```

**When to use:**
- Modifying existing files
- Fixing bugs
- Refactoring
- Adding new code to existing files

**Common Edit failures:**
- Old content doesn't match exactly (whitespace matters!)
- File changed since it was read
- Multiple matches for the old content

### LS Tool

**Purpose:** List directory contents.

**Example:**
```
[Tool: LS]
Path: src/

Result:
src/
├── index.js
├── config.js
├── utils/
│   ├── helpers.js
│   └── validators.js
└── components/
    ├── Button.jsx
    └── Form.jsx
```

**When to use:**
- Exploring project structure
- Finding files before reading them
- Verifying file creation/deletion

---

## Part 2: Search Tools

### Glob Tool

**Purpose:** Find files by name pattern.

**How it works:**
```
[Tool: Glob]
Pattern: **/*.test.js

Result:
tests/unit/auth.test.js
tests/unit/user.test.js
tests/integration/api.test.js
src/__tests__/helpers.test.js
```

**Common patterns:**
| Pattern | Matches |
|---------|---------|
| `*.js` | All .js files in current directory |
| `**/*.js` | All .js files recursively |
| `src/**/*.ts` | All .ts files under src |
| `**/test*.js` | Files starting with "test" |
| `**/*.{js,ts}` | Both .js and .ts files |

**When to use:**
- Finding all files of a type
- Locating test files
- Finding files by naming convention

### Grep Tool

**Purpose:** Search file contents for text patterns.

**How it works:**
```
[Tool: Grep]
Pattern: "TODO"
Path: src/

Result:
src/auth.js:42: // TODO: Add rate limiting
src/user.js:15: // TODO: Validate email format
src/api.js:108: // TODO: Handle pagination
```

**Features:**
- Regular expression support
- Case-sensitive or insensitive
- Recursive search
- Show context lines around matches

**Example with regex:**
```
[Tool: Grep]
Pattern: "function\s+\w+\(" 
Path: src/
Options: regex=true

Result:
src/utils.js:5: function formatDate(
src/utils.js:12: function validateEmail(
src/auth.js:8: function hashPassword(
```

**When to use:**
- Finding where something is used
- Locating function definitions
- Finding all occurrences of a pattern
- Searching for TODOs, FIXMEs, etc.

### SemanticSearch Tool

**Purpose:** Find code by meaning, not exact text.

Unlike Grep, which matches exact patterns, SemanticSearch uses AI embeddings to find conceptually similar code.

**Example:**
```
[Tool: SemanticSearch]
Query: "code that handles user authentication"

Result:
src/auth/login.js (relevance: 0.92)
  - Contains login() function with password verification
  
src/middleware/auth.js (relevance: 0.87)
  - JWT token validation middleware
  
src/services/user.js (relevance: 0.71)
  - User verification methods
```

**When to use:**
- You don't know the exact terms to search
- Finding related code across a codebase
- Understanding unfamiliar codebases
- "Where is the code that does X?"

**When NOT to use:**
- You know the exact function/variable name (use Grep)
- Simple text pattern matching

**Grep vs. SemanticSearch:**
| Scenario | Best Tool |
|----------|-----------|
| Find all uses of `userId` | Grep |
| Find authentication code | SemanticSearch |
| Find files with "config" in name | Glob |
| Find error handling patterns | SemanticSearch |
| Find TODO comments | Grep |
| Find payment processing logic | SemanticSearch |

---

## Part 3: Execution Tools

### Shell/Bash Tool

**Purpose:** Run terminal commands.

**How it works:**
```
[Tool: Shell]  (OpenCode)
[Tool: Bash]   (Claude Code)

Command: npm test

Result:
> myapp@1.0.0 test
> jest

PASS tests/auth.test.js
PASS tests/user.test.js

Test Suites: 2 passed, 2 total
Tests:       8 passed, 8 total
```

**Common uses:**

**Package management:**
```
npm install lodash
pip install requests
```

**Running tests:**
```
npm test
pytest tests/
go test ./...
```

**Git operations:**
```
git status
git diff
git add .
git commit -m "Add feature"
```

**Build commands:**
```
npm run build
cargo build
make
```

**File operations:**
```
mkdir -p src/components
mv old.js new.js
rm -rf dist/
```

**Shell command risks:**

The Shell tool can run ANY command. This is powerful but dangerous.

```
┌─────────────────────────────────────────────────────────────────┐
│ DANGEROUS COMMANDS - Always review before approving!            │
├─────────────────────────────────────────────────────────────────┤
│ rm -rf /          # Delete everything (CATASTROPHIC)            │
│ rm -rf *          # Delete current directory contents           │
│ chmod -R 777 /    # Remove all permissions                      │
│ curl ... | sh     # Execute remote script                       │
│ dd if=/dev/zero   # Overwrite data                              │
│ :(){ :|:& };:     # Fork bomb                                   │
└─────────────────────────────────────────────────────────────────┘
```

**Best practices:**
1. Read commands before approving
2. Be suspicious of `rm -rf` with wildcards
3. Don't approve commands you don't understand
4. Use `--dry-run` flags when available
5. Run destructive commands in isolated environments first

---

## Part 4: Information Tools

### WebSearch Tool

**Purpose:** Search the internet for information.

**When to use:**
- Finding current documentation
- Looking up error messages
- Researching libraries or APIs
- Checking for security advisories

**Example:**
```
[Tool: WebSearch]
Query: "express.js rate limiting middleware 2024"

Result:
1. express-rate-limit - npm documentation
   https://www.npmjs.com/package/express-rate-limit
   
2. Rate Limiting in Express.js - Best Practices
   https://blog.example.com/express-rate-limiting
   
3. Express.js Security Guide
   https://expressjs.com/en/advanced/security.html
```

**When NOT to use:**
- Questions about your specific codebase (use Read/Search)
- Private or internal documentation
- Information that should come from reading code

**WebSearch limitations:**
- May return outdated information
- Results need human judgment for relevance
- Cannot access paywalled or private content
- Uses context tokens for results

---

## Part 5: Tool Selection Strategy

### Decision Flowchart

```
                    ┌──────────────────┐
                    │  What do I need? │
                    └────────┬─────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  Read/Modify    │ │     Search      │ │     Execute     │
│     Files       │ │    Codebase     │ │    Commands     │
└────────┬────────┘ └────────┬────────┘ └────────┬────────┘
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ Know the file?  │ │ Know exact text?│ │ Single command? │
│   Yes → Read    │ │   Yes → Grep    │ │   Yes → Shell   │
│   No → LS first │ │   No → Semantic │ │                 │
└────────┬────────┘ └─────────────────┘ └─────────────────┘
         │
         ▼
┌─────────────────┐
│ Create or Edit? │
│ New → Write     │
│ Existing → Edit │
└─────────────────┘
```

### Tool Selection Matrix

| I want to... | Use this tool |
|--------------|---------------|
| See what files exist | LS, Glob |
| Read a specific file | Read |
| Create a new file | Write |
| Modify existing file | Edit |
| Find files by name | Glob |
| Find code containing X | Grep |
| Find code that does Y | SemanticSearch |
| Run npm/pip/git | Shell |
| Run tests | Shell |
| Look up external info | WebSearch |

### Common Patterns

**Pattern 1: Explore → Read → Edit**
```
1. LS src/           # See what's there
2. Glob **/*.js      # Find all JS files
3. Read src/app.js   # Understand the code
4. Edit src/app.js   # Make changes
```

**Pattern 2: Search → Read → Edit**
```
1. Grep "handleSubmit"    # Find where it's used
2. Read src/form.js       # Understand context
3. Edit src/form.js       # Fix the bug
```

**Pattern 3: Research → Implement**
```
1. WebSearch "express validation library"
2. Shell "npm install express-validator"
3. Read existing code
4. Edit to add validation
```

---

## Part 6: Permissions and Restrictions

### Understanding Tool Permissions

Tools can be configured with different permission levels:

| Permission | Description |
|------------|-------------|
| **Allow** | Tool runs without asking |
| **Ask** | Agent asks for approval each time |
| **Deny** | Tool is blocked from use |

### Default Permission Patterns

Most tools default to "ask" mode for safety:

```
Read  → Usually allowed (low risk)
Write → Usually asks (creates files)
Edit  → Usually asks (modifies files)  
Shell → Usually asks (can do anything)
```

### Configuring Permissions

**OpenCode (opencode.json):**
```json
{
  "permissions": {
    "tools": {
      "Read": "allow",
      "Write": "ask",
      "Edit": "ask",
      "Shell": "ask",
      "Glob": "allow",
      "Grep": "allow"
    }
  }
}
```

**Claude Code (settings):**
```json
{
  "tools": {
    "allowedCommands": ["npm test", "npm run lint"],
    "blockedPaths": [".env", "secrets/"]
  }
}
```

### Path Restrictions

Protect sensitive files:

```json
{
  "permissions": {
    "blockedPaths": [
      ".env",
      ".env.*",
      "*.pem",
      "*.key",
      "secrets/**",
      "credentials/**"
    ]
  }
}
```

### Shell Command Restrictions

Limit what commands can run:

```json
{
  "permissions": {
    "shell": {
      "allowed": [
        "npm *",
        "git *",
        "ls *",
        "cat *"
      ],
      "blocked": [
        "rm -rf *",
        "sudo *",
        "chmod *"
      ]
    }
  }
}
```

---

## Exercises

### Exercise 3.1: File Operations

1. Start an agentic session in a test project
2. Ask the agent to:
   - List all files in the project
   - Read a specific file
   - Create a new file called `test-file.js`
   - Edit the new file to add a function
3. Observe which tools are used for each operation

### Exercise 3.2: Search Practice

1. In a project with multiple files, ask the agent to:
   - Find all files with `.test.js` extension (Glob)
   - Find all occurrences of a specific function name (Grep)
   - Find "code that handles user input" (SemanticSearch)
2. Compare the results of Grep vs. SemanticSearch

### Exercise 3.3: Shell Commands

1. Ask the agent to:
   - Check git status
   - Install a package
   - Run tests
2. Review each command before approving
3. Practice saying "no" to a command and asking for an alternative

### Exercise 3.4: Tool Selection

For each scenario, decide which tool(s) to use:

1. "Where is the login function defined?"
2. "Create a new React component"
3. "Find all TODO comments"
4. "What's the best way to handle rate limiting in Express?"
5. "Show me all TypeScript files in src"
6. "Update the API endpoint URL in config.js"

### Exercise 3.5: Permission Configuration

1. Create a test project with an `.env` file
2. Configure permissions to block reading `.env`
3. Ask the agent to read the `.env` file
4. Verify it respects the restriction

### Exercise 3.6: Multi-Tool Workflow

Complete this task using multiple tools:

"Add a new utility function that formats phone numbers, including tests"

Track which tools the agent uses and in what order.

---

## Knowledge Check

1. What's the difference between Write and Edit tools?

2. When should you use Grep vs. SemanticSearch?

3. What pattern would you use with Glob to find all TypeScript files recursively?

4. Why is the Shell tool potentially dangerous?

5. What are three things you should check before approving a Shell command?

6. What does the Read tool return, and why is line numbers important?

7. Why should you always Read a file before using Edit?

8. What's the difference between Shell (OpenCode) and Bash (Claude Code)?

9. When would you use WebSearch vs. reading documentation in the codebase?

10. How can you protect sensitive files like `.env` from being read by the agent?

---

## Platform Comparison

| Tool | Claude Code | OpenCode | Notes |
|------|-------------|----------|-------|
| Read files | Read | Read | Identical |
| Write files | Write | Write | Identical |
| Edit files | Edit | Edit | Identical |
| List directory | LS | LS | Identical |
| Find files | Glob | Glob | Identical |
| Search content | Grep | Grep | Identical |
| Semantic search | SemanticSearch | SemanticSearch | Identical |
| Run commands | **Bash** | **Shell** | Different name, same function |
| Web search | WebSearch | WebSearch | Identical |
| Config location | settings.json | opencode.json | Different files |

---

## Quick Reference

### File Tools

| Tool | Purpose | Example |
|------|---------|---------|
| Read | View file contents | `Read src/app.js` |
| Write | Create/overwrite file | `Write src/new.js` |
| Edit | Modify existing file | `Edit src/app.js` |
| LS | List directory | `LS src/` |

### Search Tools

| Tool | Purpose | Best for |
|------|---------|----------|
| Glob | Find files by name | `**/*.test.js` |
| Grep | Search file contents | Exact text/regex |
| SemanticSearch | Find by meaning | "code that does X" |

### Execution Tools

| Tool | Platform | Purpose |
|------|----------|---------|
| Bash | Claude Code | Run terminal commands |
| Shell | OpenCode | Run terminal commands |

### Tool Selection Quick Guide

```
Need to see a file?        → Read
Need to create a file?     → Write
Need to modify a file?     → Edit
Need to find files?        → Glob
Need to find text?         → Grep
Need to find concepts?     → SemanticSearch
Need to run something?     → Shell/Bash
Need external info?        → WebSearch
```

---

## Summary

In this module, you learned:

- **File system tools**: Read (view), Write (create), Edit (modify), LS (list)
- **Search tools**: Glob (files by name), Grep (content by text), SemanticSearch (content by meaning)
- **Execution tools**: Shell/Bash for running any terminal command
- **Information tools**: WebSearch for external documentation
- **Tool selection**: How to choose the right tool for each task
- **Permissions**: How to configure and restrict tool access for safety

These tools are the foundation of how agents interact with your codebase. Master them, and you'll work more effectively with any agentic coding assistant.

---

## Next Steps

Now that you understand the tools, let's learn how to communicate with the agent effectively through prompt engineering.

Continue to [Module 04: Effective Prompting](../04-effective-prompting/README.md).
