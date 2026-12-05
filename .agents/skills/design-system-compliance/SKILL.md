---
name: W.ai Design System Compliance
description: Enforce strict adherence to W.ai's design system (DESIGN.md) when making visual or front-end changes. Ensures consistent use of tokens, layouts, and component patterns.
---

# Design System Compliance

## Purpose

This skill helps agents apply **DESIGN.md** correctly when modifying layouts, CSS, or visual components. Use it whenever you edit templates, stylesheets, or add new UI elements.

## When to Use

- Editing `_layouts/`, `_includes/`, or any HTML template
- Modifying `assets/main.scss`, `assets/post.css`, or `assets/home.css`
- Adding new components or UI patterns
- Changing colors, typography, spacing, or shadows
- Working on cards, buttons, navigation, or any visual element

## Design Source of Truth

**Primary reference:** [`DESIGN.md`](../../../DESIGN.md) at repo root

This file is the complete, authoritative design specification. All visual changes must align with its rules, tokens, and patterns.

## Core Principles (from DESIGN.md §2)

1. **Content先于界面** (Content before interface): Only one visual focus per viewport. No decorative gradients, halos, or competing animations.
2. **可核对** (Verifiable): Tables scroll horizontally, never compress. Citations and sources must be clearly readable.
3. **克制而有细节** (Restrained with detail): Build hierarchy with whitespace, font weight, and color—not lines, badges, or ornaments.
4. **明暗一致** (Light/dark parity): Every component must work in both themes using only design tokens.
5. **阅读优先的动效** (Reading-first motion): Animate only state changes (hover, expand, copy success), not entry/scroll effects. Respect `prefers-reduced-motion`.

## Design System Tokens

All colors, fonts, spacing, radii, and shadows come from CSS custom properties in `assets/main.scss`. **Never hardcode color hex values or px spacing.** Use tokens:

### Colors

| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| `--bg-primary` | `#f8f7f4` | `#0a0a0b` | Page background |
| `--bg-card` | `#ffffff` | `#141415` | Card surfaces |
| `--bg-tertiary` | `#f0efec` | `#1a1a1c` | Chip backgrounds, inline code background |
| `--bg-code` | `#1e1e2e` | `#0d1117` | Code block background (fixed, no theme switch) |
| `--text-heading` | `#1f2937` | `#e4e4e7` | Headings |
| `--text-primary` | `#374151` | `#d4d4d8` | Body text |
| `--text-secondary` | `#6b7280` | `#8a8a93` | Descriptions, captions |
| `--text-tertiary` | `#6b7280` | `#8a8a93` | Auxiliary info (dates, footer) |
| `--accent` | `#4f46e5` | `#6d6ce8` | Primary interactive color |
| `--accent-light` | `#6366f1` | `#9b9bf5` | Hover states, brighter accents |
| `--hairline` | `rgba(17,24,39,0.07)` | `rgba(255,255,255,0.08)` | Default borders (cards, images) |
| `--border-color` | `#e5e7eb` | `#222224` | Stronger borders (inputs, dropdowns) |
| `--border-light` | `#f3f4f6` | `#1a1a1c` | Navbar bottom, separator lines |

**Accent color阶 (indigo):** `--c-accent-50` through `--c-accent-900` (see DESIGN.md §3.1). Use for table headers, progress bars, filters.

**Semantic colors:** `--c-success`, `--c-warn`, `--c-danger`, `--c-info` plus their `-bg` variants. Only use with accompanying text, never color alone.

### Typography

**Fonts:**
- Body/UI: `--font-sans` (Inter + system fallbacks)
- Code: `--font-mono` (JetBrains Mono + fallbacks)
- Brand wordmark: Space Grotesk (not tokenized; write `'Space Grotesk', var(--font-sans)`)

**Font sizes:** `--fs-xs` (0.78rem), `--fs-sm` (0.88rem), `--fs-base` (1.03125rem = 16.5px), `--fs-md` (1.15rem), `--fs-lg` (1.32rem), `--fs-xl` (1.55rem), `--fs-2xl` (1.9rem), `--fs-3xl` (2.2rem).

**Body text:** 16.5px (`--fs-base`), line-height 1.85, letter-spacing 0.01em.  
**Article measure:** `max-width: 40em` (~660px, ~40 Chinese characters per line). Do not widen.

### Spacing (8px grid)

| Token | Value | Typical use |
|-------|-------|-------------|
| `--sp-1` | 0.25rem (4px) | Icon-text gap, tag vertical padding |
| `--sp-2` | 0.5rem (8px) | Tight spacing, tag horizontal padding |
| `--sp-3` | 0.75rem (12px) | Small card padding, icon button padding |
| `--sp-4` | 1rem (16px) | Standard card padding, small block spacing |
| `--sp-5` | 1.5rem (24px) | Code block horizontal padding, medium block spacing |
| `--sp-6` | 2rem (32px) | Code block vertical margin, large block spacing |
| `--sp-7` | 2.5rem (40px) | Reserved |
| `--sp-8` | 3rem (48px) | Article header top margin, footer padding |

**Rule:** Only use multiples of 4px. No 3px, 5px, 7px, or 13px values.

### Radii

| Token | Value | Use |
|-------|-------|-----|
| `--radius-xs` | 4px | Inline tags |
| `--radius-sm` | 8px | Icon buttons, secondary buttons |
| `--radius-md` | 12px | Dropdown menus, blockquotes, video containers |
| `--radius-lg` | 16px | **Default for cards**, cover images, code blocks, search box |
| `--radius-pill` | 999px | Pill tags, filter chips, circular icon buttons |

### Shadows

| Token | Light | Dark | Use |
|-------|-------|------|-----|
| `--shadow-soft` | `0 1px 2px rgba(17,24,39,.04), 0 2px 6px rgba(17,24,39,.05)` | Same with `.3/.35` | Tables, blockquotes (规范目标) |
| `--shadow-float` | `0 2px 8px rgba(17,24,39,.06), 0 8px 24px rgba(17,24,39,.07)` | Same with `.4/.45` | Code blocks |
| `--shadow-card` | `0 1px 3px rgba(17,24,39,.05), 0 6px 16px rgba(17,24,39,.06)` | Same with `.35/.4` | General card shadow |
| `--shadow-sm/md/lg` | `0 1px 3px 6%` / `0 4px 12px 8%` / `0 10px 25px 10%` | Darker variants | Utility shadows |
| `--accent-glow` | `rgba(79,70,229,.16)` | `rgba(109,108,232,.28)` | Hover glow on solid accent buttons |

**z-index ladder (scattered values, follow existing):**
- TOC: 100
- Navbar, back-to-top: 1000
- Reading progress bar, hamburger: 1001
- Dropdown menus: 1100
- Share modal: 2000
- Search modal: 9999

New layers: place between 1100–2000. Never exceed 2000.

## Component Standards (from DESIGN.md §7)

### Cards

- Base: `--bg-card` background, `1px --hairline` border, `--radius-lg`, soft shadow
- Hover: lift 2–3px, slightly darker border, image scales to 1.02 (500ms)
- Mobile: all cards stack vertically, thumbnail heights 140–200px, truncate excerpts

**Types:**
- Weekly lead card: image-top-text-below, image 258px high (220px <1180px), title 1.45rem, 3-line clamp
- Weekly row card: left image 132px + right text, min-height 116px, title 0.95rem, 2-line clamp
- Featured card: left image 52% + right text, min-height 320px, `★ 精选` pill in top-right
- Article card: image-top-text-below, image 190px (140px mobile), meta line "日期 · 分类 + 阅读时长", bottom-left "阅读全文 →", bottom-right max 2 tags

Entire card is one `<a>`, do not nest links inside.

### Buttons

- **Secondary** (`.page-btn`): card background, `1px --border-color`, `--radius-sm`, `--accent` text, 0.88rem; hover → solid `--accent` with white text
- **Solid accent**: `--accent` background, white text; hover → lift, add `--accent-glow` shadow
- **Icon button** (`.nav-icon-btn`): no border, `--text-secondary` with 0.75 opacity; hover → opaque, `--bg-tertiary`, lift 1px
- **Circular share button** (`.share-btn`): 40px circle, card background, `1px --hairline`; hover → fill platform brand color, white icon, lift 2px; mobile 44px min

Hover lift ≤ 2px. Keyboard focus: 2px `--accent` outline, 2px offset. Disabled: reduce opacity, `cursor: not-allowed`.

### Navigation (`.navbar`)

- Height: 66px desktop, 56px mobile; bottom: `1px --border-light`
- Background: `rgba(255,255,255,.98)` with 16px blur (dark: `rgba(10,10,11,.96)`); fallback to opaque if no blur support
- Brand wordmark left, navigation items center, icon buttons (search, theme) right
- Nav items: 0.92rem / 500, padding `8px 16px`; hover → `--text-heading`, 1.5px bottom underline expands from center; current item → `--accent` underline, weight 600
- Dropdowns ("文章", "周报"): min-width 200px, `--radius-md`, padding 6px; items 0.88rem, hover → `--bg-tertiary`, text `--accent`
- Mobile: hamburger menu, vertical drawer, accordion submenu (+ button), all items min-height 44px

### Blockquotes

**规范目标 (target spec, DESIGN.md §7.6):**
- Left: 3px solid `--accent` bar
- Background: `--accent` at 5% opacity (single color, no gradient)
- Right border-radius: `--radius-md`
- Padding: `1.25rem 1.6rem`
- Shadow: `--shadow-soft`
- No quotation marks, no gradient

**现行渲染 (current implementation):**
- Left: 4px solid `--accent` bar
- Background: `--accent` 4% → 2% gradient (will be changed)
- Right border-radius: `--radius-lg`
- Padding: `1.5rem 1.75rem`
- No shadow

New blockquotes: follow 规范目标. When refactoring, migrate to target spec.

### Tables

**Rules (DESIGN.md §2.2 & §7.6):**
- `table-layout: auto` (never `fixed`)
- Wrap in horizontally scrollable container (`.table-copy-scroll`), **never compress columns**
- Each column min-width 6em; first/last columns `white-space: nowrap`
- Cell line-height 1.6
- Top-right "复制" button (hide on touch devices)

**规范目标 styling:**
- Outer: `1px --hairline` border, `--shadow-soft`
- Header: `--c-accent-700` text (not uppercase), `--c-accent-50` gradient background, 1px light bottom line
- Rows: no lines between rows, even rows 3.5% `--accent` zebra background
- Hover: 4% `--accent` background

**现行渲染:**
- Outer: `1px --border-color`, `--shadow-sm`
- Header: `--accent` text, uppercase, letter-spacing 0.5px, 6% `--accent` background, 2px `--border-color` bottom line
- Rows: 1px `--border-color` between rows (last row none), even rows 2% `--accent` zebra, hover 4% `--accent`

New tables: follow 规范目标. Refactor: migrate to target.

### Code

**Inline code:**
- Font: `--font-mono`, weight 500
- **规范目标:** 0.85em, `--accent` 5–8% background, `1px --accent 16%` border, padding `0.12rem 0.45rem`
- **现行:** 0.88em, `--bg-tertiary`, `1px --border-color`, padding `0.2rem 0.5rem`

**Code blocks:**
- Background: `--bg-code` (#1e1e2e, never changes with theme)
- Border-radius: `--radius-lg` desktop, `--radius-sm` mobile
- Padding: top 1.5rem, left/right 1.75rem, bottom 1.5rem (mobile: 1rem all sides)
- Border: 1px semi-transparent white
- Shadow: `--shadow-float` (规范目标); current: `0 8px 24px rgba(0,0,0,.12)`
- Font-size: 0.85rem, line-height 1.7, text `#e2e8f0`
- Horizontal scroll
- Top-right "复制" button: appears on hover (desktop), always visible + 44px on touch
- **No line numbers, no window dots** (macOS-style three-dot chrome does not exist in current CSS)

### Images

- Border-radius: `--radius-lg`
- Margin: `2rem 0`
- **规范目标:** `1px --border-light` + subtle shadow
- **现行:** `--shadow-sm`
- Always `loading="lazy"`, `decoding="async"`
- Cover images (`.post-cover`): 16:9, left/right bleed 2rem, max-height 420px (220px mobile), bottom 100px black gradient mask for caption

### Separators

**现行:** Horizontal rules (`<hr>`) in article bodies are **hidden** (height/margin set to 0, semantic markup preserved). Section breaks rely on H2 top margin (2.6rem).

Do not add visible `<hr>` lines, diamond ornaments, or decorative separators.

## Forbidden Patterns (DESIGN.md §2.3)

**Never do:**
- Decorative gradients (text, buttons, backgrounds, halos, glassmorphism)
- Large-area `--accent` backgrounds or accent-colored headings
- Multiple solid accent elements in one viewport
- Bars, dots, or lines on article headings (H2/H3 should be clean)
- Display `<hr>` in article bodies
- Table row gridlines everywhere (use zebra striping)
- Colorful badges (difficulty, popularity, NEW tags)
- Large-area color blocks or通栏色带
- Compress table columns or word-wrap Chinese characters cell-by-cell
- Emoji as icons
- Entry animations, scroll-reveals, parallax, auto-carousels, looping decorative animations
- Bento box grid in article bodies (only for homepage/lists)
- Widen article container beyond 40em
- Use fourth font family

## Motion & Interaction (DESIGN.md §8)

**Durations:**
- `--dur-fast`: 150ms (color, border, opacity)
- `--dur`: 250ms (expand/collapse, dropdowns)
- `--dur-slow`: 400ms (TOC height transitions)
- `--ease`: `cubic-bezier(0.4, 0, 0.2, 1)`

**Hover:**
- Cards: lift 2px, slightly darker border, image scale 1.02 (500ms)
- Nav items: 1.5px underline expands from center (280ms)
- Text links: 1.5px underline expands left-to-right (300ms)

**Rules:**
- Only animate `transform` and `opacity` (except TOC collapse height)
- Max 1–2 animations per viewport, all express state changes
- No entry, scroll, parallax, auto-play, or looping decorations
- Respect `prefers-reduced-motion: reduce` (durations → 0.01ms, smooth-scroll off)

## Accessibility (DESIGN.md §10, WCAG 2.1 AA)

**Contrast:**
- Body text: ≥4.5:1
- Large text (≥24px or ≥19px bold): ≥3:1
- UI components/graphics: ≥3:1
- **Known issues (to fix):** `--text-tertiary` in both themes, deep-theme `--accent` on `--bg-card` are below threshold. For now: use `--text-tertiary` only for auxiliary info that context makes clear (repeated dates, footer), not for essential content (captions, sources, reading time).

**Keyboard & semantics:**
- All interactive elements: visible 2px `--accent` focus outline, 2px offset
- Touch targets: ≥44px × 44px, ≥8px spacing
- Semantic HTML: `<nav>`, `<main>`, `<article>`, `<time>`, `<figure>`, `<figcaption>`
- Buttons: `aria-label` for icon buttons, `aria-expanded` synced for toggles
- Modals: `role="dialog"`, `aria-modal`, trap focus, Esc to close, return focus on close
- Headings: continuous hierarchy (H1 → H2 → H3), one H1 per page
- Tables: `<th>` for headers, keyboard-scrollable horizontal containers
- Images: descriptive `alt`, decorative icons `aria-hidden="true"`
- Use consistent SVG icon set (Lucide or Heroicons), not emoji as icons

## Verification Checklist

Before committing visual changes:

- [ ] All colors use tokens (`--bg-*`, `--text-*`, `--accent*`, `--c-accent-*`), no hardcoded hex
- [ ] Spacing uses `--sp-*` tokens or multiples of 4px
- [ ] Radii use `--radius-*` tokens
- [ ] Shadows use `--shadow-*` tokens
- [ ] Typography uses `--fs-*` tokens and correct line-heights
- [ ] Component follows patterns in DESIGN.md §7
- [ ] No decorative gradients anywhere
- [ ] Works in both light and dark themes
- [ ] Hover states lift ≤2px and animate only `transform`/`opacity`
- [ ] Keyboard focus visible (2px `--accent` outline, 2px offset)
- [ ] Touch targets ≥44px on mobile
- [ ] Text contrast ≥4.5:1 (body), ≥3:1 (large/UI)
- [ ] Tables scroll horizontally, never compress
- [ ] Responsive at all four breakpoints (≤568px, 569–768px, 769–1199px, ≥1200px)
- [ ] No `<hr>` visible in article bodies
- [ ] No emoji as icons
- [ ] Respects `prefers-reduced-motion`

## References

- **Design spec:** `DESIGN.md` (sections 1–10)
- **CSS tokens:** `assets/main.scss` (lines 10–110 for :root, 795+ for dark theme)
- **Current AGENTS.md:** Development workflow, build commands, PR standards
- **Existing templates:** `_layouts/`, `_includes/` for pattern examples

---

**Golden rule:** When your rendered output conflicts with DESIGN.md, the design spec is correct. File an issue or note the discrepancy in your PR if you believe the spec itself needs updating.
