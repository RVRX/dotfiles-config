# NVIM

## Requirements

- **Neovim 0.12+** — required by the pinned nvim-treesitter (`main` branch). Distro packages may lag behind; if so, use the [GitHub release](https://github.com/neovim/neovim/releases/) tarball
- **[ripgrep](https://github.com/BurntSushi/ripgrep)** — required for Telescope live grep (`\fg`)
- **[fd](https://github.com/sharkdp/fd)** — required for Telescope file finder (`\ff`)
- **[tree-sitter CLI](https://github.com/tree-sitter/tree-sitter)** — **0.26.1+**, required to compile parsers. Install via a package manager or the [GitHub release](https://github.com/tree-sitter/tree-sitter/releases/) binary, **not npm** (nvim-treesitter doesn't support the npm build)
- **A C compiler** (`build-essential` on Linux, Xcode CLT on macOS)
- **[lazygit](https://github.com/jesseduffield/lazygit)** (optional) — for `\gg`
- **[neovim-remote](https://github.com/mhinz/neovim-remote)** (optional) — `pip install neovim-remote`, allows pressing `e` in lazygit to open files in the parent nvim instance

## Setup

1. Install requirements above

2. Place `init.lua` in your nvim config directory:
```sh
mkdir -p ~/.config/nvim/
cp init.lua ~/.config/nvim/
```

3. Open nvim — [lazy.nvim](https://github.com/folke/lazy.nvim) will bootstrap itself and install all plugins automatically

4. Install treesitter parsers:
```
:TSInstall lua vim vimdoc query c
```

5. Install LSP servers via Mason (e.g. `lua_ls` is auto-installed):
```
:Mason
```

6. Set nvim as default git editor:
```sh
git config --global core.editor nvim
```

## Verifying an install (headless)

Every step can be run and checked without opening the UI, which is handy on a fresh machine.

1. **Check the versions.** The pinned nvim-treesitter needs both of these:
   ```sh
   nvim --version | head -1      # 0.12+
   tree-sitter --version         # 0.26.1+
   ```

2. **Install plugins at their pinned commits**, then make sure the lockfile didn't change:
   ```sh
   nvim --headless "+Lazy! restore" +qa
   git -C ~/dotfiles-config status --short    # should be empty
   ```
   On a fresh machine the bootstrap clones lazy.nvim's `stable` tag, which can be older than its pin.
   That makes `lazy-lock.json` show as modified. Fix it with `git checkout -- nvim/lazy-lock.json`,
   then run the restore again; lazy.nvim moves itself onto the pin the second time.

3. **Confirm the version floor at the pinned commit** after upgrading plugins. It can rise:
   ```sh
   grep -niE 'neovim [0-9]|tree-sitter-cli' ~/.local/share/nvim/lazy/nvim-treesitter/README.md
   ```

4. **Install parsers and wait for Mason's `lua_ls`:**
   ```sh
   nvim --headless \
     "+lua require('nvim-treesitter').install({'lua','vim','vimdoc','query','c'}):wait(300000)" \
     "+lua vim.wait(120000, function() return require('mason-registry').is_installed('lua-language-server') end, 1000)" \
     +qa
   ls ~/.local/share/nvim/site/parser/ ~/.local/share/nvim/mason/bin/
   ```

5. **Run checkhealth to a file** and scan for problems:
   ```sh
   nvim --headless "+checkhealth" "+w! /tmp/nvim-health.txt" +qa
   grep -nE 'ERROR|WARNING' /tmp/nvim-health.txt
   ```
   You can usually ignore the missing language toolchains (Go, cargo, Ruby, PHP, Java, node/npm…)
   and the luarocks warnings. Pay attention to `$TERM` or true-color errors under tmux, and to a missing `unzip`,
   which some Mason servers need to install.

6. **Spot-check a setting**, e.g. that a transparent background took effect (no `bg` key means transparent):
   ```sh
   nvim --headless "+lua io.write(vim.inspect(vim.api.nvim_get_hl(0,{name='Normal'})), '\n')" +qa
   ```

## Key mappings

| Key | Action |
|-----|--------|
| `\ff` | Find files (Telescope) |
| `\fg` | Live grep (Telescope) |
| `\fb` | Browse open buffers |
| `\e`  | Toggle file tree (NvimTree) |
| `\gg` | Open LazyGit |
| `\p`  | Preview git hunk inline |
| `\gm` | Git blame current line |
| `]c` / `[c` | Next / prev git hunk |
| `gd`  | Go to definition |
| `K`   | Hover documentation |
| `gr`  | References |
| `\r`  | Rename symbol |
| `\a`  | Code action |
| `]d` / `[d` | Next / prev diagnostic |
| `zR` / `zM` | Open / close all folds |
| `Alt+,` / `Alt+.` | Previous / next buffer tab |
| `Alt+c` | Close buffer tab |
