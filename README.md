# Neovim Configuration

A comprehensive Neovim configuration consolidated into a single `init.lua` file.

## Structure

This configuration uses a **single-file approach** for simplicity and portability. Everything is contained in `init.lua` (~4,400 lines), organized into clear sections:

- **VIM Options** - All Neovim settings and preferences
- **Keymaps** - Custom key bindings and shortcuts
- **Autocommands** - Event handlers and automation
- **Utility Functions** - Helper functions for custom workflows
- **LSP Configuration** - Complete language server setup with 10+ LSP servers
- **Plugin Configurations** - All plugins, configured inline
- **Statusline** - Custom statusline setup
- **Filetype Settings** - Language-specific configurations

## Features

- 🚀 **Plugin Manager**: Lazy.nvim for efficient plugin management
- 🎨 **Themes**: Multiple colorscheme options (Gruvbox Material, Catppuccin, Nordic)
- 📝 **LSP Support**: Full LSP integration for 10+ languages (Go, Lua, TypeScript, Rust, PHP, etc.)
- 🔍 **Fuzzy Finding**: Snacks.nvim picker for files, grep, and more
- 🎯 **Code Quality**: Formatters (conform.nvim) and linters (nvim-lint)
- 🐛 **Debugging**: DAP support with UI
- 🤖 **AI Integration**: Inline edits (CodeCompanion), chat and multi-file edits (Claude Code), suggestions while typing (Copilot)
- 💾 **Format on save**: Toggle with `<leader>uf`
- ⚡ **Performance**: Optimized with disabled unnecessary plugins

## Requirements

- Neovim 0.12+ recommended. On 0.11 everything works except inline AI edits and the Treesitter plugins
- `git`, `curl`, `tar`, `ripgrep`, a C compiler and a [Nerd Font](https://www.nerdfonts.com)
- `node`/`npm`, `python3` and `go` for the matching language tools, `luarocks` for `luacheck`
- Linux: `wl-clipboard` or `xclip` for the system clipboard
- Inline AI edits: a GitHub Copilot account (run `:Copilot auth` once) and `sqlite3`
- Claude chat: the [`claude` CLI](https://docs.anthropic.com/en/docs/claude-code)

## Installation

1. Clone this repository to your Neovim config directory:
   ```bash
   git clone https://github.com/404priyanshu/nvim ~/.config/nvim
   ```

2. Open Neovim - plugins will be automatically installed on first launch:
   ```bash
   nvim
   ```

3. Wait for Lazy.nvim to install all plugins and Mason to install LSP servers

## Everyday Keys

`<leader>` is the space bar. Press it and wait to see every key.

| Key | Action |
| --- | --- |
| `Ctrl+a` | Select the whole file and copy it to the clipboard |
| `Ctrl+/` | Open or close the terminal, from any mode (`2 Ctrl+/` opens a second one) |
| `<leader>tt` / `tf` / `tv` | Terminal at the bottom / floating / on the right |
| `Esc Esc` | Leave typing mode in the terminal |
| `Ctrl+h/j/k/l` | Move between windows |
| `<leader>qs` | Restore the last session for this folder |

### AI

Select code with `V` or `Ctrl+a`, press `<leader>ai`, type the change and press Enter.
The answer appears as a diff in the file.

| Key | Action |
| --- | --- |
| `<leader>ai` | Inline edit (selection, or the whole file) |
| `g2` / `g3` | In the diff: accept all / reject all |
| `ga` / `gr` | In the diff: accept / reject one change |
| `<leader>ap` | Ready-made prompts |
| `<leader>ac` or `Ctrl+,` | Open or close Claude chat |
| `<leader>as` | Send the selection to Claude |
| `<leader>aa` / `<leader>ad` | Accept / reject an edit from Claude |
| `Tab` | Accept a Copilot suggestion while typing |
| `<leader>at` | Turn Copilot suggestions on or off |

Copilot suggestions are off in `.env`, key and credential files. `<leader>ai` and Claude
send whatever you select, so do not use them on secrets.

## Quick Commands

- `:Mason` - Manage LSP servers, formatters, and linters
- `:Lazy` - Manage plugins
- `:HealthCheck` - Run configuration health check
- `:MasonVerify` - Verify Mason tool management
- `<leader><space>` - Smart find files
- `<leader>/` - Grep in project
- `<leader>e` - File explorer

## Customization

Since everything is in a single file, customization is straightforward:
1. Open `init.lua`
2. Use section markers (e.g., `-- VIM OPTIONS`, `-- KEYMAPS`) to navigate
3. Make your changes
4. Restart Neovim

Always a WIP.
