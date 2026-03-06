# 48. Built-in HMR — Component Reload Without Full Page Refresh (Angular 19+)

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, Webpack / Rspack, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

Angular's built-in Hot Module Replacement (HMR) updates component templates, component styles, and global styles in the running application without a full page refresh. Introduced for styles in Angular 19 and extended to templates in Angular 20 (stable), it is enabled by default in Angular 21 — no configuration needed. In an MFE platform where navigating to a deeply nested bot-configuration screen takes multiple clicks, HMR preserves form state, scroll position, and component data while reflecting template or style edits instantly, cutting the edit-refresh cycle from seconds to milliseconds.

## Core Concepts

### What HMR Replaces

Without HMR, every file change triggers a full page reload: the browser discards all JavaScript state, re-fetches the application bundle, re-bootstraps Angular, and re-navigates to the previous route (if configured). Form values, scroll positions, expanded accordion panels, and transient component state are lost. HMR avoids this by sending only the changed module to the browser and patching the running application in place.

### What Angular's Built-in HMR Covers

Angular's HMR operates on three categories:

| Category | Scope | State Preserved? |
|----------|-------|-----------------|
| **Global stylesheets** | Files listed in `styles` build option | Yes — style injection only |
| **Component stylesheets** | Inline `styles` or external `styleUrl`/`styleUrls` | Yes — component re-renders with new styles |
| **Component templates** | Inline `template` or external `templateUrl` | Yes — component re-renders with new template, state signals preserved |

TypeScript logic changes (class methods, service code, routing config) are **not** covered by HMR. These changes still trigger a full page reload.

### How It Works Internally

1. The dev server's file watcher detects a change to a template or stylesheet.
2. The build system compiles only the changed file — not the entire application.
3. The compiled result is sent to the browser over a WebSocket.
4. Angular's HMR runtime locates the affected component(s), replaces their template or styles metadata, and triggers a re-render.
5. Signal state, injected services, and DOM focus are preserved because the component instance is not destroyed — only its view is re-created.

### Default Behaviour

HMR is enabled by default when running `ng serve` or `nx serve`. The `hmr` option defaults to the value of `liveReload` (which is `true`). To disable:

```bash
ng serve --no-hmr
# or in NX
nx serve shell --no-hmr
```

### HMR and `@defer` Blocks

When HMR is active, all `@defer` block dependencies are loaded eagerly (Angular error NG0751). The trigger conditions (`on viewport`, `on idle`, `on interaction`, `when`) are still respected for rendering — the deferred component only appears when the trigger fires — but the JavaScript chunks are pre-fetched immediately. This is necessary for HMR to replace components at runtime without needing to fetch new chunks. To test actual lazy-loading behaviour, disable HMR with `--no-hmr`.

### HMR and Zoneless

HMR works seamlessly with `provideZonelessChangeDetection()`. After the template or style is patched, Angular's signal-based scheduler detects the view needs updating and re-renders the affected components. No Zone.js dependency exists in the HMR pipeline.

## Implementation

### Standard Dev Server with HMR (Default)

No configuration needed — HMR is on by default:

```bash
# Shell app
nx serve shell

# Specific remote in standalone mode
nx serve chat-remote
```

### Disabling HMR in `project.json`

For apps where you want HMR permanently disabled (e.g., to test `@defer` lazy loading during development):

```json
// apps/shell/project.json
{
  "targets": {
    "serve": {
      "options": {
        "hmr": false
      }
    }
  }
}
```

### Module Federation Dev Server with HMR

In an NX MFE workspace, the shell serves remotes via `module-federation-dev-server`. Only remotes listed in `--devRemotes` get HMR; others are served as static builds:

```bash
# Shell + chat remote with HMR, other remotes served statically
nx serve shell --devRemotes=chat-remote
```

```json
// apps/shell/project.json
{
  "targets": {
    "serve": {
      "executor": "@nx/angular:module-federation-dev-server",
      "options": {
        "devRemotes": ["chat-remote"],
        "hmr": true
      }
    }
  }
}
```

Only the `chat-remote` gets webpack-dev-server with HMR and file watching. Other remotes are served from their last build output via a lightweight HTTP server, keeping startup fast.

### Verifying HMR is Active

When HMR is working, the browser console shows messages like:

```
[HMR] Updated template for component ChatComponent
[HMR] Updated styles for component ChatComponent
```

If you see `[webpack-dev-server] Live Reloading enabled` followed by full page reloads on template changes, HMR is not active — check the `hmr` setting and ensure you are using the Angular 21 build system (not the legacy Webpack builder).

## NX Monorepo Integration

### Dev Server Executors

| Executor | HMR Support | Use Case |
|----------|-------------|----------|
| `@nx/angular:dev-server` | Built-in (Angular default) | Standard app serving |
| `@nx/angular:module-federation-dev-server` | Via `devRemotes` flag | MFE shell + remotes |
| `@nx/rspack-angular:dev-server` | Built-in | Rspack-based apps |

### Recommended Dev Workflow

```bash
# Day-to-day: work on one remote with HMR
nx serve shell --devRemotes=chat-remote

# Full integration test: all remotes, no HMR (static serves)
nx serve shell

# Test @defer lazy loading: disable HMR explicitly
nx serve shell --no-hmr --devRemotes=chat-remote
```

### CI vs Dev Configuration

HMR is a dev-only feature. Production builds and CI test runs are unaffected. No HMR code ships in production bundles.

```json
// apps/shell/project.json
{
  "targets": {
    "serve": {
      "configurations": {
        "development": {
          "hmr": true
        },
        "ci": {
          "hmr": false
        }
      }
    }
  }
}
```

## Multi-Brand Considerations

HMR is brand-agnostic — it patches templates and styles regardless of the active brand. However, brand-specific styles benefit from HMR when editing CSS custom properties or brand-conditional styles:

```css
/* libs/shared/ui-button/src/lib/button.component.css */
.btn {
  background: var(--brand-primary);
  border-radius: var(--radius);
  font-size: var(--base-type-scale);
}
```

Editing this file triggers HMR — the button instantly reflects the change across all three brands without losing the current brand selection or form state.

| Brand | Dev Workflow Impact |
|-------|-------------------|
| WideBot (`#ff5200`) | Style edits to orange theme apply instantly via HMR |
| Hulul (`#3434ff`) | Template edits for Arabic RTL layout update without losing scroll position |
| AQL (`#9900ff`) | Smaller type scale (14px) adjustments visible immediately |

When developing brand-specific templates (e.g., conditional `@if` blocks based on brand signal), editing the template preserves the active brand signal value — you see the change in the context of whichever brand is currently active.

## Common Pitfalls

### 1. Expecting TypeScript Logic Changes to Hot-Reload

**Wrong assumption:**

```typescript
// Editing this method and expecting HMR to patch it
updateBotName(name: string): void {
  this.botName.set(name.trim().toUpperCase()); // Changed logic
}
```

TypeScript class changes trigger a full page reload, not HMR. Only template and style changes are hot-replaced.

**Fix:** Accept that logic changes cause full reloads. Structure development to iterate on templates and styles first (where HMR shines), then adjust logic. For rapid logic iteration, use Vitest watch mode alongside the dev server.

### 2. Testing `@defer` Lazy Loading with HMR Enabled

**Wrong:**

```bash
nx serve shell
# Navigate to page with @defer blocks
# Open Network tab — all defer chunks are already loaded!
# "Why isn't @defer working?!"
```

HMR pre-fetches all `@defer` dependencies (NG0751). The defer blocks still render at the right time, but their chunks are not lazy-loaded.

**Fix:** Disable HMR when testing lazy-loading behaviour:

```bash
nx serve shell --no-hmr
```

### 3. Memory Leaks from Stale Subscriptions During HMR Cycles

**Wrong:**

```typescript
constructor() {
  // Raw setInterval — not cleaned up on HMR component replacement
  setInterval(() => this.pollData(), 5000);
}
```

When HMR replaces a component, the old instance may not be fully destroyed if subscriptions or timers are not properly cleaned up. Over many HMR cycles, leaked intervals accumulate.

**Fix:** Always use `DestroyRef` for cleanup — it fires during both normal destruction and HMR replacement:

```typescript
import { inject, DestroyRef } from '@angular/core';

constructor() {
  const destroyRef = inject(DestroyRef);
  const id = setInterval(() => this.pollData(), 5000);
  destroyRef.onDestroy(() => clearInterval(id));
}
```

### 4. Flash of Unstyled Content (FOUC) on Dev Server Startup

**Symptom:** When the dev server first starts, components briefly appear without styles before HMR applies them.

This is expected — the server defers stylesheet processing during initialisation. The FOUC only occurs on initial startup, not during subsequent HMR updates.

**Fix:** No action needed — this is dev-only behaviour. If it is distracting, add a brief CSS loading animation in `index.html` that the Angular bootstrap removes.

## Advanced Patterns

### Selective HMR with Module Federation Remotes

In a large MFE platform with 5+ remotes, serving all remotes with HMR is slow. Use `devRemotes` strategically:

```bash
# Only the remote you're actively editing gets HMR
nx serve shell --devRemotes=analytics-remote

# Switch to another remote later
nx serve shell --devRemotes=chat-remote
```

For parallel development across two remotes, list both:

```bash
nx serve shell --devRemotes=chat-remote,settings-remote
```

Each `devRemote` spawns its own webpack-dev-server process. More than 3 concurrent dev remotes can strain memory — prefer serving non-active remotes statically.

### Custom HMR-Aware Initialisation

Some components need to re-initialise after HMR replaces their template (e.g., re-attaching a `ResizeObserver` to new DOM nodes). Use `afterNextRender` which fires after each HMR template replacement:

```typescript
// libs/shared/ui-responsive/src/lib/responsive.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  ElementRef,
  inject,
  afterNextRender,
  DestroyRef,
  signal,
} from '@angular/core';
import { untracked } from '@angular/core';

@Component({
  selector: 'mfe-responsive',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="container" [class]="sizeClass()">
      <ng-content />
    </div>
  `,
})
export class ResponsiveComponent {
  private readonly el = inject(ElementRef);
  private readonly destroyRef = inject(DestroyRef);
  private readonly width = signal(0);

  readonly sizeClass = () => (this.width() < 600 ? 'compact' : 'wide');

  constructor() {
    afterNextRender(() => {
      const observer = new ResizeObserver(entries => {
        const w = entries[0]?.contentRect.width ?? 0;
        untracked(() => this.width.set(w));
      });

      observer.observe(this.el.nativeElement);
      this.destroyRef.onDestroy(() => observer.disconnect());
    });
  }
}
```

When HMR replaces the template, `afterNextRender` fires again for the new DOM, re-attaching the observer to the updated elements. `DestroyRef.onDestroy` cleans up the previous observer.

### Environment-Specific HMR Toggle

Create a dev-only provider that logs HMR activity for debugging:

```typescript
// apps/shell/src/app/dev-hmr-logger.ts
import { APP_INITIALIZER, isDevMode } from '@angular/core';

function logHmrStatus(): () => void {
  return () => {
    if (isDevMode() && (module as unknown as { hot?: unknown }).hot) {
      console.log('[Dev] HMR is active — template and style changes will hot-reload');
    }
  };
}

export const DEV_HMR_LOGGER = isDevMode()
  ? [{ provide: APP_INITIALIZER, useFactory: logHmrStatus, multi: true }]
  : [];
```

Add to the shell's providers only in development:

```typescript
// apps/shell/src/app/app.config.ts
import { DEV_HMR_LOGGER } from './dev-hmr-logger';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    ...DEV_HMR_LOGGER,
    // ...other providers
  ],
};
```

## Testing

### Verifying HMR Does Not Affect Test Runs

HMR is a dev-server feature — it has no impact on test execution. Vitest tests run against compiled components without any HMR middleware:

```typescript
// libs/shared/ui-button/src/lib/button.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection } from '@angular/core';
import { ButtonComponent } from './button.component';

describe('ButtonComponent', () => {
  let fixture: ComponentFixture<ButtonComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [ButtonComponent],
      providers: [provideZonelessChangeDetection()],
    }).compileComponents();

    fixture = TestBed.createComponent(ButtonComponent);
    fixture.componentRef.setInput('label', 'Save');
    await fixture.whenStable();
  });

  it('should render the label', () => {
    expect(fixture.nativeElement.textContent.trim()).toBe('Save');
  });

  it('should not leak subscriptions across renders', async () => {
    // Simulate what HMR does — destroy and recreate
    fixture.destroy();

    const newFixture = TestBed.createComponent(ButtonComponent);
    newFixture.componentRef.setInput('label', 'Cancel');
    await newFixture.whenStable();

    expect(newFixture.nativeElement.textContent.trim()).toBe('Cancel');
    newFixture.destroy();
  });
});
```

### Testing `@defer` Behaviour Without HMR Interference

When testing `@defer` lazy loading in E2E tests, ensure HMR is disabled:

```typescript
// e2e/defer-lazy-load.spec.ts (Playwright)
import { test, expect } from '@playwright/test';

test('should lazy-load deferred component on scroll', async ({ page }) => {
  // Dev server must be started with --no-hmr for this test
  await page.goto('/bot/abc/analytics');

  // The deferred chart component should NOT be in the network log yet
  const chartRequests = page.waitForRequest(req =>
    req.url().includes('chunk-analytics-chart'),
  );

  // Scroll to trigger viewport loading
  await page.locator('.analytics-section').scrollIntoViewIfNeeded();

  // Now the chunk should load
  const request = await chartRequests;
  expect(request).toBeTruthy();
});
```

## Related Topics

- [32. @defer — lazy rendering](guides/02-angular-21-core/032-defer-lazy-rendering.md) — HMR causes all `@defer` dependencies to load eagerly (NG0751); disable HMR to test lazy loading
- [33. @defer sub-blocks](guides/02-angular-21-core/033-defer-sub-blocks.md) — `@placeholder`, `@loading`, `@error` still render correctly under HMR, but their chunk loading is pre-fetched
- [45. afterRender(), afterNextRender()](guides/02-angular-21-core/045-afterrender-afternextrender.md) — `afterNextRender` fires after HMR template replacement, useful for re-attaching DOM observers
- [35. inject(), DestroyRef, takeUntilDestroyed()](guides/02-angular-21-core/035-inject-destroyref-takeuntildestroyed.md) — `DestroyRef.onDestroy` is critical for cleaning up resources during HMR cycles to prevent memory leaks
