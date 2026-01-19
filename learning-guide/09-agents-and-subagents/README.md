# Module 09: Agents and Sub-Agents

> *"Divide and conquer — the art of delegating to specialized assistants."*

**Duration:** 5-6 hours  
**Type:** Advanced Feature  
**Prerequisites:** Module 08 (Skills)

---

## Overview

Sub-agents are specialized AI assistants that focus on specific types of tasks. Instead of one generalist agent doing everything, you can delegate to specialists: a security agent, a testing agent, a documentation agent, and so on.

**What you will learn:**
- Agent architecture concepts
- Built-in sub-agents
- Creating custom sub-agents
- Sub-agent coordination patterns
- Context management for sub-agents

---

## Table of Contents

- [Part 1: Agent Architecture](#part-1-agent-architecture)
- [Part 2: Built-in Sub-Agents](#part-2-built-in-sub-agents)
- [Part 3: Creating Custom Sub-Agents](#part-3-creating-custom-sub-agents)
- [Part 4: Coordination Patterns](#part-4-coordination-patterns)
- [Part 5: Context Management](#part-5-context-management)
- [Part 6: Best Practices](#part-6-best-practices)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Agent Architecture

### What is an Agent?

An agent is an AI system with:
- **Goals**: What it's trying to accomplish
- **Tools**: What actions it can take
- **Context**: What information it has
- **Autonomy**: How much it can do without asking

```
┌─────────────────────────────────────────────────────────────┐
│                        AGENT                                 │
│                                                             │
│   ┌───────────┐   ┌───────────┐   ┌───────────┐            │
│   │   GOALS   │   │   TOOLS   │   │  CONTEXT  │            │
│   │           │   │           │   │           │            │
│   │ - Fix bug │   │ - Read    │   │ - Files   │            │
│   │ - Add test│   │ - Write   │   │ - History │            │
│   │           │   │ - Shell   │   │ - Skills  │            │
│   └───────────┘   └───────────┘   └───────────┘            │
│                         │                                   │
│                         ▼                                   │
│              ┌─────────────────────┐                        │
│              │ Agent Loop          │                        │
│              │ Perceive→Think→Act  │                        │
│              └─────────────────────┘                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Main Agent vs Sub-Agents

```
┌─────────────────────────────────────────────────────────────┐
│                     MAIN AGENT                               │
│                  (Orchestrator)                              │
│                                                             │
│  Handles: General tasks, coordination, user communication   │
│                                                             │
│                         │                                   │
│           ┌─────────────┼─────────────┐                     │
│           │             │             │                     │
│           ▼             ▼             ▼                     │
│     ┌──────────┐  ┌──────────┐  ┌──────────┐               │
│     │ SECURITY │  │  TEST    │  │   DOC    │               │
│     │  AGENT   │  │  AGENT   │  │  AGENT   │               │
│     │          │  │          │  │          │               │
│     │ Reviews  │  │ Creates  │  │ Writes   │               │
│     │ security │  │ tests    │  │ docs     │               │
│     └──────────┘  └──────────┘  └──────────┘               │
│                                                             │
│     SUB-AGENTS: Specialized, focused, limited scope         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Why Use Sub-Agents?

| Benefit | Explanation |
|---------|-------------|
| **Specialization** | Each agent is expert at one thing |
| **Focus** | Smaller context, more relevant knowledge |
| **Safety** | Limited permissions per agent |
| **Parallelization** | Multiple agents can work simultaneously |
| **Modularity** | Easy to add/remove/update agents |

---

## Part 2: Built-in Sub-Agents

### Common Built-in Agents

**Explore Agent:**
- Purpose: Investigate and understand code
- Tools: Read, Search, Navigate
- Does NOT: Modify files

**Plan Agent:**
- Purpose: Think through approaches
- Tools: Read, Search
- Does NOT: Execute changes

**General Agent:**
- Purpose: Handle broad tasks
- Tools: All available
- Does: Anything within permissions

### Using Built-in Agents

```
You: "I need to understand how authentication works in this codebase"

[Main agent delegates to Explore agent]

Explore Agent: "I'll investigate the authentication system.

[Searches for auth-related files]
[Reads key authentication files]
[Maps the auth flow]

Here's what I found:
1. Authentication entry point: src/auth/index.ts
2. Login flow: src/auth/login.ts → src/services/authService.ts
3. Session management: src/middleware/session.ts
4. Token handling: src/utils/jwt.ts

The flow is:
Login request → Validate credentials → Create JWT → 
Set session cookie → Return user data"
```

---

## Part 3: Creating Custom Sub-Agents

### Agent Definition File

**OpenCode (opencode.json):**

```json
{
  "agents": {
    "security-reviewer": {
      "name": "Security Reviewer",
      "description": "Reviews code for security vulnerabilities",
      "systemPrompt": "You are a security expert...",
      "tools": ["Read", "Grep", "Glob"],
      "permissions": {
        "write": "deny",
        "shell": "deny"
      }
    }
  }
}
```

**Claude Code (.claude/agents/):**

```markdown
<!-- .claude/agents/security-reviewer.md -->
---
name: Security Reviewer
description: Reviews code for security vulnerabilities
tools:
  - Read
  - Grep
  - Glob
permissions:
  write: deny
  shell: deny
---

# Security Reviewer Agent

You are a security expert specializing in code review. Your job is to:
- Identify security vulnerabilities
- Check for common attack vectors
- Review authentication and authorization
- Flag sensitive data handling issues

## Focus Areas
1. SQL/NoSQL injection
2. XSS vulnerabilities
3. Authentication bypasses
4. Authorization flaws
5. Sensitive data exposure
6. Input validation
7. Error handling leaks

## Output Format
Provide findings as:
- CRITICAL: Exploitable vulnerability
- HIGH: Significant security risk
- MEDIUM: Should be addressed
- LOW: Minor concern

DO NOT modify any files. Only report findings.
```

### Custom Agent Examples

**Test Agent:**

```markdown
---
name: Test Agent
description: Creates comprehensive tests
tools:
  - Read
  - Write
  - Edit
  - Shell
permissions:
  write: "tests/**"
  shell: "npm test"
---

# Test Agent

You are a testing expert. You:
- Create comprehensive test suites
- Follow TDD principles
- Use Jest and React Testing Library
- Mock external dependencies
- Cover edge cases

## Test Structure
- Unit tests for each function
- Integration tests for workflows
- Snapshot tests for components

## Conventions
- Files: `*.test.ts` or `*.spec.ts`
- Location: Same directory as source OR tests/
- Naming: describe('[Module]') → it('should [behavior]')
```

**Documentation Agent:**

```markdown
---
name: Documentation Agent
description: Creates and maintains documentation
tools:
  - Read
  - Write
  - Edit
  - Glob
permissions:
  write: ["*.md", "docs/**"]
---

# Documentation Agent

You are a technical writer. You:
- Create clear, concise documentation
- Update READMEs when code changes
- Generate API documentation
- Write user guides

## Documentation Types
- README.md: Project overview, setup, usage
- API.md: Endpoint documentation
- CONTRIBUTING.md: How to contribute
- CHANGELOG.md: Version history

## Style Guide
- Use present tense
- Include code examples
- Keep paragraphs short
- Use headings for navigation
```

---

## Part 4: Coordination Patterns

### Pattern 1: Sequential

Agents work one after another.

```
Task: Add new feature with tests and docs

┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Development │───►│    Test     │───►│    Doc      │
│   Agent     │    │    Agent    │    │    Agent    │
│             │    │             │    │             │
│ Creates     │    │ Adds tests  │    │ Updates     │
│ feature     │    │ for feature │    │ docs        │
└─────────────┘    └─────────────┘    └─────────────┘
```

**When to use:**
- Tasks have dependencies
- Order matters
- One agent's output is another's input

### Pattern 2: Parallel

Agents work simultaneously.

```
Task: Comprehensive code review

         ┌─────────────────────────────┐
         │         MAIN AGENT          │
         │    (divides the work)       │
         └──────────────┬──────────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
  ┌───────────┐   ┌───────────┐   ┌───────────┐
  │ Security  │   │Performance│   │  Style    │
  │  Review   │   │  Review   │   │  Review   │
  │           │   │           │   │           │
  │  Checks   │   │  Checks   │   │  Checks   │
  │ vulnera-  │   │ efficiency│   │ conven-   │
  │ bilities  │   │  issues   │   │ tions     │
  └─────┬─────┘   └─────┬─────┘   └─────┬─────┘
        │               │               │
        └───────────────┼───────────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  Combined       │
               │  Review Report  │
               └─────────────────┘
```

**When to use:**
- Independent tasks
- Speed is important
- Different expertise needed

### Pattern 3: Hierarchical

Main agent supervises sub-agents.

```
              ┌─────────────────────┐
              │    ORCHESTRATOR     │
              │    (Main Agent)     │
              └──────────┬──────────┘
                         │
                         │ Delegates & monitors
                         │
         ┌───────────────┼───────────────┐
         │               │               │
         ▼               ▼               ▼
   ┌───────────┐   ┌───────────┐   ┌───────────┐
   │ Sub-Agent │   │ Sub-Agent │   │ Sub-Agent │
   │     A     │   │     B     │   │     C     │
   └─────┬─────┘   └─────┬─────┘   └─────┬─────┘
         │               │               │
         │ Reports back  │               │
         └───────────────┼───────────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │    ORCHESTRATOR     │
              │ Reviews & combines  │
              └─────────────────────┘
```

**When to use:**
- Complex tasks needing oversight
- Quality control requirements
- Results need synthesis

### Pattern 4: Consultation

Specialist agent provides advice.

```
Main Agent: "I'm about to modify the auth system..."

         ┌──────────────────────────────────────────┐
         │               MAIN AGENT                 │
         │   "Should I use JWT or session cookies?" │
         └────────────────────┬─────────────────────┘
                              │
                              │ Consults
                              ▼
         ┌──────────────────────────────────────────┐
         │            SECURITY AGENT                │
         │  "For your use case, I recommend JWT     │
         │   because... Here are the security       │
         │   considerations..."                     │
         └────────────────────┬─────────────────────┘
                              │
                              │ Advice
                              ▼
         ┌──────────────────────────────────────────┐
         │               MAIN AGENT                 │
         │   Implements JWT following advice        │
         └──────────────────────────────────────────┘
```

**When to use:**
- Domain expertise needed
- Before major decisions
- Risk assessment

---

## Part 5: Context Management

### Sub-Agent Context

Each sub-agent has its own context:

```
┌─────────────────────────────────────────────────────────────┐
│                    MAIN AGENT CONTEXT                        │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Full conversation history                              │  │
│  │ All files read                                         │  │
│  │ Project-wide knowledge                                 │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  When delegating to sub-agent:                              │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │          SUB-AGENT CONTEXT (Limited)                │    │
│  │  ┌─────────────────────────────────────────────┐    │    │
│  │  │ Agent-specific instructions                  │    │    │
│  │  │ Relevant files only                          │    │    │
│  │  │ Task-specific context                        │    │    │
│  │  └─────────────────────────────────────────────┘    │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Context Passing Strategies

**Minimal Context:**
```
Main: "Security agent, review src/auth.js for vulnerabilities"
Sub:  Gets only src/auth.js and task description
```

**Rich Context:**
```
Main: "Security agent, review src/auth.js. 
       Related files are middleware/auth.js and services/authService.ts.
       We're using JWT for authentication."
Sub:  Gets auth.js + related files + context about JWT
```

**Full Context (Expensive):**
```
Main: "Security agent, here's everything about the project..."
Sub:  Gets full context (expensive, often unnecessary)
```

### Auto-Compaction for Sub-Agents

Sub-agents automatically compact when context gets full:

```
Sub-agent working...
[Context at 80%]
[Auto-compact triggered]
[Summary of work so far preserved]
[Continues with fresh context]
```

---

## Part 6: Best Practices

### Design Principles

1. **Single Responsibility**: Each agent does one thing well
2. **Minimal Permissions**: Only grant what's needed
3. **Clear Boundaries**: Define what each agent can/cannot do
4. **Explicit Handoffs**: Clear communication between agents

### Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Too many agents | Coordination overhead | Consolidate related tasks |
| Overlapping responsibilities | Conflicts, duplication | Clear boundaries |
| Full permissions everywhere | Security risk | Minimal permissions |
| No error handling | Agents fail silently | Add fallback behavior |

### When NOT to Use Sub-Agents

- Simple, straightforward tasks
- Tasks requiring lots of context sharing
- When overhead exceeds benefit
- When you need tight coordination

---

## Exercises

### Exercise 9.1: Identify Agent Opportunities

Review your workflow and identify:
1. Three specialized tasks that could be agents
2. What tools each would need
3. What permissions each should have
4. How they would coordinate

### Exercise 9.2: Create a Security Agent

1. Create a security review agent
2. Define its tools (Read, Grep only)
3. Define its focus areas
4. Test it on your codebase
5. Review the findings

### Exercise 9.3: Create a Test Agent

1. Create a testing agent
2. Give it write access to tests/ only
3. Define your testing conventions
4. Have it create tests for a module
5. Run the tests it created

### Exercise 9.4: Coordination Practice

Practice each coordination pattern:
1. Sequential: Feature → Test → Doc
2. Parallel: Multiple review agents
3. Hierarchical: Main supervises workers
4. Consultation: Ask specialist for advice

### Exercise 9.5: Context Optimization

1. Create a task requiring multiple agents
2. Try minimal context passing
3. Try rich context passing
4. Compare results and efficiency
5. Document best approach for your use case

### Exercise 9.6: Agent System Design

Design a complete agent system for your project:
1. List all agents needed
2. Define each agent's role
3. Map coordination patterns
4. Define permissions for each
5. Document the system

---

## Knowledge Check

1. What are the four components of an agent?

2. What's the difference between the main agent and sub-agents?

3. Name three built-in sub-agents and their purposes.

4. What are the four coordination patterns?

5. When should you use parallel vs sequential coordination?

6. Why do sub-agents have limited context?

7. What happens when a sub-agent's context fills up?

8. Name three things to include in a custom agent definition.

9. When should you NOT use sub-agents?

10. What is the principle of minimal permissions for agents?

---

## Platform Comparison

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Sub-agents | Subagents | Agents |
| Config location | `.claude/agents/` | `opencode.json` |
| Built-in Explore | Yes | Similar |
| Built-in Plan | Yes | Plan mode |
| Custom agents | Markdown files | JSON + Markdown |

---

## Quick Reference

### Agent Definition Template

```markdown
---
name: Agent Name
description: What it does
tools:
  - Read
  - Write
permissions:
  write: "path/pattern"
  shell: "deny"
---

# Agent Name

You are a specialist in [domain].

## Responsibilities
- [What this agent does]

## Approach
- [How it works]

## Constraints
- [What it cannot do]
```

### Coordination Patterns

| Pattern | Use When |
|---------|----------|
| Sequential | Dependencies, order matters |
| Parallel | Independent, speed matters |
| Hierarchical | Oversight needed |
| Consultation | Expert advice needed |

### Sub-Agent Permissions

| Agent Type | Read | Write | Shell |
|------------|------|-------|-------|
| Explore | All | Deny | Deny |
| Review | All | Deny | Deny |
| Test | All | tests/ | npm test |
| Doc | All | *.md | Deny |
| Full | All | Ask | Ask |

---

## Summary

In this module, you learned:

- **Agent architecture**: Goals, tools, context, autonomy
- **Built-in agents**: Explore, Plan, General-purpose
- **Custom agents**: How to define and configure them
- **Coordination patterns**: Sequential, Parallel, Hierarchical, Consultation
- **Context management**: How sub-agents handle limited context
- **Best practices**: Single responsibility, minimal permissions, clear boundaries

Sub-agents let you create a team of specialized assistants, each expert at their specific domain. Use them to improve quality, safety, and efficiency.

---

## Next Steps

Now let's learn about hooks — automation that runs at key moments in the agent lifecycle.

Continue to [Module 10: Hooks and Automation](../10-hooks-and-automation/README.md).
