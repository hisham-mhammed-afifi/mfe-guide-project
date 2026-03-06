# 24. Standalone Components — Fully NgModule-Free Architecture

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript, Module Federation | **Last verified:** Angular 21 / NX 22

## Overview

Standalone components are Angular components that declare their own dependencies through an `imports` array on the `@Component` decorator instead of relying on an NgModule. Since Angular 19, `standalone: true` is the default — you no longer need to set it. In an MFE workspace, standalone components eliminate the module indirection that made sharing code across remotes fragile, enable fine-grained lazy loading with `loadComponent`, and make every component's dependency list explicit at the declaration site.

## Core Concepts

### What "Standalone" Means

A standalone component is self-describing. Its `@Component` decorator contains everything the template needs: other components, directives, and pipes are listed in the `imports` array. The component does not need to be "declared" in an NgModule. It can be bootstrapped directly, loaded lazily by the router, or imported by other standalone components — all without a module intermediary.

Before standalone, Angular used NgModules as compilation scopes. A component declared in `SharedModule` could use any directive or pipe also declared or imported in `SharedModule`. This created implicit coupling: developers had to understand which module scope a component lived in to know what was available in its template. In a monorepo with dozens of libraries, this meant hunting through module re-exports to find where `NgIf` or `AsyncPipe` came from.

Standalone components make dependencies local. If a component's template uses `@if` (built-in control flow), no import is needed — it is built into the compiler. If it uses a `HighlightDirective`, that directive must appear in the component's `imports` array. There is no ambient scope. This explicitness is what makes standalone components composable across library boundaries without shared NgModules.

### The Default Since Angular 19

In Angular versions before 19, `standalone` defaulted to `false`, requiring `standalone: true` in the decorator. From Angular 19 onward, the default is `true`. In Angular 21, setting `standalone: true` is redundant — the Angular compiler treats every component, directive, and pipe as standalone unless explicitly marked `standalone: false`.

Setting `standalone: false` marks a component as "non-standalone," meaning it must be declared in an NgModule. This exists solely for backward compatibility with legacy code. New code should never use `standalone: false`.

### How the `imports` Array Works

The `imports` array on a standalone component accepts:

- **Other standalone components** — `imports: [ProfilePhoto]`
- **Standalone directives** — `imports: [HighlightDirective]`
- **Standalone pipes** — `imports: [DateFormatPipe]`
- **NgModules** — `imports: [ReactiveFormsModule]` for legacy modules that have not been converted to standalone exports

When you import an NgModule, all declarations that the module exports become available in the component's template. This is the escape hatch for third-party libraries that still ship NgModules.

### Bootstrapping Without NgModule

Angular 21 applications bootstrap with `bootstrapApplication()` instead of `platformBrowserDynamic().bootstrapModule()`:

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';
import { appConfig } from './app/app.config';

bootstrapApplication(AppComponent, appConfig);
```

The `appConfig` object provides application-wide services, the router, HTTP client, and other infrastructure — replacing what `AppModule` used to do. There is no root NgModule.

### Provider Configuration

Without NgModules, providers are configured through `ApplicationConfig`:

```typescript
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideZonelessChangeDetection } from '@angular/core';
import { routes } from './app.routes';
import { authInterceptor } from '@mfe/shared/auth';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor])),
  ],
};
```

Each `provide*` function replaces a module import. `provideRouter(routes)` replaces `RouterModule.forRoot(routes)`. `provideHttpClient()` replaces `HttpClientModule`. The provider functions are tree-shakeable — unused features are excluded from the bundle.

### Lazy Loading Standalone Components

The router loads standalone components directly without `loadChildren` pointing at a module:

```typescript
import { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: 'dashboard',
    loadComponent: () =>
      import('./dashboard/dashboard.component').then(
        (m) => m.DashboardComponent
      ),
  },
  {
    path: 'settings',
    loadChildren: () =>
      import('./settings/settings.routes').then((m) => m.settingsRoutes),
  },
];
```

`loadComponent` lazy-loads a single component. `loadChildren` lazy-loads a set of child routes — but the file it imports is a plain route array, not an NgModule. Both patterns create a separate JavaScript chunk, enabling the router to split the application at route boundaries.

## Implementation

### Creating a Standalone Component

```typescript
// libs/shared/ui-components/src/lib/brand-badge/brand-badge.component.ts
import { Component, ChangeDetectionStrategy, computed, inject } from '@angular/core';
import { BRAND_TOKEN } from '@mfe/shared/types';

@Component({
  selector: 'mfe-brand-badge',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <span
      class="brand-badge"
      [attr.data-brand]="brandName()">
      {{ brandName() }}
    </span>
  `,
  styles: `
    .brand-badge {
      display: inline-flex;
      align-items: center;
      padding: 0.25rem 0.75rem;
      border-radius: var(--radius-sm);
      background: var(--color-primary);
      color: var(--color-on-primary);
      font-size: 0.75rem;
      font-weight: 600;
      text-transform: uppercase;
    }
  `,
})
export class BrandBadgeComponent {
  private readonly brand = inject(BRAND_TOKEN);
  readonly brandName = computed(() => this.brand().name);
}
```

No `standalone: true` — it is the default in Angular 21. No NgModule declaration. The component declares its dependencies (none beyond Angular core in this case) and is ready to use.

### Importing Standalone Components

```typescript
// apps/shell/src/app/header/header.component.ts
import { Component, ChangeDetectionStrategy } from '@angular/core';
import { RouterLink, RouterLinkActive } from '@angular/router';
import { BrandBadgeComponent } from '@mfe/shared/ui-components';
import { TranslocoDirective } from '@jsverse/transloco';

@Component({
  selector: 'mfe-header',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [RouterLink, RouterLinkActive, BrandBadgeComponent, TranslocoDirective],
  template: `
    <header class="app-header" *transloco="let t">
      <mfe-brand-badge />
      <nav>
        <a routerLink="/dashboard" routerLinkActive="active">{{ t('nav.dashboard') }}</a>
        <a routerLink="/analytics" routerLinkActive="active">{{ t('nav.analytics') }}</a>
      </nav>
    </header>
  `,
})
export class HeaderComponent {}
```

Every dependency in the template — `RouterLink`, `RouterLinkActive`, `BrandBadgeComponent`, `TranslocoDirective` — appears in `imports`. The compiler validates this at build time. If you use a directive in the template but forget to import it, the build fails with a clear error.

### Bootstrapping an MFE Shell

```typescript
// apps/shell/src/main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';
import { appConfig } from './app/app.config';

bootstrapApplication(AppComponent, appConfig).catch((err) =>
  console.error('Shell bootstrap failed:', err)
);
```

```typescript
// apps/shell/src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import {
  provideRouter,
  withComponentInputBinding,
  withViewTransitions,
} from '@angular/router';
import {
  provideHttpClient,
  withInterceptors,
  withFetch,
} from '@angular/common/http';
import { provideZonelessChangeDetection } from '@angular/core';
import { provideTransloco } from '@jsverse/transloco';
import { routes } from './app.routes';
import { authInterceptor } from '@mfe/shared/auth';
import { tenantInterceptor } from '@mfe/shared/tenant';
import { TranslocoHttpLoader } from './transloco-loader';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(routes, withComponentInputBinding(), withViewTransitions()),
    provideHttpClient(
      withFetch(),
      withInterceptors([authInterceptor, tenantInterceptor])
    ),
    provideTransloco({
      config: {
        availableLangs: ['en', 'ar'],
        defaultLang: 'en',
        reRenderOnLangChange: true,
        prodMode: true,
      },
      loader: TranslocoHttpLoader,
    }),
  ],
};
```

No `AppModule`, no `BrowserModule`, no `RouterModule.forRoot()`. Everything is a function call returning providers.

### Bootstrapping an MFE Remote

Remotes bootstrap the same way. In Module Federation, the remote's `bootstrap.ts` calls `bootstrapApplication`:

```typescript
// apps/remote-analytics/src/bootstrap.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { RemoteEntryComponent } from './app/remote-entry.component';
import { remoteConfig } from './app/remote.config';

bootstrapApplication(RemoteEntryComponent, remoteConfig).catch((err) =>
  console.error('Remote bootstrap failed:', err)
);
```

```typescript
// apps/remote-analytics/src/app/remote.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideZonelessChangeDetection } from '@angular/core';
import { analyticsRoutes } from './analytics.routes';

export const remoteConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(analyticsRoutes),
  ],
};
```

When loaded into the shell via Module Federation, the remote receives shared singletons (Angular core, router, HTTP client) from the shell's shared scope. The remote's `remoteConfig` providers are additive — they do not duplicate the shell's providers.

### Route-Level Lazy Loading Without Modules

```typescript
// apps/shell/src/app/app.routes.ts
import { Routes } from '@angular/router';
import { authGuard } from '@mfe/shared/auth';
import { loadRemoteModule } from '@nx/rspack-angular/mf';

export const routes: Routes = [
  {
    path: '',
    redirectTo: 'dashboard',
    pathMatch: 'full',
  },
  {
    path: 'dashboard',
    canActivate: [authGuard],
    loadComponent: () =>
      import('./dashboard/dashboard.component').then(
        (m) => m.DashboardComponent
      ),
  },
  {
    path: 'analytics',
    canActivate: [authGuard],
    loadChildren: () =>
      loadRemoteModule('remote-analytics', './routes').then(
        (m) => m.analyticsRoutes
      ),
  },
  {
    path: ':botId/conversations',
    canActivate: [authGuard],
    loadChildren: () =>
      loadRemoteModule('remote-conversations', './routes').then(
        (m) => m.conversationRoutes
      ),
  },
];
```

Every route uses `loadComponent` or `loadChildren` with a plain route array export. No `RouterModule.forChild()`, no lazy-loaded NgModules.

## NX Monorepo Integration

NX generators create standalone components by default:

```bash
# Generate a standalone component in a library
nx g @nx/angular:component brand-badge \
  --project=shared-ui-components \
  --path=libs/shared/ui-components/src/lib/brand-badge \
  --changeDetection=OnPush \
  --skipTests=false

# Generate a standalone directive
nx g @nx/angular:directive highlight \
  --project=shared-ui-components \
  --path=libs/shared/ui-components/src/lib/highlight

# Generate a standalone pipe
nx g @nx/angular:pipe date-format \
  --project=shared-util-pipes \
  --path=libs/shared/util-pipes/src/lib/date-format

# Generate a new library (standalone by default)
nx g @nx/angular:library shared-feature-settings \
  --directory=libs/shared/feature-settings \
  --tags="scope:shared,type:feature" \
  --changeDetection=OnPush
```

File structure for a standalone component library:

```
libs/shared/ui-components/
├── src/
│   ├── lib/
│   │   ├── brand-badge/
│   │   │   ├── brand-badge.component.ts
│   │   │   └── brand-badge.component.spec.ts
│   │   ├── card/
│   │   │   ├── card.component.ts
│   │   │   └── card.component.spec.ts
│   │   └── button/
│   │       ├── button.component.ts
│   │       └── button.component.spec.ts
│   └── index.ts           ← public API: export { BrandBadgeComponent } from './lib/brand-badge/...'
├── project.json
├── tsconfig.json
└── package.json           ← "@mfe/shared/ui-components" path alias
```

The `index.ts` barrel file exports standalone components directly — no module wrapping needed:

```typescript
// libs/shared/ui-components/src/index.ts
export { BrandBadgeComponent } from './lib/brand-badge/brand-badge.component';
export { CardComponent } from './lib/card/card.component';
export { ButtonComponent } from './lib/button/button.component';
```

Consumers import individual components:

```typescript
import { BrandBadgeComponent, CardComponent } from '@mfe/shared/ui-components';
```

## Multi-Brand Considerations

Standalone components simplify brand-aware theming because each component controls its own scope:

**Brand-aware host binding** — components can read the brand signal and set a `data-brand` attribute for CSS targeting:

```typescript
// libs/shared/ui-components/src/lib/themed-card/themed-card.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  computed,
  inject,
  HostBinding,
} from '@angular/core';
import { BRAND_TOKEN } from '@mfe/shared/types';

@Component({
  selector: 'mfe-themed-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<ng-content />`,
  styles: `
    :host {
      display: block;
      border: 1px solid var(--color-border);
      border-radius: var(--radius-sm);
      padding: 1rem;
    }

    :host([data-brand="widebot"]) {
      border-radius: 0.625rem;
    }

    :host([data-brand="hulul"]) {
      border-radius: 0.75rem;
    }

    :host([data-brand="aql"]) {
      border-radius: 0.875rem;
    }
  `,
})
export class ThemedCardComponent {
  private readonly brand = inject(BRAND_TOKEN);

  @HostBinding('attr.data-brand')
  get dataBrand(): string {
    return this.brand().id;
  }
}
```

Because standalone components have encapsulated styles, brand-specific CSS stays with the component. No shared NgModule needs to import a brand stylesheet — each component handles its own brand rendering through CSS custom properties set at the shell level.

**Brand token injection** — the shell provides the `BRAND_TOKEN` in `appConfig`. Standalone components in remotes receive it through the shared DI tree:

```typescript
// libs/shared/types/src/lib/brand.token.ts
import { InjectionToken, Signal } from '@angular/core';

export interface Brand {
  id: 'widebot' | 'hulul' | 'aql';
  name: string;
  primaryColor: string;
}

export const BRAND_TOKEN = new InjectionToken<Signal<Brand>>('Brand');
```

Every standalone component in any remote can `inject(BRAND_TOKEN)` without importing a module — the token is available through the injector hierarchy.

## Common Pitfalls

**1. Importing an entire NgModule when only one export is needed**

When a third-party library ships an NgModule, developers import the whole module:

```typescript
// Wrong — imports the entire FormsModule for a single directive
@Component({
  imports: [FormsModule],
  template: `<input [(ngModel)]="name">`,
})
export class SearchComponent {}
```

`FormsModule` exports `NgModel`, `NgForm`, `NgModelGroup`, and validation directives. If you only need `NgModel`, the extra exports increase the compilation scope. For Angular's own form modules, this is unavoidable — `NgModel` is not standalone. But for libraries that export standalone directives (like `@jsverse/transloco`), import the individual directive:

```typescript
// Correct — import only the standalone directive
@Component({
  imports: [TranslocoDirective],
  template: `<div *transloco="let t">{{ t('search.placeholder') }}</div>`,
})
export class SearchComponent {}
```

**2. Forgetting to export from the library barrel file**

A standalone component works in its own library's tests but fails when imported from another library. The component exists but is not exported from `index.ts`:

```typescript
// libs/shared/ui-components/src/index.ts

// Wrong — component is not exported
// Other projects importing from '@mfe/shared/ui-components' cannot access it

// Correct — add the export
export { BrandBadgeComponent } from './lib/brand-badge/brand-badge.component';
```

NX module boundary rules enforce imports through the barrel file. Without the export, the import fails with "Module has no exported member 'BrandBadgeComponent'."

**3. Providing services in component providers instead of root**

With NgModules gone, some developers put services in the component's `providers` array, creating a new instance per component:

```typescript
// Wrong — creates a new AnalyticsService per component instance
@Component({
  providers: [AnalyticsService],
  template: `...`,
})
export class DashboardComponent {}

// Correct — singleton service with providedIn: 'root'
@Injectable({ providedIn: 'root' })
export class AnalyticsService {}
```

Component-level providers are correct only when you intentionally want a scoped instance (e.g. a form state service). For shared services, use `providedIn: 'root'` or provide in `appConfig`.

**4. Using `standalone: false` on new components in Angular 21**

Some generators or copy-paste patterns still include `standalone: false`. In Angular 21, this forces the component into an NgModule, breaking the standalone-first architecture:

```typescript
// Wrong — opts out of standalone, requires NgModule declaration
@Component({
  standalone: false,
  selector: 'mfe-legacy',
  template: `...`,
})
export class LegacyComponent {} // DEPRECATED in Angular 21 — use standalone (default) instead

// Correct — omit standalone entirely (defaults to true)
@Component({
  selector: 'mfe-widget',
  template: `...`,
})
export class WidgetComponent {}
```

**5. Circular imports between standalone components across libraries**

Two standalone components in different libraries import each other:

```typescript
// libs/shared/ui-components — imports from ui-layout
import { LayoutComponent } from '@mfe/shared/ui-layout';

// libs/shared/ui-layout — imports from ui-components
import { CardComponent } from '@mfe/shared/ui-components';
```

This creates a circular dependency that breaks TypeScript project references and NX's build pipeline. Extract the shared dependency into a third library that both can import.

## Advanced Patterns

### Standalone Component Wrapper for Legacy NgModule Libraries

When a third-party library only ships NgModules (e.g. an older charting library), wrap it in a standalone component to isolate the module import:

```typescript
// libs/shared/ui-chart-wrapper/src/lib/chart-wrapper.component.ts
import { Component, ChangeDetectionStrategy, input } from '@angular/core';
import { NgxChartsModule } from '@swimlane/ngx-charts'; // Legacy NgModule

@Component({
  selector: 'mfe-chart-wrapper',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [NgxChartsModule],
  template: `
    <ngx-charts-bar-vertical
      [results]="data()"
      [xAxisLabel]="xLabel()"
      [yAxisLabel]="yLabel()"
      [showXAxisLabel]="true"
      [showYAxisLabel]="true">
    </ngx-charts-bar-vertical>
  `,
})
export class ChartWrapperComponent {
  readonly data = input.required<Array<{ name: string; value: number }>>();
  readonly xLabel = input<string>('');
  readonly yLabel = input<string>('');
}
```

Consumers of `ChartWrapperComponent` never see `NgxChartsModule`. When the library eventually ships standalone exports, update the wrapper internals without changing its public API.

### Providing Route-Level Services with `providers` on Route Config

Without NgModules, scoped providers live on the route definition:

```typescript
// apps/remote-analytics/src/app/analytics.routes.ts
import { Routes } from '@angular/router';
import { AnalyticsDataService } from './services/analytics-data.service';
import { ANALYTICS_CONFIG, AnalyticsConfig } from './analytics.config';

const analyticsConfig: AnalyticsConfig = {
  refreshInterval: 30_000,
  maxDataPoints: 500,
};

export const analyticsRoutes: Routes = [
  {
    path: '',
    providers: [
      AnalyticsDataService,
      { provide: ANALYTICS_CONFIG, useValue: analyticsConfig },
    ],
    children: [
      {
        path: '',
        loadComponent: () =>
          import('./dashboard/dashboard.component').then(
            (m) => m.DashboardComponent
          ),
      },
      {
        path: ':botId/report',
        loadComponent: () =>
          import('./report/report.component').then(
            (m) => m.ReportComponent
          ),
      },
    ],
  },
];
```

The `providers` array on a route creates an environment injector scoped to that route and its children. `AnalyticsDataService` is instantiated once when the route activates and destroyed when the user navigates away. This replaces the pattern of creating a "feature module" with `forRoot()` providers.

### Dynamic Component Rendering with Standalone Components

Standalone components can be created dynamically without `NgModuleRef`:

```typescript
// libs/shared/util-dynamic-render/src/lib/dynamic-host.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  ViewContainerRef,
  input,
  effect,
  inject,
  Type,
} from '@angular/core';

@Component({
  selector: 'mfe-dynamic-host',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: ``,
})
export class DynamicHostComponent {
  private readonly vcr = inject(ViewContainerRef);
  readonly component = input.required<Type<unknown>>();

  constructor() {
    effect(() => {
      this.vcr.clear();
      this.vcr.createComponent(this.component());
    });
  }
}
```

`createComponent()` works directly with standalone components. No `componentFactoryResolver` (removed), no module reference needed.

## Testing

```typescript
// libs/shared/ui-components/src/lib/brand-badge/brand-badge.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { signal } from '@angular/core';
import { describe, it, expect, beforeEach } from 'vitest';
import { BrandBadgeComponent } from './brand-badge.component';
import { BRAND_TOKEN, Brand } from '@mfe/shared/types';

describe('BrandBadgeComponent', () => {
  let fixture: ComponentFixture<BrandBadgeComponent>;
  const mockBrand = signal<Brand>({
    id: 'widebot',
    name: 'WideBot',
    primaryColor: '#ff5200',
  });

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [BrandBadgeComponent],
      providers: [{ provide: BRAND_TOKEN, useValue: mockBrand }],
    }).compileComponents();

    fixture = TestBed.createComponent(BrandBadgeComponent);
    fixture.detectChanges();
  });

  it('renders the brand name', () => {
    const el: HTMLElement = fixture.nativeElement;
    expect(el.textContent?.trim()).toBe('WideBot');
  });

  it('sets data-brand attribute', () => {
    const span = fixture.nativeElement.querySelector('.brand-badge');
    expect(span.getAttribute('data-brand')).toBe('widebot');
  });

  it('updates when brand signal changes', () => {
    mockBrand.set({
      id: 'hulul',
      name: 'Hulul',
      primaryColor: '#3434ff',
    });
    fixture.detectChanges();

    const el: HTMLElement = fixture.nativeElement;
    expect(el.textContent?.trim()).toBe('Hulul');
  });
});
```

Testing standalone components is simpler than module-based components. `TestBed.configureTestingModule` uses `imports` with the component directly — no need to declare it in a testing module. Mock only the providers the component injects.

```bash
nx test shared-ui-components
```

## Related Topics

- [25. signal(), computed(), effect()](./025-signal-computed-effect.md) — reactive primitives used inside standalone components for state management
- [27. input(), output(), model()](./027-input-output-model.md) — signal-based component API that replaces decorators
- [31. @if, @for, @switch, @empty](./031-built-in-control-flow.md) — built-in control flow that requires no imports in standalone components
- [32. @defer](./032-defer-lazy-rendering.md) — lazy rendering that loads standalone components on demand
- [35. inject(), DestroyRef, takeUntilDestroyed()](./035-inject-destroyref-takeuntildestroyed.md) — dependency injection primitives used in standalone components
