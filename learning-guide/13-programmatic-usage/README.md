# Module 13: Programmatic Usage

> *"Automation is not about replacing humans, but about freeing them to do what humans do best."*

**Duration:** 4-5 hours  
**Type:** Advanced Feature  
**Prerequisites:** [Module 12: Plugins](../12-plugins/README.md)

---

## Overview

While interactive sessions are great for exploration and complex tasks, many workflows benefit from programmatic control of your AI coding tool. Headless mode, SDKs, and scripting capabilities let you integrate AI assistance into automated pipelines, batch processing, and custom applications.

This module teaches you how to use your AI coding tool programmatically—running commands from scripts, building automation workflows, and integrating with existing toolchains. These skills are essential for the CI/CD integration covered in the next module.

Understanding programmatic usage transforms your AI assistant from a conversational tool into a powerful automation component that can be orchestrated alongside your existing development infrastructure.

**What you will learn:**
- Running AI coding tools in headless (non-interactive) mode
- Using the SDK for programmatic control
- Building automation scripts and workflows
- Piping input/output for shell integration
- Output formats and parsing for downstream processing

---

## Table of Contents

- [Part 1: Headless Mode Basics](#part-1-headless-mode-basics)
- [Part 2: Command Line Options](#part-2-command-line-options)
- [Part 3: SDK Usage](#part-3-sdk-usage)
- [Part 4: Automation Scripts](#part-4-automation-scripts)
- [Part 5: Output Formats and Parsing](#part-5-output-formats-and-parsing)
- [Part 6: Advanced Automation Patterns](#part-6-advanced-automation-patterns)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Headless Mode Basics

### What is Headless Mode?

Headless mode runs your AI coding tool without an interactive terminal interface. Instead of typing prompts and seeing responses in real-time, you provide input via command-line arguments or stdin and receive output via stdout.

```
┌─────────────────────────────────────────────────────────────────┐
│                INTERACTIVE VS HEADLESS                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  INTERACTIVE MODE                                               │
│  ┌─────────────────────────────────────┐                       │
│  │ > What's in this project?           │ ◀── You type         │
│  │                                     │                        │
│  │ This is a React project with...     │ ◀── Agent responds   │
│  │                                     │                        │
│  │ > Update the README                 │ ◀── Back and forth   │
│  │                                     │                        │
│  │ I'll update the README...           │                        │
│  └─────────────────────────────────────┘                       │
│                                                                  │
│  HEADLESS MODE                                                  │
│  ┌─────────────────────────────────────┐                       │
│  │ $ opencode --prompt "Update README" │ ◀── Single command   │
│  │                                     │                        │
│  │ Updated README.md with project...   │ ◀── Output, done     │
│  │ $                                   │                        │
│  └─────────────────────────────────────┘                       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### When to Use Headless Mode

| Use Case | Example |
|----------|---------|
| **Automation scripts** | Daily code review script |
| **CI/CD pipelines** | PR description generation |
| **Batch processing** | Format all files in a directory |
| **Testing** | Run agent commands in test suites |
| **Integration** | Embed in custom tools |

### Basic Headless Commands

**OpenCode:**
```bash
# Run a single prompt
opencode --prompt "Explain what this project does"

# Run and exit immediately
opencode -p "List all TODO comments in src/"

# Read prompt from file
opencode --prompt-file ./prompts/review.txt

# Pipe input
echo "Summarize the changes in the last commit" | opencode --stdin
```

**Claude Code:**
```bash
# Print mode (headless)
claude --print "Explain what this project does"

# Short form
claude -p "List all TODO comments"

# With specific output format
claude -p "Analyze code quality" --output-format json
```

### Exit Codes

Headless mode returns meaningful exit codes:

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | Invalid arguments |
| 3 | Authentication failure |
| 4 | Rate limit exceeded |
| 5 | Context overflow |
| 124 | Timeout |

```bash
# Check exit code in scripts
opencode -p "Generate tests for utils.js"
if [ $? -eq 0 ]; then
    echo "Tests generated successfully"
else
    echo "Failed to generate tests"
    exit 1
fi
```

---

## Part 2: Command Line Options

### Common CLI Flags

**OpenCode:**

```bash
# Core options
opencode --prompt "Your prompt"           # Inline prompt
opencode --prompt-file <path>             # Read prompt from file
opencode --stdin                          # Read prompt from stdin
opencode --output <path>                  # Write output to file
opencode --output-format <format>         # Output format (text, json, markdown)

# Execution control
opencode --timeout <ms>                   # Timeout in milliseconds
opencode --max-turns <n>                  # Maximum conversation turns
opencode --no-tools                       # Disable tool use
opencode --tools <list>                   # Enable specific tools only

# Context and model
opencode --model <model>                  # Specify model
opencode --context-file <path>            # Add context from file
opencode --working-dir <path>             # Set working directory

# Output control
opencode --quiet                          # Minimal output
opencode --verbose                        # Detailed output
opencode --no-streaming                   # Disable streaming output
```

**Claude Code:**

```bash
# Core options
claude --print "Your prompt"              # Print mode (headless)
claude -p "Your prompt"                   # Short form
claude --output-format <format>           # json, text, stream-json

# Execution control
claude --timeout <seconds>                # Timeout
claude --max-turns <n>                    # Maximum turns
claude --allowed-tools <list>             # Tool allowlist
claude --disallowed-tools <list>          # Tool denylist

# Context
claude --model <model>                    # Specify model
claude --add-dir <path>                   # Add directory context
```

### Working Directory Control

```bash
# Run in specific directory
opencode --working-dir /path/to/project \
    --prompt "Generate tests for the auth module"

# Or use cd
cd /path/to/project && opencode -p "Generate tests for the auth module"
```

### Model Selection

```bash
# Use specific model
opencode --model claude-sonnet-4-20250514 -p "Complex analysis task"

# Use faster model for simple tasks
opencode --model claude-3-haiku-20240307 -p "Format this JSON file"
```

### Tool Control

```bash
# Disable all tools (chat only)
opencode --no-tools -p "Explain what React hooks do"

# Allow only specific tools
opencode --tools "Read,Grep" -p "Find all API endpoints in this codebase"

# Disable specific tools
opencode --disable-tools "Shell,Write" -p "Analyze this code"
```

### Timeout and Limits

```bash
# Set timeout (milliseconds)
opencode --timeout 60000 -p "Generate comprehensive test suite"

# Limit conversation turns
opencode --max-turns 5 -p "Refactor this file step by step"
```

### Combining Options

```bash
# Complete example with multiple options
opencode \
    --working-dir ./my-project \
    --model claude-sonnet-4-20250514 \
    --timeout 120000 \
    --max-turns 10 \
    --tools "Read,Write,Grep" \
    --output-format json \
    --output ./results/analysis.json \
    --prompt "Analyze code quality and generate a report"
```

---

## Part 3: SDK Usage

### Why Use the SDK?

While CLI is great for simple automation, the SDK provides:
- Fine-grained control over agent behavior
- Event-based streaming responses
- Custom tool implementation
- Better error handling
- Type safety (in TypeScript)

### JavaScript/TypeScript SDK

**Installation:**
```bash
npm install @opencode/sdk
# or
npm install @anthropic-ai/claude-code
```

**Basic Usage:**

```typescript
import { OpenCode } from "@opencode/sdk";

async function main() {
  // Initialize client
  const client = new OpenCode({
    apiKey: process.env.OPENCODE_API_KEY,
    // or provider-specific config
    provider: "anthropic",
    providerApiKey: process.env.ANTHROPIC_API_KEY,
  });

  // Run a simple prompt
  const response = await client.run({
    prompt: "Explain what this project does",
    workingDir: "./my-project",
  });

  console.log(response.text);
}

main();
```

**With Streaming:**

```typescript
import { OpenCode } from "@opencode/sdk";

async function streamExample() {
  const client = new OpenCode();

  // Stream responses
  const stream = await client.stream({
    prompt: "Generate a comprehensive test suite for auth.ts",
    workingDir: "./src",
  });

  for await (const event of stream) {
    switch (event.type) {
      case "text":
        process.stdout.write(event.content);
        break;
      case "tool_use":
        console.log(`\nUsing tool: ${event.tool} with ${JSON.stringify(event.input)}`);
        break;
      case "tool_result":
        console.log(`Tool result: ${event.output.substring(0, 100)}...`);
        break;
      case "error":
        console.error(`Error: ${event.message}`);
        break;
      case "done":
        console.log("\nCompleted!");
        break;
    }
  }
}
```

**With Custom Tools:**

```typescript
import { OpenCode, Tool } from "@opencode/sdk";

// Define custom tool
const weatherTool: Tool = {
  name: "get_weather",
  description: "Get current weather for a location",
  inputSchema: {
    type: "object",
    properties: {
      city: { type: "string", description: "City name" },
    },
    required: ["city"],
  },
  execute: async (input: { city: string }) => {
    // Call weather API
    const weather = await fetchWeather(input.city);
    return JSON.stringify(weather);
  },
};

async function customToolExample() {
  const client = new OpenCode();

  const response = await client.run({
    prompt: "What's the weather in Tokyo?",
    tools: [weatherTool],
  });

  console.log(response.text);
}
```

### Python SDK

**Installation:**
```bash
pip install opencode-sdk
# or
pip install anthropic-claude-code
```

**Basic Usage:**

```python
from opencode import OpenCode
import os

# Initialize client
client = OpenCode(
    provider="anthropic",
    api_key=os.environ["ANTHROPIC_API_KEY"]
)

# Run a prompt
response = client.run(
    prompt="Explain what this project does",
    working_dir="./my-project"
)

print(response.text)
```

**With Streaming:**

```python
from opencode import OpenCode

client = OpenCode()

# Stream responses
for event in client.stream(
    prompt="Generate tests for auth.py",
    working_dir="./src"
):
    if event.type == "text":
        print(event.content, end="", flush=True)
    elif event.type == "tool_use":
        print(f"\nUsing tool: {event.tool}")
    elif event.type == "error":
        print(f"Error: {event.message}")
```

**Conversation Management:**

```python
from opencode import OpenCode, Conversation

client = OpenCode()

# Create a conversation for multi-turn interaction
conversation = Conversation(client)

# First turn
response1 = conversation.send("What files are in this project?")
print(response1.text)

# Second turn (maintains context)
response2 = conversation.send("Now create tests for the largest file")
print(response2.text)

# Get full history
for message in conversation.history:
    print(f"{message.role}: {message.content[:100]}...")
```

### Error Handling

```typescript
import { OpenCode, OpenCodeError, RateLimitError, AuthError } from "@opencode/sdk";

async function robustExample() {
  const client = new OpenCode();

  try {
    const response = await client.run({
      prompt: "Complex task...",
      timeout: 60000,
    });
    return response.text;
  } catch (error) {
    if (error instanceof RateLimitError) {
      console.log(`Rate limited. Retry after ${error.retryAfter}s`);
      await sleep(error.retryAfter * 1000);
      return robustExample(); // Retry
    }
    if (error instanceof AuthError) {
      console.error("Authentication failed. Check your API key.");
      process.exit(1);
    }
    if (error instanceof OpenCodeError) {
      console.error(`Agent error: ${error.message}`);
      throw error;
    }
    throw error; // Unknown error
  }
}
```

---

## Part 4: Automation Scripts

### Simple Bash Scripts

**Daily Code Review Script:**

```bash
#!/bin/bash
# daily-review.sh - Run daily code review

set -e

PROJECT_DIR="${1:-.}"
OUTPUT_DIR="./reviews"
DATE=$(date +%Y-%m-%d)

mkdir -p "$OUTPUT_DIR"

echo "Running daily code review for $PROJECT_DIR..."

# Get recent changes
CHANGES=$(git -C "$PROJECT_DIR" diff --name-only HEAD~1)

if [ -z "$CHANGES" ]; then
    echo "No changes to review"
    exit 0
fi

# Run code review
opencode \
    --working-dir "$PROJECT_DIR" \
    --output "$OUTPUT_DIR/review-$DATE.md" \
    --output-format markdown \
    --prompt "Review the following changed files for issues, improvements, and best practices:

$CHANGES

Provide:
1. Summary of changes
2. Potential issues
3. Improvement suggestions
4. Security concerns (if any)"

echo "Review saved to $OUTPUT_DIR/review-$DATE.md"
```

**Batch File Processing:**

```bash
#!/bin/bash
# batch-document.sh - Generate documentation for all files

set -e

INPUT_DIR="${1:-./src}"
OUTPUT_DIR="${2:-./docs/generated}"

mkdir -p "$OUTPUT_DIR"

# Find all source files
find "$INPUT_DIR" -name "*.ts" -o -name "*.js" | while read -r file; do
    filename=$(basename "$file" | sed 's/\.[^.]*$//')
    output_file="$OUTPUT_DIR/${filename}.md"
    
    echo "Documenting: $file"
    
    opencode \
        --prompt "Generate comprehensive documentation for this file: $file
        
Include:
- Purpose and overview
- Function/class descriptions
- Parameters and return types
- Usage examples
- Related files" \
        --output "$output_file" \
        --output-format markdown \
        --quiet
    
    echo "  → $output_file"
done

echo "Documentation complete!"
```

### Python Automation

**Multi-File Analysis:**

```python
#!/usr/bin/env python3
"""analyze_project.py - Comprehensive project analysis"""

import os
import json
from pathlib import Path
from opencode import OpenCode

def analyze_project(project_dir: str) -> dict:
    client = OpenCode()
    
    # Gather project info
    src_files = list(Path(project_dir).rglob("*.py"))
    
    results = {
        "summary": None,
        "files": {},
        "recommendations": None
    }
    
    # Analyze each file
    for file_path in src_files:
        print(f"Analyzing: {file_path}")
        
        response = client.run(
            prompt=f"""Analyze this Python file and provide:
1. Purpose (1-2 sentences)
2. Complexity score (1-10)
3. Top 3 issues
4. Top 3 improvements

File: {file_path}""",
            working_dir=str(project_dir),
            output_format="json"
        )
        
        results["files"][str(file_path)] = json.loads(response.text)
    
    # Generate overall summary
    print("Generating project summary...")
    
    summary_response = client.run(
        prompt=f"""Based on the project in {project_dir}:

1. Provide a high-level summary
2. Identify architectural patterns
3. List key dependencies
4. Suggest priority improvements

Be concise but thorough.""",
        working_dir=str(project_dir)
    )
    
    results["summary"] = summary_response.text
    
    return results

if __name__ == "__main__":
    import sys
    
    project = sys.argv[1] if len(sys.argv) > 1 else "."
    results = analyze_project(project)
    
    with open("analysis-report.json", "w") as f:
        json.dump(results, f, indent=2)
    
    print("Analysis complete! See analysis-report.json")
```

### Node.js Automation

**Test Generation Pipeline:**

```javascript
#!/usr/bin/env node
// generate-tests.js - Generate tests for changed files

const { OpenCode } = require("@opencode/sdk");
const { execSync } = require("child_process");
const fs = require("fs").promises;
const path = require("path");

async function getChangedFiles() {
  const output = execSync("git diff --name-only HEAD~1", {
    encoding: "utf-8",
  });
  return output
    .split("\n")
    .filter((f) => f.endsWith(".ts") || f.endsWith(".js"))
    .filter((f) => !f.includes(".test.") && !f.includes(".spec."));
}

async function generateTests(client, filePath) {
  const testPath = filePath.replace(/\.(ts|js)$/, ".test.$1");

  // Check if test already exists
  try {
    await fs.access(testPath);
    console.log(`  Test exists: ${testPath}`);
    return null;
  } catch {
    // Test doesn't exist, generate it
  }

  console.log(`  Generating: ${testPath}`);

  const response = await client.run({
    prompt: `Generate comprehensive unit tests for: ${filePath}

Requirements:
- Use Jest or Vitest
- Cover all exported functions
- Include edge cases
- Include error cases
- Add meaningful descriptions

Output ONLY the test file contents, no explanations.`,
    tools: ["Read"], // Only allow reading
  });

  await fs.writeFile(testPath, response.text);
  return testPath;
}

async function main() {
  const client = new OpenCode();

  console.log("Finding changed files...");
  const changedFiles = await getChangedFiles();

  if (changedFiles.length === 0) {
    console.log("No source files changed.");
    return;
  }

  console.log(`Found ${changedFiles.length} changed files:`);
  changedFiles.forEach((f) => console.log(`  - ${f}`));

  console.log("\nGenerating tests...");
  const generated = [];

  for (const file of changedFiles) {
    const testPath = await generateTests(client, file);
    if (testPath) {
      generated.push(testPath);
    }
  }

  console.log(`\nGenerated ${generated.length} test files:`);
  generated.forEach((f) => console.log(`  - ${f}`));
}

main().catch(console.error);
```

---

## Part 5: Output Formats and Parsing

### Available Output Formats

| Format | Use Case | Parsing |
|--------|----------|---------|
| `text` | Human readable, scripts | Simple string |
| `json` | Structured data, APIs | JSON.parse |
| `markdown` | Documentation | Markdown parser |
| `stream-json` | Real-time processing | Line-by-line JSON |

### Text Format

```bash
# Default text output
opencode -p "List all functions in utils.ts"

# Capture in variable
RESULT=$(opencode -p "Summarize this file")
echo "$RESULT"
```

### JSON Format

```bash
# Get JSON output
opencode -p "Analyze this codebase" --output-format json

# Parse with jq
opencode -p "List all files with issues" --output-format json | \
    jq '.files[] | select(.issues > 0) | .name'
```

**JSON Structure:**

```json
{
  "id": "resp_abc123",
  "text": "The analysis shows...",
  "model": "claude-sonnet-4-20250514",
  "usage": {
    "input_tokens": 1234,
    "output_tokens": 567
  },
  "tools_used": [
    {
      "name": "Read",
      "input": { "path": "src/index.ts" }
    }
  ],
  "metadata": {
    "duration_ms": 2345,
    "turns": 3
  }
}
```

### Streaming JSON Format

For long-running operations, streaming JSON provides events as they occur:

```bash
opencode -p "Generate comprehensive test suite" --output-format stream-json
```

**Event Types:**

```json
{"type": "start", "id": "resp_abc123", "timestamp": "2026-01-19T10:00:00Z"}
{"type": "text", "content": "I'll analyze the codebase..."}
{"type": "tool_start", "tool": "Read", "input": {"path": "src/index.ts"}}
{"type": "tool_end", "tool": "Read", "duration_ms": 123}
{"type": "text", "content": "Based on the code..."}
{"type": "done", "usage": {"input_tokens": 1234, "output_tokens": 567}}
```

**Processing Stream:**

```bash
# Process events in real-time
opencode -p "Complex task" --output-format stream-json | while read -r line; do
    TYPE=$(echo "$line" | jq -r '.type')
    
    case "$TYPE" in
        text)
            CONTENT=$(echo "$line" | jq -r '.content')
            echo -n "$CONTENT"
            ;;
        tool_start)
            TOOL=$(echo "$line" | jq -r '.tool')
            echo "[Using: $TOOL]"
            ;;
        done)
            TOKENS=$(echo "$line" | jq '.usage.output_tokens')
            echo -e "\n[Done - $TOKENS tokens]"
            ;;
    esac
done
```

### Markdown Format

```bash
# Generate markdown documentation
opencode -p "Document this API" --output-format markdown --output api-docs.md
```

### Parsing in Different Languages

**Bash + jq:**

```bash
#!/bin/bash
# Parse JSON response

RESPONSE=$(opencode -p "Analyze code quality" --output-format json)

# Extract specific fields
SUMMARY=$(echo "$RESPONSE" | jq -r '.text')
TOKENS=$(echo "$RESPONSE" | jq '.usage.input_tokens + .usage.output_tokens')

echo "Summary: $SUMMARY"
echo "Total tokens: $TOKENS"
```

**Python:**

```python
import subprocess
import json

# Run and capture JSON
result = subprocess.run(
    ["opencode", "-p", "Analyze code quality", "--output-format", "json"],
    capture_output=True,
    text=True
)

data = json.loads(result.stdout)

print(f"Analysis: {data['text']}")
print(f"Tokens used: {data['usage']['input_tokens'] + data['usage']['output_tokens']}")
```

**JavaScript:**

```javascript
const { execSync } = require("child_process");

const output = execSync(
  'opencode -p "Analyze code quality" --output-format json',
  { encoding: "utf-8" }
);

const data = JSON.parse(output);

console.log(`Analysis: ${data.text}`);
console.log(`Tokens: ${data.usage.input_tokens + data.usage.output_tokens}`);
```

---

## Part 6: Advanced Automation Patterns

### Pattern 1: Pipeline Processing

Chain multiple agent operations together:

```bash
#!/bin/bash
# pipeline.sh - Multi-stage processing pipeline

set -e

FILE=$1

# Stage 1: Analyze
echo "Stage 1: Analyzing..."
ANALYSIS=$(opencode -p "Analyze this file for issues: $FILE" --output-format json)
ISSUES=$(echo "$ANALYSIS" | jq -r '.text')

# Stage 2: Fix issues
echo "Stage 2: Fixing issues..."
opencode -p "Fix these issues in $FILE:

$ISSUES

Make minimal changes to address each issue." --quiet

# Stage 3: Add tests
echo "Stage 3: Generating tests..."
opencode -p "Generate tests for the fixed version of $FILE" --quiet

# Stage 4: Document
echo "Stage 4: Updating documentation..."
opencode -p "Update the documentation for $FILE based on changes made" --quiet

echo "Pipeline complete!"
```

### Pattern 2: Parallel Processing

Process multiple files in parallel:

```bash
#!/bin/bash
# parallel-process.sh - Process files in parallel

MAX_PARALLEL=4
RESULTS_DIR="./results"

mkdir -p "$RESULTS_DIR"

process_file() {
    local file=$1
    local output="$RESULTS_DIR/$(basename "$file").analysis.json"
    
    opencode \
        -p "Analyze and document: $file" \
        --output-format json \
        --output "$output" \
        --quiet
    
    echo "Completed: $file"
}

export -f process_file
export RESULTS_DIR

# Find all TypeScript files and process in parallel
find ./src -name "*.ts" | \
    xargs -P "$MAX_PARALLEL" -I {} bash -c 'process_file "{}"'

echo "All files processed!"
```

### Pattern 3: Conditional Workflows

```bash
#!/bin/bash
# conditional-workflow.sh

set -e

FILE=$1

# Check file type and route accordingly
case "$FILE" in
    *.test.ts|*.spec.ts)
        echo "Test file detected - analyzing test coverage"
        opencode -p "Analyze test coverage and suggest improvements for: $FILE"
        ;;
    *.ts)
        echo "Source file detected - full analysis"
        opencode -p "Perform comprehensive code review of: $FILE"
        ;;
    *.md)
        echo "Documentation detected - checking accuracy"
        opencode -p "Verify documentation accuracy and suggest updates for: $FILE"
        ;;
    *)
        echo "Unknown file type: $FILE"
        exit 1
        ;;
esac
```

### Pattern 4: Error Recovery

```bash
#!/bin/bash
# resilient-script.sh - Handle errors gracefully

MAX_RETRIES=3
RETRY_DELAY=5

run_with_retry() {
    local prompt=$1
    local attempt=1
    
    while [ $attempt -le $MAX_RETRIES ]; do
        echo "Attempt $attempt of $MAX_RETRIES..."
        
        if opencode -p "$prompt" --timeout 60000; then
            return 0
        fi
        
        EXIT_CODE=$?
        
        case $EXIT_CODE in
            4)  # Rate limited
                echo "Rate limited. Waiting ${RETRY_DELAY}s..."
                sleep $RETRY_DELAY
                RETRY_DELAY=$((RETRY_DELAY * 2))  # Exponential backoff
                ;;
            124)  # Timeout
                echo "Timeout. Retrying..."
                ;;
            *)
                echo "Error code $EXIT_CODE. Retrying..."
                ;;
        esac
        
        attempt=$((attempt + 1))
    done
    
    echo "All retries failed"
    return 1
}

# Use in script
run_with_retry "Generate comprehensive documentation for this project"
```

### Pattern 5: Context Accumulation

Build context across multiple interactions:

```python
#!/usr/bin/env python3
"""context-accumulator.py - Build context progressively"""

from opencode import OpenCode, Conversation

def progressive_analysis(project_dir: str):
    client = OpenCode()
    conv = Conversation(client, working_dir=project_dir)
    
    # Step 1: Understand structure
    print("Understanding project structure...")
    conv.send("List and briefly describe the main files and directories in this project")
    
    # Step 2: Identify key components
    print("Identifying key components...")
    conv.send("What are the main components/modules? How do they interact?")
    
    # Step 3: Find potential issues
    print("Finding potential issues...")
    conv.send("Based on what you've learned, what are the potential issues or areas for improvement?")
    
    # Step 4: Generate recommendations
    print("Generating recommendations...")
    response = conv.send("""Create a prioritized action plan:
1. Critical issues to fix
2. Improvements to make
3. Features to consider

Format as a markdown checklist.""")
    
    return response.text

if __name__ == "__main__":
    import sys
    project = sys.argv[1] if len(sys.argv) > 1 else "."
    
    plan = progressive_analysis(project)
    
    with open("action-plan.md", "w") as f:
        f.write(plan)
    
    print("Action plan saved to action-plan.md")
```

### Pattern 6: Monitoring and Logging

```python
#!/usr/bin/env python3
"""monitored-execution.py - Execute with monitoring"""

import time
import json
from datetime import datetime
from opencode import OpenCode

class MonitoredExecution:
    def __init__(self, log_file: str = "execution.log"):
        self.client = OpenCode()
        self.log_file = log_file
        self.stats = {
            "total_runs": 0,
            "total_tokens": 0,
            "total_time_ms": 0,
            "errors": 0
        }
    
    def log(self, event: dict):
        event["timestamp"] = datetime.now().isoformat()
        with open(self.log_file, "a") as f:
            f.write(json.dumps(event) + "\n")
    
    def run(self, prompt: str, **kwargs) -> str:
        start = time.time()
        
        self.log({
            "type": "start",
            "prompt": prompt[:100] + "..." if len(prompt) > 100 else prompt
        })
        
        try:
            response = self.client.run(prompt=prompt, **kwargs)
            
            duration = int((time.time() - start) * 1000)
            tokens = response.usage.get("input_tokens", 0) + response.usage.get("output_tokens", 0)
            
            self.stats["total_runs"] += 1
            self.stats["total_tokens"] += tokens
            self.stats["total_time_ms"] += duration
            
            self.log({
                "type": "success",
                "duration_ms": duration,
                "tokens": tokens
            })
            
            return response.text
            
        except Exception as e:
            self.stats["errors"] += 1
            self.log({
                "type": "error",
                "error": str(e)
            })
            raise
    
    def get_stats(self) -> dict:
        return self.stats

# Usage
if __name__ == "__main__":
    executor = MonitoredExecution()
    
    result = executor.run("Analyze this codebase")
    print(result)
    
    print(f"\nStats: {executor.get_stats()}")
```

---

## Exercises

### Exercise 13.1: Basic Headless Usage

Practice basic headless mode commands.

**Requirements:**
1. Run a simple prompt in headless mode
2. Capture the output to a variable
3. Run with a timeout of 30 seconds
4. Check the exit code and handle errors
5. Pipe input from a file

### Exercise 13.2: Create an Automation Script

Build a script that automates a common task.

**Requirements:**
1. Create a script that finds all TODO comments in a project
2. Use headless mode to analyze each file with TODOs
3. Generate a prioritized task list
4. Output to a markdown file
5. Include error handling

### Exercise 13.3: SDK Integration

Use the SDK to build a more complex integration.

**Requirements:**
1. Install and set up the SDK
2. Create a conversation that spans multiple turns
3. Use streaming to show progress
4. Handle errors appropriately
5. Log all interactions

### Exercise 13.4: Output Format Processing

Work with different output formats.

**Requirements:**
1. Get output in JSON format
2. Parse specific fields from the response
3. Process streaming JSON output
4. Convert between formats (JSON to markdown)
5. Handle malformed output

### Exercise 13.5: Parallel Processing

Build a parallel processing workflow.

**Requirements:**
1. Find all source files in a project
2. Process up to 4 files in parallel
3. Aggregate results into a single report
4. Handle failures in individual files
5. Measure and report total time

### Exercise 13.6: Complete Automation Pipeline

Build a comprehensive automation pipeline.

**Requirements:**
1. Watch for file changes in a directory
2. Automatically analyze changed files
3. Generate improvement suggestions
4. Create a daily summary report
5. Send notifications for critical issues

---

## Knowledge Check

Answer these questions to confirm your understanding:

1. What is headless mode and when would you use it instead of interactive mode?

2. What are the common exit codes returned by headless mode and what do they mean?

3. How do you specify which tools the agent can use in headless mode?

4. What are the advantages of using the SDK over CLI commands for automation?

5. How do you handle rate limiting in automated scripts?

6. What is the difference between JSON and stream-JSON output formats? When would you use each?

7. How do you build context across multiple prompts in an automation script?

8. What strategies can you use for parallel processing with AI agents?

9. How do you implement error recovery and retries in automation scripts?

10. What monitoring and logging considerations are important for production automation?

---

## Platform Comparison

| Concept | Claude Code | OpenCode | Notes |
|---------|-------------|----------|-------|
| Headless flag | `--print` / `-p` | `--prompt` / `-p` | Similar but different flags |
| Output format | `--output-format` | `--output-format` | Same options |
| Timeout | `--timeout` (seconds) | `--timeout` (ms) | Different units |
| Tool control | `--allowed-tools` | `--tools` | Similar concept |
| SDK | @anthropic-ai/claude-code | @opencode/sdk | Different packages |
| JSON output | Supported | Supported | Same structure |
| Streaming | Supported | Supported | Same event types |
| Exit codes | Standard | Standard | Same meanings |

---

## Quick Reference

### CLI Quick Reference

```bash
# Basic headless
opencode -p "Your prompt"
claude --print "Your prompt"

# With output file
opencode -p "..." --output result.txt

# JSON output
opencode -p "..." --output-format json

# With timeout (opencode uses ms, claude uses s)
opencode -p "..." --timeout 60000
claude -p "..." --timeout 60

# Limited tools
opencode -p "..." --tools "Read,Grep"

# Working directory
opencode -p "..." --working-dir /path/to/project
```

### Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | Invalid arguments |
| 3 | Authentication failure |
| 4 | Rate limit exceeded |
| 5 | Context overflow |
| 124 | Timeout |

### SDK Quick Reference

```typescript
// TypeScript
import { OpenCode } from "@opencode/sdk";
const client = new OpenCode();
const response = await client.run({ prompt: "..." });
```

```python
# Python
from opencode import OpenCode
client = OpenCode()
response = client.run(prompt="...")
```

### Output Formats

| Format | Flag | Use Case |
|--------|------|----------|
| text | `--output-format text` | Human readable |
| json | `--output-format json` | Parsing, APIs |
| markdown | `--output-format markdown` | Documentation |
| stream-json | `--output-format stream-json` | Real-time |

---

## Summary

In this module, you learned:

- **Headless mode**: Running AI coding tools without interactive input for automation
- **CLI options**: Controlling execution with command-line flags for timeout, tools, and output
- **SDK usage**: Programmatic control using JavaScript/TypeScript and Python SDKs
- **Automation scripts**: Building shell scripts and programs that leverage AI assistance
- **Output formats**: Working with text, JSON, and streaming outputs for downstream processing
- **Advanced patterns**: Pipelines, parallel processing, error recovery, and monitoring

Programmatic usage is the foundation for integrating AI coding tools into larger workflows and automation systems.

---

## Next Steps

Now that you can use your AI coding tool programmatically, you're ready to apply these skills to one of the most impactful areas: CI/CD integration.

Continue to [Module 14: CI/CD Integration](../14-cicd-integration/README.md).

---

## Further Reading

- Claude Code Headless Mode: https://code.claude.com/docs/en/headless
- OpenCode CLI Reference: https://opencode.ai/docs/cli/
- OpenCode SDK: https://opencode.ai/docs/sdk/
- Shell Scripting Best Practices
- JSON Processing with jq: https://stedolan.github.io/jq/
