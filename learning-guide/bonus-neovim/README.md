# Bonus: Neovim Integration

> *"The best tool is the one that disappears into your workflow."*

**Duration:** 3-4 hours  
**Type:** Optional/IDE Integration  
**Prerequisites:** Module 02: Getting Started, familiarity with Neovim basics

---

## Overview

Neovim users can deeply integrate agentic coding into their editor workflow using the `opencode.nvim` plugin. This bonus module covers installation, configuration, and workflow patterns that make agentic coding feel native to your Neovim environment.

While OpenCode's TUI provides a powerful standalone experience, the Neovim integration allows you to:
- Send code to the agent without leaving your editor
- Receive AI-generated code directly into buffers
- Use familiar keybindings for agent interactions
- Maintain your modal editing flow while collaborating with AI

**What you will learn:**
- Install and configure the opencode.nvim plugin
- Set up keybindings for efficient agent interaction
- Integrate agentic coding into your Neovim workflow
- Combine Neovim's power features with AI assistance

---

## Table of Contents

- [Part 1: Installation](#part-1-installation)
- [Part 2: Basic Configuration](#part-2-basic-configuration)
- [Part 3: Keybindings](#part-3-keybindings)
- [Part 4: Workflow Integration](#part-4-workflow-integration)
- [Part 5: Tips and Tricks](#part-5-tips-and-tricks)
- [Exercises](#exercises)
- [Knowledge Check](#knowledge-check)
- [Quick Reference](#quick-reference)
- [Summary](#summary)
- [Next Steps](#next-steps)

---

## Part 1: Installation

### Prerequisites Check

Before installing the Neovim plugin, ensure you have:

```bash
# Check Neovim version (0.9+ recommended)
nvim --version

# Verify OpenCode is installed and working
opencode --version

# Ensure you have a plugin manager installed
# Common options: lazy.nvim, packer.nvim, vim-plug
```

### Installing with lazy.nvim

The most common modern plugin manager for Neovim:

```lua
-- In your lazy.nvim configuration (usually ~/.config/nvim/lua/plugins/opencode.lua)
return {
  "opencode-ai/opencode.nvim",
  dependencies = {
    "nvim-lua/plenary.nvim",     -- Required for async operations
    "nvim-telescope/telescope.nvim", -- Optional but recommended
  },
  config = function()
    require("opencode").setup({
      -- Configuration options go here
    })
  end,
  -- Load lazily on specific commands or keybindings
  cmd = { "OpenCode", "OpenCodeChat", "OpenCodeInline" },
  keys = {
    { "<leader>oc", desc = "OpenCode" },
  },
}
```

### Installing with packer.nvim

For packer.nvim users:

```lua
-- In your packer configuration
use {
  "opencode-ai/opencode.nvim",
  requires = {
    "nvim-lua/plenary.nvim",
    "nvim-telescope/telescope.nvim",
  },
  config = function()
    require("opencode").setup()
  end
}
```

### Installing with vim-plug

For traditional vim-plug users:

```vim
" In your init.vim or .vimrc
Plug 'nvim-lua/plenary.nvim'
Plug 'nvim-telescope/telescope.nvim'
Plug 'opencode-ai/opencode.nvim'

" After installation, add to your config:
lua require("opencode").setup()
```

### Verifying Installation

After installing, restart Neovim and verify:

```vim
" Check if the plugin loaded
:checkhealth opencode

" Try the main command
:OpenCode
```

---

## Part 2: Basic Configuration

### Minimal Configuration

Start with a minimal working configuration:

```lua
require("opencode").setup({
  -- Use your existing opencode.json settings
  -- The plugin respects your project configuration
})
```

### Full Configuration Options

```lua
require("opencode").setup({
  -- Provider settings (inherits from opencode.json if not specified)
  provider = "anthropic",  -- or "openai", "bedrock", etc.
  model = "claude-sonnet-4-20250514",
  
  -- UI settings
  ui = {
    float = {
      border = "rounded",    -- Border style: "none", "single", "double", "rounded"
      width = 0.8,           -- Float width as percentage of screen
      height = 0.8,          -- Float height as percentage of screen
      title = "OpenCode",    -- Window title
    },
    split = {
      direction = "vertical", -- "vertical" or "horizontal"
      size = 80,              -- Width/height of split
    },
  },
  
  -- Behavior settings
  behavior = {
    auto_close = false,      -- Close window after sending prompt
    insert_mode = true,      -- Start in insert mode in chat buffer
    save_history = true,     -- Save chat history between sessions
  },
  
  -- Integration settings
  integrations = {
    telescope = true,        -- Enable Telescope integration
    treesitter = true,       -- Use Treesitter for code context
    lsp = true,              -- Include LSP diagnostics in context
  },
  
  -- Keybinding prefix (we'll customize these later)
  prefix = "<leader>o",
})
```

### Project-Specific Overrides

The plugin respects your `opencode.json` project configuration:

```
your-project/
├── opencode.json        ← Plugin reads this automatically
├── AGENTS.md
└── src/
```

You can also create Neovim-specific project settings:

```lua
-- .nvim.lua in your project root (loaded by exrc)
-- Override plugin settings for this project
vim.g.opencode_opts = {
  provider = "openai",  -- Use OpenAI for this project
  model = "gpt-4o",
}
```

---

## Part 3: Keybindings

### Default Keybindings

The plugin provides sensible defaults under the `<leader>o` prefix:

| Keybinding | Action | Description |
|------------|--------|-------------|
| `<leader>oo` | `:OpenCode` | Open chat in floating window |
| `<leader>os` | `:OpenCodeSplit` | Open chat in split |
| `<leader>oi` | `:OpenCodeInline` | Inline completion at cursor |
| `<leader>oe` | `:OpenCodeEdit` | Edit selected code |
| `<leader>or` | `:OpenCodeReview` | Review current buffer |
| `<leader>oc` | `:OpenCodeContext` | Add file to context |
| `<leader>ox` | `:OpenCodeClear` | Clear conversation |

### Custom Keybinding Setup

Configure your own keybindings for optimal workflow:

```lua
-- In your Neovim config
local opencode = require("opencode")

-- Normal mode keybindings
vim.keymap.set("n", "<leader>oo", opencode.open, { desc = "Open OpenCode" })
vim.keymap.set("n", "<leader>os", opencode.split, { desc = "OpenCode in split" })
vim.keymap.set("n", "<leader>oc", opencode.clear, { desc = "Clear context" })

-- Visual mode keybindings (for selected code)
vim.keymap.set("v", "<leader>oe", opencode.edit, { desc = "Edit selection" })
vim.keymap.set("v", "<leader>or", opencode.review, { desc = "Review selection" })
vim.keymap.set("v", "<leader>ox", opencode.explain, { desc = "Explain selection" })

-- Quick prompts with predefined templates
vim.keymap.set("n", "<leader>of", function()
  opencode.prompt("Fix any bugs in this file")
end, { desc = "Fix bugs" })

vim.keymap.set("n", "<leader>ot", function()
  opencode.prompt("Write tests for the current function")
end, { desc = "Write tests" })

vim.keymap.set("n", "<leader>od", function()
  opencode.prompt("Add documentation comments")
end, { desc = "Add docs" })
```

### Which-Key Integration

If you use which-key.nvim, register the OpenCode group:

```lua
local wk = require("which-key")

wk.register({
  ["<leader>o"] = {
    name = "+opencode",
    o = { "Open chat" },
    s = { "Open in split" },
    i = { "Inline completion" },
    e = { "Edit code" },
    r = { "Review code" },
    c = { "Add context" },
    x = { "Clear conversation" },
    f = { "Fix bugs" },
    t = { "Write tests" },
    d = { "Add documentation" },
  },
})
```

---

## Part 4: Workflow Integration

### Workflow 1: Quick Fix

When you encounter an error, quickly get AI assistance:

```
Workflow Diagram:
                                                    
    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
    │   Error     │───▶│   <leader>  │───▶│   Apply     │
    │   Occurs    │    │     of      │    │    Fix      │
    └─────────────┘    └─────────────┘    └─────────────┘
           │                  │                  │
           ▼                  ▼                  ▼
      See error in      Agent analyzes     Code is fixed
      diagnostics       context + LSP      in place
```

```lua
-- Quick fix keybinding
vim.keymap.set("n", "<leader>of", function()
  local diagnostics = vim.diagnostic.get(0)  -- Get buffer diagnostics
  if #diagnostics > 0 then
    local context = "Fix these errors:\n"
    for _, d in ipairs(diagnostics) do
      context = context .. string.format("Line %d: %s\n", d.lnum + 1, d.message)
    end
    require("opencode").prompt(context)
  else
    require("opencode").prompt("Check this code for potential bugs")
  end
end, { desc = "Fix with AI" })
```

### Workflow 2: Code Review

Review code before committing:

```lua
-- Review current hunk or buffer
vim.keymap.set("n", "<leader>orb", function()
  -- Review entire buffer
  require("opencode").prompt("Review this code for:\n" ..
    "1. Bugs and edge cases\n" ..
    "2. Performance issues\n" ..
    "3. Security concerns\n" ..
    "4. Code style improvements")
end, { desc = "Review buffer" })

vim.keymap.set("v", "<leader>ors", function()
  -- Review selected code
  require("opencode").review()
end, { desc = "Review selection" })
```

### Workflow 3: Test Generation

Generate tests for the function under cursor:

```lua
vim.keymap.set("n", "<leader>ot", function()
  -- Use Treesitter to get the current function
  local ts_utils = require("nvim-treesitter.ts_utils")
  local node = ts_utils.get_node_at_cursor()
  
  -- Walk up to find function definition
  while node and not node:type():match("function") do
    node = node:parent()
  end
  
  if node then
    local start_row, _, end_row, _ = node:range()
    local lines = vim.api.nvim_buf_get_lines(0, start_row, end_row + 1, false)
    local func_code = table.concat(lines, "\n")
    
    require("opencode").prompt(
      "Write comprehensive unit tests for this function:\n\n" .. func_code
    )
  else
    require("opencode").prompt("Write tests for the main function in this file")
  end
end, { desc = "Generate tests" })
```

### Workflow 4: Documentation Generation

Add documentation to undocumented code:

```lua
vim.keymap.set("v", "<leader>odd", function()
  require("opencode").prompt(
    "Add comprehensive documentation comments to this code. " ..
    "Include:\n" ..
    "- Function/method descriptions\n" ..
    "- Parameter documentation\n" ..
    "- Return value documentation\n" ..
    "- Usage examples where appropriate"
  )
end, { desc = "Document selection" })
```

### Workflow 5: Refactoring

Refactor code with AI assistance:

```lua
-- Refactoring menu using Telescope
vim.keymap.set("v", "<leader>oR", function()
  local actions = {
    { name = "Extract function", prompt = "Extract this code into a well-named function" },
    { name = "Simplify", prompt = "Simplify this code while maintaining functionality" },
    { name = "Add types", prompt = "Add type annotations to this code" },
    { name = "Optimize", prompt = "Optimize this code for performance" },
    { name = "Make idiomatic", prompt = "Refactor to be more idiomatic for this language" },
  }
  
  vim.ui.select(actions, {
    prompt = "Refactoring action:",
    format_item = function(item) return item.name end,
  }, function(choice)
    if choice then
      require("opencode").prompt(choice.prompt)
    end
  end)
end, { desc = "Refactoring menu" })
```

---

## Part 5: Tips and Tricks

### Tip 1: Context-Aware Prompts

Include surrounding context automatically:

```lua
-- Add buffer context before prompting
local function prompt_with_context(prompt)
  local filename = vim.fn.expand("%:t")
  local filetype = vim.bo.filetype
  local line = vim.fn.line(".")
  
  local context = string.format(
    "File: %s (line %d, filetype: %s)\n\n%s",
    filename, line, filetype, prompt
  )
  
  require("opencode").prompt(context)
end
```

### Tip 2: Integration with Git

Combine with Git for smart code review:

```lua
-- Review only changed lines
vim.keymap.set("n", "<leader>ogr", function()
  local diff = vim.fn.system("git diff HEAD -- " .. vim.fn.expand("%"))
  if diff ~= "" then
    require("opencode").prompt(
      "Review these changes and suggest improvements:\n\n" .. diff
    )
  else
    vim.notify("No changes to review", vim.log.levels.INFO)
  end
end, { desc = "Review git changes" })
```

### Tip 3: Session Persistence

Save and restore your chat sessions:

```lua
-- Sessions are automatically saved to:
-- ~/.local/share/nvim/opencode/sessions/

-- Manually save current session
vim.keymap.set("n", "<leader>oS", function()
  require("opencode").save_session()
end, { desc = "Save session" })

-- Load previous session
vim.keymap.set("n", "<leader>oL", function()
  require("opencode").load_session()
end, { desc = "Load session" })
```

### Tip 4: Quick Inline Completions

Get completions without opening the full UI:

```lua
-- Insert mode completion
vim.keymap.set("i", "<C-o>", function()
  require("opencode").inline_complete()
end, { desc = "AI completion" })
```

### Tip 5: Custom Commands

Create Neovim commands for common operations:

```lua
-- Create custom commands
vim.api.nvim_create_user_command("OCFix", function()
  require("opencode").prompt("Fix all issues in this file")
end, {})

vim.api.nvim_create_user_command("OCExplain", function(opts)
  local start_line = opts.line1
  local end_line = opts.line2
  local lines = vim.api.nvim_buf_get_lines(0, start_line - 1, end_line, false)
  require("opencode").prompt("Explain this code:\n\n" .. table.concat(lines, "\n"))
end, { range = true })

vim.api.nvim_create_user_command("OCCommit", function()
  local diff = vim.fn.system("git diff --staged")
  require("opencode").prompt("Write a commit message for:\n\n" .. diff)
end, {})
```

### Tip 6: Status Line Integration

Show AI status in your statusline:

```lua
-- For lualine.nvim
require("lualine").setup({
  sections = {
    lualine_x = {
      {
        function()
          local status = require("opencode").get_status()
          if status.active then
            return "🤖 " .. status.model
          end
          return ""
        end,
      },
      -- ... other components
    },
  },
})
```

---

## Exercises

### Exercise B1.1: Basic Installation

**Objective:** Install and verify opencode.nvim

1. Add the plugin to your Neovim configuration
2. Run `:checkhealth opencode` to verify installation
3. Open the chat window with `:OpenCode`
4. Send a simple test message

**Success criteria:** Plugin loads without errors, chat window opens

---

### Exercise B1.2: Custom Keybindings

**Objective:** Set up a personalized keybinding scheme

1. Create at least 5 custom keybindings for OpenCode
2. Register them with which-key (if you use it)
3. Test each keybinding
4. Document your keybinding scheme in your dotfiles

**Success criteria:** All keybindings work as expected

---

### Exercise B1.3: Context-Aware Prompt

**Objective:** Create a function that builds context-aware prompts

1. Write a Lua function that gathers:
   - Current filename and filetype
   - Current function name (using Treesitter)
   - LSP diagnostics for the buffer
2. Use this context in a "smart fix" keybinding
3. Test on a file with intentional errors

**Success criteria:** AI receives relevant context automatically

---

### Exercise B1.4: Workflow Integration

**Objective:** Build a complete code review workflow

1. Create keybindings for:
   - Review current buffer
   - Review git changes only
   - Review selected code
2. Test each review type
3. Apply suggested improvements

**Success criteria:** Smooth review workflow with minimal keystrokes

---

### Exercise B1.5: Session Management

**Objective:** Manage conversation sessions effectively

1. Start a coding session with multiple prompts
2. Save the session
3. Close Neovim completely
4. Reopen and restore the session
5. Verify conversation history is intact

**Success criteria:** Sessions persist across Neovim restarts

---

## Knowledge Check

Answer these questions to confirm your understanding:

1. What plugin manager configuration is needed for lazy loading opencode.nvim?

2. How do you pass selected code to OpenCode in visual mode?

3. What is the default keybinding prefix for OpenCode commands?

4. How can you include LSP diagnostics in your AI context?

5. What Neovim feature allows project-specific OpenCode settings?

6. How do you create a custom command that accepts a range?

7. What's the benefit of Treesitter integration with OpenCode?

8. How can you show AI status in your statusline?

9. Where are conversation sessions stored by default?

10. How do you review only git-staged changes with AI?

---

## Quick Reference

### Essential Keybindings

| Action | Keybinding | Command |
|--------|------------|---------|
| Open chat | `<leader>oo` | `:OpenCode` |
| Open in split | `<leader>os` | `:OpenCodeSplit` |
| Inline complete | `<leader>oi` | `:OpenCodeInline` |
| Edit selection | `<leader>oe` (visual) | `:OpenCodeEdit` |
| Review code | `<leader>or` | `:OpenCodeReview` |
| Clear context | `<leader>ox` | `:OpenCodeClear` |

### Configuration Locations

```
~/.config/nvim/
├── lua/
│   └── plugins/
│       └── opencode.lua    ← Plugin configuration
└── init.lua                ← May contain keybindings

~/.local/share/nvim/opencode/
└── sessions/               ← Saved sessions

your-project/
├── opencode.json           ← Project config (respected by plugin)
└── .nvim.lua               ← Project-specific Neovim overrides
```

### Common Commands

```vim
" Core commands
:OpenCode              " Open chat in float
:OpenCodeSplit         " Open chat in split
:OpenCodeInline        " Inline completion
:OpenCodeEdit          " Edit with AI
:OpenCodeReview        " Review code
:OpenCodeClear         " Clear conversation

" Session commands
:OpenCodeSave          " Save session
:OpenCodeLoad          " Load session
:OpenCodeHistory       " Browse history

" Health check
:checkhealth opencode  " Verify installation
```

### Lua API Quick Reference

```lua
local oc = require("opencode")

-- Basic operations
oc.open()                    -- Open chat window
oc.close()                   -- Close chat window
oc.toggle()                  -- Toggle chat window
oc.split()                   -- Open in split

-- Prompting
oc.prompt("Your prompt")     -- Send a prompt
oc.inline_complete()         -- Inline completion

-- Actions
oc.edit()                    -- Edit selected code
oc.review()                  -- Review code
oc.explain()                 -- Explain code

-- Session management
oc.save_session()            -- Save current session
oc.load_session()            -- Load last session
oc.clear()                   -- Clear conversation

-- Status
oc.get_status()              -- Get current status
oc.is_active()               -- Check if chat is active
```

---

## Summary

In this bonus module, you learned:

- **Installation** - How to install opencode.nvim with various plugin managers (lazy.nvim, packer, vim-plug)
- **Configuration** - Setting up the plugin with UI preferences, behavior options, and integrations
- **Keybindings** - Creating an efficient keybinding scheme for AI-assisted coding
- **Workflows** - Integrating AI into common development tasks (fixing, reviewing, testing, documenting)
- **Advanced tips** - Context-aware prompts, Git integration, session management, and custom commands

The key to effective Neovim + AI integration is making the interaction feel native. Your AI assistant should be accessible with minimal keystrokes and work seamlessly with your existing workflow.

---

## Next Steps

If you haven't already, explore local models for offline and privacy-focused development.

Continue to [Bonus: Local LLM Independence](../bonus-local-llm/README.md).

Alternatively, test your skills with the capstone project:

Continue to [Capstone Project](../project/README.md).
