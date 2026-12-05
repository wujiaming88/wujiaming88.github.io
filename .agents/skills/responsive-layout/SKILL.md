# Responsive Layout

**Name:** W.ai Blog Responsive Layout  
**Description:** Ensure all UI components and pages work flawlessly across devices. This skill covers mobile-first design, breakpoint management, and responsive patterns specific to W.ai blog.

## When to Use This Skill

Use this skill when:
- Modifying CSS or layout templates
- Adding new components or UI elements
- Fixing mobile display issues
- Working with tables, images, or wide content
- Testing across different viewport sizes

## Responsive Design Philosophy

W.ai blog follows a **mobile-first, content-focused** approach:
- Prioritize readability on all screen sizes
- Never truncate or hide content to "fit" layout
- Allow horizontal scrolling for tables and code blocks
- Maintain visual hierarchy across breakpoints
- Preserve design system tokens (spacing, typography) on all devices

## Breakpoint Standards

### Core Breakpoints

```css
/* Mobile First Base: 320px+ */
/* Default styles apply here */

/* Tablet: 768px+ */
@media (min-width: 768px) {
  /* Tablet adjustments */
}

/* Desktop: 1024px+ */
@media (min-width: 1024px) {
  /* Desktop layout */
}

/* Large Desktop: 1440px+ */
@media (min-width: 1440px) {
  /* Wide screen optimizations */
}
```

### Usage Rules
1. Write mobile styles first (base layer)
2. Use `min-width` media queries to enhance for larger screens
3. Never use `max-width` queries that hide content
4. Test at: 320px, 375px, 768px, 1024px, 1440px

## Responsive Patterns

### 1. Typography Scaling

Base font size defined in design system: `16.5px`

```css
/* Mobile base */
body {
  font-size: var(--fs-base); /* 16.5px */
  line-height: 1.85;
}

/* Slightly larger on desktop for comfort */
@media (min-width: 1024px) {
  body {
    font-size: 17px;
    line-height: 1.85;
  }
}
```

**Rules:**
- Maintain 1.85 line-height across all breakpoints
- Scale headings proportionally
- Never reduce font size below 16px on mobile
- Chinese-English mixed text needs careful spacing

### 2. Table Responsiveness

**Critical requirement:** Tables MUST scroll horizontally on narrow screens, never compress.

```css
.table-wrapper {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch; /* Smooth scroll on iOS */
  margin: var(--sp-4) 0;
}

table {
  min-width: 600px; /* Prevent column crushing */
  width: 100%;
}

th, td {
  min-width: 100px; /* Column comfort zone */
  padding: var(--sp-2) var(--sp-3);
  white-space: nowrap; /* Prevent text wrapping in cells */
}
```

**Testing:**
- Verify horizontal scroll appears on 320px viewport
- Check zebra striping is visible
- Ensure table borders don't break
- Confirm no text truncation

### 3. Code Block Handling

Code blocks should scroll horizontally with preserved formatting:

```css
pre {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  max-width: 100%;
  padding: var(--sp-3);
  border-radius: 8px;
}

code {
  white-space: pre; /* Preserve formatting */
  word-wrap: normal; /* Don't break code */
}
```

**Rules:**
- Never word-wrap code
- Horizontal scroll for long lines
- macOS window dots visible on all screens
- Soft shadow maintained

### 4. Image Responsiveness

```css
img {
  max-width: 100%;
  height: auto;
  display: block;
  margin: var(--sp-4) auto;
}

/* Header overlay images */
.page-header {
  background-size: cover;
  background-position: center;
}
```

**Standards:**
- Images never overflow container
- Maintain aspect ratio
- Lazy load for performance
- Local storage only (no external CDN dependency)

### 5. Navigation and Menus

Mobile navigation should be:
- Touch-friendly (44px minimum target size)
- Easy to access with thumb
- Clear visual feedback on tap
- Collapsible to save space

```css
.nav-link {
  min-height: 44px; /* iOS touch target guideline */
  padding: var(--sp-2) var(--sp-3);
  display: flex;
  align-items: center;
}
```

### 6. Spacing Adjustments

Use design system spacing tokens with responsive overrides:

```css
.section {
  padding: var(--sp-4); /* Mobile: 32px */
}

@media (min-width: 768px) {
  .section {
    padding: var(--sp-6); /* Tablet: 48px */
  }
}

@media (min-width: 1024px) {
  .section {
    padding: var(--sp-8); /* Desktop: 64px */
  }
}
```

**Maintain 8px grid system across all breakpoints.**

### 7. Reading Width Optimization

Long-form content should have optimal line length:

```css
.content {
  max-width: 100%;
  padding: 0 var(--sp-3);
}

@media (min-width: 768px) {
  .content {
    max-width: 720px;
    margin: 0 auto;
  }
}

@media (min-width: 1024px) {
  .content {
    max-width: 800px;
  }
}
```

**Optimal reading line length:** 60-80 characters (~800px for Chinese-English mixed content)

## Component-Specific Guidelines

### Article Cards
- Stack vertically on mobile
- 2-column grid on tablet (768px+)
- 3-column grid on desktop (1024px+)
- Maintain aspect ratio for thumbnail images

### Sidebars
- Full-width on mobile (below content)
- 30% width on desktop (1024px+)
- Table of contents sticky on desktop only

### Footer
- Stack sections vertically on mobile
- Multi-column on tablet and desktop
- Maintain consistent spacing

## Testing Checklist

Before committing layout changes:

### Visual Testing
- [ ] Test on 320px viewport (iPhone SE)
- [ ] Test on 375px viewport (iPhone standard)
- [ ] Test on 768px viewport (iPad portrait)
- [ ] Test on 1024px viewport (iPad landscape / small laptop)
- [ ] Test on 1440px+ viewport (desktop)

### Functional Testing
- [ ] Tables scroll horizontally on mobile
- [ ] Code blocks scroll without breaking
- [ ] Images scale properly
- [ ] Navigation usable with touch
- [ ] No horizontal page scroll (except tables/code)
- [ ] Text remains readable at all sizes
- [ ] Spacing follows 8px grid
- [ ] Links have adequate touch targets (44px+)

### Content Testing
- [ ] Typography hierarchy clear on mobile
- [ ] No content hidden or truncated
- [ ] Blockquotes readable on narrow screens
- [ ] Lists have proper indentation
- [ ] Headers don't overflow

### Performance Testing
- [ ] Images lazy load
- [ ] No layout shift during load
- [ ] Smooth scrolling on touch devices
- [ ] No jank during animations

## Common Issues and Solutions

### Issue: Table Text Gets Crushed on Mobile
**Solution:** Wrap table in scrollable container, set minimum column widths.

### Issue: Code Block Breaks Layout
**Solution:** Set `overflow-x: auto` on `pre` element, use `white-space: pre`.

### Issue: Touch Targets Too Small
**Solution:** Increase padding/height to minimum 44px for all interactive elements.

### Issue: Horizontal Page Scroll
**Solution:** Set `overflow-x: hidden` on body, ensure no child elements exceed viewport width.

### Issue: Font Too Small on Mobile
**Solution:** Never go below 16px base font size; use `font-size: var(--fs-base)`.

## Browser Testing

Minimum supported browsers:
- iOS Safari 13+
- Chrome 90+ (desktop/mobile)
- Firefox 88+
- Edge 90+

**Note:** W.ai blog uses modern CSS (custom properties, grid, flexbox). No IE11 support required.

## References

- Design system: `/style-guide.md`
- CSS custom properties: Defined in main stylesheet
- Breakpoint examples: `/_layouts/` templates
- Mobile-first methodology: Default site behavior

## Tools

1. **Browser DevTools:** Use device emulation for viewport testing
2. **Jekyll serve:** Local preview server
3. **Browser Stack / Lambda Test:** Cross-device testing (if available)

---

**Remember:** Responsive design is not about "mobile version vs desktop version." It's about one continuous experience that adapts gracefully to any screen size while preserving content integrity and design system consistency.
