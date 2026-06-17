# dotfiles (Linux)

My personal configuration files for neovim, tmux, ghostty, pi and zsh, configured for **Linux** (Fedora). Managed with [GNU Stow](https://www.gnu.org/software/stow/).

> Originally based on [vossenwout/pookie-dotfiles](https://github.com/vossenwout/pookie-dotfiles) (macOS) and adapted to run on Linux.

## Structure

```
dotfiles/
├── neovim/.config/nvim/
├── tmux/.tmux.conf
├── ghostty/.config/ghostty/config
├── zshrc/.zshrc
└── pi/.pi/agent/
```

## Requirements

```bash
sudo dnf install stow zsh   # Fedora (use your distro's package manager elsewhere)
```

Tools the configs expect on `PATH` (install via your package manager, or user-local binaries in `~/.local/bin`):

- **Neovim 0.12+** — the nvim config uses the native `vim.pack` plugin manager (nightly works)
- **fzf**, **fd** — fuzzy finding (used by zsh and `fzf-lua`)
- **lazygit** — git TUI (used by `lazygit.nvim`, `<leader>gg`)
- **node** (via nvm) + the `pi` CLI (`npm i -g @earendil-works/pi-coding-agent`)
- **oh-my-zsh** — `git clone https://github.com/ohmyzsh/ohmyzsh.git ~/.oh-my-zsh`
- optional: **pyenv** for the Python-version bits of `.zshrc`

## Installation

```bash
git clone <this-repo-url> ~/dotfiles
cd ~/dotfiles
stow -t ~ neovim
stow -t ~ tmux
stow -t ~ ghostty
stow -t ~ zshrc
stow -t ~ pi
```

This creates symlinks from the expected config locations to the files in this repo.
(`-t ~` targets the home directory regardless of where the repo is cloned.)

## Linux-specific notes

- `.zshrc` guards `pyenv init` and uses a `wl-copy`/`xclip` fallback for the `cpwd` clipboard alias.
- Neovim enables `termguicolors` so colorschemes render correctly inside tmux.
- tmux prefix is `Ctrl+a`.

## Adding a new config

1. Move the config file/folder into the dotfiles repo, mirroring the home directory structure
2. Run `stow -t ~ <package>` to create the symlink
3. Commit and push
