# Module 00: Foundation — What is Agentic Coding?

> *"You cannot master a tool you do not understand."*

**Duration:** 3-4 hours  
**Type:** Theory + Mental Models  
**Prerequisites:** None — this is where you begin

---

## Overview

Before you can effectively use agentic coding tools, you need to understand what's happening beneath the surface. This module builds the mental foundation that everything else rests on.

You will learn how Large Language Models (LLMs) actually work, what makes "agentic" different from regular chat AI, and critically — when you should NOT use these tools.

**What you will learn:**
- How LLMs process text (tokens, embeddings, attention, transformers)
- The difference between chat AI and agentic AI
- The agent loop and how autonomous coding works
- When NOT to use agentic coding (safety-critical situations)
- First principles that apply across all platforms

---

## Table of Contents

- [Part 1: How LLMs Actually Work](#part-1-how-llms-actually-work)
- [Part 2: What Makes Agentic Different](#part-2-what-makes-agentic-different)
- [Part 3: The Agent Loop](#part-3-the-agent-loop)
- [Part 4: When NOT to Use Agentic Coding](#part-4-when-not-to-use-agentic-coding)
- [Part 5: First Principles](#part-5-first-principles)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: How LLMs Actually Work

Understanding the machinery beneath the magic makes you a better user. You don't need to be an AI researcher, but you need these mental models.

### Tokens: The Atomic Units

Everything an LLM processes is broken into **tokens**. A token is typically:
- A common word: "the", "and", "code" → 1 token each
- Part of a longer word: "understanding" → "under" + "standing" (2 tokens)
- Punctuation: "!" or "," → 1 token each
- Numbers or special characters: varies

**Why this matters to you:**
- You pay per token (input AND output)
- Context windows are measured in tokens
- Longer prompts = more cost and slower responses
- Code is often MORE tokens than prose (syntax, brackets, indentation)

**Rule of thumb:** 1 token ≈ 4 characters in English, or about 0.75 words.

```
Example token breakdown:
"Hello, world!" → ["Hello", ",", " world", "!"] → 4 tokens

def calculate_sum(a, b):
    return a + b
→ approximately 15-20 tokens (code is token-expensive)
```

### Embeddings: Text as Numbers

After tokenization, each token becomes an **embedding** — a list of numbers (a vector) that represents its meaning in a high-dimensional space.

Think of it like coordinates on a map, but instead of 2 dimensions (x, y), it's hundreds or thousands of dimensions. Words with similar meanings end up "close" to each other in this space.

```
Simplified 2D visualization:

     "happy"  •  • "joyful"
              
    "sad" •      
                   • "code"
         • "angry"        • "program"
```

**Why this matters:**
- This is why LLMs understand synonyms and related concepts
- Semantic search uses embeddings to find "similar" code
- It's also why LLMs can be fooled — similar embeddings can be manipulated

### Attention: How the Model "Thinks"

The breakthrough of modern LLMs is the **attention mechanism**. For each token, the model asks:

> "Which other tokens in this context should I pay attention to when predicting what comes next?"

```
Input: "The cat sat on the mat because it was tired"

When processing "it", attention looks at:
- "cat" (high attention - "it" refers to the cat)
- "mat" (low attention)
- "tired" (medium attention - provides context)
```

This is computed through three learned transformations:
- **Query (Q)**: "What am I looking for?"
- **Key (K)**: "What do I have to offer?"
- **Value (V)**: "What information should I pass along?"

**Why this matters:**
- This is why LLMs can understand context across long documents
- It's also why the "lost middle" problem exists — attention weakens for middle content
- Long-range dependencies (like matching brackets in code) work because of attention

### The Transformer Architecture

```
┌─────────────────────────────────────────┐
│              OUTPUT TOKENS              │
└────────────────────┬────────────────────┘
                     │
         ┌───────────┴───────────┐
         │    OUTPUT LAYER       │
         │  (Token Prediction)   │
         └───────────┬───────────┘
                     │
    ┌────────────────┼────────────────┐
    │                │                │
    ▼                ▼                ▼
┌────────┐    ┌────────┐       ┌────────┐
│Layer N │    │Layer N │  ...  │Layer N │
│Attention│    │  FFN   │       │ Output │
└────┬───┘    └────┬───┘       └────┬───┘
    │              │                │
    └──────────────┼────────────────┘
                   │
         (Repeat N times - dozens to hundreds of layers)
                   │
    ┌──────────────┼────────────────┐
    │              │                │
    ▼              ▼                ▼
┌────────┐    ┌────────┐       ┌────────┐
│Layer 1 │    │Layer 1 │  ...  │Layer 1 │
│Attention│    │  FFN   │       │ Output │
└────┬───┘    └────┬───┘       └────┬───┘
    │              │                │
    └──────────────┼────────────────┘
                   │
         ┌─────────┴─────────┐
         │    EMBEDDINGS     │
         │ (Tokens → Vectors)│
         └─────────┬─────────┘
                   │
         ┌─────────┴─────────┐
         │   TOKENIZATION    │
         │ (Text → Tokens)   │
         └─────────┬─────────┘
                   │
┌──────────────────┴──────────────────┐
│              INPUT TEXT             │
└─────────────────────────────────────┘
```

**Why this matters:**
- More layers = more capability but more computation
- This is why larger models are more expensive
- The architecture is the same across providers — differences are in training data and parameters

### Context Windows

The **context window** is the maximum amount of text (in tokens) that a model can "see" at once. This includes:
- Your prompt (input)
- The model's response (output)
- Any conversation history
- System instructions

```
Context Window Example (200K tokens):

┌─────────────────────────────────────────────────────────┐
│                    CONTEXT WINDOW                       │
│                     (200K tokens)                       │
│                                                         │
│  ┌─────────────────┐                                    │
│  │ System Prompt   │ ~500 tokens                        │
│  │ (AGENTS.md)     │                                    │
│  └─────────────────┘                                    │
│  ┌─────────────────┐                                    │
│  │ Conversation    │ ~50K tokens                        │
│  │ History         │ (grows over time)                  │
│  └─────────────────┘                                    │
│  ┌─────────────────┐                                    │
│  │ Current Files   │ ~30K tokens                        │
│  │ Being Read      │                                    │
│  └─────────────────┘                                    │
│  ┌─────────────────┐                                    │
│  │ Available for   │ ~119.5K tokens                     │
│  │ Response        │ (remaining space)                  │
│  └─────────────────┘                                    │
└─────────────────────────────────────────────────────────┘
```

**The "Lost Middle" Problem:**

Research shows that LLMs pay most attention to:
1. The beginning of the context (primacy effect)
2. The end of the context (recency effect)

Content in the middle gets less attention. This is why:
- Important instructions should go at the start or end
- Very long contexts can lead to "forgotten" information
- Strategic context management is crucial

---

## Part 2: What Makes Agentic Different

### Chat AI vs. Agentic AI

**Chat AI** (what you know from ChatGPT, Claude.ai):
- You ask a question
- It provides an answer
- The answer is just text
- You must act on the information yourself

**Agentic AI** (what this curriculum teaches):
- You describe a goal
- It plans how to achieve it
- It executes actions (reads files, writes code, runs commands)
- It observes results and adapts
- It continues until the goal is met (or you stop it)

```
Chat AI Flow:
┌──────┐    "How do I fix    ┌──────┐    "You should     ┌──────┐
│ You  │ ──────────────────► │  AI  │ ──────────────────► │ You  │
└──────┘    this bug?"       └──────┘    change X to Y"   └──────┘
                                                              │
                                              (You manually make the change)


Agentic AI Flow:
┌──────┐    "Fix the bug    ┌──────────────────────────────────────┐
│ You  │ ─────────────────► │              AGENT                   │
└──────┘    in auth.js"     │                                      │
                            │  1. Read auth.js                     │
      ┌─────────────────────│  2. Analyze the bug                  │
      │                     │  3. Plan the fix                     │
      │                     │  4. Edit auth.js                     │
      │                     │  5. Run tests                        │
      │                     │  6. Verify fix worked                │
      │                     └──────────────────────────────────────┘
      │                                        │
      │         "Done. I fixed the            │
      │          null check on line 47"        │
      ▼                                        ▼
┌──────────────────────────────────────────────────────────────────┐
│                     FILE SYSTEM CHANGED                          │
│                     auth.js modified                             │
└──────────────────────────────────────────────────────────────────┘
```

### The Power Shift

With chat AI, you are the executor. The AI just advises.

With agentic AI, the AI is the executor. You become the supervisor.

This is a fundamental shift in how you work:

| Aspect | Chat AI | Agentic AI |
|--------|---------|------------|
| Role | Advisor | Executor |
| Your job | Do the work | Supervise the work |
| Output | Text suggestions | Actual file changes |
| Risk level | Low (just text) | High (system changes) |
| Speed | Slower (manual execution) | Faster (automated) |
| Skill required | Implementation | Judgment and review |

---

## Part 3: The Agent Loop

Every agentic coding session follows a loop:

```
                    ┌─────────────────┐
                    │     GOAL        │
                    │  (Your prompt)  │
                    └────────┬────────┘
                             │
                             ▼
              ┌──────────────────────────┐
              │        PERCEIVE          │
              │   Read files, search,    │
              │   gather information     │
              └────────────┬─────────────┘
                           │
                           ▼
              ┌──────────────────────────┐
              │         THINK            │
              │   Analyze what's needed, │
              │   understand context     │
              └────────────┬─────────────┘
                           │
                           ▼
              ┌──────────────────────────┐
              │          PLAN            │
              │   Decide what actions    │
              │   to take and in order   │
              └────────────┬─────────────┘
                           │
                           ▼
              ┌──────────────────────────┐
              │          ACT             │
              │   Execute: edit files,   │
              │   run commands, etc.     │
              └────────────┬─────────────┘
                           │
                           ▼
              ┌──────────────────────────┐
              │        OBSERVE           │
              │   Check results: did     │
              │   it work? any errors?   │
              └────────────┬─────────────┘
                           │
                           ▼
              ┌──────────────────────────┐
              │        REFLECT           │◄────────────┐
              │   Goal achieved? Need    │             │
              │   to adjust approach?    │             │
              └────────────┬─────────────┘             │
                           │                          │
              ┌────────────┴────────────┐             │
              │                         │             │
              ▼                         ▼             │
        ┌──────────┐             ┌──────────┐        │
        │   DONE   │             │ CONTINUE │────────┘
        │  Report  │             │  (Loop)  │
        │  results │             └──────────┘
        └──────────┘
```

### Understanding Each Stage

**1. PERCEIVE**
The agent gathers information about the current state:
- Reads relevant files
- Searches the codebase
- Checks git status
- Looks at error messages

**2. THINK**
The agent analyzes what it learned:
- What is the current state?
- What does the goal require?
- What's the gap between them?

**3. PLAN**
The agent decides on a strategy:
- What steps are needed?
- What order should they happen?
- What could go wrong?

**4. ACT**
The agent executes its plan:
- Edits files
- Runs commands
- Creates new files
- Deletes files

**5. OBSERVE**
The agent checks the results:
- Did the command succeed?
- Are there new errors?
- Did tests pass?

**6. REFLECT**
The agent evaluates progress:
- Is the goal achieved?
- Do I need to change approach?
- Should I continue or stop?

### Why This Matters

Understanding this loop helps you:
- **Prompt better**: Give clear goals for the loop to optimize toward
- **Debug problems**: Identify which stage is failing
- **Set boundaries**: Define what actions are acceptable in the ACT stage
- **Know when to intervene**: Recognize when the loop is stuck

---

## Part 4: When NOT to Use Agentic Coding

This might be the most important section. Agentic coding is powerful, but it's not appropriate for everything.

### Never Use For:

**1. Safety-Critical Systems**
- Medical devices
- Aviation software
- Nuclear plant controls
- Autonomous vehicle core logic

Why: The consequences of AI errors are too severe. Human review is insufficient when lives are at stake.

**2. Security-Sensitive Code**
- Authentication systems (without expert review)
- Encryption implementations
- Access control logic
- Payment processing

Why: Security requires specialized knowledge that LLMs can approximate but not guarantee. Subtle bugs can be catastrophic.

**3. Regulatory Compliance Code**
- Financial reporting (SOX compliance)
- Healthcare data handling (HIPAA)
- Privacy implementations (GDPR)

Why: Legal requirements demand traceable, auditable human decisions.

**4. Code You Don't Understand**
- If you can't review and verify the output, don't use it
- If you're not qualified to judge correctness, get someone who is

Why: You are responsible for what ships. "The AI wrote it" is not a defense.

### Use With Extreme Caution For:

**1. Production Database Operations**
- Always review SQL before execution
- Never auto-approve DELETE or UPDATE statements
- Use transactions and backups

**2. Infrastructure Changes**
- Review all terraform/cloud formation changes
- Never auto-approve resource deletions
- Test in staging first

**3. Dependency Updates**
- Review changelogs
- Run full test suites
- Check for breaking changes

**4. API Key or Secret Handling**
- Never let agents see real secrets
- Use environment variables
- Audit what the agent can access

### The Responsibility Rule

> **If you would be fired for a mistake in this code, do not fully delegate it to an AI agent.**

The agent is a tool. You are the professional. The responsibility is yours.

---

## Part 5: First Principles

These principles apply across all agentic coding tools. Internalize them.

### Principle 1: Garbage In, Garbage Out

The quality of your prompt determines the quality of the result.

```
Bad prompt:  "Fix the bug"
Good prompt: "The login function in auth.js returns undefined when the 
              password is correct. The bug appears to be on line 47 where 
              we check the hash comparison. Fix this without changing the 
              function signature."
```

### Principle 2: Context is King

The agent only knows what you tell it (or what it can read). It doesn't have:
- Your mental model of the system
- Knowledge of undocumented conventions
- Understanding of business requirements not in the code

**Always provide:**
- Relevant background
- Constraints and boundaries
- What you've already tried

### Principle 3: Verify Everything

Agents hallucinate. They make confident mistakes. They misunderstand.

**Always:**
- Read the diff before accepting
- Run tests after changes
- Check that the change makes logical sense
- Verify edge cases manually

### Principle 4: Git is Your Safety Net

```bash
# Before ANY agentic session:
git status          # Is working directory clean?
git stash           # Save any uncommitted work
git checkout -b ai-experiment  # Work on a branch

# After the session:
git diff            # Review ALL changes
git add -p          # Stage selectively
git commit          # Commit with meaningful message
```

### Principle 5: Set Boundaries

Tell the agent what NOT to do:

```
"Refactor the UserService class. 
DO NOT:
- Change any public method signatures
- Modify the database schema
- Touch the auth module
- Delete any existing tests"
```

### Principle 6: Start Small

Don't ask for "build me an e-commerce platform." Start with:
- "Create the user model"
- "Add the login endpoint"
- "Write tests for the cart service"

Small, incremental changes are easier to review, test, and rollback.

### Principle 7: Plan Before Build

Use plan mode before build mode. Let the agent think through the approach before executing.

```
You: "I want to add caching to the API. Think through the approach first."

Agent: "Here's my plan:
1. Add Redis connection
2. Create cache service wrapper
3. Add cache to GET endpoints
4. Set TTL of 5 minutes
5. Add cache invalidation on writes

Does this approach look good?"

You: "Yes, proceed." (Or: "No, use in-memory cache instead")
```

### Principle 8: Log and Learn

Keep a development journal:
- What prompts worked well?
- What prompts caused problems?
- What did you have to correct?

This builds your personal playbook.

---

## Exercises

### Exercise 0.1: Token Counting

Take a function from your codebase (or use this example) and estimate the token count:

```python
def calculate_shipping_cost(weight, distance, express=False):
    """Calculate shipping cost based on weight and distance."""
    base_rate = 5.00
    weight_rate = 0.50 * weight
    distance_rate = 0.10 * distance
    
    total = base_rate + weight_rate + distance_rate
    
    if express:
        total *= 1.5
    
    return round(total, 2)
```

1. Estimate how many tokens this is
2. Use a tokenizer (like the OpenAI tokenizer tool) to check
3. Reflect: Was code more token-expensive than you expected?

### Exercise 0.2: Chat vs. Agent Comparison

Think of a recent coding task you did manually. Write out:

1. How you would phrase it to a chat AI (what question would you ask?)
2. How you would phrase it to an agentic AI (what goal would you set?)
3. What's the difference in what you expect back?

### Exercise 0.3: Identify the Loop Stages

Look at this interaction and identify which stage of the agent loop each step represents:

```
1. Agent reads package.json
2. Agent decides npm install is needed
3. Agent runs npm install
4. Agent checks that installation succeeded
5. Agent notices a peer dependency warning
6. Agent investigates which package has the issue
7. Agent updates the package version
8. Agent runs npm install again
9. Agent confirms no more warnings
10. Agent reports completion
```

### Exercise 0.4: When NOT to Use

For each scenario, decide: "Safe for agentic coding?" or "Not safe?"

1. Adding a new REST endpoint to return user profile data
2. Modifying the password hashing algorithm
3. Refactoring CSS classes for better organization
4. Updating the database connection string handling
5. Adding input validation to a form
6. Implementing two-factor authentication
7. Writing unit tests for existing functions
8. Modifying the firewall rules script

### Exercise 0.5: Write Better Prompts

Improve these prompts:

1. Bad: "Make the code faster"
   Your improved version: ___

2. Bad: "Fix the tests"
   Your improved version: ___

3. Bad: "Add logging"
   Your improved version: ___

---

## Knowledge Check

Answer these questions to confirm your understanding:

1. What is a token, and why does it matter for agentic coding?

2. Explain the "lost middle" problem in context windows.

3. What are the three key differences between chat AI and agentic AI?

4. List the six stages of the agent loop.

5. Name three categories of code you should NEVER delegate to an agentic AI.

6. Why is git described as your "safety net" for agentic coding?

7. What does "context is king" mean in practical terms?

8. Explain why "garbage in, garbage out" is even more important for agentic AI than for chat AI.

9. What is the "responsibility rule" for agentic coding?

10. Why should you "start small" when working with agentic coding tools?

---

## Platform Comparison

This module covers foundational concepts that apply equally to both platforms.

| Concept | Claude Code | OpenCode | Notes |
|---------|-------------|----------|-------|
| LLM Foundation | Same | Same | Both use transformer-based LLMs |
| Agent Loop | Same | Same | Universal pattern |
| Context Windows | Provider-dependent | Provider-dependent | Depends on model selected |
| Safety Principles | Same | Same | Platform-agnostic |
| Token Counting | Per Claude pricing | Per provider pricing | OpenCode varies by provider |

---

## Quick Reference

### Token Rules of Thumb
- 1 token ≈ 4 characters
- 1 token ≈ 0.75 words
- Code ≈ 1.5x tokens vs. prose

### The Agent Loop
```
GOAL → PERCEIVE → THINK → PLAN → ACT → OBSERVE → REFLECT → (loop or done)
```

### Never Delegate To AI
- Safety-critical systems
- Security-sensitive code
- Regulatory compliance code
- Code you can't review

### Before Every Session
```bash
git status
git stash  # if needed
git checkout -b ai-work
```

### After Every Session
```bash
git diff
git add -p
git commit -m "descriptive message"
```

---

## Summary

In this module, you learned:

- **How LLMs work**: Tokens, embeddings, attention, transformers — the machinery that powers these tools
- **Chat vs. Agentic**: The fundamental difference between advice-giving and action-taking AI
- **The Agent Loop**: The cycle every agentic session follows (perceive, think, plan, act, observe, reflect)
- **When NOT to use**: Safety-critical, security-sensitive, and regulatory code should not be delegated
- **First Principles**: Garbage in/garbage out, context is king, verify everything, git as safety net, set boundaries, start small, plan before build, log and learn

These foundations will inform everything you learn in subsequent modules.

---

## Next Steps

Now that you understand the conceptual foundation, it's time to learn the practical skills you'll need.

Continue to [Module 01: Terminal Fundamentals](../01-terminal-fundamentals/README.md).
