# asdf-beads

[Beads](https://github.com/steveyegge/beads) plugin for the [asdf version manager](https://asdf-vm.com).

## Note on System-Wide Usage

Beads (`bd`) is often invoked by [Gas Town](https://github.com/steveyegge/gastown)
agent infrastructure, including spawned tmux sessions and background processes.
asdf shims depend on shell initialization and may not resolve in non-interactive
contexts.

**If you use Beads with Gas Town, [Homebrew](https://brew.sh) is the recommended
install method** (`brew tap steveyegge/beads && brew install bd`). This plugin
is still useful for CI environments, testing specific versions, or systems
without Homebrew.

## Dependencies

- `bash`, `curl`, `tar`, `git`: generic POSIX utilities

## Install

```shell
asdf plugin add beads https://github.com/glichten/asdf-beads.git
```

## Usage

```shell
# Show all installable versions
asdf list all beads

# Install a specific version
asdf install beads latest

# Set a version globally
asdf set --home beads latest

# Check current version
bd version
```

## License

See [LICENSE](LICENSE).
