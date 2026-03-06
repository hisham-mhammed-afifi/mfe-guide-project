# 28. `viewChild()`, `viewChildren()`, `contentChild()`, `contentChildren()` — Signal Queries

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

Signal queries are functions that return signals referencing child elements in a component's template (`viewChild`, `viewChildren`) or projected content (`contentChild`, `contentChildren`). They replace the `@ViewChild`, `@ViewChildren`, `@ContentChild`, and `@ContentChildren` decorators with reactive, signal-based alternatives that update automatically when the DOM changes — no lifecycle hooks required. In an MFE workspace where shared UI components use content projection extensively, signal queries provide type-safe, reactive access to projected elements without `ngAfterContentInit` or `QueryList`.

## Core Concepts

### View Queries vs Content Queries

Angular distinguishes between two DOM scopes:

**View** — the elements defined directly in a component's template. The template of `<my-card>` includes everything inside its `template` string. `viewChild()` and `viewChildren()` search this scope.

**Content** — the elements projected into a component via `<ng-content>`. When a parent writes `<my-card><p>Hello</p></my-card>`, the `<p>` is content. `contentChild()` and `contentChildren()` search this scope.

Queries never cross component boundaries. A `viewChild()` in component A cannot find elements inside component B's template, even if B appears in A's template. It finds the component instance itself, not its internal DOM.

### How Signal Queries Work

Each query function returns a signal. When the component's view initialises, Angular resolves the query and populates the signal. If the target element is conditionally rendered (via `@if`, `@for`, `@defer`), the signal updates reactively — it becomes `undefined` when the element leaves the DOM and gets the reference when it re-enters.

This eliminates the need for `ngAfterViewInit` and `ngAfterContentInit`. Instead of waiting for a lifecycle hook to read the query result, you read the signal in a `computed()`, `effect()`, or template expression. The signal is always up to date.

### Query Locators

Three types of locators identify the target:

1. **Component or directive class** — `viewChild(ChartComponent)` finds the first `<app-chart>` instance in the view.
2. **Template reference variable** — `viewChild('canvas')` finds the element marked with `#canvas`.
3. **InjectionToken or ProviderToken** — `viewChild(MY_TOKEN)` finds an element whose injector provides the token.

### Required vs Optional

Optional queries return `Signal<T | undefined>`. The signal is `undefined` when no match exists (e.g. the target is inside an `@if` that evaluates to false).

Required queries — `viewChild.required()`, `contentChild.required()` — return `Signal<T>` without `undefined`. Angular throws a runtime error if the query cannot be resolved. Use required queries when the element is guaranteed to exist (not conditionally rendered).

### The `read` Option

By default, a query returns the component/directive instance or the `ElementRef` for a plain DOM element. The `read` option lets you request a different type:

```typescript
// Get the ViewContainerRef instead of the element
readonly outlet = viewChild('outlet', { read: ViewContainerRef });

// Get the TemplateRef from a projected ng-template
readonly template = contentChild('rowTemplate', { read: TemplateRef });

// Get the ElementRef even when matching a component
readonly chartEl = viewChild(ChartComponent, { read: ElementRef });
```

### The `descendants` Option (contentChildren only)

`contentChildren()` defaults to searching only direct children of the projected content. Set `descendants: true` to search nested descendants:

```typescript
// Only direct projected MenuItem instances
readonly items = contentChildren(MenuItemComponent);

// All MenuItem instances, including nested ones
readonly allItems = contentChildren(MenuItemComponent, { descendants: true });
```

`viewChildren()` always searches all descendants in the component's view — there is no `descendants` option for view queries.

## Implementation

### viewChild() — Querying a Single View Element

```typescript
// libs/shared/ui-components/src/lib/chart-host/chart-host.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  viewChild,
  ElementRef,
  effect,
  input,
  afterNextRender,
} from '@angular/core';

@Component({
  selector: 'mfe-chart-host',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="chart-container">
      <canvas #canvas></canvas>
    </div>
  `,
  styles: `
    .chart-container { width: 100%; height: 300px; }
    canvas { width: 100%; height: 100%; }
  `,
})
export class ChartHostComponent {
  readonly data = input.required<number[]>();

  /** Signal query — resolves after view init, updates if DOM changes */
  readonly canvasRef = viewChild.required<ElementRef<HTMLCanvasElement>>('canvas');

  constructor() {
    afterNextRender(() => {
      this.renderChart(this.canvasRef().nativeElement, this.data());
    });

    effect(() => {
      const data = this.data();
      const canvas = this.canvasRef();
      // Both signals tracked — effect re-runs when either changes
      this.renderChart(canvas.nativeElement, data);
    });
  }

  private renderChart(canvas: HTMLCanvasElement, data: number[]): void {
    const ctx = canvas.getContext('2d');
    if (!ctx) return;
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    // ... chart rendering logic
  }
}
```

`viewChild.required('canvas')` returns `Signal<ElementRef<HTMLCanvasElement>>` — no `undefined` because the canvas is always in the template.

### viewChildren() — Querying Multiple View Elements

```typescript
// libs/shared/ui-components/src/lib/step-wizard/step-wizard.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  viewChildren,
  computed,
  signal,
} from '@angular/core';
import { StepComponent } from './step.component';

@Component({
  selector: 'mfe-step-wizard',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [StepComponent],
  template: `
    <div class="wizard">
      <mfe-step label="Account" #step />
      <mfe-step label="Bot config" #step />
      <mfe-step label="Review" #step />
    </div>
    <div class="controls">
      <button (click)="prev()" [disabled]="isFirst()">Back</button>
      <button (click)="next()" [disabled]="isLast()">Next</button>
    </div>
  `,
})
export class StepWizardComponent {
  /** Signal array of all StepComponent instances in the view */
  readonly steps = viewChildren(StepComponent);

  readonly activeIndex = signal(0);

  readonly isFirst = computed(() => this.activeIndex() === 0);
  readonly isLast = computed(() => this.activeIndex() === this.steps().length - 1);

  readonly activeStep = computed(() => this.steps()[this.activeIndex()]);

  next(): void {
    if (!this.isLast()) {
      this.activeIndex.update((i) => i + 1);
    }
  }

  prev(): void {
    if (!this.isFirst()) {
      this.activeIndex.update((i) => i - 1);
    }
  }
}
```

`viewChildren(StepComponent)` returns `Signal<readonly StepComponent[]>`. The array updates reactively if steps are added or removed via `@if` or `@for`.

### contentChild() — Querying Projected Content

```typescript
// libs/shared/ui-components/src/lib/expandable-panel/expandable-panel.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  contentChild,
  TemplateRef,
  signal,
  computed,
} from '@angular/core';

@Component({
  selector: 'mfe-expandable-panel',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="panel-header" (click)="toggle()">
      <ng-content select="[panelTitle]" />
      <span class="icon">{{ expanded() ? '−' : '+' }}</span>
    </div>
    @if (expanded()) {
      <div class="panel-body">
        @if (bodyTemplate(); as tpl) {
          <ng-container [ngTemplateOutlet]="tpl" />
        } @else {
          <ng-content />
        }
      </div>
    }
  `,
})
export class ExpandablePanelComponent {
  /**
   * Optional content query — looks for an ng-template with #panelBody
   * projected by the parent. Falls back to default ng-content if not found.
   */
  readonly bodyTemplate = contentChild<TemplateRef<unknown>>('panelBody', {
    read: TemplateRef,
  });

  readonly expanded = signal(false);

  readonly hasCustomBody = computed(() => this.bodyTemplate() !== undefined);

  toggle(): void {
    this.expanded.update((v) => !v);
  }
}
```

Usage by a parent:

```html
<mfe-expandable-panel>
  <span panelTitle>Bot Settings</span>
  <ng-template #panelBody>
    <mfe-bot-config-form [botId]="activeBotId()" />
  </ng-template>
</mfe-expandable-panel>
```

### contentChildren() — Querying Multiple Projected Elements

```typescript
// libs/shared/ui-components/src/lib/tab-group/tab-group.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  contentChildren,
  computed,
  signal,
} from '@angular/core';
import { TabComponent } from './tab.component';

@Component({
  selector: 'mfe-tab-group',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="tab-headers" role="tablist">
      @for (tab of tabs(); track tab.label()) {
        <button
          role="tab"
          [attr.aria-selected]="tab === activeTab()"
          [class.active]="tab === activeTab()"
          (click)="selectTab(tab)">
          {{ tab.label() }}
        </button>
      }
    </div>
    <div class="tab-body" role="tabpanel">
      <ng-content />
    </div>
  `,
})
export class TabGroupComponent {
  /** All projected TabComponent instances */
  readonly tabs = contentChildren(TabComponent);

  readonly activeIndex = signal(0);

  readonly activeTab = computed(() => this.tabs()[this.activeIndex()]);

  selectTab(tab: TabComponent): void {
    const index = this.tabs().indexOf(tab);
    if (index >= 0) {
      this.activeIndex.set(index);
    }
  }
}
```

```typescript
// libs/shared/ui-components/src/lib/tab-group/tab.component.ts
import { Component, ChangeDetectionStrategy, input } from '@angular/core';

@Component({
  selector: 'mfe-tab',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<ng-content />`,
  styles: `:host { display: block; }`,
})
export class TabComponent {
  readonly label = input.required<string>();
}
```

Usage:

```html
<mfe-tab-group>
  <mfe-tab label="Overview">Overview content</mfe-tab>
  <mfe-tab label="Analytics">Analytics content</mfe-tab>
  <mfe-tab label="Settings">Settings content</mfe-tab>
</mfe-tab-group>
```

`contentChildren(TabComponent)` returns a signal array of all projected `<mfe-tab>` instances. When a parent conditionally adds or removes tabs, the signal updates.

## NX Monorepo Integration

Signal queries are a core Angular API — no NX-specific configuration is needed. They integrate naturally with the library architecture:

```
libs/shared/ui-components/
├── src/
│   ├── lib/
│   │   ├── chart-host/
│   │   │   ├── chart-host.component.ts       ← viewChild.required()
│   │   │   └── chart-host.component.spec.ts
│   │   ├── expandable-panel/
│   │   │   ├── expandable-panel.component.ts  ← contentChild()
│   │   │   └── expandable-panel.component.spec.ts
│   │   ├── tab-group/
│   │   │   ├── tab-group.component.ts         ← contentChildren()
│   │   │   ├── tab.component.ts
│   │   │   └── tab-group.component.spec.ts
│   │   └── step-wizard/
│   │       ├── step-wizard.component.ts       ← viewChildren()
│   │       └── step.component.ts
│   └── index.ts
├── project.json
└── package.json
```

Generate components:

```bash
nx g @nx/angular:component expandable-panel \
  --project=shared-ui-components \
  --path=libs/shared/ui-components/src/lib/expandable-panel \
  --changeDetection=OnPush

nx g @nx/angular:component tab-group \
  --project=shared-ui-components \
  --path=libs/shared/ui-components/src/lib/tab-group \
  --changeDetection=OnPush
```

Automated migration from decorator-based queries:

```bash
nx g @angular/core:signal-queries-migration --path=libs/shared/ui-components
```

This converts `@ViewChild`, `@ViewChildren`, `@ContentChild`, and `@ContentChildren` to their signal equivalents and updates all references to call the signal function.

## Multi-Brand Considerations

Signal queries enable brand-aware compound components where the shell projects brand-specific content:

```typescript
// In a remote or shell template:
<mfe-expandable-panel>
  <span panelTitle [style.color]="brandColor()">
    {{ panelTitle() }}
  </span>
  <ng-template #panelBody>
    <div [attr.data-brand]="brand().id">
      <!-- Brand-specific panel content -->
    </div>
  </ng-template>
</mfe-expandable-panel>
```

The `ExpandablePanelComponent` uses `contentChild('panelBody', { read: TemplateRef })` to find the projected template. The template itself contains brand-specific styling driven by the brand signal. The panel component does not know about brands — it finds and renders whatever template the parent projects.

For WideBot, the projected content uses `#ff5200` and `0.625rem` radius. For Hulul, `#3434ff` and `0.75rem`. For AQL, `#9900ff` and `0.875rem`. The compound component pattern keeps brand logic in the consuming component while the shared component handles structure and interaction.

**Tab groups with brand-scoped content** — each tab body can render brand-specific dashboards. The `contentChildren(TabComponent)` query tracks all tabs regardless of which brand is active, and the tab group applies `--color-primary` from CSS custom properties to the active tab indicator.

## Common Pitfalls

**1. Reading a signal query before the view initialises**

Signal queries return `undefined` until the view renders. Reading a non-required query in the constructor or a field initialiser fails:

```typescript
// Wrong — canvasRef is undefined during construction
readonly canvasRef = viewChild<ElementRef>('canvas');
readonly ctx = this.canvasRef()?.nativeElement.getContext('2d'); // Always undefined

// Correct — use computed() or effect() which re-evaluate after view init
readonly canvasRef = viewChild<ElementRef>('canvas');
readonly hasCanvas = computed(() => this.canvasRef() !== undefined);

constructor() {
  effect(() => {
    const ref = this.canvasRef();
    if (!ref) return;
    // Safe to use — the effect runs after the view resolves the query
  });
}
```

**2. Using `viewChild.required()` on conditionally rendered elements**

If the target is inside an `@if`, it may not exist when Angular resolves the query:

```typescript
// Wrong — throws if showChart is false
readonly chartRef = viewChild.required(ChartComponent);

// Template:
// @if (showChart()) { <app-chart /> }

// Correct — use optional query
readonly chartRef = viewChild(ChartComponent);
// Then check: if (this.chartRef()) { ... }
```

Reserve `.required()` for elements that are always present in the template.

**3. Expecting `contentChildren()` to find deeply nested content by default**

`contentChildren()` searches only direct projected children by default:

```html
<!-- Parent template -->
<mfe-menu>
  <div class="group">
    <mfe-menu-item label="Edit" />   <!-- NOT found by default — nested inside div -->
  </div>
  <mfe-menu-item label="Delete" />   <!-- Found — direct child -->
</mfe-menu>
```

```typescript
// Wrong — misses nested items
readonly items = contentChildren(MenuItemComponent);
// items() returns [DeleteMenuItem] — the Edit item inside <div> is missed

// Correct — search descendants
readonly items = contentChildren(MenuItemComponent, { descendants: true });
// items() returns [EditMenuItem, DeleteMenuItem]
```

**4. Mutating state in child components through queries**

Reading a child component via `viewChild()` and calling methods that change its state creates tight coupling and risks `ExpressionChangedAfterItHasBeenChecked` errors:

```typescript
// Wrong — parent directly mutates child state
readonly child = viewChild(ChildComponent);

ngAfterViewInit(): void {  // Also wrong: using lifecycle hook instead of effect
  this.child()?.setActive(true);
}

// Correct — pass state through inputs
// <mfe-child [active]="isActive()" />
```

Use inputs and outputs for parent-child communication. Signal queries are for reading references (e.g. to focus an element or read dimensions), not for imperative state management.

**5. Not updating template references after migration**

The automated migration converts `@ViewChild('el') el!: ElementRef` to `readonly el = viewChild<ElementRef>('el')`, but templates and TypeScript code that referenced `this.el` must now call `this.el()`. Missing the parentheses causes a build error:

```typescript
// Before migration
this.el.nativeElement.focus();

// After migration — must call signal
this.el()?.nativeElement.focus();
```

## Advanced Patterns

### Dynamic Component Loading with viewChild and ViewContainerRef

```typescript
// libs/shared/util-dynamic-render/src/lib/widget-host.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  viewChild,
  ViewContainerRef,
  input,
  effect,
  Type,
} from '@angular/core';

@Component({
  selector: 'mfe-widget-host',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<ng-container #outlet />`,
})
export class WidgetHostComponent {
  private readonly outlet = viewChild.required('outlet', { read: ViewContainerRef });

  readonly widgetType = input.required<Type<unknown>>();

  constructor() {
    effect(() => {
      const vcr = this.outlet();
      const type = this.widgetType();
      vcr.clear();
      vcr.createComponent(type);
    });
  }
}
```

When `widgetType` changes, the effect clears the previous component and creates a new one. The `viewChild.required()` with `{ read: ViewContainerRef }` gives access to the container for dynamic component creation.

### Combining contentChildren with computed for Derived Query State

```typescript
import {
  Component,
  ChangeDetectionStrategy,
  contentChildren,
  computed,
} from '@angular/core';

@Component({
  selector: 'mfe-accordion',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<ng-content />`,
})
export class AccordionComponent {
  readonly panels = contentChildren(ExpandablePanelComponent);

  readonly expandedCount = computed(
    () => this.panels().filter((p) => p.expanded()).length
  );

  readonly allCollapsed = computed(() => this.expandedCount() === 0);

  collapseAll(): void {
    for (const panel of this.panels()) {
      panel.expanded.set(false);
    }
  }
}
```

The `panels` signal updates when panels are added or removed. `expandedCount` and `allCollapsed` are computed from the query result — fully reactive, no lifecycle hooks.

### Using read: ElementRef for Third-Party Library Integration

When a third-party library needs a native DOM element, use `read: ElementRef` on a component query:

```typescript
import {
  Component,
  ChangeDetectionStrategy,
  viewChild,
  ElementRef,
  afterNextRender,
} from '@angular/core';
import { MapComponent } from '@mfe/shared/ui-map';

@Component({
  selector: 'mfe-map-page',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [MapComponent],
  template: `<mfe-map #map />`,
})
export class MapPageComponent {
  /** Get the native element, not the component instance */
  private readonly mapEl = viewChild.required('map', { read: ElementRef });

  constructor() {
    afterNextRender(() => {
      const el = this.mapEl().nativeElement;
      // Pass native element to a third-party map library
      initializeMap(el);
    });
  }
}
```

## Testing

```typescript
// libs/shared/ui-components/src/lib/tab-group/tab-group.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { Component } from '@angular/core';
import { describe, it, expect, beforeEach } from 'vitest';
import { TabGroupComponent } from './tab-group.component';
import { TabComponent } from './tab.component';

@Component({
  imports: [TabGroupComponent, TabComponent],
  template: `
    <mfe-tab-group>
      <mfe-tab label="First">Content 1</mfe-tab>
      <mfe-tab label="Second">Content 2</mfe-tab>
      <mfe-tab label="Third">Content 3</mfe-tab>
    </mfe-tab-group>
  `,
})
class TestHostComponent {}

describe('TabGroupComponent', () => {
  let fixture: ComponentFixture<TestHostComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [TestHostComponent],
    }).compileComponents();

    fixture = TestBed.createComponent(TestHostComponent);
    fixture.detectChanges();
  });

  it('finds all projected tabs via contentChildren', () => {
    const tabGroup = fixture.debugElement.children[0].componentInstance as TabGroupComponent;
    expect(tabGroup.tabs().length).toBe(3);
  });

  it('first tab is active by default', () => {
    const tabGroup = fixture.debugElement.children[0].componentInstance as TabGroupComponent;
    expect(tabGroup.activeTab()?.label()).toBe('First');
  });

  it('renders tab headers', () => {
    const buttons = fixture.nativeElement.querySelectorAll('[role="tab"]');
    expect(buttons.length).toBe(3);
    expect(buttons[0].textContent.trim()).toBe('First');
    expect(buttons[1].textContent.trim()).toBe('Second');
  });

  it('switches active tab on click', () => {
    const buttons = fixture.nativeElement.querySelectorAll('[role="tab"]');
    buttons[1].click();
    fixture.detectChanges();

    const tabGroup = fixture.debugElement.children[0].componentInstance as TabGroupComponent;
    expect(tabGroup.activeTab()?.label()).toBe('Second');
    expect(buttons[1].getAttribute('aria-selected')).toBe('true');
  });
});
```

Run:

```bash
nx test shared-ui-components
```

## Related Topics

- [27. input(), output(), model()](./027-input-output-model.md) — signal-based inputs and outputs used alongside signal queries
- [25. signal(), computed(), effect()](./025-signal-computed-effect.md) — reactive primitives that signal queries integrate with
- [32. @defer](./032-defer-lazy-rendering.md) — deferred blocks affect query resolution since elements load lazily
- [24. Standalone components](./024-standalone-components.md) — the component model where signal queries are declared
- [31. @if, @for, @switch, @empty](./031-built-in-control-flow.md) — control flow that conditionally renders query targets
