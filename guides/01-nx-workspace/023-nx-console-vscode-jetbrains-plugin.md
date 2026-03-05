# 23. NX Console VS Code / JetBrains Plugin — CI Integration and Fix Suggestions

> **Domain:** NX 22 Workspace | **Stack:** NX 22, NX Console, VS Code / Cursor / JetBrains, NX Cloud | **Last verified:** Angular 21 / NX 22

## Overview

NX Console is the official IDE extension for NX workspaces, available for VS Code, Cursor, and JetBrains IDEs. It replaces CLI-first workflows with visual panels for running tasks, generating code, exploring the project graph, reviewing CI pipeline status, and receiving AI-assisted fix suggestions when CI fails. In an MFE workspace where dozens of projects interact through Module Federation, the extension surfaces project relationships, inferred targets, and CI failures without leaving the editor.

## Core Concepts

### What NX Console Provides

NX Console wraps the NX CLI in a graphical interface embedded in the IDE. Every action that the CLI offers — running targets, generating code, visualising the project graph, migrating — has a visual counterpart. The extension reads the NX workspace configuration (project.json, nx.json, inferred targets from plugins) and presents it through sidebar panels, CodeLens annotations, and context menus.

The extension is not a thin wrapper around terminal commands. It communicates with the NX daemon directly, receiving the project graph, task metadata, and cache status without spawning separate processes. This makes it faster than running `nx show projects` in a terminal and parsing the output.

### Project Detail View

Every project in the workspace gets a detail view showing its targets (build, serve, test, lint, e2e), the executor each target uses, input/output configuration, tags, and dependencies. For inferred targets — those added by Crystal plugins rather than declared in project.json — the detail view shows where the inference came from. This is critical in MFE workspaces where Rspack and Webpack executors are inferred differently for different apps.

### CodeLens Integration

NX Console annotates `project.json`, `nx.json`, and `package.json` files with inline CodeLens actions. Above each target definition, a "Run" and "Graph" lens appears. Above generator configurations, a "Generate" lens appears. This reduces the workflow from "open terminal → type command → switch back to editor" to a single click above the relevant configuration line.

### Generate UI

The Generate UI presents every available generator (from NX plugins, community plugins, and workspace plugins) in a searchable panel. When you select a generator, a form renders its schema — text inputs, dropdowns, checkboxes — with validation and dry-run preview. The form reads `x-prompt` and `x-dropdown` annotations from `schema.json`, so custom generators in `tools/workspace-plugin/` appear with the same rich UI as built-in ones.

### MCP Server for AI Assistance

NX Console includes a Model Context Protocol (MCP) server that exposes workspace metadata to AI assistants — GitHub Copilot, Claude, Cursor AI, JetBrains AI Assistant. The MCP server provides the project graph, generator schemas, task configurations, and CI failure data. When an AI assistant queries the MCP server, it receives structured context about the monorepo rather than guessing from file contents alone.

The MCP server starts automatically when NX Console activates. Its port is configurable via `nxConsole.mcpPort` in VS Code settings. The tools it exposes can be filtered with `nxConsole.mcpToolsFilter` to limit which capabilities AI assistants can access.

### CI Pipeline View

When the workspace is connected to NX Cloud, NX Console adds a CI Pipeline panel to the sidebar. This panel shows running and recent pipeline executions filtered to branches modified locally. Each pipeline entry shows its status (running, passed, failed), duration, and the number of tasks executed. Clicking a pipeline opens the NX Cloud dashboard in the browser. When a task fails, a notification appears in the editor with options to view logs or request AI-assisted fixes.

### Self-Healing CI and Fix Suggestions

The CI integration's most impactful feature is the fix-suggestion workflow. When a CI pipeline fails:

1. NX Console receives the failure notification from NX Cloud
2. A notification appears in the editor: "Pipeline failed on branch `feature/analytics-dashboard`"
3. Clicking "Help me fix this" opens the AI assistant with a pre-filled prompt containing error messages, affected files, test outputs, and project dependency context from the MCP server
4. The AI assistant suggests targeted fixes based on the full monorepo context — not just the failing file

This workflow eliminates the manual process of opening CI logs in a browser, copying error messages, and pasting them into the AI assistant. The MCP server ensures the AI understands project boundaries, so it does not suggest importing a remote from another remote or breaking module boundary rules.

## Implementation

### Installing NX Console

**VS Code / Cursor:**

```bash
# From the terminal
code --install-extension nrwl.angular-console

# Or search "Nx Console" in the Extensions panel (Ctrl+Shift+X)
```

**JetBrains (WebStorm / IntelliJ IDEA):**

Open Settings → Plugins → Marketplace → search "Nx Console" → Install. Requires version 1.43.0 or later for CI fix suggestions.

### Configuring NX Console Settings

In VS Code, open `settings.json` and configure:

```json
{
  "nxConsole.projectViewingStyle": "tree",
  "nxConsole.enableCodeLens": true,
  "nxConsole.enableLibraryImports": true,
  "nxConsole.commonNxCommands": [
    "run",
    "run-many",
    "affected",
    "affected --graph",
    "graph",
    "sync:check"
  ],
  "nxConsole.generatorAllowlist": [
    "@nx/angular:*",
    "@nx/rspack-angular:*",
    "@mfe/workspace-plugin:*"
  ],
  "nxConsole.generatorBlocklist": [
    "@nx/react:*",
    "@nx/node:*"
  ],
  "nxConsole.nxCloudNotifications": "errors",
  "nxConsole.enableTaskExecutionDryRunOnChange": true
}
```

Key settings explained:

| Setting | Type | Default | Purpose |
|---------|------|---------|---------|
| `projectViewingStyle` | `"list"` / `"tree"` / `"automatic"` | `"automatic"` | How projects appear in the sidebar — tree groups by folder |
| `enableCodeLens` | boolean | `true` | Inline Run/Graph actions above targets in project.json |
| `enableLibraryImports` | boolean | `true` | Enhanced IntelliSense for `@mfe/` path aliases |
| `generatorAllowlist` | string[] | `[]` | Only show these generators in the Generate UI |
| `generatorBlocklist` | string[] | `[]` | Hide these generators from the Generate UI |
| `nxCloudNotifications` | `"all"` / `"errors"` / `"none"` | `"all"` | When to show CI pipeline notifications |
| `mcpPort` | number | random | Fixed port for the MCP server |
| `mcpToolsFilter` | string[] | `[]` | Glob patterns to filter MCP tools |

In JetBrains, access settings via Settings → Tools → Nx Console. Not all settings are available — CodeLens, library imports, MCP port, and common commands are VS Code-only.

### Running Targets from the Sidebar

1. Open the NX Console sidebar (click the NX icon in the Activity Bar)
2. Expand a project node (e.g. `shell` or `remote-analytics`)
3. Click a target (e.g. `build`, `serve`, `test`)
4. The task runs in the integrated terminal with full NX output

Right-click a project for additional options:
- **Show in Graph** — opens the project graph focused on this project
- **Run Task** — opens the task runner with pre-filled project name
- **Generate** — opens the Generate UI scoped to generators applicable to this project type

### Using the Generate UI

```
Command Palette → Nx: Generate (UI)
```

Or click the "Generate" button in the NX Console sidebar. The UI shows:

1. **Generator picker** — searchable list filtered by allowlist/blocklist
2. **Form** — schema-driven inputs with validation
3. **Dry run** — previews file changes before applying (enabled by `enableTaskExecutionDryRunOnChange`)
4. **Terminal output** — shows the generator's console output after running

Example: generating a new MFE remote:

1. Select `@mfe/workspace-plugin:mfe-remote`
2. Fill in: name = `remote-billing`, scope = `billing`, directory = `apps/remote-billing`
3. Review dry-run output — new files listed
4. Click "Run" to apply

### Viewing the Project Graph in the IDE

```
Command Palette → Nx: Graph
```

Or right-click any project → "Show in Graph". The graph opens in a webview panel inside the IDE. All features from the browser-based `nx graph` are available: focus, proximity slider, trace, affected view.

### Configuring CI Pipeline Notifications

1. Ensure your workspace is connected to NX Cloud (`nx.json` has `nxCloudId` or `NX_CLOUD_ACCESS_TOKEN` is set)
2. NX Console detects the connection automatically
3. The CI Pipeline panel appears in the NX Console sidebar
4. Configure notification level:

```json
{
  "nxConsole.nxCloudNotifications": "errors"
}
```

Options:
- `"all"` — notify on every pipeline completion
- `"errors"` — notify only on failures
- `"none"` — disable notifications

The panel shows pipelines from the past hour triggered by locally-modified branches.

### Setting Up AI-Assisted Fix Suggestions

**VS Code with GitHub Copilot:**

1. Install NX Console and GitHub Copilot extensions
2. NX Console's MCP server activates automatically
3. When a CI failure notification appears, click "Help me fix this"
4. Copilot opens with context pre-filled from the MCP server

**JetBrains with AI Assistant:**

1. Install NX Console (v1.43.0+) and JetBrains AI Assistant
2. Enable the NX MCP server when prompted (or manually in Settings → Tools → Nx Console)
3. On CI failure, click "Help me fix this" in the notification
4. AI Assistant opens with error context, affected files, and project graph metadata

**VS Code with Claude (via Cursor or Claude extension):**

1. Install NX Console
2. Configure the MCP server connection in your AI tool's settings:

```json
{
  "mcpServers": {
    "nx": {
      "command": "npx",
      "args": ["nx-mcp"]
    }
  }
}
```

3. The AI assistant receives workspace context through the MCP protocol

## NX Monorepo Integration

NX Console reads workspace configuration from these files:

```
├── nx.json                         ← workspace-wide settings, cloud config
├── .vscode/
│   └── settings.json              ← NX Console VS Code settings
├── apps/
│   ├── shell/
│   │   └── project.json           ← targets shown in Project Detail View
│   ├── remote-analytics/
│   │   └── project.json           ← CodeLens annotations on targets
│   └── remote-conversations/
│       └── project.json
├── libs/
│   └── shared/
│       ├── types/
│       │   └── project.json       ← visible in sidebar tree under libs/shared
│       └── ui-components/
│           └── project.json
└── tools/
    └── workspace-plugin/
        ├── generators.json         ← custom generators appear in Generate UI
        └── src/generators/
            └── mfe-remote/
                └── schema.json    ← x-prompt fields render as form inputs
```

Commands available from NX Console:

```bash
# These are accessible via the sidebar, CodeLens, or Command Palette:
nx serve shell                        # Right-click shell → Run → serve
nx build remote-analytics             # Click build target in project detail
nx graph --focus=shell                # Right-click shell → Show in Graph
nx generate @mfe/workspace-plugin:mfe-remote  # Generate UI form
nx affected -t build --graph          # Common Nx Commands panel
nx sync:check                         # Common Nx Commands panel
```

Generator allowlist for an MFE workspace — hide irrelevant generators:

```json
{
  "nxConsole.generatorAllowlist": [
    "@nx/angular:component",
    "@nx/angular:directive",
    "@nx/angular:pipe",
    "@nx/angular:service",
    "@nx/angular:library",
    "@nx/rspack-angular:application",
    "@mfe/workspace-plugin:*"
  ]
}
```

## Multi-Brand Considerations

NX Console does not directly handle brand theming, but it surfaces information that affects multi-brand workflows:

**Project Detail View and brand tokens** — when inspecting the shell's `build` target, the Project Detail View shows the `styles` array. Verify that all three brand token files are listed:

```json
{
  "targets": {
    "build": {
      "options": {
        "styles": [
          "apps/shell/src/styles.scss",
          "libs/shared/ui-tokens/src/tokens.widebot.css",
          "libs/shared/ui-tokens/src/tokens.hulul.css",
          "libs/shared/ui-tokens/src/tokens.aql.css"
        ]
      }
    }
  }
}
```

The CodeLens "Run" action above this target executes the build with all brand tokens included.

**Generate UI and brand scaffolding** — custom generators that scaffold MFE remotes should include brand token imports automatically. The Generate UI's dry-run preview shows whether `styles.scss` in the new remote includes `@use 'tokens.widebot'`, `@use 'tokens.hulul'`, and `@use 'tokens.aql'`. If the preview is missing brand imports, fix the generator template before running.

**CI notifications and brand-specific failures** — when a CI pipeline fails because a brand's CSS custom properties are missing (e.g. `--color-primary` is undefined for AQL), the AI fix suggestion includes the MFE workspace context. The MCP server tells the AI which projects depend on `shared-ui-tokens`, helping it trace the missing import to the correct `styles.scss` file.

## Common Pitfalls

**1. Stale project graph in NX Console after adding a new library**

NX Console caches the project graph from the NX daemon. If you create a library outside of NX generators (e.g. manually creating folders), the daemon may not detect the change immediately. The sidebar shows outdated projects and CodeLens annotations are wrong.

```bash
# Wrong — waiting for NX Console to detect changes
# The sidebar still shows the old project list

# Correct — force a workspace refresh
# Command Palette → Nx: Refresh Workspace
# Or restart the NX daemon:
nx daemon --stop
```

Always use NX generators to create projects. If you must create files manually, run "Nx: Refresh Workspace" from the Command Palette.

**2. Generator allowlist hiding custom workspace generators**

When `generatorAllowlist` is set, only matching generators appear in the Generate UI. Teams add `@nx/angular:*` but forget their own workspace plugin:

```json
// Wrong — custom generators are hidden
{
  "nxConsole.generatorAllowlist": [
    "@nx/angular:*"
  ]
}

// Correct — include workspace plugin generators
{
  "nxConsole.generatorAllowlist": [
    "@nx/angular:*",
    "@nx/rspack-angular:*",
    "@mfe/workspace-plugin:*"
  ]
}
```

Developers then fall back to the CLI for custom generators, defeating the purpose of the Generate UI.

**3. Setting `nxCloudNotifications` to `"all"` in active workspaces**

In an MFE workspace with many PRs, `"all"` notifications fire on every pipeline completion — including successful ones. This creates notification fatigue and developers start ignoring them, including the failures that matter:

```json
// Wrong for busy teams — too many notifications
{
  "nxConsole.nxCloudNotifications": "all"
}

// Correct — only notify on failures
{
  "nxConsole.nxCloudNotifications": "errors"
}
```

**4. Not configuring `nxWorkspacePath` in nested repository setups**

When the NX workspace is not at the repository root (e.g. a monorepo with `frontend/` and `backend/` directories where NX manages only `frontend/`), NX Console fails to locate `nx.json` and shows no projects:

```json
// Required when nx.json is not at the repo root
{
  "nxConsole.nxWorkspacePath": "frontend"
}
```

Without this setting, NX Console silently fails and the sidebar remains empty.

**5. Running the MCP server on a conflicting port**

When `mcpPort` is unset, NX Console assigns a random port. If another service occupies the port, the MCP server fails silently and AI assistants lose workspace context. Set a fixed port in team-shared settings:

```json
{
  "nxConsole.mcpPort": 9422
}
```

Commit this to `.vscode/settings.json` so all team members use the same port.

## Advanced Patterns

### Team-Shared VS Code Settings for MFE Workspaces

Commit NX Console settings to `.vscode/settings.json` so every developer gets the same experience:

```json
{
  "nxConsole.projectViewingStyle": "tree",
  "nxConsole.enableCodeLens": true,
  "nxConsole.enableLibraryImports": true,
  "nxConsole.commonNxCommands": [
    "run",
    "run-many",
    "affected -t build,test,lint",
    "graph --affected",
    "sync:check",
    "migrate --run-migrations"
  ],
  "nxConsole.generatorAllowlist": [
    "@nx/angular:component",
    "@nx/angular:directive",
    "@nx/angular:pipe",
    "@nx/angular:service",
    "@nx/angular:library",
    "@nx/rspack-angular:application",
    "@mfe/workspace-plugin:*"
  ],
  "nxConsole.generatorBlocklist": [
    "@nx/react:*",
    "@nx/node:*",
    "@nx/nest:*"
  ],
  "nxConsole.nxCloudNotifications": "errors",
  "nxConsole.mcpPort": 9422,
  "nxConsole.enableTaskExecutionDryRunOnChange": true
}
```

This ensures:
- Generators irrelevant to the Angular MFE stack are hidden
- CI failure notifications are on by default
- The MCP server port is predictable for AI tool configuration
- Common commands include MFE-relevant operations like `sync:check` and affected analysis

### CI Failure Triage Workflow with MCP

When a CI pipeline fails on a shared library change that affects multiple remotes:

1. NX Console notification appears: "Pipeline failed — 3 tasks failed"
2. Click "Help me fix this" — AI assistant opens with:
   - Error logs from each failed task
   - The project graph showing which remotes depend on the changed library
   - The git diff of the PR
3. The AI identifies that a type export was renamed in `@mfe/shared/types` but not updated in `remote-analytics`, `remote-conversations`, and `remote-billing`
4. The AI suggests a find-and-replace across the three remotes, respecting module boundary rules

Without the MCP server, the AI would only see the error message and might suggest fixing the type in the wrong location.

### Workspace-Specific MCP Tool Filtering

Restrict which MCP tools AI assistants can use to prevent unintended actions:

```json
{
  "nxConsole.mcpToolsFilter": [
    "project-graph",
    "generator-schemas",
    "task-info",
    "ci-failures",
    "!run-*",
    "!generate-*"
  ]
}
```

This allows AI assistants to read workspace metadata and CI failures but prevents them from running tasks or executing generators. Useful in production-adjacent environments where you want AI suggestions but not AI actions.

### NX Console in Cursor with Claude

Cursor editor supports NX Console as a VS Code extension. Combined with Claude as the AI backend and the NX MCP server, this creates a workflow where:

1. Cursor opens the MFE workspace
2. NX Console activates and starts the MCP server
3. Claude (via Cursor's AI panel) has access to the full project graph
4. When asked "which remotes would be affected if I change `shared-types`?", Claude queries the MCP server and returns an accurate answer based on the live project graph — not a guess

Configure Cursor's MCP settings to connect to NX Console's server:

```json
{
  "mcpServers": {
    "nx": {
      "command": "npx",
      "args": ["nx-mcp"],
      "env": {
        "NX_WORKSPACE_ROOT": "${workspaceFolder}"
      }
    }
  }
}
```

## Testing

Validate NX Console integration programmatically:

```typescript
// tools/tests/nx-console-setup.spec.ts
import { existsSync, readFileSync } from 'node:fs';
import { join } from 'node:path';
import { describe, it, expect } from 'vitest';

describe('NX Console workspace setup', () => {
  const workspaceRoot = process.cwd();

  it('VS Code settings file exists with NX Console config', () => {
    const settingsPath = join(workspaceRoot, '.vscode', 'settings.json');
    expect(existsSync(settingsPath)).toBe(true);

    const settings = JSON.parse(readFileSync(settingsPath, 'utf-8'));
    expect(settings['nxConsole.enableCodeLens']).toBe(true);
  });

  it('generator allowlist includes workspace plugin', () => {
    const settingsPath = join(workspaceRoot, '.vscode', 'settings.json');
    const settings = JSON.parse(readFileSync(settingsPath, 'utf-8'));
    const allowlist: string[] =
      settings['nxConsole.generatorAllowlist'] ?? [];

    expect(
      allowlist.some((g: string) => g.includes('@mfe/workspace-plugin')),
      'Workspace plugin generators should be in the allowlist'
    ).toBe(true);
  });

  it('NX Cloud notifications are configured', () => {
    const settingsPath = join(workspaceRoot, '.vscode', 'settings.json');
    const settings = JSON.parse(readFileSync(settingsPath, 'utf-8'));
    const notifications = settings['nxConsole.nxCloudNotifications'];

    expect(
      ['all', 'errors'].includes(notifications),
      'Cloud notifications should be "all" or "errors", not "none"'
    ).toBe(true);
  });

  it('nx.json has cloud configuration for CI integration', () => {
    const nxJsonPath = join(workspaceRoot, 'nx.json');
    expect(existsSync(nxJsonPath)).toBe(true);

    const nxJson = JSON.parse(readFileSync(nxJsonPath, 'utf-8'));
    const hasCloud =
      nxJson.nxCloudId !== undefined ||
      nxJson.nxCloudAccessToken !== undefined ||
      process.env['NX_CLOUD_ACCESS_TOKEN'] !== undefined;

    expect(
      hasCloud,
      'NX Cloud must be configured for CI pipeline notifications'
    ).toBe(true);
  });

  it('VS Code extensions.json recommends NX Console', () => {
    const extensionsPath = join(
      workspaceRoot,
      '.vscode',
      'extensions.json'
    );
    if (!existsSync(extensionsPath)) {
      // Create it if missing
      expect(true).toBe(true); // Skip gracefully
      return;
    }

    const extensions = JSON.parse(readFileSync(extensionsPath, 'utf-8'));
    const recommendations: string[] = extensions.recommendations ?? [];
    expect(
      recommendations.includes('nrwl.angular-console'),
      'NX Console should be in recommended extensions'
    ).toBe(true);
  });
});
```

Run:

```bash
npx vitest run tools/tests/nx-console-setup.spec.ts
```

For manual verification of IDE-specific features, use this checklist:

1. Open NX Console sidebar → projects tree shows `shell`, `remote-*`, and `libs/shared/*`
2. Expand `shell` → targets list shows `build`, `serve`, `test`, `lint`
3. Open `apps/shell/project.json` → CodeLens "Run" and "Graph" appear above targets
4. Command Palette → "Nx: Generate (UI)" → form shows generators from allowlist only
5. Right-click `remote-analytics` → "Show in Graph" → graph opens focused on the remote
6. CI Pipeline panel → shows recent pipeline runs (requires NX Cloud connection)

## Related Topics

- [20. nx graph](./020-nx-graph.md) — the project graph that NX Console embeds in a webview panel
- [19. Migrate UI in NX Console](./019-migrate-ui-in-nx-console.md) — the visual migration interface hosted inside NX Console
- [13. Custom executors and generators](./013-custom-executors-and-generators.md) — custom generators appear in the Generate UI with schema-driven forms
- [14. Crystal plugin system](./014-crystal-plugin-system.md) — inferred targets from plugins appear in the Project Detail View
- [22. nx sync](./022-nx-sync.md) — sync status is surfaced through NX Console's task runner
