# High-Design Web App

Build a technically advanced, visually premium web application — SaaS dashboard, creative tool, or data product — from a DESIGN.md. Covers architecture decisions that make the visual quality sustainable at scale.

---

## Goal

A production-grade web app where the design system holds up across 30+ screens, handles real data, and still feels like a top-tier product. Not a landing page — a full application.

## Time

| Phase | Wall-clock |
|---|---|
| 1. Design system foundation | 30 min |
| 2. Core layout shells | 20 min |
| 3. Component library | 40 min |
| 4. Key screens (5 screens) | 60 min |
| 5. Data layer + loading states | 30 min |
| 6. Motion layer | 20 min |
| 7. Responsive + a11y pass | 20 min |
| **Total** | **~3.5 hours** |

## Inputs

- A `DESIGN.md` (any family in `/design-md/`)
- App brief: type, primary user, core action, data shape
- Tech stack preference (see step 1)

## Stack Decision

Pick one. Claude Design / Claude Code both handle all of them.

| Stack | Best for |
|---|---|
| **Next.js 14 + Tailwind + shadcn/ui** | SaaS, data dashboards, B2B tools |
| **Remix + CSS Modules** | Content-heavy apps, forms, mutations |
| **Vite + React + vanilla CSS** | Creative tools, canvas apps, max control |
| **Astro + React islands** | Mostly-static with interactive pockets |

For a premium design-forward product, avoid generic component libraries (MUI, Chakra) as a base — their overrides fight your DESIGN.md. Use shadcn/ui (headless) or write components from scratch.

## Steps

### 1. Design System Foundation

Generate the token file and global styles first, before any UI:

```
Using the attached DESIGN.md, generate a complete design token file for [stack].

Output:
  • /src/styles/tokens.css (CSS custom properties, all DESIGN.md values)
  • /src/styles/typography.css (font-face declarations, text-* utilities)
  • /src/styles/reset.css (modern reset: box-sizing, margin 0, etc.)
  • /src/styles/globals.css (imports above, base body styles)
  • /src/lib/tokens.ts (TypeScript constants mirroring CSS vars for JS animation)

Include:
  • Color roles (--bg, --text, --accent, --border, semantic states)
  • Spacing scale (4px base: 4/8/12/16/24/32/48/64/96/128)
  • Border-radius scale
  • Shadow scale (3 levels)
  • z-index scale (base/dropdown/modal/toast/overlay)
  • Transition presets (fast/base/slow with easing curves)
```

Validate: open tokens.css in browser DevTools, confirm all vars resolve.

### 2. Core Layout Shells

The three shells that every SaaS app needs:

```
Build three layout shell components using tokens.css (no hardcoded values).

AppShell — sidebar navigation app:
  • Sidebar: 240px, collapsible to 64px icon-rail, --bg-sidebar color
  • Header: 56px, sticky, search + user avatar
  • Content: fills remaining space, scrollable, max-width 1280px with auto margins
  • Mobile: sidebar becomes bottom sheet drawer, header stays

AuthShell — centered auth layout:
  • Centered card 480px, vertical padding 40px
  • Background: subtle noise texture or gradient per DESIGN.md
  • Brand logo top of card

FullBleedShell — canvas / creative tool layout:
  • Edge-to-edge, no padding
  • Floating toolbar (top or left), overflow hidden content area
  • Keyboard shortcut layer
```

### 3. Component Library

Generate the core 12 components that every app uses. Each must:
- Use only DESIGN.md tokens (no hardcoded values)
- Have `size` variants (sm / md / lg)
- Have state variants (default / hover / active / disabled / loading)
- Be keyboard accessible (focus ring, ARIA roles)

```
Build these components using the attached DESIGN.md and tokens.css:

Button — variants: primary / secondary / ghost / destructive / link
  Sizes: sm (32px) / md (40px) / lg (48px)
  States: default / hover / active / disabled / loading (spinner replaces label)

Input — text, password, search
  States: empty / filled / focused / error / disabled
  With label, helper text, error message

Select — native + custom dropdown
  With clear button, multi-select variant

Card — container component
  Variants: default (border) / elevated (shadow) / ghost (no border/shadow)
  Header / body / footer slots

Badge / Chip — status indicators
  Semantic colors: success / warning / danger / info / neutral

Table — data table
  Sortable columns, sticky header, row selection, pagination
  Loading skeleton that matches column widths

Tooltip — accessible, keyboard-triggerable
  Positions: top / bottom / left / right, auto-flip

Modal / Dialog — focus-trapped, dismissible
  Sizes: sm / md / lg / full

Drawer / Sheet — slides from right or bottom

Toast / Notification — auto-dismiss, stack

Avatar — image with fallback initials, size scale

Empty State — illustration slot + heading + CTA
```

### 4. Key Screens

Generate in this order to build on established patterns:

**Screen order:**

1. **Dashboard / Overview** — establishes the data-heavy pattern
2. **List / Index** (e.g., /projects, /users) — establishes table + filter pattern
3. **Detail / Show** — drilldown with sidebar or panel
4. **Create / Edit Form** — multi-step or single page
5. **Settings** — grouped sections, toggle-heavy

Prompt template per screen:

```
Build the [screen name] screen for [app type] using:
  • Attached DESIGN.md (source of truth for tokens)
  • AppShell layout (sidebar nav, [this nav item] active)
  • Components from step 3 (Button, Card, Table, etc.)

Page content:
  [describe the data this screen shows, 3–5 bullet points]

Key interactions:
  • [Primary action and what it triggers]
  • [Table sort / filter behavior]
  • [Inline edit or modal trigger]

Responsive: sidebar collapses at 768px, table becomes card list at 480px.
No hardcoded colors — use tokens only.
```

### 5. Data Layer + Loading States

```
Add a data layer to all screens:

1. Create /src/lib/api.ts — typed fetch wrapper with error handling.
2. Create /src/hooks/useQuery.ts — SWR or React Query wrapper.
3. For every screen:
   - Show skeleton (matching layout, not spinners) during load
   - Show empty state when array is length 0
   - Show error state with retry button on fetch failure
4. All skeletons use CSS animation: shimmer effect with
   background: linear-gradient(90deg, var(--bg-secondary) 25%, var(--bg-hover) 50%, var(--bg-secondary) 75%)
   background-size: 200% 100%
   animation: shimmer 1.4s infinite
```

### 6. Motion Layer

Premium apps feel alive. Add motion after layout is stable:

```
Add a motion layer using framer-motion (or CSS transitions if no React):

Page transitions:
  • Route change: opacity 0→1 + translateY(8px)→0, 200ms ease-out
  • Back navigation: reversed slide, 180ms

List items:
  • Stagger children: each 30ms delay, translateY(12px)→0, 250ms

Sidebar collapse:
  • Width 240px→64px, 200ms ease-in-out. Icons stay, labels fade.

Modal:
  • Scale 0.96→1 + opacity 0→1, 180ms. Backdrop fade 150ms.
  • Exit: scale 1→0.96 + opacity 1→0, 140ms.

Data updates:
  • Updated cell: background flash --accent-soft→transparent, 600ms
  • New row: height 0→auto + opacity 0→1, 200ms

Hover states (CSS only, no JS):
  • Cards: translateY(0)→translateY(-2px), box-shadow step-up, 150ms
  • Buttons: scale(1)→scale(0.98) on active, 80ms
```

### 7. Responsive + Accessibility Pass

```
Audit the complete app for:

Responsive:
  • 3 breakpoints: 480px (mobile), 768px (tablet), 1280px (desktop)
  • Sidebar → drawer at 768px
  • Table → card list at 480px
  • Typography scale: reduce one step at 480px

Accessibility (WCAG AA):
  • All interactive elements have focus-visible ring (2px --accent, 2px offset)
  • Color contrast: text --text on --bg ≥ 4.5:1. Check all combinations.
  • All form inputs have labels (not just placeholder)
  • All icons have aria-label or aria-hidden + adjacent text
  • Modal: focus trap, Escape closes, return focus on close
  • Table: role="table", th scope, sortable columns announce sort state

Performance:
  • No layout shift on load (reserve space for images/avatars)
  • Fonts: font-display: swap on all @font-face
  • Skeleton screens instead of spinners for content areas > 200px
```

## Architecture Principles

These keep the design quality from degrading as the codebase grows:

1. **Tokens everywhere.** No hardcoded hex values in component files. Lint with `stylelint-no-hardcoded-colors` or a custom ESLint rule.
2. **One source of truth.** `tokens.css` is the design system. No duplicate constants in JS.
3. **Component size budget.** Each component file < 150 lines. Larger = extract sub-components.
4. **State-driven styling.** Use `data-state` attributes + CSS attribute selectors, not class name juggling. `[data-state="loading"]` is more resilient than `className={isLoading ? 'btn-loading' : 'btn'}`.
5. **No magic numbers.** Every spacing value is a token: `var(--space-4)` not `margin: 16px`.

## Quality Checks

- [ ] Load any screen: inspector shows only CSS variable values, no hex literals
- [ ] Lighthouse Accessibility ≥ 95 on all screens
- [ ] Lighthouse Performance ≥ 85 (no unoptimized images, lazy load below fold)
- [ ] All screens have skeleton state and empty state
- [ ] Tab-navigate through a full user flow without a mouse
- [ ] Resize 1440px → 320px: no horizontal scroll, no text overflow
- [ ] Dark mode works if DESIGN.md specifies it
- [ ] All buttons and links have accessible names
- [ ] Type scale looks correct at 200% browser zoom

## Common Failures

- **Components feel "off-brand" despite DESIGN.md.** Cause: AI defaulted to generic component library styles for states. Fix: "The hover state uses a generic blue; replace with `var(--accent)` as defined in tokens.css."
- **Skeleton width doesn't match content.** Fix: use `width: [N]ch` or percentage widths on skeleton lines to roughly match real text lengths.
- **Motion feels cheap/janky.** Cause: linear easing. Fix: replace all `transition: 150ms linear` with `150ms cubic-bezier(0.16, 1, 0.3, 1)` (spring-like ease-out).
- **Token file diverges from DESIGN.md during iteration.** Fix: treat `tokens.css` as append-only during generation; never rename a variable mid-build.
- **Sidebar active state uses wrong token.** Fix: specify exact token in prompt: "Active nav item: `background: var(--bg-hover)`, `color: var(--accent)`."
