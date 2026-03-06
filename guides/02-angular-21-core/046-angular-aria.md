# 46. `@angular/aria` — Developer Preview: Headless WAI-ARIA Directive Patterns

> **Domain:** Angular 21 Core | **Stack:** Angular 21, @angular/aria, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

`@angular/aria` is a new Angular package (developer preview in v21) that provides headless, accessible directives implementing common WAI-ARIA patterns. Each directive handles keyboard interactions, ARIA attributes, focus management, and screen reader announcements — developers supply only the HTML structure, CSS, and business logic. In an MFE platform with a custom design system (three brands, no Material dependency), `@angular/aria` eliminates the need to hand-roll complex accessibility behaviour for components like accordions, tabs, menus, comboboxes, and trees while keeping full visual control.

## Core Concepts

### What "Headless" Means

Headless directives provide behaviour without any styles or markup opinions. Unlike Angular Material, which ships opaque DOM structures and tightly coupled CSS, `@angular/aria` attaches to your own elements. You write the `<button>`, the `<ul>`, the `<div>` — the directive adds `role`, `aria-expanded`, `aria-controls`, keyboard handlers, and focus management. This is the same philosophy as Headless UI (React) or Radix, brought to Angular with signal-based reactivity.

### Available Patterns

Angular Aria ships 13 directives across 8 WAI-ARIA interaction patterns:

| Pattern | Directives | Use Case |
|---------|-----------|----------|
| **Accordion** | `ngAccordionGroup`, `ngAccordionTrigger`, `ngAccordionPanel`, `ngAccordionContent` | FAQ sections, collapsible panels |
| **Tabs** | `ngTabs`, `ngTab`, `ngTabPanel` | Tabbed navigation within a view |
| **Menu** | `ngMenu`, `ngMenuItem` | Action menus, context menus |
| **Menubar** | `ngMenubar` | Horizontal menu bars |
| **Listbox** | `ngListbox`, `ngOption` | Single/multi-select option lists |
| **Combobox** | `ngCombobox`, `ngComboboxInput`, `ngComboboxPopup` | Searchable dropdowns |
| **Select** | Combobox + Listbox (readonly) | Standard dropdown selects |
| **Toolbar** | `ngToolbar`, `ngToolbarWidget`, `ngToolbarWidgetGroup` | Grouped action buttons |
| **Grid** | `ngGrid`, `ngGridRow`, `ngGridCell` | Data grids, calendars |
| **Tree** | Tree directives | Hierarchical navigation |

### Signal-Based State

All directives expose state through signals. A listbox's selected values are accessed via `listbox().values()`, an option's active state via `option.active()`, a combobox's expanded state via `combobox().expanded()`. This integrates naturally with Angular 21's signal-first model and zoneless change detection.

### Keyboard Navigation

Every pattern implements the WAI-ARIA keyboard interaction spec:

- **Arrow keys** — navigate between focusable items
- **Home / End** — jump to first / last item
- **Enter / Space** — activate or select the focused item
- **Escape** — close popups, dismiss menus
- **Tab** — move focus into / out of the composite widget

For RTL languages (Arabic in the WideBot/Hulul/AQL platform), arrow key behaviour is automatically reversed — left arrow moves to the next item instead of the previous.

### Focus Management

Directives implement roving tabindex: only one item in a composite widget (menu, listbox, toolbar) is tabbable at any time. Arrow keys move focus between items without changing the tab order of the page. This is critical for screen reader users navigating complex MFE layouts where shell and remote components coexist.

### ARIA Attribute Management

Directives automatically set and update:

- `role` — the ARIA role for each element (`tablist`, `tab`, `tabpanel`, `listbox`, `option`, `menu`, `menuitem`, etc.)
- `aria-expanded` — on triggers that control collapsible panels
- `aria-selected` — on selected options
- `aria-controls` — linking triggers to their controlled panels
- `aria-activedescendant` — on composite widgets tracking the active item
- `aria-disabled` — on disabled items (with `softDisabled` for focusable-but-inactive items)

## Implementation

### Accordion for Bot FAQ

```typescript
// libs/chat/feature-bot-faq/src/lib/bot-faq.component.ts
import { Component, ChangeDetectionStrategy, input } from '@angular/core';
import {
  AccordionGroup,
  AccordionTrigger,
  AccordionPanel,
  AccordionContent,
} from '@angular/aria/accordion';
import { FaqItem } from '@mfe/shared/types';

@Component({
  selector: 'mfe-bot-faq',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AccordionGroup, AccordionTrigger, AccordionPanel, AccordionContent],
  template: `
    <div ngAccordionGroup [multiExpandable]="false">
      @for (item of items(); track item.id) {
        <h3>
          <button ngAccordionTrigger [panelId]="item.id">
            {{ item.question }}
          </button>
        </h3>
        <div ngAccordionPanel [panelId]="item.id">
          <ng-template ngAccordionContent>
            <p>{{ item.answer }}</p>
          </ng-template>
        </div>
      }
    </div>
  `,
})
export class BotFaqComponent {
  readonly items = input.required<FaqItem[]>();
}
```

The `ngAccordionContent` template defers content creation until the panel first expands — built-in lazy rendering without `@defer`. `[multiExpandable]="false"` enforces single-panel expansion (WAI-ARIA accordion pattern).

### Tabs for Bot Configuration

```typescript
// libs/chat/feature-bot-config/src/lib/bot-config-tabs.component.ts
import { Component, ChangeDetectionStrategy } from '@angular/core';
import { Tabs, Tab, TabPanel } from '@angular/aria/tabs';

@Component({
  selector: 'mfe-bot-config-tabs',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [Tabs, Tab, TabPanel],
  template: `
    <div ngTabs>
      <div role="tablist" aria-label="Bot Configuration">
        <button ngTab="general">General</button>
        <button ngTab="intents">Intents</button>
        <button ngTab="responses">Responses</button>
      </div>

      <section ngTabPanel="general">
        <ng-content select="[slot=general]" />
      </section>
      <section ngTabPanel="intents">
        <ng-content select="[slot=intents]" />
      </section>
      <section ngTabPanel="responses">
        <ng-content select="[slot=responses]" />
      </section>
    </div>
  `,
})
export class BotConfigTabsComponent {}
```

Arrow keys navigate between tabs; the active tab panel is shown automatically. `role="tablist"`, `role="tab"`, `role="tabpanel"`, `aria-selected`, and `aria-controls` are managed by the directives.

### Select Dropdown with Combobox + Listbox

```typescript
// libs/shared/ui-select/src/lib/aria-select.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  computed,
  viewChild,
  viewChildren,
  afterRenderEffect,
  input,
  output,
} from '@angular/core';
import { Combobox, ComboboxInput, ComboboxPopup, ComboboxPopupContainer } from '@angular/aria/combobox';
import { Listbox, Option } from '@angular/aria/listbox';
import { CdkConnectedOverlay, CdkOverlayOrigin } from '@angular/cdk/overlay';
import { SelectOption } from '@mfe/shared/types';

@Component({
  selector: 'mfe-aria-select',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [
    Combobox, ComboboxInput, ComboboxPopup, ComboboxPopupContainer,
    Listbox, Option,
    CdkConnectedOverlay, CdkOverlayOrigin,
  ],
  template: `
    <div ngCombobox readonly cdkOverlayOrigin #origin="cdkOverlayOrigin">
      <input
        ngComboboxInput
        [attr.aria-label]="label()"
        readonly
        [value]="displayValue()"
      />
      <ng-template
        ngComboboxPopup
        cdkConnectedOverlay
        [cdkConnectedOverlayOrigin]="origin"
        [cdkConnectedOverlayOpen]="combobox()?.expanded() ?? false"
      >
        <div ngComboboxPopupContainer>
          <ul ngListbox>
            @for (opt of options(); track opt.value) {
              <li ngOption [value]="opt.value" [label]="opt.label">
                {{ opt.label }}
              </li>
            }
          </ul>
        </div>
      </ng-template>
    </div>
  `,
})
export class AriaSelectComponent {
  readonly label = input('Select an option');
  readonly options = input.required<SelectOption[]>();
  readonly selectionChange = output<string>();

  protected readonly combobox = viewChild(Combobox);
  protected readonly listbox = viewChild(Listbox);
  protected readonly optionElements = viewChildren(Option);

  readonly displayValue = computed(() => {
    const values = this.listbox()?.values() ?? [];
    if (values.length === 0) return this.label();
    const match = this.options().find(o => o.value === values[0]);
    return match?.label ?? values[0];
  });

  constructor() {
    afterRenderEffect(() => {
      const active = this.optionElements().find(opt => opt.active());
      active?.element.scrollIntoView({ block: 'nearest' });
    });
  }
}
```

### Toolbar for Chat Editor Actions

```typescript
// libs/chat/ui-editor-toolbar/src/lib/editor-toolbar.component.ts
import { Component, ChangeDetectionStrategy, output } from '@angular/core';
import { Toolbar, ToolbarWidget, ToolbarWidgetGroup } from '@angular/aria/toolbar';

@Component({
  selector: 'mfe-editor-toolbar',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [Toolbar, ToolbarWidget, ToolbarWidgetGroup],
  template: `
    <div ngToolbar aria-label="Message formatting">
      <span ngToolbarWidgetGroup aria-label="Text style">
        <button ngToolbarWidget value="bold" (click)="action.emit('bold')">B</button>
        <button ngToolbarWidget value="italic" (click)="action.emit('italic')">I</button>
      </span>
      <span ngToolbarWidgetGroup aria-label="Insert">
        <button ngToolbarWidget value="link" (click)="action.emit('link')">Link</button>
        <button ngToolbarWidget value="image" (click)="action.emit('image')">Image</button>
      </span>
    </div>
  `,
})
export class EditorToolbarComponent {
  readonly action = output<string>();
}
```

The toolbar implements roving tabindex — Tab enters the toolbar, arrow keys move between widgets, Tab exits. Widget groups provide logical organisation for screen readers.

## NX Monorepo Integration

### Library Placement

`@angular/aria` directives belong in UI libraries within `libs/shared/` — they are brand-agnostic building blocks:

```
libs/
  shared/
    ui-select/             ← AriaSelectComponent using Combobox + Listbox
    ui-accordion/          ← AccordionComponent wrapping ngAccordionGroup
    ui-tabs/               ← TabsComponent wrapping ngTabs
  chat/
    ui-editor-toolbar/     ← EditorToolbarComponent using ngToolbar
    feature-bot-faq/       ← BotFaqComponent using accordion
    feature-bot-config/    ← BotConfigTabsComponent using tabs
```

### Installation

```bash
# Install at workspace root
npm install @angular/aria
```

### Generator Commands

```bash
# Create shared UI select library
nx g @nx/angular:library ui-select \
  --directory=libs/shared/ui-select \
  --standalone --flat --projectNameAndRootFormat=as-provided

# Create chat feature FAQ library
nx g @nx/angular:library feature-bot-faq \
  --directory=libs/chat/feature-bot-faq \
  --standalone --flat --projectNameAndRootFormat=as-provided
```

### Module Boundary Tags

Tag aria-based UI libraries as `type:ui` and `scope:shared`:

```json
// libs/shared/ui-select/project.json
{
  "tags": ["type:ui", "scope:shared"]
}
```

Feature libraries that consume them use `type:feature` tags and can import from `scope:shared`.

## Multi-Brand Considerations

`@angular/aria` directives are headless — they produce no visual output. Brand styling is applied entirely through CSS, making the directives ideal for a multi-brand design system:

```css
/* libs/shared/ui-accordion/src/lib/accordion.component.css */

/* Base styles */
[ngAccordionTrigger] {
  width: 100%;
  padding: 0.75rem 1rem;
  border: none;
  background: var(--surface-secondary);
  color: var(--text-primary);
  font-size: var(--base-type-scale);
  border-radius: var(--radius);
  cursor: pointer;
  text-align: start; /* RTL-safe — not 'left' */
}

[ngAccordionTrigger][aria-expanded="true"] {
  background: var(--surface-accent);
  color: var(--text-on-accent);
}

[ngAccordionTrigger]:focus-visible {
  outline: 2px solid var(--focus-ring);
  outline-offset: 2px;
}
```

The CSS custom properties resolve per brand:

| Brand | `--surface-accent` | `--radius` | `--base-type-scale` | `--focus-ring` |
|-------|-------------------|-----------|-------------------|----------------|
| WideBot | `#ff5200` | `0.625rem` | `16px` | `#ff5200` |
| Hulul | `#3434ff` | `0.75rem` | `16px` | `#3434ff` |
| AQL | `#9900ff` | `0.875rem` | `14px` | `#9900ff` |

Because directives use attribute selectors (`[ngAccordionTrigger]`, `[aria-expanded="true"]`), styling works regardless of the host element type. Arabic RTL is supported natively — keyboard navigation reverses arrow direction, and `text-align: start` flows correctly.

## Common Pitfalls

### 1. Applying Angular Aria to Native Semantic Elements

**Wrong:**

```html
<button ngMenuItem>Save</button>
<!-- Applying ngMenuItem to a standalone button outside a menu context -->
```

A `<button>` already has built-in keyboard activation and focus behaviour. Adding `ngMenuItem` outside a `ngMenu` container adds conflicting ARIA roles and keyboard handlers.

**Fix:** Only use Angular Aria directives on elements within their composite widget context. For standalone buttons, use native `<button>` without directives:

```html
<ul ngMenu>
  <li ngMenuItem>Save</li>   <!-- ✅ Inside menu context -->
  <li ngMenuItem>Delete</li>
</ul>
```

### 2. Forgetting `panelId` Linkage in Accordion

**Wrong:**

```html
<button ngAccordionTrigger>Section 1</button>
<div ngAccordionPanel>Content</div>
<!-- ❌ No panelId — trigger cannot find its panel -->
```

Without matching `panelId` values, the trigger cannot toggle the panel, and `aria-controls` is not set.

**Fix:** Always match `panelId` on both the trigger and panel:

```html
<button ngAccordionTrigger panelId="section1">Section 1</button>
<div ngAccordionPanel panelId="section1">Content</div>
```

### 3. Using Angular Aria Alongside Angular Material for the Same Pattern

**Wrong:**

```typescript
imports: [MatTabsModule, Tabs, Tab, TabPanel]
// ❌ Two competing tab implementations — conflicting ARIA roles and keyboard handlers
```

Angular Material tabs already implement WAI-ARIA. Adding `@angular/aria` tabs to the same component creates duplicate roles, double keyboard handlers, and confused screen reader announcements.

**Fix:** Choose one. Use `@angular/aria` for custom-styled components or Angular Material for pre-styled ones — never both for the same pattern.

### 4. Hardcoding `text-align: left` Instead of `start` for RTL

**Wrong:**

```css
[ngAccordionTrigger] {
  text-align: left; /* ❌ Breaks Arabic RTL layout */
}
```

Arabic (RTL) users see trigger text forced to the left side.

**Fix:** Use logical properties:

```css
[ngAccordionTrigger] {
  text-align: start; /* ✅ Respects document direction */
  padding-inline: 1rem;
}
```

## Advanced Patterns

### Composable Aria Wrapper Components with Brand Tokens

Create a design system layer that wraps `@angular/aria` directives with brand-aware styling, exposing a clean API for feature teams:

```typescript
// libs/shared/ui-accordion/src/lib/accordion.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  input,
  contentChildren,
  TemplateRef,
} from '@angular/core';
import {
  AccordionGroup,
  AccordionTrigger,
  AccordionPanel,
  AccordionContent,
} from '@angular/aria/accordion';

export interface AccordionItem {
  id: string;
  heading: string;
  content: string;
}

@Component({
  selector: 'mfe-accordion',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AccordionGroup, AccordionTrigger, AccordionPanel, AccordionContent],
  template: `
    <div
      ngAccordionGroup
      [multiExpandable]="multi()"
      class="accordion"
      [attr.data-brand]="'auto'"
    >
      @for (item of items(); track item.id) {
        <div class="accordion-item">
          <h3 class="accordion-heading">
            <button
              ngAccordionTrigger
              [panelId]="item.id"
              class="accordion-trigger"
            >
              {{ item.heading }}
              <span class="accordion-icon" aria-hidden="true"></span>
            </button>
          </h3>
          <div ngAccordionPanel [panelId]="item.id" class="accordion-panel">
            <ng-template ngAccordionContent>
              <div class="accordion-body">{{ item.content }}</div>
            </ng-template>
          </div>
        </div>
      }
    </div>
  `,
  styleUrl: './accordion.component.css',
})
export class AccordionComponent {
  readonly items = input.required<AccordionItem[]>();
  readonly multi = input(false);
}
```

Feature teams use `<mfe-accordion [items]="faqItems()" />` — they never import `@angular/aria` directly. The shared UI library owns the styling, keyboard behaviour, and ARIA compliance. When a brand changes, only the CSS custom properties update.

### Cross-MFE Accessible Tab Navigation

When tabs in the shell control content rendered by remote MFEs, the tab directive maintains focus management across the boundary:

```typescript
// apps/shell/src/app/workspace-tabs.component.ts
import { Component, ChangeDetectionStrategy, signal } from '@angular/core';
import { Tabs, Tab, TabPanel } from '@angular/aria/tabs';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'mfe-workspace-tabs',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [Tabs, Tab, TabPanel, RouterOutlet],
  template: `
    <div ngTabs>
      <div role="tablist" aria-label="Workspace">
        <button ngTab="flows" (click)="navigate('flows')">Flows</button>
        <button ngTab="analytics" (click)="navigate('analytics')">Analytics</button>
        <button ngTab="settings" (click)="navigate('settings')">Settings</button>
      </div>

      <section ngTabPanel="flows"><router-outlet /></section>
      <section ngTabPanel="analytics"><router-outlet name="analytics" /></section>
      <section ngTabPanel="settings"><router-outlet name="settings" /></section>
    </div>
  `,
})
export class WorkspaceTabsComponent {
  navigate(tab: string): void {
    // Router navigation logic — remote MFE loads in the active panel
  }
}
```

The `ngTabs` directive manages `aria-selected`, keyboard navigation, and focus — even though the panel content is a lazy-loaded remote MFE injected via Module Federation.

## Testing

### Testing Keyboard Navigation with Vitest

```typescript
// libs/shared/ui-accordion/src/lib/accordion.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection } from '@angular/core';
import { AccordionComponent, AccordionItem } from './accordion.component';

describe('AccordionComponent', () => {
  let fixture: ComponentFixture<AccordionComponent>;
  const items: AccordionItem[] = [
    { id: 'q1', heading: 'What is WideBot?', content: 'A chatbot platform.' },
    { id: 'q2', heading: 'How to create a bot?', content: 'Use the flow builder.' },
    { id: 'q3', heading: 'Pricing?', content: 'See plans page.' },
  ];

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [AccordionComponent],
      providers: [provideZonelessChangeDetection()],
    }).compileComponents();

    fixture = TestBed.createComponent(AccordionComponent);
    fixture.componentRef.setInput('items', items);
    await fixture.whenStable();
  });

  it('should set aria-expanded to false on all triggers initially', () => {
    const triggers = fixture.nativeElement.querySelectorAll('[ngAccordionTrigger]');
    triggers.forEach((trigger: HTMLElement) => {
      expect(trigger.getAttribute('aria-expanded')).toBe('false');
    });
  });

  it('should expand panel on Enter key', async () => {
    const trigger = fixture.nativeElement.querySelector('[ngAccordionTrigger]');
    trigger.focus();
    trigger.dispatchEvent(new KeyboardEvent('keydown', { key: 'Enter', bubbles: true }));
    await fixture.whenStable();

    expect(trigger.getAttribute('aria-expanded')).toBe('true');
  });

  it('should navigate between triggers with arrow keys', async () => {
    const triggers = fixture.nativeElement.querySelectorAll('[ngAccordionTrigger]');
    triggers[0].focus();

    triggers[0].dispatchEvent(
      new KeyboardEvent('keydown', { key: 'ArrowDown', bubbles: true }),
    );
    await fixture.whenStable();

    expect(document.activeElement).toBe(triggers[1]);
  });

  it('should collapse previous panel in single-expand mode', async () => {
    fixture.componentRef.setInput('multi', false);
    await fixture.whenStable();

    const triggers = fixture.nativeElement.querySelectorAll('[ngAccordionTrigger]');

    triggers[0].click();
    await fixture.whenStable();
    expect(triggers[0].getAttribute('aria-expanded')).toBe('true');

    triggers[1].click();
    await fixture.whenStable();
    expect(triggers[0].getAttribute('aria-expanded')).toBe('false');
    expect(triggers[1].getAttribute('aria-expanded')).toBe('true');
  });
});
```

## Related Topics

- [27. input(), output(), model()](guides/02-angular-21-core/027-input-output-model.md) — signal inputs feed data into `@angular/aria` wrapped components
- [24. Standalone components](guides/02-angular-21-core/024-standalone-components.md) — all `@angular/aria` directives are standalone imports
- [45. afterRender(), afterNextRender()](guides/02-angular-21-core/045-afterrender-afternextrender.md) — `afterRenderEffect` is used with combobox/listbox to scroll active options into view
- [32. @defer](guides/02-angular-21-core/032-defer-lazy-rendering.md) — `ngAccordionContent` implements built-in deferred rendering similar to `@defer`
