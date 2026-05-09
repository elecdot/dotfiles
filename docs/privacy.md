# Privacy Policy

Private GitHub repositories provide access control. They are not credential
storage. Tracked dotfiles should remain safe to share by default.

## Keep Out of Tracked Source

Do not commit:

- Service credentials or authentication material.
- SSH private material.
- Work-only endpoints, registries, or internal hostnames.
- Proxy settings tied to a specific network.
- Personal or work identity values that should vary by machine or context.
- Machine-specific absolute paths, unless they are standard tool locations and
  guarded by existence checks.

## Local Files

Use these local files for machine-specific values:

- `~/.gitconfig.local`: Git identity, signing, work includes.
- `~/.bashrc.local`: proxies, private aliases, host-specific paths.
- `~/.tmux.local.conf`: terminal and host-specific tmux overrides.
- `~/.vimrc.local`: local editor preferences or machine-only plugins.

These files are not tracked by chezmoi in the current design.

## Examples

Documentation-only examples live in `examples/` and are ignored by chezmoi
deployment. They should contain placeholders only.

## Future Encryption

Use `age` only for material that truly must be synchronized through Git. Before
committing encrypted content:

- Back up recipient keys.
- Test decryption on at least one machine.
- Document recovery behavior if a key is lost.
- Keep local-only files as the default choice when synchronization is not
  required.

## History Hygiene

Removing a sensitive value from the latest file is not enough if it was ever
committed. Before making a repository public or broadly shared, scan history and
rewrite it if needed.
