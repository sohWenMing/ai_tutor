# Module 15: Providers and Models

> *"The right model for the right task at the right cost—that's the art of modern AI engineering."*

**Duration:** 3-4 hours  
**Type:** Configuration  
**Prerequisites:** [Module 02: Getting Started](../02-getting-started/README.md)

---

## Overview

One of the key advantages of modern AI coding tools is flexibility in choosing which LLM provider and model powers your assistant. Different providers offer different strengths: Anthropic's Claude excels at coding and reasoning, OpenAI's GPT models offer broad capabilities, and local models via Ollama provide privacy and cost benefits.

This module teaches you how to configure and work with multiple LLM providers, choose the right model for different tasks, and optimize your setup for cost, speed, and capability.

Understanding providers and models helps you make informed decisions about when to use powerful (expensive) models versus efficient (cheaper) ones, and how to maintain flexibility as the AI landscape evolves.

**What you will learn:**
- Understanding different LLM providers and their strengths
- Configuring multiple providers in your AI coding tool
- Model selection strategies for different tasks
- Working with local models for privacy and cost savings
- Switching models effectively during sessions

---

## Table of Contents

- [Part 1: Understanding LLM Providers](#part-1-understanding-llm-providers)
- [Part 2: Provider Configuration](#part-2-provider-configuration)
- [Part 3: Model Selection Strategy](#part-3-model-selection-strategy)
- [Part 4: Local Models with Ollama](#part-4-local-models-with-ollama)
- [Part 5: Managed Services](#part-5-managed-services)
- [Part 6: Cost Optimization](#part-6-cost-optimization)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Understanding LLM Providers

### Provider Landscape

```
┌─────────────────────────────────────────────────────────────────┐
│                   LLM PROVIDER LANDSCAPE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CLOUD PROVIDERS (API-based)                                    │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  Anthropic          OpenAI           Google               │  │
│  │  ─────────          ──────           ──────               │  │
│  │  • Claude 4         • GPT-4o         • Gemini 2.0         │  │
│  │  • Claude Sonnet    • GPT-4          • Gemini Pro         │  │
│  │  • Claude Haiku     • GPT-3.5        • Gemini Flash       │  │
│  │                                                           │  │
│  │  Best for:          Best for:        Best for:            │  │
│  │  Code, reasoning    Broad tasks      Long context         │  │
│  │                                                           │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ENTERPRISE CLOUD                                               │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  AWS Bedrock        Azure OpenAI     Google Vertex AI     │  │
│  │  ───────────        ────────────     ─────────────────    │  │
│  │  Multiple models    OpenAI models    Google models        │  │
│  │  Enterprise SLA     Enterprise SLA   Enterprise SLA       │  │
│  │                                                           │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│  LOCAL MODELS                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  Ollama             LM Studio        vLLM                 │  │
│  │  ──────             ─────────        ────                 │  │
│  │  Easy setup         GUI-based        High performance     │  │
│  │  Many models        Local only       Server mode          │  │
│  │                                                           │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Provider Comparison

| Provider | Models | Strengths | Considerations |
|----------|--------|-----------|----------------|
| **Anthropic** | Claude 4, Sonnet, Haiku | Best coding, reasoning, safety | Limited to Claude models |
| **OpenAI** | GPT-4o, GPT-4, GPT-3.5 | Broad capabilities, ecosystem | Higher costs for GPT-4 |
| **Google** | Gemini 2.0, Pro, Flash | Long context, multimodal | Newer to coding tasks |
| **AWS Bedrock** | Multiple | Enterprise compliance, VPC | Setup complexity |
| **Azure OpenAI** | OpenAI models | Enterprise, Azure integration | Requires Azure account |
| **Ollama** | Open source | Privacy, free, offline | Hardware requirements |

### Model Tiers

Most providers offer models in different tiers:

```
┌─────────────────────────────────────────────────────────────────┐
│                    MODEL TIERS                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  FLAGSHIP (Most Capable)                                        │
│  ├── Anthropic: Claude 4 (Opus)                                 │
│  ├── OpenAI: GPT-4o, o3                                         │
│  ├── Google: Gemini 2.0 Pro                                     │
│  │                                                               │
│  │   Use for: Complex reasoning, architecture, difficult bugs   │
│  │   Cost: $$$$                                                 │
│  │                                                               │
│  BALANCED (Best Value)                                          │
│  ├── Anthropic: Claude Sonnet                                   │
│  ├── OpenAI: GPT-4o-mini                                        │
│  ├── Google: Gemini Flash                                       │
│  │                                                               │
│  │   Use for: Day-to-day coding, reviews, most tasks            │
│  │   Cost: $$                                                   │
│  │                                                               │
│  FAST (Speed/Cost Optimized)                                    │
│  ├── Anthropic: Claude Haiku                                    │
│  ├── OpenAI: GPT-3.5-turbo                                      │
│  ├── Google: Gemini Flash-8B                                    │
│  │                                                               │
│  │   Use for: Simple tasks, quick questions, high volume        │
│  │   Cost: $                                                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part 2: Provider Configuration

### Anthropic (Claude)

**Getting API Key:**
1. Go to https://console.anthropic.com/
2. Sign up or log in
3. Go to API Keys section
4. Create new key
5. Copy and store securely

**Configuration:**

```bash
# Environment variable
export ANTHROPIC_API_KEY="sk-ant-api03-xxxxx"
```

```json
// opencode.json
{
  "provider": "anthropic",
  "model": "claude-sonnet-4-20250514",
  "anthropic": {
    "apiKey": "${ANTHROPIC_API_KEY}"
  }
}
```

**Available Models:**

| Model | ID | Best For |
|-------|-----|----------|
| Claude 4 (Opus) | `claude-4-opus-20260101` | Most complex tasks |
| Claude Sonnet | `claude-sonnet-4-20250514` | Balanced performance |
| Claude Haiku | `claude-3-haiku-20240307` | Speed, simple tasks |

### OpenAI

**Getting API Key:**
1. Go to https://platform.openai.com/
2. Sign up or log in
3. Go to API Keys
4. Create new secret key
5. Copy and store securely

**Configuration:**

```bash
# Environment variable
export OPENAI_API_KEY="sk-xxxxx"
```

```json
// opencode.json
{
  "provider": "openai",
  "model": "gpt-4o",
  "openai": {
    "apiKey": "${OPENAI_API_KEY}",
    "organization": "org-xxxxx"  // Optional
  }
}
```

**Available Models:**

| Model | ID | Best For |
|-------|-----|----------|
| GPT-4o | `gpt-4o` | Latest, balanced |
| GPT-4o Mini | `gpt-4o-mini` | Cost-effective |
| GPT-4 Turbo | `gpt-4-turbo` | Previous flagship |
| GPT-3.5 Turbo | `gpt-3.5-turbo` | Fast, cheap |

### AWS Bedrock

**Prerequisites:**
- AWS account
- IAM user with Bedrock access
- Model access enabled in Bedrock console

**Configuration:**

```bash
# AWS credentials
export AWS_ACCESS_KEY_ID="AKIA..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_REGION="us-east-1"
```

```json
// opencode.json
{
  "provider": "bedrock",
  "model": "anthropic.claude-3-sonnet-20240229-v1:0",
  "bedrock": {
    "region": "us-east-1"
  }
}
```

### Google Vertex AI

**Prerequisites:**
- Google Cloud account
- Vertex AI API enabled
- Service account with Vertex AI access

**Configuration:**

```bash
# Service account credentials
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account.json"
export GOOGLE_CLOUD_PROJECT="my-project-id"
```

```json
// opencode.json
{
  "provider": "vertex",
  "model": "gemini-2.0-pro",
  "vertex": {
    "project": "my-project-id",
    "location": "us-central1"
  }
}
```

### Multiple Provider Configuration

Configure multiple providers for flexibility:

```json
// opencode.json
{
  "defaultProvider": "anthropic",
  "defaultModel": "claude-sonnet-4-20250514",
  
  "providers": {
    "anthropic": {
      "apiKey": "${ANTHROPIC_API_KEY}",
      "models": {
        "default": "claude-sonnet-4-20250514",
        "fast": "claude-3-haiku-20240307",
        "powerful": "claude-4-opus-20260101"
      }
    },
    "openai": {
      "apiKey": "${OPENAI_API_KEY}",
      "models": {
        "default": "gpt-4o",
        "fast": "gpt-3.5-turbo"
      }
    },
    "ollama": {
      "baseUrl": "http://localhost:11434",
      "models": {
        "default": "codellama:13b",
        "fast": "codellama:7b"
      }
    }
  }
}
```

---

## Part 3: Model Selection Strategy

### Matching Models to Tasks

```
┌─────────────────────────────────────────────────────────────────┐
│              MODEL SELECTION DECISION TREE                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  START: What kind of task?                                      │
│      │                                                           │
│      ├──▶ Complex architecture decision?                        │
│      │    └──▶ Use FLAGSHIP (Claude 4, GPT-4o)                 │
│      │                                                           │
│      ├──▶ Security review or audit?                             │
│      │    └──▶ Use FLAGSHIP (needs deep reasoning)             │
│      │                                                           │
│      ├──▶ Day-to-day coding?                                    │
│      │    └──▶ Use BALANCED (Sonnet, GPT-4o-mini)              │
│      │                                                           │
│      ├──▶ Code review?                                          │
│      │    └──▶ Use BALANCED                                    │
│      │                                                           │
│      ├──▶ Quick question or lookup?                             │
│      │    └──▶ Use FAST (Haiku, GPT-3.5)                       │
│      │                                                           │
│      ├──▶ High-volume automation (CI/CD)?                       │
│      │    └──▶ Use FAST (cost optimization)                    │
│      │                                                           │
│      └──▶ Privacy-sensitive code?                               │
│           └──▶ Use LOCAL (Ollama)                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Task-Model Recommendations

| Task | Recommended Tier | Example Models |
|------|-----------------|----------------|
| Architecture design | Flagship | Claude 4, GPT-4o |
| Complex debugging | Flagship | Claude 4, GPT-4o |
| Security analysis | Flagship | Claude 4, GPT-4o |
| Code refactoring | Balanced | Sonnet, GPT-4o-mini |
| Writing new features | Balanced | Sonnet, GPT-4o-mini |
| Code review | Balanced | Sonnet, GPT-4o-mini |
| Documentation | Balanced | Sonnet, GPT-4o-mini |
| Test generation | Balanced | Sonnet, GPT-4o-mini |
| Quick fixes | Fast | Haiku, GPT-3.5 |
| Formatting | Fast | Haiku, GPT-3.5 |
| Simple questions | Fast | Haiku, GPT-3.5 |
| CI/CD automation | Fast | Haiku, GPT-3.5 |

### Switching Models Mid-Session

**Interactive Mode:**
```
> /model claude-3-haiku-20240307
Switched to claude-3-haiku-20240307

> Quick question about syntax...
```

**OpenCode:**
```
> /model sonnet
Switched to claude-sonnet-4-20250514

> /model haiku
Switched to claude-3-haiku-20240307
```

**Claude Code:**
```
> /model
Available models:
1. claude-4-opus (current)
2. claude-sonnet-4-20250514
3. claude-3-haiku-20240307

Select: 2
Switched to claude-sonnet-4-20250514
```

### Automatic Model Selection

Configure automatic selection based on task:

```json
// opencode.json
{
  "modelSelection": {
    "default": "claude-sonnet-4-20250514",
    "rules": [
      {
        "pattern": "security|vulnerability|audit",
        "model": "claude-4-opus-20260101"
      },
      {
        "pattern": "format|lint|quick",
        "model": "claude-3-haiku-20240307"
      },
      {
        "context_tokens_above": 50000,
        "model": "claude-4-opus-20260101"
      }
    ]
  }
}
```

---

## Part 4: Local Models with Ollama

### Why Local Models?

```
┌─────────────────────────────────────────────────────────────────┐
│              LOCAL MODELS: PROS AND CONS                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ADVANTAGES:                                                    │
│  ✓ Complete privacy - code never leaves your machine            │
│  ✓ No API costs after hardware investment                       │
│  ✓ Works offline                                                │
│  ✓ No rate limits                                               │
│  ✓ Faster response (no network latency)                         │
│                                                                  │
│  CONSIDERATIONS:                                                │
│  ✗ Requires capable hardware (GPU recommended)                  │
│  ✗ Generally less capable than cloud models                     │
│  ✗ Need to manage model updates                                 │
│  ✗ Initial setup complexity                                     │
│                                                                  │
│  BEST FOR:                                                      │
│  • Proprietary/sensitive codebases                              │
│  • Offline development                                          │
│  • High-volume, simple tasks                                    │
│  • Learning and experimentation                                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Installing Ollama

**macOS:**
```bash
brew install ollama
# or
curl -fsSL https://ollama.ai/install.sh | sh
```

**Linux:**
```bash
curl -fsSL https://ollama.ai/install.sh | sh
```

**Windows:**
Download from https://ollama.ai/download

### Setting Up Ollama

```bash
# Start Ollama service
ollama serve

# Pull a coding model
ollama pull codellama:13b

# Or a general model
ollama pull llama3:8b

# List available models
ollama list
```

### Recommended Models for Coding

| Model | Size | VRAM | Best For |
|-------|------|------|----------|
| `codellama:7b` | 4GB | 8GB | Simple tasks, quick |
| `codellama:13b` | 8GB | 16GB | Good balance |
| `codellama:34b` | 20GB | 40GB | Complex tasks |
| `deepseek-coder:6.7b` | 4GB | 8GB | Code completion |
| `deepseek-coder:33b` | 20GB | 40GB | Best quality |
| `qwen2.5-coder:7b` | 4GB | 8GB | Chinese + English |

### Configuring OpenCode for Ollama

```json
// opencode.json
{
  "provider": "ollama",
  "model": "codellama:13b",
  "ollama": {
    "baseUrl": "http://localhost:11434"
  }
}
```

### Using Ollama with OpenCode

```bash
# Start Ollama
ollama serve

# In another terminal, start OpenCode
opencode

# Switch to Ollama model
> /connect ollama
Connected to Ollama at localhost:11434

> /model codellama:13b
Using codellama:13b
```

### Performance Tuning

```json
// opencode.json
{
  "ollama": {
    "baseUrl": "http://localhost:11434",
    "options": {
      "num_ctx": 8192,       // Context window
      "num_gpu": 1,          // GPU layers
      "num_thread": 8,       // CPU threads
      "temperature": 0.7
    }
  }
}
```

---

## Part 5: Managed Services

### OpenCode Zen

OpenCode Zen is a managed service that simplifies provider management:

```
┌─────────────────────────────────────────────────────────────────┐
│                   OPENCODE ZEN                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Benefits:                                                      │
│  • Single API key for multiple providers                        │
│  • Automatic provider failover                                  │
│  • Usage-based billing                                          │
│  • No individual provider accounts needed                       │
│  • Enterprise features (SSO, audit logs)                        │
│                                                                  │
│  Setup:                                                         │
│  1. Sign up at https://opencode.ai/zen                          │
│  2. Get your Zen API key                                        │
│  3. Configure: /connect zen                                     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Configuration:**

```json
// opencode.json
{
  "provider": "zen",
  "zen": {
    "apiKey": "${OPENCODE_ZEN_KEY}"
  }
}
```

**Command:**
```
> /connect zen
Enter your Zen API key: ********
Connected to OpenCode Zen

> /model
Available through Zen:
- claude-sonnet-4-20250514 (Anthropic)
- gpt-4o (OpenAI)
- gemini-2.0-pro (Google)
```

### Enterprise Deployments

For enterprise environments, consider:

```
┌─────────────────────────────────────────────────────────────────┐
│             ENTERPRISE DEPLOYMENT OPTIONS                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  AWS BEDROCK                                                    │
│  ├── Deploy in your VPC                                         │
│  ├── Use existing AWS IAM                                       │
│  ├── Compliance: SOC2, HIPAA, FedRAMP                          │
│  └── Models: Claude, Llama, Titan, etc.                        │
│                                                                  │
│  AZURE OPENAI                                                   │
│  ├── Deploy in Azure                                            │
│  ├── Use Azure AD authentication                                │
│  ├── Compliance: Many certifications                            │
│  └── Models: GPT-4, GPT-3.5                                    │
│                                                                  │
│  GOOGLE VERTEX AI                                               │
│  ├── Deploy in GCP                                              │
│  ├── Use Google IAM                                             │
│  ├── Compliance: Various certifications                         │
│  └── Models: Gemini, PaLM                                      │
│                                                                  │
│  SELF-HOSTED                                                    │
│  ├── Complete data control                                      │
│  ├── Air-gapped environments                                    │
│  ├── Hardware investment required                               │
│  └── Models: Open source (Llama, etc.)                         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part 6: Cost Optimization

### Understanding Pricing

```
┌─────────────────────────────────────────────────────────────────┐
│                   TYPICAL PRICING (2026)                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Model                    Input          Output                  │
│  ────────────────────────────────────────────────────────────   │
│  Claude 4 (Opus)         $15/1M         $75/1M                  │
│  Claude Sonnet           $3/1M          $15/1M                  │
│  Claude Haiku            $0.25/1M       $1.25/1M                │
│                                                                  │
│  GPT-4o                  $2.50/1M       $10/1M                  │
│  GPT-4o-mini             $0.15/1M       $0.60/1M                │
│  GPT-3.5-turbo           $0.50/1M       $1.50/1M                │
│                                                                  │
│  Ollama                  FREE           FREE (your hardware)    │
│                                                                  │
│  Note: Prices change frequently. Check provider sites.          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Cost Optimization Strategies

**1. Model Tiering**
```json
{
  "costOptimization": {
    "defaultModel": "claude-3-haiku-20240307",
    "upgradeFor": ["security", "architecture", "complex"],
    "upgradeModel": "claude-sonnet-4-20250514"
  }
}
```

**2. Context Management**
```bash
# Compact context to reduce tokens
> /compact

# Clear and restart for new tasks
> /clear
```

**3. Prompt Caching**
```json
{
  "caching": {
    "enabled": true,
    "provider": "anthropic"  // Has prompt caching
  }
}
```

**4. Monitoring Usage**
```
> /cost
Session usage:
- Input tokens: 12,345
- Output tokens: 5,678
- Estimated cost: $0.15

> /cost --daily
Today's usage:
- Total tokens: 234,567
- Estimated cost: $2.35
```

### Budget Alerts

```json
// opencode.json
{
  "budget": {
    "daily": 10.00,
    "monthly": 200.00,
    "alertThreshold": 0.8,
    "action": "warn"  // or "pause"
  }
}
```

### Cost Tracking

```bash
# Export usage data
opencode --export-usage --format csv --output usage.csv

# View usage summary
opencode --usage-summary --period month
```

---

## Exercises

### Exercise 15.1: Multi-Provider Setup

Configure your AI coding tool with multiple providers.

**Requirements:**
1. Set up Anthropic API key
2. Set up OpenAI API key (or another provider)
3. Configure both in your config file
4. Test switching between providers
5. Compare responses for the same prompt

### Exercise 15.2: Model Comparison

Compare different models on the same tasks.

**Requirements:**
1. Choose 3 different models (flagship, balanced, fast)
2. Create a set of 5 test prompts (varying complexity)
3. Run each prompt with each model
4. Document: response quality, speed, and estimated cost
5. Create a recommendation guide

### Exercise 15.3: Local Model Setup

Set up and use a local model with Ollama.

**Requirements:**
1. Install Ollama
2. Pull codellama:13b (or appropriate for your hardware)
3. Configure OpenCode to use Ollama
4. Test on various coding tasks
5. Compare with cloud models

### Exercise 15.4: Cost Analysis

Analyze and optimize your AI usage costs.

**Requirements:**
1. Track your usage for a week
2. Identify which tasks consume most tokens
3. Create a model selection strategy
4. Implement the strategy
5. Measure cost reduction

### Exercise 15.5: Provider Failover

Set up automatic provider failover.

**Requirements:**
1. Configure primary and backup providers
2. Test failover when primary is unavailable
3. Set up appropriate timeouts
4. Log failover events
5. Document the configuration

### Exercise 15.6: Enterprise Configuration

Design an enterprise-ready provider configuration.

**Requirements:**
1. Use enterprise provider (Bedrock, Azure, or Vertex)
2. Configure proper authentication
3. Set up usage monitoring
4. Create budget alerts
5. Document compliance considerations

---

## Knowledge Check

Answer these questions to confirm your understanding:

1. What are the main differences between Anthropic, OpenAI, and Google as LLM providers?

2. When would you choose a flagship model over a balanced or fast model?

3. How do you configure multiple providers in OpenCode?

4. What are the advantages and disadvantages of using local models with Ollama?

5. How would you switch models mid-session in an interactive session?

6. What factors affect the cost of using LLM APIs?

7. What is OpenCode Zen and what problems does it solve?

8. How would you set up automatic model selection based on task type?

9. What are the main enterprise deployment options for AI coding tools?

10. How do you monitor and control costs when using AI coding tools?

---

## Platform Comparison

| Concept | Claude Code | OpenCode | Notes |
|---------|-------------|----------|-------|
| Default provider | Anthropic only | Configurable | OpenCode more flexible |
| Multi-provider | Limited | Full support | Key differentiator |
| Provider config | Settings | opencode.json | Different locations |
| Model switching | /model command | /model command | Similar |
| Local models | Limited | Ollama integration | OpenCode advantage |
| Managed service | N/A | OpenCode Zen | OpenCode offering |
| Enterprise | Bedrock, Vertex | Multiple options | Both support enterprise |

---

## Quick Reference

### Provider Configuration

```json
{
  "provider": "anthropic",
  "anthropic": { "apiKey": "${ANTHROPIC_API_KEY}" }
}
```

### Common Environment Variables

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."
export AWS_ACCESS_KEY_ID="AKIA..."
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/key.json"
```

### Model Selection Commands

```
/model                    # List available models
/model <model-id>         # Switch to specific model
/model sonnet             # Use model alias
/connect <provider>       # Switch provider
```

### Recommended Models by Task

| Task Type | Recommended |
|-----------|-------------|
| Complex | claude-4-opus, gpt-4o |
| Standard | claude-sonnet, gpt-4o-mini |
| Simple | claude-haiku, gpt-3.5 |
| Private | codellama (Ollama) |

### Cost Management

```
/cost                     # View session cost
/cost --daily            # View daily cost
/compact                  # Reduce context (save tokens)
/clear                    # Clear context (start fresh)
```

---

## Summary

In this module, you learned:

- **Provider landscape**: Different LLM providers and their strengths
- **Configuration**: How to set up and configure multiple providers
- **Model selection**: Strategies for choosing the right model for each task
- **Local models**: Using Ollama for privacy and cost savings
- **Managed services**: Options like OpenCode Zen and enterprise deployments
- **Cost optimization**: Strategies to manage and reduce AI costs

Understanding providers and models gives you the flexibility to optimize for cost, capability, and compliance across different situations.

---

## Next Steps

Now that you can work with different providers and models, you're ready to learn how to troubleshoot problems when things go wrong.

Continue to [Module 16: Troubleshooting](../16-troubleshooting/README.md).

---

## Further Reading

- Anthropic Console: https://console.anthropic.com/
- OpenAI Platform: https://platform.openai.com/
- AWS Bedrock: https://aws.amazon.com/bedrock/
- Azure OpenAI: https://azure.microsoft.com/en-us/products/ai-services/openai-service
- Google Vertex AI: https://cloud.google.com/vertex-ai
- Ollama: https://ollama.ai/
- OpenCode Providers: https://opencode.ai/docs/providers/
