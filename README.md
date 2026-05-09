# Elecdot Dotfiles

This is the long-term source of truth for my dotfiles. It is managed by
[chezmoi](https://www.chezmoi.io/) and replaces the legacy GNU Stow repository
at `~/dotfiles`.

## Daily Commands

```bash
chezmoi cd
chezmoi add ~/.path/to/file
chezmoi edit ~/.path/to/file
chezmoi merge ~/.path/to/file
chezmoi diff
chezmoi apply
```

Always inspect `chezmoi diff` before applying changes.

>[!tip] Always add `-v`(verbose) `-n`(dry run) if you are not sure what's gonna happen.

## Local Configuration

Machine-local values stay outside the tracked source tree. Current local hooks:

- `~/.bashrc.local`
- `~/.gitconfig.local`
- `~/.tmux.local.conf`
- `~/.vimrc.local`

Example files live in `examples/` and are ignored by chezmoi deployment.

## Open Loops

- [ ] Learn more chezmoi pro usage such as *encrypting*, *configuration* and *templates*

## Documentation

- [docs/design.md](./docs/design.md): current architecture and maintenance rules.
- [docs/migration.md](./docs/migration.md): migration from the legacy Stow repository.
- [docs/privacy.md](./docs/privacy.md): privacy and sensitive material policy.
