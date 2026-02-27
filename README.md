# asdf-beads

[Beads](https://github.com/steveyegge/beads) plugin for the [asdf version manager](https://asdf-vm.com).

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
