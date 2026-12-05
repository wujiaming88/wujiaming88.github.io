---
name: W.ai Visual Content Creation
description: Guidelines for creating visually consistent blog posts, weekly reports, and pages that follow W.ai's content standards and design system.
---

# Visual Content Creation

## Purpose

This skill guides content creation—writing blog posts, weekly reports, and pages—so they render consistently within W.ai's design system (DESIGN.md). Use it when generating or modifying markdown content files.

## When to Use

- Creating new blog posts or articles
- Writing weekly reports (周报)
- Setting up front matter for content
- Structuring long-form articles with headings, lists, tables
- Adding images, code blocks, or blockquotes
- Generating recurring content (weekly briefings, series)

## Content Structure Standards

### Front Matter Requirements

Every post needs YAML front matter. **Required fields:**

```yaml
---
layout: single
title: "Article Title in Quotes"
date: YYYY-MM-DD HH:MM:SS +0800
categories: [Category]
tags: [tag1, tag2, tag3]
author: W.ai
excerpt: "One-sentence summary for SEO and card previews"
header:
  image: /assets/images/posts/YYYY-MM-DD-article-slug-header.png
  caption: "Image credit/source"
---
```

**Notes:**
- `layout: single` is mandatory
- `date` format: `YYYY-MM-DD HH:MM:SS +0800` (Shanghai timezone)
- `excerpt`: 1–2 sentences, appears in card text and search results
- `header.image`: local image path, 16:9 ratio
- `header.caption`: describes image nature (示意图/原文头图/数据来源) and attribution

**Optional fields:**
- `bucket:` for weekly reports (AI动态 / AI Agent / AI投资 / etc.), used for homepage filtering
- `toc: true` / `toc_sticky: true`: **these do nothing** (template does not read them; TOC is automatic for posts with ≥2 headings)
- `featured: true`: future flag for featured articles (not yet implemented)
- `overlay_image` / `overlay_filter`: **not used** (template doesn't read them)

### Category Standards

Use **exact capitalization** for categories (Jekyll category pages are case-sensitive):

**Weekly reports:**
- Weekly

**Deep articles:**
- AI
- Research
- News
- OpenClaw
- Engineering
- Design
- Capital (投资/融资相关)
- Startup (创业公司相关)

**Wrong:** `ai`, `Ai`, `research`, `design` (lowercase breaks taxonomy)

For multi-category posts: `categories: [AI, Research]`

### Tag Guidelines

- Use lowercase-with-hyphens: `ai-agent`, `mcp-protocol`, `claude-code`
- Common tags: `AIAgent`, `OpenClaw`, `Anthropic`, `MCP`, `ClaudeCode`, `DeepSeek`, `具身智能`, `武汉光谷`
- 3–8 tags per post
- Tags appear as small pills in cards (max 2–3 visible), and in article footer
- Do not invent colored badge tags (difficulty, popularity)—tags are plain text in `--tag-bg`/`--tag-color`

### Image Naming & Storage

**Path:** `assets/images/posts/`  
**Format:** `YYYY-MM-DD-article-slug-descriptor.png` or `.jpg`  
**Example:** `2026-12-05-cache-edits-deepdive-header.png`

**Rules:**
- Always include post date in filename
- 16:9 ratio for cover images (common sizes: 1344×768, 2048×1152)
- Local storage only—**no Unsplash links, no external CDN, no hotlinks**
- Main subject in center safe area (image is cropped to various sizes for cards)

**In markdown:**
```markdown
![Descriptive alt text](/assets/images/posts/2026-12-05-figure-name.png)
```

**Figure with caption:**
```markdown
![Alt text](/assets/images/posts/2026-12-05-figure.png)
*图 1：Caption text explaining what this shows (来源：Source, 日期)*
```

Captions: `0.88rem` italic, center-aligned, `--text-secondary`. Format: "图 N：内容（来源）"

## Content Hierarchy & Typography

### Heading Structure

```markdown
# H1 Post Title
(Auto-generated from front matter title; don't repeat in body)

## H2: Major Sections

Paragraph text. First paragraph after a heading is auto-sized 1.08em in `--text-heading` color.

### H3: Subsections

#### H4: Detailed Points

##### H5 / H6: Rare, only for deeply nested outlines
```

**Rules (DESIGN.md §4.4):**
- One H1 per document (the title)
- H2 for chapters, H3 for sub-sections, H4 for details
- Never skip levels (H2 → H4)
- H2 gets 2–2.6rem top margin to signal new chapter
- **规范目标:** H2/H3 are clean (no vertical bars, dots, or lines). Current rendering has 4px left bar on H2—this will be removed.
- Do not add decorations or color to headings in markdown

### Paragraph Rules

- Body text: 16.5px (`--fs-base`), line-height 1.85, 0.01em letter-spacing
- Paragraph spacing: 1rem current, 1.35rem 规范目标
- No first-line indent
- Chinese-English mixed: Inter for English/numbers, system fonts for Chinese; don't manually add spaces between Chinese and English

### Emphasis

- **Bold** for strong emphasis: `**text**`
- *Italic* for subtle emphasis or citations: `*text*`
- `Inline code` for technical terms, commands, variable names: `` `code` ``
- [Links](/path/) underlined on hover (1.5px, expands left-to-right)

**Inline code styling (规范目标):**
- JetBrains Mono, 0.85em, weight 500
- `--accent` 5–8% background, `1px --accent 16%` border
- Padding `0.12rem 0.45rem`
- Color: `--accent` or `--inline-code-color` (#e879f9 currently)

### Lists

**Unordered:**
```markdown
- Main point (bullet is `--accent`)
- Second point with comfortable spacing (0.55rem gap)
  - Nested sub-point
  - Another sub-point
```

**Ordered:**
```markdown
1. Step one
2. Step two
3. Step three
```

Indent: 1.75rem. Item spacing: 0.55rem. Bullets/numbers: `--accent` color.

### Blockquotes

Use for key insights, citations, or editorial notes:

```markdown
> Important insight or quote here. Gets solid 3px left accent bar + 5% single-color accent background (规范目标). No quotation marks.
```

**规范目标 styling (DESIGN.md §7.6):**
- Left: 3px solid `--accent`
- Background: `--accent` 5% single color (no gradient)
- Right: `--radius-md` rounded
- Padding: `1.25rem 1.6rem`
- Shadow: `--shadow-soft`

**现行:** 4px bar, 4%→2% gradient background, `--radius-lg`, `1.5rem 1.75rem` padding, no shadow.

New content: write plain blockquotes as above; styling is CSS-controlled.

### Code Blocks

Always specify language for syntax highlighting:

````markdown
```javascript
function example() {
  return "Styled with Rouge, 0.85rem mono, horizontal scroll";
}
```
````

**Languages:** `javascript`, `python`, `bash`, `yaml`, `json`, `markdown`, `css`, `html`, `ruby`, `go`, `rust`, `sql`

**Styling (auto-applied):**
- Background: `#1e1e2e` (fixed, doesn't change with theme)
- Border-radius: `--radius-lg` desktop, `--radius-sm` mobile
- Padding: 1.5rem top, 1.75rem left/right, 1.5rem bottom (mobile: 1rem all)
- Font: 0.85rem mono, line-height 1.7
- Horizontal scroll (never word-wrap code)
- Top-right "复制" button (appears on hover desktop, always visible 44px mobile)
- **No line numbers** (disabled in _config.yml), **no macOS window dots** (not in CSS)

### Tables

Tables must be **keyboard-accessible and horizontally scrollable**, never compress columns.

```markdown
| Column 1 | Column 2 | Column 3 | Description |
|----------|----------|----------|-------------|
| Data A   | Data B   | Data C   | Explanation |
| Data D   | Data E   | Data F   | Details     |
```

**Automatic processing (via script):**
- Wrapped in `.table-copy-scroll` container with horizontal scroll
- Top-right "复制" button (desktop only)
- Font-size: 0.95rem desktop, 0.86rem mobile
- Line-height: 1.6
- Each column: min-width 6em, first/last columns `white-space: nowrap`

**规范目标 styling:**
- Outer: `1px --hairline`, `--shadow-soft`
- Header: `--c-accent-700` text (not uppercase), `--c-accent-50` gradient background
- Rows: no gridlines, even rows 3.5% `--accent` zebra

**现行:** Outer `1px --border-color` + `--shadow-sm`, header uppercase with 6% `--accent` background, 1px gridlines between rows, even rows 2% `--accent` zebra.

### Separators

**Markdown horizontal rule:**
```markdown
---
```

**Rendered:** Hidden (height 0, margin 0, semantic markup preserved). Section breaks rely on H2 top margin. Do not add visible `<hr>` lines or decorative separators (no diamond ornaments).

## Content Types & Templates

### Deep Articles (DESIGN.md §11.2)

**Use for:** Original research, architecture teardowns, tutorials, translations, technical deep-dives.

**Structure:**
1. **Title** (auto-rendered from front matter)
2. **Meta line:** 日期 · 作者 · 分类 · 约N分钟阅读 (· M次阅读, if pageview API enabled)
3. **Cover image with caption** (16:9, bleed left/right 2rem, bottom 100px black gradient mask for white caption text)
4. **[TOC card if narrow screen]:** Auto-generated from H2–H4 if ≥2 headings; folds by default on mobile
5. **Intro paragraphs** (1–3): First paragraph is auto-sized 1.08em in heading color
6. **Context note** (optional blockquote): "本文依据……整理/翻译，截至 ××××-××-××"—establishes evidence scope
7. **Body:** H2 for chapters, H3 for sub-sections, mix lists/tables/code/images as needed
8. **来源 (Sources) section:** H2, numbered list or table with dates and URLs
9. **[Related articles]:** Auto-generated, max 4, 4-column grid (1 column mobile)
10. **[Prev/Next navigation]:** 3-column grid with separator
11. **[Share buttons]:** Circular platform buttons (X, Weibo, WeChat QR, Xiaohongshu, copy link)
12. **Footer tags:** "标签：" prefix, `--bg-tertiary` pills with `--radius-xs`

**Writing tips:**
- Use H2 for chapters, H3 for sub-sections
- Code blocks: preserve original commands/configs untranslated; annotate in prose
- Cite sources in "来源" section at end; inline references use `[n]` superscript if needed
- Cover image caption: "示意图｜内容；据 ××× 整理，日期"

### Weekly Reports (DESIGN.md §11.3)

**周报 (Weekly Briefings)** are the site's primary content type (186 of 281 posts). Use same `layout: single` as articles, but add `bucket:` for homepage filtering.

**Common weekly series:**
- AI 动态 (`bucket: AI动态`)
- AI Agent (`bucket: AI Agent`)
- AI 投资 (`bucket: AI投资`)
- AI 创业公司 (`bucket: AI创业`)
- AI+产业 (`bucket: AI+产业`)
- AI Agent 基础设施 (`bucket: Agent基建`)
- 具身智能机会雷达 (`bucket: 具身智能`)
- 武汉光谷资讯 (`bucket: 武汉光谷`)

**Standard skeleton (last ~35–50 issues):**

```markdown
---
layout: single
title: "系列名 · 第N期 · 本期核心结论"
date: YYYY-MM-DD HH:MM:SS +0800
categories: [Weekly]
bucket: AI动态
tags: [relevant, tags, here]
author: W.ai
excerpt: "窗口 YYYY-MM-DD ~ MM-DD：要点1 / 要点2 / 要点3 / 要点4"
header:
  image: /assets/images/posts/YYYY-MM-DD-weekly-ai-weekly-cover.png
  caption: "示意图；整理自公开资料，2026-12-05"
---

(Intro 2–3 paragraphs: 点明本周核心变化，often "上周的问题是……这一周……")

> 本期说明：本期取证范围 YYYY-MM-DD ~ MM-DD，数据截至 ×× 日。

## 本期要点

### 1. 第一条要点标题（关键数字写进标题）

1–2 paragraphs per point.

### 2. 第二条要点标题

...

(Continue for 3–5 key points)

## 主题一

### 子节1

Content with tables, lists, quotes as needed.

### 子节2

...

## 主题二

...

## 本周 vs 上周

| 上周判断 | 本周变化 |
|---------|---------|
| Last week's assessment | This week's shift |
| ... | ... |

## 对你意味着什么（编辑建议）

- Actionable insight 1
- Actionable insight 2
- ...

## 来源

1. [来源标题](URL)，日期
2. [来源标题](URL)，日期
...

(Or use table format with columns: 序号 / 来源 / 日期 / 链接)
```

**Key points:**
- `excerpt` starts with "窗口 YYYY-MM-DD ~ MM-DD：" and lists 3–4 bullet points
- Title format: "系列名 · 第N期 · 结论" or "系列名 · YYYYMMDD · 结论"
- Tables are common (235/281 posts have tables)—use standard markdown tables
- 来源 (Sources) section at end is mandatory
- Homepage card shows series pill (via `bucket:` or filename parsing)

## Content Creation Standards (from DESIGN.md §11.9)

### Must Do

- Local images only (`assets/images/posts/YYYY-MM-DD-*.png`)
- Fill `excerpt` (card preview text)
- Fill `header.caption` (image attribution)
- Use standardized category names (case-sensitive)
- For weekly reports: add `bucket:` for filtering

### Must Not Do

- External image links (Unsplash, CDN, hotlinks)
- Internal signatures or attributions in post body
- Internal cross-links **in a way that breaks the article flow** (cite sources in "来源" section; in-body links to other posts are okay if they add context, but don't sign posts with "整理：某某" or link to internal team pages)
- Arbitrary category names (use exact capitalization)
- Difficulty/popularity/NEW badges (meta line is plain text)

## Pre-Publish Checklist

Before committing new content:

- [ ] Front matter complete: `layout: single`, `title`, `date`, `categories`, `tags`, `author`, `excerpt`, `header.image`, `header.caption`
- [ ] Category uses correct capitalization (AI, Research, News, OpenClaw, Weekly, etc.)
- [ ] Images stored in `assets/images/posts/` with `YYYY-MM-DD-` prefix
- [ ] No external image links
- [ ] Heading hierarchy: one H1 (title), H2 for chapters, H3 for sub-sections, no skipped levels
- [ ] Code blocks have language specified
- [ ] Tables formatted for horizontal scroll (standard markdown tables, script wraps them)
- [ ] Blockquotes are plain (no manual decoration)
- [ ] No manual `<hr>` decorations (use `---` only as semantic separator, it won't render)
- [ ] No emoji as functional icons (text emoji in content is fine)
- [ ] Meta info is plain text (no colored badges, no `toc_sticky` / `overlay_filter` settings that don't work)
- [ ] Jekyll builds successfully

## Testing

### Build Test

```bash
bundle exec jekyll build
```

Must exit with code 0. Warnings about missing images or malformed front matter will break the build.

### Preview Test

```bash
bundle exec jekyll serve
```

Visit `http://localhost:4000`, navigate to your new post, check:
- Cover image loads
- TOC appears (if ≥2 headings)
- Tables scroll horizontally without breaking
- Code blocks have copy button
- Tags appear in footer
- Responsive layout (resize browser or use DevTools device emulation)

### Content Review

Compare rendered output against `DESIGN.md`:
- Typography scales correctly
- Spacing feels consistent with other posts
- No visual glitches (overflowing text, broken images)
- Both light and dark themes work

## Common Mistakes to Avoid

1. **Wrong categories:** `ai` instead of `AI`, `research` instead of `Research` → breaks category pages
2. **Missing excerpt:** Card shows "No excerpt available" instead of summary
3. **External images:** Unsplash/CDN links break when service changes or requires auth
4. **No date in image filename:** Hard to track which images belong to which posts
5. **Skipped heading levels:** H2 → H4 breaks outline hierarchy and TOC
6. **Unspecified code language:** Code block renders without syntax highlighting
7. **Compressed tables:** Markdown table with `|` but wrapped in `<div style="overflow:hidden">` → truncates data; always allow horizontal scroll
8. **Inventing `toc_sticky: true`:** Doesn't work (template doesn't read it); TOC is auto-generated
9. **Colored badges in front matter:** No such feature; meta line is plain text
10. **Internal signatures:** "整理：W.ai团队" in post body → violates "no internal attributions" rule

## References

- **Design spec:** `DESIGN.md` (sections 4, 7, 11)
- **Current AGENTS.md:** Workflow, build commands
- **Existing posts:** `_posts/` for format examples
- **Templates:** `_layouts/single.html`, `_includes/post-meta.html`
- **Jekyll config:** `_config.yml` (kramdown settings, exclude list)

---

**Golden rule:** Every new post is a validation case for `DESIGN.md`. If rendered output doesn't match the design spec, the content format is incorrect, not the spec.
