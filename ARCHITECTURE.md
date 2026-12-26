# Architecture

## Purpose

`dotfiles` is personal macOS bootstrap and shell/editor configuration for new machines.

## Shape

- Implementation: Bash installer, Homebrew Bundle, zsh/Oh My Zsh, tmux, Starship, VS Code extensions, and macOS defaults.

- `install.sh` — machine bootstrap script
- `brew/Brewfile` — Homebrew packages and applications
- `zsh/` — shell configuration and plugin setup
- `files/` — shared files such as git and Starship configuration
- `tmux/` — tmux configuration
- `vscode/` — VS Code extension list

## Trust boundaries and operational constraints

- The installer changes the user shell, writes macOS defaults, installs software, downloads remote installers, and replaces existing dotfiles after backup.
- It may request sudo for shell configuration and should be read before execution on a new machine.
- Current path handling is inconsistent: most managed files live under subdirectories while `install.sh` references root-level paths, so the script should not be treated as tested end to end.

## Verification

Run the smallest relevant set from a clean checkout:

```sh
bash -n install.sh
brew bundle check --file=brew/Brewfile
```

Tests should remain deterministic and network-isolated unless a README explicitly documents an owner-run live integration check.

## Change guidance

Keep external-service access behind small adapter/client modules, keep business rules in testable pure modules where practical, and record behavior-changing tradeoffs in `DECISIONS.md`. Update `HANDOFF.md` whenever deployment, credentials, backup, or owner-device QA requirements change.
