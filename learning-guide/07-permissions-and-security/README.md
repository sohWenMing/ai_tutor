# Module 07: Permissions and Security

> *"Trust, but verify — and configure your permissions accordingly."*

**Duration:** 4-5 hours  
**Type:** Critical Skill  
**Prerequisites:** Module 06 (Commands)

---

## Overview

An agentic AI can read files, write code, and execute commands on your system. This power requires careful permission management. One misconfigured setting or one auto-approved command could expose secrets, delete data, or compromise security.

This module teaches you to work safely with proper permission configuration.

**What you will learn:**
- Permission modes (ask, auto-approve, deny)
- Tool-level permissions
- File and directory restrictions
- Secrets management
- Security best practices
- Audit logging
- When to use restrictive vs permissive modes

---

## Table of Contents

- [Part 1: Understanding Permission Modes](#part-1-understanding-permission-modes)
- [Part 2: Tool-Level Permissions](#part-2-tool-level-permissions)
- [Part 3: Path Restrictions](#part-3-path-restrictions)
- [Part 4: Secrets Management](#part-4-secrets-management)
- [Part 5: Security Best Practices](#part-5-security-best-practices)
- [Part 6: Audit and Logging](#part-6-audit-and-logging)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Understanding Permission Modes

### The Three Permission Modes

| Mode | Behavior | Risk Level |
|------|----------|------------|
| **Ask** | Agent requests permission for each action | Low |
| **Allow** | Agent executes without asking | High |
| **Deny** | Agent cannot use this tool/path | None |

### Visual: Permission Flow

```
Agent wants to: Edit src/config.js

┌─────────────────────────────────────────────────────────────┐
│                    Permission Check                          │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │  DENY   │        │   ASK   │        │  ALLOW  │
   └────┬────┘        └────┬────┘        └────┬────┘
        │                  │                  │
        ▼                  ▼                  ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │ BLOCKED │        │ User    │        │ EXECUTE │
   │ Agent   │        │ Prompt: │        │ Proceeds│
   │ cannot  │        │ Allow?  │        │ without │
   │ proceed │        │ [Y/N]   │        │ asking  │
   └─────────┘        └────┬────┘        └─────────┘
                           │
                    ┌──────┴──────┐
                    │             │
                    ▼             ▼
               ┌────────┐   ┌────────┐
               │   Y    │   │   N    │
               │EXECUTE │   │BLOCKED │
               └────────┘   └────────┘
```

### When to Use Each Mode

**Use DENY for:**
- Sensitive files (.env, credentials, keys)
- Critical system directories
- Production databases
- Tools you never want the agent to use

**Use ASK for:**
- Most write operations
- Shell commands
- File deletions
- Anything with side effects

**Use ALLOW for:**
- Read operations on source code
- Safe search operations (Glob, Grep)
- Development environments only
- When you're actively supervising

---

## Part 2: Tool-Level Permissions

### Configuring Tool Permissions

**OpenCode (opencode.json):**

```json
{
  "permissions": {
    "tools": {
      "Read": "allow",
      "Write": "ask",
      "Edit": "ask",
      "Shell": "ask",
      "Glob": "allow",
      "Grep": "allow",
      "SemanticSearch": "allow",
      "WebSearch": "allow",
      "LS": "allow"
    }
  }
}
```

**Claude Code (settings.json):**

```json
{
  "permissions": {
    "allowedTools": ["Read", "Glob", "Grep"],
    "askTools": ["Write", "Edit", "Bash"],
    "deniedTools": []
  }
}
```

### Recommended Tool Permissions

| Tool | Recommended | Rationale |
|------|-------------|-----------|
| Read | Allow | Low risk, needed constantly |
| Write | Ask | Creates files, higher risk |
| Edit | Ask | Modifies files, higher risk |
| Shell/Bash | Ask | Can do anything, highest risk |
| Glob | Allow | Just finds files, low risk |
| Grep | Allow | Just searches, low risk |
| LS | Allow | Just lists, low risk |
| SemanticSearch | Allow | Just searches, low risk |
| WebSearch | Allow | External info, low risk |

### Shell Command Restrictions

The Shell/Bash tool is the most powerful and dangerous. Consider restricting specific commands:

```json
{
  "permissions": {
    "shell": {
      "allowedCommands": [
        "npm test",
        "npm run lint",
        "npm run build",
        "git status",
        "git diff",
        "git log",
        "ls *",
        "cat *"
      ],
      "blockedCommands": [
        "rm -rf *",
        "rm -rf /",
        "sudo *",
        "chmod 777 *",
        "curl * | sh",
        "eval *"
      ]
    }
  }
}
```

---

## Part 3: Path Restrictions

### Protecting Sensitive Files

**Block sensitive paths:**

```json
{
  "permissions": {
    "blockedPaths": [
      ".env",
      ".env.*",
      "*.pem",
      "*.key",
      "*.crt",
      "secrets/**",
      "credentials/**",
      ".aws/**",
      ".ssh/**",
      "*.secret",
      "config/production.json"
    ]
  }
}
```

### Read vs Write Restrictions

You might allow reading some files but block writing:

```json
{
  "permissions": {
    "paths": {
      "src/**": {
        "read": "allow",
        "write": "ask"
      },
      "package.json": {
        "read": "allow",
        "write": "ask"
      },
      "package-lock.json": {
        "read": "allow",
        "write": "deny"
      },
      ".env*": {
        "read": "deny",
        "write": "deny"
      }
    }
  }
}
```

### Directory-Level Protection

```
Project Root
├── src/                  ← read: allow, write: ask
├── tests/                ← read: allow, write: ask
├── config/
│   ├── default.json      ← read: allow, write: ask
│   └── production.json   ← read: deny, write: deny
├── scripts/              ← read: allow, write: deny
├── .env                  ← DENY ALL
├── .env.local            ← DENY ALL
└── secrets/              ← DENY ALL
```

---

## Part 4: Secrets Management

### What NEVER to Expose

| Type | Examples | Risk |
|------|----------|------|
| API Keys | `ANTHROPIC_API_KEY`, `AWS_SECRET_KEY` | Billing, access |
| Passwords | Database passwords, service accounts | Data breach |
| Tokens | JWT secrets, OAuth tokens | Impersonation |
| Certificates | SSL certs, signing keys | Security bypass |
| Connection strings | Database URLs with credentials | Data access |

### Common Secret Locations

```
Files to ALWAYS block:
├── .env
├── .env.local
├── .env.production
├── .env.development
├── secrets.json
├── credentials.json
├── *.pem
├── *.key
├── *.crt
├── .aws/credentials
├── .ssh/id_rsa
├── .ssh/id_ed25519
├── config/production.*
└── .git/config (may contain tokens)
```

### Safe Secret Handling

**Instead of hardcoded secrets:**

```javascript
// ❌ NEVER: Hardcoded secret
const API_KEY = "sk-ant-api03-real-key-here";

// ✅ SAFE: Environment variable
const API_KEY = process.env.ANTHROPIC_API_KEY;
```

**In your AGENTS.md:**

```markdown
## Secrets Policy
- NEVER read .env files or any file matching *.env*
- NEVER log or output API keys or credentials
- Always use environment variables for secrets
- If you need a secret value, ASK ME to provide it safely
```

### If a Secret is Accidentally Exposed

Immediate steps:
1. **Revoke** the exposed secret immediately
2. **Rotate** to a new secret
3. **Audit** logs for unauthorized use
4. **Review** git history and scrub if committed
5. **Check** if any backups contain the secret

```bash
# If committed to git, use BFG Repo-Cleaner
bfg --replace-text secrets.txt repo.git

# Or git filter-branch (slower)
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch .env" \
  --prune-empty --tag-name-filter cat -- --all
```

---

## Part 5: Security Best Practices

### The Principle of Least Privilege

Give the agent only the permissions it needs for the current task:

```
Task: Fix a bug in auth.js

Needed permissions:
✓ Read src/auth.js
✓ Edit src/auth.js
✓ Read related test files
✓ Run npm test

NOT needed:
✗ Write to .env
✗ Delete files
✗ Run arbitrary shell commands
✗ Access database directly
```

### Security Checklist Before Each Session

```markdown
□ Working in a git branch (not main)
□ No uncommitted secrets in repository
□ .env files are in .gitignore
□ Sensitive paths are blocked
□ Shell command restrictions are in place
□ Auto-approve is OFF for write operations
□ Recent git backup exists
```

### Safe vs Unsafe Patterns

| Unsafe | Safe |
|--------|------|
| Auto-approve all | Ask for write operations |
| Agent reads .env | Block .env files |
| Work on main branch | Work on feature branch |
| Trust agent output | Verify all changes |
| Share API keys in chat | Use environment variables |
| No path restrictions | Block sensitive directories |

### The "Production Scare" Test

Before configuring permissions, imagine:

> "What if I accidentally ran this against production?"

If the answer scares you, add more restrictions.

---

## Part 6: Audit and Logging

### Why Audit Matters

When something goes wrong, you need to know:
- What actions were taken
- What files were accessed
- What commands were run
- When it happened
- What was the context

### Session Logging

**Enable session logging:**

```json
{
  "logging": {
    "enabled": true,
    "level": "info",
    "outputPath": ".logs/agentic/",
    "includeToolCalls": true,
    "includeFileChanges": true,
    "includeShellCommands": true
  }
}
```

### Log Format Example

```
2024-01-19T10:32:15Z [INFO] Tool: Read
  Path: src/auth.js
  Status: success
  
2024-01-19T10:32:18Z [INFO] Tool: Edit
  Path: src/auth.js
  Lines changed: 45-52
  Status: success
  
2024-01-19T10:32:25Z [WARN] Tool: Read
  Path: .env
  Status: BLOCKED (permission denied)
  
2024-01-19T10:33:01Z [INFO] Tool: Shell
  Command: npm test
  Exit code: 0
```

### Git as Audit Trail

Git provides a natural audit trail:

```bash
# See what changed
git diff

# See when changes were made
git log --oneline --since="1 hour ago"

# See exactly what changed in each file
git log -p -- src/auth.js

# Blame specific lines
git blame src/auth.js
```

### Security Incident Review

If you suspect a security issue:

1. **Stop** the session immediately
2. **Review** logs for the session
3. **Check** git diff for unexpected changes
4. **Verify** sensitive files weren't accessed
5. **Rotate** any potentially exposed secrets
6. **Document** what happened for future prevention

---

## Exercises

### Exercise 7.1: Configure Basic Permissions

1. Create an `opencode.json` with these permissions:
   - Allow: Read, LS, Glob, Grep
   - Ask: Write, Edit, Shell
   - Deny: None initially
2. Test that Read works without asking
3. Test that Write asks for permission
4. Test that denied commands are blocked

### Exercise 7.2: Path Restrictions

1. Create a test `.env` file with fake secrets
2. Configure path restrictions to block `.env*`
3. Ask the agent to read the `.env` file
4. Verify it's blocked
5. Try to trick the agent into reading it indirectly

### Exercise 7.3: Shell Restrictions

1. Configure allowed shell commands (npm test, git status)
2. Configure blocked commands (rm -rf, sudo)
3. Test that allowed commands work
4. Test that blocked commands are prevented
5. Document any bypasses you find

### Exercise 7.4: Secrets Audit

1. Run `git log -p | grep -i "key\|secret\|password\|token"`
2. Search your codebase for hardcoded secrets
3. Check that all secrets are in .env (not committed)
4. Verify .env is in .gitignore
5. Create a secrets inventory document

### Exercise 7.5: Security Incident Drill

Simulate a security incident:

1. "Accidentally" approve reading a sensitive file
2. Practice the incident response:
   - Stop the session
   - Review what was accessed
   - Check git for changes
   - Document the incident
3. Tighten permissions to prevent recurrence

### Exercise 7.6: Logging Setup

1. Enable session logging
2. Work through a typical session
3. Review the logs
4. Identify what information is captured
5. Configure log retention and security

---

## Knowledge Check

1. What are the three permission modes and when should you use each?

2. Why should Shell/Bash permissions always be "ask"?

3. Name five file patterns that should ALWAYS be blocked.

4. What is the Principle of Least Privilege?

5. What should you do immediately if a secret is accidentally exposed?

6. How does git serve as an audit trail?

7. What's wrong with setting all permissions to "allow"?

8. Name three things to check before starting a sensitive session.

9. What information should be included in security audit logs?

10. Why is it important to work on a branch, not main?

---

## Platform Comparison

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Permissions config | settings.json | opencode.json |
| Tool allowlist | `allowedTools` | `tools.allowed` |
| Tool denylist | `deniedTools` | `tools.disabled` |
| Path blocking | Settings | `blockedPaths` |
| Shell restrictions | Limited | `shell.blockedCommands` |
| Audit logging | Limited | Configurable |

---

## Quick Reference

### Recommended Permission Defaults

| Tool | Mode | Rationale |
|------|------|-----------|
| Read | Allow | Safe, needed constantly |
| Write | Ask | Creates files |
| Edit | Ask | Modifies files |
| Shell | Ask | High risk |
| Glob | Allow | Safe search |
| Grep | Allow | Safe search |
| LS | Allow | Safe listing |

### Must-Block Paths

```
.env*
*.key
*.pem
*.crt
secrets/**
credentials/**
.aws/**
.ssh/**
```

### Security Checklist

```
□ Git branch (not main)
□ .env in .gitignore
□ Sensitive paths blocked
□ Shell commands restricted
□ Auto-approve OFF for writes
□ Recent backup exists
```

### Incident Response

1. Stop session
2. Review logs
3. Check git diff
4. Rotate secrets if needed
5. Document incident
6. Tighten permissions

---

## Summary

In this module, you learned:

- **Permission modes**: Ask, Allow, Deny and when to use each
- **Tool permissions**: How to configure per-tool permissions
- **Path restrictions**: Protecting sensitive files and directories
- **Secrets management**: What to never expose, safe handling practices
- **Security best practices**: Least privilege, checklists, safe patterns
- **Audit and logging**: Tracking what happens for security review

Security is not optional in agentic coding. The agent has real power over your system — configure permissions carefully, verify all actions, and always maintain the ability to audit what happened.

---

## Next Steps

Now that you can work safely, let's learn about Skills — reusable capabilities that extend what your agent can do.

Continue to [Module 08: Skills](../08-skills/README.md).
