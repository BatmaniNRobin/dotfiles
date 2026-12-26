# Decisions

- 2026-12-26: Documentation audit recorded the currently implicit project decisions below; earlier informal decisions may not be represented.
- macOS is the primary target; Linux support is not currently a goal.
- Homebrew Bundle is the package source of truth.
- Symlinks are preferred over copying so editing this repository updates the machine configuration.
- Machine-specific differences are documented rather than encoded in a complex conditional system.
