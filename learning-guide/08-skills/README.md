# Module 08: Skills

> *"Teach the agent once, use the capability forever."*

**Duration:** 4-5 hours  
**Type:** Advanced Feature  
**Prerequisites:** Module 07 (Permissions and Security)

---

## Overview

Skills are reusable capabilities that you teach to your agent. Unlike commands (which you invoke explicitly), skills are invoked by the agent when it determines they're needed. Think of skills as specialized knowledge that the agent can apply automatically.

**What you will learn:**
- What skills are and how they differ from commands and tools
- Built-in skills available out of the box
- Creating custom skills
- Skill patterns for different use cases
- Skill organization and management

---

## Table of Contents

- [Part 1: Understanding Skills](#part-1-understanding-skills)
- [Part 2: Skills vs Commands vs Tools](#part-2-skills-vs-commands-vs-tools)
- [Part 3: Built-in Skills](#part-3-built-in-skills)
- [Part 4: Creating Custom Skills](#part-4-creating-custom-skills)
- [Part 5: Skill Patterns](#part-5-skill-patterns)
- [Part 6: Skill Management](#part-6-skill-management)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Understanding Skills

### What is a Skill?

A skill is a documented capability that tells the agent HOW to perform a specific type of task. When the agent encounters a relevant situation, it can apply the skill.

```
Traditional approach:
You: "Create a React component"
Agent: Creates component using its general knowledge

Skill-enhanced approach:
You: "Create a React component"
Agent: [Applies your-project-component-skill]
       Creates component following YOUR conventions, 
       YOUR file structure, YOUR testing patterns
```

### How Skills Work

```
┌──────────────────────────────────────────────────────────────┐
│                       AGENT                                   │
│                                                              │
│   Receives task: "Create a new API endpoint"                 │
│                        │                                     │
│                        ▼                                     │
│              ┌─────────────────┐                             │
│              │ Skill Matching  │                             │
│              │ Do I have a     │                             │
│              │ skill for this? │                             │
│              └────────┬────────┘                             │
│                       │                                      │
│         ┌─────────────┴─────────────┐                        │
│         │                           │                        │
│         ▼                           ▼                        │
│   ┌───────────┐              ┌───────────┐                   │
│   │ NO SKILL  │              │ HAS SKILL │                   │
│   │ Use base  │              │ Apply the │                   │
│   │ knowledge │              │ skill     │                   │
│   └───────────┘              └─────┬─────┘                   │
│                                    │                         │
│                                    ▼                         │
│                          ┌─────────────────┐                 │
│                          │ api-endpoint    │                 │
│                          │ skill:          │                 │
│                          │ - Use Express   │                 │
│                          │ - Add to routes/│                 │
│                          │ - Include auth  │                 │
│                          │ - Add tests     │                 │
│                          └─────────────────┘                 │
└──────────────────────────────────────────────────────────────┘
```

### Skills are Contextual Knowledge

Skills encode project-specific knowledge:

| Without Skill | With Skill |
|---------------|------------|
| Generic patterns | Your team's patterns |
| Default structure | Your directory structure |
| Common conventions | Your conventions |
| Standard approach | Your preferred approach |

---

## Part 2: Skills vs Commands vs Tools

### The Distinction

| Concept | Invoked By | Purpose | Example |
|---------|------------|---------|---------|
| **Tools** | Agent | Low-level actions | Read, Write, Shell |
| **Commands** | User | Session control | /clear, /undo |
| **Skills** | Agent | High-level capabilities | create-component |

### Detailed Comparison

```
TOOLS (Primitive Actions)
├── Read         → Read file contents
├── Write        → Create file
├── Edit         → Modify file
├── Shell        → Run command
└── Grep         → Search content

COMMANDS (User Controls)
├── /help        → Show help
├── /clear       → Reset context
├── /undo        → Revert change
├── /cost        → Show usage
└── /custom      → Custom commands

SKILLS (Agent Capabilities)
├── create-test  → How to create tests in this project
├── add-endpoint → How to add API endpoints
├── refactor     → How to refactor following our patterns
├── document     → How to write documentation
└── deploy       → How to prepare for deployment
```

### When to Use Each

| Situation | Use |
|-----------|-----|
| Need to read a file | Tool (Read) |
| Want to clear context | Command (/clear) |
| Create component following project conventions | Skill |
| Run a specific npm command | Command (custom) |
| Agent needs to search codebase | Tool (Grep) |
| Agent needs to create tests in your style | Skill |

---

## Part 3: Built-in Skills

### Common Built-in Skills

Most platforms include these capabilities:

**Code Analysis:**
- Analyze code for issues
- Identify patterns and anti-patterns
- Find security vulnerabilities

**Code Generation:**
- Create boilerplate
- Generate from templates
- Scaffold new modules

**Testing:**
- Generate test cases
- Identify untested code paths
- Create mocks and fixtures

**Documentation:**
- Generate JSDoc/docstrings
- Create README content
- Document APIs

### Using Built-in Skills

You don't explicitly invoke skills — the agent uses them automatically:

```
You: "Analyze this function for potential issues"

Agent: [Internally applies code-analysis skill]
       
"I found several issues in this function:
1. Missing null check on line 15
2. Potential memory leak from unclosed connection
3. Error handling doesn't cover network failures
..."
```

---

## Part 4: Creating Custom Skills

### Skill File Structure

**OpenCode (.opencode/skills/):**

```
.opencode/
└── skills/
    ├── create-component.md
    ├── add-endpoint.md
    ├── write-test.md
    └── code-review.md
```

**Claude Code (.claude/skills/):**

```
.claude/
└── skills/
    ├── create-component.md
    ├── add-endpoint.md
    ├── write-test.md
    └── code-review.md
```

### Basic Skill Template

```markdown
# Skill: Create React Component

## When to Use
Use this skill when asked to create a new React component, 
UI element, or page component.

## Steps

1. Create component directory at `src/components/[Name]/`
2. Create files:
   - `[Name].tsx` - Main component
   - `[Name].test.tsx` - Tests
   - `[Name].styles.ts` - Styled components
   - `index.ts` - Exports

3. Component structure:
   ```typescript
   import React from 'react';
   import { Container } from './[Name].styles';
   
   interface [Name]Props {
     // Props here
   }
   
   export const [Name]: React.FC<[Name]Props> = ({ ...props }) => {
     return (
       <Container>
         {/* Component content */}
       </Container>
     );
   };
   
   export default [Name];
   ```

4. Add tests using React Testing Library
5. Export from index.ts

## Example

Creating a `UserCard` component would create:
- src/components/UserCard/UserCard.tsx
- src/components/UserCard/UserCard.test.tsx
- src/components/UserCard/UserCard.styles.ts
- src/components/UserCard/index.ts

## Notes
- Always use TypeScript
- Props interface is always named `[Name]Props`
- Include default export AND named export
```

### Skill with Frontmatter

```markdown
---
name: add-api-endpoint
description: Create a new REST API endpoint
triggers:
  - add endpoint
  - create endpoint
  - new API route
  - add route
---

# Add API Endpoint

## When to Use
When adding a new REST API endpoint to the Express application.

## Steps

1. Determine the resource name and HTTP method
2. Create route handler in `src/routes/[resource].ts`
3. Add service method in `src/services/[resource]Service.ts`
4. Add validation schema in `src/schemas/[resource].ts`
5. Register route in `src/routes/index.ts`
6. Create tests in `tests/routes/[resource].test.ts`

## Route Handler Template

```typescript
import { Router } from 'express';
import { validate } from '../middleware/validate';
import { [resource]Schema } from '../schemas/[resource]';
import { [Resource]Service } from '../services/[resource]Service';

const router = Router();

router.get('/', async (req, res) => {
  const items = await [Resource]Service.findAll();
  res.json(items);
});

router.get('/:id', async (req, res) => {
  const item = await [Resource]Service.findById(req.params.id);
  if (!item) return res.status(404).json({ error: 'Not found' });
  res.json(item);
});

router.post('/', validate([resource]Schema), async (req, res) => {
  const item = await [Resource]Service.create(req.body);
  res.status(201).json(item);
});

export default router;
```

## Conventions
- Use async/await for all database operations
- Return 201 for successful creation
- Return 404 with `{ error: 'Not found' }` for missing resources
- Use the validate middleware for all write operations
```

---

## Part 5: Skill Patterns

### Pattern 1: Analysis Skill

For examining code and providing insights.

```markdown
# Skill: Security Analysis

## Purpose
Analyze code for security vulnerabilities

## When to Use
When reviewing code for security issues, auditing endpoints,
or before deploying to production.

## Analysis Checklist

1. **Input Validation**
   - Are all inputs validated?
   - Is sanitization applied?
   - Are SQL/NoSQL injections prevented?

2. **Authentication**
   - Are auth checks present?
   - Is the auth middleware applied?
   - Are sessions properly managed?

3. **Authorization**
   - Are permission checks in place?
   - Is data access properly scoped?
   - Can users access others' data?

4. **Data Protection**
   - Are sensitive fields encrypted?
   - Is PII properly handled?
   - Are secrets exposed in logs?

5. **Error Handling**
   - Do errors leak sensitive info?
   - Are errors properly logged?
   - Is user-facing error info safe?

## Output Format
Provide findings as:
- CRITICAL: Immediate fix required
- HIGH: Fix before production
- MEDIUM: Should be addressed
- LOW: Nice to fix
```

### Pattern 2: Generation Skill

For creating new code.

```markdown
# Skill: Generate Test Suite

## Purpose
Create comprehensive test suite for a module

## When to Use
When asked to add tests, improve coverage, or test a feature.

## Test Categories

1. **Unit Tests**
   - Test each function in isolation
   - Mock all dependencies
   - Cover success and failure paths

2. **Integration Tests**
   - Test function interactions
   - Use real database (test instance)
   - Test API endpoints end-to-end

3. **Edge Cases**
   - Empty inputs
   - Null/undefined values
   - Boundary values
   - Invalid types

## Test Template

```typescript
describe('[ModuleName]', () => {
  beforeEach(() => {
    // Setup
  });

  afterEach(() => {
    // Cleanup
  });

  describe('[functionName]', () => {
    it('should [expected behavior] when [condition]', async () => {
      // Arrange
      const input = ...;
      
      // Act
      const result = await functionName(input);
      
      // Assert
      expect(result).toBe(...);
    });
  });
});
```

## Coverage Requirements
- Line coverage: 80% minimum
- Branch coverage: 70% minimum
- Function coverage: 90% minimum
```

### Pattern 3: Transformation Skill

For modifying existing code.

```markdown
# Skill: Refactor to Async/Await

## Purpose
Convert callback-based or Promise-chain code to async/await

## When to Use
When modernizing code, improving readability, or fixing 
callback hell.

## Transformation Rules

1. **Function Declaration**
   ```javascript
   // Before
   function fetchData() {
     return promise.then(...)
   }
   
   // After
   async function fetchData() {
     const result = await promise;
     ...
   }
   ```

2. **Error Handling**
   ```javascript
   // Before
   promise
     .then(result => ...)
     .catch(error => ...)
   
   // After
   try {
     const result = await promise;
     ...
   } catch (error) {
     ...
   }
   ```

3. **Parallel Operations**
   ```javascript
   // Before (sequential)
   const a = await fetchA();
   const b = await fetchB();
   
   // After (parallel)
   const [a, b] = await Promise.all([fetchA(), fetchB()]);
   ```

## Preserve
- Function signatures (unless specified)
- Return types
- Error handling behavior
- Test compatibility
```

### Pattern 4: Verification Skill

For checking correctness.

```markdown
# Skill: Pre-Deploy Verification

## Purpose
Verify code is ready for deployment

## Checklist

### Code Quality
- [ ] All tests passing
- [ ] No linter errors
- [ ] Type check passes
- [ ] No console.logs in production code
- [ ] No TODO comments for this release

### Security
- [ ] No hardcoded secrets
- [ ] No exposed API keys
- [ ] Auth checks in place
- [ ] Input validation complete

### Performance
- [ ] No obvious N+1 queries
- [ ] Large queries paginated
- [ ] Appropriate caching
- [ ] No memory leaks

### Documentation
- [ ] README updated
- [ ] API docs current
- [ ] CHANGELOG updated
- [ ] Migration notes if needed

## Output
Report each category as:
✓ PASS - All checks successful
⚠ WARN - Issues that should be reviewed
✗ FAIL - Must fix before deploy
```

### Pattern 5: Workflow Skill

For multi-step processes.

```markdown
# Skill: Feature Development Workflow

## Purpose
Guide through complete feature development

## Workflow Steps

### 1. Planning
- [ ] Create feature branch from main
- [ ] Review requirements
- [ ] Identify affected files
- [ ] Plan the approach

### 2. Implementation
- [ ] Write failing tests (TDD)
- [ ] Implement feature
- [ ] Make tests pass
- [ ] Refactor if needed

### 3. Quality
- [ ] Run full test suite
- [ ] Run linter
- [ ] Run type checker
- [ ] Manual testing

### 4. Documentation
- [ ] Update inline comments
- [ ] Update README if needed
- [ ] Update API docs
- [ ] Add CHANGELOG entry

### 5. Review Prep
- [ ] Self-review diff
- [ ] Clean up commits
- [ ] Write PR description
- [ ] Assign reviewers

## Commands at Each Step
```bash
# Step 1
git checkout -b feature/[name]

# Step 2
npm test -- --watch

# Step 3
npm test && npm run lint && npm run typecheck

# Step 4
# Update docs manually

# Step 5
git diff main...HEAD
git push -u origin feature/[name]
```
```

---

## Part 6: Skill Management

### Organizing Skills

```
.opencode/skills/
├── analysis/
│   ├── security-review.md
│   ├── performance-audit.md
│   └── code-quality.md
├── generation/
│   ├── create-component.md
│   ├── create-endpoint.md
│   └── create-test.md
├── transformation/
│   ├── refactor-async.md
│   ├── extract-function.md
│   └── modernize-syntax.md
├── verification/
│   ├── pre-deploy-check.md
│   ├── pr-checklist.md
│   └── accessibility-audit.md
└── workflows/
    ├── feature-development.md
    ├── bug-fix.md
    └── release.md
```

### Skill Maintenance

**Keep skills updated:**
- Review when conventions change
- Update when tools/frameworks update
- Remove obsolete skills
- Add new skills as patterns emerge

**Version control:**
- Commit skills with project
- Review skill changes in PRs
- Document skill updates in CHANGELOG

### Sharing Skills

**Team sharing:**
- Store in repository
- Document in README
- Review in onboarding

**Cross-project:**
- Create a skills library
- Parameterize project-specific details
- Share via package or git submodule

---

## Exercises

### Exercise 8.1: Identify Skill Opportunities

Review your recent work and identify:
1. Three tasks you do repeatedly
2. The specific steps for each
3. Your conventions for each
4. How a skill could help

### Exercise 8.2: Create an Analysis Skill

Create a skill for analyzing code in your project:
1. Choose a type of analysis (security, performance, etc.)
2. Define the checklist
3. Specify the output format
4. Test it on existing code

### Exercise 8.3: Create a Generation Skill

Create a skill for generating something you create often:
1. Choose what to generate (component, test, endpoint)
2. Document your conventions
3. Include a template
4. Include examples

### Exercise 8.4: Create a Transformation Skill

Create a skill for a common code transformation:
1. Identify before/after patterns
2. Document preservation rules
3. Include edge cases
4. Add examples

### Exercise 8.5: Create a Workflow Skill

Create a skill for a multi-step workflow:
1. Document all steps in order
2. Include checklists
3. Add commands for each step
4. Test the complete workflow

### Exercise 8.6: Skills Organization

Organize skills for your project:
1. Create directory structure
2. Categorize existing skills
3. Identify gaps
4. Plan new skills to create

---

## Knowledge Check

1. What is a skill and how does it differ from a command?

2. When does the agent use a skill?

3. What are the five skill patterns discussed in this module?

4. Where are skills stored in OpenCode vs Claude Code?

5. What should a generation skill include?

6. Why are frontmatter triggers useful?

7. How should skills be organized for a large project?

8. What's the difference between a built-in skill and a custom skill?

9. How do you maintain skills as a project evolves?

10. Name three benefits of using skills over repeated prompts.

---

## Platform Comparison

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Skills feature | Agent Skills | Agent Skills |
| Skills location | `.claude/skills/` | `.opencode/skills/` |
| Skill format | Markdown | Markdown |
| Frontmatter | Supported | Supported |
| Skill triggers | Automatic | Automatic |

---

## Quick Reference

### Skill File Template

```markdown
---
name: skill-name
description: What it does
triggers:
  - trigger phrase 1
  - trigger phrase 2
---

# Skill Name

## When to Use
[Conditions for use]

## Steps
1. [Step 1]
2. [Step 2]

## Template
[Code template if applicable]

## Examples
[Example usage]

## Notes
[Additional information]
```

### Skill Patterns

| Pattern | Purpose |
|---------|---------|
| Analysis | Examine and report |
| Generation | Create new code |
| Transformation | Modify existing code |
| Verification | Check correctness |
| Workflow | Multi-step processes |

### Skills vs Commands vs Tools

| Concept | Invoked By | Purpose |
|---------|------------|---------|
| Tools | Agent | Primitive actions |
| Commands | User | Session control |
| Skills | Agent | High-level capabilities |

---

## Summary

In this module, you learned:

- **What skills are**: Reusable agent capabilities for project-specific knowledge
- **The distinction**: How skills differ from commands and tools
- **Built-in skills**: Analysis, generation, testing, documentation
- **Custom skills**: How to create and structure them
- **Skill patterns**: Analysis, Generation, Transformation, Verification, Workflow
- **Skill management**: Organization, maintenance, and sharing

Skills let you teach the agent your conventions once and have them applied consistently. This reduces repeated instructions and improves the quality of agent output.

---

## Next Steps

Now that you can create skills, let's learn about agents and sub-agents — specialized AI assistants that can work on specific types of tasks.

Continue to [Module 09: Agents and Sub-Agents](../09-agents-and-subagents/README.md).
