# Node.js Ecosystem Reference

Concrete commands for updating a Node.js project to the latest dependency
versions (including major bumps), then testing and building.

## Detect

Detect the package manager from the lockfile present in the project root:

```bash
if [ -f pnpm-lock.yaml ]; then
  MGR=pnpm
elif [ -f yarn.lock ]; then
  MGR=yarn
elif [ -f package-lock.json ]; then
  MGR=npm
else
  MGR=npm   # default
fi
echo "package manager: $MGR"
```

Order of precedence: `pnpm-lock.yaml` → pnpm; `yarn.lock` → yarn; otherwise
`package-lock.json` (or no lockfile) → npm.

## Update

Update to the latest versions including major releases.

Preferred path — rewrite `package.json` with `npm-check-updates`, then install
with the detected manager to refresh the lockfile:

```bash
# Snapshot current versions to identify major bumps later
cp package.json package.json.bak

# Rewrite package.json to latest, including major versions
npx npm-check-updates -u

# Refresh node_modules and the lockfile with the detected manager
case "$MGR" in
  pnpm) pnpm install ;;
  yarn) yarn install ;;
  npm)  npm install ;;
esac
```

Fallback if `ncu` (npm-check-updates) is unavailable — bump each dependency
explicitly to latest:

```bash
npm install <pkg>@latest
```

**Monorepos / workspaces.** If the root `package.json` declares a `workspaces`
field, or a `pnpm-workspace.yaml` is present, `ncu -u` on its own only touches
the root manifest. Upgrade every workspace package too, then install once at
the root so a single lockfile resolves the whole tree:

```bash
npx npm-check-updates -u --deep   # rewrites every package.json in the workspace
case "$MGR" in
  pnpm) pnpm -r install ;;
  yarn) yarn install ;;
  npm)  npm install ;;
esac
```

Run test + build per the workspace's own scripts (e.g. `pnpm -r test`, or the
root `test`/`build` script that fans out to packages).

Identifying major bumps: compare the semver major component of each package
between `package.json.bak` (old) and `package.json` (new). Any package whose
leading major number increased is a major bump and may carry breaking changes
that the work unit must adapt.

Once the majors are identified, delete the snapshot so it never dirties the
tree or gets committed:

```bash
rm -f package.json.bak
```

## Test

Run the test suite only if `package.json` defines a `test` script:

```bash
# Has a "test" script?
if node -e "process.exit(require('./package.json').scripts?.test?0:1)" 2>/dev/null; then
  $MGR test
else
  echo "no test script — treat as no-test, rely on build"
fi
```

## Build

Run the build only if a `build` script exists:

```bash
if node -e "process.exit(require('./package.json').scripts?.build?0:1)" 2>/dev/null; then
  $MGR run build
else
  echo "no build script"
fi
```
