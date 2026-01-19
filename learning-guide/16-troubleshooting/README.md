# Module 16: Troubleshooting

> *"The ability to diagnose and fix problems is what separates productive developers from frustrated ones."*

**Duration:** 5-6 hours  
**Type:** Reference  
**Prerequisites:** All previous modules

---

## Overview

Even the best tools encounter problems. Network issues, context exhaustion, authentication failures, unexpected behavior—knowing how to diagnose and resolve these issues quickly is essential for productive use of AI coding tools.

This module serves as both a learning resource and a reference guide. You'll learn systematic approaches to troubleshooting, understand common error patterns, and develop the skills to recover from problems efficiently.

Keep this module bookmarked—you'll return to it whenever you encounter issues in your AI coding workflow.

**What you will learn:**
- Systematic troubleshooting methodology
- Common error patterns and their solutions
- Context exhaustion symptoms and recovery
- Authentication and provider issues
- Performance optimization and debugging
- When to restart vs when to recover

---

## Table of Contents

- [Part 1: Troubleshooting Methodology](#part-1-troubleshooting-methodology)
- [Part 2: Authentication Issues](#part-2-authentication-issues)
- [Part 3: Context Problems](#part-3-context-problems)
- [Part 4: Tool and Execution Failures](#part-4-tool-and-execution-failures)
- [Part 5: Performance Issues](#part-5-performance-issues)
- [Part 6: Network and Connectivity](#part-6-network-and-connectivity)
- [Part 7: Cost and Rate Limiting](#part-7-cost-and-rate-limiting)
- [Part 8: Recovery Strategies](#part-8-recovery-strategies)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Troubleshooting Methodology

### The DETECTIVE Framework

```
┌─────────────────────────────────────────────────────────────────┐
│              DETECTIVE TROUBLESHOOTING FRAMEWORK                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  D - Describe the problem clearly                               │
│      What exactly is happening? What should happen?             │
│                                                                  │
│  E - Examine error messages                                     │
│      Read the full error. What does it actually say?            │
│                                                                  │
│  T - Test isolation                                             │
│      Can you reproduce it? Is it consistent?                    │
│                                                                  │
│  E - Environment check                                          │
│      API keys? Network? Permissions? Versions?                  │
│                                                                  │
│  C - Context review                                             │
│      Is context exhausted? Wrong files loaded?                  │
│                                                                  │
│  T - Try simple fixes first                                     │
│      Restart? Clear context? Re-authenticate?                   │
│                                                                  │
│  I - Investigate logs                                           │
│      What do the debug logs show?                               │
│                                                                  │
│  V - Verify the fix                                             │
│      Does the solution actually work? Test it.                  │
│                                                                  │
│  E - Escalate if needed                                         │
│      Community? Support? File a bug?                            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Gathering Information

Before troubleshooting, collect:

```bash
# Version information
opencode --version
claude --version

# Environment
echo $ANTHROPIC_API_KEY | head -c 10  # Verify key exists (partial)
echo $OPENAI_API_KEY | head -c 10

# Configuration
cat opencode.json  # or equivalent config file

# System info
uname -a  # OS
node --version
python --version
```

### Enabling Debug Mode

**OpenCode:**
```bash
# Environment variable
export OPENCODE_DEBUG=1
opencode

# Or command line
opencode --debug
```

**Claude Code:**
```bash
# Environment variable
export CLAUDE_DEBUG=1
claude

# Or command line
claude --debug
```

### Reading Log Files

```bash
# Common log locations
~/.opencode/logs/
~/.claude/logs/
~/.config/opencode/logs/

# View recent logs
tail -100 ~/.opencode/logs/opencode.log

# Search for errors
grep -i "error\|fail\|exception" ~/.opencode/logs/opencode.log
```

---

## Part 2: Authentication Issues

### Common Authentication Errors

| Error | Cause | Solution |
|-------|-------|----------|
| "Invalid API key" | Wrong or expired key | Regenerate key |
| "Authentication failed" | Key not set | Set environment variable |
| "Unauthorized" | Key lacks permissions | Check key scope |
| "Rate limited" | Too many requests | Wait and retry |
| "Quota exceeded" | Billing limit reached | Add credits/upgrade |

### Diagnosing Authentication Problems

```
┌─────────────────────────────────────────────────────────────────┐
│              AUTHENTICATION DIAGNOSTIC FLOW                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Error: "Authentication failed"                                 │
│      │                                                           │
│      ├──▶ Is API key set?                                       │
│      │    NO ──▶ Set ANTHROPIC_API_KEY environment variable     │
│      │    YES ▼                                                  │
│      │                                                           │
│      ├──▶ Is key format correct?                                │
│      │    (Anthropic: sk-ant-..., OpenAI: sk-...)               │
│      │    NO ──▶ Get correct key from provider console          │
│      │    YES ▼                                                  │
│      │                                                           │
│      ├──▶ Is key still valid?                                   │
│      │    NO ──▶ Regenerate key in provider console             │
│      │    YES ▼                                                  │
│      │                                                           │
│      ├──▶ Does account have credits?                            │
│      │    NO ──▶ Add payment method/credits                     │
│      │    YES ▼                                                  │
│      │                                                           │
│      └──▶ Is network blocking API?                              │
│           YES ──▶ Check firewall/proxy settings                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Testing API Keys

**Test Anthropic Key:**
```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-3-haiku-20240307",
    "max_tokens": 10,
    "messages": [{"role": "user", "content": "Hi"}]
  }'
```

**Test OpenAI Key:**
```bash
curl https://api.openai.com/v1/chat/completions \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-3.5-turbo",
    "max_tokens": 10,
    "messages": [{"role": "user", "content": "Hi"}]
  }'
```

### Fixing Authentication Issues

**1. Environment Variable Not Set:**
```bash
# Check current value
echo $ANTHROPIC_API_KEY

# Set in current session
export ANTHROPIC_API_KEY="sk-ant-api03-..."

# Add to shell profile for persistence
echo 'export ANTHROPIC_API_KEY="sk-ant-api03-..."' >> ~/.bashrc
source ~/.bashrc
```

**2. Key in Wrong Format:**
```bash
# Wrong - includes quotes in value
export ANTHROPIC_API_KEY='"sk-ant-api03-..."'

# Correct
export ANTHROPIC_API_KEY="sk-ant-api03-..."
```

**3. Key Expired or Revoked:**
1. Go to provider console (console.anthropic.com)
2. Navigate to API Keys
3. Create new key
4. Update environment variable

---

## Part 3: Context Problems

### Context Exhaustion Symptoms

```
┌─────────────────────────────────────────────────────────────────┐
│              CONTEXT EXHAUSTION SYMPTOMS                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  WARNING SIGNS:                                                 │
│  • Agent starts forgetting earlier conversation                 │
│  • Responses become less coherent                               │
│  • Agent asks about things already discussed                    │
│  • Error: "Context length exceeded"                             │
│  • Significantly slower responses                               │
│                                                                  │
│  CAUSES:                                                        │
│  • Too many files read into context                             │
│  • Very long conversation                                       │
│  • Large tool outputs                                           │
│  • Accumulated history without compaction                       │
│                                                                  │
│  METRICS TO WATCH:                                              │
│  • Token count approaching model limit                          │
│  • Session duration > 30-60 minutes                             │
│  • Multiple large file reads                                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Checking Context Status

```
> /status
Session Status:
- Duration: 45 minutes
- Turns: 23
- Context: 87,234 / 100,000 tokens (87%)  ⚠️
- Files in context: 12

> /context
Files currently in context:
1. src/index.ts (2,340 tokens)
2. src/api/routes.ts (4,567 tokens)
3. src/utils/helpers.ts (1,234 tokens)
...
Total: 87,234 tokens
```

### Recovering from Context Exhaustion

**Option 1: Compact Context**
```
> /compact
Compacting context...
Previous: 87,234 tokens
After: 34,567 tokens
Removed: 52,667 tokens (60%)
```

**Option 2: Selective Clear**
```
> /forget src/tests/
Removed 3 files from context:
- src/tests/index.test.ts
- src/tests/api.test.ts
- src/tests/utils.test.ts
Freed: 12,345 tokens
```

**Option 3: Full Reset with Summary**
```
> /summarize
Creating session summary...

> /clear
Context cleared.

> [Paste summary to continue]
```

### Preventing Context Problems

**1. Be Selective About File Reading:**
```
# Bad - reads everything
"Read all the files in src/"

# Good - reads what's needed
"Read src/api/auth.ts"
```

**2. Use Compaction Regularly:**
```
# Set up auto-compaction
{
  "context": {
    "autoCompact": true,
    "compactThreshold": 0.7
  }
}
```

**3. Clear Between Unrelated Tasks:**
```
> /clear
Starting new task with fresh context
```

---

## Part 4: Tool and Execution Failures

### Common Tool Errors

| Error | Tool | Cause | Solution |
|-------|------|-------|----------|
| "Permission denied" | Write/Shell | File permissions | Check file/directory perms |
| "File not found" | Read | Wrong path | Verify path exists |
| "Command failed" | Shell | Invalid command | Check command syntax |
| "Timeout" | Any | Operation too slow | Increase timeout |
| "Tool not allowed" | Any | Permission config | Update permissions |

### Diagnosing Tool Failures

```
┌─────────────────────────────────────────────────────────────────┐
│                TOOL FAILURE DIAGNOSTIC                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Error: "Tool execution failed"                                 │
│      │                                                           │
│      ├──▶ Which tool failed?                                    │
│      │    Check error message for tool name                     │
│      │                                                           │
│      ├──▶ What was the input?                                   │
│      │    Review the parameters passed to tool                  │
│      │                                                           │
│      ├──▶ Is the tool allowed?                                  │
│      │    Check permissions configuration                       │
│      │                                                           │
│      ├──▶ Is the path/resource accessible?                      │
│      │    Verify file exists, permissions correct               │
│      │                                                           │
│      └──▶ Is there a timeout issue?                             │
│           Try with increased timeout                            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Shell Command Failures

**Problem: Command not found**
```
Error: Command 'npm' not found

# Solution: Check PATH
echo $PATH

# Add to PATH if needed
export PATH="$PATH:/usr/local/bin"
```

**Problem: Permission denied**
```
Error: Permission denied: /etc/config

# Solution: Agent shouldn't access system files
# Update your prompt to use appropriate paths
```

**Problem: Command timeout**
```
Error: Command timed out after 30000ms

# Solution: Increase timeout
opencode --timeout 120000 -p "Run tests"

# Or in config
{
  "tools": {
    "shell": {
      "timeout": 120000
    }
  }
}
```

### File Operation Failures

**Problem: Can't write to file**
```bash
# Check permissions
ls -la path/to/file

# Check directory permissions
ls -la path/to/

# Fix permissions
chmod 644 path/to/file
chmod 755 path/to/directory
```

**Problem: Path not found**
```
# Verify path exists
ls -la "path/to/file"

# Check for typos in path
# Agent might have wrong path - provide correct one
```

---

## Part 5: Performance Issues

### Slow Response Symptoms

```
┌─────────────────────────────────────────────────────────────────┐
│              PERFORMANCE ISSUE INDICATORS                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SYMPTOMS:                                                      │
│  • Response takes > 30 seconds                                  │
│  • Typing/streaming is choppy                                   │
│  • Tool operations hang                                         │
│  • UI becomes unresponsive                                      │
│                                                                  │
│  COMMON CAUSES:                                                 │
│  • Large context (approaching limit)                            │
│  • Network latency                                              │
│  • Provider slowdown                                            │
│  • Complex operations                                           │
│  • Local model hardware limitations                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Diagnosing Performance Issues

**Check Context Size:**
```
> /status
Context: 95,000 / 100,000 tokens

# Solution: Compact or clear
> /compact
```

**Check Network:**
```bash
# Test latency to provider
ping api.anthropic.com
ping api.openai.com

# Test API response time
time curl -s https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model":"claude-3-haiku-20240307","max_tokens":10,"messages":[{"role":"user","content":"Hi"}]}'
```

**Check Provider Status:**
- Anthropic: https://status.anthropic.com
- OpenAI: https://status.openai.com

### Performance Optimization

**1. Use Faster Models for Simple Tasks:**
```
> /model haiku
Switched to claude-3-haiku-20240307
(3-5x faster than Sonnet)
```

**2. Reduce Context Size:**
```
> /compact

# Or be more selective
"Read only the function I need to modify, not the whole file"
```

**3. Use Local Models for Simple Tasks:**
```
> /connect ollama
> /model codellama:7b
(No network latency)
```

**4. Optimize Prompts:**
```
# Instead of
"Read all files and give me a comprehensive analysis"

# Use
"Summarize the main purpose of src/index.ts"
```

---

## Part 6: Network and Connectivity

### Network Error Types

| Error | Meaning | Common Causes |
|-------|---------|---------------|
| "Connection refused" | Can't reach server | Firewall, VPN, proxy |
| "Connection timeout" | Server not responding | Network issues, overload |
| "SSL/TLS error" | Certificate problem | Proxy, corporate network |
| "DNS resolution failed" | Can't find server | DNS issues, offline |

### Diagnosing Network Issues

```bash
# Test basic connectivity
ping api.anthropic.com

# Test DNS resolution
nslookup api.anthropic.com

# Test HTTPS connection
curl -v https://api.anthropic.com/

# Test through proxy
curl -x http://proxy:port https://api.anthropic.com/
```

### Proxy Configuration

**Environment Variables:**
```bash
export HTTP_PROXY="http://proxy.company.com:8080"
export HTTPS_PROXY="http://proxy.company.com:8080"
export NO_PROXY="localhost,127.0.0.1"
```

**OpenCode Configuration:**
```json
{
  "network": {
    "proxy": "http://proxy.company.com:8080",
    "timeout": 60000,
    "retries": 3
  }
}
```

### Corporate Network Issues

```
┌─────────────────────────────────────────────────────────────────┐
│              CORPORATE NETWORK TROUBLESHOOTING                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  COMMON ISSUES:                                                 │
│  • Proxy required                                               │
│  • SSL inspection (MITM certificate)                            │
│  • Firewall blocking AI APIs                                    │
│  • VPN routing issues                                           │
│                                                                  │
│  SOLUTIONS:                                                     │
│  1. Get proxy settings from IT                                  │
│  2. Add corporate CA certificate                                │
│  3. Request firewall exception for AI APIs                      │
│  4. Use split tunnel VPN if available                           │
│                                                                  │
│  ENDPOINTS TO WHITELIST:                                        │
│  • api.anthropic.com                                            │
│  • api.openai.com                                               │
│  • *.googleapis.com (for Vertex AI)                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### SSL Certificate Issues

```bash
# If SSL inspection causes issues
export NODE_TLS_REJECT_UNAUTHORIZED=0  # Not recommended for production

# Better: Add corporate certificate
export NODE_EXTRA_CA_CERTS="/path/to/corporate-ca.crt"
```

---

## Part 7: Cost and Rate Limiting

### Rate Limit Errors

```
┌─────────────────────────────────────────────────────────────────┐
│                    RATE LIMITING                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ERROR: "Rate limit exceeded"                                   │
│                                                                  │
│  TYPES:                                                         │
│  • Requests per minute (RPM)                                    │
│  • Tokens per minute (TPM)                                      │
│  • Tokens per day (TPD)                                         │
│                                                                  │
│  RESPONSES:                                                     │
│  • HTTP 429: Too Many Requests                                  │
│  • Headers include: retry-after                                 │
│                                                                  │
│  SOLUTIONS:                                                     │
│  • Wait for the retry-after period                              │
│  • Implement exponential backoff                                │
│  • Use caching to reduce requests                               │
│  • Upgrade plan for higher limits                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Handling Rate Limits

**Automatic Retry:**
```json
{
  "rateLimiting": {
    "autoRetry": true,
    "maxRetries": 3,
    "backoffMultiplier": 2,
    "initialDelay": 1000
  }
}
```

**Manual Handling:**
```
Error: Rate limit exceeded. Retry after 30 seconds.

> [Wait 30 seconds]
> [Retry your request]
```

### Cost Runaway Prevention

**Problem: Unexpected high costs**

**Causes:**
- Loop where agent keeps trying failed operation
- Large file operations
- High-volume CI/CD without limits

**Solutions:**

```json
{
  "safety": {
    "maxTokensPerSession": 100000,
    "maxCostPerSession": 5.00,
    "maxToolCallsPerTurn": 10,
    "warningThreshold": 0.8
  }
}
```

**Monitoring:**
```
> /cost
Session: $0.45
Today: $12.30
This month: $145.67

Warning: Approaching daily budget ($15.00)
```

### Budget Alerts

```json
{
  "budget": {
    "daily": {
      "limit": 20.00,
      "warning": 15.00,
      "action": "warn"
    },
    "monthly": {
      "limit": 500.00,
      "warning": 400.00,
      "action": "pause"
    }
  }
}
```

---

## Part 8: Recovery Strategies

### When to Reset vs Recover

```
┌─────────────────────────────────────────────────────────────────┐
│              RESET VS RECOVER DECISION                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  RECOVER (keep context):                                        │
│  • Minor issue, most context still valuable                     │
│  • Just need to compact context                                 │
│  • Tool failure, retry might work                               │
│  • Rate limit, just need to wait                                │
│                                                                  │
│  RESET (clear and restart):                                     │
│  • Agent completely confused                                    │
│  • Context is corrupted or irrelevant                           │
│  • Switching to unrelated task                                  │
│  • Repeated failures in same context                            │
│                                                                  │
│  RESTART APPLICATION:                                           │
│  • Application unresponsive                                     │
│  • Persistent errors after clear                                │
│  • Suspected bug in tool itself                                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Recovery Procedures

**Procedure 1: Soft Recovery**
```
> /compact
> /status
# If context looks OK, continue
```

**Procedure 2: Context Reset**
```
> /summarize
[Copy the summary]

> /clear
Context cleared.

> Here's what we were working on: [paste summary]
```

**Procedure 3: Session Restart**
```bash
# Exit current session
> /exit

# Start fresh
opencode
```

**Procedure 4: Full Reset**
```bash
# Clear all state
rm -rf ~/.opencode/cache/
rm -rf ~/.opencode/sessions/

# Restart
opencode
```

### Creating Checkpoints

```
> /checkpoint "Before refactoring"
Checkpoint created: ckpt_20260119_103045

# Later, if needed
> /restore ckpt_20260119_103045
Restored to checkpoint
```

### Emergency Procedures

**If Agent is Stuck in Loop:**
1. Press Ctrl+C to interrupt
2. `/clear` to reset context
3. Rephrase request differently

**If Tool Keeps Failing:**
1. Check tool permissions: `/permissions`
2. Verify paths and resources exist
3. Try manual operation to confirm it's possible
4. Disable tool temporarily if needed

**If Costs are Spiraling:**
1. Press Ctrl+C immediately
2. Check `/cost` for damage assessment
3. Review what caused the spike
4. Add safety limits before continuing

---

## Exercises

### Exercise 16.1: Authentication Debugging

Practice diagnosing and fixing authentication issues.

**Scenario:**
1. Intentionally set an invalid API key
2. Try to run a command
3. Follow the diagnostic process to identify the issue
4. Fix the issue and verify

### Exercise 16.2: Context Recovery

Practice recovering from context exhaustion.

**Scenario:**
1. Create a long session by reading many files
2. Monitor context usage with `/status`
3. When context is high, practice:
   - Compacting context
   - Creating a summary
   - Clearing and restoring

### Exercise 16.3: Tool Failure Resolution

Debug common tool failures.

**Scenario:**
1. Try to read a file that doesn't exist
2. Try to write to a read-only location
3. Run a command that times out
4. For each, identify the issue and resolve it

### Exercise 16.4: Network Troubleshooting

Practice network diagnostics.

**Requirements:**
1. Test connectivity to your provider's API
2. Measure latency
3. Simulate a proxy scenario
4. Document the diagnostic process

### Exercise 16.5: Cost Management

Set up and test cost controls.

**Requirements:**
1. Configure budget alerts
2. Monitor a session's cost
3. Set up automatic limits
4. Test what happens when limits are reached

### Exercise 16.6: Complete Recovery Scenario

Practice a full recovery from a complex failure.

**Scenario:**
1. Create a session with significant context
2. Simulate multiple issues (context high, tool failures)
3. Use the DETECTIVE framework to diagnose
4. Recover the session maintaining important context
5. Document lessons learned

---

## Knowledge Check

Answer these questions to confirm your understanding:

1. What is the DETECTIVE troubleshooting framework and what does each letter stand for?

2. How do you verify that an API key is correctly configured and working?

3. What are the symptoms of context exhaustion and how do you recover?

4. What's the difference between `/compact` and `/clear`? When would you use each?

5. How do you diagnose a tool execution failure?

6. What causes "rate limit exceeded" errors and how do you handle them?

7. How do you configure proxy settings for corporate networks?

8. When should you reset completely vs try to recover a session?

9. What safety limits can you configure to prevent cost runaway?

10. How do you enable debug mode and where are log files located?

---

## Platform Comparison

| Concept | Claude Code | OpenCode | Notes |
|---------|-------------|----------|-------|
| Debug mode | CLAUDE_DEBUG=1 | OPENCODE_DEBUG=1 | Environment variable |
| Log location | ~/.claude/logs/ | ~/.opencode/logs/ | Different paths |
| Status command | /status | /status | Similar |
| Compact command | /compact | /compact | Similar |
| Clear command | /clear | /clear | Similar |
| Cost command | /cost | /cost | Similar |
| Checkpoint | Limited | /checkpoint | OpenCode advantage |

---

## Quick Reference

### Diagnostic Commands

```
/status          # Session status, context usage
/cost            # Cost tracking
/debug           # Toggle debug mode
/logs            # View recent logs
```

### Recovery Commands

```
/compact         # Compress context
/clear           # Clear all context
/summarize       # Generate session summary
/checkpoint      # Create restore point
/restore <id>    # Restore from checkpoint
```

### Environment Variables

```bash
# Debug mode
export OPENCODE_DEBUG=1

# API Keys
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."

# Network
export HTTP_PROXY="http://proxy:port"
export HTTPS_PROXY="http://proxy:port"
```

### Common Error Solutions

| Error | Quick Fix |
|-------|-----------|
| "Invalid API key" | Check/regenerate key |
| "Rate limited" | Wait, implement backoff |
| "Context exceeded" | /compact or /clear |
| "Tool failed" | Check permissions/paths |
| "Connection refused" | Check network/proxy |
| "Timeout" | Increase timeout, simplify task |

### Emergency Procedures

1. **Stuck agent**: Ctrl+C → /clear
2. **Cost spike**: Ctrl+C → check /cost → add limits
3. **Unresponsive**: Exit → restart application
4. **Corrupted state**: Clear cache → restart

---

## Summary

In this module, you learned:

- **DETECTIVE framework**: A systematic approach to troubleshooting
- **Authentication issues**: Diagnosing and fixing API key problems
- **Context problems**: Recognizing exhaustion and recovery strategies
- **Tool failures**: Debugging execution issues
- **Performance**: Diagnosing and optimizing slow responses
- **Network issues**: Handling connectivity and proxy problems
- **Cost management**: Preventing and handling rate limits and budget issues
- **Recovery strategies**: When to recover vs reset, and emergency procedures

Effective troubleshooting is a skill that improves with practice. Keep this module as a reference for when issues arise.

---

## Next Steps

With troubleshooting skills in hand, you're ready to explore advanced patterns for team workflows, enterprise deployments, and scaling your AI coding practice.

Continue to [Module 17: Advanced Patterns](../17-advanced-patterns/README.md).

---

## Further Reading

- Claude Code Troubleshooting: https://code.claude.com/docs/en/troubleshooting
- OpenCode Troubleshooting: https://opencode.ai/docs/troubleshooting/
- Anthropic Status: https://status.anthropic.com
- OpenAI Status: https://status.openai.com
- Community Forums and Discord channels
