# 8. Local DB Cache — NX 22 Default (Replaces Legacy File Cache)

> **Domain:** NX 22 Workspace | **Stack:** NX 22, Angular 21, NX Cloud | **Last verified:** Angular 21 / NX 22

## Overview

NX 22 uses a local database to store task cache metadata instead of the legacy file-system approach introduced in earlier versions. The database cache is faster (indexed lookups instead of directory scans), more secure (NX refuses to restore artefacts it did not create), and mandatory — the `useLegacyCache` flag and `NX_DISABLE_DB` environment variable have been removed. In an MFE workspace where dozens of builds, tests, and lints run on every CI push, faster cache reads and writes directly translate to shorter pipeline times.

## Core Concepts

### How NX Caching Works

Before executing any cacheable task, NX computes a **computation hash** from the task's declared inputs:

- Source files of the target project and its upstream dependencies (filtered by `inputs` / `namedInputs`).
- Relevant global configuration (`tsconfig.base.json`, `nx.json`).
- External dependency versions (from `node_modules`).
- Runtime values (Node version, environment variables declared in `inputs`).
- CLI command flags passed to the task.

The principle is straightforward: if the hash is the same, the output is the same. NX then checks the cache in order:

1. **Local cache** — the database on disk.
2. **Remote cache** — NX Cloud or a self-hosted cache (S3, Azure Blob, GCS, shared FS).

On a **cache hit**, NX restores two things:
- **Terminal output** — stdout and stderr are replayed exactly as the original run produced them.
- **File artefacts** — output files declared in the `outputs` configuration are written to their original locations.

On a **cache miss**, NX runs the task, captures terminal output and file artefacts, computes the hash, and stores everything in the cache.

### Legacy File Cache vs Database Cache

The legacy cache (NX ≤ 20) stored metadata as files in a directory tree under `.nx/cache/`. Each cached task had a directory containing the hash, terminal output, and a tarball of artefacts. This approach had three problems:

1. **Slow at scale.** Finding a cached entry required scanning directories and reading files. With thousands of cached entries, startup time grew linearly.
2. **Insecure.** Any process could write files into the cache directory. NX had no way to verify that a cached artefact was actually produced by NX. The `NX_REJECT_UNKNOWN_LOCAL_CACHE` flag was added as a band-aid but required manual configuration.
3. **Fragile across machines.** Copying cache directories between machines (e.g. via a shared NFS mount) could produce artefacts with different file metadata. NX sometimes rejected these as invalid.

The **database cache** (NX 21+ default, NX 22 mandatory) stores metadata in a local database. Artefact files are still stored on disk, but the database tracks which artefacts belong to which hash, when they were created, and whether NX produced them. Benefits:

- **Faster reads and writes.** Database lookups are O(1) by hash, not O(n) directory scans.
- **Secure by default.** NX only restores artefacts that are registered in the database. An artefact placed in the cache directory by an external process is ignored. No need for `NX_REJECT_UNKNOWN_LOCAL_CACHE`.
- **Reliable metadata.** The database stores creation timestamps and integrity markers independently of file system metadata.

### Cache Location

By default, the cache lives in the `.nx/cache/` directory at the workspace root. You can change this in `nx.json`:

```json
{
  "cacheDirectory": ".nx/cache"
}
```

Or via environment variable:

```bash
NX_CACHE_DIRECTORY=/tmp/nx-cache nx build shell
```

The database file and artefact storage both move to the specified directory.

### What Can Be Cached

Only **side-effect-free** tasks should be cached — tasks that produce identical outputs given identical inputs. Good candidates:

- `build` — deterministic compilation.
- `test` — deterministic test results (no external API calls).
- `lint` — deterministic static analysis.
- `build-storybook` — deterministic Storybook build.

Bad candidates:

- `serve` — non-deterministic dev server (also continuous, never produces a final output).
- `e2e` — depends on runtime state, network, browser rendering.
- `deploy` — side effects on external systems.

## Implementation

### Enabling Caching per Target

In NX 22, caching is configured in `targetDefaults`:

```json
{
  "targetDefaults": {
    "build": {
      "cache": true,
      "inputs": ["production", "^production"],
      "outputs": ["{options.outputPath}"]
    },
    "test": {
      "cache": true,
      "inputs": ["default", "^production"]
    },
    "lint": {
      "cache": true,
      "inputs": [
        "default",
        "{workspaceRoot}/eslint.config.mjs"
      ]
    },
    "build-storybook": {
      "cache": true,
      "inputs": ["default", "^production"],
      "outputs": ["{options.outputDir}"]
    },
    "e2e": {
      "cache": false
    },
    "serve": {
      "cache": false,
      "continuous": true
    }
  }
}
```

Inferred targets from NX plugins (`@nx/rspack/plugin`, `@nx/eslint/plugin`) set `cache: true` automatically based on the tool's semantics. Override at the target or project level when needed.

### Clearing the Cache

```bash
# Clear the local cache database and all artefacts
nx reset

# Skip cache for a single run (useful for debugging cache issues)
nx build shell --skip-nx-cache

# Skip cache via environment variable
NX_SKIP_NX_CACHE=true nx affected -t build
```

`nx reset` also restarts the NX Daemon, which holds a reference to the cache database. Run it when you suspect stale cache entries or after upgrading NX.

### Inspecting Cache Behaviour

```bash
# See if a task would hit cache (dry run shows hash)
nx build shell --dry-run

# View the hash and inputs for a specific task
nx show project shell --json | jq '.targets.build'

# Run with verbose output to see cache hit/miss per task
NX_VERBOSE_LOGGING=true nx affected -t build
```

### Configuring Outputs Correctly

The `outputs` array tells NX which files to cache and restore. Misconfigured outputs are the most common cause of cache-related bugs:

```json
{
  "targets": {
    "build": {
      "outputs": [
        "{workspaceRoot}/dist/apps/shell",
        "{workspaceRoot}/dist/apps/shell/remoteEntry.js"
      ]
    }
  }
}
```

For inferred targets, the plugin reads the output path from the tool's config (e.g. Rspack's `output.path`). Verify with:

```bash
nx show project shell --json | jq '.targets.build.outputs'
```

### Remote Caching with NX Cloud

The local DB cache is the first layer. NX Cloud adds a remote layer that shares cache across CI runners and developer machines:

```bash
# Connect to NX Cloud
npx nx connect

# This adds nxCloudId to nx.json:
```

```json
{
  "nxCloudId": "<your-cloud-id>"
}
```

Cache lookup order becomes: local DB → NX Cloud. On a cache hit from NX Cloud, the artefact is downloaded and stored in the local DB for future local hits. On a cache miss everywhere, the task runs and the result is stored in both local DB and NX Cloud.

### Self-Hosted Remote Cache

For organisations that cannot use NX Cloud, NX provides first-party plugins for self-hosted caching:

```bash
# S3
npm install @nx/remote-cache-s3

# Azure Blob Storage
npm install @nx/remote-cache-azure

# Google Cloud Storage
npm install @nx/remote-cache-gcs

# Shared file system (NFS, EFS)
npm install @nx/shared-fs-cache
```

Configure in `nx.json`:

```json
{
  "remoteCache": {
    "provider": "@nx/remote-cache-s3",
    "options": {
      "bucket": "mfe-nx-cache",
      "region": "eu-west-1"
    }
  }
}
```

## NX Monorepo Integration

In the MFE workspace, caching saves the most time on `build` targets. A full workspace build compiling the shell, 3 remotes, and 20+ libraries takes 5–8 minutes uncached. With warm cache, it completes in seconds — NX restores compiled output from the database without invoking Rspack or the Angular compiler.

Cache hit rates in a typical MFE workflow:

| Scenario | Expected cache hits |
|----------|-------------------|
| PR builds (code change in one remote) | 90%+ — only the changed remote and its direct dependants miss cache |
| Merge to main (after PR was built) | 95%+ — CI already built and cached most tasks during the PR |
| Full rebuild after NX upgrade | 0% — hashes change because NX version is an implicit input |
| Lint after code change | 80%+ — only changed projects miss cache |

Commands for cache-aware CI:

```bash
# Build only affected, with cache
nx affected -t build

# Build everything, rely on cache for unchanged projects
nx run-many -t build --parallel=5

# Clear cache before a clean build (rarely needed)
nx reset && nx run-many -t build
```

File paths:

- `nx.json` — `cacheDirectory`, `targetDefaults` with `cache`, `inputs`, `outputs`
- `.nx/cache/` — default local cache directory (database + artefacts)
- `.nx/` — add to `.gitignore` (never commit cache to source control)

Ensure `.gitignore` includes:

```gitignore
.nx/
dist/
node_modules/
```

## Multi-Brand Considerations

Caching is brand-agnostic because brand resolution happens at runtime, not build time. The shell builds once and serves all three brands (WideBot, Hulul, AQL) by switching CSS custom properties at runtime. This means a single cached build artefact works for all brands — no need for per-brand build targets or per-brand cache entries.

If you introduce build-time brand differentiation (e.g. different entry points or pre-compiled brand-specific token bundles), each configuration produces a different hash:

```bash
# These produce different cache entries because the configuration changes the hash
nx build shell --configuration=widebot
nx build shell --configuration=hulul
nx build shell --configuration=aql
```

Each configuration's output is cached independently. In CI, build all three configurations and all three are cached for future runs:

```bash
nx run-many -t build --configuration=production --parallel=3
```

However, the recommended architecture avoids this: build once, resolve brand at runtime. This maximises cache hit rates because there is only one hash to match per project, not three.

## Common Pitfalls

**1. Missing `outputs` causes empty `dist/` after cache hit**

If a `build` target has `"cache": true` but no `outputs` configured, NX caches only terminal output. On a cache hit, the terminal shows "build succeeded" but `dist/apps/shell/` is empty. Downstream tasks (deploy, E2E) fail with missing files. Always declare `outputs`:

```json
{
  "build": {
    "cache": true,
    "outputs": ["{workspaceRoot}/dist/apps/shell"]
  }
}
```

Verify after a cache hit:

```bash
nx build shell
ls dist/apps/shell/  # Should contain index.html, remoteEntry.js, etc.
```

**2. Caching `e2e` targets produces flaky CI**

E2E tests depend on runtime state — browser rendering, network latency, service availability. Caching them means a passing result is replayed even when the application is broken. Never cache E2E targets:

```json
{
  "e2e": {
    "cache": false
  }
}
```

**3. Stale cache after NX version upgrade**

Upgrading NX changes internal hash computation. Some artefacts cached by the old version may have different hashes under the new version but remain in the local database. This does not cause incorrect results (the hashes will not match), but the old entries waste disk space. Run `nx reset` after upgrading:

```bash
nx migrate latest
nx migrate --run-migrations
nx reset  # Clear stale cache entries
```

**4. Cache poisoning from incorrect `inputs`**

If `inputs` exclude a file that actually affects the build output, the cache may return stale results. For example, excluding `tailwind.config.ts` from the `build` target's `production` input means changing Tailwind configuration does not invalidate build caches. Components render with old styles until the cache is manually cleared.

Audit your named inputs to ensure every file that affects build output is included:

```json
{
  "namedInputs": {
    "production": [
      "default",
      "!{projectRoot}/**/*.spec.ts",
      "!{projectRoot}/**/*.stories.ts"
    ]
  }
}
```

Note that `default` includes `{projectRoot}/**/*`, which covers `tailwind.config.ts`. Only exclude files you are certain do not affect the target's output.

**5. `.nx/cache/` grows unbounded on developer machines**

The local cache does not auto-expire entries. Over months of development, `.nx/cache/` can grow to several gigabytes. Periodically clear it:

```bash
# Clear everything
nx reset

# Or delete the cache directory manually
rm -rf .nx/cache
```

In CI, each runner typically starts fresh, so cache growth is not a concern. For persistent CI runners, schedule a weekly `nx reset` or set `cacheDirectory` to a tmpfs mount:

```json
{
  "cacheDirectory": "/tmp/nx-cache"
}
```

## Advanced Patterns

### Cache Hit Rate Monitoring

Track cache effectiveness by counting hits vs misses in CI. NX Cloud provides this dashboard natively. Without NX Cloud, parse verbose output:

```bash
#!/usr/bin/env bash
# scripts/cache-report.sh

OUTPUT=$(NX_VERBOSE_LOGGING=true nx affected -t build 2>&1)

HITS=$(echo "$OUTPUT" | grep -c "cache hit")
MISSES=$(echo "$OUTPUT" | grep -c "cache miss")
TOTAL=$((HITS + MISSES))

if [ "$TOTAL" -gt 0 ]; then
  RATE=$(( (HITS * 100) / TOTAL ))
  echo "Cache hit rate: ${RATE}% (${HITS}/${TOTAL})"
else
  echo "No cacheable tasks ran."
fi
```

Run this in CI and alert if the hit rate drops below a threshold — a sudden drop indicates a misconfigured input or a workspace-wide change that invalidated all caches.

### Per-Target Cache Strategy

Not all targets benefit equally from caching. In an MFE workspace, `build` targets are expensive (Rspack compilation: 10–30s per project) while `lint` targets are cheap (ESLint: 1–3s per project). Caching lint saves little time but consumes cache space. Consider disabling cache for cheap targets:

```json
{
  "targetDefaults": {
    "build": { "cache": true },
    "test": { "cache": true },
    "lint": { "cache": true },
    "build-storybook": { "cache": true }
  }
}
```

In practice, cache lint anyway — the disk cost is negligible and the time savings compound across 30+ libraries.

### Warming the Cache in a Nightly Build

Schedule a nightly CI job that builds the entire workspace on `main`. This populates the NX Cloud remote cache with every project's latest hash. Next morning, every developer's `nx build` hits remote cache immediately:

```yaml
# .github/workflows/nightly-cache-warm.yml
name: Nightly Cache Warm
on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM UTC

jobs:
  warm:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: nx run-many -t build,test,lint --parallel=5
```

This job rarely takes long because most tasks are already cached from daily PR builds. Its purpose is to ensure full coverage — every project's cache is warm, even projects not touched in recent PRs.

### Isolated Cache for Release Branches

Release branches should not use the same cache as development branches — a cached test result from `develop` might mask a regression on `release/1.0`. Use a separate cache directory for release CI:

```yaml
# .github/workflows/release-ci.yml
- name: Build and test without dev cache
  env:
    NX_CACHE_DIRECTORY: /tmp/nx-release-cache
  run: |
    nx reset
    nx run-many -t build,test --parallel=3
```

Or skip cache entirely for release validation:

```bash
nx run-many -t build,test --skip-nx-cache
```

## Testing

Validate that caching is correctly configured by running a build twice and verifying the second run hits cache:

```typescript
// tools/tests/cache-config.spec.ts
import { execSync } from 'node:child_process';
import { existsSync } from 'node:fs';
import { join } from 'node:path';
import { describe, it, expect, beforeAll } from 'vitest';

describe('Local DB Cache', () => {
  beforeAll(() => {
    // Clear cache to start fresh
    execSync('nx reset', { stdio: 'ignore' });
  });

  it('build target produces cached output on second run', () => {
    // First run — cache miss
    const firstRun = execSync('nx build shared-types --skip-nx-cache', {
      encoding: 'utf-8',
    });
    expect(firstRun).not.toContain('[local cache]');

    // Second run — should hit cache
    const secondRun = execSync('nx build shared-types', {
      encoding: 'utf-8',
    });
    expect(secondRun).toContain('[local cache]');
  });

  it('cache directory exists after a build', () => {
    const cacheDir = join(process.cwd(), '.nx', 'cache');
    expect(existsSync(cacheDir)).toBe(true);
  });

  it('--skip-nx-cache bypasses the cache', () => {
    // Build first to populate cache
    execSync('nx build shared-types', { stdio: 'ignore' });

    // Run with skip flag
    const output = execSync('nx build shared-types --skip-nx-cache', {
      encoding: 'utf-8',
    });
    expect(output).not.toContain('[local cache]');
  });

  it('nx reset clears cached entries', () => {
    // Populate cache
    execSync('nx build shared-types', { stdio: 'ignore' });

    // Reset
    execSync('nx reset', { stdio: 'ignore' });

    // Next run should be a cache miss
    const output = execSync('nx build shared-types', {
      encoding: 'utf-8',
    });
    expect(output).not.toContain('[local cache]');
  });
});
```

Run:

```bash
npx vitest run tools/tests/cache-config.spec.ts
```

## Related Topics

- [4. Task pipelines](./004-task-pipelines.md) — `inputs`, `outputs`, and `namedInputs` control what goes into the cache hash
- [5. nx affected](./005-nx-affected.md) — `affected` reduces the set of projects; caching reduces the set of tasks within those projects
- 9. NX Cloud — remote distributed cache, workspace token setup — the remote layer that shares cache across machines
- 10. NX Agents — distributing CI task execution across ephemeral machines — agents require caching to be enabled
- 3. Inferred tasks — plugins automatically configure `cache`, `inputs`, and `outputs` for inferred targets
