# 45. `afterRender()`, `afterNextRender()` — Post-Render DOM Hooks

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

`afterNextRender()` registers a callback that runs once after the next render cycle completes. `afterEveryRender()` registers a callback that runs after every render cycle. `afterRenderEffect()` combines signal reactivity with post-render timing — it re-runs only when its signal dependencies change, after rendering finishes. These three functions replace the legacy pattern of using `ngAfterViewInit` + `setTimeout` for DOM access, and they are SSR-safe because they never execute on the server. In an MFE platform where shell and remote components render independently, these hooks provide the only reliable way to perform DOM measurements, initialise third-party chart libraries, or set up native observers after Angular has committed all changes to the DOM.

## Core Concepts

### The Problem They Solve

Angular components need to interact with the DOM for tasks like measuring element dimensions, initialising third-party libraries (Chart.js, D3, map SDKs), setting focus, or observing layout changes with `ResizeObserver`. Before these hooks existed, developers used `ngAfterViewInit` combined with `setTimeout` or `ChangeDetectorRef.detectChanges()` — patterns that were fragile, SSR-hostile, and caused layout thrashing.

The post-render hooks solve this by giving developers explicit, framework-managed timing points after Angular has finished all rendering work. They guarantee the DOM is fully painted before the callback executes, they skip execution during server-side rendering and build-time pre-rendering, and they provide phase-based scheduling to separate reads from writes.

### `afterNextRender()`

Runs once — after the next time all components have been rendered to the DOM. This is the go-to for one-time initialisation: creating a chart instance, attaching a `ResizeObserver`, or reading initial layout dimensions. It replaces the `ngAfterViewInit + setTimeout` pattern.

Must be called in an injection context (field initialiser, constructor, or `inject()` factory). If called outside, pass `{ injector }` explicitly.

### `afterEveryRender()`

Runs after every render cycle. Use sparingly — this fires on every change detection pass where components re-render. Suitable for continuous DOM synchronisation (e.g., keeping a custom scrollbar position in sync, animating based on layout changes). In Angular 21, the legacy name `afterRender()` is an alias for `afterEveryRender()`.

### `afterRenderEffect()`

A signal-reactive variant. Like `effect()`, it tracks signal dependencies and only re-runs when those signals change — but it waits until after rendering completes. This is the correct choice when DOM work depends on component state: for example, re-sizing a chart when a `width` signal changes.

### Render Phases

All three functions accept either a simple callback or a phase-based spec object. Phases control the order of DOM reads and writes to prevent layout thrashing:

| Phase | Order | Purpose | Rule |
|-------|-------|---------|------|
| `earlyRead` | 1st | Read layout properties needed before writing | Do not write |
| `write` | 2nd | Modify DOM (styles, attributes, geometry) | Do not read |
| `mixedReadWrite` | 3rd | Both read and write (default if no phase specified) | Avoid — causes reflow |
| `read` | 4th | Read final layout after writes | Do not write |

Each phase callback can return a value. The next phase receives the previous phase's return value (as a parameter for `afterNextRender`/`afterEveryRender`, or as a `Signal` for `afterRenderEffect`). This allows coordinated multi-phase work without storing intermediate state.

### SSR Safety

None of these hooks execute during server-side rendering or build-time pre-rendering. This is by design — the DOM does not exist on the server. Code that accesses `window`, `document`, `getBoundingClientRect()`, or any browser-only API belongs inside these hooks rather than behind `isPlatformBrowser()` checks.

### Relationship to Other Lifecycle Hooks

- **`ngOnInit`** — fires after inputs are bound, before any DOM paint. Use for data initialisation. Do NOT replace with `afterNextRender`.
- **`ngAfterViewInit`** — fires after the component's view initialises, but during change detection (not after paint). Reading layout here causes forced synchronous layout.
- **`afterNextRender`** — fires after all components have rendered to the DOM. Safe for layout reads and DOM writes. Runs once.
- **`afterEveryRender`** — same timing, runs every cycle.
- **`afterRenderEffect`** — same timing, runs only when signal dependencies change.

## Implementation

### One-Time Chart Initialisation with `afterNextRender`

```typescript
// libs/chat/feature-analytics/src/lib/analytics-chart.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  ElementRef,
  viewChild,
  inject,
  DestroyRef,
  afterNextRender,
} from '@angular/core';
import { input } from '@angular/core';
import { Chart, registerables } from 'chart.js';
import { AnalyticsData } from '@mfe/shared/types';

Chart.register(...registerables);

@Component({
  selector: 'mfe-analytics-chart',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<canvas #canvas></canvas>`,
})
export class AnalyticsChartComponent {
  readonly data = input.required<AnalyticsData>();
  private readonly canvas = viewChild.required<ElementRef<HTMLCanvasElement>>('canvas');
  private readonly destroyRef = inject(DestroyRef);
  private chart: Chart | undefined;

  constructor() {
    afterNextRender(() => {
      const ctx = this.canvas().nativeElement.getContext('2d');
      if (!ctx) return;

      this.chart = new Chart(ctx, {
        type: 'line',
        data: {
          labels: this.data().labels,
          datasets: this.data().datasets,
        },
      });

      this.destroyRef.onDestroy(() => this.chart?.destroy());
    });
  }
}
```

The chart is created after the DOM is fully rendered. The canvas element is guaranteed to be in the DOM. On the server, this callback never fires — no `isPlatformBrowser` check needed.

### Reactive Chart Updates with `afterRenderEffect`

When chart data changes via a signal, use `afterRenderEffect` to update the chart only when the signal changes:

```typescript
// libs/chat/feature-analytics/src/lib/reactive-chart.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  ElementRef,
  viewChild,
  inject,
  DestroyRef,
  afterNextRender,
  afterRenderEffect,
} from '@angular/core';
import { input } from '@angular/core';
import { Chart, registerables } from 'chart.js';
import { AnalyticsData } from '@mfe/shared/types';

Chart.register(...registerables);

@Component({
  selector: 'mfe-reactive-chart',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<canvas #canvas></canvas>`,
})
export class ReactiveChartComponent {
  readonly data = input.required<AnalyticsData>();
  private readonly canvas = viewChild.required<ElementRef<HTMLCanvasElement>>('canvas');
  private readonly destroyRef = inject(DestroyRef);
  private chart: Chart | undefined;

  constructor() {
    // One-time setup
    afterNextRender(() => {
      const ctx = this.canvas().nativeElement.getContext('2d');
      if (!ctx) return;

      this.chart = new Chart(ctx, {
        type: 'bar',
        data: { labels: [], datasets: [] },
      });

      this.destroyRef.onDestroy(() => this.chart?.destroy());
    });

    // Reactive updates — re-runs only when data() signal changes
    afterRenderEffect(() => {
      const chartData = this.data();
      if (!this.chart) return;

      this.chart.data.labels = chartData.labels;
      this.chart.data.datasets = chartData.datasets;
      this.chart.update('none'); // skip animations for perf
    });
  }
}
```

### Phase-Based Layout Measurement

When you need to read layout, compute, then write — use phases to avoid layout thrashing:

```typescript
// libs/shared/ui-auto-resize/src/lib/auto-resize-textarea.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  ElementRef,
  viewChild,
  afterRenderEffect,
  input,
} from '@angular/core';

@Component({
  selector: 'mfe-auto-resize-textarea',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<textarea #area [value]="value()"></textarea>`,
  styles: `textarea { overflow: hidden; resize: none; }`,
})
export class AutoResizeTextareaComponent {
  readonly value = input('');
  private readonly area = viewChild.required<ElementRef<HTMLTextAreaElement>>('area');

  constructor() {
    afterRenderEffect({
      earlyRead: () => {
        const el = this.area().nativeElement;
        // Read: measure scroll height with reset height
        el.style.height = 'auto';
        return el.scrollHeight;
      },
      write: (scrollHeight) => {
        // Write: set the measured height
        const el = this.area().nativeElement;
        el.style.height = `${scrollHeight()}px`;
      },
    });
  }
}
```

The `earlyRead` phase measures the element. The `write` phase sets the height. No layout thrashing occurs because reads and writes are separated. The `scrollHeight` is passed from `earlyRead` to `write` as a `Signal` (in `afterRenderEffect`).

### Focus Management After Render

```typescript
// libs/shared/ui-dialog/src/lib/dialog.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  ElementRef,
  viewChild,
  afterNextRender,
} from '@angular/core';

@Component({
  selector: 'mfe-dialog',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div role="dialog" aria-modal="true">
      <input #firstInput type="text" />
      <ng-content />
    </div>
  `,
})
export class DialogComponent {
  private readonly firstInput = viewChild.required<ElementRef<HTMLInputElement>>('firstInput');

  constructor() {
    afterNextRender(() => {
      this.firstInput().nativeElement.focus();
    });
  }
}
```

## NX Monorepo Integration

### Library Placement

Post-render hooks appear in two library types:

- **UI libraries** (`libs/shared/ui-*`) — components that wrap third-party DOM libraries or manage focus
- **Feature libraries** (`libs/[domain]/feature-*`) — components that initialise domain-specific visualisations

```
libs/
  shared/
    ui-auto-resize/        ← afterRenderEffect for textarea auto-sizing
    ui-dialog/             ← afterNextRender for focus trap
  chat/
    feature-analytics/     ← afterNextRender + afterRenderEffect for Chart.js
```

### Generator Commands

```bash
# UI library for auto-resize component
nx g @nx/angular:library ui-auto-resize \
  --directory=libs/shared/ui-auto-resize \
  --standalone --flat --projectNameAndRootFormat=as-provided

# Feature library for analytics charts
nx g @nx/angular:library feature-analytics \
  --directory=libs/chat/feature-analytics \
  --standalone --flat --projectNameAndRootFormat=as-provided
```

### Build Configuration

No special build configuration is needed. The post-render hooks are part of `@angular/core` and tree-shake naturally — if a component does not use them, they add zero bytes to the bundle.

For SSR apps in the NX workspace, the hooks automatically skip execution on the server. No `isPlatformBrowser` guards are needed in `project.json` or the build config.

## Multi-Brand Considerations

Post-render hooks are brand-agnostic at the API level but become brand-relevant when measuring or applying brand-specific layout:

```typescript
// libs/shared/ui-brand-layout/src/lib/brand-header.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  ElementRef,
  inject,
  afterRenderEffect,
  computed,
} from '@angular/core';
import { BRAND_SERVICE } from '@mfe/shared/types';

@Component({
  selector: 'mfe-brand-header',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<header #header><ng-content /></header>`,
  host: { '[attr.data-brand]': 'brandKey()' },
})
export class BrandHeaderComponent {
  private readonly brandService = inject(BRAND_SERVICE);
  private readonly el = inject(ElementRef);

  readonly brandKey = computed(() => this.brandService.activeBrand().key);

  constructor() {
    // Re-measure header height when brand changes (different type scales)
    afterRenderEffect(() => {
      const brand = this.brandService.activeBrand();
      const header = this.el.nativeElement.querySelector('header');
      if (!header) return;

      // AQL uses 14px base type, WideBot/Hulul use 16px — header height differs
      const height = header.getBoundingClientRect().height;
      document.documentElement.style.setProperty('--header-height', `${height}px`);
    });
  }
}
```

| Brand | Base Type Scale | Effect on Layout |
|-------|----------------|-----------------|
| WideBot (`#ff5200`) | 16px | Standard header height |
| Hulul (`#3434ff`) | 16px | Same as WideBot |
| AQL (`#9900ff`) | 14px | Shorter header — `afterRenderEffect` re-measures |

## Common Pitfalls

### 1. Using `afterNextRender` as a Replacement for `ngOnInit`

**Wrong:**

```typescript
export class UserComponent {
  private readonly http = inject(HttpClient);
  data: Signal<User | undefined> = signal(undefined);

  constructor() {
    afterNextRender(() => {
      // ❌ This is data fetching, not DOM work
      this.data = toSignal(this.http.get<User>('/api/user'));
    });
  }
}
```

`afterNextRender` waits for DOM paint — fetching data here adds unnecessary latency. Data fetching does not need the DOM.

**Fix:** Use field initialisation or `ngOnInit` for data loading:

```typescript
export class UserComponent {
  private readonly http = inject(HttpClient);
  readonly data = toSignal(this.http.get<User>('/api/user'));
}
```

### 2. Omitting Phase and Causing Layout Thrashing

**Wrong:**

```typescript
afterRenderEffect(() => {
  const el = this.container().nativeElement;
  const width = el.offsetWidth;     // READ
  el.style.height = `${width}px`;   // WRITE
  const height = el.offsetHeight;   // READ again — forces reflow!
  el.style.width = `${height}px`;   // WRITE again
});
```

Without phases, reads and writes interleave in `mixedReadWrite`, causing the browser to recalculate layout multiple times.

**Fix:** Separate into phases:

```typescript
afterRenderEffect({
  earlyRead: () => {
    const el = this.container().nativeElement;
    return { width: el.offsetWidth, height: el.offsetHeight };
  },
  write: (dims) => {
    const el = this.container().nativeElement;
    const { width, height } = dims();
    el.style.height = `${width}px`;
    el.style.width = `${height}px`;
  },
});
```

### 3. Using `afterEveryRender` Where `afterRenderEffect` Suffices

**Wrong:**

```typescript
constructor() {
  afterEveryRender(() => {
    // Runs on EVERY render cycle — even when data hasn't changed
    this.chart?.update();
  });
}
```

`afterEveryRender` fires on every render pass regardless of whether relevant state changed. For large MFE apps with frequent renders across multiple remotes, this is expensive.

**Fix:** Use `afterRenderEffect` which only runs when its signal dependencies change:

```typescript
constructor() {
  afterRenderEffect(() => {
    const data = this.chartData(); // Signal dependency
    this.chart?.data.datasets = data.datasets;
    this.chart?.update('none');
  });
}
```

### 4. Updating Component State Inside Render Callbacks

**Wrong:**

```typescript
readonly height = signal(0);

constructor() {
  afterRenderEffect(() => {
    const h = this.el.nativeElement.offsetHeight;
    this.height.set(h); // ❌ Triggers change detection → re-render → infinite loop risk
  });
}
```

Setting a signal inside a render callback can trigger another render, which triggers the callback again.

**Fix:** Use `untracked` for the signal write, or store the value outside Angular's reactive system:

```typescript
constructor() {
  afterRenderEffect(() => {
    const h = this.el.nativeElement.offsetHeight;
    untracked(() => this.height.set(h));
  });
}
```

## Advanced Patterns

### ResizeObserver with `afterNextRender` and Cleanup

Attach a `ResizeObserver` after the first render, clean it up on destroy:

```typescript
// libs/shared/ui-responsive/src/lib/responsive-container.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  ElementRef,
  inject,
  signal,
  afterNextRender,
  DestroyRef,
} from '@angular/core';
import { untracked } from '@angular/core';

@Component({
  selector: 'mfe-responsive-container',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div [class]="sizeClass()">
      <ng-content />
    </div>
  `,
  host: { class: 'block' },
})
export class ResponsiveContainerComponent {
  private readonly el = inject(ElementRef);
  private readonly destroyRef = inject(DestroyRef);

  private readonly width = signal(0);

  readonly sizeClass = () => {
    const w = this.width();
    if (w < 400) return 'compact';
    if (w < 800) return 'medium';
    return 'wide';
  };

  constructor() {
    afterNextRender(() => {
      const observer = new ResizeObserver(entries => {
        const entry = entries[0];
        if (entry) {
          untracked(() => this.width.set(entry.contentRect.width));
        }
      });

      observer.observe(this.el.nativeElement);
      this.destroyRef.onDestroy(() => observer.disconnect());
    });
  }
}
```

This pattern is critical in MFE layouts where remote containers resize dynamically as the shell sidebar expands or collapses. The `ResizeObserver` runs outside Angular's zone (irrelevant in zoneless mode), and `untracked` prevents the signal write from triggering the `afterRenderEffect` itself.

### Multi-Phase Coordinate Calculation for Custom Positioning

For components like popovers or tooltips that need to read an anchor's position, compute placement, then write styles:

```typescript
// libs/shared/ui-popover/src/lib/popover-position.ts
import { afterRenderEffect, ElementRef, Signal } from '@angular/core';

export function setupPopoverPositioning(
  anchor: Signal<ElementRef<HTMLElement>>,
  popover: Signal<ElementRef<HTMLElement>>,
  placement: Signal<'top' | 'bottom'>,
): void {
  afterRenderEffect({
    earlyRead: () => {
      const anchorRect = anchor().nativeElement.getBoundingClientRect();
      const popoverRect = popover().nativeElement.getBoundingClientRect();
      return { anchorRect, popoverRect, placement: placement() };
    },
    write: (data) => {
      const { anchorRect, popoverRect, placement: p } = data();
      const el = popover().nativeElement;

      el.style.left = `${anchorRect.left + (anchorRect.width - popoverRect.width) / 2}px`;

      if (p === 'top') {
        el.style.top = `${anchorRect.top - popoverRect.height - 8}px`;
      } else {
        el.style.top = `${anchorRect.bottom + 8}px`;
      }
    },
  });
}
```

This composable function can be called from any component's constructor. The `earlyRead` phase batches all DOM reads; the `write` phase applies positioning — no layout thrashing even with multiple popovers on the page.

### Lazy Third-Party Library Loading with `afterNextRender`

Combine `@defer` with `afterNextRender` to lazy-load a heavy library and initialise it after render:

```typescript
// libs/chat/feature-flow-builder/src/lib/flow-canvas.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  ElementRef,
  viewChild,
  afterNextRender,
  inject,
  DestroyRef,
} from '@angular/core';

@Component({
  selector: 'mfe-flow-canvas',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<div #container class="flow-canvas"></div>`,
})
export class FlowCanvasComponent {
  private readonly container = viewChild.required<ElementRef<HTMLDivElement>>('container');
  private readonly destroyRef = inject(DestroyRef);

  constructor() {
    afterNextRender(async () => {
      // Dynamic import — only loads when component renders in the browser
      const { default: Drawflow } = await import('drawflow');

      const editor = new Drawflow(this.container().nativeElement);
      editor.start();

      this.destroyRef.onDestroy(() => editor.clear());
    });
  }
}
```

The dynamic `import()` inside `afterNextRender` ensures the library never loads during SSR and only loads when the component actually renders.

## Testing

### Testing `afterNextRender` with Vitest

```typescript
// libs/shared/ui-dialog/src/lib/dialog.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection } from '@angular/core';
import { DialogComponent } from './dialog.component';

describe('DialogComponent', () => {
  let fixture: ComponentFixture<DialogComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [DialogComponent],
      providers: [provideZonelessChangeDetection()],
    }).compileComponents();

    fixture = TestBed.createComponent(DialogComponent);
  });

  it('should focus the first input after render', async () => {
    await fixture.whenStable();

    const input = fixture.nativeElement.querySelector('input');
    expect(document.activeElement).toBe(input);
  });
});
```

`fixture.whenStable()` waits for all pending render callbacks to complete, including `afterNextRender`.

### Testing `afterRenderEffect` with Signal Changes

```typescript
// libs/chat/feature-analytics/src/lib/reactive-chart.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection, signal } from '@angular/core';
import { ComponentRef } from '@angular/core';
import { ReactiveChartComponent } from './reactive-chart.component';
import { AnalyticsData } from '@mfe/shared/types';

describe('ReactiveChartComponent', () => {
  let fixture: ComponentFixture<ReactiveChartComponent>;

  const mockData: AnalyticsData = {
    labels: ['Jan', 'Feb'],
    datasets: [{ label: 'Sessions', data: [10, 20] }],
  };

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [ReactiveChartComponent],
      providers: [provideZonelessChangeDetection()],
    }).compileComponents();

    fixture = TestBed.createComponent(ReactiveChartComponent);
    fixture.componentRef.setInput('data', mockData);
  });

  it('should initialise chart after first render', async () => {
    await fixture.whenStable();

    const canvas = fixture.nativeElement.querySelector('canvas');
    expect(canvas).toBeTruthy();
    // Chart.js attaches data attributes to the canvas
    expect(canvas.getContext('2d')).toBeTruthy();
  });

  it('should update chart when data input changes', async () => {
    await fixture.whenStable();

    const updatedData: AnalyticsData = {
      labels: ['Mar', 'Apr'],
      datasets: [{ label: 'Sessions', data: [30, 40] }],
    };

    fixture.componentRef.setInput('data', updatedData);
    await fixture.whenStable();

    // Verify the component processed the update without errors
    expect(fixture.componentInstance.data()).toEqual(updatedData);
  });
});
```

## Related Topics

- [25. signal(), computed(), effect()](guides/02-angular-21-core/025-signal-computed-effect.md) — `afterRenderEffect` tracks signals the same way `effect()` does, but defers execution to after render
- [28. viewChild(), viewChildren()](guides/02-angular-21-core/028-signal-queries.md) — signal queries provide the element references that post-render hooks operate on
- [32. @defer](guides/02-angular-21-core/032-defer-lazy-rendering.md) — combine `@defer` with `afterNextRender` to lazy-load and initialise third-party DOM libraries
- [41. provideZonelessChangeDetection()](guides/02-angular-21-core/041-providezonelesschangedetection.md) — zoneless apps rely on these hooks instead of `NgZone.onStable` for post-render work
