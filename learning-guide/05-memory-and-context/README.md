# Module 05: Memory and Context

> *"The art of memory is the art of attention."*

**Duration:** 5-6 hours  
**Type:** Critical Skill  
**Prerequisites:** Module 04 (Effective Prompting)

---

## Overview

Context is the lifeblood of agentic coding sessions. The agent can only work with what fits in its context window, and how you manage that context determines the quality and length of your sessions.

This module goes deep into context windows, memory files, caching, and techniques for maintaining effective sessions over time.

**What you will learn:**
- Understanding context windows deeply
- Project memory files (AGENTS.md structure)
- Hierarchical memory systems
- Context optimization techniques
- Prompt caching strategies
- Session management and handoffs
- The "lost middle" problem and mitigation

---

## Table of Contents

- [Part 1: Context Windows Deep Dive](#part-1-context-windows-deep-dive)
- [Part 2: Project Memory Files](#part-2-project-memory-files)
- [Part 3: Hierarchical Memory](#part-3-hierarchical-memory)
- [Part 4: Context Optimization](#part-4-context-optimization)
- [Part 5: Prompt Caching](#part-5-prompt-caching)
- [Part 6: Session Management](#part-6-session-management)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Context Windows Deep Dive

### What Is a Context Window?

The context window is the total amount of text (measured in tokens) that a model can process in a single interaction. This includes:

```
┌────────────────────────────────────────────────────────────────┐
│                    CONTEXT WINDOW                              │
│                    (e.g., 200K tokens)                         │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ System Prompt / Instructions                              │  │
│  │ (AGENTS.md, base instructions)                            │  │
│  │ ~500-2000 tokens                                          │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Conversation History                                      │  │
│  │ (All previous messages and responses)                     │  │
│  │ Grows with each turn                                      │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Current Files in Context                                  │  │
│  │ (Files being read or edited)                              │  │
│  │ Variable size                                             │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Tool Results                                              │  │
│  │ (Output from commands, searches, etc.)                    │  │
│  │ Variable size                                             │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Space for Response                                        │  │
│  │ (Agent's output tokens)                                   │  │
│  │ Remaining space                                           │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### Context Window Sizes by Model

| Model | Context Window | Approx. Pages |
|-------|---------------|---------------|
| Claude 3.5 Sonnet | 200K tokens | ~500 pages |
| Claude 3 Opus | 200K tokens | ~500 pages |
| GPT-4 Turbo | 128K tokens | ~320 pages |
| GPT-4o | 128K tokens | ~320 pages |
| Llama 3 70B | 8K-32K tokens | ~20-80 pages |

### The "Lost Middle" Problem

Research shows models pay attention unevenly across the context:

```
Attention Distribution:

High  ████████████░░░░░░░░░░░░░░░░░░████████████  High
      │                                        │
      │        LOST MIDDLE                     │
      │     (lower attention)                  │
      │                                        │
      ▼                                        ▼
   Start of                               End of
   Context                                Context

Information at the START and END gets more attention.
Information in the MIDDLE may be partially "forgotten".
```

**Implications:**
- Put important instructions at the START (system prompt)
- Put current task details at the END (your recent messages)
- Be aware that middle conversation history may be less reliable
- Repeat critical information periodically

### Context Exhaustion

When the context fills up:

```
Context Usage Progression:

10%  [██                              ] Fresh session
25%  [█████                           ] Some history
50%  [████████████                    ] Mid-session
75%  [██████████████████              ] Getting full
90%  [██████████████████████████      ] Nearly exhausted
100% [██████████████████████████████] CONTEXT FULL

At 100%: Session will fail or truncate aggressively
```

**Signs of approaching context exhaustion:**
- Agent "forgets" earlier conversation
- Agent asks about things you already discussed
- Responses become shorter or less detailed
- Tool results seem incomplete

---

## Part 2: Project Memory Files

### Purpose of Memory Files

Memory files (AGENTS.md or CLAUDE.md) persist across sessions:

```
Session 1:                    Session 2:
┌──────────────────┐          ┌──────────────────┐
│ Context Window   │          │ Context Window   │
│                  │          │                  │
│ [AGENTS.md]      │          │ [AGENTS.md]      │◄── Same file!
│ [conversation]   │          │ [conversation]   │
│                  │          │                  │
└──────────────────┘          └──────────────────┘
      │                             │
      ▼                             ▼
 Session ends              Session starts fresh
 Context lost              But AGENTS.md persists
```

### AGENTS.md Structure

A well-structured memory file:

```markdown
# Project Name

## Overview
Brief description of what this project does and its purpose.

## Tech Stack
- Language: TypeScript
- Runtime: Node.js 20
- Framework: Express 4.x
- Database: PostgreSQL 15 + Prisma
- Testing: Jest
- Deployment: Docker + AWS ECS

## Architecture
[Brief architecture description or ASCII diagram]

## Directory Structure
```
src/
├── routes/      # API endpoints
├── services/    # Business logic
├── models/      # Database models
├── middleware/  # Express middleware
└── utils/       # Helper functions
```

## Coding Conventions
- Use async/await (not callbacks or raw promises)
- Error handling: Use AppError class from src/utils/errors.js
- Naming: camelCase for variables/functions, PascalCase for classes
- Every function needs JSDoc comments
- Maximum function length: 50 lines

## Important Commands
- `npm run dev` - Start development server
- `npm test` - Run tests
- `npm run build` - Build for production
- `npm run migrate` - Run database migrations

## File-Specific Notes
- `src/config.js` - Environment configuration, uses dotenv
- `src/routes/auth.js` - Authentication endpoints, rate limited
- `src/services/payment.js` - Stripe integration, NEVER modify directly

## Do Not Touch
- `prisma/migrations/` - Managed by Prisma CLI
- `.env*` files - Contain secrets
- `package-lock.json` - Only modify via npm
- `src/generated/` - Auto-generated code

## Current Work
[Update this section with current focus areas]

## Known Issues
- #123: Race condition in order processing (workaround: retry logic)
- #145: Memory leak in WebSocket handler (investigating)
```

### Best Practices for Memory Files

**Do include:**
- Project overview and purpose
- Tech stack with versions
- Directory structure
- Coding conventions and style
- Important commands
- Files/areas to avoid
- Current work focus
- Known issues

**Don't include:**
- Secrets or credentials
- Extremely long content
- Information easily discoverable by reading code
- Outdated information

**Keep it updated:**
- Update "Current Work" section as focus changes
- Remove resolved known issues
- Add new conventions as they emerge
- Review monthly for accuracy

---

## Part 3: Hierarchical Memory

### Multi-Level Memory System

Both platforms support memory at multiple levels:

```
┌────────────────────────────────────────────────────────────────┐
│ PROJECT ROOT                                                   │
│ └── AGENTS.md (or CLAUDE.md)                                   │
│     Global project context, applies everywhere                 │
│                                                                │
│     ┌────────────────────────────────────────────────────────┐ │
│     │ src/                                                   │ │
│     │ └── AGENTS.md                                          │ │
│     │     Context for src directory specifically             │ │
│     │                                                        │ │
│     │     ┌────────────────────────────────────────────────┐ │ │
│     │     │ src/components/                                │ │ │
│     │     │ └── AGENTS.md                                  │ │ │
│     │     │     Component-specific conventions             │ │ │
│     │     └────────────────────────────────────────────────┘ │ │
│     │                                                        │ │
│     │     ┌────────────────────────────────────────────────┐ │ │
│     │     │ src/services/                                  │ │ │
│     │     │ └── AGENTS.md                                  │ │ │
│     │     │     Service layer conventions                  │ │ │
│     │     └────────────────────────────────────────────────┘ │ │
│     └────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────┘
```

### When to Use Directory-Level Memory

**Use directory-level AGENTS.md when:**
- A directory has special conventions
- Complex subsystem needs documentation
- Team members need specific guidance
- Different rules apply than project root

**Example: src/components/AGENTS.md**
```markdown
# Component Guidelines

## Structure
Every component should have:
- ComponentName.tsx - Main component
- ComponentName.test.tsx - Tests
- ComponentName.stories.tsx - Storybook stories
- index.ts - Exports

## Conventions
- Use functional components with hooks
- Props interface named ComponentNameProps
- Export both named and default
- Use CSS modules for styling

## Testing
- Test all prop variations
- Test user interactions
- Test accessibility (use @testing-library/jest-dom)
```

---

## Part 4: Context Optimization

### Strategy 1: Selective Reading

Don't read entire files when you only need parts:

```
❌ Wasteful:
"Read the entire 5000-line config file"

✅ Efficient:
"Read lines 45-60 of the config file where database settings are"
```

### Strategy 2: Clear Context Periodically

Use `/clear` when:
- Starting a new unrelated task
- Context is filling up
- Agent seems confused about history

```
> /clear

# Start fresh with clear context
> Now let's work on a completely different feature...
```

### Strategy 3: Compact Before Clear

Use `/compact` to summarize history before clearing:

```
> /compact

# Agent summarizes conversation:
"Summary of session:
- Fixed authentication bug in auth.js
- Added rate limiting middleware
- Updated tests for new endpoints
- Remaining: Need to document API changes"

# Context is now smaller but key information preserved
```

### Strategy 4: Reference Files, Don't Quote

```
❌ Inefficient:
"Here's the entire file content: [2000 lines]..."

✅ Efficient:
"Look at @src/services/user.js - specifically the createUser function"
```

### Strategy 5: Summarize Long Outputs

When tool outputs are long:

```
> Run the test suite

[500 lines of test output]

> Please summarize the test results - which tests failed and why?

# Agent provides concise summary instead of you parsing all output
```

### Strategy 6: Task Batching

Group related tasks:

```
❌ Inefficient (context overhead each time):
"Fix the bug"
[full context]
"Now add a test"
[full context again]
"Update documentation"
[full context again]

✅ Efficient (share context):
"Fix the bug in validateEmail(), add tests for it, 
 and update the JSDoc comments. Do all three."
[one context load]
```

---

## Part 5: Prompt Caching

### How Prompt Caching Works

Many LLM providers cache repeated prompt prefixes:

```
First Request:
┌────────────────────────────────────────────────────┐
│ System prompt + AGENTS.md + conversation           │
│ [CACHED]                                           │
│                                                    │
│ + New user message                                 │
│ [NOT CACHED]                                       │
└────────────────────────────────────────────────────┘

Second Request (same prefix):
┌────────────────────────────────────────────────────┐
│ System prompt + AGENTS.md + conversation           │
│ [HIT CACHE - instant, cheaper]                     │
│                                                    │
│ + New user message                                 │
│ [NOT CACHED]                                       │
└────────────────────────────────────────────────────┘
```

### Benefits of Prompt Caching

| Benefit | Impact |
|---------|--------|
| **Cost** | Cached tokens cost less (often 90% less) |
| **Speed** | Cached prefix doesn't need reprocessing |
| **Consistency** | Same prompt prefix = more consistent behavior |

### Maximizing Cache Hits

**Keep stable content first:**
```
1. System instructions (stable)
2. AGENTS.md content (stable)
3. Long-term conversation (semi-stable)
4. Recent messages (changes each turn)
```

**Don't randomize prompt order:**
```
❌ Random order each request = no cache hits
✅ Consistent order = cache hits
```

**Avoid unnecessary prompt variations:**
```
❌ "Please help me with authentication" (varies)
   "I need help with auth please" (varies)
   
✅ Consistent phrasing for similar requests
```

---

## Part 6: Session Management

### Planning for Long Tasks

For tasks that exceed a single session:

```
Task: Refactor entire authentication system

Session 1:
├── Analyze current auth architecture
├── Create refactoring plan
├── Implement new token service
└── Update AGENTS.md with progress note

Session 2:
├── Read progress from AGENTS.md
├── Continue with middleware updates
├── Update tests
└── Update AGENTS.md

Session 3:
├── Complete remaining work
├── Integration testing
├── Clean up AGENTS.md progress notes
└── Done
```

### Creating Handoff Documents

For complex multi-session work, create explicit handoffs:

```markdown
# Handoff: Auth Refactoring

## Completed
- [x] Token service refactor (src/services/token.js)
- [x] New JWT validation logic
- [x] Unit tests for token service

## In Progress
- [ ] Update auth middleware (started, see TODO in file)
- [ ] Integration tests

## Remaining
- [ ] Update password reset flow
- [ ] Migration script for existing tokens
- [ ] Documentation updates

## Important Notes
- Old token format: base64(userId:timestamp)
- New token format: JWT with claims {sub, iat, exp}
- Migration must handle both formats for 30 days

## Files Modified
- src/services/token.js (complete)
- src/middleware/auth.js (in progress)
- tests/services/token.test.js (complete)
```

### Session Boundaries

Natural points to end a session:
- Task completion
- Context reaching 60-70% full
- Switching to unrelated work
- End of work period
- Agent showing signs of confusion

### Recovery from Context Exhaustion

If context fills up mid-task:

```
1. Save current work (commit to git)
2. Note what's in progress
3. Start new session
4. Explicitly re-establish context:

   "I was working on refactoring the auth middleware.
   Here's where I left off: [brief summary]
   The relevant files are @src/middleware/auth.js
   and @src/services/token.js
   Let's continue from the validateToken function."
```

---

## Exercises

### Exercise 5.1: Context Window Awareness

1. Start a new session and work on a moderately complex task
2. Observe the context usage indicator (if available)
3. Note when the agent starts showing signs of context pressure
4. Practice using `/compact` before context exhaustion

### Exercise 5.2: Create an AGENTS.md

1. Choose a project (yours or sample)
2. Create an AGENTS.md following the structure template
3. Include all recommended sections
4. Test it by starting a session and asking the agent about the project

### Exercise 5.3: Hierarchical Memory

1. Create a directory-level AGENTS.md for a specific subsystem
2. Test that the agent uses both root and directory memory
3. Verify directory-specific rules override root rules appropriately

### Exercise 5.4: Context Optimization

Practice each optimization strategy:

1. Selective reading (line ranges instead of full files)
2. Using `/clear` at appropriate times
3. Using `/compact` to preserve key information
4. File references vs. quoting content
5. Task batching for related changes

### Exercise 5.5: Session Handoff

1. Start a multi-step task
2. Work until 50% complete
3. Create a handoff document
4. Start a new session
5. Use the handoff to continue effectively
6. Evaluate: Did the handoff contain enough information?

### Exercise 5.6: Lost Middle Mitigation

1. Start a session with complex instructions
2. Have a long conversation (use context)
3. Test if the agent remembers early instructions
4. Practice repeating critical information
5. Compare results with and without repetition

---

## Knowledge Check

1. What is a context window, and what does it contain?

2. Explain the "lost middle" problem and how to mitigate it.

3. What are three signs of approaching context exhaustion?

4. What should NOT be included in an AGENTS.md file?

5. When would you use a directory-level memory file?

6. What's the difference between `/clear` and `/compact`?

7. How does prompt caching work, and what are its benefits?

8. What should a good handoff document contain?

9. Name three context optimization strategies.

10. At what context percentage should you consider ending a session?

---

## Platform Comparison

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Project memory | CLAUDE.md | AGENTS.md |
| Memory command | `/memory` | Project config |
| Compact context | `/compact` | `/compact` |
| Clear context | `/clear` | `/clear` |
| Hierarchical memory | Directory-level CLAUDE.md | Directory-level AGENTS.md |

---

## Quick Reference

### Context Window Contents

| Component | Description |
|-----------|-------------|
| System prompt | Base instructions (cached) |
| Memory file | AGENTS.md content (cached) |
| Conversation | All messages this session |
| Tool results | Output from tools |
| Response space | Room for agent output |

### AGENTS.md Essential Sections

```markdown
# Project Name
## Overview
## Tech Stack
## Directory Structure
## Coding Conventions
## Important Commands
## Do Not Touch
```

### Context Commands

| Command | Purpose |
|---------|---------|
| `/clear` | Reset conversation completely |
| `/compact` | Summarize and compress history |
| `/cost` | Check token usage |

### Optimization Strategies

| Strategy | When to Use |
|----------|-------------|
| Selective reading | Large files |
| `/compact` | Before context exhaustion |
| `/clear` | New unrelated task |
| File references | Instead of quoting |
| Task batching | Related changes |

---

## Summary

In this module, you learned:

- **Context windows**: What they contain, how attention is distributed, signs of exhaustion
- **Memory files**: AGENTS.md structure, what to include, how to maintain
- **Hierarchical memory**: Project-level and directory-level memory files
- **Optimization**: Selective reading, clear/compact, file references, task batching
- **Prompt caching**: How it works, how to maximize cache hits
- **Session management**: Planning for long tasks, creating handoffs, recovery strategies

Context management is often the difference between productive multi-hour sessions and frustrating false starts. Master these techniques to get the most out of your agentic coding sessions.

---

## Next Steps

Now that you understand memory and context, let's learn about the commands available to control your agentic coding sessions.

Continue to [Module 06: Commands](../06-commands/README.md).
