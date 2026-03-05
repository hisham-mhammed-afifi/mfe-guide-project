# 10. NX Agents — Distributing CI Task Execution Across Ephemeral Machines

> **Domain:** NX 22 Workspace | **Stack:** NX 22, NX Cloud, GitHub Actions, Angular 21 | **Last verified:** Angular 21 / NX 22

## Overview

NX Agents distribute your CI task graph across multiple ephemeral machines managed by NX Cloud, turning a serial 20-minute pipeline into a parallel 5-minute one without you manually splitting jobs or managing workers. In an MFE workspace where `nx affected -t build,test,lint,e2e` produces dozens of tasks — shell build, remote builds, library tests, E2E suites — NX Agents dynamically assign each task to an available agent based on historical run times and dependency order. You declare how many agents you want; NX Cloud handles the rest.

## Core Concepts

### The Problem with Single-Machine CI

On a single CI runner, NX parallelises tasks up to the `--parallel` limit (typically 3–5 based on CPU cores). But tasks have dependencies: `shell:build` waits for `shared-types:build`, `shared-util-auth:build`, etc. The critical path — the longest chain of dependent tasks — determines the minimum wall-clock time. Adding more parallel workers on one machine helps only until you hit the critical path bottleneck or run out of CPU/memory.

### The Problem with Manual Distribution (Binning)

Splitting tasks manually across CI jobs (one job for lint, one for test, one for build) is better but introduces new problems:

- **Idle time** — the lint job finishes in 2 minutes and sits idle while the build job runs for 10 minutes.
- **Redundant work** — if the test job needs `shared-types:build` and the build job also runs it, one of them wastes time rebuilding unless remote caching is perfectly configured.
- **Maintenance burden** — every time you add a remote or library, you may need to rebalance the bins.

### How NX Agents Work

NX Agents use a **task-centric** approach rather than a VM-centric one:

1. **Your CI runner** starts and runs `nx-cloud start-ci-run --distribute-on="5 linux-medium-js"`. This tells NX Cloud to spin up 5 ephemeral agent machines.
2. **Your CI runner** then runs normal NX commands: `nx affected -t lint,test,build,e2e`. NX collects the tasks but does not execute them locally.
3. **NX Cloud** receives the task graph, analyses historical run times, and dynamically assigns tasks to agents. Tasks without dependencies start immediately on available agents. Tasks with upstream dependencies wait until their dependencies complete (results are shared via remote cache).
4. **Agents** execute their assigned tasks, upload artefacts to the remote cache, and report results back to NX Cloud.
5. **Your CI runner** replays the results — terminal output and file artefacts — as if everything ran locally. Your CI provider sees a single job that passed or failed.
6. **Agents shut down** after the last task completes (controlled by `--stop-agents-after`).

This approach is resilient: if one agent fails, NX Cloud reassigns its pending tasks to other agents. Tasks never run twice because remote caching deduplicates work.

### Agent Types (Launch Templates)

NX Cloud provides pre-configured launch templates:

| Template | CPUs | RAM | Use Case |
|----------|------|-----|----------|
| `linux-small-js` | 2 | 4 GB | Lint, type-check |
| `linux-medium-js` | 4 | 8 GB | Build, test |
| `linux-large-js` | 8 | 16 GB | E2E with browser, large builds |
| `linux-medium-js-browser` | 4 | 8 GB | E2E with Playwright browsers pre-installed |

You can define custom launch templates in the NX Cloud dashboard for specific needs (e.g. Docker images with custom tooling).

### Dynamic Agent Allocation

Instead of a fixed agent count, you can dynamically scale based on PR size:

```yaml
--distribute-on="1 linux-small-js, 3 linux-medium-js, 1 linux-large-js"
```

NX Cloud also supports automatic scaling: if a PR touches only one library, it may allocate 2 agents; if it touches the entire workspace, it allocates 8. This optimises cost — you pay for compute only when needed.

## Implementation

### Basic GitHub Actions Setup

```yaml
# .github/workflows/ci.yml
name: CI
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  ci:
    runs-on: ubuntu-latest
    env:
      NX_CLOUD_ACCESS_TOKEN: ${{ secrets.NX_CLOUD_ACCESS_TOKEN }}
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

      - name: Start NX Agents
        run: npx nx-cloud start-ci-run --distribute-on="5 linux-medium-js" --stop-agents-after="e2e"

      - name: Run affected tasks
        run: |
          nx affected -t lint --parallel=3
          nx affected -t test --parallel=3
          nx affected -t build --parallel=3
          nx affected -t e2e
```

Key points:

- `start-ci-run` initialises the NX Cloud connection and declares agents. It does not block — your CI continues to the next step immediately.
- Each `nx affected` command sends tasks to NX Cloud for distribution. The command blocks until all distributed tasks complete.
- `--stop-agents-after="e2e"` tells NX Cloud to shut down agents after the last `e2e` task finishes. Set this to the last target in your pipeline.
- The `--parallel` flag on the CI runner is irrelevant for distributed tasks (agents parallelise internally), but it controls local task execution if distribution fails.

### Generating the CI Workflow

```bash
# Auto-generate a CI workflow with NX Agents
npx nx g ci-workflow --ci=github

# For Azure DevOps
npx nx g ci-workflow --ci=azure

# For CircleCI
npx nx g ci-workflow --ci=circleci
```

The generator creates a workflow file pre-configured with `start-ci-run`, affected commands, and the appropriate `--stop-agents-after` flag.

### Azure DevOps Setup

```yaml
# azure-pipelines.yml
trigger:
  branches:
    include: [main]
pr:
  branches:
    include: [main]

pool:
  vmImage: ubuntu-latest

variables:
  - group: nx-cloud-tokens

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

  - script: npx nx-cloud start-ci-run --distribute-on="5 linux-medium-js" --stop-agents-after="e2e"
    displayName: Start NX Agents
    env:
      NX_CLOUD_ACCESS_TOKEN: $(NX_CLOUD_ACCESS_TOKEN)

  - script: |
      nx affected -t lint,test,build --base=$(NX_BASE) --parallel=3
      nx affected -t e2e --base=$(NX_BASE)
    displayName: Run affected tasks
    env:
      NX_CLOUD_ACCESS_TOKEN: $(NX_CLOUD_ACCESS_TOKEN)
```

### Custom Launch Templates

Define custom templates in the NX Cloud dashboard or in `.nx/workflows/agents.yaml`:

```yaml
# .nx/workflows/agents.yaml
launch-templates:
  mfe-build-agent:
    image: ubuntu-22.04
    resource-class: docker-medium
    init-steps:
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
    env:
      NODE_OPTIONS: '--max-old-space-size=8192'

  mfe-e2e-agent:
    image: ubuntu-22.04
    resource-class: docker-large
    init-steps:
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npx playwright install --with-deps chromium
    env:
      CI: 'true'
```

Reference in your CI config:

```yaml
- run: npx nx-cloud start-ci-run --distribute-on="3 mfe-build-agent, 2 mfe-e2e-agent" --stop-agents-after="e2e"
```

Build tasks run on medium agents; E2E tasks run on large agents with Playwright pre-installed.

### Controlling Agent Count per PR Size

```yaml
# Dynamic distribution based on number of affected projects
- name: Distribute tasks
  run: |
    AFFECTED_COUNT=$(nx show projects --affected --json | jq 'length')
    if [ "$AFFECTED_COUNT" -lt 5 ]; then
      AGENTS="2 linux-medium-js"
    elif [ "$AFFECTED_COUNT" -lt 15 ]; then
      AGENTS="4 linux-medium-js, 1 linux-large-js"
    else
      AGENTS="6 linux-medium-js, 2 linux-large-js"
    fi
    npx nx-cloud start-ci-run --distribute-on="$AGENTS" --stop-agents-after="e2e"
```

## NX Monorepo Integration

In the MFE workspace, NX Agents distribute the full task graph. A typical PR that touches `libs/shared/types/` affects the shell, all remotes, and most libraries. The task graph might contain:

```
lint:   shared-types, shared-util-auth, conversations-feature-chat, shell, ... (20 tasks)
test:   shared-types, shared-util-auth, conversations-feature-chat, ...        (15 tasks)
build:  shared-types → shared-util-auth → shell, remote-conversations, ...     (10 tasks)
e2e:    shell-e2e, remote-conversations-e2e                                    (2 tasks)
```

Without agents, these run on one machine: ~20 minutes. With 5 agents:

- Agent 1: `shared-types:lint`, `shared-types:test`, `shared-types:build` → then `shell:build`
- Agent 2: `shared-util-auth:lint`, `shared-util-auth:test`, `shared-util-auth:build`
- Agent 3: `conversations-feature-chat:lint`, `conversations-feature-chat:test`
- Agent 4: `remote-conversations:lint`, `remote-conversations:test`, `remote-conversations:build`
- Agent 5: `shell-e2e:e2e` (waits for `shell:build` to finish on Agent 1, then starts)

Total time: ~5 minutes. Agents with no remaining work shut down early to avoid waste.

Key commands:

```bash
# Generate CI workflow with agents
npx nx g ci-workflow --ci=github

# View distributed run in NX Cloud dashboard
npx nx-cloud view-run

# Monitor agent utilisation
# (NX Cloud dashboard → CI Pipeline Executions → Agent Resource Usage)
```

File paths:

- `.github/workflows/ci.yml` — CI pipeline with `start-ci-run`
- `.nx/workflows/agents.yaml` — custom launch templates (optional)
- `nx.json` — `nxCloudId` for workspace identification

## Multi-Brand Considerations

NX Agents are brand-agnostic. The same agents build the shell that serves all three brands (WideBot, Hulul, AQL) because brand resolution is runtime-only. There is no per-brand task graph — one `shell:build` task produces one artefact.

If you have brand-specific E2E tests (e.g. validating Hulul's blue theme renders correctly), these appear as separate E2E tasks:

```
shell-e2e:e2e:widebot
shell-e2e:e2e:hulul
shell-e2e:e2e:aql
```

NX Agents distribute these across available agents in parallel. With 3 agents allocated for E2E, all three brand tests run simultaneously instead of sequentially — cutting E2E time by 3x.

Configure brand-specific E2E in Playwright:

```typescript
// apps/shell-e2e/playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  projects: [
    {
      name: 'widebot',
      use: { baseURL: 'http://localhost:4200' },
      testMatch: '**/*.spec.ts',
      metadata: { brand: 'widebot' },
    },
    {
      name: 'hulul',
      use: { baseURL: 'http://localhost:4200' },
      testMatch: '**/*.spec.ts',
      metadata: { brand: 'hulul' },
    },
    {
      name: 'aql',
      use: { baseURL: 'http://localhost:4200' },
      testMatch: '**/*.spec.ts',
      metadata: { brand: 'aql' },
    },
  ],
});
```

NX's E2E task atomizer can split these projects into individual tasks for distribution.

## Common Pitfalls

**1. Caching disabled on a target that agents need**

NX Agents transfer artefacts between agents via remote cache. If you set `"cache": false` on a `build` target, agents cannot share the build output. An E2E agent that depends on `shell:build` cannot download the result — it must rebuild locally, negating the distribution benefit. Keep caching enabled on all targets that agents execute:

```json
{
  "targetDefaults": {
    "build": { "cache": true },
    "test": { "cache": true },
    "lint": { "cache": true }
  }
}
```

**2. Rerunning only failed jobs causes timeout**

When a CI run fails and you click "Re-run failed jobs" in GitHub Actions, only the main CI job reruns — the agent jobs do not restart. NX Cloud waits for agents that will never arrive, and the pipeline times out. Always rerun all jobs, or configure your CI to detect this:

```yaml
- name: Check for stale agents
  if: github.run_attempt > 1
  run: |
    echo "::warning::Rerunning all jobs. NX Agents require a fresh start."
    npx nx-cloud start-ci-run --distribute-on="5 linux-medium-js" --stop-agents-after="e2e"
```

**3. `--stop-agents-after` set to the wrong target**

If you set `--stop-agents-after="build"` but your pipeline also runs `e2e` after build, agents shut down before E2E tasks are distributed. E2E tasks fall back to the CI runner (slow) or fail entirely. Set `--stop-agents-after` to the last target in your pipeline:

```bash
npx nx-cloud start-ci-run --distribute-on="5 linux-medium-js" --stop-agents-after="e2e"
```

**4. Agents missing system dependencies for E2E**

Default `linux-medium-js` agents do not have browser binaries installed. Playwright E2E tasks fail with "browser not found". Use a launch template with browsers or add an init step:

```yaml
# .nx/workflows/agents.yaml
launch-templates:
  mfe-e2e-agent:
    init-steps:
      - run: npx playwright install --with-deps chromium
```

**5. Agent count too high for small PRs**

Requesting 10 agents for a PR that changes one test file means 9 agents sit idle (burning compute credits) while 1 agent runs a single test. Use dynamic allocation based on the affected project count to match agent count to workload.

## Advanced Patterns

### E2E Task Atomizer

NX Cloud can split a single E2E target into multiple tasks — one per test file or per Playwright project. This distributes a 10-minute E2E suite across 5 agents for a 2-minute wall-clock time:

```bash
npx nx-cloud start-ci-run \
  --distribute-on="3 linux-medium-js, 2 linux-medium-js-browser" \
  --stop-agents-after="e2e" \
  --with-env-vars="NX_CLOUD_DISTRIBUTED_EXECUTION_AGENT_COUNT"
```

The atomizer is configured in the NX Cloud dashboard under workspace settings. It analyses your Playwright config's `projects` array and test file structure to create atomic tasks.

### Flaky Task Detection and Re-runs

NX Agents automatically detect flaky tasks — tasks that fail intermittently. When a task fails, NX Cloud checks if it has failed intermittently in recent runs. If flagged as flaky, it is automatically re-run on the same or a different agent:

```bash
# View flaky tasks in the NX Cloud dashboard
# CI Pipeline Executions → Flaky Tasks
```

This eliminates the "just rerun CI" pattern that wastes developer time on intermittent E2E failures.

### Agent Resource Usage Monitoring

NX 22.1+ records CPU and RAM usage per task per agent. Access this in the NX Cloud dashboard to identify:

- Tasks that need more resources (move to `linux-large-js`).
- Tasks that are over-provisioned (move to `linux-small-js`).
- Memory leaks in test suites (RAM climbs across sequential tests on one agent).

Use this data to optimise launch templates and agent counts for your MFE workspace.

## Testing

Validate that NX Agents configuration is correct by checking workspace setup:

```typescript
// tools/tests/nx-agents-config.spec.ts
import { readFileSync, existsSync } from 'node:fs';
import { join } from 'node:path';
import { describe, it, expect } from 'vitest';

describe('NX Agents Configuration', () => {
  const nxJson = JSON.parse(
    readFileSync(join(process.cwd(), 'nx.json'), 'utf-8')
  );

  it('workspace is connected to NX Cloud', () => {
    expect(nxJson.nxCloudId).toBeDefined();
    expect(nxJson.nxCloudId.length).toBeGreaterThan(0);
  });

  it('all build targets are cacheable (required for agents)', () => {
    const targetDefaults = nxJson.targetDefaults ?? {};
    const build = targetDefaults['build'];
    expect(build?.cache, 'build must be cacheable for NX Agents').toBe(true);
  });

  it('CI workflow exists with start-ci-run command', () => {
    const ciPath = join(process.cwd(), '.github', 'workflows', 'ci.yml');
    if (existsSync(ciPath)) {
      const ciContent = readFileSync(ciPath, 'utf-8');
      expect(ciContent).toContain('start-ci-run');
      expect(ciContent).toContain('--distribute-on');
      expect(ciContent).toContain('--stop-agents-after');
    }
  });

  it('test and lint targets are cacheable', () => {
    const targetDefaults = nxJson.targetDefaults ?? {};
    expect(targetDefaults['test']?.cache).toBe(true);
    expect(targetDefaults['lint']?.cache).toBe(true);
  });
});
```

Run:

```bash
npx vitest run tools/tests/nx-agents-config.spec.ts
```

## Related Topics

- [9. NX Cloud](./009-nx-cloud.md) — remote cache is the transport layer that agents use to share artefacts
- [8. Local DB cache](./008-local-db-cache.md) — local cache that agents populate and consume
- [5. nx affected](./005-nx-affected.md) — `affected` determines the task set; agents distribute it
- 323. NX Agents — distributing task graph across ephemeral CI runners — the CI/CD deployment guide for agents
- 260. Playwright in CI — Docker, sharding across NX Agents — E2E distribution patterns
