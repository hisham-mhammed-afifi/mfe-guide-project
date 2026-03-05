# 16. `nx release` — Semantic Versioning, Changelog, and npm Publish

> **Domain:** NX 22 Workspace | **Stack:** NX 22, @nx/js, Conventional Commits, npm, GitHub Actions | **Last verified:** Angular 21 / NX 22

## Overview

`nx release` automates three phases of package publishing: version bumping, changelog generation, and registry publishing. In an MFE monorepo where shared libraries are published as npm packages for consumption by independently deployed remotes, `nx release` replaces manual version management with a deterministic, CI-friendly workflow that derives versions from commit history and publishes only changed packages.

## Core Concepts

### The Three Phases

`nx release` executes three sequential phases. Each can be run independently or together:

1. **Version** — determines the next version for each releasable project, updates `package.json` version fields, and updates dependent projects that reference the changed package to use the new version.
2. **Changelog** — derives a changelog from commit messages (Conventional Commits) or version plan files. Produces both workspace-level and per-project changelogs.
3. **Publish** — publishes projects to a registry (npm for TypeScript/JavaScript packages). Executes the `nx-release-publish` target on each project.

Running `nx release` without subcommands executes all three phases in sequence. Running `nx release version`, `nx release changelog`, or `nx release publish` executes a single phase.

### Fixed vs Independent Versioning

**Fixed** (default) — all releasable projects share a single version number. When any project changes, all projects are bumped to the same new version. This is simple but causes unnecessary version bumps for unchanged packages.

**Independent** — each project has its own version number. Only changed projects get version bumps. This is more complex but avoids unnecessary releases and is the correct choice when shared libraries evolve at different rates.

```json
{
  "release": {
    "projectsRelationship": "independent"
  }
}
```

### Conventional Commits

When enabled, `nx release` reads commit messages since the last release tag and automatically determines the version bump:

- **`fix(...): message`** → patch bump (1.0.0 → 1.0.1)
- **`feat(...): message`** → minor bump (1.0.0 → 1.1.0)
- **`feat(...): message` with `BREAKING CHANGE:` footer** → major bump (1.0.0 → 2.0.0)
- **`chore`, `docs`, `style`, `refactor`, `test`** → no bump (excluded from release)

The highest-priority bump wins. If commits since the last release include both `fix` and `feat`, the minor bump applies.

### Version Plans

An alternative to Conventional Commits — developers create markdown files in `.version-plans/` that declare intent:

```markdown
---
'@mfe/shared-types': minor
'@mfe/shared-ui-tokens': patch
---

Added new brand token variables for AQL rebrand.
```

Version plans are consumed by `nx release version` and deleted after the release is created. This approach gives developers explicit control over which packages get bumped and by how much.

### Release Groups

Release groups partition releasable projects into sets with different versioning strategies:

```json
{
  "release": {
    "groups": {
      "shared-libs": {
        "projects": ["shared-*"],
        "projectsRelationship": "independent",
        "changelog": { "createRelease": "github" }
      },
      "internal-tools": {
        "projects": ["tools-*"],
        "projectsRelationship": "fixed",
        "changelog": false
      }
    }
  }
}
```

Each group can have its own versioning strategy, changelog settings, and version format.

### Git Tags

`nx release` creates git tags after versioning. The tag pattern depends on the versioning strategy:

- **Fixed**: `v1.2.3`
- **Independent**: `@mfe/shared-types@1.2.3`

The tag pattern is configurable:

```json
{
  "release": {
    "releaseTagPattern": "v{version}"
  }
}
```

## Implementation

### Basic Setup for Shared Libraries

Configure `nx.json` for releasing shared libraries:

```json
{
  "release": {
    "projects": ["libs/shared/*"],
    "projectsRelationship": "independent",
    "version": {
      "conventionalCommits": true
    },
    "changelog": {
      "workspaceChangelog": {
        "createRelease": "github"
      },
      "projectChangelogs": {
        "file": "{projectRoot}/CHANGELOG.md",
        "createRelease": false
      }
    },
    "git": {
      "commit": true,
      "commitMessage": "chore(release): publish {version}",
      "tag": true
    }
  }
}
```

### Making Libraries Publishable

Libraries must be generated with the `--publishable` flag and an `--importPath`:

```bash
nx g @nx/angular:library shared-types \
  --directory=libs/shared/types \
  --publishable \
  --importPath=@mfe/shared-types \
  --buildable

nx g @nx/angular:library shared-ui-tokens \
  --directory=libs/shared/ui-tokens \
  --publishable \
  --importPath=@mfe/shared-ui-tokens \
  --buildable
```

Each publishable library has a `package.json` with the `name` matching the import path:

```json
{
  "name": "@mfe/shared-types",
  "version": "0.0.1",
  "peerDependencies": {
    "@angular/core": "^21.0.0"
  }
}
```

### Running a Release Locally

Always dry-run first:

```bash
# Dry run — shows what would happen without changing anything
nx release --dry-run

# First release — no previous tag to compare against
nx release --first-release --dry-run

# Actual release (version + changelog + publish)
nx release

# Version only (no publish)
nx release --skip-publish

# Individual phases
nx release version
nx release changelog
nx release publish
```

### Specifying an Explicit Version

Override automatic version detection:

```bash
# Set a specific version for all projects
nx release version 2.0.0

# Bump type
nx release version minor
nx release version patch
nx release version major

# Prerelease
nx release version prerelease --preid=beta
# 1.0.0 → 1.0.1-beta.0
```

### CI/CD Publishing with GitHub Actions

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags:
      - 'v*.*.*'
      - '@mfe/*@*'

jobs:
  publish:
    name: Publish to npm
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write  # Required for npm provenance
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          registry-url: https://registry.npmjs.org/

      - run: npm ci

      - name: Publish packages
        run: npx nx release publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_ACCESS_TOKEN }}
          NPM_CONFIG_PROVENANCE: true
```

The workflow:
1. A developer runs `nx release --skip-publish` locally, which bumps versions, generates changelogs, commits, and creates git tags.
2. The developer pushes commits and tags: `git push && git push --tags`.
3. The tag push triggers the GitHub Actions workflow, which runs `nx release publish` to push packages to npm.

### Publishing to a Private Registry

For organisations using a private npm registry:

```json
{
  "name": "@mfe/shared-types",
  "version": "1.2.3",
  "publishConfig": {
    "registry": "https://npm.pkg.github.com",
    "access": "restricted"
  }
}
```

Or configure the registry in `.npmrc`:

```
@mfe:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${NPM_ACCESS_TOKEN}
```

### Programmatic API for Custom Workflows

For advanced release workflows, use the programmatic API:

```typescript
// tools/scripts/release.ts
import { releaseChangelog, releasePublish, releaseVersion } from 'nx/release';

async function main(): Promise<void> {
  const { workspaceVersion, projectsVersionData } = await releaseVersion({
    dryRun: false,
    verbose: true,
  });

  await releaseChangelog({
    version: workspaceVersion,
    versionData: projectsVersionData,
    dryRun: false,
  });

  const publishStatus = await releasePublish({
    dryRun: false,
  });

  process.exit(publishStatus);
}

main();
```

Run:

```bash
npx tsx tools/scripts/release.ts
```

## NX Monorepo Integration

File structure for publishable libraries:

```
libs/shared/
├── types/
│   ├── package.json          ← name: @mfe/shared-types, version
│   ├── project.json          ← tags, build target
│   ├── CHANGELOG.md          ← per-project changelog
│   └── src/
├── ui-tokens/
│   ├── package.json          ← name: @mfe/shared-ui-tokens
│   ├── project.json
│   ├── CHANGELOG.md
│   └── src/
└── ui-components/
    ├── package.json          ← name: @mfe/shared-ui-components
    ├── project.json
    ├── CHANGELOG.md
    └── src/
```

Configuration in `nx.json`:

```json
{
  "release": {
    "projects": ["libs/shared/*"],
    "projectsRelationship": "independent",
    "version": {
      "conventionalCommits": true
    }
  },
  "targetDefaults": {
    "nx-release-publish": {
      "dependsOn": ["build"],
      "options": {
        "packageRoot": "dist/libs/shared/{projectName}"
      }
    }
  }
}
```

Generator commands:

```bash
# Create a publishable library
nx g @nx/angular:library shared-new-lib \
  --directory=libs/shared/new-lib \
  --publishable \
  --importPath=@mfe/shared-new-lib \
  --buildable

# Dry-run release
nx release --dry-run

# Release with conventional commits
nx release

# Publish only (after versioning and changelog are done)
nx release publish
```

## Multi-Brand Considerations

The shared UI tokens library (`@mfe/shared-ui-tokens`) contains brand-specific token files for WideBot, Hulul, and AQL. When releasing this library:

- A change to `tokens.widebot.css` triggers a release of `@mfe/shared-ui-tokens`, even if Hulul and AQL tokens are unchanged. This is correct — the package is a single unit.
- Consumers (remotes) pin to a version range (`^1.0.0`) so patch updates to token values are picked up automatically.
- Breaking changes to token names (e.g. renaming `--brand-primary` to `--brand-accent`) require a major version bump. The changelog should explicitly list which brands are affected:

```
feat(shared-ui-tokens)!: rename --brand-primary to --brand-accent

BREAKING CHANGE: All three brands (WideBot, Hulul, AQL) must update
their component styles to reference --brand-accent instead of
--brand-primary. See migration guide in docs/brand-migration.md.
```

Version plans are especially useful for coordinated brand updates:

```markdown
---
'@mfe/shared-ui-tokens': major
'@mfe/shared-ui-components': major
---

AQL rebrand: new purple palette (#9900ff → #8800ee), updated border radius
from 0.875rem to 1rem. Affects all components consuming AQL tokens.
```

## Common Pitfalls

**1. Forgetting `--first-release` on the initial run**

`nx release` looks for the most recent git tag to determine which commits are new. On a repository with no release tags, it fails with "Unable to determine the previous git tag." Always pass `--first-release` on the first run:

```bash
# Wrong — fails with no previous tag
nx release

# Correct — first release
nx release --first-release --dry-run
nx release --first-release
```

Alternatively, set `release.changelog.automaticFromRef` in `nx.json` to generate changelogs from the first commit automatically.

**2. Publishing from `src/` instead of `dist/`**

The `nx-release-publish` target publishes from the project root by default. For Angular libraries that compile to `dist/`, you must configure `packageRoot`:

```json
{
  "targetDefaults": {
    "nx-release-publish": {
      "dependsOn": ["build"],
      "options": {
        "packageRoot": "dist/{projectRoot}"
      }
    }
  }
}
```

Without this, npm publishes the uncompiled TypeScript source, and consumers get import errors.

**3. Independent versioning with more than 3 tags at once**

GitHub Actions triggered by `push` events will not run if more than 3 tags are created at once. With independent versioning and 4+ changed packages, the CI workflow silently does not trigger. Use a `workflow_dispatch` trigger or push tags in batches:

```yaml
# Robust trigger for independent versioning
on:
  workflow_dispatch:
    inputs:
      dry-run:
        description: 'Run in dry-run mode'
        type: boolean
        default: false
```

**4. Not building before publishing**

`nx release publish` does not automatically build projects. If `dependsOn: ["build"]` is not set on the `nx-release-publish` target, stale build artefacts (or no artefacts at all) get published:

```json
{
  "targetDefaults": {
    "nx-release-publish": {
      "dependsOn": ["build"]
    }
  }
}
```

**5. Using `nx release` for MFE app deployments instead of library publishing**

`nx release` is designed for **library publishing** to npm registries. MFE shell and remote apps are deployed to CDN or container registries, not published to npm. Using `nx release` to version apps conflates two different workflows. Use a custom deploy executor (see topic 13) for app deployment, and `nx release` for shared library publishing.

## Advanced Patterns

### Automated Release in CI with Conventional Commits

Combine conventional commits with a CI workflow that handles both versioning and publishing:

```typescript
// tools/scripts/ci-release.ts
import { releaseChangelog, releasePublish, releaseVersion } from 'nx/release';

async function main(): Promise<void> {
  const dryRun = process.env['DRY_RUN'] === 'true';

  const { workspaceVersion, projectsVersionData } = await releaseVersion({
    dryRun,
    verbose: true,
    gitCommit: true,
    gitTag: true,
  });

  if (!workspaceVersion && Object.keys(projectsVersionData).length === 0) {
    console.log('No changes detected — skipping release.');
    process.exit(0);
  }

  await releaseChangelog({
    version: workspaceVersion,
    versionData: projectsVersionData,
    dryRun,
  });

  if (!dryRun) {
    const status = await releasePublish({ dryRun: false });
    process.exit(status);
  }
}

main();
```

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]
    paths:
      - 'libs/shared/**'

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      id-token: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          token: ${{ secrets.GITHUB_TOKEN }}

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          registry-url: https://registry.npmjs.org/

      - run: npm ci

      - name: Configure git
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"

      - name: Release
        run: npx tsx tools/scripts/ci-release.ts
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_ACCESS_TOKEN }}
          NPM_CONFIG_PROVENANCE: true
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### Custom Changelog Renderer

Customise the changelog format to include brand impact notes:

```typescript
// tools/changelog-renderer.ts
import {
  DefaultChangelogRenderer,
  type ChangelogRenderOptions,
} from 'nx/release';

export default class BrandChangelogRenderer extends DefaultChangelogRenderer {
  async render(options: ChangelogRenderOptions): Promise<string> {
    let changelog = await super.render(options);

    // Add brand impact section for shared-ui-tokens
    if (options.project === '@mfe/shared-ui-tokens') {
      changelog += '\n### Brand Impact\n';
      changelog +=
        'This release affects all brands: WideBot, Hulul, AQL.\n';
      changelog +=
        'Verify brand rendering after updating.\n';
    }

    return changelog;
  }
}
```

Configure in `nx.json`:

```json
{
  "release": {
    "changelog": {
      "renderer": "./tools/changelog-renderer.ts"
    }
  }
}
```

## Testing

Validate the release configuration without publishing:

```typescript
// tools/tests/nx-release.spec.ts
import { execSync } from 'node:child_process';
import { readFileSync } from 'node:fs';
import { join } from 'node:path';
import { describe, it, expect } from 'vitest';

describe('NX Release Configuration', () => {
  const nxJson = JSON.parse(
    readFileSync(join(process.cwd(), 'nx.json'), 'utf-8')
  );

  it('release.projects targets shared libraries', () => {
    const projects = nxJson.release?.projects;
    expect(projects).toBeDefined();
    expect(projects).toContain('libs/shared/*');
  });

  it('conventional commits is enabled', () => {
    expect(nxJson.release?.version?.conventionalCommits).toBe(true);
  });

  it('nx-release-publish depends on build', () => {
    const publishDefaults =
      nxJson.targetDefaults?.['nx-release-publish'];
    expect(publishDefaults?.dependsOn).toContain('build');
  });

  it('publishable libraries have package.json with name and version', () => {
    const projects = JSON.parse(
      execSync('nx show projects --json', { encoding: 'utf-8' })
    ) as string[];

    const sharedLibs = projects.filter((p) => p.startsWith('shared-'));

    for (const lib of sharedLibs) {
      const config = JSON.parse(
        execSync(`nx show project ${lib} --json`, { encoding: 'utf-8' })
      ) as { root: string };

      const pkgJsonPath = join(config.root, 'package.json');
      try {
        const pkgJson = JSON.parse(readFileSync(pkgJsonPath, 'utf-8'));
        if (pkgJson.name?.startsWith('@mfe/')) {
          expect(pkgJson.version).toBeDefined();
          expect(pkgJson.version).toMatch(/^\d+\.\d+\.\d+/);
        }
      } catch {
        // Non-publishable lib — no package.json required
      }
    }
  });

  it('dry-run succeeds', () => {
    const output = execSync('nx release version --dry-run 2>&1', {
      encoding: 'utf-8',
      env: { ...process.env, NX_DAEMON: 'false' },
    });
    expect(output).toBeDefined();
  });
});
```

Run:

```bash
npx vitest run tools/tests/nx-release.spec.ts
```

## Related Topics

- [15. Module boundary rules](./015-module-boundary-rules.md) — tags determine which libraries are publishable and which are internal
- [13. Custom executors and generators](./013-custom-executors-and-generators.md) — custom deploy executor for MFE app deployments (not npm publish)
- [5. nx affected](./005-nx-affected.md) — `affected` determines which packages changed, feeding into release decisions
- [9. NX Cloud](./009-nx-cloud.md) — remote cache ensures build artefacts are ready for publishing
- 17. TypeScript Project References — how published package types are resolved across the monorepo
