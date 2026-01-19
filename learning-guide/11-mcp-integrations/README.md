# Module 11: MCP Integrations

> *"The most powerful systems are built not in isolation, but through connections."*

**Duration:** 5-6 hours  
**Type:** Advanced Feature  
**Prerequisites:** [Module 10: Hooks and Automation](../10-hooks-and-automation/README.md)

---

## Overview

The Model Context Protocol (MCP) is an open standard that enables AI agents to securely connect to external data sources, tools, and services. Think of MCP as a universal adapter system—just as USB allows any device to connect to your computer, MCP allows any AI agent to connect to any compatible service.

This module teaches you how to leverage MCP to dramatically expand your agent's capabilities. Instead of being limited to local files and basic web searches, your agent can query databases, interact with APIs, access cloud services, and integrate with your entire development infrastructure.

Understanding MCP is crucial for building professional-grade agentic workflows that connect seamlessly with the tools and services your team already uses.

**What you will learn:**
- Understanding the MCP architecture and how it works
- Installing and configuring MCP servers
- Using popular MCP servers (filesystem, GitHub, databases, etc.)
- Creating custom MCP servers for your specific needs
- Security considerations and best practices for MCP

---

## Table of Contents

- [Part 1: Understanding MCP](#part-1-understanding-mcp)
- [Part 2: MCP Architecture](#part-2-mcp-architecture)
- [Part 3: Installing MCP Servers](#part-3-installing-mcp-servers)
- [Part 4: Popular MCP Servers](#part-4-popular-mcp-servers)
- [Part 5: Creating Custom MCP Servers](#part-5-creating-custom-mcp-servers)
- [Part 6: MCP Security and Best Practices](#part-6-mcp-security-and-best-practices)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Understanding MCP

### What is the Model Context Protocol?

MCP (Model Context Protocol) is an open protocol that standardizes how AI applications connect to external data sources and tools. It was developed by Anthropic and released as an open standard for the entire AI ecosystem.

```
┌─────────────────────────────────────────────────────────────────┐
│                    BEFORE MCP                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  AI Agent ──▶ Custom Integration ──▶ Database                   │
│          ──▶ Custom Integration ──▶ GitHub                      │
│          ──▶ Custom Integration ──▶ Slack                       │
│          ──▶ Custom Integration ──▶ Cloud APIs                  │
│                                                                  │
│  Each integration needs custom code, maintenance, and security  │
│                                                                  │
├─────────────────────────────────────────────────────────────────┤
│                    WITH MCP                                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                    ┌─────────────┐                              │
│  AI Agent ──MCP──▶ │ MCP Server  │ ──▶ Database                 │
│          ──MCP──▶ │ MCP Server  │ ──▶ GitHub                    │
│          ──MCP──▶ │ MCP Server  │ ──▶ Slack                     │
│          ──MCP──▶ │ MCP Server  │ ──▶ Cloud APIs                │
│                    └─────────────┘                              │
│                                                                  │
│  One standard protocol, plug-and-play servers                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Why MCP Matters

**1. Standardization**
Instead of every AI tool building custom integrations, MCP provides a single standard. An MCP server built for Claude Code works with OpenCode, Cursor, and any other MCP-compatible client.

**2. Security**
MCP servers run locally and manage their own authentication. Your credentials never pass through the AI model—they stay with the MCP server.

**3. Extensibility**
Need to connect to an internal service? Build an MCP server once, and it works everywhere.

**4. Capability Expansion**
MCP turns a text-based AI into a connected assistant that can:
- Query your databases
- Read and write GitHub issues
- Send Slack messages
- Access cloud services
- Interact with any API

### MCP Components

```
┌─────────────────────────────────────────────────────────────────┐
│                    MCP ECOSYSTEM                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    MCP HOST                              │   │
│  │  (Your AI coding tool: Claude Code, OpenCode, Cursor)   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           │                                      │
│                           │ MCP Protocol (JSON-RPC)             │
│                           │                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    MCP SERVERS                           │   │
│  │                                                          │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐             │   │
│  │  │Filesystem│  │  GitHub  │  │ Database │             │   │
│  │  │  Server  │  │  Server  │  │  Server  │             │   │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘             │   │
│  │       │             │             │                    │   │
│  └───────┼─────────────┼─────────────┼────────────────────┘   │
│          │             │             │                          │
│          ▼             ▼             ▼                          │
│      Local Files    GitHub API   PostgreSQL                     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

| Component | Role |
|-----------|------|
| **MCP Host** | The AI application (Claude Code, OpenCode) that connects to servers |
| **MCP Server** | A program that exposes tools and resources via MCP |
| **MCP Client** | The part of the host that communicates with servers |
| **Tools** | Actions the server can perform (query, create, update) |
| **Resources** | Data the server can provide (files, records, content) |
| **Prompts** | Pre-built prompt templates the server offers |

---

## Part 2: MCP Architecture

### The MCP Protocol

MCP uses JSON-RPC 2.0 over standard input/output (stdio) or Server-Sent Events (SSE). This means:

1. **Local execution**: Servers run on your machine
2. **Language agnostic**: Write servers in any language
3. **Stateless requests**: Each request is independent
4. **Bidirectional**: Both host and server can initiate communication

### Server Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│                    MCP SERVER LIFECYCLE                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. STARTUP                                                     │
│     └──▶ Host launches server process                           │
│     └──▶ Server sends initialization message                    │
│     └──▶ Server advertises capabilities                         │
│                                                                  │
│  2. CAPABILITY EXCHANGE                                         │
│     └──▶ Server lists available tools                           │
│     └──▶ Server lists available resources                       │
│     └──▶ Server lists available prompts                         │
│     └──▶ Host validates and registers                           │
│                                                                  │
│  3. OPERATION                                                   │
│     └──▶ Host sends tool calls                                  │
│     └──▶ Server executes and returns results                    │
│     └──▶ Host requests resources                                │
│     └──▶ Server provides data                                   │
│                                                                  │
│  4. SHUTDOWN                                                    │
│     └──▶ Host sends shutdown signal                             │
│     └──▶ Server cleans up and exits                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Tools, Resources, and Prompts

**Tools** are actions the AI can request the server to perform:

```json
{
  "name": "query_database",
  "description": "Execute a SQL query against the database",
  "inputSchema": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "The SQL query to execute"
      }
    },
    "required": ["query"]
  }
}
```

**Resources** are data sources the server exposes:

```json
{
  "uri": "db://users/schema",
  "name": "Users Table Schema",
  "description": "Schema definition for the users table",
  "mimeType": "application/json"
}
```

**Prompts** are pre-built templates:

```json
{
  "name": "analyze_slow_queries",
  "description": "Analyze database for slow queries",
  "arguments": [
    {
      "name": "threshold_ms",
      "description": "Minimum query time in milliseconds",
      "required": false
    }
  ]
}
```

### Communication Flow

```
┌─────────────────────────────────────────────────────────────────┐
│              MCP COMMUNICATION FLOW                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────┐                              ┌──────────┐         │
│  │   HOST   │                              │  SERVER  │         │
│  └────┬─────┘                              └────┬─────┘         │
│       │                                         │                │
│       │ ──── initialize ──────────────────────▶ │                │
│       │ ◀─── capabilities ─────────────────── │                │
│       │                                         │                │
│       │ ──── tools/list ──────────────────────▶ │                │
│       │ ◀─── tool definitions ──────────────── │                │
│       │                                         │                │
│       │ ──── tools/call (query_database) ─────▶ │                │
│       │                                         │ ──▶ Database   │
│       │                                         │ ◀── Results    │
│       │ ◀─── results ──────────────────────── │                │
│       │                                         │                │
│       │ ──── resources/read (db://schema) ────▶ │                │
│       │ ◀─── resource content ─────────────── │                │
│       │                                         │                │
│  ┌────┴─────┐                              ┌────┴─────┐         │
│  │   HOST   │                              │  SERVER  │         │
│  └──────────┘                              └──────────┘         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part 3: Installing MCP Servers

### Finding MCP Servers

MCP servers are available from various sources:

| Source | Description | URL |
|--------|-------------|-----|
| **Official MCP Servers** | Maintained by Anthropic | github.com/anthropics/mcp-servers |
| **Community Servers** | Community contributions | Various GitHub repos |
| **NPM Registry** | Node.js servers | npmjs.com (search "mcp-server") |
| **PyPI** | Python servers | pypi.org (search "mcp") |

### Configuration Location

**OpenCode (opencode.json):**

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-filesystem", "/path/to/allowed/dir"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

**Claude Code (mcp settings):**

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-filesystem", "/Users/me/projects"]
    }
  }
}
```

### Installation Methods

**Method 1: NPX (No Installation)**

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-name", "arg1", "arg2"]
    }
  }
}
```

The `-y` flag auto-confirms the install. The server downloads on first use.

**Method 2: Global Installation**

```bash
# Install globally
npm install -g @anthropic/mcp-server-filesystem

# Reference without npx
{
  "mcpServers": {
    "filesystem": {
      "command": "mcp-server-filesystem",
      "args": ["/path/to/dir"]
    }
  }
}
```

**Method 3: Local Installation**

```bash
# In your project
npm install @anthropic/mcp-server-filesystem

# Reference with local path
{
  "mcpServers": {
    "filesystem": {
      "command": "node",
      "args": ["./node_modules/@anthropic/mcp-server-filesystem/dist/index.js", "/path"]
    }
  }
}
```

**Method 4: Python Servers**

```bash
# Install with pip
pip install mcp-server-sqlite

# Configure
{
  "mcpServers": {
    "sqlite": {
      "command": "python",
      "args": ["-m", "mcp_server_sqlite", "--db", "./data/app.db"]
    }
  }
}
```

**Method 5: Docker**

```json
{
  "mcpServers": {
    "custom-server": {
      "command": "docker",
      "args": ["run", "--rm", "-i", "my-mcp-server:latest"]
    }
  }
}
```

### Environment Variables

Pass sensitive configuration through environment variables:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}",
        "GITHUB_ENTERPRISE_URL": "https://github.mycompany.com"
      }
    },
    "database": {
      "command": "npx",
      "args": ["-y", "mcp-server-postgres"],
      "env": {
        "DATABASE_URL": "${DATABASE_URL}"
      }
    }
  }
}
```

The `${VAR}` syntax references environment variables from your shell.

### Verifying Installation

After configuring, verify servers are working:

**In OpenCode:**
```
> /mcp status
Connected MCP Servers:
✓ filesystem - 3 tools, 1 resource
✓ github - 12 tools, 0 resources
✗ database - Connection failed
```

**In Claude Code:**
```
> /mcp
MCP Servers:
- filesystem: connected
- github: connected (12 tools available)
```

---

## Part 4: Popular MCP Servers

### Filesystem Server

The filesystem server provides enhanced file operations beyond the agent's built-in tools.

**Installation:**
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-filesystem", "/path/to/allowed/directory"]
    }
  }
}
```

**Available Tools:**

| Tool | Description |
|------|-------------|
| `read_file` | Read file contents |
| `write_file` | Write content to file |
| `list_directory` | List directory contents |
| `create_directory` | Create new directory |
| `move_file` | Move or rename file |
| `search_files` | Search files by pattern |
| `get_file_info` | Get file metadata |

**Security Note:** The path argument restricts access to that directory and subdirectories only.

### GitHub Server

Connect your agent to GitHub repositories, issues, and pull requests.

**Installation:**
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

**Available Tools:**

| Tool | Description |
|------|-------------|
| `list_repos` | List user's repositories |
| `get_repo` | Get repository details |
| `list_issues` | List repository issues |
| `create_issue` | Create new issue |
| `get_issue` | Get issue details |
| `list_pull_requests` | List PRs |
| `get_pull_request` | Get PR details |
| `create_pull_request` | Create new PR |
| `list_commits` | List recent commits |
| `search_code` | Search code in repos |

**Example Usage:**
```
You: List all open issues in my-org/my-repo labeled 'bug'

Agent: [Uses github.list_issues]
Found 5 open issues with 'bug' label:

1. #142 - Login fails on Safari
2. #138 - Memory leak in dashboard
3. #135 - Incorrect date formatting
...
```

### Database Servers

**PostgreSQL:**
```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["-y", "mcp-server-postgres"],
      "env": {
        "DATABASE_URL": "postgresql://user:pass@localhost:5432/mydb"
      }
    }
  }
}
```

**SQLite:**
```json
{
  "mcpServers": {
    "sqlite": {
      "command": "python",
      "args": ["-m", "mcp_server_sqlite", "--db", "./data/app.db"]
    }
  }
}
```

**Available Tools:**

| Tool | Description |
|------|-------------|
| `query` | Execute SELECT query |
| `execute` | Execute INSERT/UPDATE/DELETE |
| `list_tables` | List all tables |
| `describe_table` | Get table schema |

**Example Usage:**
```
You: How many users signed up last month?

Agent: [Uses postgres.query]
SELECT COUNT(*) FROM users 
WHERE created_at >= '2026-01-01' 
  AND created_at < '2026-02-01';

Result: 1,247 new users signed up in January 2026.
```

### Slack Server

```json
{
  "mcpServers": {
    "slack": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-slack"],
      "env": {
        "SLACK_TOKEN": "${SLACK_BOT_TOKEN}"
      }
    }
  }
}
```

**Available Tools:**

| Tool | Description |
|------|-------------|
| `list_channels` | List available channels |
| `post_message` | Send message to channel |
| `get_channel_history` | Read recent messages |
| `search_messages` | Search across channels |

### Browser/Puppeteer Server

```json
{
  "mcpServers": {
    "puppeteer": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-puppeteer"]
    }
  }
}
```

**Available Tools:**

| Tool | Description |
|------|-------------|
| `navigate` | Go to URL |
| `screenshot` | Take page screenshot |
| `click` | Click element |
| `fill` | Fill form field |
| `evaluate` | Run JavaScript |

### Memory Server

Persistent memory across sessions:

```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-memory"]
    }
  }
}
```

**Available Tools:**

| Tool | Description |
|------|-------------|
| `store` | Save key-value data |
| `retrieve` | Get stored data |
| `search` | Search stored content |
| `delete` | Remove stored data |

### Combining Multiple Servers

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-filesystem", "./src"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "mcp-server-postgres"],
      "env": {
        "DATABASE_URL": "${DATABASE_URL}"
      }
    },
    "slack": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-slack"],
      "env": {
        "SLACK_TOKEN": "${SLACK_BOT_TOKEN}"
      }
    }
  }
}
```

---

## Part 5: Creating Custom MCP Servers

### When to Build Custom Servers

Build custom MCP servers when you need to:
- Connect to internal APIs or services
- Integrate with proprietary systems
- Combine multiple data sources
- Add custom business logic
- Implement specialized tools

### MCP Server SDK

**TypeScript/JavaScript SDK:**
```bash
npm install @modelcontextprotocol/sdk
```

**Python SDK:**
```bash
pip install mcp
```

### Basic Server Structure (TypeScript)

```typescript
// src/index.ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  CallToolRequestSchema,
  ListToolsRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";

// Create server instance
const server = new Server(
  {
    name: "my-custom-server",
    version: "1.0.0",
  },
  {
    capabilities: {
      tools: {},
    },
  }
);

// Define available tools
server.setRequestHandler(ListToolsRequestSchema, async () => {
  return {
    tools: [
      {
        name: "get_weather",
        description: "Get current weather for a city",
        inputSchema: {
          type: "object",
          properties: {
            city: {
              type: "string",
              description: "City name",
            },
          },
          required: ["city"],
        },
      },
      {
        name: "convert_currency",
        description: "Convert between currencies",
        inputSchema: {
          type: "object",
          properties: {
            amount: { type: "number" },
            from: { type: "string" },
            to: { type: "string" },
          },
          required: ["amount", "from", "to"],
        },
      },
    ],
  };
});

// Handle tool calls
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;

  switch (name) {
    case "get_weather": {
      const city = args?.city as string;
      // Call weather API
      const weather = await fetchWeather(city);
      return {
        content: [
          {
            type: "text",
            text: JSON.stringify(weather, null, 2),
          },
        ],
      };
    }
    case "convert_currency": {
      const { amount, from, to } = args as {
        amount: number;
        from: string;
        to: string;
      };
      const result = await convertCurrency(amount, from, to);
      return {
        content: [
          {
            type: "text",
            text: `${amount} ${from} = ${result} ${to}`,
          },
        ],
      };
    }
    default:
      throw new Error(`Unknown tool: ${name}`);
  }
});

// Helper functions
async function fetchWeather(city: string) {
  // Implement weather API call
  return { city, temp: 22, conditions: "sunny" };
}

async function convertCurrency(amount: number, from: string, to: string) {
  // Implement currency conversion
  return amount * 1.1; // Placeholder
}

// Start server
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("Custom MCP server running");
}

main().catch(console.error);
```

### Basic Server Structure (Python)

```python
# server.py
import asyncio
import json
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp.types import Tool, TextContent

# Create server
server = Server("my-custom-server")

# Define tools
@server.list_tools()
async def list_tools():
    return [
        Tool(
            name="analyze_sentiment",
            description="Analyze sentiment of text",
            inputSchema={
                "type": "object",
                "properties": {
                    "text": {
                        "type": "string",
                        "description": "Text to analyze"
                    }
                },
                "required": ["text"]
            }
        ),
        Tool(
            name="summarize_text",
            description="Summarize long text",
            inputSchema={
                "type": "object",
                "properties": {
                    "text": {"type": "string"},
                    "max_length": {"type": "integer", "default": 100}
                },
                "required": ["text"]
            }
        )
    ]

# Handle tool calls
@server.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "analyze_sentiment":
        text = arguments["text"]
        # Implement sentiment analysis
        sentiment = analyze(text)
        return [TextContent(
            type="text",
            text=json.dumps({"sentiment": sentiment, "confidence": 0.95})
        )]
    
    elif name == "summarize_text":
        text = arguments["text"]
        max_length = arguments.get("max_length", 100)
        # Implement summarization
        summary = summarize(text, max_length)
        return [TextContent(type="text", text=summary)]
    
    raise ValueError(f"Unknown tool: {name}")

def analyze(text: str) -> str:
    # Placeholder implementation
    return "positive" if "good" in text.lower() else "neutral"

def summarize(text: str, max_length: int) -> str:
    # Placeholder implementation
    return text[:max_length] + "..."

# Run server
async def main():
    async with stdio_server() as (read_stream, write_stream):
        await server.run(read_stream, write_stream)

if __name__ == "__main__":
    asyncio.run(main())
```

### Adding Resources

Resources provide read-only data to the agent:

```typescript
import {
  ListResourcesRequestSchema,
  ReadResourceRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";

// List available resources
server.setRequestHandler(ListResourcesRequestSchema, async () => {
  return {
    resources: [
      {
        uri: "config://app/settings",
        name: "Application Settings",
        description: "Current application configuration",
        mimeType: "application/json",
      },
      {
        uri: "docs://api/reference",
        name: "API Reference",
        description: "API documentation",
        mimeType: "text/markdown",
      },
    ],
  };
});

// Read resource content
server.setRequestHandler(ReadResourceRequestSchema, async (request) => {
  const { uri } = request.params;

  switch (uri) {
    case "config://app/settings":
      return {
        contents: [
          {
            uri,
            mimeType: "application/json",
            text: JSON.stringify(getAppSettings(), null, 2),
          },
        ],
      };
    case "docs://api/reference":
      return {
        contents: [
          {
            uri,
            mimeType: "text/markdown",
            text: await readFile("./docs/api.md", "utf-8"),
          },
        ],
      };
    default:
      throw new Error(`Unknown resource: ${uri}`);
  }
});
```

### Adding Prompts

Prompts are reusable templates:

```typescript
import {
  ListPromptsRequestSchema,
  GetPromptRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";

server.setRequestHandler(ListPromptsRequestSchema, async () => {
  return {
    prompts: [
      {
        name: "code_review",
        description: "Review code for issues and improvements",
        arguments: [
          {
            name: "language",
            description: "Programming language",
            required: true,
          },
          {
            name: "focus",
            description: "What to focus on (security, performance, style)",
            required: false,
          },
        ],
      },
    ],
  };
});

server.setRequestHandler(GetPromptRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;

  if (name === "code_review") {
    const language = args?.language ?? "general";
    const focus = args?.focus ?? "all aspects";

    return {
      messages: [
        {
          role: "user",
          content: {
            type: "text",
            text: `Please review the following ${language} code, focusing on ${focus}. 
                   Identify issues, suggest improvements, and explain your reasoning.`,
          },
        },
      ],
    };
  }

  throw new Error(`Unknown prompt: ${name}`);
});
```

### Real-World Example: Internal API Server

```typescript
// internal-api-server.ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const API_BASE = process.env.INTERNAL_API_URL;
const API_KEY = process.env.INTERNAL_API_KEY;

const server = new Server(
  { name: "internal-api", version: "1.0.0" },
  { capabilities: { tools: {}, resources: {} } }
);

// Tools for internal API
server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [
    {
      name: "get_user",
      description: "Get user details from internal system",
      inputSchema: {
        type: "object",
        properties: {
          user_id: { type: "string" },
        },
        required: ["user_id"],
      },
    },
    {
      name: "create_ticket",
      description: "Create support ticket in internal system",
      inputSchema: {
        type: "object",
        properties: {
          title: { type: "string" },
          description: { type: "string" },
          priority: { type: "string", enum: ["low", "medium", "high"] },
        },
        required: ["title", "description"],
      },
    },
    {
      name: "search_knowledge_base",
      description: "Search internal knowledge base",
      inputSchema: {
        type: "object",
        properties: {
          query: { type: "string" },
          limit: { type: "number", default: 10 },
        },
        required: ["query"],
      },
    },
  ],
}));

server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;

  const response = await fetch(`${API_BASE}/${name}`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${API_KEY}`,
    },
    body: JSON.stringify(args),
  });

  const data = await response.json();

  return {
    content: [{ type: "text", text: JSON.stringify(data, null, 2) }],
  };
});

async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
}

main();
```

---

## Part 6: MCP Security and Best Practices

### Security Principles

```
┌─────────────────────────────────────────────────────────────────┐
│                    MCP SECURITY MODEL                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. LOCAL EXECUTION                                             │
│     └── Servers run on your machine, not in the cloud           │
│     └── You control what servers are installed                  │
│                                                                  │
│  2. CREDENTIAL ISOLATION                                        │
│     └── API keys stay with MCP servers                          │
│     └── AI model never sees credentials                         │
│     └── Use environment variables, not config files             │
│                                                                  │
│  3. SCOPE LIMITATION                                            │
│     └── Filesystem server limited to specific directories       │
│     └── Database server limited to specific schemas             │
│     └── Tools have defined input schemas                        │
│                                                                  │
│  4. AUDIT CAPABILITY                                            │
│     └── All MCP calls can be logged                             │
│     └── Review what the AI is accessing                         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Best Practices

**1. Principle of Least Privilege**

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@anthropic/mcp-server-filesystem",
        "./src",  // Only project source
        "./docs"  // And docs, nothing else
      ]
    }
  }
}
```

**2. Environment Variable Security**

```bash
# .env (never commit this file!)
GITHUB_TOKEN=ghp_xxxxxxxxxxxx
DATABASE_URL=postgresql://user:pass@localhost/db
SLACK_TOKEN=xoxb-xxxxxxxxxxxx

# .gitignore
.env
.env.local
.env.*.local
```

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

**3. Database Read-Only Mode**

For analytics servers, use read-only connections:

```json
{
  "mcpServers": {
    "analytics-db": {
      "command": "npx",
      "args": ["-y", "mcp-server-postgres", "--read-only"],
      "env": {
        "DATABASE_URL": "${ANALYTICS_DB_READONLY_URL}"
      }
    }
  }
}
```

**4. Network Isolation**

```json
{
  "mcpServers": {
    "internal-api": {
      "command": "node",
      "args": ["./mcp-servers/internal-api.js"],
      "env": {
        "API_HOST": "localhost",  // Local only
        "API_PORT": "3000"
      }
    }
  }
}
```

**5. Audit Logging**

Create a wrapper that logs all MCP activity:

```bash
#!/bin/bash
# mcp-audit-wrapper.sh

LOG_FILE="$HOME/.mcp-audit/$(date +%Y%m%d).log"
mkdir -p "$(dirname "$LOG_FILE")"

# Log the invocation
echo "[$(date -Iseconds)] Starting: $*" >> "$LOG_FILE"

# Run the actual server, logging stdin/stdout
tee -a "$LOG_FILE.in" | "$@" | tee -a "$LOG_FILE.out"
```

```json
{
  "mcpServers": {
    "github": {
      "command": "./scripts/mcp-audit-wrapper.sh",
      "args": ["npx", "-y", "@anthropic/mcp-server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

### Common Security Mistakes

| Mistake | Risk | Fix |
|---------|------|-----|
| Hardcoded credentials in config | Credential exposure | Use environment variables |
| Unrestricted filesystem access | Data leak, modification | Limit to specific directories |
| Database with write access | Data corruption | Use read-only connections |
| No input validation in custom servers | Injection attacks | Validate all inputs |
| Running untrusted servers | Malicious code execution | Review server code first |

### Debugging MCP Issues

**Check Server Status:**
```
> /mcp status
```

**Enable Debug Logging:**
```json
{
  "mcpServers": {
    "debug-server": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-filesystem", "./src"],
      "env": {
        "DEBUG": "mcp:*"
      }
    }
  }
}
```

**Test Server Manually:**
```bash
# Run server directly and send test commands
echo '{"jsonrpc":"2.0","method":"tools/list","id":1}' | \
  npx -y @anthropic/mcp-server-github
```

**Common Issues:**

| Issue | Cause | Solution |
|-------|-------|----------|
| Server won't start | Missing dependencies | Run `npm install` or `pip install` |
| Connection timeout | Server crash on init | Check environment variables |
| Tools not appearing | Capability mismatch | Verify server version |
| Permission denied | File/network access | Check paths and permissions |

---

## Exercises

### Exercise 11.1: Install Filesystem Server

Set up and test the filesystem MCP server.

**Requirements:**
1. Configure the filesystem server for your project's `src/` directory
2. Verify it's connected using `/mcp status`
3. Ask the agent to list files using the MCP server
4. Try to access a file outside the allowed directory (it should fail)

### Exercise 11.2: GitHub Integration

Connect your agent to GitHub.

**Requirements:**
1. Create a GitHub personal access token
2. Configure the GitHub MCP server
3. Ask the agent to list your repositories
4. Ask the agent to show recent commits from a repository

### Exercise 11.3: Database Server Setup

Set up a database MCP server with SQLite.

**Requirements:**
1. Create a simple SQLite database with test data
2. Install and configure the SQLite MCP server
3. Ask the agent to list tables and describe their schemas
4. Have the agent run a query to analyze the data

### Exercise 11.4: Build a Simple Custom Server

Create a basic custom MCP server.

**Requirements:**
1. Create a server that provides a "get_time" tool
2. The tool should return the current time in a specified timezone
3. Test the server with your AI coding tool
4. Add a "list_timezones" resource

### Exercise 11.5: Multi-Server Workflow

Configure multiple MCP servers for a realistic workflow.

**Requirements:**
1. Set up filesystem + GitHub + a database server
2. Create a workflow where the agent:
   - Reads project files
   - Checks related GitHub issues
   - Queries related database records
3. Document the complete configuration

### Exercise 11.6: Security Audit

Audit your MCP configuration for security issues.

**Requirements:**
1. Review your current MCP server configurations
2. Identify any hardcoded credentials
3. Check for overly permissive filesystem access
4. Create a security-hardened configuration
5. Document the changes made

---

## Knowledge Check

Answer these questions to confirm your understanding:

1. What is MCP and why was it created? What problem does it solve?

2. Explain the difference between MCP tools, resources, and prompts. When would you use each?

3. How does MCP handle security for credentials? Why is this important?

4. What is the purpose of the filesystem server's path argument? What happens if you try to access files outside this path?

5. How would you configure an MCP server to use an environment variable for authentication?

6. What are the steps to create a basic custom MCP server? What SDK would you use?

7. How do you debug an MCP server that isn't working correctly?

8. What is the principle of least privilege and how does it apply to MCP server configuration?

9. How would you set up a database MCP server that can only read data, not modify it?

10. What are the key differences between using npx to run an MCP server versus installing it globally?

---

## Platform Comparison

| Concept | Claude Code | OpenCode | Notes |
|---------|-------------|----------|-------|
| MCP support | Built-in | Built-in | Both support MCP standard |
| Config location | MCP settings | mcpServers in opencode.json | Different config locations |
| Server format | Same JSON format | Same JSON format | Compatible configurations |
| Env var syntax | ${VAR} | ${VAR} | Same syntax |
| Server status | /mcp command | /mcp status | Similar commands |
| Official docs | /docs/en/mcp | /docs/mcp-servers/ | Platform-specific docs |
| Server discovery | Anthropic servers | Same + community | Same ecosystem |

---

## Quick Reference

### MCP Server Configuration Template

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "package-name", "arg1", "arg2"],
      "env": {
        "API_KEY": "${API_KEY}",
        "DEBUG": "false"
      }
    }
  }
}
```

### Popular MCP Servers

| Server | Package | Purpose |
|--------|---------|---------|
| Filesystem | @anthropic/mcp-server-filesystem | File operations |
| GitHub | @anthropic/mcp-server-github | GitHub integration |
| PostgreSQL | mcp-server-postgres | PostgreSQL database |
| SQLite | mcp_server_sqlite (Python) | SQLite database |
| Slack | @anthropic/mcp-server-slack | Slack messaging |
| Memory | @anthropic/mcp-server-memory | Persistent storage |
| Puppeteer | @anthropic/mcp-server-puppeteer | Browser automation |

### Custom Server Skeleton (TypeScript)

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new Server(
  { name: "my-server", version: "1.0.0" },
  { capabilities: { tools: {} } }
);

server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [/* tool definitions */]
}));

server.setRequestHandler(CallToolRequestSchema, async (request) => {
  // Handle tool calls
});

const transport = new StdioServerTransport();
await server.connect(transport);
```

### Environment Variables

```bash
# Create .env file
GITHUB_TOKEN=ghp_xxxxxxxx
DATABASE_URL=postgresql://...
SLACK_TOKEN=xoxb-xxxxxxxx

# Load in shell
export $(cat .env | xargs)
```

---

## Summary

In this module, you learned:

- **MCP fundamentals**: The Model Context Protocol enables AI agents to connect to external services through a standard interface
- **Architecture**: MCP uses a host-server model with JSON-RPC communication over stdio
- **Installation**: How to configure and install MCP servers from various sources
- **Popular servers**: Filesystem, GitHub, database, and Slack integrations expand agent capabilities
- **Custom servers**: Building your own MCP servers using TypeScript or Python SDKs
- **Security**: Best practices for credential management, scope limitation, and audit logging

MCP transforms your AI coding assistant from a text-based tool into a connected platform that integrates with your entire development ecosystem.

---

## Next Steps

With MCP providing external integrations, you're ready to learn about plugins, which offer another way to extend your agent's capabilities with pre-built functionality.

Continue to [Module 12: Plugins](../12-plugins/README.md).

---

## Further Reading

- MCP Specification: https://modelcontextprotocol.io
- Claude Code MCP Guide: https://code.claude.com/docs/en/mcp
- OpenCode MCP Servers: https://opencode.ai/docs/mcp-servers/
- Anthropic MCP Servers Repository: github.com/anthropics/mcp-servers
- MCP SDK Documentation: https://modelcontextprotocol.io/sdk
