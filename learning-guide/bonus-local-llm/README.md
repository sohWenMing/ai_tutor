# Bonus: Local LLM Independence

> *"Privacy is not about having something to hide. It's about having something to protect."*

**Duration:** 4-5 hours  
**Type:** Optional/Infrastructure  
**Prerequisites:** Module 15: Providers and Models, basic terminal skills

---

## Overview

While cloud-based AI providers offer powerful models and convenience, running local LLMs provides unique advantages: complete data privacy, zero API costs, offline capability, and freedom from rate limits. This bonus module covers setting up local models with Ollama and integrating them with OpenCode for fully local agentic coding.

Local models have made remarkable progress. Modern quantized models can run on consumer hardware while providing useful coding assistance. This module helps you understand when local models are appropriate and how to get the best results from them.

**What you will learn:**
- Why and when to use local models
- Install and configure Ollama
- Select appropriate models for coding tasks
- Optimize performance on your hardware
- Understand trade-offs between local and cloud models

---

## Table of Contents

- [Part 1: Why Local Models](#part-1-why-local-models)
- [Part 2: Setting Up Ollama](#part-2-setting-up-ollama)
- [Part 3: Model Selection](#part-3-model-selection)
- [Part 4: OpenCode Integration](#part-4-opencode-integration)
- [Part 5: Performance Optimization](#part-5-performance-optimization)
- [Part 6: Trade-offs and Decision Making](#part-6-trade-offs-and-decision-making)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Why Local Models

### Privacy and Data Sovereignty

```
Cloud Model Data Flow:
                                                    
    Your Code ──────▶ Internet ──────▶ Cloud Provider
        │                                    │
        │                                    ▼
        │                              Model Processing
        │                                    │
        │                                    ▼
        ◀──────────────────────────── Response

Local Model Data Flow:

    Your Code ──────▶ Local Model ──────▶ Response
        │                  │
        └────────────────┘
        Never leaves your machine
```

**Privacy benefits:**
- Source code never leaves your machine
- No cloud provider logging or retention
- Compliant with strict data policies
- Safe for proprietary/sensitive code

### Cost Elimination

| Scenario | Cloud Cost | Local Cost |
|----------|-----------|------------|
| 1M tokens/month | $3-15+ | $0 |
| Heavy daily use | $50-200+/month | Electricity only |
| Enterprise (team of 10) | $500-2000+/month | One-time hardware |

### Offline Capability

Local models work:
- Without internet connection
- On airplanes or remote locations
- During cloud provider outages
- In air-gapped environments

### No Rate Limits

```
Cloud:  ████░░░░░░ Rate limited at 60 requests/minute
Local:  ██████████ Unlimited (hardware-bound only)
```

### When Local Models Shine

✅ **Good use cases:**
- Code completion and simple edits
- Code explanation and documentation
- Simple refactoring tasks
- Learning and experimentation
- Privacy-sensitive projects
- Cost-conscious development

❌ **Better with cloud:**
- Complex multi-file refactoring
- Large codebase understanding
- Cutting-edge reasoning tasks
- When speed is critical

---

## Part 2: Setting Up Ollama

### What is Ollama?

Ollama is an open-source tool that makes running local LLMs simple. It:
- Handles model downloading and management
- Provides an OpenAI-compatible API
- Optimizes inference for your hardware
- Supports GPU acceleration (NVIDIA, AMD, Apple Silicon)

### Installation

**macOS:**
```bash
# Using Homebrew
brew install ollama

# Or download from https://ollama.ai/download
```

**Linux:**
```bash
# One-line install
curl -fsSL https://ollama.com/install.sh | sh

# Or manual installation
# Download from https://ollama.ai/download
```

**Windows:**
```powershell
# Download installer from https://ollama.ai/download
# Or use winget
winget install Ollama.Ollama

# Or use Chocolatey
choco install ollama
```

### Starting Ollama

```bash
# Start the Ollama server (runs in background)
ollama serve

# On macOS/Windows, the desktop app starts automatically
# On Linux, you may need to start as a service:
sudo systemctl start ollama
```

### Downloading Your First Model

```bash
# Pull a coding-optimized model
ollama pull codellama:7b

# Pull a general-purpose model
ollama pull llama3.2:latest

# Pull a larger, more capable model (if you have the RAM)
ollama pull codellama:34b

# List downloaded models
ollama list
```

### Verifying Installation

```bash
# Test with a simple prompt
ollama run codellama:7b "Write a Python function to calculate factorial"

# Check the API is running
curl http://localhost:11434/api/tags
```

### Understanding Model Sizes

```
Model Size Guide:
                                                    
┌─────────────────────────────────────────────────────────────┐
│ Model Size │ RAM Needed │ GPU VRAM │ Quality │ Speed       │
├─────────────────────────────────────────────────────────────┤
│ 3B         │ 4GB        │ 2GB      │ Basic   │ Very Fast   │
│ 7B         │ 8GB        │ 4GB      │ Good    │ Fast        │
│ 13B        │ 16GB       │ 8GB      │ Better  │ Moderate    │
│ 34B        │ 32GB       │ 16GB     │ Great   │ Slower      │
│ 70B        │ 64GB       │ 32GB+    │ Best    │ Slow        │
└─────────────────────────────────────────────────────────────┘

Rule of thumb: Model parameter count × 0.5-1GB RAM (quantized)
```

---

## Part 3: Model Selection

### Coding-Focused Models

| Model | Size | Strengths | Best For |
|-------|------|-----------|----------|
| **CodeLlama** | 7B/13B/34B | Code generation, completion | General coding |
| **DeepSeek Coder** | 6.7B/33B | Code understanding, generation | Full-stack development |
| **StarCoder2** | 3B/7B/15B | Code completion, infilling | IDE integration |
| **Qwen2.5-Coder** | 7B/32B | Multi-language coding | Polyglot projects |
| **CodeGemma** | 2B/7B | Fast code completion | Real-time suggestions |

### General-Purpose Models (Good for Coding)

| Model | Size | Strengths | Best For |
|-------|------|-----------|----------|
| **Llama 3.2** | 3B/11B | Balanced capabilities | General tasks |
| **Mistral** | 7B | Fast, efficient | Quick queries |
| **Phi-3** | 3.8B | Reasoning, compact | Limited hardware |
| **Qwen2.5** | 7B/14B/32B | Multi-task | Varied workloads |

### Downloading Recommended Models

```bash
# Best balance of quality and speed (recommended starting point)
ollama pull qwen2.5-coder:7b

# If you have 16GB+ RAM
ollama pull deepseek-coder:33b

# For faster responses on limited hardware
ollama pull codellama:7b-instruct

# For general tasks + coding
ollama pull llama3.2:11b
```

### Model Selection Flowchart

```
How to Choose a Model:
                                                    
                    ┌───────────────────┐
                    │ How much RAM do   │
                    │ you have?         │
                    └─────────┬─────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
      < 8GB              8-16GB               > 16GB
          │                   │                   │
          ▼                   ▼                   ▼
    ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
    │ CodeGemma   │   │ CodeLlama   │   │ DeepSeek    │
    │ 2B or       │   │ 7B or       │   │ Coder 33B   │
    │ Phi-3 3.8B  │   │ Qwen2.5     │   │ or larger   │
    │             │   │ Coder 7B    │   │             │
    └─────────────┘   └─────────────┘   └─────────────┘
```

---

## Part 4: OpenCode Integration

### Configuring OpenCode for Ollama

Add Ollama as a provider in your `opencode.json`:

```json
{
  "provider": "ollama",
  "providers": {
    "ollama": {
      "apiBase": "http://localhost:11434",
      "models": {
        "default": "qwen2.5-coder:7b",
        "large": "deepseek-coder:33b",
        "fast": "codellama:7b-instruct"
      }
    }
  }
}
```

### Using Different Models for Different Tasks

```json
{
  "providers": {
    "ollama": {
      "apiBase": "http://localhost:11434"
    },
    "anthropic": {
      "apiKey": "${ANTHROPIC_API_KEY}"
    }
  },
  "models": {
    "default": {
      "provider": "ollama",
      "model": "qwen2.5-coder:7b"
    },
    "complex": {
      "provider": "anthropic", 
      "model": "claude-sonnet-4-20250514"
    }
  }
}
```

### Switching Between Local and Cloud

```bash
# Start with local model (default)
opencode

# Inside OpenCode, switch models as needed
> /model ollama:qwen2.5-coder:7b   # Local for simple tasks
> /model anthropic:claude-sonnet   # Cloud for complex tasks
```

### Hybrid Workflow Pattern

```
Efficient Hybrid Usage:
                                                    
┌─────────────────────────────────────────────────────────┐
│                    Your Workflow                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Simple Tasks (Local)        Complex Tasks (Cloud)      │
│  ────────────────────        ─────────────────────      │
│  • Code completion           • Multi-file refactoring   │
│  • Simple bug fixes          • Architecture decisions   │
│  • Documentation             • Complex debugging        │
│  • Formatting                • Code review              │
│  • Basic refactoring         • Test generation          │
│                                                         │
│        70% of tasks              30% of tasks           │
│        $0 cost                   Pay-per-use            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Environment Variables for Switching

```bash
# In your shell profile (.bashrc, .zshrc, etc.)

# Default to local
export OPENCODE_PROVIDER="ollama"
export OPENCODE_MODEL="qwen2.5-coder:7b"

# Alias for cloud mode when needed
alias opencode-cloud='OPENCODE_PROVIDER=anthropic OPENCODE_MODEL=claude-sonnet-4-20250514 opencode'
```

---

## Part 5: Performance Optimization

### GPU Acceleration

**NVIDIA GPUs:**
```bash
# Ollama automatically detects NVIDIA GPUs
# Ensure you have CUDA drivers installed
nvidia-smi  # Verify GPU is detected

# Check Ollama is using GPU
ollama run codellama:7b "test" --verbose
# Look for "GPU" in the output
```

**AMD GPUs (ROCm):**
```bash
# Install ROCm first
# Then Ollama will use it automatically on supported cards
rocminfo  # Verify ROCm installation
```

**Apple Silicon:**
```bash
# Metal acceleration is automatic on M1/M2/M3
# No configuration needed - just run Ollama
```

### Memory Optimization

```bash
# Reduce context window for lower memory (in Modelfile)
FROM codellama:7b
PARAMETER num_ctx 2048  # Default is often 4096

# Create optimized model
ollama create codellama-low-mem -f Modelfile
```

### Context Window Considerations

```
Context Window vs Memory:
                                                    
Context Size │ Additional RAM │ Use Case
─────────────┼────────────────┼──────────────────────
2048 tokens  │ Minimal        │ Short completions
4096 tokens  │ +1-2GB         │ Single file context
8192 tokens  │ +2-4GB         │ Multiple files
16384 tokens │ +4-8GB         │ Large context tasks
```

### Ollama Configuration

Create `~/.ollama/config.json`:

```json
{
  "gpu": true,
  "num_thread": 8,
  "max_loaded_models": 2,
  "keep_alive": "5m"
}
```

### Performance Monitoring

```bash
# Watch GPU usage during inference
watch -n 1 nvidia-smi

# Monitor system resources
htop

# Check Ollama logs
journalctl -u ollama -f  # Linux
tail -f ~/.ollama/logs/server.log  # macOS
```

### Speed Optimization Tips

1. **Use quantized models** - Q4_K_M offers good quality/speed balance
2. **Match model to hardware** - Don't run 70B on 16GB RAM
3. **Keep models loaded** - Set `keep_alive` to avoid reload latency
4. **Use SSD storage** - Faster model loading
5. **Close other applications** - Free RAM for larger context

```bash
# Pull quantized version specifically
ollama pull codellama:7b-instruct-q4_K_M
```

---

## Part 6: Trade-offs and Decision Making

### Capability Comparison

```
Quality Comparison (approximate):
                                                    
Task Type          │ Local 7B │ Local 34B │ Claude Sonnet │ GPT-4o
───────────────────┼──────────┼───────────┼───────────────┼────────
Code completion    │ ████░░░░ │ ██████░░  │ ████████░░    │ ████████░░
Bug fixing         │ ███░░░░░ │ █████░░░  │ ████████░░    │ ████████░░
Refactoring        │ ██░░░░░░ │ ████░░░░  │ ████████░░    │ ████████░░
Code explanation   │ ████░░░░ │ ██████░░  │ ████████░░    │ ████████░░
Architecture       │ █░░░░░░░ │ ███░░░░░  │ ███████░░░    │ ████████░░
Multi-file edits   │ █░░░░░░░ │ ██░░░░░░  │ ███████░░░    │ ████████░░
```

### Decision Matrix

| Factor | Choose Local | Choose Cloud |
|--------|--------------|--------------|
| **Privacy** | Sensitive/proprietary code | Public projects |
| **Cost** | Budget-conscious, high volume | Occasional use |
| **Task complexity** | Simple, repetitive | Complex, multi-step |
| **Internet** | Offline or unreliable | Always connected |
| **Speed** | Acceptable latency OK | Need fastest response |
| **Context size** | Small to medium files | Large codebases |

### Hybrid Strategy

The optimal approach for most developers:

```
Recommended Hybrid Setup:
                                                    
┌─────────────────────────────────────────────────────────┐
│                                                         │
│   Local Model (Default)                                 │
│   └── qwen2.5-coder:7b or deepseek-coder:6.7b          │
│       • All routine coding                              │
│       • Learning and experimentation                    │
│       • Privacy-sensitive work                          │
│                                                         │
│   Cloud Model (On-Demand)                               │
│   └── Claude Sonnet or GPT-4o                          │
│       • Complex refactoring                             │
│       • Debugging difficult issues                      │
│       • Code review and architecture                    │
│                                                         │
│   Cost savings: 60-80% reduction                        │
│   Privacy: Protected for sensitive work                 │
│   Capability: Full power when needed                    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### When to Upgrade Your Local Setup

Consider upgrading hardware when:
- Inference takes > 30 seconds for simple tasks
- You frequently need to switch to cloud
- You're running out of context window
- Your team would benefit from faster local models

**Hardware upgrade priorities:**
1. More RAM (enables larger models)
2. Better GPU (faster inference)
3. NVMe SSD (faster model loading)

---

## Exercises

### Exercise B2.1: Ollama Installation

**Objective:** Install and verify Ollama on your system

1. Download and install Ollama for your operating system
2. Start the Ollama server
3. Pull the `codellama:7b` model
4. Run a test prompt: "Write a hello world in Python"
5. Verify the API is accessible at `http://localhost:11434`

**Success criteria:** Model responds to prompts, API returns model list

---

### Exercise B2.2: Model Comparison

**Objective:** Compare different local models for coding tasks

1. Pull three different models:
   - `codellama:7b`
   - `qwen2.5-coder:7b`
   - `llama3.2:latest`
2. Create a test prompt: "Write a function to merge two sorted arrays"
3. Run the same prompt on all three models
4. Compare: response quality, speed, code correctness
5. Document which model you prefer and why

**Success criteria:** Documented comparison with reasoned conclusion

---

### Exercise B2.3: OpenCode Integration

**Objective:** Configure OpenCode to use Ollama

1. Create or update `opencode.json` with Ollama configuration
2. Start OpenCode with the local provider
3. Complete a simple coding task using the local model
4. Switch to a different local model mid-session
5. Compare the experience to cloud models

**Success criteria:** OpenCode works with Ollama, model switching works

---

### Exercise B2.4: Performance Tuning

**Objective:** Optimize local model performance

1. Monitor baseline performance (tokens/second)
2. If you have a GPU, verify it's being used
3. Experiment with different context window sizes
4. Try quantized vs full versions of a model
5. Document performance improvements achieved

**Success criteria:** Measurable improvement in inference speed or capability

---

### Exercise B2.5: Hybrid Workflow

**Objective:** Build an efficient local + cloud workflow

1. Configure OpenCode with both local and cloud providers
2. Set local as default
3. Complete 5 simple tasks with local
4. Complete 2 complex tasks with cloud
5. Track token usage and (hypothetical) cost savings
6. Document your personal switching criteria

**Success criteria:** Clear workflow with documented decision criteria

---

## Knowledge Check

Answer these questions to confirm your understanding:

1. What are the three main advantages of running local LLMs?

2. How much RAM is typically needed to run a 7B parameter model?

3. What is the Ollama command to download a new model?

4. How do you configure OpenCode to use Ollama as a provider?

5. What is quantization and why does it help with local models?

6. When should you prefer cloud models over local models?

7. How can you verify that Ollama is using your GPU?

8. What is the trade-off when reducing context window size?

9. How do you switch between local and cloud models in OpenCode?

10. What's a good hybrid strategy for using both local and cloud models?

---

## Quick Reference

### Ollama Commands

```bash
# Installation (varies by OS)
curl -fsSL https://ollama.com/install.sh | sh  # Linux
brew install ollama                             # macOS

# Server management
ollama serve                    # Start server
ollama list                     # List installed models
ollama ps                       # Show running models

# Model management
ollama pull <model>             # Download model
ollama rm <model>               # Remove model
ollama show <model>             # Show model details
ollama run <model>              # Interactive mode

# API
curl http://localhost:11434/api/tags            # List models
curl http://localhost:11434/api/generate        # Generate (POST)
```

### Recommended Models by Hardware

| RAM | GPU VRAM | Recommended Model |
|-----|----------|-------------------|
| 8GB | None/2GB | `codellama:7b-instruct-q4_K_M` |
| 16GB | 4-8GB | `qwen2.5-coder:7b` |
| 32GB | 8-16GB | `deepseek-coder:33b` |
| 64GB | 24GB+ | `codellama:70b` or `qwen2.5-coder:32b` |

### OpenCode Configuration

```json
{
  "provider": "ollama",
  "providers": {
    "ollama": {
      "apiBase": "http://localhost:11434",
      "models": {
        "default": "qwen2.5-coder:7b"
      }
    }
  }
}
```

### Troubleshooting

| Issue | Solution |
|-------|----------|
| Model not loading | Check RAM availability |
| Slow inference | Verify GPU is being used |
| API not responding | Run `ollama serve` |
| Out of memory | Use smaller model or reduce context |
| Model not found | Run `ollama pull <model>` |

---

## Summary

In this bonus module, you learned:

- **Why local models matter** - Privacy, cost elimination, offline capability, and no rate limits
- **Ollama setup** - Installation, server management, and model downloading
- **Model selection** - Choosing the right model for your hardware and use case
- **OpenCode integration** - Configuring and using local models with OpenCode
- **Performance optimization** - GPU acceleration, memory management, and tuning
- **Hybrid strategy** - When to use local vs cloud for optimal results

Local models are a valuable addition to your agentic coding toolkit. They won't replace cloud models for complex tasks, but they can handle a majority of routine coding work with zero API costs and complete privacy.

---

## Next Steps

You've now covered both optional bonus modules. Put your knowledge to the test with a comprehensive project.

Continue to [Capstone Project](../project/README.md).
