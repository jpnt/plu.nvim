# DEPRECATED. USE NATIVE NEOVIM PLUGIN MANAGER (OPTIONALLY WITH A LAZY LOADING LIBRARY!)

# plu: a single-file Neovim plugin manager

A minimal, fast, and dependency-free plugin manager for Neovim written in a single Lua file.

## Features

- **Single file**: Just drop `plu.lua` in your config
- **Fast**: Asynchronous Git operations for quick plugin management
- **Lazy loading**: Load plugins on-demand with multiple trigger types
- **Version pinning**: Support for tags, commits, or latest releases
- **Zero dependencies**: Pure Lua implementation using only Neovim's built-in APIs
- **Minimal API**: Simple 3-method interface

## Installation

1. Drop `plu.lua` inside `lua/` directory in your Neovim config:
   ```bash
   # ~/.config/nvim/lua/plu.lua
   ```

2. Require plu in your init.lua:
   ```lua
   local plu = require("plu")
   ```

## API Reference

plu exposes a simple 3-method API:

### `plu.add(specs)`
Register plugins to be managed. Accepts:
- Single plugin (string or table)
- Array of plugins (table)

### `plu.setup()`
Initialize the plugin manager and install missing plugins.

### `plu.update()`
Update all installed plugins to their latest versions.

## Plugin Specification

Plugins can be specified in multiple ways:

```lua
-- Simple string (GitHub shorthand)
plu.add("user/repo")

-- Full table specification
plu.add({
  src = "user/repo",           -- Required: plugin source
  lazy = false,                -- Optional: load immediately (default: true)
  version = "v1.0.0",          -- Optional: tag/commit/* (latest)
  cmd = "PluginCommand",       -- Optional: load on command
  keys = "<leader>p",          -- Optional: load on keymapping
  event = "BufReadPre",        -- Optional: load on event
  ft = "python",               -- Optional: load on filetype
  config = function()          -- Optional: post-load configuration
    -- Plugin setup code
  end
})
```

### Source Formats

```lua
-- GitHub shorthand
plu.add("folke/lazy.nvim")

-- Full URL
plu.add("https://github.com/folke/lazy.nvim.git")

-- SSH URL
plu.add("git@github.com:folke/lazy.nvim.git")

-- Local path
plu.add("~/plugins/my-plugin")
plu.add("./local-plugin")
```

### Version Pinning

```lua
-- Specific tag
plu.add({ src = "user/repo", version = "v1.0.0" })

-- Specific commit
plu.add({ src = "user/repo", version = "a1b2c3d" })

-- Latest tag
plu.add({ src = "user/repo", version = "*" })
```

### Lazy Loading Triggers

Multiple trigger types are supported:

```lua
-- Command-based lazy loading
plu.add({
  src = "nvim-telescope/telescope.nvim",
  cmd = "Telescope",
  config = function()
    require("telescope").setup()
  end
})

-- Key-based lazy loading
plu.add({
  src = "folke/which-key.nvim",
  keys = "<leader>",
  config = function()
    require("which-key").setup()
  end
})

-- Event-based lazy loading
plu.add({
  src = "nvim-treesitter/nvim-treesitter",
  event = "BufRead",
  config = function()
    require("nvim-treesitter.configs").setup()
  end
})

-- Filetype-based lazy loading
plu.add({
  src = "lervag/vimtex",
  ft = "tex",
  config = function()
    vim.g.vimtex_view_method = "zathura"
  end
})
```

## Usage Examples

### Basic Setup
```lua
local plu = require("plu")

-- Essential plugins
plu.add({
  "folke/tokyonight.nvim",           -- Colorscheme
  "nvim-tree/nvim-tree.lua",         -- File explorer
  "nvim-telescope/telescope.nvim",   -- Fuzzy finder
})

-- Setup and install
plu.setup()
```

### Advanced Configuration
```lua
local plu = require("plu")

-- Colorscheme (immediate load)
plu.add({
  src = "catppuccin/nvim",
  lazy = false,
  config = function()
    vim.cmd.colorscheme("catppuccin")
  end
})

-- Telescope (command-based lazy loading)
plu.add({
  src = "nvim-telescope/telescope.nvim",
  cmd = "Telescope",
  keys = "<leader>ff",
  config = function()
    require("telescope").setup({
      defaults = {
        file_ignore_patterns = {"node_modules", ".git"}
      }
    })
  end
})

-- Treesitter (event-based lazy loading)
plu.add({
  src = "nvim-treesitter/nvim-treesitter",
  event = "BufReadPost",
  config = function()
    require("nvim-treesitter.configs").setup({
      ensure_installed = {"lua", "vim", "python"},
      auto_install = true,
      highlight = { enable = true }
    })
  end
})

-- LSP (key-based lazy loading)
plu.add({
  src = "neovim/nvim-lspconfig",
  keys = "gd",
  config = function()
    local lspconfig = require("lspconfig")
    lspconfig.pyright.setup({})
    lspconfig.lua_ls.setup({})
  end
})

-- Initialize
plu.setup()
```

### Managing Multiple Plugins
```lua
local plu = require("plu")

-- Register multiple plugins at once
plu.add({
  -- UI
  { src = "folke/tokyonight.nvim", lazy = false },
  { src = "nvim-tree/nvim-tree.lua", keys = "<leader>e" },
  { src = "nvim-telescope/telescope.nvim", cmd = "Telescope" },

  -- Editing
  { src = "tpope/vim-surround", keys = "ys" },
  { src = "numToStr/Comment.nvim", keys = "gc", config = function() require("Comment").setup() end },

  -- Git
  { src = "lewis6991/gitsigns.nvim", event = "BufRead", config = function()
    require("gitsigns").setup()
  end },

  -- Language support
  { src = "nvim-treesitter/nvim-treesitter", event = "BufRead", version = "*" },
})

plu.setup()

-- Optional: Create update command
vim.api.nvim_create_user_command("PluUpdate", function()
  plu.update()
end, {})
```

## How plu Works

plu is designed around simplicity and performance. Here's how it operates internally:

### Plugin Registry and Normalization

When you call `plu.add()`, plugins are registered in an internal registry:

```lua
-- String inputs are automatically normalized
plu.add("user/repo")  -- Becomes: { src = "user/repo", lazy = true, name = "repo", path = "..." }

-- All specs are normalized with these defaults:
{
  src = "user/repo",           -- Required: source repository
  lazy = true,                 -- Default: load on demand
  name = "repo",               -- Extracted from source
  path = "~/.local/share/nvim/plu_plugins/repo",  -- Installation path
  version = nil,               -- Optional version pinning
}
```

### Installation Process

During `plu.setup()`, plu performs these steps:

1. **Cleanup**: Removes any temporary `.tmp.*` directories from interrupted installations
2. **Discovery**: Identifies plugins that aren't installed yet
3. **Batch Installation**: Installs missing plugins asynchronously using Git

#### Async Git Operations

plu uses Neovim's `libuv` bindings for non-blocking Git operations:

```lua
-- Clone operation happens in background
git_async({"clone", "--quiet", url, temp_path}, nil, function(success)
  if success then
    -- Move temp directory to final location
    uv.fs_rename(temp_path, spec.path)
  end
end)
```

### Version Management

plu handles different version scenarios:

- **No version**: Shallow clone (`--depth=1`) for speed
- **Specific tag/commit**: Full clone followed by checkout
- **Latest version (`*`)**: Full clone, fetch all tags, checkout latest

### Lazy Loading Implementation

plu creates "stubs" that trigger plugin loading:

#### Command Stubs
```lua
-- Creates: :Telescope command that loads telescope.nvim first
vim.api.nvim_create_user_command("Telescope", function(opts)
  load_plugin(spec)  -- Install and load telescope
  vim.schedule(function()
    vim.cmd("Telescope " .. opts.args)  -- Execute real command
  end)
end, { nargs = "*" })
```

#### Keymap Stubs
```lua
-- Creates key mapping that loads plugin before executing
vim.keymap.set("n", "<leader>ff", function()
  load_plugin(spec)  -- Install and load plugin
  local seq = vim.api.nvim_replace_termcodes("<leader>ff", true, false, true)
  vim.api.nvim_feedkeys(seq, "n", false)  -- Execute real key sequence
end)
```

#### Event Stubs
```lua
-- Creates autocmd that loads plugin on specific events
vim.api.nvim_create_autocmd("BufRead", {
  pattern = "*",
  callback = function()
    load_plugin(spec)  -- Install and load plugin
  end,
  once = true  -- Only trigger once
})
```

### Plugin Loading Process

When `load_plugin()` is called:

1. **Installation Check**: Verifies plugin exists in filesystem
2. **Background Install**: If missing, starts async installation and shows notification
3. **Runtime Path**: Adds plugin to Neovim's runtime path
4. **Plugin Sourcing**: Executes `plugin/*.vim` and `plugin/*.lua` files
5. **Module Loading**: Attempts to `require(plugin_name)` and calls `.setup()` if available
6. **Configuration**: Runs user-defined `config` function
7. **Mark Loaded**: Prevents duplicate loading

### Error Handling and Notifications

plu uses Neovim's notification system for feedback:

- **Success**: Installation/update confirmations
- **Warnings**: Missing plugins during key/command usage
- **Errors**: Git failures, configuration errors

All notifications are scheduled to run in the main thread to avoid conflicts.

### Performance Optimizations

- **Asynchronous Operations**: Git commands run in background using libuv
- **Lazy Loading by Default**: Plugins only load when needed
- **Minimal Overhead**: Single-file design with no external dependencies
- **Efficient File Operations**: Uses libuv filesystem APIs directly
- **Smart Caching**: Plugins marked as loaded avoid redundant operations

## Plugin Storage

- Plugins are installed to `~/.local/share/nvim/plu_plugins/`
- Each plugin is stored in its own directory named after the repository
- Temporary files during installation are automatically cleaned up

## Commands

- No built-in commands are provided to keep the API minimal
- You can create custom commands using Neovim's `vim.api.nvim_create_user_command()`

### Example Custom Commands
```lua
-- Update all plugins
vim.api.nvim_create_user_command("PluUpdate", function()
  plu.update()
end, {})

-- Install new plugins (re-run setup)
vim.api.nvim_create_user_command("PluInstall", function()
  plu.setup()
end, {})
```

## Limitations

- No built-in removal functionality (must be done manually)
- No plugin lockfile (deterministic installs require explicit version pinning)
- No dependency resolution between plugins
- Minimal error reporting (logs via `vim.notify`)

## Contributing

Contributions welcome! Focus areas:
- Performance optimizations
- Stability improvements
- Documentation enhancements
- Bug fixes

## Inspiration

plu draws inspiration from excellent plugin managers:
- **vim.pack**: Built-in Neovim package system
- **lazy.nvim**: Modern feature-rich plugin manager
- **mini.deps**: Minimal dependency approach
- **vim-jetpack**: Single-file philosophy
- **vim-plug**: Classic plugin manager interface

## License

MIT License - feel free to use, modify, and distribute.
