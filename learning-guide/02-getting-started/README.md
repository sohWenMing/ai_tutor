# Module 02: Getting Started

> *"The journey of a thousand miles begins with a single command."*

**Duration:** 2-3 hours  
**Type:** Setup + First Steps  
**Prerequisites:** Module 01 (Terminal Fundamentals)

---

## Overview

This module takes you from zero to your first successful agentic coding session. By the end, you'll have a working setup and have completed your first real task with an AI coding assistant.

**What you will learn:**
- System requirements and installation
- Authentication and provider setup
- Your first interactive session
- Project initialization and AGENTS.md
- Basic interaction patterns

---

## Table of Contents

- [Part 1: System Requirements](#part-1-system-requirements)
- [Part 2: Installation](#part-2-installation)
- [Part 3: Authentication Setup](#part-3-authentication-setup)
- [Part 4: Your First Session](#part-4-your-first-session)
- [Part 5: Project Initialization](#part-5-project-initialization)
- [Part 6: Basic Interaction Patterns](#part-6-basic-interaction-patterns)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: System Requirements

### Hardware Requirements

**Minimum:**
- 4GB RAM
- 1GB free disk space
- Stable internet connection

**Recommended:**
- 8GB+ RAM
- SSD storage
- Fast, reliable internet (latency affects responsiveness)

### Software Requirements

**Required:**
- Operating System: Windows 10+, macOS 10.15+, or Linux (Ubuntu 20.04+)
- Terminal emulator
- Git (version 2.20+)

**Recommended:**
- Node.js (v18+ for npm installations)
- A modern code editor (VS Code, Neovim, etc.)

### Verification Commands

Run these to check your environment:

```bash
# Check operating system
uname -a    # macOS/Linux
ver         # Windows

# Check Git
git --version
# Should output: git version 2.x.x

# Check Node.js (optional, for npm install)
node --version
# Should output: v18.x.x or higher

# Check terminal
echo $TERM
# Should output something like: xterm-256color
```

---

## Part 2: Installation

### Installing OpenCode

OpenCode is our primary platform. Multiple installation methods are available:

**Option 1: Using npm (Recommended)**

```bash
npm install -g opencode
```

**Option 2: Using Homebrew (macOS/Linux)**

```bash
brew install opencode-cli/tap/opencode
```

**Option 3: Using curl script**

```bash
curl -fsSL https://opencode.ai/install.sh | sh
```

**Option 4: Windows (Scoop)**

```bash
scoop install opencode
```

**Option 5: Windows (Chocolatey)**

```bash
choco install opencode
```

**Verify Installation:**

```bash
opencode --version
# Should output version number
```

### Installing Claude Code

Claude Code is our secondary reference platform:

**Option 1: Using npm**

```bash
npm install -g @anthropic-ai/claude-code
```

**Option 2: macOS/Linux script**

```bash
curl -fsSL https://claude.ai/install.sh | sh
```

**Verify Installation:**

```bash
claude --version
# Should output version number
```

### Troubleshooting Installation

**"Command not found" after installation:**

```bash
# Check if npm global bin is in PATH
npm config get prefix
# Add to PATH in your shell config:
export PATH="$PATH:$(npm config get prefix)/bin"
```

**Permission errors on npm install:**

```bash
# Don't use sudo! Fix npm permissions instead:
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH=~/.npm-global/bin:$PATH
# Add that export to your shell config
```

**Version conflicts:**

```bash
# Use a Node version manager
nvm install 20
nvm use 20
npm install -g opencode
```

---

## Part 3: Authentication Setup

### Understanding API Keys

Agentic coding tools communicate with LLM providers via API keys. These keys:
- Authenticate your requests
- Track your usage
- Determine your billing

⚠️ **Security Warning:** Treat API keys like passwords. Never:
- Commit them to git
- Share them publicly
- Paste them in shared documents

### OpenCode: Multi-Provider Setup

OpenCode supports multiple providers. Set up at least one:

**Anthropic (Claude models):**

```bash
export ANTHROPIC_API_KEY="sk-ant-api03-..."
```

**OpenAI (GPT models):**

```bash
export OPENAI_API_KEY="sk-..."
```

**AWS Bedrock:**

```bash
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_REGION="us-east-1"
```

**Google Vertex AI:**

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/credentials.json"
export GOOGLE_CLOUD_PROJECT="your-project-id"
```

**Using the /connect command:**

OpenCode has an interactive setup:

```bash
opencode
> /connect

# Follow the prompts to set up your provider
```

### Claude Code: Anthropic Setup

Claude Code only uses Anthropic's API:

```bash
export ANTHROPIC_API_KEY="sk-ant-api03-..."
```

Or authenticate via the Claude login flow:

```bash
claude auth login
```

### Storing API Keys Securely

**Option 1: Shell Configuration (Simple)**

Add to `~/.bashrc` or `~/.zshrc`:

```bash
export ANTHROPIC_API_KEY="your-key-here"
```

**Option 2: Separate secrets file (Better)**

Create `~/.secrets` (not tracked by git):

```bash
# ~/.secrets
export ANTHROPIC_API_KEY="your-key-here"
export OPENAI_API_KEY="your-key-here"
```

Source it in your shell config:

```bash
# ~/.bashrc or ~/.zshrc
source ~/.secrets
```

**Option 3: dotenv files (Per-project)**

Create `.env` in project root (add to `.gitignore`!):

```bash
ANTHROPIC_API_KEY=your-key-here
```

**Option 4: System keychain (Most secure)**

```bash
# macOS
security add-generic-password -a "anthropic" -s "api_key" -w "your-key"

# Then retrieve in shell config
export ANTHROPIC_API_KEY=$(security find-generic-password -a "anthropic" -s "api_key" -w)
```

---

## Part 4: Your First Session

### Starting OpenCode

Navigate to a project directory and start:

```bash
cd ~/projects/myapp
opencode
```

You'll see the OpenCode TUI (Terminal User Interface):

```
┌─────────────────────────────────────────────────────────────────┐
│ OpenCode                                              [Claude]  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Welcome to OpenCode!                                           │
│                                                                 │
│  Current directory: ~/projects/myapp                            │
│  Model: claude-3-5-sonnet                                       │
│                                                                 │
│                                                                 │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│ > Type a message or /help for commands                          │
└─────────────────────────────────────────────────────────────────┘
```

### Starting Claude Code

```bash
cd ~/projects/myapp
claude
```

You'll see a similar interface:

```
╭─────────────────────────────────────────────────────────────────╮
│ Claude Code                                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Working in: ~/projects/myapp                                   │
│                                                                 │
│  How can I help you today?                                      │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│ >                                                               │
╰─────────────────────────────────────────────────────────────────╯
```

### Your First Conversation

Try these starter prompts:

```
> What files are in this project?
```

The agent will use the `ls` or `Glob` tool to list files and describe what it finds.

```
> Read the package.json file and summarize it
```

The agent will read the file and provide a summary.

```
> Create a simple hello world function in a new file called hello.js
```

The agent will create the file. **Review the change before accepting!**

### Understanding Tool Usage

When the agent takes action, you'll see tool calls:

```
Agent: I'll read the package.json file.

[Tool: Read]
Path: package.json
Result: {
  "name": "myapp",
  "version": "1.0.0",
  ...
}

Agent: This is a Node.js project called "myapp" version 1.0.0...
```

---

## Part 5: Project Initialization

### Creating AGENTS.md (OpenCode)

The AGENTS.md file gives the agent persistent context about your project. Initialize it:

```bash
opencode
> /init
```

This creates an `AGENTS.md` file:

```markdown
# Project: myapp

## Overview
[Description of what this project does]

## Tech Stack
- Node.js
- Express
- PostgreSQL

## Conventions
- Use camelCase for variables
- Use PascalCase for components
- Tests in __tests__ folders

## Important Files
- src/index.js - Main entry point
- src/config.js - Configuration

## Do Not Touch
- migrations/ - Database migrations (managed separately)
- .env files - Secrets (never commit)
```

### Creating CLAUDE.md (Claude Code)

Same concept, different filename:

```bash
claude
> /memory
```

Or manually create `CLAUDE.md` with similar content.

### Best Practices for Memory Files

**Do include:**
- Project purpose and architecture overview
- Tech stack and versions
- Coding conventions and style guide
- Important file locations
- Files/directories to avoid modifying
- Common commands (build, test, deploy)

**Don't include:**
- Secrets or API keys
- Personal information
- Extremely long content (wastes context)
- Information the agent can discover by reading files

**Example AGENTS.md:**

```markdown
# E-Commerce API

## Overview
REST API for an e-commerce platform. Handles products, orders, users, and payments.

## Tech Stack
- Node.js 20 + TypeScript
- Express 4.x
- PostgreSQL 15 + Prisma ORM
- Redis for caching
- Jest for testing

## Directory Structure
- src/routes/ - API endpoints
- src/services/ - Business logic
- src/models/ - Prisma models
- src/middleware/ - Express middleware
- tests/ - Test files (mirror src structure)

## Conventions
- Use async/await, not callbacks
- All endpoints return JSON
- Error responses use { error: string, code: number }
- Database queries go through services, not routes
- Every public function needs JSDoc comments

## Commands
- npm run dev - Start development server
- npm test - Run tests
- npm run build - Build for production
- npm run migrate - Run database migrations

## Do Not Modify
- prisma/migrations/ - Managed by Prisma CLI
- .env* files - Contain secrets
- package-lock.json - Only modify via npm
```

---

## Part 6: Basic Interaction Patterns

### Pattern 1: Ask Questions

Use the agent to understand code:

```
> What does the authenticateUser function in src/auth.js do?

> Explain the data flow when a user places an order

> What tests exist for the UserService?
```

### Pattern 2: Make Changes

Request specific modifications:

```
> Add input validation to the createUser function in src/routes/users.js

> Create a new endpoint GET /api/products/:id that returns a single product

> Fix the bug in calculateTotal where it doesn't handle empty arrays
```

### Pattern 3: Plan Before Acting

Ask for a plan first:

```
> I want to add caching to the API. What's your plan?

Agent: Here's my plan:
1. Add Redis client configuration
2. Create a cache service wrapper
3. Add caching to GET /products endpoint
4. Set 5-minute TTL
5. Add cache invalidation on product updates

Should I proceed?

> Yes, but use a 10-minute TTL instead
```

### Pattern 4: Review and Iterate

After changes, review and refine:

```
> Show me the diff of what you changed

> Actually, move the cache configuration to a separate file

> Now write tests for the cache service
```

### Pattern 5: Use File References

Reference specific files with @:

```
> Look at @src/auth.js and @src/middleware/auth.js - are they consistent?

> The bug is somewhere in @src/services/order.js - find it
```

### Common First Session Mistakes

**Mistake 1: Too vague**
```
Bad:  "Make the code better"
Good: "Refactor the fetchUser function to use async/await instead of callbacks"
```

**Mistake 2: Too much at once**
```
Bad:  "Build me a complete authentication system"
Good: "Create a login endpoint that accepts email and password"
```

**Mistake 3: Not reviewing changes**
```
Bad:  Auto-approve everything
Good: Read every diff, understand what changed
```

**Mistake 4: No context**
```
Bad:  "Fix the bug"
Good: "The login fails when password has special characters. 
       The error is on line 47 of auth.js. Fix the regex pattern."
```

---

## Exercises

### Exercise 2.1: Installation Verification

1. Install OpenCode (or Claude Code)
2. Verify the installation with `--version`
3. Check that your PATH is correct
4. Document any issues you encountered

### Exercise 2.2: API Key Setup

1. Obtain an API key from your chosen provider
2. Set it up using the shell configuration method
3. Verify it works by starting a session
4. Try the "secrets file" method as an alternative

### Exercise 2.3: First Session

1. Create a new directory for practice: `mkdir agentic-practice && cd agentic-practice`
2. Initialize git: `git init`
3. Start an agentic session
4. Ask the agent to create a simple JavaScript file
5. Review the created file
6. Commit the changes

### Exercise 2.4: Project Initialization

1. Use a real project (or create a sample project)
2. Run the `/init` command
3. Edit the generated memory file to accurately describe the project
4. Start a new session and verify the agent uses the memory file

### Exercise 2.5: Interaction Patterns

Practice each pattern:

1. Ask the agent to explain something in the codebase
2. Ask the agent to make a small change
3. Ask the agent to plan before acting
4. Ask the agent to iterate on a change
5. Use @ file references

### Exercise 2.6: Recovery Practice

1. Ask the agent to make a change
2. Use `/undo` to revert it
3. Make the change again with modifications
4. Verify git shows the correct state

---

## Knowledge Check

1. What are the minimum system requirements for running agentic coding tools?

2. Name three methods for installing OpenCode.

3. Why should you never commit API keys to git?

4. What is the purpose of AGENTS.md (or CLAUDE.md)?

5. What command initializes a project in OpenCode?

6. What's wrong with this prompt: "Make it better"?

7. What should you always do before accepting changes from the agent?

8. How do you reference a specific file in your prompt?

9. What's the benefit of asking the agent to plan before acting?

10. What's the `/undo` command for?

---

## Platform Comparison

| Concept | Claude Code | OpenCode | Notes |
|---------|-------------|----------|-------|
| CLI command | `claude` | `opencode` | Entry point |
| Memory file | CLAUDE.md | AGENTS.md | Persistent project context |
| Init command | N/A | `/init` | OpenCode has explicit init |
| Auth method | `claude auth login` | `/connect` or env vars | Claude has login flow |
| Providers | Anthropic only | Multiple | OpenCode is multi-provider |
| Undo | `/undo` | `/undo` | Both support undo |

---

## Quick Reference

### Installation Commands

```bash
# OpenCode
npm install -g opencode
brew install opencode-cli/tap/opencode
curl -fsSL https://opencode.ai/install.sh | sh

# Claude Code
npm install -g @anthropic-ai/claude-code
```

### Authentication

```bash
# Environment variables
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."

# Interactive (OpenCode)
opencode
> /connect
```

### Session Commands

| Command | Description |
|---------|-------------|
| `/help` | Show available commands |
| `/init` | Initialize project (OpenCode) |
| `/clear` | Clear conversation |
| `/undo` | Undo last change |
| `/redo` | Redo undone change |
| `/cost` | Show token usage |

### Prompt Patterns

```
# Ask questions
What does [function] do?
Explain the [concept] in this codebase

# Make changes
Add [feature] to [file]
Fix the bug in [function] where [description]

# Plan first
I want to [goal]. What's your plan?

# Use file references
Look at @src/file.js and [do something]
```

---

## Summary

In this module, you learned:

- **System requirements**: What you need to run agentic coding tools
- **Installation**: Multiple methods for OpenCode and Claude Code
- **Authentication**: Setting up API keys securely
- **First session**: Starting the tool, basic commands, understanding tool usage
- **Project initialization**: Creating AGENTS.md/CLAUDE.md for persistent context
- **Interaction patterns**: Ask, make changes, plan, review, iterate

You now have a working setup and know the basics of interacting with an agentic coding assistant.

---

## Next Steps

Now that you can run agentic sessions, let's learn about the core tools the agent uses to read, write, and search your codebase.

Continue to [Module 03: Core Tools](../03-core-tools/README.md).
