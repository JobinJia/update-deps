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
major boundary on its own. To take a major bump the work unit must:

1. Update the import path in every source file, e.g.
   `example.com/lib` → `example.com/lib/v2`.
2. Fetch the new major explicitly:

   ```bash
   go get example.com/lib/v2@latest
   ```

3. Adapt any breaking API changes introduced by the new major.
4. Re-resolve the module graph:

   ```bash
   go mod tidy
   ```

## Test

```bash
go test ./...
```

## Build

```bash
go build ./...
```
