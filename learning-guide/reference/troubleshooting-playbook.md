# Troubleshooting Playbook

> Systematic solutions for common agentic coding problems

---

## Quick Diagnosis

**What type of problem are you experiencing?**

| Symptom | Go to Section |
|---------|---------------|
| Can't connect or authenticate | [Authentication Issues](#authentication-issues) |
| Agent forgets or gets confused | [Context Issues](#context-issues) |
| Tool commands fail | [Tool Failures](#tool-failures) |
| Slow responses | [Performance Issues](#performance-issues) |
| Unexpected costs | [Cost Issues](#cost-issues) |
| CI/CD pipeline fails | [CI/CD Issues](#cicd-issues) |
| MCP server not working | [MCP Issues](#mcp-issues) |

---

## Authentication Issues

### Problem: "Authentication failed" or "Invalid API key"

**Symptoms:**
- Error message about invalid or missing API key
- "Unauthorized" responses
- Connection refused

**Diagnosis:**
```bash
# Check if environment variable is set
echo $ANTHROPIC_API_KEY
echo $OPENAI_API_KEY

# Should show your key (or at least not be empty)
# If empty, the variable is not set
```

**Solutions:**

1. **Environment variable not set:**
   ```bash
   # Add to ~/.bashrc or ~/.zshrc
   export ANTHROPIC_API_KEY="sk-ant-your-key-here"
   
   # Reload shell
   source ~/.bashrc
   ```

2. **Key is expired or invalid:**
   - Log into provider dashboard
   - Generate a new API key
   - Update your environment variable

3. **Wrong variable name:**
   ```bash
   # Check exact name required
   # Anthropic: ANTHROPIC_API_KEY
   # OpenAI: OPENAI_API_KEY
   # Common mistake: extra spaces or typos
   ```

4. **Key in wrong format:**
   - Anthropic keys start with `sk-ant-`
   - OpenAI keys start with `sk-`
   - Ensure no quotes within the key value

---

### Problem: "Rate limited" errors

**Symptoms:**
- "429 Too Many Requests"
- "Rate limit exceeded"
- Requests failing after heavy usage

**Solutions:**

1. **Wait and retry:**
   - Rate limits reset after a time window
   - Wait 1-5 minutes before retrying

2. **Reduce request frequency:**
   - Batch operations where possible
   - Use /compact to reduce token usage

3. **Upgrade plan:**
   - Check provider's rate limit documentation
   - Higher tiers have higher limits

4. **Use multiple providers:**
   ```json
   // opencode.json - fallback configuration
   {
     "providers": {
       "primary": { "provider": "anthropic" },
       "fallback": { "provider": "openai" }
     }
   }
   ```

---

## Context Issues

### Problem: Agent forgets earlier instructions

**Symptoms:**
- Agent asks questions you already answered
- Inconsistent behavior within a session
- Quality degradation over time

**Diagnosis:**
```
# Check context usage
/status

# If usage is high (>80%), context exhaustion is likely
```

**Solutions:**

1. **Compact the context:**
   ```
   /compact
   ```

2. **Start fresh with handoff:**
   - Update AGENTS.md with current state
   - Use /clear to reset
   - Resume with fresh context

3. **Optimize prompts:**
   - Reference @files instead of pasting code
   - Remove irrelevant conversation history
   - Front-load important information

4. **Use hierarchical memory:**
   ```
   project/
   ├── AGENTS.md              # Project-level context
   ├── src/
   │   └── AGENTS.md          # Directory-specific context
   └── feature/
       └── AGENTS.md          # Feature-specific context
   ```

---

### Problem: Agent seems confused about the codebase

**Symptoms:**
- Wrong assumptions about project structure
- Suggestions that don't fit your patterns
- Misunderstanding of existing code

**Solutions:**

1. **Improve AGENTS.md:**
   ```markdown
   # Project Context
   
   ## Architecture
   - src/api/ - REST endpoints (Express)
   - src/models/ - Database models (Mongoose)
   - src/services/ - Business logic
   
   ## Conventions
   - Use async/await, not callbacks
   - Error handling: wrap in try/catch
   - Naming: camelCase for functions, PascalCase for classes
   
   ## Current State
   - Working on: user authentication module
   - Recent changes: added JWT validation
   ```

2. **Reference specific files:**
   ```
   Look at @src/services/auth.js for how we handle authentication
   ```

3. **Correct misunderstandings explicitly:**
   ```
   That's not how our project works. We use X pattern, not Y.
   See @path/to/example.js for the correct pattern.
   ```

---

## Tool Failures

### Problem: "File not found" or "Path does not exist"

**Symptoms:**
- Read/Write/Edit fails with path errors
- "No such file or directory"

**Solutions:**

1. **Check the path:**
   ```bash
   # Verify file exists
   ls -la path/to/file.js
   
   # Check current directory
   pwd
   ```

2. **Use absolute paths:**
   ```
   # Instead of: src/file.js
   # Use: /home/user/project/src/file.js
   ```

3. **Check path in project context:**
   - Ensure you're in the right directory
   - Verify file wasn't moved or renamed

---

### Problem: Shell command fails

**Symptoms:**
- Command not found
- Permission denied
- Unexpected output

**Solutions:**

1. **Check command availability:**
   ```bash
   which npm  # Should show path
   npm --version  # Should show version
   ```

2. **Permission issues:**
   ```bash
   # Check file permissions
   ls -la script.sh
   
   # Make executable
   chmod +x script.sh
   ```

3. **Environment issues:**
   - Check PATH includes necessary directories
   - Verify shell is bash/zsh as expected
   - Virtual environments activated if needed

---

### Problem: Tool is blocked/disabled

**Symptoms:**
- "Tool not allowed"
- Tool doesn't appear in available tools
- Permission denied for specific tool

**Solutions:**

1. **Check configuration:**
   ```json
   // opencode.json
   {
     "permissions": {
       "tools": {
         "disabled": []  // Remove tool from this list
       }
     }
   }
   ```

2. **Check permission mode:**
   - If in "ask" mode, confirm the prompt
   - If tool is deny-listed, update configuration

---

## Performance Issues

### Problem: Slow responses

**Symptoms:**
- Long wait times for responses
- Timeouts
- Sluggish interaction

**Causes and Solutions:**

1. **Large context:**
   - Use /compact
   - Reference files instead of pasting
   - Start fresh session for new tasks

2. **Complex prompts:**
   - Break into smaller steps
   - Use plan mode first, then execute

3. **Network issues:**
   ```bash
   # Test connectivity
   ping api.anthropic.com
   curl -I https://api.anthropic.com
   ```

4. **Provider issues:**
   - Check provider status page
   - Try alternative provider temporarily

5. **Local model issues:**
   - Ensure GPU is being used (if available)
   - Try smaller model
   - Check system resources (RAM, CPU)

---

### Problem: High memory usage

**Symptoms:**
- System slowdown
- "Out of memory" errors
- Application crashes

**Solutions:**

1. **For local models:**
   ```bash
   # Use smaller model
   ollama pull codellama:7b  # Instead of 34b
   
   # Reduce context window
   # In Modelfile:
   PARAMETER num_ctx 2048
   ```

2. **For the client:**
   - Close unnecessary sessions
   - Restart the tool periodically
   - Check for memory leaks in plugins

---

## Cost Issues

### Problem: Unexpected high costs

**Symptoms:**
- Bill higher than expected
- Rapid token consumption

**Diagnosis:**
```
/cost  # Check current session cost
```

**Solutions:**

1. **Identify cost sources:**
   - Check token counts per operation
   - Review CI/CD pipeline runs
   - Audit team usage

2. **Reduce token usage:**
   - Use /compact regularly
   - Avoid pasting large files (use @references)
   - Break work into smaller sessions

3. **Use cheaper models:**
   - Local models for simple tasks
   - Smaller cloud models when possible

4. **Set budget limits:**
   - Configure spending limits in provider dashboard
   - Set up cost alerts

5. **Optimize CI/CD:**
   - Skip AI on trivial changes
   - Cache where possible
   - Use smaller models for CI tasks

---

### Problem: Cost in CI/CD out of control

**Solutions:**

1. **Add skip conditions:**
   ```yaml
   # Skip if commit message contains [skip-ai]
   if: ${{ !contains(github.event.head_commit.message, '[skip-ai]') }}
   ```

2. **Limit scope:**
   ```yaml
   # Only run on specific files
   on:
     push:
       paths:
         - 'src/**'
         - '!**.md'
   ```

3. **Use caching:**
   ```yaml
   - uses: actions/cache@v4
     with:
       path: .opencode-cache
       key: ai-cache-${{ hashFiles('**/*.py') }}
   ```

4. **Set hard limits:**
   - Maximum tokens per run
   - Monthly budget caps
   - Alert thresholds

---

## CI/CD Issues

### Problem: CI workflow fails with authentication error

**Solutions:**

1. **Check secret is set:**
   - Repository Settings → Secrets → Actions
   - Verify secret name matches workflow reference

2. **Check secret permissions:**
   - Organization secrets may need explicit repo access
   - Check secret scope (repository vs environment)

3. **Verify workflow syntax:**
   ```yaml
   env:
     ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
   ```

---

### Problem: CI takes too long

**Solutions:**

1. **Optimize prompts:**
   - More specific, less exploration needed
   - Include relevant context upfront

2. **Cache dependencies:**
   ```yaml
   - uses: actions/cache@v4
     with:
       path: ~/.cache/pip
       key: pip-${{ hashFiles('requirements.txt') }}
   ```

3. **Parallelize:**
   - Split into multiple jobs
   - Run independent tasks concurrently

4. **Use faster models:**
   - Smaller models for simple tasks
   - Consider local runners with GPU

---

### Problem: Inconsistent CI results

**Solutions:**

1. **Set temperature to 0:**
   - More deterministic outputs
   - Less creative variation

2. **Use specific prompts:**
   - Clear, unambiguous instructions
   - Expected output format defined

3. **Validate outputs:**
   - Check for required patterns
   - Fail gracefully on unexpected output

---

## MCP Issues

### Problem: MCP server not connecting

**Symptoms:**
- "Connection refused"
- Server not showing in available tools
- Timeout errors

**Solutions:**

1. **Check server is running:**
   ```bash
   # Check process
   ps aux | grep mcp-server
   
   # Check port
   netstat -tlnp | grep 8080
   ```

2. **Check configuration:**
   ```json
   // opencode.json
   {
     "mcpServers": {
       "myserver": {
         "command": "node",
         "args": ["server.js"],
         "cwd": "/path/to/server"
       }
     }
   }
   ```

3. **Check logs:**
   ```bash
   # Server logs
   tail -f ~/.opencode/mcp-logs/myserver.log
   ```

4. **Restart server:**
   - Stop and restart the MCP server
   - Restart OpenCode to reconnect

---

### Problem: MCP tools not appearing

**Solutions:**

1. **Verify tool registration:**
   - Check server implements tool discovery
   - Verify tool schemas are valid

2. **Check permissions:**
   - MCP tools may need explicit permission
   - Check disabled tools list

3. **Debug connection:**
   ```bash
   # Test server directly
   curl http://localhost:8080/tools
   ```

---

## Emergency Recovery

### When everything is broken

**Step-by-step recovery:**

1. **Stop all agents:**
   - Close all OpenCode sessions
   - Stop background processes

2. **Reset configuration:**
   ```bash
   # Backup current config
   cp opencode.json opencode.json.backup
   
   # Reset to minimal
   echo '{"provider": "anthropic"}' > opencode.json
   ```

3. **Verify basics:**
   ```bash
   # Test authentication
   opencode --prompt "Say hello"
   ```

4. **Restore incrementally:**
   - Add configuration back piece by piece
   - Test after each addition
   - Identify breaking change

5. **Document the issue:**
   - Note what caused the problem
   - Update AGENTS.md with learnings

---

## Diagnostic Commands

```bash
# Environment check
echo $ANTHROPIC_API_KEY
echo $OPENAI_API_KEY
opencode --version

# Connectivity check
ping api.anthropic.com
curl -I https://api.anthropic.com

# Process check
ps aux | grep opencode
ps aux | grep ollama

# Disk space (for local models)
df -h

# Memory check
free -h
top

# Network ports
netstat -tlnp | grep -E "(11434|8080)"

# Log files
ls -la ~/.opencode/logs/
tail -f ~/.opencode/logs/latest.log
```

---

## Getting More Help

If these solutions don't resolve your issue:

1. **Check official documentation:**
   - Claude Code: https://code.claude.com/docs
   - OpenCode: https://opencode.ai/docs

2. **Search for similar issues:**
   - GitHub Issues for the project
   - Stack Overflow
   - Community forums

3. **Collect diagnostic info:**
   - Version numbers
   - Configuration files (redact secrets!)
   - Error messages
   - Steps to reproduce

4. **Report the issue:**
   - Use /bug command if available
   - Submit to GitHub Issues
   - Include all diagnostic info
