# dotfiles (Linux)

My personal terminal environment for **Linux** (Fedora) — Neovim, tmux, Ghostty, Zsh and the `pi` coding agent, all managed with [GNU Stow](https://www.gnu.org/software/stow/).

> Originally based on [vossenwout/pookie-dotfiles](https://github.com/vossenwout/pookie-dotfiles) (macOS) and adapted to run on Linux.

## Structure

```
dotfiles/
├── neovim/.config/nvim/        # Neovim config (native vim.pack plugin manager)
├── tmux/.tmux.conf             # tmux (prefix: Ctrl+a)
├── ghostty/.config/ghostty/    # Ghostty terminal config, theme, cursor shader
├── zshrc/.zshrc                # Zsh + oh-my-zsh
└── pi/.pi/agent/               # pi coding-agent config, themes, extensions
```

---

## Fresh Linux machine setup

Commands assume **Fedora** (`dnf`). On other distros swap the package manager (`apt`, `pacman`, …). Everything that isn't a system package installs into `~/.local/bin` and needs **no root**.

### 1. System packages

```bash
sudo dnf install -y git stow zsh curl
```

Make sure `~/.local/bin` is on your `PATH` (it usually is on Fedora). If not, add to `~/.zshrc`/`~/.bashrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### 2. Clone and stow

```bash
git clone git@github.com:mateocastanodev/pookie-dotfiles.git ~/dotfiles
cd ~/dotfiles
stow -t ~ neovim tmux ghostty zshrc pi
```

`-t ~` targets your home directory regardless of where the repo lives. If a target already exists (e.g. Ghostty's auto-generated `~/.config/ghostty/config`), move it aside first: `mv ~/.config/ghostty/config ~/.config/ghostty/config.bak`.

### 3. Tools the configs expect

**Neovim 0.12+** (the config uses the native `vim.pack` plugin manager; nightly works):

```bash
curl -fSL https://github.com/neovim/neovim/releases/download/nightly/nvim-linux-x86_64.tar.gz \
  | tar -xz -C ~/.local
ln -sf ~/.local/nvim-linux-x86_64/bin/nvim ~/.local/bin/nvim
```

Plugins install automatically on first `nvim` launch.

**fzf + fd** (fuzzy finding, used by zsh and `fzf-lua`):

```bash
sudo dnf install -y fzf fd-find
# or user-local binaries from the fzf / sharkdp-fd GitHub releases into ~/.local/bin
```

**lazygit** (git TUI, opened in Neovim with `<leader>gg`):

```bash
LG_VER=$(curl -sL https://api.github.com/repos/jesseduffield/lazygit/releases/latest | grep -oP '"tag_name": "\K[^"]+')
curl -fSL "https://github.com/jesseduffield/lazygit/releases/download/${LG_VER}/lazygit_${LG_VER#v}_Linux_x86_64.tar.gz" \
  | tar -xz -C ~/.local/bin lazygit
```

**node (via nvm) + the pi CLI:**

```bash
git clone https://github.com/nvm-sh/nvm.git ~/.nvm    # or the nvm install script
source ~/.nvm/nvm.sh && nvm install --lts
npm install -g @earendil-works/pi-coding-agent          # provides the `pi` command
```

**oh-my-zsh** (required by `.zshrc`):

```bash
git clone https://github.com/ohmyzsh/ohmyzsh.git ~/.oh-my-zsh
```

**pyenv** (optional — for the Python-version bits of `.zshrc`):

```bash
git clone https://github.com/pyenv/pyenv.git ~/.pyenv
# to build Python versions later:
# sudo dnf install -y gcc make zlib-devel bzip2-devel readline-devel sqlite-devel openssl-devel libffi-devel xz-devel tk-devel
```

### 4. Make zsh your shell

```bash
chsh -s "$(command -v zsh)"
```

Log out and back in. `.zshrc` + oh-my-zsh load automatically.

---

## Linux-specific notes

- **tmux prefix is `Ctrl+a`** (then a key, e.g. `c` new window, `v`/`s` splits, `h/j/k/l` move panes). It's a two-step press — prefix, release, then the key — not a chord.
- Neovim enables `termguicolors` so colorschemes render correctly inside tmux.
- `.zshrc` guards `pyenv init` and uses a `wl-copy`/`xclip` fallback for the `cpwd` clipboard alias.
- The `nvim` binary is the nightly in `~/.local/bin`, which takes precedence over any system Neovim on `PATH`.

## Adding a new config

1. Move the config file/folder into this repo, mirroring the home directory structure.
2. Run `stow -t ~ <package>` to create the symlink.
3. Commit and push.
