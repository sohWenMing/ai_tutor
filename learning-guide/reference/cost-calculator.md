# Cost Calculator

> Budget planning and cost optimization for agentic coding

---

## Token Pricing Reference (2026)

### Anthropic Claude Models

| Model | Input (per 1M tokens) | Output (per 1M tokens) |
|-------|----------------------|------------------------|
| Claude Opus 4 | $15.00 | $75.00 |
| Claude Sonnet 4 | $3.00 | $15.00 |
| Claude Haiku | $0.25 | $1.25 |

### OpenAI Models

| Model | Input (per 1M tokens) | Output (per 1M tokens) |
|-------|----------------------|------------------------|
| GPT-4o | $2.50 | $10.00 |
| GPT-4 Turbo | $10.00 | $30.00 |
| GPT-3.5 Turbo | $0.50 | $1.50 |

### Local Models (Ollama)

| Model | Cost |
|-------|------|
| Any local model | $0.00 (electricity only) |

**Note:** Prices are approximate and may vary. Check provider pricing pages for current rates.

---

## Understanding Token Usage

### What Counts as Tokens?

```
┌─────────────────────────────────────────────────────────────────────┐
│                        TOKEN BREAKDOWN                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  INPUT TOKENS (You pay for)                                         │
│  ──────────────────────────                                         │
│  • System prompt (AGENTS.md, config)                                │
│  • Your prompt/question                                             │
│  • File contents you reference                                      │
│  • Previous conversation (context)                                  │
│  • Tool definitions                                                 │
│                                                                     │
│  OUTPUT TOKENS (You pay more for)                                   │
│  ────────────────────────────────                                   │
│  • Agent's response text                                            │
│  • Generated code                                                   │
│  • Tool call requests                                               │
│  • Explanations and reasoning                                       │
│                                                                     │
│  RULE OF THUMB                                                      │
│  ──────────────                                                     │
│  • 1 token ≈ 4 characters (English)                                 │
│  • 1 token ≈ 0.75 words                                             │
│  • 100 tokens ≈ 75 words                                            │
│  • 1,000 tokens ≈ 750 words ≈ 1.5 pages                            │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Token Estimation by Activity

| Activity | Approx. Tokens | Cost (Sonnet) |
|----------|---------------|---------------|
| Simple question | 500 in / 200 out | $0.004 |
| Read single file | 1,000 in / 100 out | $0.004 |
| Write small function | 500 in / 500 out | $0.009 |
| Debug session (10 exchanges) | 10,000 in / 5,000 out | $0.105 |
| Large refactoring | 20,000 in / 10,000 out | $0.210 |
| Code review (medium PR) | 15,000 in / 3,000 out | $0.090 |

---

## Cost Estimation Calculator

### Daily Usage Estimate

```
┌─────────────────────────────────────────────────────────────────────┐
│                    DAILY COST CALCULATOR                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Light Usage (1-2 hours/day)                                        │
│  ───────────────────────────                                        │
│  • 5 small tasks × 1,000 tokens = 5,000 tokens                     │
│  • 2 medium tasks × 10,000 tokens = 20,000 tokens                  │
│  • Total: ~25,000 tokens/day                                        │
│  • Sonnet: ~$0.10/day → $3/month                                   │
│                                                                     │
│  Moderate Usage (4-6 hours/day)                                     │
│  ─────────────────────────────                                      │
│  • 10 small tasks × 1,000 tokens = 10,000 tokens                   │
│  • 5 medium tasks × 10,000 tokens = 50,000 tokens                  │
│  • 2 large tasks × 30,000 tokens = 60,000 tokens                   │
│  • Total: ~120,000 tokens/day                                       │
│  • Sonnet: ~$0.50/day → $15/month                                  │
│                                                                     │
│  Heavy Usage (8+ hours/day)                                         │
│  ─────────────────────────                                          │
│  • 20 small tasks × 1,000 tokens = 20,000 tokens                   │
│  • 10 medium tasks × 10,000 tokens = 100,000 tokens                │
│  • 5 large tasks × 30,000 tokens = 150,000 tokens                  │
│  • Total: ~270,000 tokens/day                                       │
│  • Sonnet: ~$1.10/day → $35/month                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Monthly Budget Planning

| Usage Level | Tokens/Month | Sonnet Cost | Opus Cost |
|-------------|--------------|-------------|-----------|
| Light | 500K | $3-5 | $15-25 |
| Moderate | 2.5M | $15-20 | $75-100 |
| Heavy | 6M | $35-50 | $175-250 |
| Team (5 devs) | 25M | $100-200 | $500-1000 |

---

## Cost Optimization Strategies

### Strategy 1: Model Selection

```
┌─────────────────────────────────────────────────────────────────────┐
│                    MODEL SELECTION GUIDE                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  USE CHEAPER MODELS FOR:                                            │
│  • Code formatting and linting fixes                                │
│  • Simple code completion                                           │
│  • Documentation generation                                         │
│  • Basic refactoring                                                │
│  • Routine CRUD operations                                          │
│  → Use: Haiku, GPT-3.5, Local models                               │
│                                                                     │
│  USE PREMIUM MODELS FOR:                                            │
│  • Complex debugging                                                │
│  • Architecture decisions                                           │
│  • Multi-file refactoring                                           │
│  • Security analysis                                                │
│  • Novel problem-solving                                            │
│  → Use: Sonnet, Opus, GPT-4                                        │
│                                                                     │
│  POTENTIAL SAVINGS: 50-80% by smart model selection                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Strategy 2: Context Management

| Technique | Token Savings | How |
|-----------|--------------|-----|
| Use @file references | 30-50% | Agent reads files lazily |
| /compact regularly | 20-40% | Compress conversation history |
| Clear between tasks | 50-70% | Start fresh for new topics |
| Hierarchical AGENTS.md | 10-20% | Load context only when needed |

### Strategy 3: Prompt Efficiency

```
INEFFICIENT (High tokens):
─────────────────────────
"I have a file called user_service.py that handles user operations.
It contains functions for creating users, updating users, deleting
users, and finding users. There's a bug in the create_user function
where it doesn't validate the email format. The function takes an
email parameter and saves it to the database. Can you fix the bug
by adding email validation? Also the file uses Python 3.11 and
SQLAlchemy for database operations."

EFFICIENT (Low tokens):
─────────────────────────
"Add email validation to create_user() in @user_service.py"

SAVINGS: ~80% fewer input tokens
```

### Strategy 4: Hybrid Local + Cloud

```
RECOMMENDED SPLIT:
─────────────────

┌─────────────────────────────────────────┐
│                                         │
│   70% Local (Free)                      │
│   ─────────────────                     │
│   • Code completion                     │
│   • Simple edits                        │
│   • Documentation                       │
│   • Learning/experimentation            │
│                                         │
│   30% Cloud (Paid)                      │
│   ─────────────────                     │
│   • Complex refactoring                 │
│   • Debugging difficult issues          │
│   • Code review                         │
│   • Architecture decisions              │
│                                         │
│   RESULT: 70% cost reduction            │
│                                         │
└─────────────────────────────────────────┘
```

---

## CI/CD Cost Management

### Cost by CI Task

| Task | Approx. Tokens | Cost/Run (Sonnet) | Monthly (100 PRs) |
|------|---------------|-------------------|-------------------|
| Basic code review | 15,000 | $0.09 | $9 |
| Detailed review | 30,000 | $0.18 | $18 |
| Test generation | 20,000 | $0.12 | $12 |
| Doc generation | 10,000 | $0.06 | $6 |
| All combined | 75,000 | $0.45 | $45 |

### CI Cost Optimization

```yaml
# .github/workflows/smart-review.yml

# 1. Skip on trivial changes
on:
  pull_request:
    paths:
      - '**.py'
      - '**.ts'
      - '**.js'
      # Skip: docs, configs, tests (optional)
    paths-ignore:
      - '**.md'
      - '**.json'
      - 'tests/**'

# 2. Skip via commit message
jobs:
  review:
    if: ${{ !contains(github.event.head_commit.message, '[skip-ai]') }}

# 3. Use cheaper model for simple checks
env:
  MODEL: "claude-haiku"  # Not sonnet for basic checks

# 4. Limit scope
steps:
  - run: |
      # Only review changed files, not whole codebase
      CHANGED_FILES=$(git diff --name-only HEAD~1)
      opencode --prompt "Review only: $CHANGED_FILES"
```

### Monthly CI Budget Template

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CI/CD BUDGET TEMPLATE                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Team Size: 5 developers                                            │
│  PRs per Month: 100                                                 │
│  Average PR Size: Medium                                            │
│                                                                     │
│  TASK                    │ RUNS │ COST/RUN │ MONTHLY                │
│  ────────────────────────┼──────┼──────────┼────────────            │
│  Code Review             │ 100  │ $0.15    │ $15.00                 │
│  Test Suggestions        │  50  │ $0.10    │ $5.00                  │
│  Doc Updates             │  25  │ $0.05    │ $1.25                  │
│  Release Notes           │   4  │ $0.20    │ $0.80                  │
│  ────────────────────────┼──────┼──────────┼────────────            │
│  TOTAL                   │      │          │ $22.05                 │
│                                                                     │
│  With 20% buffer: $27/month                                         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Monitoring and Alerts

### Track Your Usage

```bash
# In session
/cost    # Show current session cost

# Check provider dashboards
# Anthropic: console.anthropic.com/usage
# OpenAI: platform.openai.com/usage
```

### Set Up Alerts

**Provider Dashboard:**
- Set monthly spending limit
- Enable usage alerts (50%, 75%, 90%)
- Configure hard caps if available

**Custom Tracking:**
```python
# hooks/cost_tracker.py
import json
from datetime import datetime

DAILY_LIMIT = 2.00  # $2 per day

def track_cost(tokens_in: int, tokens_out: int, model: str):
    # Calculate cost based on model
    costs = {
        "claude-sonnet": (3.00, 15.00),  # per 1M tokens
        "claude-haiku": (0.25, 1.25),
    }
    
    rate_in, rate_out = costs.get(model, (3.00, 15.00))
    cost = (tokens_in * rate_in / 1_000_000) + (tokens_out * rate_out / 1_000_000)
    
    # Load today's total
    today = datetime.now().strftime("%Y-%m-%d")
    try:
        with open("cost_log.json") as f:
            log = json.load(f)
    except FileNotFoundError:
        log = {}
    
    daily_total = log.get(today, 0) + cost
    log[today] = daily_total
    
    # Save
    with open("cost_log.json", "w") as f:
        json.dump(log, f)
    
    # Alert if approaching limit
    if daily_total > DAILY_LIMIT * 0.8:
        print(f"⚠️  Daily cost: ${daily_total:.2f} / ${DAILY_LIMIT:.2f}")
    
    return cost
```

---

## ROI Calculation

### Time Saved Analysis

```
┌─────────────────────────────────────────────────────────────────────┐
│                    ROI CALCULATION                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  TASK: Writing unit tests for a module                              │
│                                                                     │
│  WITHOUT AI:                                                        │
│  • Time: 2 hours                                                    │
│  • Developer cost: $75/hour × 2 = $150                             │
│                                                                     │
│  WITH AI:                                                           │
│  • Time: 30 minutes                                                 │
│  • Developer cost: $75/hour × 0.5 = $37.50                         │
│  • AI cost: ~$0.15 (15K tokens)                                    │
│  • Total: $37.65                                                    │
│                                                                     │
│  SAVINGS: $112.35 per task (75%)                                   │
│                                                                     │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  MONTHLY PROJECTION (20 similar tasks):                             │
│  • Time saved: 30 hours                                             │
│  • Cost saved: $2,247                                               │
│  • AI costs: ~$3                                                    │
│  • NET SAVINGS: $2,244                                              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Break-Even Analysis

```
If AI costs $50/month:
  - Developer hourly rate: $75
  - Hours saved to break even: 0.67 hours (40 minutes)
  
If you save more than 40 minutes per month, AI pays for itself.

Typical monthly time savings for moderate users: 10-20 hours
ROI: 1,500% - 3,000%
```

---

## Quick Cost Reference

```
┌─────────────────────────────────────────────────────────────────────┐
│                    QUICK COST REFERENCE                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ROUGH ESTIMATES (Claude Sonnet)                                    │
│                                                                     │
│  Simple prompt           ~$0.005  (500 tokens)                     │
│  Read + edit file        ~$0.01   (2,000 tokens)                   │
│  Debug session           ~$0.10   (15,000 tokens)                  │
│  Large refactoring       ~$0.20   (30,000 tokens)                  │
│  Full day coding         ~$0.50-2.00                               │
│                                                                     │
│  MONTHLY BUDGETS                                                    │
│                                                                     │
│  Casual use              $5-10                                      │
│  Daily use               $20-50                                     │
│  Heavy use               $50-100                                    │
│  Team (5 devs)           $100-300                                   │
│                                                                     │
│  FREE OPTIONS                                                       │
│                                                                     │
│  Local models (Ollama)   $0 (electricity only)                     │
│  Free tiers              Limited but available                      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```
