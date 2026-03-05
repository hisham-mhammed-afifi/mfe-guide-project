# 7. Terminal UI (TUI) — Multi-Task Log Viewer Introduced in NX 21

> **Domain:** NX 22 Workspace | **Stack:** NX 22, Rust (ratatui), Angular 21 | **Last verified:** Angular 21 / NX 22

## Overview

The Terminal UI (TUI) replaces the traditional interleaved log stream with an interactive multi-panel interface when running NX tasks. In an MFE workspace where `nx serve shell` starts the shell, multiple remote dev servers, and possibly a code generator in watch mode, the old behavior dumped all output into a single stream — making it impossible to find a specific remote's error. The TUI gives each task its own panel, supports keyboard navigation, filtering, and pinning, so developers can monitor a dozen concurrent processes from one terminal.

## Core Concepts

Before NX 21, running `nx run-many -t serve --parallel` mixed output from every project into a single terminal stream. Build errors from `remote-analytics` were buried between Rspack progress logs from the shell and lint warnings from `shared-types`. The only options were to run tasks in separate terminals or pipe output to files.

The TUI solves this by rendering a two-panel layout:

- **Task list panel** (left) — shows every task in the current run with its status: running, succeeded, failed, or cached. Tasks are grouped and scrollable.
- **Log output panel** (right) — shows the real-time output of the currently selected task. Scrollable independently of the task list.

The TUI is built on **ratatui**, a Rust library for terminal interfaces. NX's core was partially rewritten in Rust (starting in NX 20), and the TUI leverages this for smooth rendering, efficient process management, and cross-platform pseudo-terminal handling.

### When the TUI Activates

The TUI activates automatically when all three conditions are met:

1. The terminal is interactive (TTY attached) — **not** in CI environments.
2. The platform is supported — macOS and Linux from NX 21; Windows from NX 22.1.
3. The TUI is not explicitly disabled via flag, environment variable, or config.

In CI, NX falls back to the traditional streaming output, which is better for log aggregation and artifact capture.

### Task States

Each task in the list shows one of these states:

- **Running** — the task is actively executing, output is streaming.
- **Succeeded** — the task completed with exit code 0.
- **Failed** — the task completed with a non-zero exit code. Failed tasks are visually highlighted for quick identification.
- **Cached** — the task had a cache hit and was restored without execution. Cached tasks appear instantly with their replayed output.

For continuous tasks (dev servers, watchers), the state remains "Running" until the user exits or a dependent task completes and triggers shutdown.

### Keyboard Controls

| Key | Action |
|-----|--------|
| `↑` / `↓` or `j` / `k` | Navigate task list |
| `Space` | Open full-screen output for selected task |
| `Tab` | Enter scroll mode in the output panel |
| `↑` / `↓` (in scroll mode) | Scroll output up/down |
| `/` | Filter task list by project name |
| `1` | Pin selected task to output slot 1 (always visible) |
| `2` | Pin selected task to output slot 2 |
| `?` | Show help with all keyboard shortcuts |
| `q` | Exit the TUI and terminate all running tasks |
| `Ctrl+C` | Force exit |

Pinning is particularly useful in MFE development — pin the shell's serve output to slot 1 and the remote you are actively developing to slot 2, then browse other tasks in the main panel.

## Implementation

### Default Configuration in `nx.json`

The TUI is enabled by default in NX 22. You can customise its behavior:

```json
{
  "tui": {
    "enabled": true,
    "autoExit": 3
  }
}
```

- **`enabled`** — `true` (default) or `false`. When `false`, NX uses the traditional streaming output even in interactive terminals.
- **`autoExit`** — controls what happens when all tasks finish:
  - A **number** (default `3`): TUI stays open for that many seconds after all tasks complete, then exits.
  - **`false`**: TUI stays open until `Ctrl+C`. Useful when you want to scroll through output after tasks finish.
  - **`true`**: TUI exits immediately when all tasks finish.

### Disabling the TUI

Three methods, useful in different contexts:

```bash
# Per-command flag
nx build shell --no-tui

# Environment variable (useful in shell aliases)
NX_TUI=false nx serve shell

# Permanent in nx.json
```

```json
{
  "tui": {
    "enabled": false
  }
}
```

### Running Multiple Tasks with the TUI

The TUI shines with `run-many` and continuous tasks:

```bash
# Serve all MFE apps — TUI shows shell + all remotes in separate panels
nx run-many -t serve --parallel

# Build all affected — TUI shows each project's build progress
nx affected -t build

# Serve shell with all remotes (via Module Federation continuous tasks)
nx serve shell
# The TUI shows: shell:serve, remote-conversations:serve, remote-analytics:serve, etc.
```

### TUI with Continuous Tasks

When `nx serve shell` chains continuous tasks (shell serve → remote serves → code gen watchers), the TUI displays all of them:

```
┌──────────────────────────┬──────────────────────────────────────────────┐
│  TASKS                   │  OUTPUT: shell:serve                         │
│                          │                                              │
│  ● shell:serve      ▶   │  > rspack serve                              │
│  ● remote-conv:serve ▶  │  ✓ Module Federation: 3 remotes connected    │
│  ● remote-analy:serve ▶ │  ✓ Compiled successfully in 2.1s             │
│  ● remote-kb:serve   ▶  │  ℹ Listening on http://localhost:4200        │
│  ✓ shared-types:build ✓ │                                              │
│  ✓ shared-util:build  ✓ │                                              │
│                          │                                              │
│  [↑↓] Navigate  [/] Filter  [1][2] Pin  [?] Help                      │
└──────────────────────────┴──────────────────────────────────────────────┘
```

Selecting `remote-conv:serve` switches the output panel to show that remote's Rspack logs. Build tasks that completed (cached or ran) appear with a checkmark.

### Filtering in Large Workspaces

With 30+ projects, the task list gets long. Press `/` and type a project name fragment:

```
Filter: remote-conv
```

The task list narrows to matching entries. Press `Escape` to clear the filter.

### CI Pipeline — TUI Disabled Automatically

In CI environments (where `CI=true` or no TTY is attached), the TUI is automatically disabled. Output streams to stdout as plain text, which is compatible with GitHub Actions log viewers, Azure DevOps, and log aggregation tools:

```yaml
# .github/workflows/ci.yml
- name: Build affected
  run: nx affected -t build
  # No --no-tui needed — NX detects CI and disables TUI
```

If you need to force TUI off in a non-CI environment (e.g. a script that pipes output):

```bash
nx affected -t build --no-tui 2>&1 | tee build.log
```

## NX Monorepo Integration

The TUI integrates with the task runner and project graph:

**Task graph awareness** — the TUI orders tasks by their execution dependencies. Upstream builds appear first, downstream tasks appear as they start. Failed upstream tasks are highlighted, and their downstream dependents show as skipped.

**NX Console integration** — NX Console (VS Code / JetBrains) provides an embedded terminal that supports the TUI. Running tasks from NX Console's UI launches the TUI in the integrated terminal panel.

**NX Cloud** — when NX Cloud remote caching is enabled, cached tasks in the TUI show instantly with a "cached" badge. Distributed task execution (NX Agents) does not use the TUI — agents run headless and report back to NX Cloud's web dashboard.

Configuration file locations:

- `nx.json` — `tui.enabled`, `tui.autoExit` settings
- Environment: `NX_TUI=false` to disable globally via shell profile

Useful commands:

```bash
# Serve shell + all remotes with TUI
nx serve shell

# Build everything in parallel with TUI
nx run-many -t build --parallel=5

# Run tests for affected projects with TUI
nx affected -t test

# View task graph without executing (opens browser, not TUI)
nx affected -t build --graph
```

## Multi-Brand Considerations

The TUI is brand-agnostic — it displays task output regardless of which brand (WideBot, Hulul, AQL) the shell resolves to. However, during brand-specific testing, you can use pinning to keep the shell's output visible while switching between brand-specific E2E test outputs:

1. Pin `shell:serve` to slot 1 (press `1`) — always see the shell's server status.
2. Navigate to the E2E task for the brand under test and pin to slot 2.
3. The main panel remains free for browsing other task outputs.

If running brand-specific serve targets (`serve:widebot`, `serve:hulul`, `serve:aql` as described in the continuous tasks guide), each appears as a separate entry in the TUI task list, making it easy to compare logs across brands.

## Common Pitfalls

**1. Piping output with TUI enabled corrupts log files**

The TUI uses ANSI escape codes and terminal control sequences for rendering. Piping `nx serve shell > output.log` captures TUI rendering artifacts instead of clean logs. Always disable the TUI when piping:

```bash
nx serve shell --no-tui > output.log 2>&1
```

Or use the environment variable in scripts:

```bash
NX_TUI=false nx run-many -t build | tee build.log
```

**2. `tui.enabled` in `nx.json` not respected in older NX 22.0**

A known issue in early NX 22.0 releases caused `nx run-many` and `nx affected` to ignore `tui.enabled: true` in `nx.json`, requiring the explicit `--tui` flag. This was fixed in NX 22.1+. If you experience this, upgrade:

```bash
nx migrate latest
nx migrate --run-migrations
```

**3. Interactive prompts swallowed by the TUI**

Some tools (e.g. Expo, Angular schematics) prompt for interactive input during execution. The TUI captures the prompt in the output panel but may not forward keyboard input correctly. If a task requires interactive prompts, run it outside the TUI:

```bash
nx generate @nx/angular:component --no-tui
```

Or disable the TUI globally when running generators:

```bash
NX_TUI=false nx generate @nx/angular:library shared-new-lib
```

**4. Windows pseudo-terminal issues on NX versions before 22.1**

NX 21 disabled the TUI on Windows due to pseudo-terminal compatibility problems. Running `nx serve shell` on Windows with NX 21 falls back to streaming output. Upgrade to NX 22.1+ for Windows TUI support:

```bash
nx migrate 22.1.0
nx migrate --run-migrations
```

**5. TUI hides build errors when `autoExit` is too fast**

With the default `"autoExit": 3`, the TUI closes 3 seconds after all tasks finish. If a build fails silently (exit code 0 but incorrect output), you may not notice the failure before the TUI closes. Set `"autoExit": false` during active development to keep the TUI open:

```json
{
  "tui": {
    "autoExit": false
  }
}
```

Press `q` to exit manually after reviewing all task outputs.

## Advanced Patterns

### AI-Assisted Error Resolution via TUI

NX 22+ integrates the TUI with AI assistants through the NX MCP (Model Context Protocol) server. The TUI exposes an RPC server that sends real-time task state and output to connected AI agents. When a build fails, an AI assistant (e.g. Claude Code with the NX MCP) can read the error output directly from the TUI and suggest fixes.

To enable this, ensure the NX MCP server is configured:

```json
{
  "tui": {
    "enabled": true
  }
}
```

The MCP connection is automatic when an AI assistant with NX MCP support is running in the same workspace. The assistant receives task status updates, error messages, and stack traces in real time — no manual copy-paste needed.

### Custom `autoExit` for Different Workflows

Use environment-specific `autoExit` values. During active development, keep the TUI open. In pre-commit hooks, exit immediately:

```bash
# Development — keep TUI open
nx serve shell
# (autoExit: false in nx.json for serve workflows)

# Pre-commit — exit immediately
NX_TUI=false nx affected -t lint,test --parallel=3
# TUI is off entirely for non-interactive hooks
```

### Monitoring MFE Health via Pinned Outputs

During MFE integration testing, pin the shell's dev server output (slot 1) and the remote under test (slot 2). The shell's output shows Module Federation connection status:

```
✓ Module Federation: remote-conversations connected
✓ Module Federation: remote-analytics connected
✗ Module Federation: remote-knowledge-base failed to connect
```

If a remote fails to connect, its pinned output shows the Rspack error. This two-panel workflow replaces the old pattern of opening multiple terminal tabs and manually cross-referencing logs.

## Testing

The TUI itself does not require application-level testing — it is an NX infrastructure feature. However, you can validate that TUI configuration is correct:

```typescript
// tools/tests/tui-config.spec.ts
import { readFileSync } from 'node:fs';
import { join } from 'node:path';
import { describe, it, expect } from 'vitest';

describe('TUI Configuration', () => {
  const nxJson = JSON.parse(
    readFileSync(join(process.cwd(), 'nx.json'), 'utf-8')
  );

  it('TUI is enabled', () => {
    // TUI should be enabled (default) or explicitly true
    const tuiEnabled = nxJson.tui?.enabled;
    expect(tuiEnabled === undefined || tuiEnabled === true).toBe(true);
  });

  it('autoExit is configured for development', () => {
    const autoExit = nxJson.tui?.autoExit;
    // autoExit should be false or a number >= 3 for development comfort
    if (autoExit !== undefined) {
      expect(
        autoExit === false || (typeof autoExit === 'number' && autoExit >= 3),
        'autoExit should be false or at least 3 seconds'
      ).toBe(true);
    }
  });
});
```

For CI validation, ensure the TUI does not interfere with log capture:

```typescript
// tools/tests/ci-compat.spec.ts
import { execSync } from 'node:child_process';
import { describe, it, expect } from 'vitest';

describe('CI Compatibility', () => {
  it('nx build produces clean output with --no-tui', () => {
    const output = execSync(
      'nx show projects --no-tui --json',
      { encoding: 'utf-8', env: { ...process.env, NX_TUI: 'false' } }
    );
    // Output should be valid JSON without ANSI escape codes
    expect(() => JSON.parse(output)).not.toThrow();
  });
});
```

Run:

```bash
npx vitest run tools/tests/tui-config.spec.ts
```

## Related Topics

- [6. Continuous tasks](./006-continuous-tasks.md) — long-lived tasks that the TUI displays as persistent running entries
- [5. nx affected](./005-nx-affected.md) — `nx affected -t build` activates the TUI showing only affected projects
- 23. NX Console VS Code / JetBrains plugin — the IDE extension that embeds the TUI in its integrated terminal
- 80. Continuous tasks + Rspack MF — the shell/remote serve workflow visualised in the TUI
- 376. `nx run-many -t serve --parallel` — running all MFEs locally at once, the primary TUI use case
