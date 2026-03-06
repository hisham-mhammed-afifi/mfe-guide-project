# 29. `linkedSignal()` — Derived Writable Signal That Resets on Source Change

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

`linkedSignal()` creates a writable signal whose value is derived from a computation — like `computed()` — but can also be overridden manually with `.set()` and `.update()`. When the source signal changes, the computation re-runs and resets the value, discarding any manual override. This solves the "resettable derived state" pattern that previously required an `effect()` writing to a separate signal. In MFE applications where a remote's UI state (selected tab, page number, form field) must reset when a parent-controlled signal (active bot, selected category) changes, `linkedSignal()` expresses the relationship declaratively.

## Core Concepts

### The Problem linkedSignal Solves

Consider a pagination component. The current page depends on which dataset is loaded. When the dataset changes, the page should reset to 0. But the user can also manually change the page by clicking "Next".

Before `linkedSignal()`, this required an effect:

```typescript
// Before linkedSignal — effect-based reset (avoid this pattern)
const datasetId = signal('bots');
const page = signal(0);

effect(() => {
  datasetId(); // track the source
  page.set(0); // reset on change — signal write inside effect
});
```

This works but has drawbacks: writing to signals inside effects is discouraged, the dependency between `page` and `datasetId` is implicit, and the effect runs asynchronously.

`linkedSignal()` expresses the same relationship declaratively:

```typescript
const datasetId = signal('bots');
const page = linkedSignal(() => 0); // resets to 0 when any dependency changes
// But since there's no dependency read here, use the source form:
const page = linkedSignal({ source: datasetId, computation: () => 0 });
```

Now `page` is a writable signal that resets to `0` whenever `datasetId` changes. Between resets, the user can call `page.set(3)` to navigate to page 3.

### Two Forms

**Shorthand form** — pass a computation function directly. The signal resets whenever any signal read inside the computation changes:

```typescript
const selectedOption = linkedSignal(() => shippingOptions()[0]);
```

**Full form** — specify `source` and `computation` separately. The computation receives the new source value and an optional `previous` object:

```typescript
const selectedOption = linkedSignal({
  source: shippingOptions,
  computation: (newOptions, previous) => {
    // Try to preserve the previous selection if it still exists
    const prev = previous?.value;
    return newOptions.find((o) => o.id === prev?.id) ?? newOptions[0];
  },
});
```

The full form is more explicit about which signal triggers the reset and gives access to previous state.

### The `previous` Object

In the full form, the `computation` function receives two arguments:

1. The new value of the `source` signal
2. A `previous` object with:
   - `previous.source` — the previous value of the source signal
   - `previous.value` — the previous value of the linkedSignal itself (including manual overrides)

This enables patterns where the reset is conditional — for example, preserving a user's selection if it still exists in the new options list.

### WritableSignal Capabilities

`linkedSignal()` returns a `WritableSignal<T>`. You can call:

- `.set(value)` — replace the value, overriding the computation
- `.update(fn)` — compute a new value from the current one
- `.asReadonly()` — expose a read-only view

Manual overrides persist until the source signal changes, at which point the computation runs again and resets the value.

### When to Use linkedSignal vs computed vs effect

| Scenario | Use |
|----------|-----|
| Value is entirely derived, never manually changed | `computed()` |
| Value is derived but can be overridden by user, resets on source change | `linkedSignal()` |
| Need to sync signal state to a non-signal API (DOM, localStorage) | `effect()` |

The Angular team's guidance: prefer `computed()` for read-only derivations, `linkedSignal()` for writable derivations, and `effect()` only for side effects against non-reactive APIs. If you find yourself writing to a signal inside an `effect()` to "reset" it, that is almost always a `linkedSignal()` use case.

### Custom Equality

Like `signal()` and `computed()`, `linkedSignal()` supports a custom `equal` function:

```typescript
const editCopy = linkedSignal(() => activeUser(), {
  equal: (a, b) => a.id === b.id,
});
```

When `activeUser()` changes to a new object with the same `id`, the linkedSignal does not reset — the custom equality prevents unnecessary resets.

## Implementation

### Pagination Reset on Dataset Change

```typescript
// libs/shared/feature-bot-list/src/lib/bot-list.store.ts
import { Injectable, signal, computed, linkedSignal } from '@angular/core';

export interface Bot {
  id: string;
  name: string;
  status: 'active' | 'paused' | 'archived';
}

@Injectable()
export class BotListStore {
  /** Source signals */
  private readonly _bots = signal<Bot[]>([]);
  private readonly _filter = signal<'all' | 'active' | 'paused' | 'archived'>('all');
  private readonly _pageSize = signal(10);

  /** Computed: filtered list */
  readonly filteredBots = computed(() => {
    const f = this._filter();
    return f === 'all'
      ? this._bots()
      : this._bots().filter((b) => b.status === f);
  });

  /** linkedSignal: page resets to 0 when filter or bots change */
  readonly currentPage = linkedSignal({
    source: this.filteredBots,
    computation: () => 0,
  });

  /** Computed: current page slice */
  readonly pageSlice = computed(() => {
    const start = this.currentPage() * this._pageSize();
    return this.filteredBots().slice(start, start + this._pageSize());
  });

  readonly totalPages = computed(() =>
    Math.ceil(this.filteredBots().length / this._pageSize())
  );

  /** User navigates pages — manual override until filter changes */
  goToPage(page: number): void {
    this.currentPage.set(page);
  }

  nextPage(): void {
    this.currentPage.update((p) => Math.min(p + 1, this.totalPages() - 1));
  }

  prevPage(): void {
    this.currentPage.update((p) => Math.max(p - 1, 0));
  }

  setBots(bots: Bot[]): void {
    this._bots.set(bots);
  }

  setFilter(filter: 'all' | 'active' | 'paused' | 'archived'): void {
    this._filter.set(filter);
  }
}
```

When `_filter` changes, `filteredBots` recomputes, which triggers `currentPage` to reset to `0`. Between filter changes, the user can freely navigate with `goToPage()`, `nextPage()`, and `prevPage()`.

### Preserving Selection When Options Update

```typescript
// libs/shared/feature-settings/src/lib/shipping-picker.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  input,
  linkedSignal,
  computed,
} from '@angular/core';

export interface ShippingMethod {
  id: string;
  label: string;
  price: number;
}

@Component({
  selector: 'mfe-shipping-picker',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <fieldset>
      <legend>Shipping method</legend>
      @for (option of options(); track option.id) {
        <label>
          <input
            type="radio"
            [name]="'shipping'"
            [value]="option.id"
            [checked]="option.id === selected().id"
            (change)="select(option)" />
          {{ option.label }} — {{ option.price | currency }}
        </label>
      }
    </fieldset>
  `,
})
export class ShippingPickerComponent {
  readonly options = input.required<ShippingMethod[]>();

  /**
   * linkedSignal: defaults to first option, resets when options change.
   * If the previously selected option still exists in the new list, preserve it.
   */
  readonly selected = linkedSignal({
    source: this.options,
    computation: (newOptions, previous) => {
      const prevId = previous?.value?.id;
      return newOptions.find((o) => o.id === prevId) ?? newOptions[0];
    },
  });

  readonly selectedPrice = computed(() => this.selected().price);

  select(option: ShippingMethod): void {
    this.selected.set(option);
  }
}
```

### Form Field Reset on Entity Change

```typescript
// libs/analytics/feature-dashboard/src/lib/bot-editor.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  input,
  linkedSignal,
  output,
  computed,
} from '@angular/core';

interface Bot {
  id: string;
  name: string;
  description: string;
}

@Component({
  selector: 'mfe-bot-editor',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <form (ngSubmit)="save()">
      <label>
        Name
        <input
          [value]="editName()"
          (input)="editName.set(asValue($event))" />
      </label>
      <label>
        Description
        <input
          [value]="editDescription()"
          (input)="editDescription.set(asValue($event))" />
      </label>
      <button type="submit" [disabled]="!isDirty()">Save</button>
    </form>
  `,
})
export class BotEditorComponent {
  /** When a new bot is selected, form fields reset to that bot's values */
  readonly bot = input.required<Bot>();

  readonly editName = linkedSignal(() => this.bot().name);
  readonly editDescription = linkedSignal(() => this.bot().description);

  readonly isDirty = computed(
    () =>
      this.editName() !== this.bot().name ||
      this.editDescription() !== this.bot().description
  );

  readonly saved = output<{ name: string; description: string }>();

  save(): void {
    this.saved.emit({
      name: this.editName(),
      description: this.editDescription(),
    });
  }

  asValue(event: Event): string {
    return (event.target as HTMLInputElement).value;
  }
}
```

`editName` and `editDescription` reset to the bot's values whenever the `bot` input changes (e.g. when the user selects a different bot in a list). Between bot changes, the user can type freely. `isDirty` tracks whether the form has been modified.

### Tab Selection Reset with Previous Value Access

```typescript
// libs/shared/ui-components/src/lib/category-tabs/category-tabs.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  input,
  linkedSignal,
  output,
} from '@angular/core';

interface Category {
  id: string;
  label: string;
}

@Component({
  selector: 'mfe-category-tabs',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @for (cat of categories(); track cat.id) {
      <button
        [class.active]="cat.id === activeId()"
        (click)="select(cat.id)">
        {{ cat.label }}
      </button>
    }
  `,
})
export class CategoryTabsComponent {
  readonly categories = input.required<Category[]>();

  /** Reset to first category when list changes, preserve if still available */
  readonly activeId = linkedSignal<Category[], string>({
    source: this.categories,
    computation: (cats, previous) => {
      if (previous && cats.some((c) => c.id === previous.value)) {
        return previous.value;
      }
      return cats[0]?.id ?? '';
    },
  });

  readonly selected = output<string>();

  select(id: string): void {
    this.activeId.set(id);
    this.selected.emit(id);
  }
}
```

## NX Monorepo Integration

`linkedSignal()` is a core Angular API. It fits naturally in the NX library architecture:

```
libs/
├── shared/
│   ├── feature-bot-list/
│   │   ├── src/lib/
│   │   │   ├── bot-list.store.ts          ← linkedSignal for pagination
│   │   │   └── bot-list.component.ts
│   │   └── project.json
│   └── ui-components/
│       ├── src/lib/
│       │   ├── shipping-picker/
│       │   │   └── shipping-picker.component.ts  ← linkedSignal for selection
│       │   └── category-tabs/
│       │       └── category-tabs.component.ts     ← linkedSignal for active tab
│       └── project.json
├── analytics/
│   └── feature-dashboard/
│       ├── src/lib/
│       │   └── bot-editor.component.ts    ← linkedSignal for form reset
│       └── project.json
```

Generate a feature library:

```bash
nx g @nx/angular:library analytics-feature-dashboard \
  --directory=libs/analytics/feature-dashboard \
  --tags="scope:analytics,type:feature" \
  --skipModule
```

## Multi-Brand Considerations

`linkedSignal()` is especially useful for brand-dependent UI state that resets on brand change:

```typescript
import { Injectable, linkedSignal, inject, computed } from '@angular/core';
import { BRAND_TOKEN } from '@mfe/shared/types';

@Injectable({ providedIn: 'root' })
export class ThemeCustomizerStore {
  private readonly brand = inject(BRAND_TOKEN);

  /**
   * User can adjust the border radius within the brand's range,
   * but it resets to the brand default when the brand changes.
   */
  readonly borderRadius = linkedSignal(() => this.brand().borderRadius);

  /**
   * User can toggle compact mode, resets to false on brand change.
   */
  readonly compactMode = linkedSignal(() => false as boolean);

  readonly effectiveBorderRadius = computed(() =>
    this.compactMode() ? '0.25rem' : this.borderRadius()
  );
}
```

For WideBot, `borderRadius` defaults to `0.625rem`. The user can customize it to `1rem`. When the brand switches to Hulul, `borderRadius` resets to `0.75rem`. For AQL, it resets to `0.875rem`. The reset is automatic and declarative — no effect, no subscription, no lifecycle hook.

## Common Pitfalls

**1. Using `linkedSignal()` when `computed()` is sufficient**

If the value is never manually overridden, `computed()` is simpler and communicates intent more clearly:

```typescript
// Wrong — linkedSignal used for a read-only derivation
readonly fullName = linkedSignal(() => `${this.firstName()} ${this.lastName()}`);
// fullName.set() is never called anywhere

// Correct — computed for read-only derived state
readonly fullName = computed(() => `${this.firstName()} ${this.lastName()}`);
```

`linkedSignal()` adds the overhead of writability. Use it only when you actually call `.set()` or `.update()` on the result.

**2. Expecting manual overrides to survive source changes**

The defining behaviour of `linkedSignal()` is that the computation re-runs when the source changes, discarding manual overrides:

```typescript
const category = signal('electronics');
const page = linkedSignal({ source: category, computation: () => 0 });

page.set(5);        // User navigates to page 5
console.log(page()); // 5

category.set('books'); // Source changes
console.log(page()); // 0 — reset by computation, NOT 5
```

If you need manual overrides to persist across source changes, use a plain `signal()` and manage resets explicitly.

**3. Not using the `previous` parameter when selection preservation is needed**

Without accessing `previous`, the linkedSignal always resets to the computation result, even if the current selection is still valid:

```typescript
// Wrong — always resets to first option, even if user's choice still exists
readonly selected = linkedSignal(() => this.options()[0]);

// Correct — preserve selection when possible
readonly selected = linkedSignal({
  source: this.options,
  computation: (newOptions, previous) => {
    const prevId = previous?.value?.id;
    return newOptions.find((o) => o.id === prevId) ?? newOptions[0];
  },
});
```

**4. Reading signals inside the computation that should not trigger resets**

In the shorthand form, every signal read inside the computation becomes a dependency. Reading an unrelated signal causes unwanted resets:

```typescript
// Wrong — reading locale triggers a page reset (unintended)
readonly currentPage = linkedSignal(() => {
  console.log(this.locale()); // Unrelated read — now a dependency
  return 0;
});

// Correct — only depend on the filter signal
readonly currentPage = linkedSignal({
  source: this.filter,
  computation: () => 0,
});
```

Use the full form with explicit `source` to control exactly which signal triggers the reset.

**5. Using `linkedSignal()` inside effects to propagate state**

`linkedSignal()` is a replacement for the "effect that writes to a signal" pattern, not a complement:

```typescript
// Wrong — redundant effect alongside linkedSignal
readonly page = linkedSignal({ source: this.filter, computation: () => 0 });

// This effect is unnecessary — linkedSignal already handles the reset
effect(() => {
  this.filter();
  this.page.set(0);
});

// Correct — just the linkedSignal, no effect
readonly page = linkedSignal({ source: this.filter, computation: () => 0 });
```

## Advanced Patterns

### Chained linkedSignals for Multi-Level Cascading Resets

A common MFE pattern: selecting a tenant resets the bot list, which resets the selected bot, which resets the active conversation:

```typescript
// libs/shared/data-access-navigation/src/lib/navigation.store.ts
import { Injectable, signal, linkedSignal, computed } from '@angular/core';

interface Tenant { id: string; name: string; }
interface Bot { id: string; name: string; tenantId: string; }
interface Conversation { id: string; botId: string; }

@Injectable({ providedIn: 'root' })
export class NavigationStore {
  /** Level 1: tenant — set by route */
  readonly tenant = signal<Tenant | null>(null);

  /** Level 2: available bots — fetched when tenant changes */
  readonly bots = signal<Bot[]>([]);

  /** Level 2: selected bot — resets to first bot when bots list changes */
  readonly selectedBot = linkedSignal<Bot[], Bot | null>({
    source: this.bots,
    computation: (botList, previous) => {
      if (previous?.value && botList.some((b) => b.id === previous.value!.id)) {
        return previous.value;
      }
      return botList[0] ?? null;
    },
  });

  /** Level 3: conversations — fetched when selected bot changes */
  readonly conversations = signal<Conversation[]>([]);

  /** Level 3: selected conversation — resets when conversations change */
  readonly selectedConversation = linkedSignal<Conversation[], Conversation | null>({
    source: this.conversations,
    computation: (convList) => convList[0] ?? null,
  });

  readonly breadcrumb = computed(() => {
    const parts: string[] = [];
    const t = this.tenant();
    if (t) parts.push(t.name);
    const b = this.selectedBot();
    if (b) parts.push(b.name);
    const c = this.selectedConversation();
    if (c) parts.push(c.id);
    return parts.join(' / ');
  });

  selectBot(bot: Bot): void {
    this.selectedBot.set(bot);
  }

  selectConversation(conv: Conversation): void {
    this.selectedConversation.set(conv);
  }
}
```

Each level resets the next: changing tenant → new bots → selectedBot resets → new conversations → selectedConversation resets. Between resets, the user can manually select any bot or conversation.

### linkedSignal with Custom Equality for Object Inputs

When the source is an object that may be recreated with the same logical value (e.g. from an API response), custom equality prevents unnecessary resets:

```typescript
import { linkedSignal, input } from '@angular/core';

interface BotConfig {
  id: string;
  settings: Record<string, unknown>;
}

@Component({/*...*/})
export class ConfigEditorComponent {
  readonly config = input.required<BotConfig>();

  readonly editedSettings = linkedSignal(() => this.config().settings, {
    equal: (a, b) => JSON.stringify(a) === JSON.stringify(b),
  });
}
```

If the parent re-emits a config with identical settings (different reference, same data), the `editedSettings` signal does not reset — the custom equality detects that the value has not changed.

## Testing

```typescript
// libs/shared/feature-bot-list/src/lib/bot-list.store.spec.ts
import { TestBed } from '@angular/core/testing';
import { describe, it, expect, beforeEach } from 'vitest';
import { BotListStore, Bot } from './bot-list.store';

describe('BotListStore', () => {
  let store: BotListStore;

  const mockBots: Bot[] = [
    { id: '1', name: 'Support', status: 'active' },
    { id: '2', name: 'Sales', status: 'active' },
    { id: '3', name: 'HR', status: 'paused' },
    // ... enough bots to span multiple pages
    ...Array.from({ length: 20 }, (_, i) => ({
      id: `${i + 4}`,
      name: `Bot ${i + 4}`,
      status: 'active' as const,
    })),
  ];

  beforeEach(() => {
    TestBed.configureTestingModule({ providers: [BotListStore] });
    store = TestBed.inject(BotListStore);
    store.setBots(mockBots);
  });

  it('starts on page 0', () => {
    expect(store.currentPage()).toBe(0);
  });

  it('allows manual page navigation', () => {
    store.goToPage(2);
    expect(store.currentPage()).toBe(2);
  });

  it('resets page to 0 when filter changes', () => {
    store.goToPage(2);
    expect(store.currentPage()).toBe(2);

    store.setFilter('paused');
    expect(store.currentPage()).toBe(0);
  });

  it('resets page to 0 when bots data changes', () => {
    store.goToPage(1);
    expect(store.currentPage()).toBe(1);

    store.setBots([{ id: '99', name: 'New Bot', status: 'active' }]);
    expect(store.currentPage()).toBe(0);
  });

  it('pageSlice returns correct items for current page', () => {
    const firstPage = store.pageSlice();
    expect(firstPage.length).toBe(10);
    expect(firstPage[0].id).toBe('1');

    store.nextPage();
    const secondPage = store.pageSlice();
    expect(secondPage[0].id).toBe('11');
  });
});
```

Run:

```bash
nx test shared-feature-bot-list
```

## Related Topics

- [25. signal(), computed(), effect()](./025-signal-computed-effect.md) — the core reactive primitives that `linkedSignal()` extends
- [27. input(), output(), model()](./027-input-output-model.md) — signal inputs that commonly serve as sources for `linkedSignal()`
- [26. untracked()](./026-untracked.md) — escaping dependency tracking inside `linkedSignal()` computations
- [30. resource(), rxResource(), httpResource()](./030-resource-rxresource-httpresource.md) — async data loading that can trigger `linkedSignal()` resets
- [35. inject(), DestroyRef, takeUntilDestroyed()](./035-inject-destroyref-takeuntildestroyed.md) — injection context used alongside `linkedSignal()` in services
