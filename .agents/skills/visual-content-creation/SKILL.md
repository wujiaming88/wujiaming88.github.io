# Visual Content Creation

**Name:** W.ai Blog Visual Content Creation  
**Description:** Guidelines for creating visually consistent blog posts, weekly reports, and pages that follow W.ai's design system. Use this skill when generating or modifying content files.

## When to Use This Skill

Use this skill when:
- Creating new blog posts or articles
- Generating weekly reports or recurring content
- Designing article headers or featured images
- Setting up front matter for new content
- Structuring long-form content with proper hierarchy

## Content Structure Standards

### 1. Front Matter Requirements

Every post MUST include standardized front matter:

```yaml
---
layout: single
title: "Article Title in Quotes"
date: YYYY-MM-DD HH:MM:SS +0800
categories: [Category]
tags: [tag1, tag2]
toc: true  # Enable table of contents for long articles
toc_sticky: true  # Sticky TOC on scroll
author: W.ai
excerpt: "Brief summary for SEO and previews"
header:
  overlay_image: /assets/images/posts/YYYY-MM-DD-article-slug-header.png
  overlay_filter: 0.5  # Darken image for text readability
  caption: "Image caption text"
---
```

#### Category Standards
Use consistent capitalization for categories:
- AI
- Research  
- News
- OpenClaw
- Design
- Engineering
- Weekly (for recurring reports)

**Never use:** `ai`, `Ai`, `research`, `design` (lowercase categories break taxonomy)

#### Image Naming Convention
- Path: `assets/images/posts/`
- Format: `YYYY-MM-DD-article-slug-descriptor.png`
- Example: `2026-12-05-cache-edits-deepdive-header.png`

### 2. Content Hierarchy

Follow strict heading hierarchy from style-guide.md:

```markdown
# H1: Post Title (auto-generated from front matter, don't repeat)

## H2: Major Sections

### H3: Subsections

#### H4: Detailed Points

Regular paragraph text with 16.5px font size and 1.85 line-height.
```

**Rules:**
- One H1 per document (the title)
- H2 for main sections
- H3 for subsections within H2
- H4 for granular details
- NO skipping levels (e.g., H2 → H4)

### 3. Typography Elements

#### Emphasis
- **Bold** for strong emphasis: `**text**`
- *Italic* for subtle emphasis: `*text*`
- `Inline code` for technical terms: `` `code` ``
- [Links](/path/) with hover gradient underline

#### Lists
```markdown
### Unordered Lists
- Main point with primary color bullet
- Second point with comfortable spacing
  - Nested sub-point
  - Another sub-point

### Ordered Lists
1. Step one
2. Step two
3. Step three
```

#### Blockquotes
Use for key insights or citations:

```markdown
> Important insight or quote here. Gets gradient left border with soft background.
> No large quotation marks (廉价的大引号).
```

#### Code Blocks
Always specify language for syntax highlighting:

````markdown
```javascript
function example() {
  return "macOS three-dot window header applied automatically";
}
```
````

Languages to use: `javascript`, `python`, `bash`, `yaml`, `markdown`, `css`, `html`

### 4. Tables

Tables MUST be mobile-friendly:

```markdown
| Column 1 | Column 2 | Column 3 | Description |
|----------|----------|----------|-------------|
| Data A   | Data B   | Data C   | Explanation |
| Data D   | Data E   | Data F   | Details     |
```

**Requirements:**
- Horizontal scroll on narrow screens (automated via CSS)
- Zebra striping for readability
- Minimum column width for comfort
- No manual truncation or abbreviation

### 5. Visual Assets

#### Images
```markdown
![Descriptive alt text](/assets/images/posts/2026-12-05-article-name-figure.png)
```

**Standards:**
- All images stored locally in `assets/images/posts/`
- Filename includes post date: `YYYY-MM-DD-*`
- Descriptive alt text for accessibility
- **Forbidden:** Unsplash links, external CDN images, hotlinked graphics

#### Image Sizing
- Header images: 1920x1080 or 16:9 ratio
- In-line images: max 1200px width
- Optimize for web (use PNG for graphics, JPG for photos)

### 6. Badges and Metadata

#### Allowed Badges
- **Reading time:** Automatically calculated and displayed
  ```markdown
  reading_time: 15
  ```

#### Forbidden Badges
- Difficulty level badges (初级/中级/高级)
- View count badges
- Social share count badges
- "Popular post" indicators

Principle: **细节密度高，克制线条，少堆徽章** (High detail density, restrained lines, minimal badges)

### 7. Separators

Use standard markdown separator for section breaks:

```markdown
---
```

This renders with center diamond ornament (中央菱形点缀) as defined in CSS.

**Never** create custom separators with ASCII art or emoji.

## Content Types

### Blog Posts
- 500-3000 words optimal length
- Clear introduction and conclusion
- Proper heading hierarchy
- Code examples where relevant
- Local images only

### Weekly Reports
- Consistent structure across all weekly series
- Front matter with `categories: [Weekly]`
- Table of contents enabled
- Bullet points for summaries
- Links to source materials

### Technical Articles
- Include table of contents
- Code examples with syntax highlighting
- Diagrams stored locally
- Reference links at bottom

## Pre-Publish Checklist

Before committing new content:

- [ ] Front matter complete with all required fields
- [ ] `layout: single` specified
- [ ] Categories use correct capitalization
- [ ] Images stored in `assets/images/posts/` with date prefix
- [ ] No external image links (Unsplash, etc.)
- [ ] Heading hierarchy follows H2 → H3 → H4 structure
- [ ] Code blocks have language specified
- [ ] Tables formatted for horizontal scroll
- [ ] No internal signatures or attributions
- [ ] No internal cross-links in post body
- [ ] Blockquotes use clean format (no large quote marks)
- [ ] Reading time badge only (no difficulty/view badges)
- [ ] Jekyll builds successfully

## Testing

1. **Build test:**
   ```bash
   bundle exec jekyll build
   ```
   Must exit with code 0.

2. **Preview test:**
   ```bash
   bundle exec jekyll serve
   ```
   Check at `http://localhost:4000`

3. **Responsive test:**
   - Verify mobile viewport (320px width)
   - Check tablet viewport (768px width)
   - Confirm desktop layout (1024px+ width)

4. **Style compliance:**
   - Compare visual output against `/style-guide.md`
   - Verify all elements match design system

## References

- Design system: `/style-guide.md`
- Existing posts: `/_posts/` (use as examples)
- Templates: `/_layouts/single.html`
- Configuration: `/_config.yml`

---

**Golden Rule:** Every new piece of content is a validation case for style-guide.md. If rendered output doesn't match the style guide, the content is incorrect.
