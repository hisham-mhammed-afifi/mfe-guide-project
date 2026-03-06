# 34. `@let` — Template-Local Variable Declaration

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

`@let` declares a read-only local variable inside an Angular template whose value is derived from a template expression. It eliminates the need for workarounds like `*ngIf="value$ | async as val"` to alias expressions, giving templates a first-class way to name intermediate values, unwrap observables and signals, and reduce duplicated expressions. In an MFE workspace where templates consume injected tokens, brand signals, and tenant-specific data, `@let` keeps templates readable without pushing trivial derivations into the component class.

## Core Concepts

### Syntax

Every `@let` declaration follows this structure:

```
@let variableName = expression;
```

The `@let` keyword is followed by one or more whitespace characters (no newlines), a valid JavaScript identifier, the `=` sign, an Angular template expression (which may span multiple lines), and a terminating semicolon. Each `@let` block declares exactly one variable — you cannot comma-separate multiple declarations.

### Reactivity

Angular re-evaluates the expression every time change detection runs for the view that contains the declaration. If the expression reads a signal, calling `signal()` inside the expression, the value stays current automatically. If the expression uses the `async` pipe on an observable, Angular updates the variable each time the observable emits. The variable itself cannot be reassigned — there is no `variableName = newValue` in templates. Angular manages the value; you only define the derivation.

### Scoping

`@let` variables are scoped to the current **view** and its descendants. Angular creates a new view at:

- Component boundaries
- Control flow blocks (`@if`, `@for`, `@switch`, `@defer`)
- Structural directives (`*ngIf`, `*ngFor`, `ngTemplateOutlet`)

A variable declared inside an `@if` block is not accessible outside it. A variable declared at the top of a component template is accessible everywhere in that template, including inside nested control flow blocks. Variables are **not hoisted** — they must be declared before they are used. Sibling views and parent views cannot access a child's `@let` declarations.

### Expressions

The expression on the right-hand side can be anything valid in an Angular template expression context:

- Property access: `@let name = user().name;`
- Pipe transforms: `@let data = data$ | async;`
- Arithmetic and string concatenation: `@let greeting = 'Hello, ' + name;`
- Object and array literals: `@let coords = { x: 50, y: 100 };`
- Method calls: `@let total = calculateTotal(items());`
- Ternary expressions: `@let label = active() ? 'On' : 'Off';`
- Multi-line expressions (the semicolon terminates, not the line break)

Pipes work inside `@let` because they are part of Angular's expression grammar. This is the primary mechanism for unwrapping observables — `@let user = user$ | async;` — without the old `*ngIf="user$ | async as user"` trick that swallowed falsy values.

### Difference from JavaScript `let`

Despite the name, `@let` behaves more like a `const` binding that Angular updates reactively. You cannot write `@let x = 1;` and later `x = 2;` — reassignment is a compiler error. The value changes only when the underlying expression's inputs change.

### Relationship to `as` Aliasing

Before `@let`, the only way to alias a template expression was the `as` keyword inside `@if`:

```html
@if (user$ | async; as user) {
  {{ user.name }}
}
```

This required wrapping content in a conditional block. `@let` decouples aliasing from control flow — you can declare a variable at the top of the template and use it anywhere, without an `@if` wrapper.

## Implementation

### Unwrapping Signals and Observables

A bot detail component that consumes both signals and observables, using `@let` to create clean template bindings.

```typescript
// apps/bot-settings-remote/src/app/bot-detail.component.ts
import { Component, ChangeDetectionStrategy, inject } from '@angular/core';
import { AsyncPipe } from '@angular/common';
import { BotService } from '@mfe/shared/data-access-bot';
import { BrandService } from '@mfe/shared/util-brand';

@Component({
  selector: 'mfe-bot-detail',
  standalone: true,
  imports: [AsyncPipe],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @let brand = brandService.activeBrand();
    @let bot = botService.activeBot();
    @let stats = botStats$ | async;

    <header [attr.data-brand]="brand.key">
      <h1>{{ bot.name }}</h1>
      <span class="badge" [style.background]="brand.primaryColor">
        {{ brand.label }}
      </span>
    </header>

    @if (stats) {
      @let avgResponse = stats.totalResponseTime / stats.messageCount;
      <div class="stats-grid">
        <mfe-stat-card label="Messages" [value]="stats.messageCount" />
        <mfe-stat-card label="Avg Response" [value]="avgResponse | number:'1.0-0'" suffix="ms" />
        <mfe-stat-card label="Active Users" [value]="stats.activeUsers" />
      </div>
    }
  `,
})
export class BotDetailComponent {
  readonly brandService = inject(BrandService);
  readonly botService = inject(BotService);
  readonly botStats$ = inject(BotService).getStats();
}
```

The three `@let` declarations at the top of the template create named bindings for the brand signal, bot signal, and async stats observable. The `avgResponse` variable inside `@if` demonstrates a derived calculation scoped to the conditional block.

### Simplifying Complex Expressions in Loops

A conversation list that uses `@let` to pre-compute display values inside `@for`, avoiding repeated expressions.

```typescript
// apps/inbox-remote/src/app/conversation-list.component.ts
import { Component, ChangeDetectionStrategy, inject, signal } from '@angular/core';
import { DatePipe } from '@angular/common';
import { ConversationStore } from '@mfe/shared/data-access-conversations';
import { TranslocoDirective } from '@jsverse/transloco';

@Component({
  selector: 'mfe-conversation-list',
  standalone: true,
  imports: [DatePipe, TranslocoDirective],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @let conversations = store.filteredConversations();
    @let locale = store.activeLocale();

    <div class="conversation-list" *transloco="let t">
      @for (conv of conversations; track conv.id) {
        @let lastMsg = conv.messages[conv.messages.length - 1];
        @let isUnread = conv.unreadCount > 0;
        @let timeLabel = lastMsg?.timestamp | date:'shortTime':undefined:locale;

        <article
          class="conversation-item"
          [class.unread]="isUnread"
          (click)="store.selectConversation(conv.id)">
          <div class="avatar">
            <span>{{ conv.contact.name.charAt(0) }}</span>
          </div>
          <div class="content">
            <h4>{{ conv.contact.name }}</h4>
            <p class="preview">{{ lastMsg?.text ?? t('inbox.noMessages') }}</p>
          </div>
          <div class="meta">
            <time>{{ timeLabel }}</time>
            @if (isUnread) {
              <span class="badge">{{ conv.unreadCount }}</span>
            }
          </div>
        </article>
      }
      @empty {
        <p class="empty-state">{{ t('inbox.noConversations') }}</p>
      }
    </div>
  `,
})
export class ConversationListComponent {
  readonly store = inject(ConversationStore);
}
```

Without `@let`, the expression `conv.messages[conv.messages.length - 1]` would appear multiple times — once for the text preview, once for the timestamp. `@let lastMsg` computes it once and reuses it. `@let isUnread` avoids duplicating the `conv.unreadCount > 0` check in both the class binding and the badge conditional.

### Multi-Line Expressions and Pipe Chains

`@let` expressions can span multiple lines. This is useful for complex pipe chains or ternary logic:

```html
@let displayPrice =
  item().price
  | currency:activeCurrency():'symbol':'1.2-2':activeLocale();

<span class="price">{{ displayPrice }}</span>
```

The semicolon terminates the declaration, not the line break. Angular's template compiler handles this correctly.

## NX Monorepo Integration

`@let` is a template-level feature with no library or build configuration. It works in any Angular 21 component regardless of where it lives in the NX workspace. The relevant integration points are:

**Shared component libraries** that expose template-heavy components benefit most from `@let`. Place these in feature or UI libraries:

```
libs/
  shared/
    ui-data-display/
      src/lib/
        stat-card.component.ts
        conversation-item.component.ts
  inbox/
    feature-conversation-list/
      src/lib/
        conversation-list.component.ts    ← uses @let
```

Generate a feature library:

```bash
nx g @nx/angular:library inbox-feature-conversation-list \
  --directory=libs/inbox/feature-conversation-list \
  --prefix=mfe \
  --standalone \
  --changeDetection=OnPush \
  --skipModule
```

**Lint rule consideration:** If your workspace uses `@angular-eslint`, ensure the template parser is up to date. Older versions of `@angular-eslint` (before v18) do not parse `@let` syntax and will report false errors. With NX 22 and Angular 21, the default `@angular-eslint` version handles `@let` natively.

**TypeScript strict mode** in `tsconfig.base.json` does not affect `@let` — it operates purely in the template compiler. However, the template expression is type-checked against the component's type context, so all the strictness of `strictTemplates: true` applies to the right-hand side expression.

## Multi-Brand Considerations

`@let` is particularly useful for unwrapping the brand signal at the top of a template and referencing brand properties multiple times:

```html
@let brand = brandService.activeBrand();

<div
  class="widget-container"
  [style.--widget-radius]="brand.radius"
  [style.--widget-primary]="brand.primaryColor">

  <h2 [style.color]="brand.primaryColor">{{ widgetTitle() }}</h2>
  <p class="subtitle" [style.border-radius]="brand.radius">
    {{ widgetDescription() }}
  </p>
</div>
```

Without `@let`, `brandService.activeBrand()` would be called in every binding — which is cheap for signals (they cache the value), but clutters the template. With `@let brand`, the brand object is named once and used cleanly.

Brand-specific token values:

| Property | WideBot | Hulul | AQL |
|----------|---------|-------|-----|
| `brand.primaryColor` | `#ff5200` | `#3434ff` | `#9900ff` |
| `brand.radius` | `0.625rem` | `0.75rem` | `0.875rem` |
| `brand.baseTypeScale` | `16px` | `16px` | `14px` |

For RTL Arabic layouts, `@let` can capture the locale and direction to simplify repeated direction-aware logic:

```html
@let isRtl = localeService.direction() === 'rtl';

<nav [class.rtl]="isRtl">
  <span [style.margin-inline-start]="isRtl ? '0' : '1rem'">
    {{ navLabel() }}
  </span>
</nav>
```

## Common Pitfalls

### 1. Variable Name Shadows a Component Property

**Wrong:**

```typescript
@Component({
  template: `
    @let user = user$ | async;  <!-- shadows this.user if it existed -->
    {{ user.name }}
  `,
})
export class ProfileComponent {
  user = signal({ name: 'Alice' });  // shadowed — never accessed in template
  user$ = this.userService.getUser();
}
```

If the component has both a `user` signal and a `user$` observable, `@let user` shadows the signal property entirely within that scope. This is not a compiler error — it silently hides the signal.

**Fix:** Use distinct names: `@let asyncUser = user$ | async;` or remove the shadowed property if it is unused.

### 2. Accessing `@let` Variables Outside Their Scope

**Wrong:**

```html
@if (showDetails()) {
  @let detail = computeDetail();
}
<!-- detail is NOT accessible here -->
<p>{{ detail }}</p>  <!-- Compiler error -->
```

`@let` variables are scoped to the view that declares them. An `@if` block creates a new view; its variables are not visible to the parent.

**Fix:** Move the declaration before the `@if` block, or restructure the template so the consumer is inside the same block.

### 3. Attempting Reassignment

**Wrong:**

```html
@let count = items().length;
<button (click)="count = count + 1">Increment</button>
```

`@let` variables cannot be reassigned. This is a compiler error. Unlike JavaScript `let`, the value is controlled entirely by the expression.

**Fix:** Use a signal in the component class if you need mutable state:

```typescript
readonly count = signal(0);
```

```html
@let itemCount = items().length;
<button (click)="count.update(c => c + 1)">Increment ({{ count() }})</button>
<p>Items: {{ itemCount }}</p>
```

### 4. Using `@let` Inside `@for` for Expensive Computations Without Memoization

**Wrong:**

```html
@for (item of items(); track item.id) {
  @let processed = heavyTransform(item);
  <mfe-card [data]="processed" />
}
```

`heavyTransform` is called on every change detection cycle for every item. `@let` does not memoize — it re-evaluates each time the view checks.

**Fix:** Move the computation into a `computed()` signal or a pipe with `pure: true`, or use `@for` with `track item.id` to minimize view recreation (which already limits re-evaluation to changed items only). For truly expensive work, compute the transformed list in the component class:

```typescript
readonly processedItems = computed(() => this.items().map(heavyTransform));
```

## Advanced Patterns

### Combining `@let` with `@defer` for Conditional Lazy Loading

Use `@let` to unwrap a condition and pass it to both `@defer` and the deferred content:

```html
@let permissions = permissionService.matrix();
@let canViewAnalytics = permissions.includes('analytics:read');

@defer (when canViewAnalytics) {
  <mfe-analytics-dashboard [botId]="botId()" />
} @placeholder {
  @if (canViewAnalytics) {
    <mfe-skeleton-dashboard />
  } @else {
    <p>Analytics access not available for this role.</p>
  }
}
```

The `@let canViewAnalytics` variable is computed once and shared between the `when` trigger and the `@placeholder` conditional. Without `@let`, the permissions check would be duplicated.

### Multi-Signal Derivation Without a Computed

For simple derivations that do not warrant a `computed()` in the class, `@let` acts as a lightweight template-level computed:

```html
@let botName = botService.activeBot().name;
@let brandLabel = brandService.activeBrand().label;
@let pageTitle = brandLabel + ' — ' + botName;

<title>{{ pageTitle }}</title>
<h1>{{ pageTitle }}</h1>
<meta-tags [title]="pageTitle" />
```

This avoids creating a `computed()` signal in the component just to concatenate two values. The trade-off: `@let` re-evaluates on every change detection cycle, while `computed()` caches until dependencies change. For simple string concatenation this is negligible, but for anything non-trivial, prefer `computed()`.

### Typed Narrowing with `@let` and `@if`

`@let` with `async` pipe combined with `@if` enables safe narrowing of nullable types:

```html
@let user = user$ | async;

@if (user) {
  @let fullName = user.firstName + ' ' + user.lastName;
  <h2>{{ fullName }}</h2>
  <mfe-user-avatar [src]="user.avatarUrl" [alt]="fullName" />
}
```

Inside the `@if (user)` block, Angular's template type checker narrows `user` from `User | null` to `User`, making property access safe. The inner `@let fullName` leverages this narrowing.

## Testing

### Verifying `@let` Bindings in Unit Tests

```typescript
// libs/inbox/feature-conversation-list/src/lib/conversation-list.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection, signal } from '@angular/core';
import { ConversationListComponent } from './conversation-list.component';
import { ConversationStore } from '@mfe/shared/data-access-conversations';
import { provideTranslocoForTest } from '@mfe/shared/util-testing';

describe('ConversationListComponent', () => {
  let fixture: ComponentFixture<ConversationListComponent>;

  const mockStore = {
    filteredConversations: signal([
      {
        id: '1',
        contact: { name: 'Ahmed' },
        messages: [{ text: 'Hello', timestamp: new Date() }],
        unreadCount: 3,
      },
      {
        id: '2',
        contact: { name: 'Sara' },
        messages: [{ text: 'Done', timestamp: new Date() }],
        unreadCount: 0,
      },
    ]),
    activeLocale: signal('en'),
    selectConversation: vi.fn(),
  };

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [ConversationListComponent],
      providers: [
        provideZonelessChangeDetection(),
        provideTranslocoForTest(),
        { provide: ConversationStore, useValue: mockStore },
      ],
    }).compileComponents();

    fixture = TestBed.createComponent(ConversationListComponent);
    fixture.detectChanges();
  });

  it('should render conversation items using @let-derived values', () => {
    const items = fixture.nativeElement.querySelectorAll('.conversation-item');
    expect(items.length).toBe(2);

    const firstPreview = items[0].querySelector('.preview');
    expect(firstPreview.textContent).toContain('Hello');
  });

  it('should mark unread conversations with badge', () => {
    const badges = fixture.nativeElement.querySelectorAll('.badge');
    expect(badges.length).toBe(1);
    expect(badges[0].textContent.trim()).toBe('3');
  });

  it('should update when signal changes', () => {
    mockStore.filteredConversations.set([]);
    fixture.detectChanges();

    const emptyState = fixture.nativeElement.querySelector('.empty-state');
    expect(emptyState).toBeTruthy();
  });
});
```

`@let` variables are not directly testable — they are internal to the template. Test them indirectly by asserting on the DOM output they produce. When the underlying signal changes, `@let` re-evaluates and the DOM updates, which the test verifies.

## Related Topics

- [25. signal(), computed(), effect()](guides/02-angular-21-core/025-signal-computed-effect.md) — `@let` unwraps signals in templates; `computed()` is the class-level alternative for memoized derivations
- [31. @if, @for, @switch, @empty](guides/02-angular-21-core/031-built-in-control-flow.md) — `@let` scoping is defined by control flow block boundaries
- [32. @defer](guides/02-angular-21-core/032-defer-lazy-rendering.md) — `@let` variables can drive `when` conditions in `@defer` blocks
