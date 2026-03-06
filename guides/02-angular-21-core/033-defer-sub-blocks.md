# 33. `@defer` Sub-Blocks: `@placeholder`, `@loading`, `@error`

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

Every `@defer` block can declare three companion sub-blocks — `@placeholder`, `@loading`, and `@error` — that represent the visual states before, during, and after a failed lazy load. While `@defer` itself controls *when* content loads, the sub-blocks control *what the user sees* at each phase. In an MFE platform where remotes load heavy widgets over unpredictable networks, getting these sub-blocks right eliminates blank screens, layout shifts, and silent failures.

## Core Concepts

When Angular encounters a `@defer` block, it generates a separate JavaScript chunk for all standalone dependencies inside the main `@defer` body. The three sub-blocks — `@placeholder`, `@loading`, and `@error` — are **not** deferred. Their dependencies are eagerly bundled with the host component's chunk, because they must be available instantly without an extra network round-trip.

### `@placeholder`

The `@placeholder` block declares what the user sees before the `@defer` trigger fires. It is the resting state — a skeleton screen, a shimmer animation, or a lightweight preview. Angular renders this content immediately along with the rest of the template. When the trigger fires and loading completes, Angular swaps the placeholder out for the real content.

The `@placeholder` block also serves a structural role: triggers such as `on viewport`, `on interaction`, and `on hover` use the placeholder element as their default target. If you omit `@placeholder` with one of these triggers, you must provide an explicit template reference variable, otherwise Angular has no element to observe.

`@placeholder` accepts one optional timing parameter:

- **`minimum`** — the minimum time the placeholder stays visible after it first renders, specified in `ms` or `s`. If the deferred chunk loads faster than this duration, Angular waits until the minimum elapses before swapping content. This prevents the jarring flicker that occurs when a placeholder appears for a single frame before being replaced.

The Angular team recommends always including a `@placeholder` block. Omitting it means the user sees nothing in that slot until the deferred content loads — which may be perfectly fine for off-screen content triggered by `on viewport`, but is poor UX for anything visible in the initial viewport.

### `@loading`

The `@loading` block replaces the `@placeholder` once loading begins and stays visible until the deferred chunk finishes downloading and the deferred components are instantiated. It is the active-progress state — typically a spinner, progress bar, or animated skeleton.

`@loading` accepts two optional timing parameters:

- **`after`** — how long to wait after loading begins before showing the loading template. If the chunk loads within this window, the loading block is never shown at all. This prevents a spinner from flashing for fast loads.
- **`minimum`** — once the loading block becomes visible, the minimum time it stays visible. This prevents the spinner from appearing for a single frame and then vanishing.

Both timers start when loading is triggered. They work together: `after` gates the appearance, `minimum` gates the disappearance once it does appear.

A critical interaction: if `prefetch` has already downloaded the bundle by the time the trigger fires, the `@loading` block is never displayed because there is nothing to wait for — Angular can instantiate the component immediately.

### `@error`

The `@error` block renders when the deferred chunk fails to download — typically due to network failure, a 404 from a stale deployment, or a CDN outage. It is the failure state. Without an `@error` block, a failed load causes Angular to emit error `NG0750` to the console and leave the `@placeholder` (or nothing) in place, giving the user zero feedback.

`@error` accepts no timing parameters. It has no built-in retry mechanism — if you need retry behaviour, you must implement it yourself (see Advanced Patterns).

### Lifecycle Flow

The sub-blocks follow a strict state machine:

```
@placeholder  ─── trigger fires ───▶  @loading  ─── success ───▶  @defer (main content)
                                          │
                                          └── failure ───▶  @error
```

If no `@loading` block is declared, the transition is directly from `@placeholder` to either the deferred content or `@error`. If no `@placeholder` is declared, the slot is empty until loading or content appears.

### Eager Loading of Sub-Block Dependencies

This is the single most important architectural detail: **only the `@defer` body is lazy-loaded**. Everything inside `@placeholder`, `@loading`, and `@error` ships in the main bundle. If you place a heavy component inside `@placeholder`, you defeat the purpose of deferring — the large dependency is eagerly loaded regardless. Sub-blocks should use lightweight, self-contained templates: plain HTML, CSS animations, or tiny skeleton components with no external dependencies.

## Implementation

### Skeleton Placeholder with Timing Guards

A dashboard widget that shows a skeleton until the chart component loads, with timing guards to prevent flicker.

```typescript
// libs/shared/ui-skeletons/src/lib/chart-skeleton.component.ts
import { Component, ChangeDetectionStrategy } from '@angular/core';

@Component({
  selector: 'mfe-chart-skeleton',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="skeleton-chart">
      <div class="skeleton-bar" style="height: 60%"></div>
      <div class="skeleton-bar" style="height: 80%"></div>
      <div class="skeleton-bar" style="height: 45%"></div>
      <div class="skeleton-bar" style="height: 90%"></div>
      <div class="skeleton-bar" style="height: 70%"></div>
    </div>
  `,
  styles: [`
    .skeleton-chart {
      display: flex;
      align-items: flex-end;
      gap: 0.5rem;
      height: 200px;
      padding: 1rem;
    }
    .skeleton-bar {
      flex: 1;
      background: var(--color-surface-elevated);
      border-radius: var(--radius-sm);
      animation: pulse 1.5s ease-in-out infinite;
    }
    @keyframes pulse {
      0%, 100% { opacity: 0.4; }
      50% { opacity: 1; }
    }
  `],
})
export class ChartSkeletonComponent {}
```

```html
<!-- apps/dashboard-remote/src/app/widgets/analytics-widget.component.html -->
@defer (on viewport) {
  <mfe-analytics-chart [botId]="botId()" />
} @placeholder (minimum 300ms) {
  <mfe-chart-skeleton />
} @loading (after 200ms; minimum 500ms) {
  <div class="loading-overlay">
    <mfe-spinner size="md" />
    <span>Loading analytics...</span>
  </div>
} @error {
  <mfe-inline-error
    message="Failed to load analytics chart."
    (retry)="reloadWidget()" />
}
```

```typescript
// apps/dashboard-remote/src/app/widgets/analytics-widget.component.ts
import { Component, ChangeDetectionStrategy, signal } from '@angular/core';
import { ChartSkeletonComponent } from '@mfe/shared/ui-skeletons';
import { SpinnerComponent } from '@mfe/shared/ui-feedback';
import { InlineErrorComponent } from '@mfe/shared/ui-feedback';

@Component({
  selector: 'mfe-analytics-widget',
  standalone: true,
  imports: [ChartSkeletonComponent, SpinnerComponent, InlineErrorComponent],
  templateUrl: './analytics-widget.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class AnalyticsWidgetComponent {
  readonly botId = signal('');

  reloadWidget(): void {
    // Force re-render by toggling a signal or navigating
    window.location.reload();
  }
}
```

The `minimum 300ms` on `@placeholder` prevents the skeleton from flashing for a single frame on fast connections. The `after 200ms` on `@loading` means the spinner never shows if the chunk loads within 200 ms. The `minimum 500ms` on `@loading` means once the spinner appears, it stays for at least half a second so it does not flicker away.

### Interaction-Triggered Defer with Prefetch

A settings panel that prefetches on hover but only renders on click, showing a shimmer placeholder until then.

```html
<!-- apps/bot-settings-remote/src/app/advanced-settings.component.html -->
<section>
  <h3>Advanced Configuration</h3>

  @defer (on interaction; prefetch on hover) {
    <mfe-advanced-config-panel [botId]="botId()" />
  } @placeholder {
    <button class="btn-secondary">
      Open Advanced Settings
    </button>
  } @loading (after 100ms; minimum 400ms) {
    <button class="btn-secondary" disabled>
      <mfe-spinner size="sm" inline />
      Loading...
    </button>
  } @error {
    <div class="alert alert-danger">
      <p>Could not load advanced settings.</p>
      <button class="btn-link" (click)="retryLoad()">Try again</button>
    </div>
  }
}
</section>
```

Here the `@placeholder` is the interactive element itself — the button. When the user hovers, Angular silently downloads the chunk (`prefetch on hover`). When they click, Angular triggers loading. Because the chunk was likely already prefetched, the `@loading` block may never appear — the `after 100ms` guard ensures it only shows if the prefetch did not complete in time.

### Conditional Defer with Error Recovery

A conversation history panel that defers based on a `when` condition and provides structured error handling.

```html
<!-- apps/inbox-remote/src/app/conversation-detail.component.html -->
@defer (when showHistory()) {
  <mfe-conversation-history
    [conversationId]="activeConversation().id"
    [botId]="botId()" />
} @placeholder (minimum 200ms) {
  <div class="history-placeholder">
    <p>Select a conversation to view history</p>
  </div>
} @loading (after 300ms; minimum 600ms) {
  <div class="history-loading">
    <mfe-skeleton-list [rows]="5" />
  </div>
} @error {
  <mfe-error-panel>
    <p>History could not be loaded. This may be a network issue.</p>
    <button class="btn-primary" (click)="showHistory.set(false)">
      Dismiss
    </button>
  </mfe-error-panel>
}
```

The `when showHistory()` trigger evaluates a signal. Setting `showHistory` back to `false` in the error handler does not unload anything (the error state persists), but it resets the intent so a subsequent `showHistory.set(true)` can re-trigger the block from scratch on a fresh navigation.

## NX Monorepo Integration

Sub-block components (skeletons, spinners, error panels) belong in shared UI libraries so every remote reuses the same loading patterns:

```
libs/
  shared/
    ui-skeletons/        ← skeleton placeholder components
      src/lib/
        chart-skeleton.component.ts
        list-skeleton.component.ts
        table-skeleton.component.ts
    ui-feedback/          ← spinners, error panels, inline errors
      src/lib/
        spinner.component.ts
        inline-error.component.ts
        error-panel.component.ts
```

Generate these libraries:

```bash
nx g @nx/angular:library shared-ui-skeletons \
  --directory=libs/shared/ui-skeletons \
  --prefix=mfe \
  --standalone \
  --changeDetection=OnPush \
  --skipModule

nx g @nx/angular:library shared-ui-feedback \
  --directory=libs/shared/ui-feedback \
  --prefix=mfe \
  --standalone \
  --changeDetection=OnPush \
  --skipModule
```

Because sub-block dependencies are eagerly loaded, these libraries end up in the main chunk of every remote that uses them. Keep them extremely lightweight — no HTTP calls, no state management, no heavy third-party dependencies. If a skeleton component imports a charting library to render a fake chart preview, that charting library is eagerly loaded and the deferral is pointless.

In `project.json`, enforce this with module boundary rules:

```json
{
  "sourceTag": "scope:shared-ui-skeletons",
  "onlyDependOnLibsWithTags": ["scope:shared-ui-primitives"]
}
```

## Multi-Brand Considerations

Skeleton and loading components must adapt to the active brand's design tokens:

```css
/* libs/shared/ui-skeletons/src/lib/skeleton-base.css */
.skeleton-pulse {
  background: var(--color-surface-elevated);
  border-radius: var(--radius-sm);
  animation: skeleton-pulse 1.5s ease-in-out infinite;
}

@keyframes skeleton-pulse {
  0%, 100% { opacity: 0.3; }
  50% { opacity: 0.7; }
}
```

The CSS custom properties resolve differently per brand:

| Token | WideBot (`#ff5200`) | Hulul (`#3434ff`) | AQL (`#9900ff`) |
|-------|---------------------|-------------------|-----------------|
| `--color-surface-elevated` | `#fff5f0` | `#f0f0ff` | `#f5f0ff` |
| `--radius-sm` | `0.625rem` | `0.75rem` | `0.875rem` |
| `--color-primary` (spinner) | `#ff5200` | `#3434ff` | `#9900ff` |

The spinner component uses the primary brand colour:

```css
.spinner-ring {
  border-color: var(--color-primary) transparent transparent transparent;
}
```

For RTL Arabic layouts, skeleton bars in placeholder components must use `direction: inherit` and logical properties (`margin-inline-start` instead of `margin-left`) so the shimmer direction follows the document flow.

Error messages in `@error` blocks should use Transloco keys rather than hardcoded English strings:

```html
@error {
  <mfe-error-panel>
    <p>{{ t('errors.chunkLoadFailed') }}</p>
  </mfe-error-panel>
}
```

## Common Pitfalls

### 1. Heavy Components Inside `@placeholder`

**Wrong:**

```html
@defer (on viewport) {
  <mfe-analytics-chart />
} @placeholder {
  <mfe-mini-chart [data]="previewData()" />  <!-- imports chart library -->
}
```

The `<mfe-mini-chart>` imports a charting library (e.g., ngx-charts), which is eagerly bundled. The entire purpose of deferring the analytics chart — to exclude the charting library from the main bundle — is defeated.

**Fix:** Use a pure CSS skeleton that approximates the chart shape without any heavy dependencies.

### 2. Missing `@placeholder` with Viewport/Interaction Triggers

**Wrong:**

```html
@defer (on viewport) {
  <mfe-comments />
}
```

Without a `@placeholder`, there is no element for the `IntersectionObserver` to watch. Angular falls back to an empty comment node with zero height, which may already be "in viewport" — causing the content to load immediately, defeating the lazy-load purpose. Or it may never intersect if the parent has `overflow: hidden`.

**Fix:** Always provide a `@placeholder` with viewport and interaction triggers. Even a minimal `<div style="min-height: 100px"></div>` gives the observer a target.

### 3. Omitting `after` on `@loading` for Prefetched Content

**Wrong:**

```html
@defer (on interaction; prefetch on idle) {
  <mfe-heavy-panel />
} @loading {
  <mfe-spinner />
}
```

Because the bundle is prefetched on idle, it is typically already downloaded by the time the user clicks. The spinner flashes for a single frame and disappears — a distracting flicker.

**Fix:** Add `after 150ms` to `@loading` so the spinner only appears if loading actually takes noticeable time:

```html
@loading (after 150ms; minimum 300ms) {
  <mfe-spinner />
}
```

### 4. No `@error` Block in MFE Deployments

In an MFE platform with independent deployment, a remote may deploy a new version while the shell still references old chunk hashes. A user who opened the app before the deploy and clicks a deferred trigger will get a 404 on the chunk URL. Without `@error`, they see an empty slot and a console error. With `@error`, you can show a "please refresh" message.

**Fix:** Always include `@error` in production MFE applications. Consider adding a version-check mechanism that prompts the user to reload.

### 5. Using `on immediate` and Expecting `@placeholder` to Show

```html
@defer (on immediate) {
  <mfe-widget />
} @placeholder (minimum 2s) {
  <mfe-skeleton />
}
```

With `on immediate`, loading starts as soon as the non-deferred template renders. The placeholder's `minimum` timer still runs, but the trigger has already fired — so Angular may show the placeholder briefly then jump to `@loading` (if declared) or straight to the content. The `minimum 2s` keeps the placeholder visible for 2 seconds regardless, which delays the real content needlessly.

**Fix:** Do not use `minimum` on `@placeholder` with `on immediate`. The whole point of `on immediate` is to load as fast as possible.

## Advanced Patterns

### Retry-on-Error with Signal Toggle

Angular provides no built-in retry for `@error`. You can implement retry by destroying and recreating the `@defer` block via an `@if` wrapper:

```typescript
// apps/inbox-remote/src/app/conversation-history-host.component.ts
import { Component, ChangeDetectionStrategy, signal } from '@angular/core';

@Component({
  selector: 'mfe-conversation-history-host',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (deferKey()) {
      @defer (on idle) {
        <mfe-conversation-history />
      } @placeholder (minimum 200ms) {
        <mfe-list-skeleton [rows]="8" />
      } @loading (after 200ms; minimum 400ms) {
        <mfe-spinner size="lg" />
      } @error {
        <div class="error-retry">
          <p>Failed to load conversation history.</p>
          <button class="btn-primary" (click)="retry()">Retry</button>
        </div>
      }
    }
  `,
})
export class ConversationHistoryHostComponent {
  readonly deferKey = signal(1);

  retry(): void {
    // Incrementing the signal triggers @if to destroy and recreate,
    // which re-initialises the @defer block from scratch.
    this.deferKey.update(k => k + 1);
  }
}
```

Toggling `deferKey` destroys the entire `@if` subtree, which destroys the `@defer` block. When the new value is truthy, Angular recreates the `@defer` from the `@placeholder` state, re-triggering the load.

### Stale-Deployment Chunk Recovery

In MFE platforms with independent deploys, stale chunk URLs are common. Combine `@error` with a global chunk-error handler:

```typescript
// libs/shared/util-chunk-recovery/src/lib/chunk-error.handler.ts
import { Injectable, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class ChunkErrorHandler {
  readonly staleDeployDetected = signal(false);

  handleChunkError(error: unknown): void {
    if (error instanceof Error && error.message.includes('Loading chunk')) {
      this.staleDeployDetected.set(true);
    }
  }
}
```

```html
<!-- Used inside @error blocks across the app -->
@error {
  @if (chunkErrorHandler.staleDeployDetected()) {
    <mfe-stale-deploy-banner />
  } @else {
    <mfe-inline-error message="Component failed to load." />
  }
}
```

The `<mfe-stale-deploy-banner>` component shows a "A new version is available — please refresh" message and can programmatically call `document.location.reload()`.

### Matching Placeholder and Content Dimensions

To eliminate Cumulative Layout Shift (CLS), give placeholder components the same dimensions as the real content using CSS `aspect-ratio` or explicit `min-height`:

```css
/* Placeholder matches the chart's 16:9 container */
:host {
  display: block;
  aspect-ratio: 16 / 9;
  container-type: inline-size;
}
```

Apply the same `:host` style to both the skeleton and the real chart component. This ensures zero layout shift when Angular swaps content.

## Testing

### Testing Sub-Block Transitions with `DeferBlockBehavior.Manual`

```typescript
// apps/dashboard-remote/src/app/widgets/analytics-widget.component.spec.ts
import { ComponentFixture, TestBed, DeferBlockBehavior, DeferBlockState } from '@angular/core/testing';
import { AnalyticsWidgetComponent } from './analytics-widget.component';
import { provideZonelessChangeDetection } from '@angular/core';

describe('AnalyticsWidgetComponent defer sub-blocks', () => {
  let fixture: ComponentFixture<AnalyticsWidgetComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [AnalyticsWidgetComponent],
      providers: [provideZonelessChangeDetection()],
      deferBlockBehavior: DeferBlockBehavior.Manual,
    }).compileComponents();

    fixture = TestBed.createComponent(AnalyticsWidgetComponent);
    fixture.detectChanges();
  });

  it('should show placeholder initially', () => {
    const placeholder = fixture.nativeElement.querySelector('.skeleton-chart');
    expect(placeholder).toBeTruthy();
  });

  it('should show loading state', async () => {
    const deferBlock = (await fixture.getDeferBlocks())[0];
    await deferBlock.render(DeferBlockState.Loading);

    const spinner = fixture.nativeElement.querySelector('mfe-spinner');
    expect(spinner).toBeTruthy();
  });

  it('should show error state with retry button', async () => {
    const deferBlock = (await fixture.getDeferBlocks())[0];
    await deferBlock.render(DeferBlockState.Error);

    const errorMessage = fixture.nativeElement.querySelector('mfe-inline-error');
    expect(errorMessage).toBeTruthy();

    const retryButton = fixture.nativeElement.querySelector('button');
    expect(retryButton).toBeTruthy();
  });

  it('should show deferred content on complete', async () => {
    const deferBlock = (await fixture.getDeferBlocks())[0];
    await deferBlock.render(DeferBlockState.Complete);

    const chart = fixture.nativeElement.querySelector('mfe-analytics-chart');
    expect(chart).toBeTruthy();
  });
});
```

`DeferBlockBehavior.Manual` prevents automatic trigger evaluation, letting you explicitly transition each block through `Placeholder → Loading → Complete` or `Placeholder → Loading → Error` to verify every visual state.

## Related Topics

- [32. @defer — lazy rendering](guides/02-angular-21-core/032-defer-lazy-rendering.md) — covers triggers, prefetching, and the core `@defer` mechanism that these sub-blocks complement
- [16. Performance](guides/16-performance/) — CLS impact of placeholder sizing and chunk-splitting strategies across remotes
- [24. Standalone components](guides/02-angular-21-core/024-standalone-components.md) — sub-block dependencies must be standalone to remain eagerly loaded without NgModule overhead
