---
name: W.ai Responsive Layout
description: Ensure all UI components and pages work flawlessly across devices. Mobile-first responsive design patterns, breakpoint management, and testing for W.ai blog.
---

# Responsive Layout

## Purpose

This skill ensures all UI and content work correctly on every screen size, following W.ai's mobile-first responsive design principles (DESIGN.md §9). Use it when modifying CSS, layouts, or testing across devices.

## When to Use

- Modifying CSS or layout templates
- Adding new components or UI elements
- Fixing mobile display issues
- Working with tables, images, or wide content
- Testing across different viewport sizes
- Reviewing responsive behavior before committing

## Responsive Design Philosophy (DESIGN.md §9.3)

W.ai follows **mobile-first, content-focused** responsive design:

1. **Prioritize readability** at all screen sizes
2. **Never truncate or hide content** to "fit" layout
3. **Allow horizontal scrolling** for tables and code blocks (in containers, not page-wide)
4. **Maintain visual hierarchy** across breakpoints
5. **Preserve design system tokens** (spacing, typography) on all devices
6. **Touch-friendly interactions** on mobile (44px targets, 8px spacing)

## Breakpoint Standards (DESIGN.md §9.1)

W.ai uses **four breakpoints**. All new CSS must follow these:

| Breakpoint | Width | Key Changes |
|------------|-------|-------------|
| **Wide desktop** | ≥1200px | Fixed left TOC (232px wide, 20px from left); homepage container 1320px; weekly板 is "lead + sidebar + 3-column row" |
| **Small desktop / tablet landscape** | 769–1199px | TOC moves below cover as collapsible card; ≤980px article Bento → 2-column; ≤860px weekly板 → single-column row cards |
| **Tablet portrait / phone landscape** | 569–768px | Hamburger menu; all cards stack vertically; featured card → vertical; search box hides `⌘K` hint |
| **Phone** | ≤568px | Series导览卡 → 1 column; body text 16px / line-height 1.8; ≤375px body 15px (will be fixed to 16px), article title 1.625rem |

**Legacy values to avoid:** 1180px, 980px, 860px, 560px, 375px are scattered in current code. Refactors should consolidate to the four main breakpoints above.

## Media Query Pattern

Write **mobile-first** with `min-width` queries:

```css
/* Mobile base (≤568px): default styles */
.component {
  font-size: var(--fs-sm);
  padding: var(--sp-3);
}

/* Tablet portrait (≥569px) */
@media (min-width: 569px) {
  .component {
    padding: var(--sp-4);
  }
}

/* Small desktop (≥769px) */
@media (min-width: 769px) {
  .component {
    font-size: var(--fs-base);
  }
}

/* Wide desktop (≥1200px) */
@media (min-width: 1200px) {
  .component {
    padding: var(--sp-5);
  }
}
```

**Never** use `max-width` queries that hide content. Use them only for feature detection or combining with `min-width` for range targeting.

## Responsive Patterns by Component

### Typography Scaling

**Body text (DESIGN.md §4.2–4.3):**
- Desktop: 16.5px (`--fs-base`), line-height 1.85
- Mobile ≤568px: 16px, line-height 1.8 (規範目標); current also drops to 15px ≤375px (will be fixed to 16px minimum)

**Headings scale with `clamp()`:**
- Hero title: `clamp(2.1rem, 4.5vw, 3rem)` desktop, 1.85rem mobile
- Article title: `clamp(2.375rem, 4.2vw, 3rem)` desktop, `clamp(1.625rem, 7vw, 1.875rem)` mobile

**Rules:**
- Maintain 1.85 line-height for long-form content across breakpoints
- Never reduce body font below 16px
- Scale headings proportionally, not by fixed steps
- Chinese-English mixed text: same sizing (Inter for English, system for Chinese)

### Table Responsiveness

**Critical requirement (DESIGN.md §2.2 & §7.6):** Tables MUST scroll horizontally on narrow screens, never compress columns.

```css
.table-copy-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch; /* Smooth iOS scroll */
  margin: var(--sp-4) 0;
  border-radius: var(--radius-lg);
}

table {
  table-layout: auto; /* Never fixed */
  width: 100%;
}

th, td {
  min-width: 6em; /* Comfortable column width */
  padding: 0.5rem 0.75rem;
  line-height: 1.6;
}

th:first-child, td:first-child,
th:last-child, td:last-child {
  white-space: nowrap; /* Prevent wrapping in first/last columns */
}
```

**Testing:**
- Horizontal scroll appears on 320px viewport
- Zebra striping visible
- Table borders don't break
- No text truncation or cell overflow
- Copy button visible (desktop only)
- Table keyboard-scrollable (tab into container, arrow keys work)

### Code Block Handling

Code blocks must scroll horizontally, never word-wrap:

```css
pre {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  max-width: 100%;
  padding: 1.5rem 1.75rem;
  border-radius: var(--radius-lg);
}

@media (max-width: 768px) {
  pre {
    padding: 1rem;
    border-radius: var(--radius-sm);
    font-size: 0.8rem; /* From 0.85rem */
  }
}

code {
  white-space: pre; /* Preserve formatting */
  word-wrap: normal; /* Don't break code */
  tab-size: 2;
}
```

**Rules:**
- Never word-wrap code text
- Horizontal scroll for long lines
- Reduce padding on mobile (1rem all sides)
- Copy button: hover-visible desktop, always-visible 44px mobile
- Font size: 0.85rem desktop, 0.8rem mobile

### Image Responsiveness

```css
img {
  max-width: 100%;
  height: auto;
  display: block;
  margin: var(--sp-6) auto;
  border-radius: var(--radius-lg);
}

.post-cover {
  aspect-ratio: 16 / 9;
  max-height: 420px;
  object-fit: cover;
  margin-left: -2rem;
  margin-right: -2rem;
  border-radius: var(--radius-lg);
}

@media (max-width: 768px) {
  .post-cover {
    max-height: 220px;
    margin-left: 0;
    margin-right: 0;
  }
}
```

**Standards:**
- Images never overflow container
- Maintain 16:9 aspect ratio for covers
- Lazy load with `loading="lazy"`, `decoding="async"`
- Local storage only (no external CDN dependency)
- Mobile: reduce cover height, remove negative margins

### Navigation & Menus

**Desktop (≥769px):**
- Horizontal nav bar, 66px height
- Items inline: brand left, links center, icons right
- Dropdowns: min-width 200px, `--radius-md`, items 0.88rem

**Mobile (≤768px):**
- Height: 56px
- Hamburger button (top-right, 44×44px, z-index 1001)
- Full-screen vertical drawer: slides in from right
- Accordion submenus: `+` button expands/collapses
- All items min-height 44px (thumb-friendly)
- Close on item click or Esc

```css
.nav-link {
  min-height: 44px; /* iOS touch guideline */
  padding: var(--sp-2) var(--sp-3);
  display: flex;
  align-items: center;
}

@media (max-width: 768px) {
  .nav-link {
    min-height: 44px;
    padding: 12px 16px;
  }
}
```

### Spacing Adjustments

Use design system spacing with responsive overrides:

```css
.section {
  padding: var(--sp-4); /* Mobile: 16px */
}

@media (min-width: 769px) {
  .section {
    padding: var(--sp-6); /* Tablet: 32px */
  }
}

@media (min-width: 1200px) {
  .section {
    padding: var(--sp-8); /* Desktop: 48px */
  }
}
```

**Maintain 8px grid** (`--sp-*` tokens) across all breakpoints. Mobile and desktop differ in scale (sp-4 vs sp-6), not in grid base.

### Reading Width & Container Optimization

**Article body (DESIGN.md §4.4 & §5.2):**
- Max-width: **40em** (~660px, ~40 Chinese characters per line)
- Never widen to 46em or 800px (old values being phased out)

```css
.post-content {
  max-width: 40em;
  margin: 0 auto;
  padding: 0 var(--sp-4);
}

@media (min-width: 769px) {
  .post-content {
    padding: 0 var(--sp-5);
  }
}
```

**Container widths (DESIGN.md §5.2):**
- General: 1100px (`--container-wide`)
- Homepage: 1320px
- Article/list pages: 920px (list), 800px (article shell), 40em (~660px, body)
- Hero text: 640px
- Search box: 480px

**Optimal line length:** 60–80 characters per line = ~40 Chinese characters = 40em container.

## Grid & Layout Patterns

### Homepage Layout (DESIGN.md §5.3 & §11.1)

**≥1200px (wide desktop):**
- Hero: centered single column, search box 480px
- Weekly板: `3fr / 2fr` two-column (lead + sidebar), plus 3-column row below
- Featured card: left image 52% + right text
- Article Bento: 4-column base grid, first card spans 2×2, next two span 2×1 each, rest span 2×1

**≤1199px:**
- Weekly板 → single column row cards

**≤980px:**
- Article Bento → 2-column equal-width grid, first card no longer enlarged

**≤860px:**
- Weekly板 sidebar disappears, all row cards

**≤768px:**
- Featured card → vertical (image top, text below)
- All cards stack, 1 column

**≤560px:**
- Series导览卡 → 1 column (from 3 columns ≥860px, 2 columns ≥560px)

### Article Page Layout (DESIGN.md §5.3 & §11.2)

**≥1200px:**
- Left fixed TOC: width 232px, left 20px, sticky
- Article content: centered 40em

**<1200px:**
- TOC moves below cover as collapsible card
- Full-width article shell (800px max), content still 40em

**≤768px:**
- TOC default collapsed
- All single column

### List Page Layout (DESIGN.md §5.3 & §11.4)

**≥769px:**
- First post: tall vertical featured card (image 300px)
- Rest: horizontal row cards (left thumbnail 200px + right text)

**≤768px:**
- All cards vertical
- Thumbnails: 180px (row cards), 200px (lead card)
- Excerpts hidden or reduced to 2 lines

## Component-Specific Responsive Rules

### Cards

**Desktop:**
- Cards maintain designed aspect ratios
- Excerpts: 2–4 lines
- Hover effects: lift 2px, image scale 1.02

**Tablet (≤768px):**
- All horizontal cards → vertical
- Thumbnails: fixed heights (140–200px)
- Excerpts: reduce to 2 lines or hide
- Padding: reduce from 20–32px to 14–22px

**Mobile (≤568px):**
- Full-width cards
- Title font size: reduce 10–20%
- Meta info: single line, may wrap
- Tags: max 2 visible
- Hover effects: disabled (touch has no hover)

### Sidebars & Columns

**General rule:** Stack columns vertically on mobile.

- **Article TOC:** ≥1200px fixed left, <1200px below cover
- **Homepage weekly sidebar:** ≥860px beside lead card, <860px stacked below
- **Footer:** ≥769px one horizontal row (brand + tagline, links, copyright); ≤768px two compact rows. Touch link targets ≥44×44px

### Touch Targets (DESIGN.md §9.3 & §10)

**Minimum size:** 44×44px (iOS Human Interface Guidelines)  
**Minimum spacing:** 8px between targets

**Examples:**
- Mobile nav items: 44px min-height
- Mobile hamburger button: 44×44px
- Mobile back-to-top: 44px circle
- Mobile code/table copy buttons: 44px square (always visible, not hover-only)

```css
@media (max-width: 768px) {
  .icon-btn {
    min-width: 44px;
    min-height: 44px;
    padding: 10px;
  }
}
```

## Testing Checklist

Before committing layout changes, test at **all four breakpoints**:

### Visual Testing

- [ ] **≤375px** (iPhone SE, narrow phone): Text readable, no horizontal page scroll, touch targets ≥44px
- [ ] **≤568px** (standard phone): Body 16px, cards stack, tables/code scroll horizontally
- [ ] **569–768px** (tablet portrait): Hamburger menu works, all cards vertical, search box functional
- [ ] **769–1199px** (small desktop): Navigation horizontal, TOC below cover, Bento 2-column
- [ ] **≥1200px** (wide desktop): Fixed left TOC, weekly板 2-column, article Bento full grid

### Functional Testing

- [ ] Tables scroll horizontally on mobile, no column crush
- [ ] Code blocks scroll without breaking layout
- [ ] Images scale properly, maintain aspect ratio
- [ ] Navigation usable with touch (mobile) and mouse (desktop)
- [ ] No horizontal page scroll (except inside table/code containers)
- [ ] Text remains readable at all sizes (≥16px body)
- [ ] Spacing follows 8px grid (`--sp-*` tokens)
- [ ] Links/buttons have adequate touch targets (≥44px mobile)
- [ ] Hamburger menu opens/closes, accordion submenus expand
- [ ] TOC appears/collapses correctly, scrolls active item into view

### Content Testing

- [ ] Typography hierarchy clear on mobile (H2 distinguishable from H3)
- [ ] No content hidden or truncated (except intentional 2–3 line clamps on card titles/excerpts)
- [ ] Blockquotes readable on narrow screens
- [ ] Lists have proper indentation, don't overflow
- [ ] Headers don't overflow or wrap awkwardly
- [ ] Cover images display (not broken 404s)
- [ ] Search modal works on mobile, keyboard shortcuts disabled (or adapted)

### Performance Testing

- [ ] Images lazy load (`loading="lazy"`)
- [ ] No layout shift during load (width/height declared or aspect-ratio set)
- [ ] Smooth scrolling on touch devices (no jank)
- [ ] Animations respect `prefers-reduced-motion`
- [ ] No jank during card hover animations (use `transform`, not `margin`/`width`)

## Common Responsive Issues & Solutions

### Issue: Table Text Crushed on Mobile
**Wrong:** Table columns squeezed to fit viewport, Chinese characters wrap every 1–2 chars.  
**Solution:** Wrap table in `.table-copy-scroll` with `overflow-x: auto`, set `th,td { min-width: 6em }`, first/last columns `white-space: nowrap`.

### Issue: Code Block Breaks Layout
**Wrong:** Code wraps onto multiple lines, line numbers misalign.  
**Solution:** `pre { overflow-x: auto; } code { white-space: pre; word-wrap: normal; }`. Never word-wrap code.

### Issue: Touch Targets Too Small
**Wrong:** Icon buttons 32×32px or less on mobile.  
**Solution:** `@media (max-width: 768px) { .icon-btn { min-width: 44px; min-height: 44px; } }`

### Issue: Horizontal Page Scroll
**Wrong:** Element exceeds viewport, causes page-wide horizontal scroll bar.  
**Solution:** Set `overflow-x: hidden` on `body` only as last resort. Better: find offending element (often 100vw + padding, or fixed-width px value), use `max-width: 100%` or container queries.

### Issue: Font Too Small on Mobile
**Wrong:** Body text 14px or less on small screens.  
**Solution:** Minimum 16px body text on mobile. Current code drops to 15px ≤375px; this will be fixed to 16px minimum per DESIGN.md §13.4 item 8.

### Issue: Hidden Hover-Only Actions
**Wrong:** Copy button only visible on hover; mobile users never see it.  
**Solution:** On touch devices, make copy button always visible + 44px min size. Use `@media (hover: none)` or `@media (max-width: 768px)` to show permanently.

### Issue: Navbar Doesn't Stack on Mobile
**Wrong:** Desktop horizontal nav cramped into 320px, items overlap.  
**Solution:** `@media (max-width: 768px)` → hamburger menu + vertical drawer. All items min-height 44px.

### Issue: TOC Covers Content
**Wrong:** Fixed-left TOC overlays article text on narrow desktop (1000–1199px).  
**Solution:** Only fix TOC left ≥1200px. Below that, TOC is in document flow below cover.

## Browser & Device Support

**Minimum supported browsers (DESIGN.md §9):**
- iOS Safari 13+
- Chrome 90+ (desktop/mobile)
- Firefox 88+
- Edge 90+

**Modern CSS used:** Custom properties, Grid, Flexbox, `clamp()`, `aspect-ratio`, `backdrop-filter` (with fallback), `prefers-reduced-motion`.

**No IE11 support** required.

## Tools

1. **Browser DevTools:** Device emulation for viewport testing
2. **Jekyll serve:** Local preview server (`bundle exec jekyll serve`)
3. **Responsive Design Mode:** Firefox/Chrome DevTools, test at exact breakpoint px values
4. **Physical devices:** Test on actual iPhone/iPad/Android if available
5. **Lighthouse:** Check mobile performance/accessibility

## References

- **Design spec:** `DESIGN.md` (section 9: Responsive Behavior)
- **Breakpoints:** DESIGN.md §9.1
- **Touch targets:** DESIGN.md §9.3 & §10
- **CSS tokens:** `assets/main.scss` (responsive overrides scattered throughout)
- **Layout templates:** `_layouts/default.html`, `_layouts/single.html`
- **Current AGENTS.md:** Development workflow, testing requirements

---

**Remember:** Responsive design is not "mobile version vs desktop version." It's one continuous experience that adapts gracefully to any screen size while preserving content integrity and design system consistency. Tables and code scroll horizontally; everything else stacks or reflows.
