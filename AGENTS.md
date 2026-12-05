# Agent Guidelines for W.ai Blog

This file provides guidance for AI coding agents working on the W.ai blog repository.

## Repository Overview

**W.ai Blog** is a Jekyll-based static site hosted on GitHub Pages, focusing on AI technology, deep learning, and engineering practices. The site emphasizes high-quality typography, consistent visual design, and technical depth.

## Design System

**Single Source of Truth:** [`DESIGN.md`](DESIGN.md)

This file defines ALL visual and content standards for the blog. When working on any visual, front-end, or content-related changes, refer to this document.

Key principles from DESIGN.md:
- **Color palette:** Indigo-based with eye-friendly beige (`#f8f7f4`)
- **Typography:** 16.5px base (`--fs-base`), 1.85 line-height for long-form content
- **Components:** Code blocks with horizontal scroll, tables with zebra striping, solid-bar blockquotes
- **Content standards:** Local images only, standardized front matter, minimal badges
- **No decorative gradients:** Gradients are forbidden in UI/UX; use solid colors and design system tokens

## Agent Skills

UI/UX guidance is available as local skills under `.agents/skills/`. These skills operationalize `DESIGN.md` for specific workflows:

### Available Skills

1. **[design-system-compliance](.agents/skills/design-system-compliance/SKILL.md)**  
   Enforce strict adherence to the design system (DESIGN.md) when making visual or front-end changes.

2. **[visual-content-creation](.agents/skills/visual-content-creation/SKILL.md)**  
   Guidelines for creating visually consistent blog posts, weekly reports, and pages.

3. **[responsive-layout](.agents/skills/responsive-layout/SKILL.md)**  
   Ensure all UI components work flawlessly across devices and screen sizes.

### When to Load Skills

- **Before editing layouts/templates:** Load `design-system-compliance`
- **Before creating content:** Load `visual-content-creation`
- **Before CSS/styling work:** Load `design-system-compliance` and `responsive-layout`
- **When fixing mobile issues:** Load `responsive-layout`

**Note:** Skills reference and apply `DESIGN.md` operationally. For detailed design specs (tokens, breakpoints, component styles), consult `DESIGN.md` directly.

## Development Workflow

### Local Testing

1. **Install dependencies:**
   ```bash
   bundle install
   ```

2. **Build site:**
   ```bash
   bundle exec jekyll build
   ```
   Must exit with code 0 before committing.

3. **Preview locally:**
   ```bash
   bundle exec jekyll serve
   ```
   Visit `http://localhost:4000`

### Content Creation

- All posts go in `_posts/` with format: `YYYY-MM-DD-title.md`
- Images in `assets/images/posts/` with date prefix
- Follow front matter standards from visual-content-creation skill
- Never use external image links (Unsplash, CDN, etc.)

### Design Changes

- CSS modifications must use design system tokens
- Test responsive behavior at: ≤568px, 569-768px, 769-1199px, ≥1200px viewports
- Validate against `DESIGN.md` before committing
- Run Jekyll build to catch errors

### Pull Request Standards

- One logical change per PR
- Descriptive commit messages
- Include build test results in PR description
- Reference any related issues
- Do not merge without review

## Common Tasks

### Adding a Blog Post
1. Load `visual-content-creation` skill
2. Create file in `_posts/YYYY-MM-DD-title.md`
3. Write content following skill guidelines
4. Add local images to `assets/images/posts/`
5. Test Jekyll build
6. Commit and push

### Modifying Layout
1. Load `design-system-compliance` skill
2. Edit templates in `_layouts/` or `_includes/`
3. Test on multiple viewport sizes
4. Verify design system token usage
5. Run Jekyll build
6. Commit and push

### Fixing Mobile Issues
1. Load `responsive-layout` skill
2. Identify breakpoint and component
3. Apply mobile-first fixes
4. Test at all breakpoints
5. Verify no content truncation
6. Run Jekyll build
7. Commit and push

## Directory Structure

```
wujiaming88.github.io/
├── .agents/              # Agent-specific files (not published)
│   ├── notes/            # Working notes and drafts
│   └── skills/           # UI/UX skill definitions
├── _posts/               # Blog posts
├── _layouts/             # Page templates
├── _includes/            # Reusable components
├── assets/
│   └── images/posts/     # Post images (local only)
├── DESIGN.md             # Design system source of truth
├── _config.yml           # Jekyll configuration
└── AGENTS.md             # This file
```

## Constraints and Rules

### Never Do
- Use external image links (Unsplash, CDN)
- Hardcode color hex values (use design tokens)
- Skip Jekyll build testing
- Merge PRs without review
- Add difficulty/view count badges
- Break table horizontal scroll behavior
- Violate front matter standards
- Skip responsive testing
- Add decorative gradients (forbidden per DESIGN.md)

### Always Do
- Load relevant skills before starting work
- Reference `DESIGN.md` for visual decisions
- Test Jekyll build locally (exit code 0)
- Use design system tokens for colors/spacing/typography
- Store images locally with date prefixes
- Follow mobile-first responsive approach
- Maintain 8px grid spacing system
- Write descriptive commit messages

## Configuration

- **Jekyll version:** ~4.3
- **Theme:** minima ~2.5
- **Timezone:** Asia/Shanghai
- **Base URL:** `https://wujiaming88.github.io`
- **Build exclusions:** See `_config.yml` exclude list

## Resources

- **Design system:** `DESIGN.md`
- **Skills directory:** `.agents/skills/`
- **Jekyll docs:** https://jekyllrb.com/docs/
- **GitHub Pages:** https://docs.github.com/en/pages

## Questions?

When uncertain about a visual or content decision:
1. Check `DESIGN.md` first
2. Load relevant skill from `.agents/skills/`
3. Review similar existing content in `_posts/`
4. Test locally before committing

---

**Remember:** `DESIGN.md` is the final arbiter for all design decisions. When rendered output doesn't match the design spec, the implementation is incorrect.
