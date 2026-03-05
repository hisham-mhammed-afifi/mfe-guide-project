Build a React documentation viewer for a technical knowledge base titled:
"MFE with NX Monorepo + Angular 21"

The knowledge base has 32 domains and 401 topics. Each domain maps to one .md file
inside `src/docs/`. Filenames follow kebab-case matching the domain name
(e.g., `01-nx-22-workspace.md`, `02-angular-21-core.md`, etc.)

---

## Tech Stack
- Vite + React + TypeScript
- Tailwind CSS
- react-markdown + remark-gfm + rehype-highlight (github-dark theme)
- react-router-dom (hash router — no server required)

---

## File Loading
- Use `import.meta.glob('../docs/*.md', { as: 'raw', eager: true })`
- Parse domain number and title from each filename
- Sort domains numerically by prefix (01, 02 ... 32)

---

## Layout — 3-column on desktop, collapsible on mobile

### Left Sidebar (240px)
- App title at top: "MFE · NX · Angular 21"
- Domain count badge: "32 domains · 401 topics"
- Search input filtering domain names
- List of all 32 domains, numbered, with active highlight
- Collapses to hamburger drawer on mobile

### Center Content (flex-grow)
- Renders the selected domain's markdown
- Sticky domain title header with domain number badge
- Syntax-highlighted code blocks
- Proper table, blockquote, and task list rendering
- Each h2/h3 heading gets an anchor link (#) for deep-linking

### Right Sidebar (200px — desktop only)
- "On This Page" TOC auto-generated from h2 and h3 headings in the active doc
- Highlights currently visible section on scroll (IntersectionObserver)
- Hidden below lg breakpoint

---

## UX Details
- Persist last-visited domain in localStorage
- Light/dark mode toggle (stored in localStorage), default dark
- Reading progress bar at the very top of the viewport
- Smooth scroll to headings via TOC clicks
- CMD/CTRL+K opens a quick-search modal listing all 401 topics by domain

---

## Quick-Search Modal (CMD+K)
- Flat list of all topics extracted from each MD file (numbered list items)
- Fuzzy filter as user types
- Shows domain name as a group label
- Keyboard navigable (arrow keys + Enter)
- ESC to close

---

## Aesthetic Direction
- Dark-first developer docs aesthetic — think Rspack docs or Linear docs
- Font: "IBM Plex Mono" for code, "IBM Plex Sans" for UI (Google Fonts)
- Color palette: near-black background (#0d0d0f), white text, accent #4ade80 (green)
  for active states and badges
- Sidebar and right panel use a slightly lighter surface (#141418)
- Tight information-dense layout, minimal decorative elements

---

## Deliverables
- Full project scaffolded and runnable with `npm install && npm run dev`
- 3 sample .md files pre-populated using the actual topics from the reference:
  - `01-nx-22-workspace.md` — topics 1-23
  - `02-angular-21-core.md` — topics 24-48
  - `03-mfe-architecture-patterns.md` — topics 49-61
  Format each as a proper markdown document with domain title as h1, each topic as
  h2 with a 2-3 sentence explanation and relevant code snippets where applicable.
- `README.md` explaining how to add new domain .md files

---

## Reference: Domain list (for sidebar ordering)
01. NX 22 Workspace
02. Angular 21 Core
03. MFE Architecture Patterns
04. Module Federation — Webpack and Rspack
05. Native Federation
06. NX Library Architecture
07. Shell Bootstrap and Initialization
08. Design System and Tokens
09. Angular CDK
10. Routing Across MFEs
11. Authentication and Authorization
12. State Management
13. Forms
14. HTTP and Real-time
15. Cross-MFE Communication
16. Performance
17. Storybook 10
18. Unit Testing — Vitest (Angular 21 Default)
19. E2E Testing — Playwright
20. TypeScript at Scale
21. RxJS in the Signals Era
22. Security
23. Observability
24. Error Handling and Resilience
25. PWA and Offline
26. CI/CD and Deployment
27. Accessibility
28. Internationalization
29. Multi-Tenancy and Brand Resolution
30. Team Governance
31. Developer Experience
32. Advanced Topics