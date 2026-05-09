# Migration From Legacy Stow Dotfiles

This document records the migration from the legacy GNU Stow repository at
`~/dotfiles` to this chezmoi source tree. The legacy repository is retained only
as migration history and rollback reference until decommissioning is complete.

## Current Migration State

Managed targets:

- `.bashrc`
- `.gitconfig`
- `.vimrc`
- `.tmux.conf`
- `.condarc`

The original legacy layout used the repository root as one Stow package and
linked files from `~/dotfiles` into `$HOME`. That design made adoption of new
files risky because scripts could move real home files and because any
unignored file in the repository root could become a home entry.

## Phase 0: Freeze and Backup

Goal: make the legacy state recoverable before transferring ownership.

Actions:

```bash
mkdir -p "$HOME/dotfiles-pre-chezmoi-backup"
cp -aL "$HOME/.bashrc" "$HOME/.gitconfig" "$HOME/.vimrc" "$HOME/.tmux.conf" "$HOME/.condarc" "$HOME/dotfiles-pre-chezmoi-backup/"
```

Exit criteria:

- The legacy repository state is committed or intentionally preserved.
- A backup outside the legacy repository exists.

## Phase 1: Initialize Chezmoi

Goal: initialize chezmoi without applying destructive changes.

```bash
chezmoi init
chezmoi doctor
```

Do not run `chezmoi apply` during initialization.

## Phase 2: Adopt Existing Files

Goal: import the legacy-managed files into chezmoi as regular file contents.

```bash
chezmoi add --follow ~/.bashrc
chezmoi add --follow ~/.gitconfig
chezmoi add --follow ~/.vimrc
chezmoi add --follow ~/.tmux.conf
chezmoi add --follow ~/.condarc
chezmoi diff
```

Important rule: do not run commands like `chezmoi add "$HOME/dotfiles/.bashrc"`
for these files. That would make chezmoi manage `~/dotfiles/.bashrc`, not
`~/.bashrc`.

If a symlink was already adopted, remove the corresponding source entry such as
`symlink_dot_bashrc`, then re-run `chezmoi add --follow ~/.bashrc`.

## Phase 3: Split Local and Private Configuration

Goal: remove private and machine-specific values from tracked files.

Completed design:

- Git identity belongs in `~/.gitconfig.local`.
- Shell local overrides belong in `~/.bashrc.local`.
- tmux local overrides belong in `~/.tmux.local.conf`.
- Vim local overrides belong in `~/.vimrc.local`.
- Tool initialization in `.bashrc` should be guarded by command or file checks.

## Phase 4: Replace Stow Ownership

Goal: stop Stow from owning the five core files and let chezmoi write regular
files.

Preview first:

```bash
chezmoi diff
chezmoi --force -n apply --verbose
```

Then apply only after the diff is understood:

```bash
chezmoi apply
```

Expected result after apply:

- The five core files exist at `$HOME` as regular files.
- `chezmoi diff` is clean.
- A new shell starts without errors.
- Git, tmux, vim, conda, and bash behavior still match expectations.

## Phase 5: Legacy Repository Cleanup

Goal: remove obsolete Stow-specific machinery after the new source tree is
verified.

Candidates to archive or delete from the legacy repository:

- `setup.sh`
- `takeIn.sh`
- `list`
- `.stow-local-ignore`
- `dotfiles.bak/`

Do not delete the legacy repository until the decommission gate passes.

## Old Repository Decommission Gate

This gate must pass before `~/dotfiles` is deleted, permanently renamed, or
treated as obsolete.

Source-state checks:

```bash
chezmoi managed
find "$HOME/.local/share/chezmoi" -maxdepth 3 -name 'symlink_*' -print
rg -n --hidden 'dotfiles|stow|setup\.sh|takeIn|dotfiles\.bak' "$HOME/.local/share/chezmoi" -g '!**/.git/**'
```

Target-state checks:

```bash
for file in .bashrc .gitconfig .vimrc .tmux.conf .condarc; do
    if [ -L "$HOME/$file" ]; then
        printf 'BLOCKED symlink: %s -> %s\n' "$HOME/$file" "$(readlink "$HOME/$file")"
    elif [ -f "$HOME/$file" ]; then
        printf 'OK regular file: %s\n' "$HOME/$file"
    else
        printf 'BLOCKED missing: %s\n' "$HOME/$file"
    fi
done

find "$HOME" -maxdepth 4 -type l -printf '%p -> %l\n' | rg '(^|-> ).*dotfiles'
```

Hard dependency rehearsal:

```bash
mv "$HOME/dotfiles" "$HOME/dotfiles.legacy-disabled"

bash -lic 'true'
git config --list --show-origin
tmux -f "$HOME/.tmux.conf" start-server \; kill-server
vim --clean --cmd 'set nomore' +'q'
conda config --show

mv "$HOME/dotfiles.legacy-disabled" "$HOME/dotfiles"
```

If any command fails because it cannot read from `~/dotfiles`, restore the
legacy directory name immediately and fix the dependency before proceeding.

## Rollback

If migration fails before Stow ownership is removed, stop and keep using the
existing Stow symlinks.

If migration fails after Stow links are removed:

```bash
cp -a "$HOME/dotfiles-pre-chezmoi-backup/." "$HOME/"
```

Or relink from the legacy repository:

```bash
stow --dir="$HOME/dotfiles" --target="$HOME" .
```

Use a recovery shell if `.bashrc` breaks startup:

```bash
bash --noprofile --norc
```
