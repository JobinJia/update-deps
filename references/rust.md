# Rust Ecosystem Reference

Concrete commands for updating a Cargo project to the latest dependency
versions (including major bumps), then testing and building.

## Detect

The project is a Rust/Cargo project if `Cargo.toml` is present in the root:

```bash
if [ -f Cargo.toml ]; then
  echo "rust (cargo) project detected"
fi
```

## Update

Update to the latest versions including incompatible (major) releases.

`cargo upgrade` is provided by `cargo-edit`. Install it if the subcommand is
missing, then upgrade `Cargo.toml` allowing major bumps, then refresh the
lockfile:

```bash
# Install cargo-edit if `cargo upgrade` is unavailable
cargo upgrade --help >/dev/null 2>&1 || cargo install cargo-edit

# Bump Cargo.toml to latest, including incompatible (major) versions
cargo upgrade --incompatible

# Resolve and write Cargo.lock to the newly allowed versions
cargo update
```

Fallback note: plain `cargo update` on its own only performs
semver-compatible updates (it will not cross a major boundary defined by the
version requirements in `Cargo.toml`). Major version bumps require
`cargo-edit`'s `cargo upgrade --incompatible` to rewrite the requirements in
`Cargo.toml` first.

**Workspaces.** When the root `Cargo.toml` has a `[workspace]` section,
`cargo upgrade` already rewrites every member crate's requirements and there is
a single `Cargo.lock` for the whole workspace — no per-crate loop is needed.
Verify across all members with the `--workspace` flag (below).

## Test

```bash
cargo test --workspace
```

## Build

```bash
cargo build --workspace --release
```
