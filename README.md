# dotfiles

Personal macOS bootstrap and shell configuration for new machines. The repository uses Homebrew Bundle, zsh/Oh My Zsh, tmux, Starship, VS Code extensions, symlinks, and a small set of macOS defaults.

## Layout

- `install.sh` — bootstrap script.
- `brew/Brewfile` — Homebrew packages and applications.
- `zsh/` — shell configuration and plugin setup.
- `files/` — shared files such as git and Starship configuration.
- `tmux/` — tmux configuration.
- `vscode/` — VS Code extension list.

## Use

Read the installer before running it. It installs software, downloads remote setup scripts, changes the login shell, writes macOS defaults, and backs up/replaces existing dotfiles.

```sh
bash -n install.sh
./install.sh
```

Useful checks:

```sh
brew bundle check --file=brew/Brewfile
```

## Current caveats

The script has not been proven on a clean machine. Most referenced paths are inconsistent with the current layout: the installer expects root-level files such as `Brewfile`, `.zshrc`, `.gitconfig`, `.tmux.conf`, `starship.toml`, and `vscode-extensions.txt`, while the repository currently stores them under `brew/`, `zsh/`, `files/`, `tmux/`, and `vscode/`. Treat the first clean-machine run as a test and fix path resolution before relying on it.

Machine-specific differences are documented in `HANDOFF.md` rather than hidden in installer conditionals.
