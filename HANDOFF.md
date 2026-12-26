# Owner handoff

## Required owner actions / verification before real use

- [ ] Fix or test installer path resolution for the Brewfile, zsh, gitconfig, tmux, Starship, and VS Code extension files before relying on a clean-machine bootstrap.
- [ ] Test on a spare macOS account or VM before running on a primary machine.
- [ ] Decide whether machine-specific differences should remain notes or become host-specific configuration files.
- [ ] Review `.gitconfig` before publishing or sharing the repository because it may contain personal identity settings.

## Standing rules

- Keep deployments private (localhost, LAN, Tailscale, or an authenticated reverse proxy) unless a README explicitly says otherwise.
- Never commit secrets, real personal data, live API tokens, database dumps, or uploaded user artifacts.
- After deployment changes, update this file with the exact credential, backup, scheduler, and device-QA steps the owner still needs to perform.
