# 43. Zone.js Migration Path — Handling Third-Party Libraries That Still Patch Zone in a Zoneless App

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

Removing Zone.js from an Angular application is straightforward when all code is first-party — convert mutable state to signals and use `OnPush`. The hard part is third-party libraries. Libraries that rely on Zone.js patching of `setTimeout`, `Promise`, `addEventListener`, or other browser APIs will silently stop triggering change detection in a zoneless app. This guide covers the patterns for identifying, wrapping, and replacing zone-dependent third-party code in an MFE platform where each remote may depend on different libraries.

## Core Concepts

### Why Third-Party Libraries Break

Zone.js monkey-patches every async browser API. When a library like a charting tool (D3, Chart.js) or a payment SDK (Stripe) performs async work, Zone.js intercepts the callback and tells Angular to run change detection. Without Zone.js:

- The library's callback still fires.
- The library still updates its internal state.
- Angular is never notified.
- The template does not update.

The result: you click a chart tooltip and nothing shows, you complete a payment and the success message never appears, a drag-and-drop library reorders items but the list does not re-render.

### Categories of Zone-Dependent Code

Third-party libraries typically depend on Zone.js in three ways:

1. **Async callback consumers** — the library performs async work (`setTimeout`, `fetch`, `requestAnimationFrame`) and Angular needs to detect the state change after the callback. This is the most common category. Fix: wrap the callback output in a signal or call `markForCheck()`.

2. **Direct Zone.js API consumers** — the library explicitly calls `NgZone.run()`, `NgZone.runOutsideAngular()`, or checks `NgZone.isStable`. Rare in non-Angular libraries, common in Angular-specific libraries. Fix: update the library version (most Angular libraries now support zoneless) or wrap calls.

3. **Zone.js patching dependents** — the library depends on Zone.js patching of `Promise`, `setTimeout`, or `EventTarget` for its own internal logic (not just for Angular CD). This is rare but occurs in some older testing utilities and polyfill-heavy libraries. Fix: keep Zone.js loaded (coexistence) or replace the library.

### Zone.js Coexistence

A zoneless Angular app can coexist with Zone.js loaded on the page. `provideZonelessChangeDetection()` tells Angular to ignore Zone.js for scheduling — but Zone.js still patches browser APIs for any library that needs it. This is the primary migration bridge:

1. Keep `zone.js` in the polyfills array.
2. Use `provideZonelessChangeDetection()` for Angular.
3. Third-party libraries that depend on Zone.js patching continue to work.
4. Angular itself is unaffected by the patches — it uses its own signal-based scheduler.

The only cost is bundle size (~45 KB). Once all third-party dependencies are verified or wrapped, remove Zone.js entirely.

### Compatibility Status of Major Libraries

| Library | Zoneless Status | Notes |
|---------|----------------|-------|
| Angular Material / CDK | Compatible | Full zoneless support since v18 |
| NgRx Store / Signals Store | Compatible | Signal-based by design |
| `@jsverse/transloco` | Compatible | Pipe-based, works with `AsyncPipe` / signals |
| `angular-auth-oidc-client` | Compatible | v21 supports zoneless |
| Storybook 10 | Compatible | Renders components in isolation |
| Chart.js / ng2-charts | Needs wrapper | Chart updates via callbacks, not signals |
| D3.js | Needs wrapper | DOM manipulation outside Angular |
| Stripe.js | Needs wrapper | Promise-based callbacks |
| Legacy `@angular/material` (pre-v18) | Needs update | Older versions use Zone.js internally |
| Some Web Component libraries | Needs wrapper | Custom events may not trigger CD |

## Implementation

### Pattern 1: Signal Wrapper for Callback-Based Libraries

Wrap a library's event/callback API in a signal so Angular detects state changes.

```typescript
// libs/shared/util-chart-adapter/src/lib/chart-adapter.service.ts
import { Injectable, signal, ElementRef, DestroyRef, inject } from '@angular/core';
import { Chart, ChartConfiguration } from 'chart.js';

@Injectable()
export class ChartAdapterService {
  private readonly destroyRef = inject(DestroyRef);
  private chart: Chart | null = null;

  readonly activeTooltip = signal<{ label: string; value: number } | null>(null);
  readonly activePoint = signal<{ x: number; y: number } | null>(null);

  create(canvas: ElementRef<HTMLCanvasElement>, config: ChartConfiguration): void {
    this.chart = new Chart(canvas.nativeElement, {
      ...config,
      options: {
        ...config.options,
        plugins: {
          ...config.options?.plugins,
          tooltip: {
            ...config.options?.plugins?.tooltip,
            external: (context) => {
              // Chart.js calls this callback outside Angular's awareness
              // Wrapping in a signal notifies Angular
              if (context.tooltip.opacity === 0) {
                this.activeTooltip.set(null);
                return;
              }
              const dataPoint = context.tooltip.dataPoints?.[0];
              if (dataPoint) {
                this.activeTooltip.set({
                  label: dataPoint.label,
                  value: dataPoint.raw as number,
                });
              }
            },
          },
        },
        onClick: (_event, elements) => {
          if (elements.length > 0) {
            const point = elements[0];
            this.activePoint.set({ x: point.index, y: point.datasetIndex });
          }
        },
      },
    });

    this.destroyRef.onDestroy(() => {
      this.chart?.destroy();
      this.chart = null;
    });
  }

  update(data: number[]): void {
    if (this.chart) {
      this.chart.data.datasets[0].data = data;
      this.chart.update();
    }
  }
}
```

```typescript
// libs/analytics/feature-chart/src/lib/analytics-chart.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  inject,
  viewChild,
  afterNextRender,
  ElementRef,
  input,
} from '@angular/core';
import { ChartAdapterService } from '@mfe/shared/util-chart-adapter';

@Component({
  selector: 'mfe-analytics-chart',
  standalone: true,
  providers: [ChartAdapterService],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <canvas #chartCanvas></canvas>
    @if (chartAdapter.activeTooltip(); as tooltip) {
      <div class="tooltip-overlay">
        <strong>{{ tooltip.label }}</strong>: {{ tooltip.value }}
      </div>
    }
  `,
})
export class AnalyticsChartComponent {
  readonly botId = input.required<string>();
  readonly chartAdapter = inject(ChartAdapterService);
  private readonly canvas = viewChild.required<ElementRef<HTMLCanvasElement>>('chartCanvas');

  constructor() {
    afterNextRender(() => {
      this.chartAdapter.create(this.canvas(), {
        type: 'bar',
        data: { labels: ['Mon', 'Tue', 'Wed'], datasets: [{ data: [10, 20, 30] }] },
      });
    });
  }
}
```

The `activeTooltip` signal is updated from Chart.js's external tooltip callback. Because the template reads `chartAdapter.activeTooltip()`, Angular automatically schedules change detection when the signal updates.

### Pattern 2: `markForCheck()` Bridge for DOM-Manipulating Libraries

For libraries that manipulate the DOM directly (D3, drag-and-drop), wrap their event output with `markForCheck()`:

```typescript
// libs/shared/util-d3-adapter/src/lib/d3-click-bridge.directive.ts
import {
  Directive,
  ElementRef,
  inject,
  output,
  ChangeDetectorRef,
  DestroyRef,
  afterNextRender,
} from '@angular/core';
import * as d3 from 'd3';

@Directive({
  selector: '[mfeD3ClickBridge]',
  standalone: true,
})
export class D3ClickBridgeDirective {
  private readonly el = inject(ElementRef<HTMLElement>);
  private readonly cdr = inject(ChangeDetectorRef);
  private readonly destroyRef = inject(DestroyRef);

  readonly d3Click = output<{ x: number; y: number }>();

  constructor() {
    afterNextRender(() => {
      const selection = d3.select(this.el.nativeElement);

      selection.on('click', (event: MouseEvent) => {
        // D3 event fires outside Angular's awareness
        this.d3Click.emit({ x: event.offsetX, y: event.offsetY });
        this.cdr.markForCheck(); // Notify Angular
      });

      this.destroyRef.onDestroy(() => {
        selection.on('click', null);
      });
    });
  }
}
```

```html
<svg mfeD3ClickBridge (d3Click)="onChartClick($event)"></svg>
```

The `markForCheck()` call is the key — it tells Angular that something changed in this component's subtree. Without it, the `d3Click` output would emit but the parent component would not update.

### Pattern 3: Keeping Zone.js for Legacy Remotes

In an MFE platform, some remotes may depend on zone-heavy libraries that cannot be wrapped. Keep Zone.js loaded globally while the shell runs zoneless:

```json
// apps/shell/project.json
{
  "targets": {
    "build": {
      "options": {
        "polyfills": ["zone.js"]
      }
    }
  }
}
```

```typescript
// apps/shell/src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideZonelessChangeDetection } from '@angular/core';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(), // Angular ignores Zone.js for scheduling
    // ...other providers
  ],
};
```

Zone.js is on the page, patching browser APIs. The legacy remote's code benefits from the patches. Angular itself does not use them — `provideZonelessChangeDetection()` overrides the scheduler. This is a supported configuration and costs only the bundle size of Zone.js.

### Pattern 4: Web Component Event Bridge

Custom elements (Web Components) dispatch events via `dispatchEvent()`. In zone-based Angular, Zone.js patches `addEventListener` so Angular detects the event. In zoneless, custom element events that are not bound in an Angular template (`(eventName)`) go undetected.

```typescript
// libs/shared/util-webcomponent-bridge/src/lib/wc-event-bridge.directive.ts
import {
  Directive,
  ElementRef,
  inject,
  input,
  output,
  DestroyRef,
  ChangeDetectorRef,
  afterNextRender,
} from '@angular/core';

@Directive({
  selector: '[mfeWcEventBridge]',
  standalone: true,
})
export class WcEventBridgeDirective {
  readonly eventName = input.required<string>({ alias: 'mfeWcEventBridge' });
  readonly wcEvent = output<CustomEvent>();

  private readonly el = inject(ElementRef<HTMLElement>);
  private readonly cdr = inject(ChangeDetectorRef);
  private readonly destroyRef = inject(DestroyRef);

  constructor() {
    afterNextRender(() => {
      const handler = (event: Event) => {
        this.wcEvent.emit(event as CustomEvent);
        this.cdr.markForCheck();
      };

      this.el.nativeElement.addEventListener(this.eventName(), handler);
      this.destroyRef.onDestroy(() => {
        this.el.nativeElement.removeEventListener(this.eventName(), handler);
      });
    });
  }
}
```

```html
<stripe-card-element
  [mfeWcEventBridge]="'payment-complete'"
  (wcEvent)="onPaymentComplete($event)">
</stripe-card-element>
```

## NX Monorepo Integration

Adapter and bridge libraries belong in shared utility libraries:

```
libs/
  shared/
    util-chart-adapter/
      src/lib/
        chart-adapter.service.ts
    util-d3-adapter/
      src/lib/
        d3-click-bridge.directive.ts
    util-webcomponent-bridge/
      src/lib/
        wc-event-bridge.directive.ts
```

Generate:

```bash
nx g @nx/angular:library shared-util-chart-adapter \
  --directory=libs/shared/util-chart-adapter \
  --prefix=mfe \
  --standalone \
  --skipModule
```

### Dependency Audit

Run a workspace-wide audit to identify zone-dependent libraries:

```bash
# List all third-party dependencies
nx report

# Search for zone.js imports in node_modules
grep -r "require('zone.js')\|from 'zone.js'" node_modules/ --include="*.js" -l

# Search for NgZone usage in third-party Angular libraries
grep -r "NgZone\|onStable\|onMicrotaskEmpty" node_modules/@angular/ --include="*.js" -l
```

Module boundary rules ensure adapters are in `scope:shared` so all remotes can use them:

```json
{
  "sourceTag": "scope:shared",
  "onlyDependOnLibsWithTags": ["scope:shared"]
}
```

### Per-Remote Zone.js Configuration

In the MFE workspace, each remote can independently choose to include or exclude Zone.js in its standalone development config. When loaded in the shell, it inherits the shell's polyfill configuration:

```json
// apps/analytics-remote/project.json (standalone dev — needs zone for Chart.js)
{
  "targets": {
    "serve": {
      "options": {
        "polyfills": ["zone.js"]
      }
    }
  }
}
```

## Multi-Brand Considerations

Third-party library issues are brand-agnostic — the same chart or payment library is used across WideBot, Hulul, and AQL. The adapter wraps the library identically regardless of brand.

However, brand-specific theming must flow into the adapter. For the chart adapter:

```typescript
// Pass brand colours to Chart.js config
const brand = inject(BRAND_SERVICE).activeBrand();

this.chartAdapter.create(this.canvas(), {
  type: 'bar',
  data: {
    labels: ['Mon', 'Tue', 'Wed'],
    datasets: [{
      data: [10, 20, 30],
      backgroundColor: brand.primaryColor,
      borderRadius: parseInt(brand.radius, 10),
    }],
  },
});
```

| Brand | `backgroundColor` | `borderRadius` |
|-------|-------------------|----------------|
| WideBot | `#ff5200` | `10` (from `0.625rem`) |
| Hulul | `#3434ff` | `12` (from `0.75rem`) |
| AQL | `#9900ff` | `14` (from `0.875rem`) |

For RTL Arabic layouts, chart labels and axes must respect the `direction` of the document. Chart.js does not natively support RTL, so the adapter must reverse label arrays and mirror tooltip positioning for RTL locales.

## Common Pitfalls

### 1. Assuming All `@angular/*` Packages Are Zoneless-Ready

**Wrong assumption:** "Angular Material works with zoneless." — but only v18+. Older versions internally use `NgZone.onStable` for focus management and overlay positioning.

**Fix:** Ensure all `@angular/*` packages match the Angular 21 version. Run `ng update` to align versions. Check the library's changelog for zoneless support notes.

### 2. Wrapping a Library's Output in `setTimeout` to "Fix" CD

**Wrong:**

```typescript
chartLib.onDataUpdate((data) => {
  setTimeout(() => {
    this.chartData = data; // In zoneless, this still doesn't trigger CD!
  });
});
```

Without Zone.js, `setTimeout` does not trigger change detection. This is the exact pattern that breaks.

**Fix:** Use a signal:

```typescript
readonly chartData = signal<ChartData | null>(null);

constructor() {
  chartLib.onDataUpdate((data) => {
    this.chartData.set(data); // Signal update triggers CD
  });
}
```

### 3. Running Tests with Zone.js but Production Without

**Wrong:** Tests use `zone.js/testing` in polyfills. Production runs zoneless. A component passes tests because Zone.js masks a missing `markForCheck()` call, but fails in production.

**Fix:** Run a CI test target without Zone.js:

```typescript
// test-setup-zoneless.ts
import { provideZonelessChangeDetection } from '@angular/core';
TestBed.configureTestingModule({
  providers: [provideZonelessChangeDetection()],
});
```

### 4. Not Checking if the Library's Latest Version Supports Zoneless

Many popular Angular libraries (CDK, Material, NgRx, Transloco) added zoneless support in recent versions. Investing time in building a complex adapter when a version bump would suffice wastes effort.

**Fix:** Before building an adapter, check:
1. The library's GitHub issues for "zoneless" or "zone.js" tags.
2. The CHANGELOG for mentions of `OnPush`, `markForCheck`, or zoneless compatibility.
3. Whether a newer major version exists with zoneless support.

### 5. Keeping Zone.js Indefinitely "Just in Case"

Zone.js adds ~45 KB to the bundle and patches 60+ browser APIs. Keeping it loaded "just in case" negates the performance benefits of going zoneless.

**Fix:** Set a deadline. Once all third-party adapters are in place and CI tests pass without Zone.js, remove it from all polyfills and uninstall the package.

## Advanced Patterns

### Generic Library Adapter Factory

A factory that creates signal-based adapters for any callback-based library:

```typescript
// libs/shared/util-zoneless-adapter/src/lib/callback-to-signal.ts
import { signal, WritableSignal, DestroyRef } from '@angular/core';

export function callbackToSignal<T>(
  subscribe: (callback: (value: T) => void) => (() => void) | void,
  initialValue: T,
  destroyRef: DestroyRef,
): WritableSignal<T> {
  const sig = signal<T>(initialValue);

  const cleanup = subscribe((value) => sig.set(value));

  if (cleanup) {
    destroyRef.onDestroy(cleanup);
  }

  return sig;
}
```

```typescript
// Usage in a component
import { callbackToSignal } from '@mfe/shared/util-zoneless-adapter';

@Component({ /* ... */ })
export class PaymentComponent {
  private readonly destroyRef = inject(DestroyRef);

  readonly paymentStatus = callbackToSignal<string>(
    (cb) => {
      const stripe = inject(STRIPE_SERVICE);
      return stripe.onPaymentStatusChange(cb);
    },
    'idle',
    this.destroyRef,
  );
}
```

This pattern works for any library that exposes a subscribe/callback API: analytics SDKs, WebSocket wrappers, payment processors, real-time databases.

### Exhaustive Third-Party Audit Script

A script to run in CI that identifies potential zone-dependent patterns in `node_modules`:

```typescript
// tools/scripts/audit-zone-deps.ts
import { execSync } from 'child_process';

const patterns = [
  'NgZone',
  'onMicrotaskEmpty',
  'onStable',
  'onUnstable',
  'zone.js',
  'Zone.current',
];

for (const pattern of patterns) {
  const result = execSync(
    `grep -rl "${pattern}" node_modules/ --include="*.js" --include="*.mjs" 2>/dev/null || true`,
    { encoding: 'utf-8' },
  );

  const files = result.trim().split('\n').filter(Boolean);
  if (files.length > 0) {
    console.log(`\n[${pattern}] Found in ${files.length} files:`);
    files.slice(0, 5).forEach(f => console.log(`  ${f}`));
    if (files.length > 5) console.log(`  ... and ${files.length - 5} more`);
  }
}
```

Run this in CI to catch new zone-dependent packages introduced via `npm install`.

## Testing

### Testing a Signal-Wrapped Adapter

```typescript
// libs/shared/util-chart-adapter/src/lib/chart-adapter.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection, DestroyRef } from '@angular/core';
import { ChartAdapterService } from './chart-adapter.service';

describe('ChartAdapterService (zoneless)', () => {
  let service: ChartAdapterService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideZonelessChangeDetection(),
        ChartAdapterService,
      ],
    });
    service = TestBed.inject(ChartAdapterService);
  });

  it('should update activeTooltip signal when tooltip callback fires', () => {
    // Simulate the Chart.js tooltip callback
    expect(service.activeTooltip()).toBeNull();

    // In a real test, we'd create a chart and trigger tooltip.
    // Here we test the signal contract directly.
    service.activeTooltip.set({ label: 'Mon', value: 42 });
    expect(service.activeTooltip()).toEqual({ label: 'Mon', value: 42 });
  });

  it('should clear tooltip signal', () => {
    service.activeTooltip.set({ label: 'Mon', value: 42 });
    service.activeTooltip.set(null);
    expect(service.activeTooltip()).toBeNull();
  });
});
```

### Testing `markForCheck()` Bridge Directive

```typescript
// libs/shared/util-d3-adapter/src/lib/d3-click-bridge.directive.spec.ts
import { Component } from '@angular/core';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection, signal } from '@angular/core';
import { D3ClickBridgeDirective } from './d3-click-bridge.directive';

@Component({
  standalone: true,
  imports: [D3ClickBridgeDirective],
  template: `
    <div mfeD3ClickBridge (d3Click)="lastClick.set($event)">
      Click target
    </div>
    <span id="output">{{ lastClick()?.x }}</span>
  `,
})
class TestHostComponent {
  readonly lastClick = signal<{ x: number; y: number } | null>(null);
}

describe('D3ClickBridgeDirective (zoneless)', () => {
  let fixture: ComponentFixture<TestHostComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [TestHostComponent],
      providers: [provideZonelessChangeDetection()],
    }).compileComponents();

    fixture = TestBed.createComponent(TestHostComponent);
    await fixture.whenStable();
  });

  it('should propagate click events and update the view', async () => {
    const div = fixture.nativeElement.querySelector('div');
    div.click();
    await fixture.whenStable();

    const output = fixture.nativeElement.querySelector('#output');
    expect(output.textContent).toBeTruthy();
  });
});
```

The test runs with `provideZonelessChangeDetection()` to verify the directive correctly calls `markForCheck()` and the template updates without Zone.js.

## Related Topics

- [41. provideZonelessChangeDetection()](guides/02-angular-21-core/041-providezonelesschangedetection.md) — the stable API that enables zoneless; this guide covers working with third-party code after enabling it
- [42. Zoneless as Angular 21 default](guides/02-angular-21-core/042-zoneless-angular-21-default.md) — the migration schematic and phased approach for switching to zoneless
- [25. signal(), computed(), effect()](guides/02-angular-21-core/025-signal-computed-effect.md) — signals are the primary mechanism for bridging third-party callbacks into Angular's change detection
- [35. inject(), DestroyRef, takeUntilDestroyed()](guides/02-angular-21-core/035-inject-destroyref-takeuntildestroyed.md) — `DestroyRef` manages cleanup of third-party library subscriptions
