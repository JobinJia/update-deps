# Go Ecosystem Reference

Concrete commands for updating a Go module to the latest dependency versions
(including major bumps), then testing and building.

## Detect

The project is a Go module if `go.mod` is present in the root:

```bash
if [ -f go.mod ]; then
  echo "go module detected"
fi
```

## Update

Update to the latest versions including major releases.

Latest minor/patch for all dependencies:

```bash
go get -u ./...
go mod tidy
```

Major version bumps in Go: a new major version (v2+) is a distinct module with
a versioned import path suffix (`/v2`, `/v3`, …). `go get -u` will NOT cross a
major boundary on its own, and `go list -u -m all` does not surface available
majors either — so without help the work unit has no signal that a v2 exists.

**Discover and apply majors with `gomajor`** (preferred — it finds available
majors and rewrites the import paths for you):

```bash
go install github.com/icholy/gomajor@latest

# List dependencies that have a newer major available
gomajor list

# Bump one dependency to its latest major: rewrites import paths across the
# module AND updates go.mod
gomajor get example.com/lib@latest
```

Manual fallback when `gomajor` is unavailable — for each dependency with a new
major:

1. Update the import path in every source file, e.g.
   `example.com/lib` → `example.com/lib/v2`.
2. Fetch the new major explicitly:

   ```bash
   go get example.com/lib/v2@latest
   ```

3. Adapt any breaking API changes introduced by the new major.

After any major bump, re-resolve the module graph:

```bash
go mod tidy
```

**Multi-module repos / workspaces.** A repo may hold several `go.mod` files. Run
the update steps once per module directory. If a `go.work` ties them together,
re-sync it afterwards:

```bash
go work sync
```

## Test

```bash
go test ./...
```

## Build

```bash
go build ./...
```
