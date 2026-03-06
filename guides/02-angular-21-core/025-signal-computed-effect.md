# 25. `signal()`, `computed()`, `effect()` — Reactive Primitives

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

Signals are Angular's synchronous reactivity primitive. A `signal()` wraps a value and notifies consumers when it changes. A `computed()` derives a read-only value from other signals. An `effect()` runs a side-effect function whenever its tracked signals change. Together they replace most uses of RxJS `BehaviorSubject` for component and service state, providing glitch-free updates, automatic dependency tracking, and direct integration with Angular's change detection — especially in zoneless applications.

## Core Concepts

### What a Signal Is

A signal is a getter function that wraps a value. You read the value by calling the signal: `count()`. Calling it inside a reactive context — a template, a `computed()`, or an `effect()` — registers the signal as a dependency. When the signal's value changes, Angular knows which consumers need to re-evaluate.

Signals differ from observables in three ways. First, signals are synchronous: they always have a current value, unlike observables which may be empty or pending. Second, signals use pull-based evaluation: consumers read the value when they need it, rather than receiving pushed notifications. Third, signals integrate directly with Angular's change detection: reading a signal in a template marks the component for check when the signal changes, without `async` pipes or manual `markForCheck()`.

### Writable Signals

`signal()` creates a `WritableSignal<T>`. It has three mutation methods:

- **`set(value)`** — replaces the value entirely
- **`update(fn)`** — computes the new value from the previous one: `count.update(v => v + 1)`
- **`asReadonly()`** — returns a `Signal<T>` (read-only view) that reflects changes but prevents external mutation

The pattern for service state is: store a private `WritableSignal`, expose a public `Signal` via `asReadonly()`.

### Computed Signals

`computed()` creates a read-only signal whose value is derived from other signals:

```typescript
const price = signal(100);
const quantity = signal(2);
const total = computed(() => price() * quantity());
```

Computed signals are **lazy** — the derivation function does not run until the computed is first read. They are **memoized** — subsequent reads return the cached value until a dependency changes. They are **glitch-free** — Angular ensures that a computed never returns a stale intermediate value during a batch of signal updates.

Dependencies are tracked dynamically. If a `computed()` reads signal A in one evaluation and signal B in the next (because of a conditional), it only depends on whichever signals it actually read in the most recent evaluation.

### Effects

`effect()` runs a callback whenever its tracked signals change. Unlike `computed()`, an effect does not produce a value — it performs a side effect: logging, writing to `localStorage`, updating a third-party DOM library, or making an API call.

Effects run **asynchronously** during change detection. They run at least once. When their dependencies change, Angular schedules a re-run before the next change detection cycle completes.

Effects are the most commonly misused signal API. The Angular team explicitly states: prefer `computed()` for derived values, `linkedSignal()` for resettable derived state, and `effect()` only for syncing signal state to non-signal APIs. Writing to signals inside effects risks circular updates and `ExpressionChangedAfterItHasBeenChecked` errors.

### Reactive Contexts

A reactive context is a runtime scope where Angular tracks signal reads. These contexts exist in:

- `computed()` derivation functions
- `effect()` callbacks
- `linkedSignal()` computation functions
- `resource()` parameter and loader functions
- Component templates (including host bindings)
- `afterRenderEffect()` callbacks

Signal reads outside a reactive context still return the value but do not create dependencies. This is fine for one-time reads in constructors or event handlers.

### Equality Checking

By default, signals use `Object.is()` for equality. If you `set()` a signal to a value equal to its current value, consumers are not notified. You can override this with a custom `equal` function:

```typescript
const data = signal(['a', 'b'], { equal: (a, b) => JSON.stringify(a) === JSON.stringify(b) });
```

This is important for objects and arrays where referential equality changes on every mutation even if the logical value is the same.

### Signals and OnPush / Zoneless

Reading a signal in an `OnPush` component's template automatically marks the component for check when the signal changes. In zoneless mode (`provideZonelessChangeDetection()`), signals are the primary mechanism for triggering change detection — there is no Zone.js to intercept async operations. Components that use signals render correctly without Zone.js.

## Implementation

### Creating and Using Writable Signals

```typescript
// libs/shared/data-access-brand/src/lib/brand.service.ts
import { Injectable, signal, computed, Signal, WritableSignal } from '@angular/core';

export interface Brand {
  id: 'widebot' | 'hulul' | 'aql';
  name: string;
  primaryColor: string;
  borderRadius: string;
}

const BRANDS: Record<string, Brand> = {
  'widebot.com': { id: 'widebot', name: 'WideBot', primaryColor: '#ff5200', borderRadius: '0.625rem' },
  'hulul.com': { id: 'hulul', name: 'Hulul', primaryColor: '#3434ff', borderRadius: '0.75rem' },
  'aql.com': { id: 'aql', name: 'AQL', primaryColor: '#9900ff', borderRadius: '0.875rem' },
};

@Injectable({ providedIn: 'root' })
export class BrandService {
  private readonly _brand: WritableSignal<Brand> = signal(this.resolveBrand());

  /** Public read-only signal — consumers cannot mutate brand state */
  readonly brand: Signal<Brand> = this._brand.asReadonly();

  /** Derived signals */
  readonly brandName = computed(() => this._brand().name);
  readonly primaryColor = computed(() => this._brand().primaryColor);
  readonly isRtl = computed(() => false); // extend with locale logic

  private resolveBrand(): Brand {
    const hostname = window.location.hostname;
    return BRANDS[hostname] ?? BRANDS['widebot.com'];
  }
}
```

Key patterns:
- `_brand` is private and writable
- `brand` is public and read-only via `asReadonly()`
- `brandName` and `primaryColor` are `computed()` — they update automatically when `_brand` changes
- No subscriptions, no teardown, no `BehaviorSubject`

### Computed Signals for Derived State

```typescript
// libs/shared/feature-bot-list/src/lib/bot-list.store.ts
import { Injectable, signal, computed } from '@angular/core';

export interface Bot {
  id: string;
  name: string;
  status: 'active' | 'paused' | 'archived';
  createdAt: Date;
}

@Injectable({ providedIn: 'root' })
export class BotListStore {
  private readonly _bots = signal<Bot[]>([]);
  private readonly _filter = signal<'all' | 'active' | 'paused' | 'archived'>('all');
  private readonly _searchTerm = signal('');

  readonly bots = this._bots.asReadonly();
  readonly filter = this._filter.asReadonly();
  readonly searchTerm = this._searchTerm.asReadonly();

  /** Computed: filters + search applied */
  readonly filteredBots = computed(() => {
    let result = this._bots();

    const f = this._filter();
    if (f !== 'all') {
      result = result.filter((bot) => bot.status === f);
    }

    const term = this._searchTerm().toLowerCase();
    if (term) {
      result = result.filter((bot) =>
        bot.name.toLowerCase().includes(term)
      );
    }

    return result;
  });

  /** Computed: count derived from filtered list */
  readonly filteredCount = computed(() => this.filteredBots().length);

  /** Computed: summary sentence */
  readonly summary = computed(() => {
    const total = this._bots().length;
    const filtered = this.filteredCount();
    return filtered === total
      ? `${total} bots`
      : `${filtered} of ${total} bots`;
  });

  setBots(bots: Bot[]): void {
    this._bots.set(bots);
  }

  setFilter(filter: 'all' | 'active' | 'paused' | 'archived'): void {
    this._filter.set(filter);
  }

  setSearchTerm(term: string): void {
    this._searchTerm.set(term);
  }
}
```

`filteredBots` depends on `_bots`, `_filter`, and `_searchTerm`. It only re-evaluates when one of those changes. `filteredCount` depends on `filteredBots` — it re-evaluates only when the filtered array changes. `summary` depends on both `_bots` and `filteredCount`. The signal graph ensures no redundant computation.

### Effects for Side Effects

```typescript
// libs/shared/util-persistence/src/lib/theme-persistence.service.ts
import { Injectable, effect, inject } from '@angular/core';
import { BrandService } from '@mfe/shared/data-access-brand';

@Injectable({ providedIn: 'root' })
export class ThemePersistenceService {
  private readonly brandService = inject(BrandService);

  constructor() {
    effect(() => {
      const brand = this.brandService.brand();
      document.documentElement.setAttribute('data-brand', brand.id);
      document.documentElement.style.setProperty('--color-primary', brand.primaryColor);
      document.documentElement.style.setProperty('--radius-sm', brand.borderRadius);
    });
  }
}
```

This effect syncs signal state (the current brand) to the DOM — a non-signal API. Every time the brand signal changes, the DOM attributes update. This is an appropriate use of `effect()` because there is no way to "compute" a DOM mutation.

### Effects with Cleanup

```typescript
// libs/shared/util-websocket/src/lib/websocket.service.ts
import { Injectable, signal, effect } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class WebSocketService {
  private readonly _endpoint = signal<string | null>(null);
  readonly connected = signal(false);

  constructor() {
    effect((onCleanup) => {
      const url = this._endpoint();
      if (!url) return;

      const ws = new WebSocket(url);
      ws.onopen = () => this.connected.set(true);
      ws.onclose = () => this.connected.set(false);

      onCleanup(() => {
        ws.close();
        this.connected.set(false);
      });
    });
  }

  connect(endpoint: string): void {
    this._endpoint.set(endpoint);
  }

  disconnect(): void {
    this._endpoint.set(null);
  }
}
```

The `onCleanup` callback runs before every re-execution and when the effect is destroyed. It closes the previous WebSocket connection before opening a new one.

### Reading Signals Without Tracking

Use `untracked()` to read a signal inside a reactive context without registering it as a dependency:

```typescript
import { effect, untracked, signal } from '@angular/core';

const user = signal('Alice');
const counter = signal(0);

effect(() => {
  // Only user() is tracked — changes to counter do NOT re-run this effect
  console.log(`User: ${user()}, counter: ${untracked(counter)}`);
});
```

This is covered in depth in topic 26.

### Effect Outside an Injection Context

Effects created outside a constructor require an `Injector`:

```typescript
import { Component, inject, Injector, effect, signal } from '@angular/core';

@Component({
  selector: 'mfe-chart',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<canvas #canvas></canvas>`,
})
export class ChartComponent {
  private readonly injector = inject(Injector);
  private readonly data = signal<number[]>([]);

  initChart(): void {
    effect(
      () => {
        const values = this.data();
        this.renderChart(values);
      },
      { injector: this.injector }
    );
  }

  private renderChart(values: number[]): void {
    // canvas rendering logic
  }
}
```

## NX Monorepo Integration

Signals are plain TypeScript — no special NX configuration is needed. The patterns integrate with the library architecture:

```
libs/
├── shared/
│   ├── data-access-brand/          ← BrandService with signal state
│   │   ├── src/
│   │   │   ├── lib/
│   │   │   │   └── brand.service.ts
│   │   │   └── index.ts
│   │   └── project.json
│   ├── util-persistence/           ← ThemePersistenceService with effect()
│   │   ├── src/
│   │   │   ├── lib/
│   │   │   │   └── theme-persistence.service.ts
│   │   │   └── index.ts
│   │   └── project.json
│   └── types/                      ← Brand interface, InjectionTokens
│       ├── src/
│       │   ├── lib/
│       │   │   └── brand.model.ts
│       │   └── index.ts
│       └── project.json
```

Generate a data-access library for signal-based state:

```bash
nx g @nx/angular:library shared-data-access-brand \
  --directory=libs/shared/data-access-brand \
  --tags="scope:shared,type:data-access" \
  --skipModule
```

The `--skipModule` flag prevents generating an NgModule — the library exports services and tokens directly from `index.ts`.

Signal-based services are exported like any other:

```typescript
// libs/shared/data-access-brand/src/index.ts
export { BrandService } from './lib/brand.service';
```

Consumers in any app or library import via the path alias:

```typescript
import { BrandService } from '@mfe/shared/data-access-brand';
```

## Multi-Brand Considerations

Signals are the recommended mechanism for brand state in the MFE platform:

**Brand signal in the shell** — the shell resolves the brand synchronously from `window.location.hostname` and stores it in a `WritableSignal<Brand>`. This signal is provided via `BRAND_TOKEN` to all components in the DI tree, including those in Module Federation remotes.

**Computed brand properties** — derived properties like `primaryColor`, `borderRadius`, and `fontScale` are `computed()` signals. Components read them without subscribing:

```typescript
import { Component, ChangeDetectionStrategy, computed, inject } from '@angular/core';
import { BRAND_TOKEN } from '@mfe/shared/types';

@Component({
  selector: 'mfe-brand-indicator',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div
      class="indicator"
      [style.background]="color()"
      [style.border-radius]="radius()">
      {{ name() }}
    </div>
  `,
})
export class BrandIndicatorComponent {
  private readonly brand = inject(BRAND_TOKEN);
  readonly name = computed(() => this.brand().name);
  readonly color = computed(() => this.brand().primaryColor);
  readonly radius = computed(() => this.brand().borderRadius);
}
```

For WideBot (`#ff5200`, `0.625rem`), Hulul (`#3434ff`, `0.75rem`), and AQL (`#9900ff`, `0.875rem`), the same component renders correctly — no conditional logic, no switch statements, just signal-driven property bindings.

**Effect for brand-to-DOM sync** — the `ThemePersistenceService` (shown in Implementation) uses `effect()` to set `data-brand` and CSS custom properties on the document root. This runs once at startup and again if the brand changes dynamically (e.g. during testing or preview mode).

## Common Pitfalls

**1. Writing to signals inside `effect()` without understanding the consequences**

Setting a signal inside an effect that also reads it creates an infinite loop:

```typescript
// Wrong — reads and writes the same signal
const count = signal(0);
effect(() => {
  count.set(count() + 1); // Infinite loop: read triggers re-run, write triggers change
});
```

Angular prevents direct signal writes inside effects by default. If you need to write, use `untracked()` for the read or restructure as a `computed()`:

```typescript
// Correct — derived value, no side effect
const count = signal(0);
const doubled = computed(() => count() * 2);
```

**2. Using `effect()` as a replacement for `computed()`**

Developers coming from RxJS use effects to "react" to changes and push derived values into another signal:

```typescript
// Wrong — manually copying derived state
const firstName = signal('John');
const lastName = signal('Doe');
const fullName = signal('');

effect(() => {
  fullName.set(`${firstName()} ${lastName()}`);
});

// Correct — let computed derive it
const fullName = computed(() => `${firstName()} ${lastName()}`);
```

The `computed()` version is simpler, synchronous, memoized, and cannot cause circular updates.

**3. Reading signals after an `await` in an effect**

Signal reads after an `await` are not tracked because the reactive context is synchronous:

```typescript
// Wrong — theme() is not tracked after await
effect(async () => {
  const data = await fetchData();
  console.log(theme()); // This read is NOT tracked
});

// Correct — read signals before any await
effect(async () => {
  const currentTheme = theme(); // Tracked
  const data = await fetchData();
  console.log(currentTheme);
});
```

**4. Creating effects in loops or conditional branches**

Each `effect()` call creates a new effect instance. Creating effects dynamically leads to memory leaks:

```typescript
// Wrong — creates a new effect on every button click
onClick(): void {
  effect(() => {
    console.log(this.count());
  });
}

// Correct — create the effect once in the constructor
constructor() {
  effect(() => {
    console.log(this.count());
  });
}
```

Effects created in constructors are tied to the component's lifecycle and destroyed automatically.

**5. Using `signal()` for values that should be `computed()`**

Storing a value in a `WritableSignal` and manually updating it whenever its dependencies change defeats the purpose of the signal graph:

```typescript
// Wrong — manually syncing derived state
const items = signal<Item[]>([]);
const count = signal(0);

// Somewhere else in the code:
items.set(newItems);
count.set(newItems.length); // Easy to forget this line

// Correct — let the graph handle it
const items = signal<Item[]>([]);
const count = computed(() => items().length);
```

## Advanced Patterns

### Signal-Based Service State with Immutable Updates

For complex state objects, use `update()` with spread operators to maintain immutability and trigger change detection:

```typescript
// libs/shared/data-access-bot/src/lib/bot-editor.store.ts
import { Injectable, signal, computed } from '@angular/core';

interface BotEditorState {
  bot: Bot | null;
  dirty: boolean;
  saving: boolean;
  errors: string[];
}

const INITIAL_STATE: BotEditorState = {
  bot: null,
  dirty: false,
  saving: false,
  errors: [],
};

@Injectable()
export class BotEditorStore {
  private readonly state = signal<BotEditorState>(INITIAL_STATE);

  readonly bot = computed(() => this.state().bot);
  readonly dirty = computed(() => this.state().dirty);
  readonly saving = computed(() => this.state().saving);
  readonly errors = computed(() => this.state().errors);
  readonly canSave = computed(() => this.dirty() && !this.saving() && this.errors().length === 0);

  loadBot(bot: Bot): void {
    this.state.set({ ...INITIAL_STATE, bot });
  }

  updateBotName(name: string): void {
    this.state.update((s) => ({
      ...s,
      bot: s.bot ? { ...s.bot, name } : null,
      dirty: true,
    }));
  }

  startSaving(): void {
    this.state.update((s) => ({ ...s, saving: true, errors: [] }));
  }

  savingComplete(): void {
    this.state.update((s) => ({ ...s, saving: false, dirty: false }));
  }

  savingFailed(errors: string[]): void {
    this.state.update((s) => ({ ...s, saving: false, errors }));
  }
}
```

This pattern — a single state signal with computed selectors — mirrors Redux-style state management without any library. Each mutation returns a new object, triggering re-evaluation of all computed signals that read the changed properties.

### Combining Signals with RxJS at Boundaries

Signals handle synchronous state. For HTTP calls and WebSocket streams, use RxJS at the boundary and convert to signals:

```typescript
import { Injectable, signal, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { toSignal } from '@angular/core/rxjs-interop';
import { interval, switchMap } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class LiveMetricsService {
  private readonly http = inject(HttpClient);

  /** Observable stream converted to a signal */
  readonly metrics = toSignal(
    interval(5000).pipe(
      switchMap(() => this.http.get<Metrics>('/api/metrics'))
    ),
    { initialValue: null }
  );

  /** Pure signal state — no RxJS needed */
  private readonly _selectedMetric = signal<string>('cpu');
  readonly selectedMetric = this._selectedMetric.asReadonly();

  selectMetric(name: string): void {
    this._selectedMetric.set(name);
  }
}
```

`toSignal()` bridges RxJS observables into the signal graph. The resulting signal updates whenever the observable emits. Use this at service boundaries; within components, prefer reading signals directly.

### Custom Equality for Deep Objects

When signals hold objects fetched from an API, every fetch creates a new reference even if the data is identical. Custom equality prevents unnecessary re-renders:

```typescript
import { signal } from '@angular/core';

interface DashboardConfig {
  layout: string;
  widgets: string[];
  refreshRate: number;
}

const dashboardConfig = signal<DashboardConfig>(
  { layout: 'grid', widgets: ['chart', 'table'], refreshRate: 30 },
  {
    equal: (a, b) =>
      a.layout === b.layout &&
      a.refreshRate === b.refreshRate &&
      a.widgets.length === b.widgets.length &&
      a.widgets.every((w, i) => w === b.widgets[i]),
  }
);
```

## Testing

```typescript
// libs/shared/data-access-brand/src/lib/brand.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { describe, it, expect, beforeEach } from 'vitest';
import { BrandService } from './brand.service';

describe('BrandService', () => {
  let service: BrandService;

  beforeEach(() => {
    service = TestBed.inject(BrandService);
  });

  it('exposes the brand as a read-only signal', () => {
    const brand = service.brand();
    expect(brand).toBeDefined();
    expect(brand.id).toBeTruthy();
  });

  it('brandName is a computed derived from brand', () => {
    expect(service.brandName()).toBe(service.brand().name);
  });

  it('brand signal is read-only (no set method)', () => {
    // TypeScript prevents this at compile time, but verify at runtime
    expect('set' in service.brand).toBe(false);
  });
});
```

```typescript
// libs/shared/feature-bot-list/src/lib/bot-list.store.spec.ts
import { TestBed } from '@angular/core/testing';
import { describe, it, expect, beforeEach } from 'vitest';
import { BotListStore, Bot } from './bot-list.store';

describe('BotListStore', () => {
  let store: BotListStore;

  const mockBots: Bot[] = [
    { id: '1', name: 'Support Bot', status: 'active', createdAt: new Date() },
    { id: '2', name: 'Sales Bot', status: 'paused', createdAt: new Date() },
    { id: '3', name: 'HR Bot', status: 'active', createdAt: new Date() },
  ];

  beforeEach(() => {
    store = TestBed.inject(BotListStore);
    store.setBots(mockBots);
  });

  it('filteredBots returns all bots when filter is "all"', () => {
    expect(store.filteredBots()).toHaveLength(3);
  });

  it('filteredBots filters by status', () => {
    store.setFilter('active');
    expect(store.filteredBots()).toHaveLength(2);
    expect(store.filteredBots().every((b) => b.status === 'active')).toBe(true);
  });

  it('filteredBots filters by search term', () => {
    store.setSearchTerm('support');
    expect(store.filteredBots()).toHaveLength(1);
    expect(store.filteredBots()[0].name).toBe('Support Bot');
  });

  it('summary reflects filtered count', () => {
    store.setFilter('paused');
    expect(store.summary()).toBe('1 of 3 bots');
  });

  it('computed signals update when source signals change', () => {
    expect(store.filteredCount()).toBe(3);
    store.setFilter('active');
    expect(store.filteredCount()).toBe(2);
  });
});
```

Run:

```bash
nx test shared-feature-bot-list
nx test shared-data-access-brand
```

## Related Topics

- [26. untracked()](./026-untracked.md) — escaping signal tracking inside computeds and effects
- [27. input(), output(), model()](./027-input-output-model.md) — signal-based component API built on the same primitives
- [29. linkedSignal()](./029-linkedsignal.md) — derived writable signal that resets on source change
- [30. resource(), rxResource(), httpResource()](./030-resource-rxresource-httpresource.md) — async data loading integrated with signals
- [24. Standalone components](./024-standalone-components.md) — the component model that signals power
