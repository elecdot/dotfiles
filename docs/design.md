# Dotfiles Design

This chezmoi source tree is the long-term source of truth for my dotfiles. The
legacy GNU Stow repository at `~/dotfiles` is frozen as migration history and
rollback reference until it is safely decommissioned.

## Architecture

The setup has three configuration layers:

1. Public tracked configuration: durable defaults that are safe to share.
2. Local machine configuration: values that belong only on one machine.
3. Encrypted synced material: future category for sensitive material that must
   move through Git after `age` is configured and tested.

Current managed targets:

- `.bashrc`
- `.gitconfig`
- `.vimrc`
- `.tmux.conf`
- `.condarc`

`chezmoi diff` is the review boundary. Do not apply changes that have not been
inspected.

## Bash

Tracked `.bashrc` should contain interactive shell basics, portable aliases,
and guarded tool initialization. Tool setup must check command or file
existence before sourcing or evaluating anything.

Machine-local shell values belong in `~/.bashrc.local`, which is sourced at the
end of `.bashrc` when present.

Candidates for local shell configuration include proxies, work directories,
company aliases, host-specific paths, and experimental commands.

## Git

Tracked `.gitconfig` contains shared defaults and aliases only. Identity is
loaded from `~/.gitconfig.local`:

```ini
[include]
	path = ~/.gitconfig.local
```

The local file owns user name, email, signing, and work-specific includes.

## tmux and Vim

Tracked tmux and Vim configs contain shared defaults. Local overrides are loaded
when present:

- `~/.tmux.local.conf`
- `~/.vimrc.local`

These files are intentionally not managed by chezmoi unless a future decision
changes the privacy model.

## Conda

`.condarc` is tracked for the current environment. Its mirror choices are
regional preferences, not credentials. If this setup needs to support multiple
regions or networks, convert it to a chezmoi template instead of hard-coding
one global policy.

## Repository Rules

- Do not revive Stow as the active manager.
- Do not edit the legacy repository for future behavior changes.
- Keep documentation in this source tree, ignored from deployment.
- Keep examples in `examples/`, ignored from deployment.
- Prefer local files over tracked machine-specific values.
