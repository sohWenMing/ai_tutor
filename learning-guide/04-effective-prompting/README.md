# Module 04: Effective Prompting

> *"The quality of your questions determines the quality of your answers."*

**Duration:** 4-5 hours  
**Type:** Core Skills  
**Prerequisites:** Module 03 (Core Tools)

---

## Overview

The difference between a frustrating agentic coding session and a productive one often comes down to how you communicate with the agent. This module teaches prompt engineering specifically for agentic workflows — which differs significantly from chat-based prompting.

**What you will learn:**
- Prompting fundamentals for agentic AI (not chat)
- The CRISP framework for effective prompts
- Prompt patterns: Surgical Edit, Scaffold, Bug Hunt, Refactor, Explain
- Anti-patterns and common mistakes
- Iterative prompting and refinement
- Using @-mentions for file references
- Plan mode vs Build mode

---

## Table of Contents

- [Part 1: Prompting Fundamentals](#part-1-prompting-fundamentals)
- [Part 2: The CRISP Framework](#part-2-the-crisp-framework)
- [Part 3: Prompt Patterns](#part-3-prompt-patterns)
- [Part 4: Anti-Patterns and Mistakes](#part-4-anti-patterns-and-mistakes)
- [Part 5: Iterative Prompting](#part-5-iterative-prompting)
- [Part 6: Plan Mode vs Build Mode](#part-6-plan-mode-vs-build-mode)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Prompting Fundamentals

### Chat AI vs. Agentic AI Prompting

When chatting with an AI, you might ask:
> "How do I add authentication to an Express app?"

The AI responds with information and examples. You do the work.

When prompting an agentic AI, you're giving instructions for it to execute:
> "Add JWT authentication to the Express app in src/app.js. Create a middleware in src/middleware/auth.js. Use the jsonwebtoken library."

The agent will actually make these changes. The prompt needs to be more specific because it drives real actions.

### The Specificity Spectrum

```
Vague                                              Precise
├────────────────────────────────────────────────────┤
│                                                    │
│ "Fix the bug"          "Add a feature"            │
│        │                     │                     │
│        ▼                     ▼                     │
│   What bug?            What feature?              │
│   Which file?          Where exactly?             │
│   What's broken?       What behavior?             │
│                                                    │
│                "Fix the null pointer error in     │
│                 handleSubmit() in src/form.js,    │
│                 line 47, where userData is        │
│                 accessed before checking if       │
│                 the API response was successful"  │
│                              │                     │
│                              ▼                     │
│                         ACTIONABLE                 │
└────────────────────────────────────────────────────┘
```

### The Prompt Components

Every effective prompt has these elements:

| Component | Purpose | Example |
|-----------|---------|---------|
| **Goal** | What you want accomplished | "Add input validation" |
| **Location** | Where to make changes | "in src/routes/users.js" |
| **Context** | Background information | "We use Joi for validation" |
| **Constraints** | What NOT to do | "Don't modify the database schema" |
| **Acceptance criteria** | How to verify success | "Should reject emails without @" |

---

## Part 2: The CRISP Framework

CRISP is a framework for structuring prompts to agentic AI:

### C - Context

Provide relevant background information.

```
Context example:
"This is a REST API built with Express and PostgreSQL. 
We use Prisma as our ORM. Authentication is handled via JWT tokens.
The current issue is that users can access other users' data."
```

### R - Role (Optional)

Sometimes it helps to assign a role:

```
Role example:
"Act as a senior security engineer reviewing this code for vulnerabilities."
```

### I - Instructions

Clear, specific directions for what to do.

```
Instructions example:
"Add authorization checks to ensure users can only access their own data.
1. Check the user ID from the JWT token
2. Compare with the requested resource's owner ID
3. Return 403 Forbidden if they don't match"
```

### S - Specifics

Details, file names, function names, exact requirements.

```
Specifics example:
"Modify these endpoints in src/routes/users.js:
- GET /users/:id (line 24)
- PUT /users/:id (line 45)
- DELETE /users/:id (line 67)

Use the existing authMiddleware from src/middleware/auth.js
The user ID is available at req.user.id"
```

### P - Perspective

What angle to approach from, what to prioritize.

```
Perspective example:
"Prioritize security over convenience. 
It's better to be overly restrictive than to miss an edge case.
Add logging for all authorization failures."
```

### CRISP Example - Complete Prompt

```
CONTEXT:
We have an e-commerce API with a vulnerability - users can view other 
users' order history by changing the user ID in the URL.

ROLE:
Act as a security engineer fixing this authorization bug.

INSTRUCTIONS:
Add proper authorization checks to the orders endpoints.
1. Extract user ID from the JWT token (already decoded by middleware)
2. Verify the requested orders belong to that user
3. Return 403 with "Access denied" message if unauthorized
4. Log all authorization failures for security auditing

SPECIFICS:
- File: src/routes/orders.js
- Endpoints to fix: GET /orders/:userId, GET /orders/:orderId
- User ID is at req.user.id (set by authMiddleware)
- Use the existing logger from src/utils/logger.js

PERSPECTIVE:
Be thorough - check every code path. It's critical that no 
unauthorized access is possible. Add tests for the new checks.
```

---

## Part 3: Prompt Patterns

### Pattern 1: Surgical Edit

For precise, targeted changes.

```
Prompt pattern:
"In [FILE], change [SPECIFIC THING] from [OLD] to [NEW].
Don't modify anything else."

Example:
"In src/config.js, change the API_TIMEOUT constant from 5000 to 10000.
Don't modify any other configuration values."
```

**When to use:** Bug fixes, configuration changes, small updates.

### Pattern 2: Scaffold

For generating new code structures.

```
Prompt pattern:
"Create a new [TYPE] called [NAME] in [LOCATION] with:
- [FEATURE 1]
- [FEATURE 2]
- [FEATURE 3]
Follow the same patterns used in [EXISTING EXAMPLE]."

Example:
"Create a new Express router called productRouter in src/routes/products.js with:
- GET /products (list all)
- GET /products/:id (get one)
- POST /products (create)
- PUT /products/:id (update)
- DELETE /products/:id (delete)
Follow the same patterns used in src/routes/users.js."
```

**When to use:** New features, new files, new components.

### Pattern 3: Bug Hunt

For finding and fixing bugs.

```
Prompt pattern:
"There's a bug where [SYMPTOM]. 
It happens when [CONDITION].
Expected behavior: [EXPECTED]
Actual behavior: [ACTUAL]
Start investigating in [LOCATION]."

Example:
"There's a bug where user login fails silently.
It happens when the password contains special characters like @#$.
Expected behavior: Successful login with valid credentials
Actual behavior: Returns 401 even with correct password
Start investigating in src/auth/login.js, particularly the 
password comparison logic around line 45."
```

**When to use:** Debugging, investigating issues.

### Pattern 4: Refactor

For improving code without changing behavior.

```
Prompt pattern:
"Refactor [CODE/FILE] to [IMPROVEMENT].
Requirements:
- Keep the same public API/interface
- Don't change external behavior
- Add/update tests to verify behavior preserved"

Example:
"Refactor the UserService class in src/services/user.js to:
- Use async/await instead of callbacks
- Extract database queries into separate methods
- Add proper error handling with custom error classes
Requirements:
- Keep all public method signatures the same
- All existing tests should still pass
- Add JSDoc comments to public methods"
```

**When to use:** Code cleanup, performance optimization, pattern updates.

### Pattern 5: Explain

For understanding code.

```
Prompt pattern:
"Explain how [THING] works.
Start with the high-level flow, then go into implementation details.
Point out any potential issues or improvements."

Example:
"Explain how the order processing pipeline works.
Start with the high-level flow from order creation to fulfillment,
then go into implementation details of each step.
Point out any potential race conditions or failure points."
```

**When to use:** Onboarding, documentation, code review prep.

### Pattern 6: Test Generation

For creating tests.

```
Prompt pattern:
"Write tests for [FUNCTION/MODULE] covering:
- Happy path scenarios
- Edge cases: [LIST]
- Error conditions: [LIST]
Use [TESTING FRAMEWORK] and follow the patterns in [EXISTING TESTS]."

Example:
"Write tests for the validateEmail function in src/utils/validators.js covering:
- Happy path: valid emails
- Edge cases: plus addressing (user+tag@domain.com), subdomains, 
  long domains
- Error conditions: missing @, multiple @, empty string, null
Use Jest and follow the patterns in src/utils/__tests__/validators.test.js"
```

**When to use:** Adding test coverage, TDD.

---

## Part 4: Anti-Patterns and Mistakes

### Anti-Pattern 1: The Vague Request

```
❌ BAD: "Make it faster"
✅ GOOD: "Optimize the database queries in getUserOrders() - currently 
         takes 2s, target is under 200ms. Consider adding indexes, 
         reducing N+1 queries, or implementing caching."

❌ BAD: "Fix the bug"
✅ GOOD: "Fix the bug in calculateTotal() where it returns NaN when 
         the items array contains products with null prices."

❌ BAD: "Add tests"
✅ GOOD: "Add unit tests for the PaymentService class, covering 
         successful payments, declined cards, and timeout errors."
```

### Anti-Pattern 2: The Kitchen Sink

Asking for too much at once.

```
❌ BAD: "Build me a complete authentication system with login, 
        signup, password reset, OAuth, two-factor auth, session 
        management, and remember me functionality."

✅ GOOD: Break it down:
1. "Create the login endpoint with email/password"
2. "Add the signup endpoint with validation"
3. "Implement password reset flow"
(Then continue incrementally)
```

### Anti-Pattern 3: Assuming Knowledge

```
❌ BAD: "Use our standard error handling"
✅ GOOD: "Use our standard error handling pattern from 
         src/utils/errors.js - wrap in AppError class with 
         appropriate status codes"

❌ BAD: "Make it like the other services"
✅ GOOD: "Follow the same pattern as UserService in 
         src/services/user.js - constructor injection of 
         dependencies, async methods returning DTOs"
```

### Anti-Pattern 4: No Constraints

```
❌ BAD: "Refactor the authentication module"
✅ GOOD: "Refactor the authentication module.
         Constraints:
         - Don't change any public method signatures
         - Keep backward compatibility with existing tokens
         - Don't modify the database schema
         - Complete the refactor in the auth module only"
```

### Anti-Pattern 5: Blind Trust

```
❌ BAD: Auto-approve all changes without review

✅ GOOD: 
- Read every diff
- Run tests after changes
- Verify behavior manually
- Ask questions about changes you don't understand
```

---

## Part 5: Iterative Prompting

### The Refinement Loop

Most tasks aren't completed in one prompt. Plan for iteration:

```
┌─────────────────────────────────────────────────────────────┐
│                    ITERATION CYCLE                          │
│                                                             │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐             │
│   │  Prompt  │───►│  Review  │───►│ Feedback │──┐          │
│   └──────────┘    └──────────┘    └──────────┘  │          │
│        ▲                                        │          │
│        │                                        │          │
│        └────────────────────────────────────────┘          │
│                                                             │
│   Continue until satisfied                                  │
└─────────────────────────────────────────────────────────────┘
```

### Iteration Examples

**Initial prompt:**
```
Create a function to validate email addresses.
```

**Review:** Works but too permissive.

**Refinement:**
```
The email validation is too permissive. Add these checks:
- Must have exactly one @
- Domain must have at least one dot
- No spaces allowed
- Minimum 5 characters total
```

**Review:** Better but missing tests.

**Refinement:**
```
Add Jest tests for the email validation function covering:
- Valid emails: basic, with plus sign, with dots in name
- Invalid emails: no @, multiple @, spaces, too short
```

### Feedback Patterns

**Be specific about what's wrong:**
```
"The function works but has a bug - it accepts 'user@' 
as valid. The regex needs to require characters after the @."
```

**Point to the location:**
```
"There's an issue in line 15 - the error message says 'invalid email'
but should include the actual validation failure reason."
```

**Ask for alternatives:**
```
"This approach works but seems complex. Is there a simpler 
way to achieve the same result?"
```

---

## Part 6: Plan Mode vs Build Mode

### Understanding Modes

Most agentic tools have two modes:

| Mode | Purpose | Agent Behavior |
|------|---------|----------------|
| **Plan Mode** | Think and strategize | Agent analyzes, explains, proposes |
| **Build Mode** | Execute changes | Agent reads, writes, runs commands |

### When to Use Plan Mode

```
Use Plan Mode when:
- Starting a complex task
- You're unsure of the approach
- Multiple valid solutions exist
- You want to understand before acting
- The change has high risk

Example:
"[Plan Mode] I need to add caching to the API. 
What are our options and what do you recommend?"

Agent response (no file changes):
"Here are three caching approaches we could take:

1. In-memory cache (simple-cache)
   Pros: Simple, no infrastructure
   Cons: Lost on restart, no sharing

2. Redis cache
   Pros: Persistent, shareable, fast
   Cons: Requires Redis server

3. Database query caching
   Pros: Automatic with Prisma
   Cons: Limited control

Given your single-server setup, I recommend option 1 
for now with an interface that allows switching to 
Redis later. Should I proceed with this approach?"
```

### When to Use Build Mode

```
Use Build Mode when:
- You know what you want
- The task is straightforward
- You've already planned
- Quick changes needed

Example:
"[Build Mode] Add the in-memory cache to the 
getProducts endpoint as we discussed."

Agent response (makes actual changes):
"I'll implement the caching now.

[Tool: Read] src/routes/products.js
[Tool: Write] src/utils/cache.js
[Tool: Edit] src/routes/products.js

Done. I've:
1. Created cache utility in src/utils/cache.js
2. Added caching to getProducts with 5-min TTL
3. Added cache invalidation on product updates"
```

### Switching Between Modes

**OpenCode:** Press Tab to toggle between Plan and Build mode
**Claude Code:** Use explicit flags or phrasing

```
# Start in Plan Mode
"Let's plan this out first - don't make any changes yet.
How should we approach adding user roles to the system?"

# Switch to Build Mode  
"Good plan. Go ahead and implement step 1."
```

---

## Exercises

### Exercise 4.1: CRISP Practice

Rewrite these vague prompts using the CRISP framework:

1. "Add validation"
2. "Make the tests pass"
3. "Clean up this code"
4. "Add a new feature"
5. "Fix the performance issue"

### Exercise 4.2: Pattern Matching

For each scenario, identify which prompt pattern to use and write the prompt:

1. The signup form accepts invalid phone numbers
2. Need to create a new API endpoint for comments
3. Don't understand how the payment flow works
4. Want to convert callbacks to async/await
5. Need to add test coverage to the utils module

### Exercise 4.3: Anti-Pattern Detection

Identify what's wrong with these prompts and improve them:

1. "Just make it work"
2. "Build complete CRUD for users, posts, comments, and likes"
3. "Handle errors properly"
4. "Make it more secure"
5. "Use best practices"

### Exercise 4.4: Iterative Refinement

Start with this prompt and practice iteration:

1. Initial: "Create a password strength checker function"
2. Review the result and provide feedback
3. Iterate at least 3 times to improve the solution
4. Document what feedback you gave at each step

### Exercise 4.5: Plan vs Build

Practice mode switching:

1. Start in Plan Mode: "I want to add WebSocket support to the app"
2. Review the plan and ask questions
3. Switch to Build Mode for the first step
4. Return to Plan Mode before the next major step
5. Complete the implementation with mode-appropriate prompts

### Exercise 4.6: File Reference Practice

Practice using @ mentions:

1. Ask the agent to compare two similar files using @file references
2. Ask the agent to modify a file based on patterns in another file
3. Ask the agent to explain how multiple files work together

---

## Knowledge Check

1. What's the main difference between prompting chat AI vs. agentic AI?

2. What do the letters in CRISP stand for?

3. When should you use the "Surgical Edit" prompt pattern?

4. What's wrong with the prompt "Make it better"?

5. Why is the "Kitchen Sink" anti-pattern problematic?

6. What is iterative prompting, and why is it important?

7. When should you use Plan Mode vs. Build Mode?

8. How do you switch between modes in OpenCode?

9. What are three things you should include in a bug fix prompt?

10. Why should you always include constraints in refactoring prompts?

---

## Platform Comparison

| Concept | Claude Code | OpenCode | Notes |
|---------|-------------|----------|-------|
| Plan Mode | Implicit/flag | Tab to toggle | OpenCode has explicit toggle |
| File references | @file | @file | Same syntax |
| Mode indicator | N/A | Lower right | OpenCode shows current mode |
| Plan command | Use phrasing | Tab key | Different mechanisms |

---

## Quick Reference

### CRISP Framework

| Letter | Meaning | Purpose |
|--------|---------|---------|
| C | Context | Background information |
| R | Role | Agent's perspective |
| I | Instructions | What to do |
| S | Specifics | Details and locations |
| P | Perspective | Priorities and approach |

### Prompt Patterns

| Pattern | Use For | Key Elements |
|---------|---------|--------------|
| Surgical Edit | Small targeted changes | File, line, exact change |
| Scaffold | New code generation | Type, name, features, example |
| Bug Hunt | Debugging | Symptom, condition, expected vs actual |
| Refactor | Code improvement | Goal, constraints, verification |
| Explain | Understanding | Scope, detail level, focus areas |
| Test Gen | Adding tests | Function, cases, framework |

### Anti-Patterns to Avoid

| Anti-Pattern | Problem | Fix |
|--------------|---------|-----|
| Vague | No actionable direction | Be specific |
| Kitchen Sink | Too much at once | Break down |
| Assumed Knowledge | Missing context | Provide references |
| No Constraints | Scope creep | Define boundaries |
| Blind Trust | Accepting bad changes | Always review |

### Mode Selection

| Situation | Mode |
|-----------|------|
| Starting complex task | Plan |
| Exploring options | Plan |
| High-risk changes | Plan |
| Clear requirements | Build |
| After planning | Build |
| Quick fixes | Build |

---

## Summary

In this module, you learned:

- **Prompting fundamentals**: Agentic prompts need more specificity than chat prompts
- **CRISP framework**: Context, Role, Instructions, Specifics, Perspective
- **Prompt patterns**: Surgical Edit, Scaffold, Bug Hunt, Refactor, Explain, Test Gen
- **Anti-patterns**: Vague, Kitchen Sink, Assumed Knowledge, No Constraints, Blind Trust
- **Iterative prompting**: Plan for multiple rounds of refinement
- **Mode selection**: Plan Mode for thinking, Build Mode for executing

Effective prompting is a skill that improves with practice. Keep a log of prompts that work well and build your personal playbook.

---

## Next Steps

Great prompts need great context. Let's learn how to manage the agent's memory and context window for longer, more effective sessions.

Continue to [Module 05: Memory and Context](../05-memory-and-context/README.md).
