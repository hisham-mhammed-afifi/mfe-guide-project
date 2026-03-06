# 32. `@defer` — Lazy Rendering with `on idle`, `on viewport`, `on interaction`, `when`

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

`@defer` is a template block that lazily loads and renders its content — components, directives, and pipes — based on configurable triggers. Angular compiles the deferred content into a separate JavaScript chunk that is only downloaded and executed when the trigger fires (browser idle, viewport intersection, user interaction, or a custom boolean condition). In an MFE workspace where remotes already split at the Module Federation boundary, `@defer` provides a second level of code splitting within each remote, keeping initial bundle sizes small and improving Core Web Vitals.

## Core Concepts

### How @defer Works

When the Angular compiler encounters a `@defer` block, it generates a dynamic `import()` for every standalone component, directive, and pipe used inside the block. These dependencies are excluded from the main bundle and placed in separate chunks. At runtime, Angular shows the `@placeholder` block until the trigger fires, then downloads the chunk, resolves the dependencies, and swaps in the deferred content.

The key constraint: **deferred dependencies must be standalone**. Components declared in NgModules are always eagerly loaded, regardless of whether they appear inside `@defer`. Additionally, if a component is referenced anywhere outside a `@defer` block (in another template or via `viewChild()`), the compiler includes it in the main bundle — the deferral has no effect.

### Trigger Types

Triggers tell Angular when to start loading the deferred chunk. There are two categories:

**`on` triggers** — based on browser or DOM events:
- `on idle` — when the browser reaches idle state (`requestIdleCallback`). This is the default.
- `on viewport` — when the placeholder (or a specified element) enters the viewport (`IntersectionObserver`)
- `on interaction` — when the user clicks or presses a key on the placeholder (or a specified element)
- `on hover` — when the user hovers (`mouseover`) or focuses (`focusin`) on the placeholder (or a specified element)
- `on immediate` — immediately after the non-deferred content finishes rendering
- `on timer(duration)` — after a specified time: `on timer(500ms)` or `on timer(2s)`

**`when` trigger** — based on a boolean expression:
- `when condition` — when the expression becomes truthy. Evaluates once; does not reload if the condition later becomes falsy.

Multiple triggers can be combined with semicolons as OR conditions:

```html
@defer (on viewport; on interaction) {
  <heavy-chart />
}
```

### Sub-Blocks

`@defer` supports three optional sub-blocks for state management:

**`@placeholder`** — shown before the trigger fires. Its content loads eagerly. Accepts `minimum` to prevent flash:
```html
@placeholder (minimum 200ms) {
  <p>Chart will appear here</p>
}
```

**`@loading`** — shown while the deferred chunk is downloading. Accepts `after` (delay before showing) and `minimum` (minimum display time):
```html
@loading (after 100ms; minimum 500ms) {
  <mfe-spinner />
}
```

**`@error`** — shown if the chunk fails to load. Its content loads eagerly:
```html
@error {
  <p>Failed to load chart component.</p>
}
```

### Prefetching

Prefetching separates when to download the chunk from when to render it. This enables patterns like "download on idle, render on interaction":

```html
@defer (on interaction; prefetch on idle) {
  <comments-section />
} @placeholder {
  <p>Click to view comments</p>
}
```

The chunk downloads during browser idle time. When the user clicks, the component renders instantly because the code is already cached. If prefetching completes before the trigger fires, the `@loading` block is skipped entirely.

### Viewport Trigger Options

The `on viewport` trigger accepts `IntersectionObserver` options for fine-grained control:

```html
<div #trigger>Scroll marker</div>
@defer (on viewport({ trigger: trigger, rootMargin: '200px', threshold: 0.5 })) {
  <heavy-widget />
}
```

`rootMargin: '200px'` starts loading 200px before the element enters the visible viewport — effectively prefetching while the element is "almost visible."

## Implementation

### Basic @defer with on idle

```typescript
// apps/remote-analytics/src/app/dashboard/dashboard.component.ts
import { Component, ChangeDetectionStrategy, inject } from '@angular/core';
import { AnalyticsStore } from '@mfe/analytics/data-access';

@Component({
  selector: 'mfe-analytics-dashboard',
  changeDetection: ChangeDetectionStrategy.OnPush,
  providers: [AnalyticsStore],
  template: `
    <h1>Analytics Dashboard</h1>

    <!-- Metrics load eagerly — above the fold -->
    <mfe-metrics-summary [data]="store.data()" />

    <!-- Heavy chart component loads after browser idle -->
    @defer (on idle) {
      <mfe-analytics-chart [data]="store.data()" />
    } @placeholder (minimum 200ms) {
      <div class="chart-placeholder" style="height: 400px;">
        Chart loading...
      </div>
    } @loading (after 150ms; minimum 300ms) {
      <mfe-spinner label="Loading chart..." />
    } @error {
      <mfe-error-banner message="Could not load chart component" />
    }
  `,
})
export class DashboardComponent {
  readonly store = inject(AnalyticsStore);
}
```

### @defer with on viewport for Below-the-Fold Content

```typescript
// apps/remote-conversations/src/app/conversation-detail/conversation-detail.component.ts
import { Component, ChangeDetectionStrategy, input } from '@angular/core';

@Component({
  selector: 'mfe-conversation-detail',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <!-- Always visible: conversation header -->
    <mfe-conversation-header [conversationId]="conversationId()" />

    <!-- Messages list — loads when scrolled into view -->
    @defer (on viewport) {
      <mfe-message-list [conversationId]="conversationId()" />
    } @placeholder {
      <div class="messages-placeholder" style="height: 600px;">
        Scroll to load messages
      </div>
    }

    <!-- AI suggestions — loads when user scrolls further down -->
    @defer (on viewport; prefetch on idle) {
      <mfe-ai-suggestions [conversationId]="conversationId()" />
    } @placeholder {
      <div class="suggestions-placeholder" style="height: 200px;">
        AI suggestions
      </div>
    }
  `,
})
export class ConversationDetailComponent {
  readonly conversationId = input.required<string>();
}
```

### @defer with on interaction and Prefetch

```typescript
// libs/shared/feature-bot-settings/src/lib/bot-settings.component.ts
import { Component, ChangeDetectionStrategy, input } from '@angular/core';

@Component({
  selector: 'mfe-bot-settings',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="settings-tabs">
      <button #advancedBtn>Advanced Settings</button>
    </div>

    <!-- Prefetch on idle, render when user clicks the button -->
    @defer (on interaction(advancedBtn); prefetch on idle) {
      <mfe-advanced-settings [botId]="botId()" />
    } @placeholder {
      <p class="hint">Click "Advanced Settings" to configure advanced options.</p>
    } @loading (after 200ms) {
      <mfe-spinner label="Loading advanced settings..." />
    }
  `,
})
export class BotSettingsComponent {
  readonly botId = input.required<string>();
}
```

### @defer with when Condition

```typescript
// libs/shared/feature-onboarding/src/lib/onboarding-wizard.component.ts
import { Component, ChangeDetectionStrategy, signal } from '@angular/core';

@Component({
  selector: 'mfe-onboarding-wizard',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="wizard">
      <mfe-step-indicator [currentStep]="step()" [totalSteps]="3" />

      @if (step() === 1) {
        <mfe-step-account />
      } @else if (step() === 2) {
        <mfe-step-bot-config />
      } @else if (step() === 3) {
        <!-- Heavy review component loads only when step 3 is reached -->
        @defer (when step() === 3) {
          <mfe-step-review />
        } @loading {
          <mfe-spinner />
        }
      }

      <button (click)="next()">Next</button>
    </div>
  `,
})
export class OnboardingWizardComponent {
  readonly step = signal(1);

  next(): void {
    this.step.update((s) => Math.min(s + 1, 3));
  }
}
```

### @defer with on timer

```typescript
@Component({
  template: `
    <!-- Low-priority widget loads 3 seconds after page render -->
    @defer (on timer(3s)) {
      <mfe-recommendation-widget />
    } @placeholder {
      <div class="widget-slot" style="min-height: 150px;"></div>
    }
  `,
})
export class SidebarComponent {}
```

### Combining Multiple Triggers

```typescript
@Component({
  template: `
    <!-- Load when EITHER viewport OR interaction OR 5 second timer fires -->
    @defer (on viewport; on interaction; on timer(5s); prefetch on idle) {
      <mfe-comments-section [botId]="botId()" />
    } @placeholder (minimum 100ms) {
      <div class="comments-placeholder">
        <p>Comments will load automatically or click to load now</p>
      </div>
    }
  `,
})
export class BotDetailComponent {
  readonly botId = input.required<string>();
}
```

## NX Monorepo Integration

`@defer` works transparently with NX library imports. When a component is imported from a shared library via `@mfe/shared/ui-components`, the Angular compiler still generates a separate chunk:

```
libs/shared/ui-components/
├── src/lib/
│   ├── analytics-chart/
│   │   └── analytics-chart.component.ts    ← deferred in remote-analytics
│   ├── ai-suggestions/
│   │   └── ai-suggestions.component.ts     ← deferred in remote-conversations
│   └── advanced-settings/
│       └── advanced-settings.component.ts  ← deferred in bot-settings feature
```

The component must be exported from the library barrel:

```typescript
// libs/shared/ui-components/src/index.ts
export { AnalyticsChartComponent } from './lib/analytics-chart/analytics-chart.component';
```

**Critical rule**: the deferred component must not be imported eagerly anywhere in the same app's bundle. If another component in the same remote also imports `AnalyticsChartComponent` outside a `@defer` block, the compiler includes it in the main bundle and the deferral has no effect.

To ensure deferral works, use NX module boundary rules to enforce that heavy components are only used inside `@defer` blocks. Consider creating a separate library for deferrable components:

```bash
nx g @nx/angular:library shared-ui-deferred \
  --directory=libs/shared/ui-deferred \
  --tags="scope:shared,type:ui,defer:true" \
  --skipModule
```

## Multi-Brand Considerations

`@defer` content inherits CSS custom properties from the document root, so brand theming works without special handling:

```html
@defer (on viewport) {
  <!-- This component uses var(--color-primary) and var(--radius-sm) -->
  <!-- WideBot: #ff5200 / 0.625rem, Hulul: #3434ff / 0.75rem, AQL: #9900ff / 0.875rem -->
  <mfe-brand-metrics-card [data]="data()" />
} @placeholder {
  <div class="metrics-skeleton" style="min-height: 300px;"></div>
}
```

The `@placeholder` and `@loading` blocks should also respect brand styling. Since they load eagerly, they can read CSS custom properties directly:

```html
@placeholder {
  <div
    class="placeholder"
    [style.border-color]="'var(--color-primary)'"
    [style.border-radius]="'var(--radius-sm)'">
    Loading content...
  </div>
}
```

**RTL consideration** — deferred content that includes Arabic text or RTL layout does not need special treatment. The `dir="rtl"` attribute on the document root applies to deferred content when it renders, just as it does for eagerly loaded content. The `@placeholder` block should also support RTL to prevent layout shifts when the deferred content swaps in.

## Common Pitfalls

**1. Deferring above-the-fold content**

Components visible on initial page load should never be deferred. Deferring them causes Cumulative Layout Shift (CLS) as the placeholder is replaced, and delays Largest Contentful Paint (LCP):

```html
<!-- Wrong — hero section is above the fold -->
@defer (on idle) {
  <mfe-hero-banner />
}

<!-- Correct — hero renders eagerly -->
<mfe-hero-banner />

<!-- Correct — only defer below-the-fold content -->
@defer (on viewport) {
  <mfe-secondary-content />
}
```

**2. Using @defer on a component that is also imported eagerly**

If the same component appears inside a `@defer` block AND outside one (in the same app), the compiler bundles it eagerly:

```html
<!-- Component A template — eagerly loads HeavyComponent -->
<mfe-heavy-component />

<!-- Component B template — @defer has no effect because A already loaded it -->
@defer (on viewport) {
  <mfe-heavy-component />
}
```

Solution: ensure the heavy component is only ever used inside `@defer` blocks in a given application bundle.

**3. Placeholder with no fixed dimensions causing layout shift**

When the deferred content loads and replaces the placeholder, the height changes, causing visible layout shift:

```html
<!-- Wrong — placeholder collapses to content height -->
@defer (on viewport) {
  <mfe-chart style="height: 400px;" />
} @placeholder {
  <p>Loading...</p>  <!-- ~20px tall, then jumps to 400px -->
}

<!-- Correct — placeholder matches expected dimensions -->
@defer (on viewport) {
  <mfe-chart style="height: 400px;" />
} @placeholder {
  <div style="height: 400px; background: var(--color-surface-variant);">
    Loading chart...
  </div>
}
```

**4. Nesting @defer blocks with the same trigger**

Nested `@defer` blocks with the same trigger cause cascading network requests — the outer block loads, then immediately triggers the inner block:

```html
<!-- Wrong — both trigger on idle, causing sequential chunk downloads -->
@defer (on idle) {
  <section>
    @defer (on idle) {
      <mfe-nested-widget />
    }
  </section>
}

<!-- Correct — different triggers prevent cascading -->
@defer (on idle) {
  <section>
    @defer (on viewport) {
      <mfe-nested-widget />
    }
  </section>
}
```

**5. Heavy dependencies in @placeholder or @loading blocks**

`@placeholder`, `@loading`, and `@error` blocks load eagerly. Placing complex components in them defeats the purpose of deferral:

```html
<!-- Wrong — heavy skeleton component loads eagerly -->
@defer (on viewport) {
  <mfe-dashboard />
} @placeholder {
  <mfe-complex-skeleton-with-animations />  <!-- This loads in the main bundle -->
}

<!-- Correct — simple lightweight placeholder -->
@defer (on viewport) {
  <mfe-dashboard />
} @placeholder {
  <div class="skeleton" aria-busy="true" style="height: 400px;"></div>
}
```

## Advanced Patterns

### Prefetch on Viewport, Render on Interaction

The optimal pattern for content that users might interact with: download the chunk while the element is visible, but only render when the user explicitly interacts:

```html
@defer (on interaction; prefetch on viewport) {
  <mfe-bot-flow-editor [botId]="botId()" />
} @placeholder {
  <div class="editor-preview" style="height: 600px;">
    <p>Click to open the flow editor</p>
    <img src="assets/flow-preview-thumbnail.webp" alt="Flow preview" />
  </div>
}
```

The chunk downloads silently when the placeholder scrolls into view. When the user clicks, the editor renders instantly with no loading delay.

### Accessibility: Wrapping @defer in aria-live Region

Screen readers may not announce content changes when deferred blocks load. Wrap the block in an `aria-live` region:

```html
<div aria-live="polite" aria-atomic="true">
  @defer (on viewport) {
    <mfe-live-stats [botId]="botId()" />
  } @placeholder {
    <p>Live stats will load when visible</p>
  } @loading {
    <p>Loading live stats...</p>
  }
</div>
```

### Conditional Deferral Based on Device Capabilities

Use `when` with a signal that detects device performance:

```typescript
import { Component, ChangeDetectionStrategy, signal } from '@angular/core';

@Component({
  selector: 'mfe-adaptive-dashboard',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (isLowEndDevice()) {
      <!-- Low-end devices: defer aggressively -->
      @defer (on interaction; prefetch on idle) {
        <mfe-heavy-dashboard />
      } @placeholder {
        <mfe-lightweight-summary />
      }
    } @else {
      <!-- High-end devices: load normally -->
      <mfe-heavy-dashboard />
    }
  `,
})
export class AdaptiveDashboardComponent {
  readonly isLowEndDevice = signal(navigator.hardwareConcurrency <= 4);
}
```

## Testing

```typescript
// libs/shared/feature-bot-settings/src/lib/bot-settings.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import {
  DeferBlockBehavior,
  DeferBlockState,
} from '@angular/core/testing';
import { describe, it, expect, beforeEach } from 'vitest';
import { BotSettingsComponent } from './bot-settings.component';

describe('BotSettingsComponent @defer', () => {
  let fixture: ComponentFixture<BotSettingsComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [BotSettingsComponent],
      deferBlockBehavior: DeferBlockBehavior.Manual,
    }).compileComponents();

    fixture = TestBed.createComponent(BotSettingsComponent);
    fixture.componentRef.setInput('botId', 'bot-1');
    fixture.detectChanges();
  });

  it('shows placeholder initially', () => {
    const placeholder = fixture.nativeElement.querySelector('.hint');
    expect(placeholder).toBeTruthy();
    expect(placeholder.textContent).toContain('Advanced Settings');
  });

  it('shows loading state', async () => {
    const deferBlock = (await fixture.getDeferBlocks())[0];
    await deferBlock.render(DeferBlockState.Loading);

    const spinner = fixture.nativeElement.querySelector('mfe-spinner');
    expect(spinner).toBeTruthy();
  });

  it('renders deferred content on complete', async () => {
    const deferBlock = (await fixture.getDeferBlocks())[0];
    await deferBlock.render(DeferBlockState.Complete);

    const advancedSettings = fixture.nativeElement.querySelector(
      'mfe-advanced-settings'
    );
    expect(advancedSettings).toBeTruthy();
  });

  it('shows error state on failure', async () => {
    const deferBlock = (await fixture.getDeferBlocks())[0];
    await deferBlock.render(DeferBlockState.Error);

    const error = fixture.nativeElement.querySelector('mfe-error-banner');
    // Only if @error block is defined
  });
});
```

Key testing concepts:
- `DeferBlockBehavior.Manual` prevents triggers from firing automatically
- `getDeferBlocks()` returns an array of defer block fixtures
- `render(DeferBlockState.Complete)` simulates successful loading
- `render(DeferBlockState.Loading)` shows the loading sub-block
- `render(DeferBlockState.Error)` shows the error sub-block

Run:

```bash
nx test shared-feature-bot-settings
```

## Related Topics

- [33. @defer sub-blocks: @placeholder, @loading, @error](./033-defer-sub-blocks.md) — detailed coverage of state management sub-blocks
- [31. @if, @for, @switch, @empty](./031-built-in-control-flow.md) — built-in control flow used alongside @defer
- [24. Standalone components](./024-standalone-components.md) — standalone requirement for deferred dependencies
- [28. viewChild(), viewChildren()](./028-signal-queries.md) — signal queries that can interact with deferred content
- [30. resource(), rxResource(), httpResource()](./030-resource-rxresource-httpresource.md) — async data loading inside deferred components
