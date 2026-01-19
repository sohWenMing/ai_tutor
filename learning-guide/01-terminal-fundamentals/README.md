# Module 01: Terminal Fundamentals

> *"The command line is the most powerful interface between human and machine."*

**Duration:** 2-3 hours  
**Type:** Practical Foundations  
**Prerequisites:** None

---

## Overview

Agentic coding tools live in the terminal. Before you can use them effectively, you need to be comfortable with basic terminal operations. This module teaches the essential commands and concepts you'll use every day.

Don't worry if you've never used a terminal before — we start from the basics and build up systematically.

**What you will learn:**
- Why terminal skills matter for agentic coding
- Essential navigation and file commands
- Environment variables and PATH
- Shell basics (bash/zsh)
- Pipes, redirection, and command chaining
- Reading output and error messages
- Choosing a terminal emulator

---

## Table of Contents

- [Part 1: Why Terminal Matters](#part-1-why-terminal-matters)
- [Part 2: Essential Commands](#part-2-essential-commands)
- [Part 3: Environment Variables and PATH](#part-3-environment-variables-and-path)
- [Part 4: Shell Basics](#part-4-shell-basics)
- [Part 5: Pipes and Redirection](#part-5-pipes-and-redirection)
- [Part 6: Reading Output and Errors](#part-6-reading-output-and-errors)
- [Part 7: Terminal Emulators](#part-7-terminal-emulators)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Platform Comparison](#platform-comparison)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Why Terminal Matters

### Agentic Tools Are Terminal-Native

Both Claude Code and OpenCode are command-line programs. You run them from a terminal:

```bash
# Claude Code
claude

# OpenCode
opencode
```

Everything the agent does — reading files, writing code, running commands — happens through the terminal. If you're uncomfortable with the terminal, you'll be uncomfortable with agentic coding.

### Terminal Skills You'll Use

| Agentic Action | Terminal Skill Required |
|----------------|------------------------|
| Agent reads a file | You need to know file paths |
| Agent runs tests | You need to understand command output |
| Agent creates files | You need to verify in the filesystem |
| Agent installs packages | You need to understand package managers |
| Agent searches code | You need to interpret search results |
| Agent encounters error | You need to read error messages |

### GUI vs. Terminal

```
GUI (Graphical Interface):
┌──────────────────────────────────────┐
│  📁 Documents                        │
│  ├── 📁 project                      │
│  │   ├── 📄 index.js                 │
│  │   └── 📄 package.json             │
│  └── 📁 other                        │
└──────────────────────────────────────┘
Click... click... click... (slow, visual)


Terminal (Command Line):
$ cd Documents/project && ls
index.js  package.json
$ cat index.js | head -5
(instant, scriptable, powerful)
```

The terminal is faster, more powerful, and more scriptable. It's how professionals work.

---

## Part 2: Essential Commands

### Navigation Commands

**`pwd` — Print Working Directory**

Shows where you currently are in the filesystem.

```bash
$ pwd
/home/user/projects/myapp
```

**`cd` — Change Directory**

Move to a different location.

```bash
$ cd /home/user        # Absolute path (starts with /)
$ cd projects          # Relative path (from current location)
$ cd ..                # Go up one level
$ cd ../..             # Go up two levels
$ cd ~                 # Go to home directory
$ cd -                 # Go to previous directory
```

**`ls` — List Contents**

See what's in a directory.

```bash
$ ls                   # Basic listing
file1.txt  file2.txt  folder/

$ ls -l                # Long format (permissions, size, date)
-rw-r--r--  1 user  staff   1234 Jan 19 10:00 file1.txt
-rw-r--r--  1 user  staff   5678 Jan 19 09:30 file2.txt
drwxr-xr-x  3 user  staff     96 Jan 18 14:20 folder/

$ ls -la               # Include hidden files (start with .)
.gitignore  .env  file1.txt  file2.txt  folder/

$ ls -lh               # Human-readable sizes
-rw-r--r--  1 user  staff   1.2K Jan 19 10:00 file1.txt

$ ls *.js              # Pattern matching (all .js files)
index.js  app.js  utils.js
```

### File Operations

**`cat` — Display File Contents**

```bash
$ cat file.txt         # Show entire file
$ cat -n file.txt      # Show with line numbers
```

**`head` / `tail` — Show Beginning/End**

```bash
$ head file.txt        # First 10 lines
$ head -20 file.txt    # First 20 lines
$ tail file.txt        # Last 10 lines
$ tail -f log.txt      # Follow file (live updates)
```

**`touch` — Create Empty File**

```bash
$ touch newfile.txt    # Creates empty file (or updates timestamp)
```

**`mkdir` — Make Directory**

```bash
$ mkdir newfolder      # Create single directory
$ mkdir -p a/b/c       # Create nested directories
```

**`cp` — Copy**

```bash
$ cp file.txt copy.txt           # Copy file
$ cp -r folder/ newfolder/       # Copy directory recursively
```

**`mv` — Move/Rename**

```bash
$ mv old.txt new.txt             # Rename file
$ mv file.txt folder/            # Move file to folder
$ mv folder1/ folder2/           # Move/rename directory
```

**`rm` — Remove**

```bash
$ rm file.txt                    # Delete file
$ rm -r folder/                  # Delete directory recursively
$ rm -rf folder/                 # Force delete (DANGEROUS - no confirmation!)
```

⚠️ **Warning:** `rm` is permanent. There's no trash can. Be careful.

### Viewing and Searching

**`grep` — Search Content**

```bash
$ grep "error" log.txt           # Find lines containing "error"
$ grep -r "TODO" .               # Search recursively in current directory
$ grep -n "function" file.js     # Show line numbers
$ grep -i "error" log.txt        # Case-insensitive search
```

**`find` — Search Files**

```bash
$ find . -name "*.js"            # Find all .js files
$ find . -type d -name "test"    # Find directories named "test"
$ find . -mtime -1               # Files modified in last day
```

---

## Part 3: Environment Variables and PATH

### What Are Environment Variables?

Environment variables are key-value pairs that configure your shell session. They control how programs behave.

```bash
$ echo $HOME           # Your home directory
/home/user

$ echo $USER           # Your username
user

$ echo $SHELL          # Your default shell
/bin/bash
```

### Setting Environment Variables

**Temporary (current session only):**

```bash
$ export MY_VAR="hello"
$ echo $MY_VAR
hello
```

**Permanent (add to shell config file):**

```bash
# Add to ~/.bashrc (bash) or ~/.zshrc (zsh)
export MY_VAR="hello"
export API_KEY="your-key-here"
```

### The PATH Variable

PATH tells your shell where to find executable programs.

```bash
$ echo $PATH
/usr/local/bin:/usr/bin:/bin:/home/user/.local/bin
```

When you type a command, the shell searches these directories in order:

```
Command: opencode

Search order:
1. /usr/local/bin/opencode    ← Found? Run it.
2. /usr/bin/opencode          ← Not found, try next.
3. /bin/opencode              ← Not found, try next.
4. /home/user/.local/bin/opencode
```

**Adding to PATH:**

```bash
# Add to ~/.bashrc or ~/.zshrc
export PATH="$PATH:/new/directory"

# Or prepend (search first)
export PATH="/new/directory:$PATH"
```

### Environment Variables for Agentic Coding

These are commonly needed:

```bash
# API keys (NEVER commit these!)
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."

# Node.js version manager
export NVM_DIR="$HOME/.nvm"

# Python virtual environments
export VIRTUAL_ENV="$HOME/.venv"
```

---

## Part 4: Shell Basics

### What Is a Shell?

A shell is a program that interprets your commands. Common shells:

| Shell | Description | Config File |
|-------|-------------|-------------|
| **bash** | Most common, default on Linux | `~/.bashrc` |
| **zsh** | Default on macOS, more features | `~/.zshrc` |
| **fish** | User-friendly, modern | `~/.config/fish/config.fish` |

Check your current shell:

```bash
$ echo $SHELL
/bin/zsh
```

### Shell Configuration Files

When you open a terminal, these files run automatically:

```
Login shell (when you log in):
~/.bash_profile (bash)
~/.zprofile (zsh)

Interactive shell (each new terminal):
~/.bashrc (bash)
~/.zshrc (zsh)
```

**Common configurations to add:**

```bash
# ~/.bashrc or ~/.zshrc

# Aliases (shortcuts)
alias ll="ls -la"
alias gs="git status"
alias gd="git diff"

# Environment variables
export EDITOR="vim"
export ANTHROPIC_API_KEY="your-key"

# PATH additions
export PATH="$PATH:$HOME/.local/bin"
```

After editing, reload the config:

```bash
$ source ~/.bashrc    # or ~/.zshrc
```

### Command History

```bash
$ history              # Show command history
$ !!                   # Run last command
$ !grep                # Run last command starting with "grep"
$ ctrl+r               # Search history interactively
```

### Tab Completion

Press `Tab` to autocomplete:

```bash
$ cd Doc<Tab>
$ cd Documents/

$ ls *.js<Tab><Tab>    # Show all matches
index.js  app.js  utils.js
```

---

## Part 5: Pipes and Redirection

### Pipes: Connecting Commands

The pipe `|` sends the output of one command as input to another.

```bash
# Find all .js files, then search for "function"
$ find . -name "*.js" | xargs grep "function"

# List files, sort, show top 10
$ ls -la | sort -k5 -n | head -10

# Count lines in a file
$ cat file.txt | wc -l
```

```
Pipe Visualization:

┌──────────┐     ┌──────────┐     ┌──────────┐
│ Command1 │────►│ Command2 │────►│ Command3 │
│  (cat)   │ │   │  (grep)  │ │   │  (wc)    │
└──────────┘ │   └──────────┘ │   └──────────┘
             │                │
          output           output
          becomes          becomes
          input            input
```

### Output Redirection

**`>` — Write to file (overwrite)**

```bash
$ echo "hello" > file.txt         # Creates/overwrites file
$ ls -la > directory-listing.txt
```

**`>>` — Append to file**

```bash
$ echo "line 2" >> file.txt       # Adds to end of file
```

**`<` — Read from file**

```bash
$ sort < unsorted.txt             # Sort reads from file
```

### Error Redirection

Commands have two outputs:
- **stdout** (standard output) — normal output
- **stderr** (standard error) — error messages

```bash
# Redirect stdout only
$ command > output.txt

# Redirect stderr only
$ command 2> errors.txt

# Redirect both
$ command > output.txt 2>&1

# Discard output (send to /dev/null)
$ command > /dev/null 2>&1
```

### Command Chaining

**`&&` — Run next if previous succeeded**

```bash
$ npm install && npm test         # Only runs test if install succeeds
```

**`||` — Run next if previous failed**

```bash
$ command || echo "Command failed"
```

**`;` — Run regardless of success/failure**

```bash
$ command1 ; command2             # Always runs command2
```

---

## Part 6: Reading Output and Errors

### Understanding Exit Codes

Every command returns an exit code:
- `0` = success
- Non-zero = failure (different numbers mean different errors)

```bash
$ ls existing-file.txt
existing-file.txt
$ echo $?                # Show exit code
0

$ ls nonexistent-file.txt
ls: nonexistent-file.txt: No such file or directory
$ echo $?
1
```

### Common Error Patterns

**Permission Denied:**

```bash
$ cat /root/secret.txt
cat: /root/secret.txt: Permission denied

# Solution: Use sudo (if you have permission)
$ sudo cat /root/secret.txt
```

**Command Not Found:**

```bash
$ opencode
bash: opencode: command not found

# Solution: Check if installed, check PATH
$ which opencode
$ echo $PATH
```

**No Such File or Directory:**

```bash
$ cd nonexistent
bash: cd: nonexistent: No such file or directory

# Solution: Check spelling, check path
$ ls
$ pwd
```

**Port Already in Use:**

```bash
$ npm start
Error: listen EADDRINUSE: address already in use :::3000

# Solution: Find and kill the process
$ lsof -i :3000
$ kill -9 <PID>
```

### Reading Stack Traces

Stack traces show where an error occurred:

```
Error: Something went wrong
    at processData (/app/src/utils.js:42:15)
    at handleRequest (/app/src/server.js:28:5)
    at Layer.handle (/app/node_modules/express/lib/router/layer.js:95:5)
```

Read from top to bottom:
1. Error message: "Something went wrong"
2. Originated in: `utils.js` line 42
3. Called from: `server.js` line 28
4. Framework code: `express/lib/router/layer.js`

Focus on YOUR code (the `/app/src/` lines), not library code.

---

## Part 7: Terminal Emulators

A terminal emulator is the application that runs your shell. The default terminals work, but modern alternatives are faster and more customizable.

### Recommendations

| Terminal | Platforms | Pros |
|----------|-----------|------|
| **WezTerm** | All | GPU-accelerated, highly configurable, Lua config |
| **Alacritty** | All | Fastest, minimal, YAML config |
| **Kitty** | macOS/Linux | Fast, feature-rich, images in terminal |
| **Ghostty** | macOS/Linux | New, fast, native feel |
| **Windows Terminal** | Windows | Best for Windows, tabs, profiles |
| **iTerm2** | macOS | Feature-rich, widely used on Mac |

### Key Features to Look For

1. **GPU Acceleration** — Faster rendering, smoother scrolling
2. **Tabs and Splits** — Multiple sessions in one window
3. **Search** — Find text in scrollback
4. **Customizable** — Colors, fonts, keybindings
5. **Unicode Support** — Proper emoji and symbol rendering

### Basic Configuration Example (WezTerm)

```lua
-- ~/.wezterm.lua
local wezterm = require 'wezterm'
local config = {}

config.font = wezterm.font 'JetBrains Mono'
config.font_size = 14.0
config.color_scheme = 'Dracula'
config.enable_tab_bar = true
config.window_padding = { left = 10, right = 10, top = 10, bottom = 10 }

return config
```

### Recommended Fonts for Coding

- **JetBrains Mono** — Designed for code, ligatures
- **Fira Code** — Popular, many ligatures
- **Cascadia Code** — Microsoft's coding font
- **Hack** — Clean, readable
- **Source Code Pro** — Adobe's monospace font

---

## Exercises

### Exercise 1.1: Navigate a Project

1. Create this directory structure:

```
myproject/
├── src/
│   ├── index.js
│   └── utils/
│       └── helpers.js
├── tests/
│   └── index.test.js
└── README.md
```

2. Navigate between directories using only terminal commands
3. List contents at each level
4. Return to the project root

### Exercise 1.2: File Operations

1. Create a file called `notes.txt` with some content
2. Copy it to `notes-backup.txt`
3. Create a directory called `archive`
4. Move the backup into `archive`
5. Rename it to `notes-2024-01-19.txt`
6. List the archive directory to verify

### Exercise 1.3: Set Environment Variables

1. Set a temporary variable `MY_NAME` to your name
2. Echo it to verify
3. Add a permanent alias `ll` for `ls -la` to your shell config
4. Reload your shell config
5. Test the alias

### Exercise 1.4: Pipes and Redirection

1. Create a file with 100 lines of random text
2. Use pipes to:
   - Count the number of lines
   - Sort the lines alphabetically
   - Find lines containing a specific word
   - Show only the first 5 matching lines
3. Save the result to a new file

### Exercise 1.5: Error Investigation

1. Try to run a command that doesn't exist. Note the error.
2. Try to read a file you don't have permission for. Note the error.
3. Run a command successfully and check the exit code.
4. Run a command that fails and check the exit code.

### Exercise 1.6: Terminal Setup

1. Research and install one modern terminal emulator
2. Configure:
   - A programming font
   - A color scheme you like
   - Custom keybindings (if desired)
3. Test that it works with your shell

---

## Knowledge Check

Answer these questions to confirm your understanding:

1. What does `pwd` stand for, and what does it do?

2. What's the difference between `cd ..` and `cd ~`?

3. What flag shows hidden files when using `ls`?

4. How do you set an environment variable that persists across sessions?

5. What is the PATH variable, and why is it important?

6. What's the difference between `>` and `>>` when redirecting output?

7. What does `$?` show you after running a command?

8. What does a pipe (`|`) do?

9. What's the difference between `&&` and `;` when chaining commands?

10. Name two modern terminal emulators and one advantage of each.

---

## Platform Comparison

| Concept | Claude Code | OpenCode | Notes |
|---------|-------------|----------|-------|
| Terminal requirement | Required | Required | Both are CLI tools |
| Shell compatibility | bash/zsh | bash/zsh/fish | Both work with common shells |
| API key variable | `ANTHROPIC_API_KEY` | Provider-specific | OpenCode uses multiple variables |
| Configuration file | `settings.json` | `opencode.json` | Different config locations |

---

## Quick Reference

### Navigation

| Command | Description |
|---------|-------------|
| `pwd` | Print working directory |
| `cd path` | Change directory |
| `cd ..` | Go up one level |
| `cd ~` | Go to home |
| `cd -` | Go to previous |
| `ls` | List files |
| `ls -la` | List all with details |

### File Operations

| Command | Description |
|---------|-------------|
| `touch file` | Create empty file |
| `mkdir dir` | Create directory |
| `mkdir -p a/b/c` | Create nested directories |
| `cp src dest` | Copy file |
| `cp -r src dest` | Copy directory |
| `mv src dest` | Move/rename |
| `rm file` | Delete file |
| `rm -r dir` | Delete directory |

### Viewing Files

| Command | Description |
|---------|-------------|
| `cat file` | Show contents |
| `head file` | First 10 lines |
| `tail file` | Last 10 lines |
| `tail -f file` | Follow updates |
| `less file` | Scrollable view |

### Searching

| Command | Description |
|---------|-------------|
| `grep pattern file` | Search in file |
| `grep -r pattern .` | Search recursively |
| `find . -name "*.js"` | Find files by name |

### Pipes and Redirection

| Syntax | Description |
|--------|-------------|
| `cmd1 \| cmd2` | Pipe output |
| `cmd > file` | Overwrite file |
| `cmd >> file` | Append to file |
| `cmd 2>&1` | Redirect stderr to stdout |
| `cmd && cmd2` | Run if success |
| `cmd \|\| cmd2` | Run if failure |

---

## Summary

In this module, you learned:

- **Why terminal matters**: Agentic tools are terminal-native; you need these skills
- **Essential commands**: Navigation (cd, pwd, ls), file operations (cp, mv, rm), viewing (cat, head, tail), searching (grep, find)
- **Environment variables**: How to set them, what PATH does, API keys for agentic tools
- **Shell basics**: bash vs zsh, config files, aliases, history
- **Pipes and redirection**: Connecting commands, saving output, handling errors
- **Reading errors**: Exit codes, common patterns, stack traces
- **Terminal emulators**: Modern options that improve your workflow

These skills form the foundation for everything that follows.

---

## Next Steps

Now that you're comfortable with the terminal, let's install and configure your agentic coding tools.

Continue to [Module 02: Getting Started](../02-getting-started/README.md).
