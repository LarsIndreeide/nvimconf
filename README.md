# nvimconf

My personal Neovim configuration, written in Lua and managed with [lazy.nvim](https://github.com/folke/lazy.nvim).

## Layout

```
.
├── init.lua                 # Entry point: leader keys, then loads config modules
└── lua/
    ├── config/              # Settings and per-plugin configuration
    │   ├── options.lua      # Editor options (clipboard, tabs, numbers)
    │   ├── mappings.lua     # Global keymaps
    │   ├── lazy.lua         # lazy.nvim bootstrap
    │   ├── base16.lua       # Colorscheme persistence
    │   ├── lsp.lua          # LSP setup and LSP keymaps
    │   ├── mason.lua        # Mason setup
    │   ├── cmp.lua          # Completion
    │   ├── conform.lua      # Formatters
    │   ├── treesitter.lua   # Treesitter parsers and highlighting
    │   ├── lualine.lua      # Statusline
    │   ├── bufferline.lua   # Buffer tabs
    │   ├── nvim-tree.lua    # File explorer
    │   └── toggleterm.lua   # Terminal
    └── plugins/             # lazy.nvim plugin specs
        ├── ai.lua           # Claude Code
        ├── essentials.lua   # which-key, Telescope
        ├── lsp.lua          # Treesitter, Mason, nvim-cmp, conform
        ├── qol.lua          # toggleterm, autopairs, Fugit2
        └── ui.lua           # lualine, bufferline, nvim-tree, base16, UI libraries
```

Load order in `init.lua`: leader keys → `config.options` → `config.mappings` → `config.lazy` → `config.base16`.

## Features

- **Plugin management** with lazy.nvim, with automatic update checks
- **LSP** through Mason, mason-lspconfig and nvim-lspconfig; `lua_ls` is installed automatically and enabled with completion capabilities, and diagnostics show inline
- **Completion** with nvim-cmp (LSP, Lua API, LuaSnip snippets, buffer, path, and cmdline sources)
- **Formatting on save** with conform.nvim: `stylua` (Lua), `pyink` (Python), `prettierd` (JavaScript, JSON), falling back to the LSP
- **Syntax highlighting and indentation** with Treesitter (Lua, Vim, Vimdoc, Python, Bash, Markdown)
- **Fuzzy finding** with Telescope: files, buffers, live grep, git commits/status/branches/files, colorscheme picker with preview
- **Keybinding discovery** with which-key
- **File explorer** with nvim-tree, **buffer tabs** with bufferline, **statusline** with lualine
- **Floating, horizontal and vertical terminals** with toggleterm
- **Git UI** with Fugit2 (only loaded inside a git repository)
- **Claude Code integration** with claudecode.nvim, in a split on the right
- **Colorschemes** from base16-nvim; the last colorscheme you pick is saved and restored on the next start (falls back to `habamax`)
- **Auto-pairs** for brackets and quotes
- System clipboard integration (`clipboard=unnamedplus`), 2-space indentation, line numbers

## Requirements

- [Neovim](https://neovim.io/) **0.12 or newer** (required by the `main` branch of nvim-treesitter)
- `git`
- A C compiler and `make` (Telescope's fzf extension is built with `make`; Treesitter compiles parsers)
- [`tree-sitter-cli`](https://github.com/tree-sitter/tree-sitter) **0.26.1 or newer**, not the npm version (used by nvim-treesitter to build parsers)
- [`ripgrep`](https://github.com/BurntSushi/ripgrep) (required for Telescope live grep)
- [`fd`](https://github.com/sharkdp/fd) (optional, faster file finding)
- A clipboard provider: `wl-clipboard` on Wayland, `xclip` or `xsel` on X11
- A [Nerd Font](https://www.nerdfonts.com/) set in your terminal (icons in nvim-tree, bufferline and lualine)
- `curl`, `tar`, `unzip` and `gzip` (Mason and Treesitter downloads)

### Formatters (used by conform.nvim)

These are not installed automatically. If a formatter is missing, formatting falls back to the language server, if one is attached.

| Language | Formatter |
| --- | --- |
| Lua | `stylua` |
| Python | `pyink` |
| JavaScript, JSON | `prettierd` (needs Node.js and npm) |

### Optional

- `libgit2` for the Fugit2 git UI (`<leader>F`)
- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) (`claude`) for the Claude keymaps (`<leader>a…`)

## Installing dependencies

### Arch / CachyOS / Manjaro

```sh
sudo pacman -S --needed neovim git base-devel curl unzip tar gzip \
  ripgrep fd tree-sitter-cli wl-clipboard stylua libgit2
```

Use `xclip` instead of `wl-clipboard` on X11. Install `pyink` with `pipx install pyink` and `prettierd` with `npm install -g @fsouza/prettierd`.

### Debian / Ubuntu

```sh
sudo apt install git build-essential curl unzip tar gzip ripgrep fd-find wl-clipboard libgit2-dev
```

Neovim from apt is usually too old. Install 0.12+ from the [official releases](https://github.com/neovim/neovim/releases). Get `tree-sitter-cli` and `stylua` from their releases pages, or via `cargo install`. On Debian-based systems `fd` is installed as `fdfind`.

### Fedora

```sh
sudo dnf install neovim git gcc make curl unzip tar gzip ripgrep fd-find wl-clipboard libgit2-devel
```

Check that `nvim --version` reports 0.12 or newer. Install `tree-sitter-cli` and `stylua` separately, as for Debian.

## Installation

Back up any existing config first:

```sh
mv ~/.config/nvim ~/.config/nvim.bak
mv ~/.local/share/nvim ~/.local/share/nvim.bak
```

Clone and start Neovim:

```sh
git clone https://github.com/LarsIndreeide/nvimconf ~/.config/nvim
nvim
```

On first launch lazy.nvim bootstraps itself and installs the plugins. Treesitter parsers and `lua_ls` are installed automatically. Check progress with `:Lazy` and `:Mason`, and run `:checkhealth` if something is missing.

## Keymaps

Leader is `<Space>`. Press it and wait to see the which-key popup, or use `<leader>?` for buffer-local keymaps.

| Key | Action |
| --- | --- |
| `<C-h/j/k/l>` | Move between windows |
| `<Esc>` | Clear search highlight |
| `<` / `>` (visual) | Indent and keep selection |
| `<Tab>` / `<S-Tab>` | Next / previous buffer |
| `<leader>bn` | New buffer |
| `<leader>tn` / `<leader>tr` | Toggle line numbers / relative numbers |
| `<C-n>` | Toggle file explorer |
| `<leader>nn` / `<leader>nb` | Collapse tree / collapse except buffers |
| `<leader>ff` | Telescope: find files |
| `<leader>fb` | Telescope: buffers |
| `<leader>fz` | Telescope: live grep |
| `<leader>fgc` / `fgs` / `fgb` / `fgf` | Telescope: git commits / status / branches / files |
| `<leader>fc` | Telescope: colorscheme picker with preview |
| `<A-i>` / `<A-h>` / `<A-v>` | Toggle floating / horizontal / vertical terminal |
| `<leader>F` | Fugit2 git UI |
| `<leader>ac` / `<leader>af` | Claude: toggle / focus |
| `<leader>ar` / `<leader>aC` | Claude: resume a session / continue the last one |
| `<leader>am` | Claude: select model |
| `<leader>ab` | Claude: add current buffer |
| `<leader>as` | Claude: send selection (visual) / add file (in nvim-tree) |
| `<leader>aa` / `<leader>ad` | Claude: accept / deny diff |
| `gd` | Go to definition (LSP) |
| `K` | Hover docs (LSP) |
| `<leader>rn` | Rename symbol (LSP) |
| `<leader>ca` | Code action (LSP) |

Completion: `<Tab>` / `<S-Tab>` cycle items and snippet placeholders, `<CR>` confirms (the first item if none is selected), `<C-Space>` opens the menu, `<C-e>` closes it, `<C-b>` / `<C-f>` scroll docs.

## Troubleshooting

- **Yank does not reach the system clipboard:** run `:checkhealth provider` and install `wl-clipboard` (Wayland) or `xclip` (X11).
- **Format on save does nothing:** run `:ConformInfo` to see which formatters are missing.
- **Treesitter errors on first start:** make sure Neovim and `tree-sitter-cli` are new enough and a C compiler is installed.
