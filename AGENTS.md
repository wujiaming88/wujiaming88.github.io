# W.ai 博客开发指南 · AGENTS.md

> 面向编码 Agent 和开发者的仓库工作手册
> 更新日期：2026-12-05

## 1. 项目概述

**W.ai** 是一个深度技术研究博客，专注 AI Agent、大语言模型与工程实践。

### 技术栈

- **静态站点生成器**：Jekyll 4.3.4
- **主题**：minima 2.5（大量定制）
- **托管**：GitHub Pages
- **构建**：GitHub Actions 自动部署
- **前端**：纯 CSS（无 React/Vue 等框架），Vanilla JS
- **搜索**：Fuse.js（前端全文搜索，数据源 `/search-index.json`）
- **阅读量统计**：Cloudflare Worker + KV（可选）
- **语言**：中文内容，混排英文术语

### 核心文件

| 路径 | 说明 |
|---|---|
| `DESIGN.md` | **设计系统规范**（唯一设计真相源） |
| `COMPONENT.md` | 组件手册：用途、结构、状态、交互与无障碍（视觉仍以 `DESIGN.md` 为准） |
| `CONTENT.md` | 内容手册：封面、摘要、图注、来源，以及周报与深度文章的组织 |
| `_config.yml` | Jekyll 配置 |
| `_layouts/` | 页面布局模板（`default.html`、`single.html`、`list.html` 等） |
| `_includes/` | 可复用组件（`head.html`、`search-modal.html`、`post-category.html` 等） |
| `assets/main.scss` | 全局样式、CSS 变量、主题切换 |
| `assets/post.css` | 文章页专属样式（正文排版、目录、表格、代码块） |
| `assets/home.css` | 首页专属样式（Hero、周报板、Bento 卡片网格） |
| `_posts/` | Markdown 文章（文件名格式 `YYYY-MM-DD-title.md`） |
| `.github/workflows/deploy.yml` | 自动构建与部署流程 |

### 内容结构

- **深度文章**（95 篇）：`/articles/`，按主题分类（Agent / OpenClaw / LLM / 商业）
- **周报**（186 篇）：`/weekly/`，8 条固定主线（AI 动态、AI Agent、AI 投资、AI 创业公司、AI+产业、Agent 基础设施、具身智能、武汉光谷）
- **关于页**：`/about/`
- **分类/标签归档**：`/categories/`、`/tags/`

---

## 2. 开发环境配置

### 前置要求

- Ruby 3.2+
- Bundler 2.5+
- Git

### 安装依赖

```bash
# 克隆仓库
git clone https://github.com/wujiaming88/wujiaming88.github.io.git
cd wujiaming88.github.io

# 安装 Ruby 依赖
bundle install
```

### 本地构建

```bash
# 构建站点（输出到 _site/）
bundle exec jekyll build

# 本地预览（http://localhost:4000）
bundle exec jekyll serve
```

### 🚨 硬性规则：构建必须成功

**绝对禁止在构建失败时 commit 或开 PR。** 每次 commit 前必须运行：

```bash
bundle exec jekyll build
```

如果退出码非零或有错误输出，必须先修复再 commit。PR 描述中必须注明构建命令和成功状态。

---

## 3. 设计规范

### 🎨 设计系统唯一真相源：`DESIGN.md`

**所有 UI/UX 和视觉变更必须严格遵循 `DESIGN.md`。** 该文件定义了：

- 色板、字体、间距、圆角、投影
- 组件样式（按钮、卡片、表格、代码块、引用块）
- 布局规则（容器宽度、栅格、留白哲学）
- 响应式断点
- 可访问性要求（对比度、焦点样式、键盘导航）

**设计规范的核心约束**：

- **取色**：只使用 CSS 变量（`--bg-primary`、`--accent`、`--text-heading` 等），不写死色值
- **主色**：只用于链接、列表标记、当前状态、激活的筛选，不用于大面积背景或标题
- **字体**：Inter（正文/界面）+ JetBrains Mono（代码）+ Space Grotesk（品牌字标）
- **正文容器**：最大宽度 `46em`（约 759px），任何长文页面都不要加宽
- **间距**：8px 网格（4 / 8 / 12 / 16 / 24 / 32 / 40 / 48px）
- **圆角**：4 / 8 / 12 / 16 / 999px
- **投影**：极淡的分层柔影，不使用光晕或玻璃拟态
- **动效**：只动 `transform` 和 `opacity`，时长 150 / 250 / 400ms

**禁止事项**：

- 渐变文字、渐变按钮、彩色光晕
- 表情符号作为图标（UI chrome 中，正文内容例外）
- 衬线字体（已定义但未加载）
- 多栏正文（保持单栏）
- 写死的颜色、间距、圆角数值

### UI/UX 技能文件

UI/UX 相关的操作性指导已抽取为独立技能，放置在 `.agents/skills/` 目录：

- **design-system-compliance**：设计系统合规性检查，确保视觉和前端变更符合 `DESIGN.md` 规范
- **visual-content-creation**：内容创建指南，涵盖 front matter、图片、表格、代码块的正确使用
- **responsive-layout**：响应式布局模式，确保所有组件在各设备上正常工作

这些技能文件将 `DESIGN.md` 操作化为具体的工作流程和检查清单。**`DESIGN.md` 仍然是设计规范的唯一真相源**，技能文件只是帮助 Agent 应用这些规范。组件的用途、状态、交互与无障碍见 `COMPONENT.md`；封面、摘要、图注、来源，以及周报与深度文章的组织见 `CONTENT.md`。

### 品牌冻结

- **品牌视觉**：暖白底 `#f8f7f4`、靛蓝主色 `#4f46e5`、近黑深色 `#0a0a0b`，不可重新定位
- **标语**：「探索 AI 前沿 · 记录工程实践」（全站统一）
- **字标**：`W` + 靛蓝圆点 + `ai`（Space Grotesk 字体）

---

## 4. 内容创作约定

### Front Matter 字段

所有文章使用 `layout: single`，必填字段：

```yaml
---
layout: single
title: "文章标题"
date: 2026-12-05 12:00:00 +0800
categories: [AI]  # 规范大小写：AI / Research / News / OpenClaw 等
excerpt: "一句话摘要，显示在卡片和搜索结果中"
header:
  overlay_image: /assets/images/posts/2026-12-05-example-header.png
  caption: "图注：示意图 | 来源说明"
---
```

**可选字段**（模板会读取）：

- `toc_label: "本期目录"`：自定义目录标题（周报常用）
- `toc: false`：完全隐藏目录
- `author: "作者名"`：覆盖默认作者
- `bucket: "ai-agent-weekly"`：周报系列标识（用于首页分类）

**已声明但不生效的字段**（不要依赖）：

- `overlay_filter`：模板未读取
- `toc_sticky`：模板未读取
- `minimal_style`：已废弃

### 配图规范

- **封面图**：16:9 比例，常见尺寸 1344×768 或 2048×1152
- **文件命名**：含日期，如 `2026-12-05-example-header.png`
- **存放路径**：`/assets/images/posts/`
- **必须本地**：禁止 Unsplash 外链或外部图床
- **图注格式**：「示意图 | 内容说明；据 XXX 整理，日期」

**重要**：每篇文章必须有封面图（`header.overlay_image`），构建流程会校验。

### 写作风格

- **表格密集**：数据对比、功能清单、时间线用表格
- **代码块**：标注语言（````javascript`）、长命令保持原文
- **引用来源**：文末「来源」一节列出，正文用 `[n]` 角标
- **截图/图表**：说明为示意而非实测

### 禁止事项

- 不在正文添加内部署名或内部链接
- 不批量重写已发布文章的内容
- 不在常规 PR 中批量转换封面图格式（现有 ~337MB PNG 库）

---

## 5. 分支与 PR 规范

### 分支命名

新功能分支使用前缀 `cursor/`，格式：

```
cursor/<descriptive-name>-<suffix>
```

例如：`cursor/ui-ux-optimization-cb5b`、`cursor/add-search-feature-a1f2`

### PR 流程

1. **从 `main` 分支创建功能分支**
2. **完成开发后，本地构建验证**：

   ```bash
   bundle exec jekyll build
   ```

   必须退出码 0、无错误输出

3. **Commit 信息**：清晰描述改动内容，中文或英文均可
4. **Push 到 GitHub**
5. **创建 PR**：
   - 标题简明
   - 描述包含：
     - 改动内容
     - 构建命令和结果（必须注明「✓ 成功，退出码 0，无错误」）
     - 视觉变化的截图或说明（如适用）
   - 基分支设为 `main`
6. **不要合并 PR**（除非明确被告知）

### Commit 前检查清单

- [ ] 本地 Jekyll 构建成功（`bundle exec jekyll build`，退出码 0）
- [ ] 视觉变更符合 `DESIGN.md` 规范
- [ ] 新增图片已放入 `/assets/images/posts/`
- [ ] Front matter 格式正确（如添加新文章）
- [ ] 没有遗留调试代码或临时文件

---

## 6. 项目布局详解

```
wujiaming88.github.io/
├── DESIGN.md              # 设计系统规范（唯一真相源）
├── AGENTS.md              # 本文件（开发者指南）
├── _config.yml            # Jekyll 配置
├── Gemfile                # Ruby 依赖
├── _layouts/              # 布局模板
│   ├── default.html       # 全局布局（导航、页脚、主题切换）
│   ├── single.html        # 文章页布局（TOC、封面、相关文章）
│   ├── list.html          # 列表页布局（首篇头条 + 行卡）
│   └── category.html      # 分类/标签归档
├── _includes/             # 可复用组件
│   ├── head.html          # <head> 标签（字体、meta、主题防闪烁）
│   ├── search-modal.html  # 搜索弹窗（Fuse.js）
│   ├── post-meta-badges.html   # 阅读时长/难度徽章
│   ├── post_styles.html   # 正文内样式增强（表格包裹、代码复制）
│   └── weekly-category.html    # 周报系列映射
├── assets/
│   ├── main.scss          # 全局样式、CSS 变量、主题
│   ├── post.css           # 文章页样式（精修层优先级已修复）
│   ├── home.css           # 首页样式（Hero、周报板、Bento）
│   ├── js/                # JavaScript（阅读进度、目录高亮）
│   └── images/posts/      # 文章封面图
├── _posts/                # Markdown 文章（YYYY-MM-DD-title.md）
├── articles/              # 深度文章入口页
├── weekly/                # 周报入口页
├── about.markdown         # 关于页
├── 404.html               # 404 页面
├── index.html             # 首页
└── .github/workflows/deploy.yml  # 自动部署流程
```

### CSS 架构

- **`main.scss`**：CSS 变量定义（颜色、字体、间距、圆角、投影），浅色/深色主题切换，全局重置，导航栏，页脚，动效降级
- **`post.css`**：正文排版（标题、段落、列表、链接、行内代码、代码块、引用块、表格、图片），文章页组件（TOC、上下篇、分享、相关文章），精修层（已修复优先级，H2 无竖条、表格斑马底、引用块单色柔光）
- **`home.css`**：首页 Hero、搜索框、周报板（3fr/2fr + 三联）、精选卡、深度文章 Bento 网格、筛选 chip

### 响应式断点

- **1200px+**：宽屏桌面，文章页显示左侧固定目录
- **769–1199px**：小桌面/平板横屏，目录内联到封面下方
- **569–768px**：平板竖屏/手机横屏，汉堡菜单，所有卡片竖排
- **≤568px**：手机，正文 16px（≤375px 仍保持 16px，不降至 15px）

---

## 7. Agent 使用指南

### 速查卡片（快速取值）

**颜色**（必须使用 CSS 变量）：
- 页面底色：`--bg-primary`（浅色 `#f8f7f4` / 深色 `#0a0a0b`）
- 卡片底色：`--bg-card`（浅色 `#ffffff` / 深色 `#141415`）
- 主色：`--accent`（浅色 `#4f46e5` / 深色 `#6d6ce8`）
- 正文文字：`--text-primary`（浅色 `#374151` / 深色 `#d4d4d8`）
- 次要文字：`--text-secondary`（浅色 `#6b7280` / 深色 `#71717a`）
- 标题文字：`--text-heading`（浅色 `#1f2937` / 深色 `#e4e4e7`）
- 描边：`--hairline`（卡片、图片），`--border-color`（输入框、按钮）

**字体**：
- 正文/界面：Inter + 系统中文
- 代码：JetBrains Mono
- 品牌字标：Space Grotesk

**正文排版**：
- 字号：16.5px
- 行高：1.85
- 最大宽度：46em（~759px）

**间距**（8px 网格）：
4 / 8 / 12 / 16 / 24 / 32 / 40 / 48px

**圆角**：
- 卡片：16px
- 按钮：8px
- 标签：4–10px
- 胶囊：999px

**投影**：
- 卡片：1px `--hairline` + `0 1px 2px rgba(17,24,39,0.04)`
- 代码块：`--shadow-float`

**动效**：
- 时长：150 / 250 / 400ms
- 缓动：`cubic-bezier(0.4,0,0.2,1)`
- 只动：`transform` 和 `opacity`

### 示例提示词

**新增首页区块**：

> 在 W.ai 首页新增一个『专题合集』区块：区块标题 1.1rem / 700，右侧配 0.72rem 大写英文眉标；内容为 3 列纯文字卡片（`.series-card` 同款：`--bg-card` 底、1px `--hairline` 描边、圆角 16px、内边距 18px 20px），悬停上浮 3px 且描边转 `--accent`，200ms。不使用渐变、阴影堆叠或图标。深色主题下所有颜色来自 token。

**新增文章页组件**：

> 给文章页加一个『关键数字』高亮块：外观与引用块同族——左侧 3px `--accent` 竖条、`color-mix(in srgb, var(--accent) 5%, transparent)` 底色、右侧圆角 12px、内边距 1.25rem 1.6rem、`--shadow-soft`。数字用 JetBrains Mono 并开启等宽数字，说明文字用 `--text-secondary`。不加边框、不加图标。

**新增筛选控件**：

> 做一个周报归档的年份切换控件：胶囊形 chip，内边距 7px 18px，0.85rem / 500，默认 `--bg-tertiary` 底 + 1px `--hairline`；选中态 `--accent` 实心白字；用 `<button aria-pressed>` 实现，键盘焦点为 2px `--accent` 外描边。

**重构表格样式**：

> 重构文章页表格：保持 `.table-copy-scroll` 横向滚动与自动列宽，按规范目标修正层叠：行间不画线，偶数行 `--accent` 3.5% 斑马底，整表 1px `--hairline` 外框与 `--shadow-soft`；浅色主题表头为 `--c-accent-700` 文字 + `--c-accent-50` 底，深色主题表头文字改用 `--accent-light`，对比度 ≥ 4.5:1。

### 迭代审计清单（改动后逐项核对）

1. **取色**：是否出现写死的色值？是否只引用了 `DESIGN.md` 第 3 节的变量？深色主题下是否正确切换？
2. **强调色**：主色是否只出现在链接、标记、当前状态与实心操作上？有没有被用作背景或标题色？
3. **线条与徽章**：有没有新增横线、边框或彩色徽章？能否用留白、字重或斑马底替代？
4. **字体**：是否只用了 Inter / JetBrains Mono / Space Grotesk 三族？字号是否落在 `DESIGN.md` 第 4.3 节的角色上？
5. **间距与圆角**：间距是否落在 8px 网格？圆角是否为 4 / 8 / 12 / 16 / 999px？
6. **投影**：是否超出 `DESIGN.md` 第 6 节的层级？有没有出现光晕或玻璃效果？
7. **动效**：是否只动 `transform` 与 `opacity`？时长是否为 150 / 250 / 400ms？`prefers-reduced-motion` 下是否可用？
8. **对比度与焦点**：正文对比度是否 ≥ 4.5:1？键盘操作时每个控件是否都有可见焦点？
9. **响应式**：在 375 / 768 / 1024 / 1440px 下是否无横向滚动、触控目标 ≥ 44px、表格与代码块可横向滚动？
10. **内容类型**：首页新增区块是否保持了「周报」与「深度文章」的分离？正文页是否保持单栏 40em？

---

## 8. 实施状态与待办事项

### 已完成（2026-12-05）

✅ **CSS 层叠修复**：`post.css` 精修层选择器优先级已提高，H2 无左竖条、表格用斑马底、引用块单色柔光  
✅ **删除 style-guide.md**：该文件及所有引用已清理  
✅ **移动端字号修正**：≤375px 正文保持 16px（原 15px）  
✅ **全局焦点样式**：`:focus-visible` 全局规则已添加  
✅ **跳转到正文链接**：无障碍 skip-to-content 已实现  
✅ **品牌标语统一**：关于页改为「探索 AI 前沿 · 记录工程实践」  
✅ **支持 toc_label**：目录标题现在读取 `page.toc_label`（默认「本页内容」）  
✅ **文字对比度优化**：浅色主题三级文字改为 `#6b7280`，深色主题二级/三级文字提升至 `#8a8a93`，满足 WCAG AA  
✅ **深色主题表头对比度**：表头文字改用 `--accent-light`，确保对比度 ≥ 4.5:1  
✅ **UI 图标统一为 SVG**：所有 chrome/UI emoji（导航、搜索、关于页、404 页）已替换为内联 SVG 线条图标  
✅ **关于页对齐规范**：去掉所有渐变（标题、按钮、统计数字、装饰线），改用纯主色或标题色  
✅ **正文行长缩窄**：从 46em 缩窄至 40em（约 40 个汉字/行），提升长文可读性

### 待实施（后续逐步优化）

**低优先级（已暂缓）**：

🔲 **封面图格式优化**：新图导出为 WebP/AVIF（不批量转换现有 ~337MB PNG 库）

---

### 已知未生效的配置

- `overlay_filter`：文章 front matter 中大量出现，模板未读取
- `toc_sticky`：文章 front matter 中大量出现，模板未读取
- `minimal_style`：`_config.yml` 中定义，代码中未引用
- `--font-serif`：CSS 变量已定义，字体未加载
- `featured: true`：首页逻辑支持，目前无文章设置

**建议**：新文章不要依赖以上字段（除非明确实现了读取逻辑）。

### 过往设计决策记录

**CSS 层叠问题（2026-06-18 发现，2026-12-05 修复）**：

- **问题**：`post.css` 分三层，前部基础规则选择器为 `article.post .post-content xxx`（优先级 0,2,2），后部精修层为 `.post-content xxx`（优先级 0,1,1），精修层无法覆盖基础规则
- **症状**：H2 仍带左侧 4px 竖条、表格仍有逐行横线、引用块仍为渐变底、段落间距仍为 1rem（规范目标 1.35rem）
- **方案**：将精修层选择器统一改为 `article.post .post-content xxx`，提升优先级到 0,2,2
- **结果**：所有文章页外观变化，视觉更克制（无装饰线条、斑马底替代横线、单色柔光）

---

## 9. 常见问题

### Q: 我可以使用 Tailwind CSS 或 Bootstrap 吗？

**不可以。** 本站使用纯 CSS，所有样式已在 `main.scss`、`post.css`、`home.css` 中定义，遵循 `DESIGN.md` 规范。引入 CSS 框架会与现有样式冲突。

### Q: 如何添加新的分类或标签？

直接在文章 `categories` 或 `tags` 字段中使用即可。Jekyll 会自动生成归档页面。分类请使用规范大小写（AI / Research / News / OpenClaw 等）。

### Q: 如何测试深色主题？

在浏览器中点击导航栏右上角的主题切换按钮（月亮/太阳图标）。或在开发者工具中切换 `<html data-theme="dark">`。

### Q: 构建时出现图片找不到的错误怎么办？

检查文章 front matter 中的 `header.overlay_image` 路径是否正确，文件是否存在于 `/assets/images/posts/` 目录。构建流程会严格校验封面图。

### Q: 如何在本地调试搜索功能？

运行 `bundle exec jekyll serve` 后，访问 `http://localhost:4000`，点击搜索按钮。搜索数据来自 `/search-index.json`（由 Jekyll 构建时生成）。

### Q: 我可以修改品牌颜色或字体吗？

**不可以。** 品牌视觉已冻结（DESIGN.md § 1.3）：暖白底 `#f8f7f4`、靛蓝 `#4f46e5`、Inter + JetBrains Mono + Space Grotesk。任何品牌变更需要明确授权。

### Q: 为什么有些 front matter 字段不生效？

参见「已知未生效的配置」章节。`overlay_filter`、`toc_sticky` 等字段虽然在很多文章中出现，但模板尚未实现读取逻辑。

---

## 10. 参考资源

- **设计规范**：`DESIGN.md`（必读）
- **Jekyll 文档**：https://jekyllrb.com/docs/
- **GitHub Pages 文档**：https://docs.github.com/en/pages
- **Markdown 语法**：https://www.markdownguide.org/basic-syntax/
- **UI/UX 风格来源**：
  - [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)（文档结构范式）
  - [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)（风格选型）

---

**更新记录**：

- 2026-12-05：初始版本，整合自 DESIGN.md 相关章节并补充实际仓库约定
