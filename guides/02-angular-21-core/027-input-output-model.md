# 27. `input()`, `output()`, `model()` — Signal-Based Component API

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

`input()`, `output()`, and `model()` are the signal-based replacements for the `@Input()`, `@Output()`, and two-way binding decorators. They return signal-backed primitives — `InputSignal`, `OutputEmitterRef`, and `ModelSignal` — that integrate with Angular's reactivity system. Input values are read as signals, eliminating `ngOnChanges`. Output events are emitted through a typed ref, removing `EventEmitter`. Model signals enable two-way binding without `[(ngModel)]`. In an MFE workspace where shared UI components cross library boundaries, the explicit signal-based API makes component contracts clearer and change detection more predictable.

## Core Concepts

### `input()` — Read-Only Signal Input

The `input()` function declares a component input that exposes the bound value as a read-only `InputSignal<T>`. You read the value by calling the signal: `this.label()`. Angular tracks the read, so templates and `computed()` expressions automatically update when the parent passes a new value.

```typescript
import { input } from '@angular/core';

// Optional input with default value — type inferred as InputSignal<number>
readonly value = input(0);

// Optional input without default — type is InputSignal<number | undefined>
readonly count = input<number>();

// Required input — build-time error if parent does not bind it
readonly label = input.required<string>();
```

Key properties:
- **Read-only** — you cannot call `.set()` or `.update()` on an `InputSignal`. The parent controls the value.
- **Replaces `ngOnChanges`** — use `computed()` or `effect()` to react to input changes instead of lifecycle hooks.
- **Static declaration** — inputs are declared as class fields, not added dynamically.
- **Type-safe** — `input.required<T>()` excludes `undefined` from the type. `input<T>()` without a default includes `undefined`.

### `output()` — Typed Event Emitter

The `output()` function declares a component output that returns an `OutputEmitterRef<T>`. It replaces `@Output() event = new EventEmitter<T>()`:

```typescript
import { output } from '@angular/core';

readonly deleted = output<string>(); // OutputEmitterRef<string>

onDelete(id: string): void {
  this.deleted.emit(id);
}
```

`OutputEmitterRef` has one method: `emit(value)`. It is not an observable, not a signal — it is a typed emitter. The parent binds to it with `(deleted)="handleDelete($event)"`.

Key properties:
- **No `EventEmitter`** — `output()` does not use `EventEmitter`, which was an RxJS `Subject` under the hood. The new API is lighter.
- **RxJS interop** — convert an observable to an output with `outputFromObservable()`, or convert an output to an observable with `outputToObservable()`.
- **Alias support** — `output({ alias: 'onDeleted' })` renames the output in templates.

### `model()` — Writable Two-Way Binding Signal

The `model()` function creates a `ModelSignal<T>` — a writable signal exposed as both an input and an output. When the component writes to the model signal, Angular propagates the change back to the parent through an automatically generated `<name>Change` output:

```typescript
import { model } from '@angular/core';

// Creates both a [checked] input and a (checkedChange) output
readonly checked = model(false);

toggle(): void {
  this.checked.update((v) => !v);
  // Parent receives the new value via (checkedChange) or [(checked)]
}
```

The parent uses banana-in-a-box syntax: `<my-toggle [(checked)]="isEnabled" />`.

Key properties:
- **Writable** — unlike `input()`, you can call `.set()` and `.update()` on a `ModelSignal`.
- **Automatic output** — Angular creates `<name>Change` output. For `model()` named `value`, the output is `valueChange`.
- **Best for form controls** — date pickers, toggles, sliders, and other controls that modify a value based on user interaction.
- **`model.required<T>()`** — works like `input.required()` but writable.

### When to Use Each

| API | Use case | Writable? | Creates output? |
|-----|----------|-----------|-----------------|
| `input()` | Data flows down from parent | No | No |
| `input.required()` | Mandatory data from parent | No | No |
| `output()` | Events flow up to parent | N/A | Yes (explicit) |
| `model()` | Two-way binding | Yes | Yes (automatic `<name>Change`) |
| `model.required()` | Mandatory two-way binding | Yes | Yes (automatic `<name>Change`) |

### Input Transforms

Inputs accept a `transform` function that converts the incoming value before storing it:

```typescript
import { input, booleanAttribute, numberAttribute } from '@angular/core';

// Transform string attribute to boolean (presence = true)
readonly disabled = input(false, { transform: booleanAttribute });

// Transform string attribute to number
readonly tabIndex = input(0, { transform: numberAttribute });

// Custom transform
readonly widthPx = input('', { transform: (value: number) => `${value}px` });
```

`booleanAttribute` and `numberAttribute` are built-in transforms that handle HTML attribute coercion. Use them instead of manual parsing.

### Input and Output Aliases

Rename the template-facing name without changing the TypeScript property:

```typescript
readonly value = input(0, { alias: 'sliderValue' });
readonly deleted = output<string>({ alias: 'onDeleted' });
readonly checked = model(false, { alias: 'isChecked' });
```

Template: `<my-slider [sliderValue]="50" (onDeleted)="handle($event)" [(isChecked)]="flag" />`

## Implementation

### Building a Reusable Toggle Component

```typescript
// libs/shared/ui-components/src/lib/toggle/toggle.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  model,
  input,
  output,
  computed,
} from '@angular/core';

@Component({
  selector: 'mfe-toggle',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <button
      type="button"
      role="switch"
      [attr.aria-checked]="checked()"
      [attr.aria-label]="label()"
      [disabled]="disabled()"
      [class.toggle--active]="checked()"
      (click)="toggle()">
      <span class="toggle__track">
        <span class="toggle__thumb"></span>
      </span>
      @if (label()) {
        <span class="toggle__label">{{ label() }}</span>
      }
    </button>
  `,
  styles: `
    :host { display: inline-flex; }
    .toggle--active .toggle__thumb {
      transform: translateX(1.25rem);
    }
    .toggle__track {
      width: 2.75rem;
      height: 1.5rem;
      border-radius: var(--radius-sm);
      background: var(--color-surface-variant);
      position: relative;
      transition: background 150ms;
    }
    .toggle--active .toggle__track {
      background: var(--color-primary);
    }
    .toggle__thumb {
      width: 1.25rem;
      height: 1.25rem;
      border-radius: 50%;
      background: white;
      position: absolute;
      top: 0.125rem;
      left: 0.125rem;
      transition: transform 150ms;
    }
  `,
})
export class ToggleComponent {
  /** Two-way binding: parent uses [(checked)]="value" */
  readonly checked = model(false);

  /** Optional label for accessibility */
  readonly label = input<string>();

  /** Optional disabled state */
  readonly disabled = input(false);

  /** Event emitted after toggling */
  readonly toggled = output<boolean>();

  toggle(): void {
    if (this.disabled()) return;
    this.checked.update((v) => !v);
    this.toggled.emit(this.checked());
  }
}
```

### Consuming the Toggle in a Parent Component

```typescript
// apps/remote-settings/src/app/notification-settings/notification-settings.component.ts
import { Component, ChangeDetectionStrategy, signal } from '@angular/core';
import { ToggleComponent } from '@mfe/shared/ui-components';

@Component({
  selector: 'mfe-notification-settings',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [ToggleComponent],
  template: `
    <div class="settings-group">
      <mfe-toggle
        [(checked)]="emailEnabled"
        label="Email notifications"
        (toggled)="onToggle('email', $event)" />

      <mfe-toggle
        [(checked)]="pushEnabled"
        label="Push notifications"
        (toggled)="onToggle('push', $event)" />

      <mfe-toggle
        [checked]="smsEnabled()"
        [disabled]="true"
        label="SMS notifications (coming soon)" />
    </div>
  `,
})
export class NotificationSettingsComponent {
  readonly emailEnabled = signal(true);
  readonly pushEnabled = signal(false);
  readonly smsEnabled = signal(false);

  onToggle(channel: string, enabled: boolean): void {
    console.log(`${channel} notifications: ${enabled}`);
  }
}
```

The parent uses `[(checked)]` for two-way binding with `emailEnabled` and `pushEnabled`. For `smsEnabled`, it uses one-way `[checked]` with `[disabled]`.

### Data Table with Required Inputs and Outputs

```typescript
// libs/shared/ui-components/src/lib/data-table/data-table.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  input,
  output,
  computed,
} from '@angular/core';

export interface Column<T> {
  key: keyof T & string;
  header: string;
  sortable?: boolean;
}

@Component({
  selector: 'mfe-data-table',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <table>
      <thead>
        <tr>
          @for (col of columns(); track col.key) {
            <th
              [class.sortable]="col.sortable"
              (click)="col.sortable && sortBy(col.key)">
              {{ col.header }}
            </th>
          }
        </tr>
      </thead>
      <tbody>
        @for (row of rows(); track trackByFn()(row)) {
          <tr (click)="rowClicked.emit(row)">
            @for (col of columns(); track col.key) {
              <td>{{ row[col.key] }}</td>
            }
          </tr>
        } @empty {
          <tr>
            <td [attr.colspan]="columns().length">{{ emptyMessage() }}</td>
          </tr>
        }
      </tbody>
    </table>
  `,
})
export class DataTableComponent<T extends Record<string, unknown>> {
  /** Required: column definitions */
  readonly columns = input.required<Column<T>[]>();

  /** Required: row data */
  readonly rows = input.required<T[]>();

  /** Required: track function for @for */
  readonly trackByFn = input.required<(row: T) => unknown>();

  /** Optional: message when no rows */
  readonly emptyMessage = input('No data available');

  /** Output: row click event */
  readonly rowClicked = output<T>();

  /** Output: sort event */
  readonly sorted = output<string>();

  readonly rowCount = computed(() => this.rows().length);

  sortBy(key: string): void {
    this.sorted.emit(key);
  }
}
```

### Converting Outputs to Observables

For cases where you need RxJS interoperability:

```typescript
// libs/shared/feature-search/src/lib/search-bar.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  output,
  model,
  inject,
  DestroyRef,
} from '@angular/core';
import { outputToObservable } from '@angular/core/rxjs-interop';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { debounceTime, distinctUntilChanged } from 'rxjs';

@Component({
  selector: 'mfe-search-bar',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <input
      type="search"
      [value]="query()"
      (input)="onInput($event)"
      placeholder="Search bots..." />
  `,
})
export class SearchBarComponent {
  private readonly destroyRef = inject(DestroyRef);

  readonly query = model('');
  readonly searched = output<string>();

  constructor() {
    // Convert the model's change events to an observable for debouncing
    outputToObservable(this.query)
      .pipe(
        debounceTime(300),
        distinctUntilChanged(),
        takeUntilDestroyed(this.destroyRef)
      )
      .subscribe((term) => {
        this.searched.emit(term);
      });
  }

  onInput(event: Event): void {
    const value = (event.target as HTMLInputElement).value;
    this.query.set(value);
  }
}
```

## NX Monorepo Integration

NX generators create components with signal-based APIs by default in Angular 21:

```bash
# Generate a component — uses input(), output() by default
nx g @nx/angular:component toggle \
  --project=shared-ui-components \
  --path=libs/shared/ui-components/src/lib/toggle \
  --changeDetection=OnPush

# Generate a component with explicit input/output in a feature library
nx g @nx/angular:component bot-card \
  --project=analytics-feature-dashboard \
  --path=libs/analytics/feature-dashboard/src/lib/bot-card \
  --changeDetection=OnPush
```

Library structure for shared components:

```
libs/shared/ui-components/
├── src/
│   ├── lib/
│   │   ├── toggle/
│   │   │   ├── toggle.component.ts       ← model(), input(), output()
│   │   │   └── toggle.component.spec.ts
│   │   ├── data-table/
│   │   │   ├── data-table.component.ts   ← input.required(), output()
│   │   │   └── data-table.component.spec.ts
│   │   └── search-bar/
│   │       ├── search-bar.component.ts   ← model(), outputToObservable()
│   │       └── search-bar.component.spec.ts
│   └── index.ts
├── project.json
└── package.json
```

Export components from the barrel:

```typescript
// libs/shared/ui-components/src/index.ts
export { ToggleComponent } from './lib/toggle/toggle.component';
export { DataTableComponent, Column } from './lib/data-table/data-table.component';
export { SearchBarComponent } from './lib/search-bar/search-bar.component';
```

Automated migration from `@Input()` / `@Output()` decorators:

```bash
# Migrate inputs to signal inputs
nx g @angular/core:signal-input-migration --path=libs/shared/ui-components

# Migrate outputs to output()
nx g @angular/core:output-migration --path=libs/shared/ui-components

# Migrate queries to signal queries
nx g @angular/core:signal-queries-migration --path=libs/shared/ui-components
```

## Multi-Brand Considerations

Signal-based inputs enable brand-aware components without lifecycle hooks:

```typescript
// libs/shared/ui-components/src/lib/brand-card/brand-card.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  input,
  computed,
  inject,
} from '@angular/core';
import { BRAND_TOKEN } from '@mfe/shared/types';

@Component({
  selector: 'mfe-brand-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div
      class="card"
      [style.border-radius]="radius()"
      [style.border-color]="borderColor()">
      <h3>{{ title() }}</h3>
      <ng-content />
    </div>
  `,
  styles: `
    .card {
      border: 2px solid;
      padding: 1rem;
    }
  `,
})
export class BrandCardComponent {
  private readonly brand = inject(BRAND_TOKEN);

  readonly title = input.required<string>();
  readonly elevated = input(false);

  /** Derived from brand signal — no ngOnChanges needed */
  readonly radius = computed(() => this.brand().borderRadius);

  /** Border color adapts per brand */
  readonly borderColor = computed(() =>
    this.elevated() ? this.brand().primaryColor : 'var(--color-border)'
  );
}
```

For WideBot, `radius()` returns `0.625rem` and `borderColor()` returns `#ff5200` when elevated. For Hulul, `0.75rem` and `#3434ff`. For AQL, `0.875rem` and `#9900ff`. The component reads brand via `inject()` and combines it with the `elevated` input in a `computed()` — no imperative logic, no `OnChanges`.

## Common Pitfalls

**1. Calling `input()` or `output()` outside property initializers**

Signal inputs and outputs must be declared as class field initialisers. They cannot be created inside constructors, methods, or conditional blocks:

```typescript
// Wrong — runtime error
@Component({/*...*/})
export class MyComponent {
  value: InputSignal<number>;

  constructor() {
    this.value = input(0); // Error: input() must be in a field initializer
  }
}

// Correct
@Component({/*...*/})
export class MyComponent {
  readonly value = input(0);
}
```

**2. Trying to `.set()` an `InputSignal`**

`input()` returns a read-only signal. Attempting to write to it is a type error:

```typescript
readonly count = input(0);

increment(): void {
  this.count.set(this.count() + 1); // TypeScript error: set does not exist on InputSignal
}
```

If you need the component to modify the value, use `model()` instead. If the value is purely derived, use `computed()`.

**3. Forgetting that `model()` auto-creates an output**

When you declare `checked = model(false)`, Angular creates both a `[checked]` input and a `(checkedChange)` output. Developers sometimes also declare a separate output:

```typescript
// Wrong — duplicate output
readonly checked = model(false);
readonly checkedChange = output<boolean>(); // Conflicts with model's auto-generated output

// Correct — model() handles the output
readonly checked = model(false);
// Use a differently named output for additional events
readonly toggled = output<boolean>();
```

**4. Using `model()` when one-way `input()` is sufficient**

`model()` enables child-to-parent data flow. If the component never writes to the value, use `input()` — it has a simpler contract and prevents accidental writes:

```typescript
// Wrong — model used for display-only data
readonly userName = model('');  // Component never calls userName.set()

// Correct — read-only input
readonly userName = input('');
```

Reserve `model()` for components that genuinely modify the value: form controls, toggles, sliders, colour pickers.

**5. Not using `input.required()` for mandatory props in shared libraries**

Optional inputs default to `undefined`, which can cause runtime errors in consuming remotes:

```typescript
// Wrong — botId is always needed but silently undefined if parent forgets it
readonly botId = input<string>();  // InputSignal<string | undefined>

// Correct — build-time error if parent doesn't bind botId
readonly botId = input.required<string>();  // InputSignal<string>
```

In an MFE workspace, shared components cross library boundaries. `input.required()` catches missing bindings at compile time rather than at runtime in a remote.

## Advanced Patterns

### Computed Derived from Multiple Inputs

Replace `ngOnChanges` with `computed()` that reads input signals:

```typescript
import { Component, ChangeDetectionStrategy, input, computed } from '@angular/core';

@Component({
  selector: 'mfe-price-display',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <span class="price">{{ formattedPrice() }}</span>
    @if (hasDiscount()) {
      <span class="discount">-{{ discountPercent() }}%</span>
    }
  `,
})
export class PriceDisplayComponent {
  readonly price = input.required<number>();
  readonly originalPrice = input<number>();
  readonly currency = input('USD');

  readonly hasDiscount = computed(
    () => this.originalPrice() !== undefined && this.originalPrice()! > this.price()
  );

  readonly discountPercent = computed(() => {
    const original = this.originalPrice();
    if (!original) return 0;
    return Math.round(((original - this.price()) / original) * 100);
  });

  readonly formattedPrice = computed(() => {
    return new Intl.NumberFormat('en', {
      style: 'currency',
      currency: this.currency(),
    }).format(this.price());
  });
}
```

Every computation is declarative. When any input changes, only the affected computeds re-evaluate.

### Generic Components with Signal Inputs

Signal inputs work with generics through TypeScript inference:

```typescript
import { Component, ChangeDetectionStrategy, input, output } from '@angular/core';

@Component({
  selector: 'mfe-select',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <select (change)="onSelect($event)">
      @for (option of options(); track trackBy()(option)) {
        <option [value]="labelFn()(option)">
          {{ labelFn()(option) }}
        </option>
      }
    </select>
  `,
})
export class SelectComponent<T> {
  readonly options = input.required<T[]>();
  readonly labelFn = input.required<(item: T) => string>();
  readonly trackBy = input.required<(item: T) => unknown>();
  readonly selected = output<T>();

  onSelect(event: Event): void {
    const index = (event.target as HTMLSelectElement).selectedIndex;
    const item = this.options()[index];
    if (item) this.selected.emit(item);
  }
}
```

### Model Signal with Validation Feedback

A form control that uses `model()` for the value and `output()` for validation events:

```typescript
import {
  Component,
  ChangeDetectionStrategy,
  model,
  input,
  output,
  computed,
} from '@angular/core';

@Component({
  selector: 'mfe-text-field',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <label>
      {{ label() }}
      <input
        [type]="type()"
        [value]="value()"
        [attr.aria-invalid]="hasError()"
        (input)="onInput($event)" />
    </label>
    @if (hasError()) {
      <p class="error" role="alert">{{ errorMessage() }}</p>
    }
  `,
})
export class TextFieldComponent {
  readonly label = input.required<string>();
  readonly type = input<'text' | 'email' | 'password'>('text');
  readonly value = model('');
  readonly minLength = input(0);
  readonly maxLength = input(Infinity);
  readonly validationChanged = output<boolean>();

  readonly hasError = computed(() => {
    const v = this.value();
    return v.length < this.minLength() || v.length > this.maxLength();
  });

  readonly errorMessage = computed(() => {
    const v = this.value();
    if (v.length < this.minLength()) {
      return `Minimum ${this.minLength()} characters required`;
    }
    if (v.length > this.maxLength()) {
      return `Maximum ${this.maxLength()} characters exceeded`;
    }
    return '';
  });

  onInput(event: Event): void {
    const val = (event.target as HTMLInputElement).value;
    this.value.set(val);
    this.validationChanged.emit(!this.hasError());
  }
}
```

## Testing

```typescript
// libs/shared/ui-components/src/lib/toggle/toggle.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { Component, signal } from '@angular/core';
import { describe, it, expect, beforeEach, vi } from 'vitest';
import { ToggleComponent } from './toggle.component';

@Component({
  imports: [ToggleComponent],
  template: `
    <mfe-toggle
      [(checked)]="checked"
      [label]="'Test toggle'"
      [disabled]="disabled()"
      (toggled)="onToggled($event)" />
  `,
})
class TestHostComponent {
  checked = signal(false);
  disabled = signal(false);
  onToggled = vi.fn();
}

describe('ToggleComponent', () => {
  let fixture: ComponentFixture<TestHostComponent>;
  let host: TestHostComponent;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [TestHostComponent],
    }).compileComponents();

    fixture = TestBed.createComponent(TestHostComponent);
    host = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('renders with initial unchecked state', () => {
    const button = fixture.nativeElement.querySelector('button');
    expect(button.getAttribute('aria-checked')).toBe('false');
  });

  it('toggles checked state on click', () => {
    const button = fixture.nativeElement.querySelector('button');
    button.click();
    fixture.detectChanges();

    expect(button.getAttribute('aria-checked')).toBe('true');
    expect(host.checked()).toBe(true); // Two-way binding propagated
  });

  it('emits toggled output', () => {
    const button = fixture.nativeElement.querySelector('button');
    button.click();
    fixture.detectChanges();

    expect(host.onToggled).toHaveBeenCalledWith(true);
  });

  it('does not toggle when disabled', () => {
    host.disabled.set(true);
    fixture.detectChanges();

    const button = fixture.nativeElement.querySelector('button');
    button.click();
    fixture.detectChanges();

    expect(host.checked()).toBe(false);
    expect(host.onToggled).not.toHaveBeenCalled();
  });

  it('reflects parent signal changes', () => {
    host.checked.set(true);
    fixture.detectChanges();

    const button = fixture.nativeElement.querySelector('button');
    expect(button.getAttribute('aria-checked')).toBe('true');
  });
});
```

Run:

```bash
nx test shared-ui-components
```

## Related Topics

- [25. signal(), computed(), effect()](./025-signal-computed-effect.md) — the underlying reactive primitives that `input()`, `output()`, and `model()` build on
- [28. viewChild(), viewChildren(), contentChild(), contentChildren()](./028-viewchild-viewchildren-contentchild-contentchildren.md) — signal-based queries for DOM and component references
- [29. linkedSignal()](./029-linkedsignal.md) — derived writable signal useful alongside `input()` for resettable state
- [24. Standalone components](./024-standalone-components.md) — the component model where signal inputs and outputs are declared
- [31. @if, @for, @switch, @empty](./031-built-in-control-flow.md) — built-in control flow used in templates alongside signal inputs
