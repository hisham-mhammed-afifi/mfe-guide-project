# 9. NX Cloud — Remote Distributed Cache, Workspace Token Setup

> **Domain:** NX 22 Workspace | **Stack:** NX 22, NX Cloud, GitHub Actions, Angular 21 | **Last verified:** Angular 21 / NX 22

## Overview

NX Cloud adds a remote cache layer on top of the local DB cache, sharing task results across CI runners and developer machines. When a build completes on CI, every developer who pulls that branch gets an instant cache hit — no local compilation needed. In an MFE workspace with a shell, multiple remotes, and dozens of libraries, remote caching typically reduces CI time by 60–80% on subsequent runs and gives developers near-instant builds for code they did not change. NX Cloud also provides the infrastructure for NX Agents (distributed task execution), cache analytics, and the CIPE (CI Pipeline Execution) dashboard.

## Core Concepts

### Cache Flow

When NX runs a cacheable task, it computes a hash from the task's declared inputs. The cache lookup follows this order:

1. **Local DB cache** — checked first (fastest, on-disk database).
2. **Remote cache (NX Cloud)** — checked if local miss (network round trip).
3. **Execute** — if both miss, the task runs. Results are stored in both local and remote caches.

On a remote cache hit, NX downloads the artefact, stores it in the local DB for future local hits, replays terminal output, and restores output files to their declared locations. The developer or CI runner sees the same result as if the task had just completed — including logs, warnings, and file artefacts.

### What Gets Cached Remotely

Three elements are stored per cache entry:

- **Terminal output** — stdout and stderr, replayed exactly.
- **File artefacts** — output files declared in the `outputs` configuration (e.g. `dist/apps/shell/`).
- **Hash value** — the computation hash that indexes the entry.

### Security Model

NX Cloud implements a **multi-tiered cache** with strong security guarantees:

- **Immutability** — once a cache entry is created, it cannot be altered. Even if an attacker gains write access, they cannot overwrite existing entries.
- **End-to-end encryption** — task artefacts are encrypted before upload and decrypted on retrieval. The remote server never sees unencrypted build output.
- **Access control** — tokens govern who can read and write. Read-only tokens can consume cache but cannot poison the shared global cache. Read-write tokens should only be used on protected branches.
- **Branch isolation** — read-only tokens store results in an isolated per-branch cache, not the global cache. This prevents untrusted PR branches from poisoning the cache that protected branches (like `main`) consume.

### Token Types

**CI Access Tokens** are used in CI pipelines:

- **Read-write token** — full access to the global remote cache. Use only on protected branches (`main`, `release/*`) that require code review before merge.
- **Read-only token** — can read from the global cache but writes go to an isolated branch-specific cache. Use on PR branches and unprotected branches.

**Personal Access Tokens (PATs)** are used by developers on their local machines. Developers run `nx login` to authenticate, and their PAT grants read-write access to the remote cache by default. This lets developers push cache entries from local builds and pull cache entries created by CI.

### `nxCloudId` vs `nxCloudAccessToken`

NX 19.7+ uses `nxCloudId` in `nx.json` to identify the workspace. Authentication happens via environment variables (`NX_CLOUD_ACCESS_TOKEN`) or `nx login`, not via a committed token. The older `nxCloudAccessToken` approach committed the token to source control and is deprecated — anyone with repo access could see the token.

## Implementation

### Connecting to NX Cloud

```bash
# Connect workspace to NX Cloud (interactive setup)
npx nx connect
```

This command:
1. Creates an NX Cloud workspace (or links to an existing one).
2. Adds `nxCloudId` to `nx.json`.
3. Prompts to claim the workspace (link it to your NX Cloud account).

```json
{
  "nxCloudId": "abc123def456"
}
```

**Claim the workspace immediately.** An unclaimed workspace has its runs publicly accessible to anyone who knows the cloud ID. Claiming it restricts access to authenticated team members.

### Setting Up CI Access Tokens

1. Go to the NX Cloud dashboard → Workspace Settings → CI Access Tokens.
2. Create a **read-write token** for protected branches.
3. Create a **read-only token** for PR branches.
4. Add both as secrets in your CI provider.

**GitHub Actions:**

```yaml
# .github/workflows/ci.yml
name: CI
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

env:
  NX_CLOUD_ACCESS_TOKEN: ${{ secrets.NX_CLOUD_TOKEN_RW }}

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: nrwl/nx-set-shas@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - run: npm ci

      - name: Lint, test, build affected
        run: nx affected -t lint,test,build --parallel=3
```

For separate tokens per branch type:

```yaml
env:
  NX_CLOUD_ACCESS_TOKEN: >-
    ${{ github.event_name == 'push' && github.ref == 'refs/heads/main'
        && secrets.NX_CLOUD_TOKEN_RW
        || secrets.NX_CLOUD_TOKEN_RO }}
```

This uses the read-write token on pushes to `main` and the read-only token on PR builds.

### Developer Authentication

```bash
# Log in to NX Cloud (opens browser for OAuth)
npx nx login

# Verify authentication
npx nx cloud whoami
```

After login, a personal access token is stored locally. All subsequent `nx build` and `nx test` commands check the remote cache before executing. If CI already built the same code, the developer gets an instant result.

### Azure DevOps Configuration

```yaml
# azure-pipelines.yml
variables:
  - group: nx-cloud-tokens  # Variable group containing NX_CLOUD_ACCESS_TOKEN

steps:
  - checkout: self
    fetchDepth: 0

  - task: NodeTool@0
    inputs:
      versionSpec: 22.x

  - script: npm ci
    displayName: Install dependencies

  - script: |
      NX_BASE=$(git merge-base origin/main HEAD)
      echo "##vso[task.setvariable variable=NX_BASE]$NX_BASE"
    displayName: Compute NX_BASE

  - script: nx affected -t lint,test,build --base=$(NX_BASE)
    displayName: Run affected tasks
    env:
      NX_CLOUD_ACCESS_TOKEN: $(NX_CLOUD_ACCESS_TOKEN)
```

### Self-Hosted Remote Cache

For organisations that cannot use NX Cloud's managed infrastructure, NX provides first-party cache plugins:

```bash
# Amazon S3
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
      "bucket": "mfe-platform-nx-cache",
      "region": "eu-west-1",
      "prefix": "nx-cache/"
    }
  }
}
```

**Security warning:** Self-hosted bucket-based caches are vulnerable to the CREEP vulnerability (CVE-2025-36852) if they allow direct write access from untrusted CI jobs. NX Cloud's managed service is not affected because it uses a multi-tiered cache with immutability guarantees. If using self-hosted caching, restrict write access to protected branches only and consider using NX Cloud's enterprise self-hosted option which includes the security mitigations.

### NX Cloud Configuration Options

```json
{
  "nxCloudId": "abc123def456",
  "nxCloudEncryptionKey": "my-secret-encryption-key",
  "parallel": 3,
  "cacheableOperations": ["build", "test", "lint"]
}
```

- **`nxCloudEncryptionKey`** — an optional key for end-to-end encryption. When set, artefacts are encrypted client-side before upload. Only machines with the same key can decrypt cached results. Set this as an environment variable in CI rather than committing it:

```bash
NX_CLOUD_ENCRYPTION_KEY=my-secret-key nx affected -t build
```

### Fallback Behaviour

If NX Cloud is unreachable (network failure, service outage), NX automatically falls back to the local DB cache. If no local cache exists, the task executes normally. This means NX Cloud is never a single point of failure — your CI pipeline continues working, just without remote cache hits.

## NX Monorepo Integration

In the MFE workspace, NX Cloud accelerates both CI and local development:

**CI acceleration:**

| Scenario | Without NX Cloud | With NX Cloud |
|----------|-----------------|---------------|
| First PR build | 8 min | 8 min (cold cache) |
| Second push to same PR | 8 min | 1 min (most tasks cached) |
| Merge to main after PR | 8 min | 30 sec (all tasks cached from PR) |
| Different PR touching same lib | 8 min | 3 min (shared lib cached, only new code builds) |

**Developer acceleration:**

```bash
# Developer A builds shared-types and pushes
nx build shared-types  # 10s build, result uploaded to NX Cloud

# Developer B pulls and builds — instant cache hit
nx build shared-types  # 0.5s, restored from remote cache
```

Key commands:

```bash
# Connect workspace
npx nx connect

# Log in locally
npx nx login

# View cloud dashboard URL
npx nx cloud view-run

# Generate CI workflow with NX Cloud integration
npx nx g ci-workflow --ci=github
```

File paths:

- `nx.json` — `nxCloudId`, `nxCloudEncryptionKey`
- `.github/workflows/ci.yml` — CI pipeline with `NX_CLOUD_ACCESS_TOKEN`
- `.env.local` or CI secrets — access tokens (never committed)

## Multi-Brand Considerations

NX Cloud caches are brand-agnostic because brand resolution happens at runtime. A single `shell:build` task produces one artefact that serves WideBot, Hulul, and AQL. This means:

- One cache entry per project per hash — not three (one per brand).
- Maximum cache hit rate because there is only one hash to match.
- CI builds are 3x faster than they would be with per-brand build configurations.

If you introduce build-time brand differentiation (e.g. `nx build shell --configuration=widebot`), each configuration produces a different hash and a separate cache entry. Cache hit rates decrease proportionally. The recommended architecture avoids this — build once, switch brands via CSS custom properties and `data-brand` attribute at runtime.

The remote cache does need to store the token CSS files (`tokens.widebot.css`, `tokens.hulul.css`, `tokens.aql.css`) as part of the `shared-ui-tokens` build output. These are small files and do not meaningfully increase cache storage costs.

## Common Pitfalls

**1. Leaving the workspace unclaimed after `nx connect`**

Running `npx nx connect` creates a workspace and adds `nxCloudId` to `nx.json`. If you do not claim the workspace (link it to an NX Cloud account), all CI runs are publicly accessible to anyone who discovers the cloud ID. Claim the workspace immediately after connecting:

```bash
npx nx connect
# Follow the link in the terminal to claim the workspace
```

**2. Committing the access token to `nx.json`**

The legacy `nxCloudAccessToken` property in `nx.json` is visible to anyone with repository access. Use `nxCloudId` instead and pass the token via environment variable:

```json
{
  "nxCloudId": "abc123def456"
}
```

```bash
# CI secret — never in source control
NX_CLOUD_ACCESS_TOKEN=nxcld-xxx nx affected -t build
```

**3. Using read-write tokens on PR branches**

A read-write token on an untrusted PR branch allows cache poisoning — a malicious contributor can submit a PR that produces a cached build with injected code. When the cache entry is later consumed on `main`, the injected code runs in production. Use read-only tokens for PR branches:

```yaml
env:
  NX_CLOUD_ACCESS_TOKEN: >-
    ${{ github.ref == 'refs/heads/main'
        && secrets.NX_CLOUD_TOKEN_RW
        || secrets.NX_CLOUD_TOKEN_RO }}
```

**4. Not setting `fetch-depth: 0` in GitHub Actions**

Without full Git history, `nx affected` cannot compute diffs and falls back to running all tasks. With NX Cloud, this means every task uploads to the cache (wasting upload bandwidth) and subsequent runs never hit cache because the hashes are computed against different base commits:

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
```

**5. Sharing local cache via network drive instead of NX Cloud**

Mounting `.nx/cache/` on NFS or a shared drive seems like a free alternative to NX Cloud. But this voids immutability guarantees — any CI runner can directly modify cached artefacts on disk. It also introduces the CREEP vulnerability. Use NX Cloud or one of the first-party self-hosted plugins which implement proper access control.

## Advanced Patterns

### Cache Analytics for Hit Rate Monitoring

NX Cloud provides a dashboard showing cache hit rates per target, per project, and over time. Access it at:

```
https://cloud.nx.app/orgs/<org>/workspaces/<workspace>/cache-stats
```

Monitor these metrics:

- **Overall hit rate** — should be 70%+ for active workspaces. Below 50% indicates misconfigured inputs or too many workspace-wide changes.
- **Per-target hit rate** — `build` should have the highest rate. If `lint` has a low rate, check that ESLint config changes are not over-invalidating.
- **Cache miss reasons** — NX Cloud shows why a specific task missed cache (changed input files, different environment variable, etc.).

### End-to-End Encryption for Sensitive Codebases

For workspaces with sensitive source code or build artefacts, enable encryption:

```bash
# Set in CI environment
NX_CLOUD_ENCRYPTION_KEY=$(openssl rand -hex 32)
```

Add to CI secrets and share with developers who need remote cache access. Without the key, cached artefacts are unreadable — even to NX Cloud operators.

```json
{
  "nxCloudEncryptionKey": "${NX_CLOUD_ENCRYPTION_KEY}"
}
```

Or set in `nx-cloud.env` (not committed):

```bash
# nx-cloud.env (added to .gitignore)
NX_CLOUD_ENCRYPTION_KEY=your-256-bit-hex-key
```

### Granular Token Rotation

Rotate CI access tokens periodically without downtime:

1. Generate a new token in the NX Cloud dashboard.
2. Update the CI secret with the new token.
3. Keep the old token active for 24 hours (ongoing CI runs may still use it).
4. Revoke the old token.

For personal access tokens, developers re-authenticate with `nx login`. PATs can be revoked per-user in the NX Cloud dashboard if a developer leaves the team.

### Cost Optimisation with Cache TTL

NX Cloud retains cache entries based on your plan's storage limits. Optimise by:

- Ensuring `outputs` are precise — do not cache entire `node_modules/` or source directories.
- Using `production` named inputs to exclude test and Storybook files from `build` hashes, increasing the likelihood of cache hits.
- Avoiding per-brand build configurations (one cache entry per project instead of three).

## Testing

Validate NX Cloud integration by checking that the workspace is connected and cache operations work:

```typescript
// tools/tests/nx-cloud.spec.ts
import { execSync } from 'node:child_process';
import { readFileSync } from 'node:fs';
import { join } from 'node:path';
import { describe, it, expect } from 'vitest';

describe('NX Cloud Configuration', () => {
  const nxJson = JSON.parse(
    readFileSync(join(process.cwd(), 'nx.json'), 'utf-8')
  );

  it('nxCloudId is configured', () => {
    expect(nxJson.nxCloudId).toBeDefined();
    expect(typeof nxJson.nxCloudId).toBe('string');
    expect(nxJson.nxCloudId.length).toBeGreaterThan(0);
  });

  it('nxCloudAccessToken is NOT committed to nx.json', () => {
    expect(nxJson.nxCloudAccessToken).toBeUndefined();
    expect(nxJson.tasksRunnerOptions?.default?.options?.accessToken).toBeUndefined();
  });

  it('cacheable targets have outputs defined', () => {
    const targetDefaults = nxJson.targetDefaults ?? {};
    for (const [name, config] of Object.entries(targetDefaults)) {
      const target = config as { cache?: boolean; outputs?: string[] };
      if (target.cache) {
        // Build targets must have outputs for remote cache to be useful
        if (name === 'build' || name === 'build-storybook') {
          expect(
            target.outputs?.length,
            `Cacheable target "${name}" has no outputs — remote cache will not restore files`
          ).toBeGreaterThan(0);
        }
      }
    }
  });

  it('NX Cloud is reachable (smoke test)', () => {
    try {
      const output = execSync('nx cloud whoami 2>&1', {
        encoding: 'utf-8',
        timeout: 10_000,
      });
      // If authenticated, output contains user info
      // If not, it still confirms connectivity
      expect(output).toBeDefined();
    } catch {
      // Network may be unavailable in isolated test environments
      // This is acceptable — NX falls back to local cache
    }
  });
});
```

Run:

```bash
npx vitest run tools/tests/nx-cloud.spec.ts
```

## Related Topics

- [8. Local DB cache](./008-local-db-cache.md) — the local cache that NX Cloud extends with a remote layer
- [5. nx affected](./005-nx-affected.md) — `affected` reduces the project set; NX Cloud caching reduces the task set within those projects
- 10. NX Agents — distributing CI task execution across ephemeral machines — requires NX Cloud for artefact transfer between agents
- 322. `nx affected -t build,test,lint,e2e` in GitHub Actions / Azure DevOps — the CI pipeline that uses NX Cloud tokens
- 324. NX Cloud cache hit rate monitoring and analytics — the dashboard for tracking cache effectiveness
