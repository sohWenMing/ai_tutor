# Module 12: Plugins

> *"The best tools are those that disappear into the workflow, extending your capabilities without demanding your attention."*

**Duration:** 3-4 hours  
**Type:** Advanced Feature  
**Prerequisites:** [Module 11: MCP Integrations](../11-mcp-integrations/README.md)

---

## Overview

Plugins extend your AI coding tool with pre-built functionality that enhances its capabilities without requiring custom development. While MCP servers provide low-level integration with external services, plugins offer higher-level features like specialized commands, enhanced workflows, and domain-specific knowledge.

This module teaches you how to discover, install, and use plugins to customize your agent's behavior, as well as how to create your own plugins to share with the community.

Understanding the plugin ecosystem helps you leverage the community's collective work while avoiding the "reinvent the wheel" problem that often plagues tool customization.

**What you will learn:**
- Understanding the plugin architecture and how plugins differ from MCP
- Discovering and evaluating plugins from the ecosystem
- Installing and configuring plugins
- Creating your own plugins
- Security considerations for plugin usage

---

## Table of Contents

- [Part 1: Understanding Plugins](#part-1-understanding-plugins)
- [Part 2: Discovering Plugins](#part-2-discovering-plugins)
- [Part 3: Installing and Configuring Plugins](#part-3-installing-and-configuring-plugins)
- [Part 4: Creating Custom Plugins](#part-4-creating-custom-plugins)
- [Part 5: Plugin Security](#part-5-plugin-security)
- [Part 6: Plugin Best Practices](#part-6-plugin-best-practices)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Understanding Plugins

### What Are Plugins?

Plugins are modular extensions that add new capabilities to your AI coding tool. They sit between the core agent functionality and your specific needs, providing:

```
┌─────────────────────────────────────────────────────────────────┐
│                    PLUGIN ARCHITECTURE                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    YOUR WORKFLOW                         │   │
│  └───────────────────────────┬─────────────────────────────┘   │
│                              │                                   │
│  ┌───────────────────────────▼─────────────────────────────┐   │
│  │                      PLUGINS                             │   │
│  │                                                          │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │   │
│  │  │Code Style│  │Testing   │  │Docs Gen  │              │   │
│  │  │Plugin    │  │Plugin    │  │Plugin    │              │   │
│  │  └──────────┘  └──────────┘  └──────────┘              │   │
│  │                                                          │   │
│  └───────────────────────────┬─────────────────────────────┘   │
│                              │                                   │
│  ┌───────────────────────────▼─────────────────────────────┐   │
│  │               CORE AI CODING TOOL                        │   │
│  │         (Claude Code, OpenCode, etc.)                    │   │
│  └───────────────────────────┬─────────────────────────────┘   │
│                              │                                   │
│  ┌───────────────────────────▼─────────────────────────────┐   │
│  │                    MCP SERVERS                           │   │
│  │              (External Integrations)                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Plugins vs MCP vs Skills

Understanding the distinctions helps you choose the right extension mechanism:

| Aspect | Plugins | MCP Servers | Skills |
|--------|---------|-------------|--------|
| **Purpose** | Extend tool features | Connect to services | Define agent behaviors |
| **Scope** | Tool-wide | Data/service access | Task-specific |
| **Installation** | Package manager | Config + process | Config file |
| **Runtime** | In-process | Separate process | Agent instructions |
| **Complexity** | Medium | Higher | Lower |
| **Use case** | Add commands, workflows | Database, APIs | Code review, generation |

**Example distinctions:**

- **Plugin**: Adds a `/format` command that formats code according to project style
- **MCP Server**: Connects to a PostgreSQL database for queries
- **Skill**: Teaches the agent how to write unit tests in your team's style

### What Plugins Can Do

Plugins extend AI coding tools by providing:

**1. Custom Commands**
```
/plugin-name:command [arguments]
```

**2. Enhanced Prompts**
Plugins can inject context or instructions into agent prompts.

**3. Post-Processing**
Transform or validate agent outputs before they're applied.

**4. UI Extensions**
Add new interface elements (platform-dependent).

**5. Workflow Automation**
Chain multiple operations together.

### Plugin Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│                    PLUGIN LIFECYCLE                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. DISCOVERY                                                   │
│     └──▶ Find plugins in registries or repositories             │
│                                                                  │
│  2. INSTALLATION                                                │
│     └──▶ Download and register with the tool                    │
│                                                                  │
│  3. CONFIGURATION                                               │
│     └──▶ Set options, permissions, preferences                  │
│                                                                  │
│  4. ACTIVATION                                                  │
│     └──▶ Plugin loads when tool starts                          │
│                                                                  │
│  5. EXECUTION                                                   │
│     └──▶ Plugin responds to triggers (commands, events)         │
│                                                                  │
│  6. UPDATE/REMOVAL                                              │
│     └──▶ Manage plugin versions and lifecycle                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part 2: Discovering Plugins

### Official Plugin Sources

**Claude Code:**
- Official plugins: https://code.claude.com/docs/en/discover-plugins
- Anthropic-verified plugins listed in documentation
- Community plugins on GitHub

**OpenCode:**
- Plugin documentation: https://opencode.ai/docs/plugins/
- Community ecosystem: https://opencode.ai/docs/ecosystem/
- GitHub searches for "opencode-plugin"

### Evaluating Plugins

Before installing any plugin, evaluate it against these criteria:

```
┌─────────────────────────────────────────────────────────────────┐
│                 PLUGIN EVALUATION CHECKLIST                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  □ SOURCE TRUST                                                 │
│    ├── Is it from an official/verified source?                  │
│    ├── Who is the author? Do they have other trusted work?      │
│    └── Is the source code available for review?                 │
│                                                                  │
│  □ MAINTENANCE                                                  │
│    ├── When was it last updated?                                │
│    ├── How many open issues/PRs?                                │
│    └── Is the author responsive to issues?                      │
│                                                                  │
│  □ COMPATIBILITY                                                │
│    ├── Does it support your tool version?                       │
│    ├── Does it work with your OS?                               │
│    └── Are there known conflicts with other plugins?            │
│                                                                  │
│  □ SECURITY                                                     │
│    ├── What permissions does it require?                        │
│    ├── Does it access network or filesystem?                    │
│    └── Has the code been reviewed?                              │
│                                                                  │
│  □ QUALITY                                                      │
│    ├── Are there tests?                                         │
│    ├── Is there documentation?                                  │
│    └── What do reviews/issues say?                              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Common Plugin Categories

| Category | Examples | Purpose |
|----------|----------|---------|
| **Code Quality** | Linting, formatting, style enforcement | Maintain code standards |
| **Testing** | Test generation, coverage analysis | Improve test coverage |
| **Documentation** | Doc generation, README templates | Automate documentation |
| **Git/VCS** | Commit message generation, PR helpers | Streamline version control |
| **Language-Specific** | TypeScript helpers, Python utilities | Language-optimized features |
| **Framework-Specific** | React, Django, Rails plugins | Framework-aware assistance |
| **DevOps** | Docker, K8s, CI/CD helpers | Infrastructure automation |
| **Productivity** | Snippet libraries, templates | Speed up common tasks |

### Searching for Plugins

**GitHub Search:**
```
"opencode plugin" OR "claude code plugin" language:typescript
```

**NPM Search:**
```bash
npm search opencode-plugin
npm search claude-code-plugin
```

**Community Resources:**
- Reddit: r/ClaudeAI, r/LocalLLaMA
- Discord servers for AI coding tools
- Twitter/X hashtags: #ClaudeCode, #OpenCode

---

## Part 3: Installing and Configuring Plugins

### Installation Methods

**Method 1: NPM/Package Manager**

```bash
# Install globally
npm install -g @example/opencode-plugin-format

# Or locally in project
npm install --save-dev @example/opencode-plugin-format
```

**Method 2: Configuration-Based**

```json
// opencode.json
{
  "plugins": [
    {
      "name": "@example/format-plugin",
      "version": "^1.0.0"
    }
  ]
}
```

**Method 3: Git Repository**

```json
{
  "plugins": [
    {
      "name": "my-plugin",
      "source": "github:username/repo"
    }
  ]
}
```

**Method 4: Local Development**

```json
{
  "plugins": [
    {
      "name": "dev-plugin",
      "source": "./plugins/my-plugin"
    }
  ]
}
```

### Configuration Options

**Basic Configuration:**

```json
{
  "plugins": {
    "format-plugin": {
      "enabled": true,
      "options": {
        "style": "airbnb",
        "autoFix": true
      }
    },
    "test-generator": {
      "enabled": true,
      "options": {
        "framework": "jest",
        "coverage": 80
      }
    }
  }
}
```

**Per-Project Overrides:**

```json
// project-specific opencode.json
{
  "plugins": {
    "format-plugin": {
      "options": {
        "style": "standard"  // Override default
      }
    }
  }
}
```

### Managing Plugins

**List Installed Plugins:**
```
> /plugins list
Installed plugins:
- format-plugin v1.2.0 (enabled)
- test-generator v2.0.1 (enabled)
- doc-generator v1.0.0 (disabled)
```

**Enable/Disable:**
```
> /plugins disable format-plugin
Plugin 'format-plugin' disabled

> /plugins enable format-plugin
Plugin 'format-plugin' enabled
```

**Update Plugins:**
```
> /plugins update
Checking for updates...
- format-plugin: 1.2.0 → 1.3.0 (update available)
- test-generator: 2.0.1 (up to date)

> /plugins update format-plugin
Updating format-plugin to v1.3.0...
Done.
```

**Remove Plugins:**
```
> /plugins remove doc-generator
Removing doc-generator...
Plugin removed.
```

### Plugin Permissions

Plugins may request various permissions:

```json
{
  "plugins": {
    "network-plugin": {
      "permissions": {
        "network": true,      // Allow network access
        "filesystem": "read", // Read-only filesystem
        "shell": false        // No shell access
      }
    }
  }
}
```

| Permission | Description | Risk Level |
|------------|-------------|------------|
| `filesystem:read` | Read files | Low |
| `filesystem:write` | Write files | Medium |
| `network` | Make HTTP requests | Medium |
| `shell` | Execute commands | High |
| `env` | Access environment variables | Medium |

---

## Part 4: Creating Custom Plugins

### Plugin Structure

A basic plugin follows this structure:

```
my-plugin/
├── package.json
├── README.md
├── src/
│   ├── index.ts        # Main entry point
│   ├── commands/       # Custom commands
│   │   └── format.ts
│   ├── hooks/          # Plugin hooks
│   │   └── onFileWrite.ts
│   └── utils/          # Helper functions
│       └── helpers.ts
└── tests/
    └── format.test.ts
```

### Plugin Manifest (package.json)

```json
{
  "name": "@myorg/opencode-plugin-example",
  "version": "1.0.0",
  "description": "Example plugin for OpenCode",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "keywords": [
    "opencode",
    "opencode-plugin",
    "ai-coding"
  ],
  "opencode": {
    "type": "plugin",
    "minVersion": "1.0.0",
    "permissions": [
      "filesystem:read",
      "filesystem:write"
    ]
  },
  "scripts": {
    "build": "tsc",
    "test": "jest"
  },
  "dependencies": {
    "prettier": "^3.0.0"
  },
  "peerDependencies": {
    "@opencode/plugin-sdk": "^1.0.0"
  }
}
```

### Basic Plugin Implementation

```typescript
// src/index.ts
import { Plugin, Command, Hook } from "@opencode/plugin-sdk";

export default class MyPlugin extends Plugin {
  name = "my-plugin";
  version = "1.0.0";
  description = "A custom plugin example";

  // Register commands
  commands: Command[] = [
    {
      name: "format",
      description: "Format code using project style",
      arguments: [
        {
          name: "path",
          description: "File or directory to format",
          required: false,
        },
      ],
      execute: this.formatCommand.bind(this),
    },
    {
      name: "check",
      description: "Check code style without modifying",
      execute: this.checkCommand.bind(this),
    },
  ];

  // Register hooks
  hooks: Hook[] = [
    {
      event: "afterFileWrite",
      handler: this.onFileWrite.bind(this),
    },
  ];

  // Plugin initialization
  async initialize(context: PluginContext): Promise<void> {
    this.log("Plugin initialized");
    // Load configuration
    this.config = await context.getConfig();
  }

  // Command implementations
  async formatCommand(args: CommandArgs): Promise<CommandResult> {
    const path = args.path || ".";
    
    try {
      const result = await this.formatFiles(path);
      return {
        success: true,
        message: `Formatted ${result.fileCount} files`,
      };
    } catch (error) {
      return {
        success: false,
        message: `Format failed: ${error.message}`,
      };
    }
  }

  async checkCommand(args: CommandArgs): Promise<CommandResult> {
    const issues = await this.checkStyle();
    
    if (issues.length === 0) {
      return { success: true, message: "No style issues found" };
    }
    
    return {
      success: false,
      message: `Found ${issues.length} style issues`,
      data: issues,
    };
  }

  // Hook implementation
  async onFileWrite(event: FileWriteEvent): Promise<void> {
    if (this.config.autoFormat && this.shouldFormat(event.path)) {
      await this.formatFiles(event.path);
    }
  }

  // Helper methods
  private async formatFiles(path: string): Promise<{ fileCount: number }> {
    // Implementation using prettier or other formatter
    const files = await this.context.glob(`${path}/**/*.{js,ts,jsx,tsx}`);
    
    for (const file of files) {
      const content = await this.context.readFile(file);
      const formatted = await prettier.format(content, {
        ...this.config.prettierOptions,
      });
      await this.context.writeFile(file, formatted);
    }
    
    return { fileCount: files.length };
  }

  private shouldFormat(path: string): boolean {
    const extensions = [".js", ".ts", ".jsx", ".tsx"];
    return extensions.some((ext) => path.endsWith(ext));
  }
}
```

### Adding Custom Commands

```typescript
// src/commands/analyze.ts
import { Command, CommandArgs, CommandResult } from "@opencode/plugin-sdk";

export const analyzeCommand: Command = {
  name: "analyze",
  description: "Analyze code complexity and quality",
  arguments: [
    {
      name: "path",
      description: "Path to analyze",
      required: true,
    },
    {
      name: "threshold",
      description: "Complexity threshold (default: 10)",
      required: false,
    },
  ],
  
  async execute(args: CommandArgs, context): Promise<CommandResult> {
    const { path, threshold = 10 } = args;
    
    // Find files
    const files = await context.glob(`${path}/**/*.{js,ts}`);
    
    const results = [];
    for (const file of files) {
      const content = await context.readFile(file);
      const complexity = calculateComplexity(content);
      
      if (complexity > threshold) {
        results.push({
          file,
          complexity,
          status: "high",
        });
      }
    }
    
    if (results.length === 0) {
      return {
        success: true,
        message: "All files are within complexity threshold",
      };
    }
    
    // Format output
    const output = results
      .map((r) => `${r.file}: complexity ${r.complexity}`)
      .join("\n");
    
    return {
      success: true,
      message: `Found ${results.length} complex files:\n${output}`,
      data: results,
    };
  },
};

function calculateComplexity(code: string): number {
  // Simplified cyclomatic complexity calculation
  const patterns = [
    /\bif\b/g,
    /\belse\b/g,
    /\bfor\b/g,
    /\bwhile\b/g,
    /\bcase\b/g,
    /\bcatch\b/g,
    /\?\s*:/g, // ternary
    /&&/g,
    /\|\|/g,
  ];
  
  let complexity = 1;
  for (const pattern of patterns) {
    const matches = code.match(pattern);
    if (matches) complexity += matches.length;
  }
  
  return complexity;
}
```

### Adding Plugin Hooks

```typescript
// src/hooks/validation.ts
import { Hook, HookEvent } from "@opencode/plugin-sdk";

export const validationHooks: Hook[] = [
  {
    event: "beforeFileWrite",
    priority: 10, // Run early
    async handler(event: FileWriteEvent, context): Promise<HookResult> {
      const { path, content } = event;
      
      // Validate TypeScript files
      if (path.endsWith(".ts") || path.endsWith(".tsx")) {
        const errors = await validateTypeScript(content);
        
        if (errors.length > 0) {
          return {
            action: "block",
            message: `TypeScript validation failed:\n${errors.join("\n")}`,
          };
        }
      }
      
      // Validate JSON files
      if (path.endsWith(".json")) {
        try {
          JSON.parse(content);
        } catch (e) {
          return {
            action: "block",
            message: `Invalid JSON: ${e.message}`,
          };
        }
      }
      
      return { action: "continue" };
    },
  },
  
  {
    event: "afterFileWrite",
    async handler(event: FileWriteEvent, context): Promise<void> {
      const { path } = event;
      
      // Log file changes
      await context.log(`File written: ${path}`);
      
      // Trigger tests for source files
      if (path.startsWith("src/") && path.endsWith(".ts")) {
        const testPath = path.replace("src/", "tests/").replace(".ts", ".test.ts");
        
        if (await context.fileExists(testPath)) {
          await context.runCommand("test", { path: testPath });
        }
      }
    },
  },
];
```

### Plugin Configuration Schema

Define a schema for plugin configuration:

```typescript
// src/config.ts
import { ConfigSchema } from "@opencode/plugin-sdk";

export const configSchema: ConfigSchema = {
  type: "object",
  properties: {
    autoFormat: {
      type: "boolean",
      default: true,
      description: "Automatically format files after writing",
    },
    style: {
      type: "string",
      enum: ["airbnb", "standard", "prettier"],
      default: "prettier",
      description: "Code style to enforce",
    },
    excludePaths: {
      type: "array",
      items: { type: "string" },
      default: ["node_modules", "dist", "build"],
      description: "Paths to exclude from formatting",
    },
    prettierOptions: {
      type: "object",
      properties: {
        semi: { type: "boolean", default: true },
        singleQuote: { type: "boolean", default: false },
        tabWidth: { type: "number", default: 2 },
      },
    },
  },
};
```

### Testing Plugins

```typescript
// tests/format.test.ts
import { createTestContext } from "@opencode/plugin-sdk/testing";
import MyPlugin from "../src";

describe("MyPlugin", () => {
  let plugin: MyPlugin;
  let context: TestContext;

  beforeEach(async () => {
    context = createTestContext();
    plugin = new MyPlugin();
    await plugin.initialize(context);
  });

  describe("format command", () => {
    it("should format JavaScript files", async () => {
      // Setup test file
      context.mockFile("src/test.js", 'const x=1;const y=2;');
      
      // Run command
      const result = await plugin.formatCommand({ path: "src" });
      
      // Verify
      expect(result.success).toBe(true);
      expect(context.getFile("src/test.js")).toContain("const x = 1;");
    });

    it("should handle empty directories", async () => {
      context.mockDirectory("empty/");
      
      const result = await plugin.formatCommand({ path: "empty" });
      
      expect(result.success).toBe(true);
      expect(result.message).toContain("0 files");
    });
  });

  describe("validation hook", () => {
    it("should block invalid JSON", async () => {
      const event = {
        path: "config.json",
        content: "{ invalid json }",
      };
      
      const result = await plugin.hooks[0].handler(event, context);
      
      expect(result.action).toBe("block");
      expect(result.message).toContain("Invalid JSON");
    });
  });
});
```

### Publishing Plugins

```bash
# Build
npm run build

# Test
npm test

# Publish to npm
npm publish --access public

# Or for private registry
npm publish --registry https://npm.mycompany.com
```

---

## Part 5: Plugin Security

### Security Considerations

```
┌─────────────────────────────────────────────────────────────────┐
│                 PLUGIN SECURITY LAYERS                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  LAYER 1: SOURCE VERIFICATION                                   │
│  ├── Only install from trusted sources                          │
│  ├── Review source code before installation                     │
│  └── Check for security advisories                              │
│                                                                  │
│  LAYER 2: PERMISSION CONTROL                                    │
│  ├── Grant minimum required permissions                         │
│  ├── Review what permissions plugins request                    │
│  └── Deny suspicious permission requests                        │
│                                                                  │
│  LAYER 3: RUNTIME ISOLATION                                     │
│  ├── Plugins run in sandboxed environment                       │
│  ├── Limited access to system resources                         │
│  └── Monitored execution                                        │
│                                                                  │
│  LAYER 4: AUDIT & MONITORING                                    │
│  ├── Log plugin activities                                      │
│  ├── Review what plugins are doing                              │
│  └── Alert on suspicious behavior                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Permission Evaluation

Before enabling a plugin, evaluate its permission requests:

| Permission Request | Questions to Ask |
|-------------------|------------------|
| `filesystem:write` | Does it need to modify files? Which files? |
| `network` | Does it need external API access? To where? |
| `shell` | Why does it need shell access? |
| `env` | What environment variables does it read? |

### Restricting Plugin Access

```json
{
  "plugins": {
    "risky-plugin": {
      "permissions": {
        "filesystem": {
          "read": ["src/**", "docs/**"],
          "write": ["docs/**"]  // Only docs
        },
        "network": {
          "allow": ["api.example.com"]  // Only specific domain
        },
        "shell": false  // No shell access
      }
    }
  }
}
```

### Auditing Plugin Activity

Enable plugin logging:

```json
{
  "plugins": {
    "audit": {
      "enabled": true,
      "logLevel": "verbose",
      "logFile": ".opencode/logs/plugins.log"
    }
  }
}
```

Review logs for suspicious activity:

```
2026-01-19T10:30:00Z [format-plugin] Formatted src/index.ts
2026-01-19T10:30:01Z [format-plugin] Formatted src/utils.ts
2026-01-19T10:31:00Z [unknown-plugin] Attempted network request to suspicious-domain.com
2026-01-19T10:31:00Z [BLOCKED] Network request denied: not in allowlist
```

### Security Best Practices

1. **Principle of Least Privilege**
   - Only grant permissions that are absolutely necessary
   - Start with minimum permissions and add as needed

2. **Regular Updates**
   - Keep plugins updated to get security fixes
   - Monitor for security advisories

3. **Code Review**
   - Review plugin source code before installation
   - Be cautious of obfuscated code

4. **Isolation**
   - Run untrusted plugins in isolated environments
   - Use separate configurations for testing new plugins

5. **Monitoring**
   - Enable audit logging
   - Review plugin activities periodically

---

## Part 6: Plugin Best Practices

### For Plugin Users

**1. Start Conservative**
```json
{
  "plugins": {
    "new-plugin": {
      "enabled": true,
      "permissions": {
        "filesystem": "read"  // Start read-only
      }
    }
  }
}
```

**2. Test in Isolation**
Create a test project to evaluate new plugins before using in production.

**3. Document Plugin Usage**
```markdown
<!-- In project README -->
## Required Plugins

- `@example/format-plugin` v1.2.0 - Code formatting
  - Config: `.opencode/format.json`
- `@example/test-gen` v2.0.0 - Test generation
  - Requires: Jest installed locally
```

**4. Version Lock**
```json
{
  "plugins": [
    {
      "name": "@example/format-plugin",
      "version": "1.2.0"  // Exact version, not ^1.2.0
    }
  ]
}
```

### For Plugin Developers

**1. Follow Semantic Versioning**
- Major: Breaking changes
- Minor: New features, backward compatible
- Patch: Bug fixes

**2. Minimize Permissions**
Only request permissions your plugin actually needs.

**3. Handle Errors Gracefully**
```typescript
async execute(args: CommandArgs): Promise<CommandResult> {
  try {
    // Main logic
  } catch (error) {
    // Log error internally
    this.log.error("Command failed", error);
    
    // Return user-friendly message
    return {
      success: false,
      message: "Operation failed. See logs for details.",
    };
  }
}
```

**4. Provide Good Documentation**
```markdown
# My Plugin

## Installation
npm install @myorg/my-plugin

## Configuration
```json
{
  "option1": "value",
  "option2": true
}
```

## Commands
### `/my-plugin:format`
Formats code according to project style.

**Arguments:**
- `path` (optional): Path to format. Default: current directory.

**Examples:**
```
/my-plugin:format
/my-plugin:format src/
```
```

**5. Include Tests**
```typescript
// Aim for high coverage on critical paths
describe("critical functionality", () => {
  it("handles edge cases", () => {});
  it("validates input", () => {});
  it("handles errors", () => {});
});
```

---

## Exercises

### Exercise 12.1: Install and Configure a Plugin

Find and install a code formatting plugin for your AI coding tool.

**Requirements:**
1. Search for formatting plugins in the ecosystem
2. Evaluate at least two options
3. Install your chosen plugin
4. Configure it for your project's style preferences
5. Test the plugin with a sample file

### Exercise 12.2: Plugin Permission Audit

Review the plugins you have installed and audit their permissions.

**Requirements:**
1. List all installed plugins
2. Document what permissions each has
3. Identify any excessive permissions
4. Restrict permissions where possible
5. Create a security policy document

### Exercise 12.3: Create a Simple Command Plugin

Build a plugin that adds a custom command.

**Requirements:**
1. Create a plugin that adds a `/todo` command
2. The command should scan files for TODO comments
3. Output should show file, line, and TODO text
4. Add an option to filter by priority (TODO, FIXME, HACK)
5. Test the plugin in your project

### Exercise 12.4: Create a Hook Plugin

Build a plugin that adds a validation hook.

**Requirements:**
1. Create a plugin with a `beforeFileWrite` hook
2. The hook should check for common issues:
   - Console.log statements in production code
   - Hardcoded strings that should be constants
   - Missing error handling
3. Block writes when issues are found
4. Provide helpful error messages

### Exercise 12.5: Plugin with Configuration

Extend your plugin to support configuration.

**Requirements:**
1. Add a configuration schema
2. Support options for:
   - Enable/disable specific checks
   - Custom patterns to match
   - Output format (text, JSON)
3. Document the configuration options
4. Test with different configurations

### Exercise 12.6: Plugin Publishing

Prepare a plugin for publication.

**Requirements:**
1. Create comprehensive README documentation
2. Add unit tests with good coverage
3. Create a CHANGELOG
4. Add a license file
5. Publish to npm (or simulate publishing)

---

## Knowledge Check

Answer these questions to confirm your understanding:

1. What is the difference between a plugin, an MCP server, and a skill? When would you use each?

2. What are the key criteria for evaluating whether a plugin is safe to install?

3. How do plugin permissions work? What permissions should you be most cautious about granting?

4. What is the basic structure of a plugin? What files are required?

5. How do plugin hooks work? What events can a plugin hook into?

6. What is the plugin lifecycle? What happens when a plugin is loaded?

7. How would you test a plugin before using it in a production project?

8. What security practices should you follow when installing third-party plugins?

9. How do you configure a plugin with project-specific options?

10. What is semantic versioning and why is it important for plugins?

---

## Platform Comparison

| Concept | Claude Code | OpenCode | Notes |
|---------|-------------|----------|-------|
| Plugin support | Plugins | Plugins | Both support plugins |
| Discovery | /docs/en/discover-plugins | /docs/plugins/ | Different documentation |
| Installation | Configuration-based | Configuration-based | Similar patterns |
| Config location | Settings | opencode.json | Different config files |
| Plugin commands | /plugin:command | /plugin:command | Similar syntax |
| Plugin SDK | Available | Available | Check platform docs |
| Permission system | Built-in | Built-in | Both control permissions |
| Plugin hooks | Supported | Supported | Similar event system |

---

## Quick Reference

### Plugin Configuration Template

```json
{
  "plugins": {
    "plugin-name": {
      "enabled": true,
      "options": {
        "option1": "value",
        "option2": true
      },
      "permissions": {
        "filesystem": "read",
        "network": false
      }
    }
  }
}
```

### Plugin Project Structure

```
my-plugin/
├── package.json
├── README.md
├── src/
│   ├── index.ts
│   ├── commands/
│   └── hooks/
└── tests/
```

### Plugin Manifest (package.json)

```json
{
  "name": "@myorg/my-plugin",
  "version": "1.0.0",
  "main": "dist/index.js",
  "opencode": {
    "type": "plugin",
    "minVersion": "1.0.0",
    "permissions": ["filesystem:read"]
  }
}
```

### Basic Plugin Class

```typescript
export default class MyPlugin extends Plugin {
  name = "my-plugin";
  commands = [/* command definitions */];
  hooks = [/* hook definitions */];
  
  async initialize(context): Promise<void> {}
}
```

### Plugin Commands

| Command | Description |
|---------|-------------|
| `/plugins list` | List installed plugins |
| `/plugins enable <name>` | Enable a plugin |
| `/plugins disable <name>` | Disable a plugin |
| `/plugins update` | Update all plugins |
| `/plugins remove <name>` | Remove a plugin |

---

## Summary

In this module, you learned:

- **Plugin fundamentals**: How plugins extend AI coding tools with commands, hooks, and configurations
- **Discovery**: Where to find plugins and how to evaluate them for safety and quality
- **Installation**: How to install, configure, and manage plugins
- **Creation**: How to build your own plugins with commands, hooks, and configuration
- **Security**: Best practices for plugin permissions and auditing
- **Best practices**: Guidelines for both using and developing plugins

Plugins are a powerful way to customize your AI coding workflow without deep technical modifications, leveraging the community's collective work.

---

## Next Steps

Now that you can extend your tools with plugins, you're ready to learn how to use your AI coding tool programmatically for automation and scripting.

Continue to [Module 13: Programmatic Usage](../13-programmatic-usage/README.md).

---

## Further Reading

- Claude Code Plugins: https://code.claude.com/docs/en/plugins
- Claude Code Plugin Discovery: https://code.claude.com/docs/en/discover-plugins
- OpenCode Plugins: https://opencode.ai/docs/plugins/
- OpenCode Ecosystem: https://opencode.ai/docs/ecosystem/
- Semantic Versioning: https://semver.org/
