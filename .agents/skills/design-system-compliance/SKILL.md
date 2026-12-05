# Design System Compliance

**Name:** W.ai Blog Design System Compliance  
**Description:** Enforce strict adherence to W.ai's design system (style-guide.md) when making visual or front-end changes. This skill ensures all UI/UX work maintains consistent branding, typography, colors, spacing, and component usage.

## When to Use This Skill

Use this skill whenever you are:
- Creating or modifying HTML templates in `_layouts/` or `_includes/`
- Editing CSS or styling code
- Creating new post templates or page layouts
- Adding new components or UI elements
- Modifying typography, colors, spacing, or any visual properties
- Working on responsive design or mobile layouts

## Design System Source of Truth

**Primary reference:** [`/style-guide.md`](../../style-guide.md) at repo root

This file defines the complete design system for W.ai blog. ALL visual changes must align with its specifications.

## Core Design Principles

### 1. Design Foundation
- **Color Palette:** Indigo-based (`#4f46e5` / `--c-accent-600`) with eye-friendly beige backgrounds
- **Typography:** Base size 16.5px, line-height 1.85 for optimal reading
- **Theme:** Dual-mode (light/dark) with gradient accents
- **Philosophy:** High detail density, clear hierarchy, restrained lines, minimal badge clutter

### 2. Mandatory Constraints

#### Colors
- Use CSS custom properties from the design system: `--c-accent-50` through `--c-accent-900`
- Semantic colors: success / warn / danger / info (use predefined tokens)
- **Never** hardcode color hex values directly in components

#### Typography
- **Font sizes:** Use `--fs-base`, `--fs-sm`, `--fs-lg` tokens
- **Line heights:** Base is 1.85, preserve breathing room for long-form content
- **Chinese-English mixed:** Ensure proper spacing and readability
- **Headings:** Follow strict H1-H6 hierarchy defined in style-guide.md

#### Spacing
- Use 8px grid system: `--sp-1` through `--sp-8`
- Maintain consistent vertical rhythm
- Avoid arbitrary spacing values

#### Components
- **Code blocks:** macOS-style three-dot window header with soft shadows
- **Tables:** Horizontal scroll on narrow screens, zebra striping, no dense gridlines
- **Blockquotes:** Gradient left border with soft background, NO large quotation marks
- **Links:** Hover shows gradient underline animation
- **Separators:** Center diamond ornament (as defined in style-guide.md)

### 3. Content Creation Standards

When creating or modifying content:

#### Front Matter
- **Required:** `layout: single`
- **Categories:** Use standardized capitalization (AI / Research / News / OpenClaw)
- **Images:** Local only, path: `assets/images/posts/`, filename includes date
- **Badges:** Only "reading time" badge in article header, no difficulty/view count badges

#### Forbidden Practices
- NO Unsplash or external image links
- NO internal signatures or attributions in posts
- NO internal cross-links in posts
- NO inconsistent category naming
- NO violation of table/code block formatting standards

### 4. Responsive Design

#### Table Handling
- Tables MUST scroll horizontally on narrow screens
- Do NOT compress columns or truncate text
- Apply minimum column widths
- Use zebra striping for readability

#### Mobile Considerations
- Typography must scale appropriately
- Touch targets: minimum 44px height
- Preserve content hierarchy on small screens

## Verification Checklist

Before committing any visual or front-end change, verify:

- [ ] Color values use design system tokens (no hardcoded hex)
- [ ] Typography follows defined scales and line-heights
- [ ] Spacing uses 8px grid (`--sp-*` tokens)
- [ ] Code blocks have macOS window styling
- [ ] Tables scroll horizontally on mobile
- [ ] Blockquotes use gradient border (no quote marks)
- [ ] Links have gradient underline on hover
- [ ] New content follows front matter standards
- [ ] Images are local (in `assets/images/posts/`)
- [ ] No external image dependencies
- [ ] Component styling matches style-guide.md examples
- [ ] Changes validated against style-guide.md

## Testing Requirements

1. **Visual inspection:** Compare rendered output against style-guide.md examples
2. **Responsive test:** Check layout on mobile viewport (320px, 768px, 1024px)
3. **Dark mode:** Verify appearance in both light and dark themes
4. **Build test:** Jekyll must build successfully (`bundle exec jekyll build`)

## References

- Primary: `/style-guide.md` - Single source of truth for all design decisions
- Config: `/_config.yml` - Site-wide configuration
- Layouts: `/_layouts/` - Template files
- Includes: `/_includes/` - Reusable components

## Common Violations to Avoid

1. Adding external CSS frameworks without approval
2. Using inline styles instead of design system tokens
3. Creating custom color schemes
4. Breaking table responsive behavior
5. Adding heavy JavaScript libraries for simple interactions
6. Ignoring accessibility standards (contrast, focus states, semantic HTML)

---

**Remember:** When in doubt, reference style-guide.md. It is the final arbiter for all visual decisions.
