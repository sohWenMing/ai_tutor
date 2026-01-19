# Module 17: Advanced Patterns

> *"The true measure of mastery is not what you can do with a tool, but how you adapt it to your unique challenges."*

**Duration:** 4-5 hours  
**Type:** Advanced  
**Prerequisites:** All previous modules

---

## Overview

You've mastered the fundamentals and intermediate features of agentic coding. This final core module explores advanced patterns for enterprise deployments, team workflows, scaling, and pushing the boundaries of what's possible with AI coding tools.

These patterns represent the cutting edge of how professional teams are integrating AI into their development workflows. Not all patterns will apply to every situation, but understanding them prepares you for the most demanding use cases.

This module is about taking everything you've learned and applying it at scale, with teams, and in complex enterprise environments.

**What you will learn:**
- Enterprise deployment considerations
- Team workflows and shared configurations
- Network and proxy configuration for complex environments
- Scaling patterns for high-volume usage
- Custom tool creation for specialized needs
- Advanced protocol integrations (LSP, ACP)

---

## Table of Contents

- [Part 1: Enterprise Deployment](#part-1-enterprise-deployment)
- [Part 2: Team Workflows](#part-2-team-workflows)
- [Part 3: Network Configuration](#part-3-network-configuration)
- [Part 4: Scaling Patterns](#part-4-scaling-patterns)
- [Part 5: Custom Tool Development](#part-5-custom-tool-development)
- [Part 6: Advanced Integrations](#part-6-advanced-integrations)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Enterprise Deployment

### Enterprise Requirements

```
┌─────────────────────────────────────────────────────────────────┐
│              ENTERPRISE DEPLOYMENT REQUIREMENTS                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SECURITY                                                       │
│  ├── Single Sign-On (SSO/SAML/OIDC)                            │
│  ├── Role-Based Access Control (RBAC)                          │
│  ├── Audit logging and compliance                               │
│  ├── Data residency requirements                                │
│  └── Secret management integration                              │
│                                                                  │
│  COMPLIANCE                                                     │
│  ├── SOC 2 Type II                                             │
│  ├── HIPAA (for healthcare)                                     │
│  ├── PCI-DSS (for payment)                                     │
│  ├── GDPR (for EU data)                                        │
│  └── Industry-specific regulations                              │
│                                                                  │
│  OPERATIONS                                                     │
│  ├── Centralized configuration management                       │
│  ├── Usage monitoring and analytics                             │
│  ├── Cost allocation and chargeback                             │
│  ├── SLA and support agreements                                 │
│  └── Disaster recovery planning                                 │
│                                                                  │
│  INTEGRATION                                                    │
│  ├── VPC deployment options                                     │
│  ├── Private link connectivity                                  │
│  ├── Internal tooling integration                               │
│  └── CI/CD pipeline integration                                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Enterprise Provider Options

| Provider | Deployment | Key Features |
|----------|------------|--------------|
| **AWS Bedrock** | AWS VPC | IAM, CloudTrail, PrivateLink |
| **Azure OpenAI** | Azure | Azure AD, compliance certs |
| **Google Vertex AI** | GCP | IAM, VPC-SC, CMEK |
| **Anthropic Enterprise** | API + contracts | SSO, dedicated support |
| **Self-Hosted** | On-premise | Complete control |

### Enterprise Configuration Example

```json
// enterprise-opencode.json
{
  "enterprise": {
    "enabled": true,
    "organization": "acme-corp",
    
    "authentication": {
      "provider": "okta",
      "ssoUrl": "https://acme.okta.com/app/opencode",
      "clientId": "xxxxx"
    },
    
    "provider": "bedrock",
    "bedrock": {
      "region": "us-east-1",
      "roleArn": "arn:aws:iam::123456789:role/OpenCodeRole",
      "vpcEndpoint": "vpce-xxx"
    },
    
    "audit": {
      "enabled": true,
      "destination": "cloudwatch",
      "logGroup": "/opencode/audit",
      "includePrompts": false,
      "retentionDays": 365
    },
    
    "policies": {
      "allowedModels": ["claude-sonnet", "claude-haiku"],
      "maxTokensPerRequest": 50000,
      "requireApprovalFor": ["Write", "Shell"],
      "blockedPaths": ["/etc", "/var", "~/.ssh"]
    },
    
    "costAllocation": {
      "enabled": true,
      "tagKey": "CostCenter",
      "defaultTag": "Engineering"
    }
  }
}
```

### SSO Integration

**SAML Configuration:**
```json
{
  "authentication": {
    "type": "saml",
    "idpMetadataUrl": "https://idp.company.com/metadata.xml",
    "entityId": "opencode-production",
    "assertionConsumerService": "https://opencode.company.com/auth/saml/callback",
    "attributeMapping": {
      "email": "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress",
      "groups": "http://schemas.xmlsoap.org/claims/Group"
    }
  }
}
```

**OIDC Configuration:**
```json
{
  "authentication": {
    "type": "oidc",
    "issuer": "https://auth.company.com",
    "clientId": "opencode-client",
    "clientSecret": "${OIDC_CLIENT_SECRET}",
    "scopes": ["openid", "email", "groups"]
  }
}
```

### Audit Logging

```json
{
  "audit": {
    "enabled": true,
    "events": [
      "session.start",
      "session.end",
      "tool.execute",
      "file.write",
      "shell.execute",
      "model.change",
      "error"
    ],
    "format": "json",
    "destination": {
      "type": "siem",
      "endpoint": "https://siem.company.com/api/logs",
      "apiKey": "${SIEM_API_KEY}"
    }
  }
}
```

---

## Part 2: Team Workflows

### Shared Configuration

```
┌─────────────────────────────────────────────────────────────────┐
│              TEAM CONFIGURATION HIERARCHY                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Organization Level (managed by IT/Platform)                    │
│  └── /etc/opencode/organization.json                           │
│      ├── Approved providers                                     │
│      ├── Security policies                                      │
│      ├── Cost limits                                            │
│      └── Required tools/plugins                                 │
│                                                                  │
│  Team Level (managed by team leads)                             │
│  └── team-opencode.json (in shared repo)                       │
│      ├── Team-specific agents                                   │
│      ├── Shared skills                                          │
│      ├── Common hooks                                           │
│      └── Project templates                                      │
│                                                                  │
│  Project Level (managed by project owners)                      │
│  └── ./opencode.json                                           │
│      ├── Project-specific config                                │
│      ├── AGENTS.md rules                                        │
│      └── Custom commands                                        │
│                                                                  │
│  User Level (individual preferences)                            │
│  └── ~/.config/opencode/config.json                            │
│      ├── Personal preferences                                   │
│      ├── Local model settings                                   │
│      └── UI customization                                       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Team Configuration Repository

```
team-config/
├── README.md
├── opencode/
│   ├── config.json          # Base team config
│   ├── agents/
│   │   ├── code-reviewer.yaml
│   │   ├── test-generator.yaml
│   │   └── doc-writer.yaml
│   ├── skills/
│   │   ├── team-style-guide.md
│   │   └── architecture-patterns.md
│   ├── hooks/
│   │   ├── pre-commit.sh
│   │   └── post-write.sh
│   └── templates/
│       ├── new-service/
│       └── new-feature/
└── docs/
    └── ai-workflow-guide.md
```

### Shared AGENTS.md Template

```markdown
# Team Project Standards

## Code Style
- Follow TypeScript strict mode
- Use functional components in React
- Prefer composition over inheritance
- Maximum function length: 50 lines
- Required test coverage: 80%

## Architecture
- Services communicate via REST APIs
- Use repository pattern for data access
- All configuration via environment variables
- Secrets in AWS Secrets Manager

## Git Workflow
- Branch naming: feature/TICKET-description
- Commit format: type(scope): description
- PR requires 2 approvals
- CI must pass before merge

## AI Guidelines
- Do not commit generated code without review
- Test generation requires human verification
- Security-sensitive code needs security team review
```

### Team Onboarding Script

```bash
#!/bin/bash
# setup-team-config.sh

echo "Setting up team AI configuration..."

# Clone team config
git clone git@github.com:company/team-config.git ~/.team-config

# Link team configuration
mkdir -p ~/.config/opencode
ln -s ~/.team-config/opencode/config.json ~/.config/opencode/team.json

# Install team plugins
opencode plugins install @company/style-plugin
opencode plugins install @company/security-plugin

# Import team agents
cp -r ~/.team-config/opencode/agents ~/.config/opencode/

# Set up hooks
cp ~/.team-config/opencode/hooks/* ~/.config/opencode/hooks/

echo "Team configuration complete!"
echo "Run 'opencode' to start with team settings."
```

### Collaborative Sessions

**Session Sharing:**
```
> /share
Session shared. Link: https://opencode.ai/share/abc123
Anyone with link can view (read-only) for 24 hours.

> /share --collaborative
Collaborative session started.
Link: https://opencode.ai/collab/xyz789
Team members can join and interact.
```

**Session Recording:**
```json
{
  "recording": {
    "enabled": true,
    "format": "json",
    "output": "./recordings/",
    "includePrompts": true,
    "includeResponses": true,
    "retention": "30d"
  }
}
```

---

## Part 3: Network Configuration

### Complex Network Environments

```
┌─────────────────────────────────────────────────────────────────┐
│              ENTERPRISE NETWORK TOPOLOGY                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Developer Workstation                                          │
│       │                                                          │
│       ├──▶ Corporate Proxy ──▶ Internet ──▶ Cloud APIs          │
│       │                                                          │
│       ├──▶ VPN ──▶ Private Cloud (Bedrock, Vertex)             │
│       │                                                          │
│       └──▶ Direct ──▶ Local Models (Ollama)                     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Proxy Configuration

**Full Proxy Setup:**
```json
{
  "network": {
    "proxy": {
      "http": "http://proxy.company.com:8080",
      "https": "http://proxy.company.com:8080",
      "noProxy": [
        "localhost",
        "127.0.0.1",
        "*.internal.company.com",
        "10.0.0.0/8"
      ]
    },
    "ssl": {
      "caBundle": "/etc/ssl/certs/company-ca-bundle.crt",
      "rejectUnauthorized": true
    }
  }
}
```

**PAC File Support:**
```json
{
  "network": {
    "proxy": {
      "pacUrl": "http://proxy.company.com/proxy.pac"
    }
  }
}
```

### VPN and Split Tunnel

```json
{
  "network": {
    "routing": {
      "anthropic.com": "vpn",
      "api.openai.com": "direct",
      "localhost": "direct"
    }
  }
}
```

### Private Endpoints

**AWS PrivateLink:**
```json
{
  "bedrock": {
    "endpoint": "https://vpce-xxx.bedrock-runtime.us-east-1.vpce.amazonaws.com",
    "region": "us-east-1"
  }
}
```

**Azure Private Endpoint:**
```json
{
  "azure": {
    "endpoint": "https://my-openai.privatelink.openai.azure.com",
    "apiVersion": "2024-02-01"
  }
}
```

---

## Part 4: Scaling Patterns

### High-Volume Usage Patterns

```
┌─────────────────────────────────────────────────────────────────┐
│              SCALING PATTERNS                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  PATTERN 1: Request Queuing                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Requests ──▶ Queue ──▶ Workers ──▶ Provider APIs       │   │
│  │              (Redis)    (N instances)                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│  Use for: CI/CD, batch processing, rate limit management        │
│                                                                  │
│  PATTERN 2: Provider Load Balancing                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Request ──▶ Load Balancer ──▶ Provider A               │   │
│  │                            ──▶ Provider B               │   │
│  │                            ──▶ Provider C               │   │
│  └─────────────────────────────────────────────────────────┘   │
│  Use for: High availability, rate limit distribution            │
│                                                                  │
│  PATTERN 3: Caching Layer                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Request ──▶ Cache Check ──▶ Hit? Return cached         │   │
│  │                          ──▶ Miss? Query provider       │   │
│  └─────────────────────────────────────────────────────────┘   │
│  Use for: Repeated queries, documentation, analysis             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Request Queue Implementation

```typescript
// queue-service.ts
import { Queue, Worker } from 'bullmq';
import { OpenCode } from '@opencode/sdk';

const queue = new Queue('ai-requests', {
  connection: { host: 'redis', port: 6379 }
});

const worker = new Worker('ai-requests', async (job) => {
  const client = new OpenCode();
  
  const result = await client.run({
    prompt: job.data.prompt,
    model: job.data.model,
    timeout: job.data.timeout || 60000
  });
  
  return result;
}, {
  connection: { host: 'redis', port: 6379 },
  concurrency: 5,  // Parallel workers
  limiter: {
    max: 50,       // Max requests
    duration: 60000 // Per minute
  }
});

// Add job to queue
await queue.add('code-review', {
  prompt: 'Review this PR...',
  model: 'claude-sonnet'
});
```

### Provider Failover

```json
{
  "providers": {
    "primary": {
      "name": "anthropic",
      "priority": 1
    },
    "secondary": {
      "name": "openai",
      "priority": 2
    },
    "fallback": {
      "name": "ollama",
      "priority": 3
    }
  },
  "failover": {
    "enabled": true,
    "maxRetries": 3,
    "retryDelay": 1000,
    "conditions": [
      "rate_limit",
      "service_unavailable",
      "timeout"
    ]
  }
}
```

### Caching Strategy

```typescript
// caching-middleware.ts
import { createHash } from 'crypto';
import { Redis } from 'ioredis';

const redis = new Redis();
const TTL = 3600; // 1 hour

function cacheKey(prompt: string, model: string): string {
  return `ai:${model}:${createHash('sha256').update(prompt).digest('hex')}`;
}

async function cachedQuery(prompt: string, model: string): Promise<string> {
  const key = cacheKey(prompt, model);
  
  // Check cache
  const cached = await redis.get(key);
  if (cached) {
    return JSON.parse(cached);
  }
  
  // Query provider
  const result = await client.run({ prompt, model });
  
  // Cache result
  await redis.setex(key, TTL, JSON.stringify(result));
  
  return result;
}
```

---

## Part 5: Custom Tool Development

### When to Build Custom Tools

```
┌─────────────────────────────────────────────────────────────────┐
│              CUSTOM TOOL DECISION                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  BUILD CUSTOM TOOL WHEN:                                        │
│  • Internal API integration needed                              │
│  • Proprietary data source access                               │
│  • Specialized operation required                               │
│  • Security-controlled access needed                            │
│  • No existing tool/MCP server available                        │
│                                                                  │
│  USE EXISTING SOLUTIONS WHEN:                                   │
│  • MCP server exists for use case                               │
│  • Plugin provides needed functionality                         │
│  • Built-in tool can be configured                              │
│  • Shell commands suffice                                       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Custom Tool Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    CUSTOM TOOL STRUCTURE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    TOOL DEFINITION                       │   │
│  │  • Name and description                                  │   │
│  │  • Input schema (JSON Schema)                            │   │
│  │  • Output format                                         │   │
│  │  • Permissions required                                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           │                                      │
│                           ▼                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  TOOL IMPLEMENTATION                     │   │
│  │  • Validate inputs                                       │   │
│  │  • Execute logic                                         │   │
│  │  • Handle errors                                         │   │
│  │  • Return structured output                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           │                                      │
│                           ▼                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    TOOL REGISTRATION                     │   │
│  │  • Register with OpenCode                                │   │
│  │  • Configure permissions                                 │   │
│  │  • Set up logging                                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Custom Tool Implementation

```typescript
// custom-tools/internal-api.ts
import { Tool, ToolInput, ToolOutput } from '@opencode/sdk';

export const internalApiTool: Tool = {
  name: 'internal_api',
  description: 'Query internal company APIs',
  
  inputSchema: {
    type: 'object',
    properties: {
      endpoint: {
        type: 'string',
        description: 'API endpoint path',
        enum: ['/users', '/projects', '/deployments']
      },
      method: {
        type: 'string',
        enum: ['GET', 'POST'],
        default: 'GET'
      },
      params: {
        type: 'object',
        description: 'Query parameters or request body'
      }
    },
    required: ['endpoint']
  },
  
  async execute(input: ToolInput): Promise<ToolOutput> {
    const { endpoint, method = 'GET', params } = input;
    
    // Validate endpoint is allowed
    const allowedEndpoints = ['/users', '/projects', '/deployments'];
    if (!allowedEndpoints.includes(endpoint)) {
      throw new Error(`Endpoint not allowed: ${endpoint}`);
    }
    
    // Make API request
    const response = await fetch(`https://api.internal.company.com${endpoint}`, {
      method,
      headers: {
        'Authorization': `Bearer ${process.env.INTERNAL_API_TOKEN}`,
        'Content-Type': 'application/json'
      },
      body: method === 'POST' ? JSON.stringify(params) : undefined
    });
    
    if (!response.ok) {
      throw new Error(`API error: ${response.status}`);
    }
    
    const data = await response.json();
    
    return {
      success: true,
      data: JSON.stringify(data, null, 2)
    };
  }
};
```

### Registering Custom Tools

```json
// opencode.json
{
  "customTools": {
    "internal_api": {
      "module": "./custom-tools/internal-api.js",
      "permissions": {
        "network": ["api.internal.company.com"]
      }
    },
    "database_query": {
      "module": "./custom-tools/database.js",
      "permissions": {
        "database": ["read"]
      }
    }
  }
}
```

---

## Part 6: Advanced Integrations

### Language Server Protocol (LSP) Integration

```
┌─────────────────────────────────────────────────────────────────┐
│                    LSP INTEGRATION                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  AI Agent ◀──▶ LSP Server ◀──▶ Code Analysis                   │
│                                                                  │
│  CAPABILITIES:                                                  │
│  • Real-time type information                                   │
│  • Symbol definitions and references                            │
│  • Diagnostics and errors                                       │
│  • Completions and suggestions                                  │
│  • Refactoring operations                                       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**LSP Configuration:**
```json
{
  "lsp": {
    "enabled": true,
    "servers": {
      "typescript": {
        "command": "typescript-language-server",
        "args": ["--stdio"],
        "filetypes": ["typescript", "javascript"]
      },
      "python": {
        "command": "pylsp",
        "filetypes": ["python"]
      },
      "rust": {
        "command": "rust-analyzer",
        "filetypes": ["rust"]
      }
    }
  }
}
```

### Agent Communication Protocol (ACP)

ACP enables agents to communicate with each other:

```
┌─────────────────────────────────────────────────────────────────┐
│                    ACP ARCHITECTURE                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐     ACP      ┌──────────────┐                │
│  │   Agent A    │ ◀─────────▶ │   Agent B    │                │
│  │  (Planning)  │              │  (Coding)    │                │
│  └──────────────┘              └──────────────┘                │
│         │                             │                         │
│         └────────────┬────────────────┘                         │
│                      │                                          │
│                      ▼                                          │
│              ┌──────────────┐                                   │
│              │   Agent C    │                                   │
│              │  (Review)    │                                   │
│              └──────────────┘                                   │
│                                                                  │
│  MESSAGES:                                                      │
│  • Task delegation                                              │
│  • Status updates                                               │
│  • Results sharing                                              │
│  • Coordination signals                                         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**ACP Configuration:**
```json
{
  "acp": {
    "enabled": true,
    "agents": {
      "planner": {
        "endpoint": "http://localhost:8001",
        "capabilities": ["planning", "decomposition"]
      },
      "coder": {
        "endpoint": "http://localhost:8002",
        "capabilities": ["coding", "testing"]
      },
      "reviewer": {
        "endpoint": "http://localhost:8003",
        "capabilities": ["review", "security"]
      }
    }
  }
}
```

### Multi-Agent Orchestration

```typescript
// multi-agent-workflow.ts
import { Orchestrator, Agent } from '@opencode/sdk';

const orchestrator = new Orchestrator({
  agents: {
    architect: new Agent({ role: 'architect', model: 'claude-4' }),
    developer: new Agent({ role: 'developer', model: 'claude-sonnet' }),
    tester: new Agent({ role: 'tester', model: 'claude-sonnet' }),
    reviewer: new Agent({ role: 'reviewer', model: 'claude-sonnet' })
  }
});

async function buildFeature(spec: string) {
  // 1. Architect designs the solution
  const design = await orchestrator.delegate('architect', {
    task: 'design',
    input: spec
  });
  
  // 2. Developer implements (can be parallelized)
  const implementations = await Promise.all(
    design.components.map(component =>
      orchestrator.delegate('developer', {
        task: 'implement',
        input: component
      })
    )
  );
  
  // 3. Tester writes and runs tests
  const tests = await orchestrator.delegate('tester', {
    task: 'test',
    input: implementations
  });
  
  // 4. Reviewer checks everything
  const review = await orchestrator.delegate('reviewer', {
    task: 'review',
    input: { implementations, tests }
  });
  
  return { design, implementations, tests, review };
}
```

---

## Exercises

### Exercise 17.1: Enterprise Configuration

Design an enterprise deployment configuration.

**Requirements:**
1. Configure SSO with SAML
2. Set up AWS Bedrock as provider
3. Configure audit logging
4. Set up cost allocation tags
5. Define security policies

### Exercise 17.2: Team Workflow

Create a team configuration repository.

**Requirements:**
1. Create shared configuration files
2. Build team-specific agents
3. Create shared skills and hooks
4. Write onboarding documentation
5. Test with multiple "team members"

### Exercise 17.3: Scaling Setup

Implement a scaling pattern for high-volume usage.

**Requirements:**
1. Set up a request queue
2. Implement provider failover
3. Add caching layer
4. Configure rate limiting
5. Monitor throughput

### Exercise 17.4: Custom Tool

Build a custom tool for an internal service.

**Requirements:**
1. Define tool schema
2. Implement execution logic
3. Add proper error handling
4. Register with OpenCode
5. Test with various inputs

### Exercise 17.5: LSP Integration

Set up LSP integration for your language.

**Requirements:**
1. Install language server
2. Configure in OpenCode
3. Test type information access
4. Use for enhanced code analysis
5. Document the setup

### Exercise 17.6: Multi-Agent Workflow

Design a multi-agent development workflow.

**Requirements:**
1. Define agent roles
2. Create coordination protocol
3. Implement delegation logic
4. Handle failures gracefully
5. Measure end-to-end effectiveness

---

## Knowledge Check

Answer these questions to confirm your understanding:

1. What are the key security requirements for enterprise AI deployments?

2. How do you implement SSO integration for an AI coding tool?

3. What is the configuration hierarchy for team workflows and why does it matter?

4. How would you configure proxy settings for a complex corporate network?

5. What are the main scaling patterns for high-volume AI usage?

6. When should you build a custom tool vs use existing solutions?

7. What is LSP integration and what capabilities does it provide?

8. What is ACP and how does it enable multi-agent workflows?

9. How do you implement provider failover for high availability?

10. What audit logging considerations are important for compliance?

---

## Platform Comparison

| Concept | Claude Code | OpenCode | Notes |
|---------|-------------|----------|-------|
| Enterprise features | Enterprise tier | Enterprise config | Both offer enterprise |
| SSO | Supported | Supported | Configuration differs |
| Custom tools | Limited | Full support | OpenCode advantage |
| LSP integration | Limited | Full support | OpenCode advantage |
| ACP | Not available | Supported | OpenCode unique |
| Multi-agent | Sub-agents | Full orchestration | Different approaches |
| Team config | CLAUDE.md | opencode.json | Different formats |

---

## Quick Reference

### Enterprise Config Template

```json
{
  "enterprise": {
    "authentication": { "provider": "saml" },
    "audit": { "enabled": true },
    "policies": { "maxTokens": 100000 }
  }
}
```

### Network Config Template

```json
{
  "network": {
    "proxy": { "https": "http://proxy:8080" },
    "ssl": { "caBundle": "/path/to/ca.crt" }
  }
}
```

### Custom Tool Template

```typescript
const tool: Tool = {
  name: 'tool_name',
  description: 'Description',
  inputSchema: { /* JSON Schema */ },
  execute: async (input) => { /* Logic */ }
};
```

### Scaling Patterns

| Pattern | Use Case |
|---------|----------|
| Request Queue | Rate limit management |
| Load Balancing | High availability |
| Caching | Repeated queries |
| Failover | Provider redundancy |

---

## Summary

In this module, you learned:

- **Enterprise deployment**: Security, compliance, SSO, and audit requirements
- **Team workflows**: Shared configurations, collaborative sessions, onboarding
- **Network configuration**: Proxy, VPN, private endpoints
- **Scaling patterns**: Queuing, load balancing, caching, failover
- **Custom tools**: When and how to build specialized tools
- **Advanced integrations**: LSP, ACP, multi-agent orchestration

These advanced patterns prepare you for the most demanding enterprise and team scenarios.

---

## Next Steps

Congratulations on completing the core curriculum! You now have the knowledge to use AI coding tools effectively in any context.

For continued learning, explore:
- [Bonus: Neovim Integration](../bonus-neovim/README.md)
- [Bonus: Local LLM Independence](../bonus-local-llm/README.md)
- [Capstone Project](../project/README.md)

---

## Further Reading

- OpenCode Enterprise: https://opencode.ai/docs/enterprise/
- OpenCode Custom Tools: https://opencode.ai/docs/custom-tools/
- OpenCode LSP Integration: https://opencode.ai/docs/lsp/
- OpenCode ACP: https://opencode.ai/docs/acp/
- Claude Code Enterprise: Contact Anthropic
- AWS Bedrock: https://aws.amazon.com/bedrock/
- Azure OpenAI: https://azure.microsoft.com/products/ai-services/openai-service
