# 31. `@if`, `@else if`, `@for` (with `track`), `@switch`, `@empty` — Built-In Control Flow

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

Built-in control flow blocks — `@if`, `@for`, `@switch` — are Angular's native template syntax for conditional rendering, iteration, and branching. They replace the structural directives `*ngIf`, `*ngFor`, and `[ngSwitch]` with a syntax that requires no imports, enforces mandatory `track` expressions for performance, and supports type narrowing through template variable aliasing. In an MFE workspace where shared UI components render dynamic lists of bots, conversations, and analytics data, the built-in control flow produces smaller bundles and faster rendering than directive-based equivalents.

## Core Concepts

### Why Built-In Control Flow

Before Angular 17, conditional and iterative rendering required importing `CommonModule` (or individual directives like `NgIf`, `NgFor`, `NgSwitch`) and using microsyntax: `*ngIf="condition"`, `*ngFor="let item of items; trackBy: trackFn"`. This had three problems:

1. **Implicit imports** — developers forgot to import `CommonModule` and got confusing errors.
2. **Optional `trackBy`** — `*ngFor` worked without a tracking function, silently destroying and recreating DOM nodes on every change.
3. **No type narrowing** — `*ngIf` with `as` worked but could not chain `else if` without nested `ng-template` blocks, making templates unreadable.

Built-in control flow solves all three. The blocks are baked into the Angular compiler — no imports needed. `@for` requires a `track` expression — the compiler refuses to compile without one. `@if` supports `@else if` chains with `as` aliases for type narrowing.

### `@if` / `@else if` / `@else`

`@if` conditionally renders its content when the expression is truthy. You can chain `@else if` and `@else`:

```html
@if (status === 'loading') {
  <mfe-spinner />
} @else if (status === 'error') {
  <mfe-error-banner [message]="errorMessage" />
} @else {
  <mfe-content [data]="data" />
}
```

The expressions are standard TypeScript — any truthy/falsy check works. Angular evaluates them in order and renders the first matching block.

### Template Variable Aliasing with `as`

`@if` supports saving the expression result into a template variable:

```html
@if (userProfile(); as profile) {
  <h2>{{ profile.name }}</h2>
  <p>{{ profile.email }}</p>
}
```

This is useful when the expression is complex or expensive — it evaluates once and the result is available as `profile` inside the block. The `as` alias also serves as a type guard: inside the block, `profile` is non-null.

### `@for` with `track`

`@for` iterates over a collection, rendering its content for each item:

```html
@for (bot of bots(); track bot.id) {
  <mfe-bot-card [bot]="bot" />
} @empty {
  <p>No bots found.</p>
}
```

The `track` expression is **mandatory**. It tells Angular how to identify each item across re-renders. When the collection changes, Angular compares items by their track value to determine which DOM nodes to create, move, or destroy. Without meaningful tracking, Angular falls back to identity tracking, which recreates all DOM nodes when the array reference changes.

### Track Expression Rules

- **Use a unique identifier**: `track bot.id`, `track conversation.uuid`, `track item.key`
- **Use `$index` for static lists**: `track $index` — only when items never reorder or change identity
- **Avoid tracking by object reference**: `track bot` uses the object itself, which fails with immutable data (new reference on every change)

### Implicit Variables in `@for`

Inside an `@for` block, Angular provides contextual variables:

| Variable | Type | Description |
|----------|------|-------------|
| `$index` | `number` | Zero-based position in the collection |
| `$count` | `number` | Total number of items |
| `$first` | `boolean` | True for the first item |
| `$last` | `boolean` | True for the last item |
| `$even` | `boolean` | True for even indices |
| `$odd` | `boolean` | True for odd indices |

These can be aliased with `let`:

```html
@for (item of items(); track item.id; let i = $index, isLast = $last) {
  <div [class.border-bottom]="!isLast">
    {{ i + 1 }}. {{ item.name }}
  </div>
}
```

### `@empty`

The `@empty` block renders when the `@for` collection is empty (length 0). It must appear immediately after the `@for` block's closing brace:

```html
@for (result of searchResults(); track result.id) {
  <mfe-search-result [result]="result" />
} @empty {
  <p class="no-results">No results match your search.</p>
}
```

### `@switch` / `@case` / `@default`

`@switch` compares an expression against `@case` values using strict equality (`===`):

```html
@switch (bot.status) {
  @case ('active') {
    <mfe-status-badge variant="success">Active</mfe-status-badge>
  }
  @case ('paused') {
    <mfe-status-badge variant="warning">Paused</mfe-status-badge>
  }
  @case ('archived') {
    <mfe-status-badge variant="muted">Archived</mfe-status-badge>
  }
  @default {
    <mfe-status-badge variant="neutral">Unknown</mfe-status-badge>
  }
}
```

There is **no fallthrough** — each `@case` is independent. Multiple `@case` labels can share a block by stacking them:

```html
@case ('reviewer')
@case ('editor') {
  <app-editor-dashboard />
}
```

### Exhaustive Type Checking

Adding `@default never;` enables compile-time verification. If the expression is a union type and you add a new variant without a corresponding `@case`, the compiler reports an error:

```html
@switch (permission) {
  @case ('admin') { ... }
  @case ('editor') { ... }
  @case ('viewer') { ... }
  @default never;
}
```

## Implementation

### Bot List with @for, track, and @empty

```typescript
// libs/shared/feature-bot-list/src/lib/bot-list.component.ts
import { Component, ChangeDetectionStrategy, input, output } from '@angular/core';
import { BotCardComponent } from '@mfe/shared/ui-components';

interface Bot {
  id: string;
  name: string;
  status: 'active' | 'paused' | 'archived';
}

@Component({
  selector: 'mfe-bot-list',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [BotCardComponent],
  template: `
    <div class="bot-grid">
      @for (bot of bots(); track bot.id; let i = $index) {
        <mfe-bot-card
          [bot]="bot"
          [index]="i"
          (selected)="botSelected.emit(bot)" />
      } @empty {
        <div class="empty-state">
          <p>No bots found. Create your first bot to get started.</p>
        </div>
      }
    </div>
  `,
  styles: `
    .bot-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 1rem;
    }
    .empty-state {
      grid-column: 1 / -1;
      text-align: center;
      padding: 3rem;
      color: var(--color-on-surface-variant);
    }
  `,
})
export class BotListComponent {
  readonly bots = input.required<Bot[]>();
  readonly botSelected = output<Bot>();
}
```

### Conditional Rendering with @if and as

```typescript
// libs/analytics/feature-dashboard/src/lib/dashboard.component.ts
import { Component, ChangeDetectionStrategy, inject } from '@angular/core';
import { AnalyticsStore } from '@mfe/analytics/data-access';

@Component({
  selector: 'mfe-analytics-dashboard',
  changeDetection: ChangeDetectionStrategy.OnPush,
  providers: [AnalyticsStore],
  template: `
    @if (store.analyticsResource.error(); as err) {
      <div class="error" role="alert">
        <p>Failed to load analytics: {{ err.message }}</p>
        <button (click)="store.analyticsResource.reload()">Retry</button>
      </div>
    } @else if (store.analyticsResource.hasValue()) {
      @if (store.data(); as data) {
        <div class="metrics-grid">
          <mfe-metric label="Conversations" [value]="data.totalConversations" />
          <mfe-metric label="Active Users" [value]="data.activeUsers" />
          <mfe-metric label="Avg Response" [value]="data.avgResponseTime" unit="ms" />
        </div>
      }
    } @else {
      <div class="skeleton-grid" aria-busy="true">
        <mfe-skeleton-card />
        <mfe-skeleton-card />
        <mfe-skeleton-card />
      </div>
    }
  `,
})
export class DashboardComponent {
  readonly store = inject(AnalyticsStore);
}
```

### @switch for Status-Based Rendering

```typescript
// libs/shared/ui-components/src/lib/bot-status/bot-status.component.ts
import { Component, ChangeDetectionStrategy, input } from '@angular/core';

@Component({
  selector: 'mfe-bot-status',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @switch (status()) {
      @case ('active') {
        <span class="status status--active" aria-label="Active">
          <span class="dot"></span> Active
        </span>
      }
      @case ('paused') {
        <span class="status status--paused" aria-label="Paused">
          <span class="dot"></span> Paused
        </span>
      }
      @case ('archived') {
        <span class="status status--archived" aria-label="Archived">
          <span class="dot"></span> Archived
        </span>
      }
    }
  `,
  styles: `
    .status { display: inline-flex; align-items: center; gap: 0.375rem; font-size: 0.875rem; }
    .dot { width: 0.5rem; height: 0.5rem; border-radius: 50%; }
    .status--active .dot { background: #22c55e; }
    .status--paused .dot { background: #f59e0b; }
    .status--archived .dot { background: #94a3b8; }
  `,
})
export class BotStatusComponent {
  readonly status = input.required<'active' | 'paused' | 'archived'>();
}
```

### Nested @for with Track

```typescript
// libs/shared/feature-conversation-list/src/lib/conversation-groups.component.ts
import { Component, ChangeDetectionStrategy, input } from '@angular/core';

interface ConversationGroup {
  date: string;
  conversations: Array<{
    id: string;
    userId: string;
    lastMessage: string;
  }>;
}

@Component({
  selector: 'mfe-conversation-groups',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @for (group of groups(); track group.date) {
      <section class="group">
        <h3 class="group-header">{{ group.date }}</h3>
        @for (conv of group.conversations; track conv.id; let isFirst = $first) {
          <div
            class="conversation"
            [class.conversation--first]="isFirst"
            (click)="onSelect(conv.id)">
            <span class="user">{{ conv.userId }}</span>
            <span class="message">{{ conv.lastMessage }}</span>
          </div>
        } @empty {
          <p class="no-conversations">No conversations for this date.</p>
        }
      </section>
    } @empty {
      <p>No conversation groups found.</p>
    }
  `,
})
export class ConversationGroupsComponent {
  readonly groups = input.required<ConversationGroup[]>();

  onSelect(id: string): void {
    // Navigate or emit
  }
}
```

Each `@for` has its own `track` expression and its own `@empty` block. The outer loop tracks by `group.date`, the inner loop tracks by `conv.id`.

## NX Monorepo Integration

Built-in control flow requires no imports or module configuration — it works in any Angular 21 component. No NX-specific setup is needed.

Migration from directive-based control flow:

```bash
# Migrate all components in a library to built-in control flow
nx g @angular/core:control-flow --path=libs/shared/ui-components

# Migrate the entire workspace
nx g @angular/core:control-flow
```

The migration schematic:
1. Converts `*ngIf` to `@if` / `@else if` / `@else`
2. Converts `*ngFor` to `@for` with automatic `track` inference
3. Converts `[ngSwitch]` / `*ngSwitchCase` / `*ngSwitchDefault` to `@switch` / `@case` / `@default`
4. Removes `CommonModule` imports that are no longer needed

File structure is unchanged — control flow is template syntax, not a library concern:

```
libs/shared/ui-components/
├── src/lib/
│   ├── bot-list/
│   │   └── bot-list.component.ts       ← @for with track, @empty
│   ├── bot-status/
│   │   └── bot-status.component.ts     ← @switch / @case
│   └── dashboard/
│       └── dashboard.component.ts      ← @if / @else if / @else
```

## Multi-Brand Considerations

Control flow blocks work with the brand signal for conditional rendering:

```html
@switch (brand().id) {
  @case ('widebot') {
    <img src="assets/widebot-logo.svg" alt="WideBot" />
  }
  @case ('hulul') {
    <img src="assets/hulul-logo.svg" alt="Hulul" />
  }
  @case ('aql') {
    <img src="assets/aql-logo.svg" alt="AQL" />
  }
}
```

However, prefer CSS custom properties over `@switch` for brand styling. Use `@switch` only for structural differences (different logos, different layout order). For colours (`#ff5200` WideBot, `#3434ff` Hulul, `#9900ff` AQL) and border radius (`0.625rem`, `0.75rem`, `0.875rem`), use `var(--color-primary)` and `var(--radius-sm)` — they resolve at runtime without template branching.

**RTL consideration** — `@for` renders items in source order. For Arabic (RTL) layouts, the visual order is reversed by CSS `direction: rtl` on the container. Do not reverse the array in TypeScript — let CSS handle the visual reordering so screen readers still process content in logical order.

## Common Pitfalls

**1. Using `track $index` on dynamic collections**

`$index` tracking only works for collections that never reorder, insert, or delete items. For dynamic data, it causes Angular to destroy and recreate DOM nodes on every change:

```html
<!-- Wrong — bots can be filtered, reordered, or deleted -->
@for (bot of filteredBots(); track $index) {
  <mfe-bot-card [bot]="bot" />
}

<!-- Correct — use a unique identifier -->
@for (bot of filteredBots(); track bot.id) {
  <mfe-bot-card [bot]="bot" />
}
```

`$index` is appropriate only for truly static arrays (e.g. a fixed list of navigation tabs).

**2. Using object identity for tracking with immutable data**

When data comes from an API, every fetch creates new object references. Tracking by the object itself causes full DOM recreation:

```html
<!-- Wrong — bot is a new object reference on every API response -->
@for (bot of bots(); track bot) {
  <mfe-bot-card [bot]="bot" />
}

<!-- Correct — track by a stable unique property -->
@for (bot of bots(); track bot.id) {
  <mfe-bot-card [bot]="bot" />
}
```

**3. Forgetting `@empty` for user-facing lists**

Lists that can be empty should always show a meaningful message. Forgetting `@empty` results in a blank screen that looks broken:

```html
<!-- Wrong — blank when no results -->
@for (result of searchResults(); track result.id) {
  <mfe-result [result]="result" />
}

<!-- Correct — shows a message when empty -->
@for (result of searchResults(); track result.id) {
  <mfe-result [result]="result" />
} @empty {
  <p>No results match "{{ searchTerm() }}"</p>
}
```

**4. Nesting `@if` when `@switch` is clearer**

Multiple `@if` / `@else if` blocks comparing the same variable should be an `@switch`:

```html
<!-- Verbose — multiple comparisons of the same variable -->
@if (role() === 'admin') {
  <admin-panel />
} @else if (role() === 'editor') {
  <editor-panel />
} @else if (role() === 'viewer') {
  <viewer-panel />
}

<!-- Cleaner — switch with exhaustive checking -->
@switch (role()) {
  @case ('admin') { <admin-panel /> }
  @case ('editor') { <editor-panel /> }
  @case ('viewer') { <viewer-panel /> }
  @default never;
}
```

`@switch` with `@default never;` catches missing cases at compile time when the type is a union.

**5. Accidentally importing `NgIf` / `NgFor` alongside built-in control flow**

After migration, some developers leave `CommonModule` or individual directive imports in the `imports` array. This is harmless but adds dead code:

```typescript
// Wrong — CommonModule is unnecessary with built-in control flow
@Component({
  imports: [CommonModule, BotCardComponent],
  template: `@for (bot of bots(); track bot.id) { ... }`,
})

// Correct — only import what the template actually uses
@Component({
  imports: [BotCardComponent],
  template: `@for (bot of bots(); track bot.id) { ... }`,
})
```

## Advanced Patterns

### Combining @if with Resource Status for Skeleton Loading

```typescript
@Component({
  selector: 'mfe-bot-dashboard',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (botsResource.hasValue()) {
      @for (bot of botsResource.value(); track bot.id) {
        <mfe-bot-card [bot]="bot" />
      } @empty {
        <mfe-empty-state message="No bots configured" />
      }
    } @else if (botsResource.isLoading()) {
      @for (_ of skeletonItems; track $index) {
        <mfe-skeleton-card />
      }
    } @else if (botsResource.error(); as err) {
      <mfe-error-state [error]="err" (retry)="botsResource.reload()" />
    }
  `,
})
export class BotDashboardComponent {
  readonly botsResource = inject(BotStore).botsResource;
  readonly skeletonItems = Array(6); // Fixed array for skeleton placeholders
}
```

The skeleton loop uses `track $index` because the array never changes — it is a fixed placeholder.

### Virtual Scrolling with @for

For large lists (hundreds of bots or conversations), combine `@for` with the CDK virtual scroll viewport:

```typescript
import { Component, ChangeDetectionStrategy, input } from '@angular/core';
import { CdkVirtualScrollViewport, CdkFixedSizeVirtualScroll, CdkVirtualForOf } from '@angular/cdk/scrolling';

@Component({
  selector: 'mfe-virtual-bot-list',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [CdkVirtualScrollViewport, CdkFixedSizeVirtualScroll, CdkVirtualForOf],
  template: `
    <cdk-virtual-scroll-viewport itemSize="72" class="viewport">
      <div *cdkVirtualFor="let bot of bots(); trackBy: trackById" class="row">
        {{ bot.name }} — {{ bot.status }}
      </div>
    </cdk-virtual-scroll-viewport>
  `,
  styles: `.viewport { height: 400px; }`,
})
export class VirtualBotListComponent {
  readonly bots = input.required<Bot[]>();
  trackById(_index: number, bot: Bot): string { return bot.id; }
}
```

Note: `CdkVirtualForOf` still uses the directive syntax (`*cdkVirtualFor`) with `trackBy` function. Built-in `@for` does not yet support virtual scrolling natively.

### Exhaustive @switch with Branded Union Types

```typescript
type BotType = 'chatbot' | 'voicebot' | 'emailbot';

@Component({
  template: `
    @switch (botType()) {
      @case ('chatbot') {
        <mfe-chat-config />
      }
      @case ('voicebot') {
        <mfe-voice-config />
      }
      @case ('emailbot') {
        <mfe-email-config />
      }
      @default never;
    }
  `,
})
export class BotConfigComponent {
  readonly botType = input.required<BotType>();
}
```

If a developer later adds `'smsbot'` to the `BotType` union without adding a `@case`, the compiler emits an error at the `@default never;` line.

## Testing

```typescript
// libs/shared/feature-bot-list/src/lib/bot-list.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { Component, signal } from '@angular/core';
import { describe, it, expect, beforeEach } from 'vitest';
import { BotListComponent } from './bot-list.component';

@Component({
  imports: [BotListComponent],
  template: `<mfe-bot-list [bots]="bots()" />`,
})
class TestHostComponent {
  bots = signal([
    { id: '1', name: 'Support Bot', status: 'active' as const },
    { id: '2', name: 'Sales Bot', status: 'paused' as const },
  ]);
}

describe('BotListComponent', () => {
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

  it('renders a card for each bot', () => {
    const cards = fixture.nativeElement.querySelectorAll('mfe-bot-card');
    expect(cards.length).toBe(2);
  });

  it('shows empty state when bots array is empty', () => {
    host.bots.set([]);
    fixture.detectChanges();

    const emptyState = fixture.nativeElement.querySelector('.empty-state');
    expect(emptyState).toBeTruthy();
    expect(emptyState.textContent).toContain('No bots found');
  });

  it('updates DOM efficiently when a bot is added', () => {
    const initialCards = fixture.nativeElement.querySelectorAll('mfe-bot-card');
    expect(initialCards.length).toBe(2);

    host.bots.set([
      ...host.bots(),
      { id: '3', name: 'HR Bot', status: 'active' as const },
    ]);
    fixture.detectChanges();

    const updatedCards = fixture.nativeElement.querySelectorAll('mfe-bot-card');
    expect(updatedCards.length).toBe(3);
  });
});
```

Run:

```bash
nx test shared-feature-bot-list
```

## Related Topics

- [32. @defer](./032-defer-lazy-rendering.md) — lazy rendering blocks that complement `@if` for on-demand loading
- [34. @let](./034-let-template-local-variable.md) — template-local variable declaration used alongside control flow
- [25. signal(), computed(), effect()](./025-signal-computed-effect.md) — signals read in control flow expressions drive reactive template updates
- [27. input(), output(), model()](./027-input-output-model.md) — signal inputs consumed by control flow blocks in templates
- [24. Standalone components](./024-standalone-components.md) — built-in control flow requires no imports in standalone components
