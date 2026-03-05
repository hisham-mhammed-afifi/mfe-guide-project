# MFE Guide Project — Claude Code Instructions

## What This Project Does

Generates a complete developer guide: 401 topics across 32 domains for building MFE platforms with NX 22 + Angular 21. Each topic gets its own markdown file — not a summary, a production-grade reference a senior engineer would actually bookmark.

The only command is `/next`. It finds the lowest-numbered topic without a guide file, researches it, and writes it.

---

## Project Layout

```
mfe-guide-project/
├── CLAUDE.md                  ← You are reading this
├── source/
│   └── topics.md              ← All 401 topics — the source of truth
├── guides/
│   ├── 01-nx-workspace/
│   │   ├── 001-workspace-structure.md
│   │   └── 002-project-graph.md
│   ├── 02-angular-21-core/
│   └── ...
└── .claude/
    └── commands/
        └── next.md            ← /next command definition
```

---

## Domain Folder Names

Every domain maps to exactly one folder name. Use this table — do not invent names.

| Domain | Folder |
|--------|--------|
| 1 | `01-nx-workspace` |
| 2 | `02-angular-21-core` |
| 3 | `03-mfe-architecture-patterns` |
| 4 | `04-module-federation` |
| 5 | `05-native-federation` |
| 6 | `06-nx-library-architecture` |
| 7 | `07-shell-bootstrap` |
| 8 | `08-design-system-tokens` |
| 9 | `09-angular-cdk` |
| 10 | `10-routing` |
| 11 | `11-auth` |
| 12 | `12-state-management` |
| 13 | `13-forms` |
| 14 | `14-http-realtime` |
| 15 | `15-cross-mfe-communication` |
| 16 | `16-performance` |
| 17 | `17-storybook` |
| 18 | `18-unit-testing` |
| 19 | `19-e2e-testing` |
| 20 | `20-typescript` |
| 21 | `21-rxjs` |
| 22 | `22-security` |
| 23 | `23-observability` |
| 24 | `24-error-handling` |
| 25 | `25-pwa` |
| 26 | `26-cicd` |
| 27 | `27-accessibility` |
| 28 | `28-i18n` |
| 29 | `29-multi-tenancy` |
| 30 | `30-governance` |
| 31 | `31-dx` |
| 32 | `32-advanced` |

---

## Guide Filename Convention

Three-digit zero-padded topic number, followed by a slugified title (lowercase, hyphens, no special characters, max 50 chars).

Examples:
- Topic 1 → `001-workspace-structure.md`
- Topic 24 → `024-standalone-components.md`
- Topic 99 → `099-design-token-hierarchy.md`
- Topic 184 → `184-bff-pattern.md`

---

## How to Determine Which Topic Is Next

1. Read `source/topics.md` — it lists all 401 topics with their numbers
2. List all files currently in `guides/` recursively
3. Extract the topic number from each filename (the first 3 digits)
4. The next topic is the lowest number from 1–401 not in that set
5. Look up that number in `source/topics.md` to get the title and domain number
6. Use the domain number to get the folder name from the table above

---

## Research Process

For every topic, run these searches before writing a single word. Do not skip searches. Do not write from training data alone.

### Search Strategy by Topic Type

The right search angles depend on the category of topic:

**Angular API topics** (signals, guards, directives, pipes, lifecycle):
1. `site:angular.dev [api name]` — official Angular docs
2. `[api name] Angular 21 example` — community implementations
3. `[api name] migration pitfalls` — known issues
4. `[api name] NX monorepo` — NX-specific integration

**NX / tooling topics** (workspace, executors, generators, plugins):
1. `site:nx.dev [topic]` — official NX docs
2. `[topic] NX 22` — release-specific content
3. `[topic] github example monorepo` — real workspace configs
4. `[topic] common mistakes` — community experience

**Architecture / pattern topics** (MFE patterns, state, routing, auth):
1. `[pattern name] micro frontend Angular` — architecture guidance
2. `[pattern name] production example 2024 OR 2025` — real implementations
3. `[pattern name] pitfalls` — known failure modes
4. `[pattern name] NX Angular monorepo` — NX context

**CSS / design system topics** (tokens, theming, RTL, animations):
1. `[topic] CSS custom properties` — CSS-specific docs
2. `[topic] Angular` — Angular integration
3. `[topic] multi-brand theming` — brand-switching patterns
4. `[topic] browser support` — compatibility reality

**Testing topics** (Vitest, Playwright, Storybook):
1. `site:vitest.dev [topic]` or `site:playwright.dev [topic]` — official docs
2. `[topic] Angular 21` — Angular-specific testing
3. `[topic] NX` — NX integration
4. `[topic] example` — concrete test patterns

After each search, fetch the full page of the 2 most relevant results. Snippets are not enough.

### Source Hierarchy

Prefer in this order:
1. Official docs (angular.dev, nx.dev, vitest.dev, playwright.dev)
2. Angular team members' posts (Alex Rickabaugh, Minko Gechev, Jeremy Elbourn)
3. NX team posts (Juri Strumpflohner, Victor Savkin)
4. Known community experts (Manfred Steyer, Natalia Venditto)
5. High-quality GitHub repositories with recent commits
6. Stack Overflow — only answers from 2023 or later

Reject any source that shows NgModule-first patterns, class-based guards, or zone.js as a requirement without explicitly labelling it as legacy.

---

## Guide Template

Every guide must use exactly this structure. Do not add sections. Do not remove sections. If a section genuinely does not apply, write one sentence explaining why.

---

TEMPLATE START

# [N]. [Topic Title]

> **Domain:** [Domain Name] | **Stack:** [relevant technologies] | **Last verified:** Angular 21 / NX 22

## Overview

[2–3 sentences. What this is, why it matters in an MFE context, what problem it solves. No marketing language.]

## Core Concepts

[Foundational theory in prose. Define terms. Cover the mental model before any code. Minimum 300 words. Readable by a competent Angular developer who has never touched this specific topic.]

## Implementation

### [Descriptive sub-heading]

[Explain what this sub-section implements, then provide complete runnable code.]

### [Next sub-heading]

[Continue with the next meaningful step or variant. Minimum 2 sub-sections.]

## NX Monorepo Integration

[How this topic fits in an NX workspace. Include: which library type holds this code, generator commands with full flags, project.json config snippets, file paths using the domain/type convention.]

## Multi-Brand Considerations

[How this applies to WideBot (orange #ff5200, 0.625rem radius), Hulul (blue #3434ff, 0.75rem radius), AQL (purple #9900ff, 0.875rem radius). Be specific — not generic theming advice. Include how brand signal or data-brand attribute affects this topic.]

## Common Pitfalls

[Exactly 3–5 pitfalls. For each: name it, show what the wrong code or approach looks like, explain why it breaks, show the correct approach. Pitfalls must be real and non-obvious — not "don't forget to import".]

## Advanced Patterns

[At least one pattern that goes beyond the official docs. Edge cases, performance nuances, architectural combinations, things you only learn from building at scale.]

## Testing

[How to test this. Include at least one complete code example using Vitest (unit) or Playwright (E2E) as appropriate. Show the test setup, not just the assertion.]

## Related Topics

- [N. Topic name] — [one sentence on how it connects]
- [N. Topic name] — [one sentence on how it connects]

TEMPLATE END

---

## Code Standards

Every code block must follow all of these rules:

**Angular version**
- Standalone components only — no NgModule unless the topic is specifically about NgModule migration/removal
- `inject()` function for dependency injection — not constructor injection
- Functional guards: `CanActivateFn`, `CanMatchFn`, `CanDeactivateFn` — never `CanLoad` (removed) or class-based guards
- Functional resolvers: `ResolveFn<T>`
- Functional interceptors: `HttpInterceptorFn` — never class-based `HttpInterceptor`

**Change detection**
- `provideZonelessChangeDetection()` in all bootstrap examples — never `provideAnimations()` as the only provider (deprecated)
- All components must be compatible with zoneless — no reliance on Zone.js for triggering updates
- Use `OnPush` change detection strategy on all components

**Signals**
- Prefer `signal()`, `computed()`, `effect()` over RxJS Subject/BehaviorSubject for component and service state
- Use `input()`, `output()`, `model()` for component APIs — not `@Input()` / `@Output()` decorators
- Use `viewChild()`, `viewChildren()` — not `@ViewChild()` / `@ViewChildren()` decorators

**Lifecycle**
- Use `afterNextRender()` for one-time post-render DOM work (runs once after first render)
- Use `afterRender()` for recurring post-render work
- Do NOT replace `ngOnInit` with `afterNextRender()` — they are different. `ngOnInit` fires after inputs are bound; `afterNextRender` fires after DOM paint. For reading injected dependencies or inputs on component creation, use the constructor body or `inject()` at field initialisation time.

**Imports and paths**
- Every code block includes all import statements
- Use NX path aliases (`@mfe/shared/types`) — never relative paths across library boundaries
- No `any` type — use `unknown` and narrow, or proper generics

**Deprecated API flagging**
- If an example must show a transitional/legacy API, add `// DEPRECATED in Angular 21 — use X instead`

---

## Platform Context

All guides are written for this specific platform.

**Product:** WideBot SaaS platform — chatbot builder with three brands:
- WideBot: `#ff5200` orange, `0.625rem` border radius, 16px base type scale
- Hulul: `#3434ff` blue, `0.75rem` border radius, 16px base type scale
- AQL: `#9900ff` purple, `0.875rem` border radius, 14px base type scale

**Multi-tenancy:** Bot ID in URL (`/:botId/feature`). Each bot belongs to a tenant with its own config, permissions, and feature flags.

**Architectural rules:**
- Brand resolved from `window.location.hostname` — synchronous from bundled map, API call is validation only
- Tenant resolved from `/:botId/` URL segment
- Shell owns: auth tokens, brand signal, tenant signal, locale signal, permission matrix
- Remotes are independently deployable — no remote imports from another remote, only from `libs/shared/`
- `InjectionToken<Interface>` contracts in `libs/shared/types/` — remotes consume tokens, not concrete shell classes

**Full stack:**
- Angular 21, zoneless, standalone, signals-first
- NX 22 with TypeScript Project References (`ts-solution` preset)
- Module Federation: Rspack (`@nx/rspack-angular`) for new remotes, Webpack for legacy
- `@jsverse/transloco` for runtime i18n (RTL Arabic required)
- `angular-auth-oidc-client` v21 for OIDC / PKCE
- NgRx Signals Store for shared state
- Vitest (Angular 21 native, no Analog adapter needed)
- Playwright for E2E
- Storybook 10

---

## Quality Checklist

Before writing the file, verify the guide passes every item:

- Every code example includes all imports
- No NgModule, no class-based guards, no zone.js assumptions
- `ngOnInit` is not replaced with `afterNextRender()` anywhere
- NX section has actual file paths and generator commands
- Multi-Brand section mentions WideBot / Hulul / AQL specifically
- At least one pitfall is specific to MFE context (not generic Angular advice)
- Advanced Patterns section contains something not in the official docs
- All NX CLI examples use NX 22 syntax (`nx graph --affected` not `nx affected:graph`)
