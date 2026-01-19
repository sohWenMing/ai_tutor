# Security Checklist

> Pre-flight safety checks for agentic coding

---

## Quick Pre-Session Checklist

Before starting any agentic coding session, verify:

```
☐ Environment variables don't contain secrets in shell history
☐ .env files are in .gitignore
☐ Permission configuration reviewed
☐ Sensitive directories excluded from tool access
☐ No API keys hardcoded in prompts or files
☐ Working in correct branch (not main/production)
```

---

## Project Setup Checklist

### Before First Session

| Check | Action | Status |
|-------|--------|--------|
| ☐ | Create `.gitignore` with security exclusions | |
| ☐ | Set up `.env` for secrets (not committed) | |
| ☐ | Configure tool permissions in `opencode.json` | |
| ☐ | Create `AGENTS.md` with security notes | |
| ☐ | Review what directories agent can access | |
| ☐ | Set up pre-commit hooks for secret scanning | |

### .gitignore Security Essentials

```gitignore
# Environment and secrets
.env
.env.local
.env.*.local
*.pem
*.key
secrets/
credentials/

# API keys and tokens
**/api_key*
**/apikey*
**/secret*

# Database
*.sqlite
*.db

# IDE and tool configs that might contain paths
.vscode/settings.json
.idea/

# Agent conversation logs (may contain sensitive data)
.opencode/sessions/
.claude/sessions/
```

---

## Permission Configuration

### Recommended opencode.json Security Settings

```json
{
  "permissions": {
    "tools": {
      "allowed": [
        "Read",
        "Write",
        "Edit",
        "Grep",
        "Glob",
        "LS"
      ],
      "requireConfirmation": [
        "Shell"
      ],
      "disabled": []
    },
    "paths": {
      "deny": [
        ".env",
        ".env.*",
        "*.pem",
        "*.key",
        "secrets/",
        "credentials/",
        ".git/",
        "node_modules/",
        ".ssh/"
      ]
    }
  }
}
```

### Permission Modes by Risk Level

| Risk Level | Mode | Use Case |
|------------|------|----------|
| **High** (production, sensitive) | `ask` for all tools | Manual approval for every action |
| **Medium** (development) | `ask` for Shell, auto for file ops | Balance of safety and speed |
| **Low** (sandboxed, learning) | `auto-approve` most tools | Maximum productivity |

---

## Secrets Management

### NEVER Include in Prompts

```
❌ "Use API key sk-ant-abc123..."
❌ "Connect to database with password SuperSecret123"
❌ "Here's the JWT secret: mySecretKey"
❌ "The server is at internal.company.com:8080"
```

### DO Use Environment Variables

```bash
# Set in environment, not in prompts
export DATABASE_URL="postgres://user:pass@host/db"
export API_KEY="sk-ant-..."

# Reference in code (agent can see this pattern)
# The agent should generate: os.environ['API_KEY']
# Not: "sk-ant-actual-key"
```

### Secrets That Require Protection

| Type | Examples | Risk if Exposed |
|------|----------|-----------------|
| API Keys | Anthropic, OpenAI, AWS | Unauthorized API usage, billing |
| Database Credentials | Username, password, connection string | Data breach |
| SSH Keys | Private keys, deploy keys | Server access |
| Tokens | JWT secrets, OAuth tokens | Authentication bypass |
| Infrastructure | Internal URLs, IP addresses | Attack surface |
| Personal Data | Customer info, PII | Compliance violation |

---

## Shell Command Safety

### High-Risk Commands (Require Extra Caution)

```bash
# Destructive commands
rm -rf *          # Mass deletion
chmod -R 777      # Open permissions
> filename        # File truncation

# Network exposure
nc -l            # Network listener
curl | bash      # Remote code execution
wget -O- | sh    # Remote code execution

# System modification
sudo anything    # Elevated privileges
chown -R         # Ownership changes
systemctl        # Service management

# Data exposure
cat ~/.ssh/*     # SSH keys
cat .env         # Secrets
printenv         # All environment variables
```

### Safer Alternatives

| Instead of... | Use... |
|---------------|--------|
| `rm -rf folder/*` | `rm -ri folder/*` (interactive) |
| `curl ... \| bash` | Download first, review, then run |
| `chmod 777` | `chmod 755` or more restrictive |
| `cat .env` | `cat .env.example` (template only) |

---

## Code Review Security

### Before Accepting Generated Code

```
☐ No hardcoded secrets or credentials
☐ No dangerous system calls
☐ Input validation present
☐ Error handling doesn't leak info
☐ SQL queries use parameterization
☐ File paths are validated
☐ No arbitrary code execution risks
☐ Dependencies are from trusted sources
```

### Security Anti-Patterns to Reject

```python
# ❌ SQL Injection vulnerability
query = f"SELECT * FROM users WHERE id = {user_input}"

# ❌ Command injection
os.system(f"process {user_input}")

# ❌ Path traversal
open(f"uploads/{user_filename}")

# ❌ Hardcoded credentials
api_key = "sk-ant-abc123"

# ❌ Insecure deserialization
pickle.loads(user_data)
```

### Secure Patterns to Look For

```python
# ✓ Parameterized queries
cursor.execute("SELECT * FROM users WHERE id = ?", (user_id,))

# ✓ Safe subprocess
subprocess.run(["process", validated_input], shell=False)

# ✓ Path validation
safe_path = os.path.join(UPLOAD_DIR, os.path.basename(filename))

# ✓ Environment variables
api_key = os.environ.get('API_KEY')

# ✓ Safe serialization
json.loads(user_data)
```

---

## CI/CD Security

### GitHub Actions Security Checklist

```
☐ API keys stored in repository secrets
☐ Secrets not printed to logs
☐ Workflow permissions minimized
☐ Third-party actions pinned to SHA
☐ Branch protection enabled
☐ Required reviews for production
```

### Secure Workflow Pattern

```yaml
name: Secure AI Workflow

on:
  pull_request:
    types: [opened, synchronize]

# Minimize permissions
permissions:
  contents: read
  pull-requests: write

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: AI Review
        env:
          # Secret from repository settings
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          # Don't echo secrets
          set +x
          opencode --prompt "Review changes"
```

### What NOT to Do in CI

```yaml
# ❌ Never print secrets
- run: echo $ANTHROPIC_API_KEY

# ❌ Never use inline secrets
- run: ANTHROPIC_API_KEY=sk-ant-123 opencode

# ❌ Never commit secrets
- run: echo "key=sk-ant-123" >> .env && git add .env
```

---

## Audit and Logging

### What to Log

```
✓ Session start/end times
✓ Tools used (without sensitive parameters)
✓ Files accessed (names, not contents)
✓ Commands executed (sanitized)
✓ Model and provider used
✓ Token usage
```

### What NOT to Log

```
✗ API keys or tokens
✗ Passwords or secrets
✗ Full file contents with sensitive data
✗ Personal information
✗ Internal URLs or IPs
```

### Audit Hook Example

```python
# hooks/audit.py
import json
from datetime import datetime

def audit_log(event_type: str, details: dict):
    """Log events without sensitive data"""
    sanitized = {
        "timestamp": datetime.utcnow().isoformat(),
        "event": event_type,
        "tool": details.get("tool"),
        "path": details.get("path"),
        # Don't log: contents, secrets, full commands
    }
    
    with open("audit.log", "a") as f:
        f.write(json.dumps(sanitized) + "\n")
```

---

## Incident Response

### If Secrets Are Exposed

**Immediate actions:**

1. **Revoke the compromised credential**
   - Regenerate API key in provider dashboard
   - Rotate passwords
   - Invalidate tokens

2. **Assess exposure**
   - Was it in a prompt? (Logged by provider)
   - Was it committed? (In git history)
   - Was it in CI logs? (Publicly visible?)

3. **Remove from history**
   ```bash
   # If committed to git
   git filter-branch --force --index-filter \
     "git rm --cached --ignore-unmatch path/to/secret" \
     --prune-empty --tag-name-filter cat -- --all
   
   # Force push (coordinate with team)
   git push --force --all
   ```

4. **Monitor for abuse**
   - Check provider usage logs
   - Monitor for unauthorized access
   - Set up alerts

5. **Document and learn**
   - Record what happened
   - Update security procedures
   - Add preventive measures

---

## Security Resources

### Secret Scanning Tools

| Tool | Purpose |
|------|---------|
| **gitleaks** | Scan git history for secrets |
| **trufflehog** | Find secrets in repositories |
| **git-secrets** | Prevent commits with secrets |
| **detect-secrets** | Baseline-based secret detection |

### Pre-commit Hook Setup

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks:
      - id: gitleaks

  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.4.0
    hooks:
      - id: detect-secrets
        args: ['--baseline', '.secrets.baseline']
```

### Security Documentation

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [CWE Top 25](https://cwe.mitre.org/top25/)
- Provider security documentation

---

## Quick Security Reference

```
┌─────────────────────────────────────────────────────────────────────┐
│                    SECURITY QUICK REFERENCE                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  GOLDEN RULES                                                       │
│  ────────────                                                       │
│  1. Never put secrets in prompts                                    │
│  2. Always use environment variables                                │
│  3. Review generated code before running                            │
│  4. Restrict agent access to sensitive paths                        │
│  5. Use ask mode for Shell commands                                 │
│                                                                     │
│  DENY LIST ESSENTIALS                                               │
│  ────────────────────                                               │
│  .env, .env.*, *.pem, *.key, secrets/, .ssh/                       │
│                                                                     │
│  RED FLAGS IN GENERATED CODE                                        │
│  ──────────────────────────                                         │
│  • Hardcoded credentials                                            │
│  • eval() or exec() with user input                                │
│  • SQL string concatenation                                         │
│  • shell=True in subprocess                                         │
│  • Unvalidated file paths                                           │
│                                                                     │
│  IF SECRETS EXPOSED                                                 │
│  ─────────────────                                                  │
│  1. Revoke immediately                                              │
│  2. Rotate credentials                                              │
│  3. Audit for abuse                                                 │
│  4. Clean git history if committed                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```
