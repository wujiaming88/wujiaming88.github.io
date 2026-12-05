# W.ai 组件手册 · COMPONENT.md

> 版本 v1.0（2026-12-05）· 适用范围：https://wujiaming88.github.io 全站
> 读者：改界面的人、AI 编码 Agent
> 用法：做或改一个已有控件时先看本文件，确认用途、DOM、状态、键盘与文案。颜色、字号、间距、圆角、投影以 `DESIGN.md` 为准，本文件不重复 token 表。内容字段与周报/深度文章的组织见 `CONTENT.md`。构建流程见 `AGENTS.md`。

**本文件只记录当前 `main` 上真实存在的界面。** 依据是 `_layouts/`、`_includes/`、`assets/main.scss`、`assets/post.css`、`assets/home.css` 与各页面模板，不是设想稿。

文章页**没有**分享条，也**没有**微信 / 小红书二维码弹窗（`.share-btn` 与对应 modal 已从模板移除）。不要把它们当作现有组件补回去。

视觉纪律（主色只用在链接、当前位置、激活筛选与少量实心操作；不新增渐变按钮、光晕、表情符号图标）一律回 `DESIGN.md`。下面只在「现状与规范不一致」时点明现行 DOM，避免把旧实现写成目标。

---

## 1. 全站共同行为

这些规则跨组件，各节不再重复。

| 事项 | 现行行为 | 来源 |
|---|---|---|
| 键盘焦点 | `:focus-visible` 为 2px `--accent` 外描边、偏移 2px、圆角 4px | `assets/main.scss` |
| 减少动效 | `prefers-reduced-motion: reduce` 时，动画、过渡时长降到 0.01ms，并关闭平滑滚动 | `assets/main.scss` 末尾 |
| 主题 | `<html data-theme="dark">` 为深色；无该属性为浅色。颜色只来自 CSS 变量 | `assets/main.scss` |
| 锚点滚动 | `default.html` 给所有 `a[href^="#"]` 绑了 `scrollIntoView({ behavior: 'smooth' })` | `_layouts/default.html` |
| 语言 | `<html lang>` 默认 `zh-CN` | `_layouts/default.html`、`_config.yml` |

新增控件沿用同一套焦点与降级，不另造焦点色。

---

## 2. 跳转到正文

**用途**：键盘用户第一次 Tab 时跳过导航，进入主内容。

**结构**：`default.html` 在 `<body>` 内第一个节点：`<a href="#main-content" class="skip-to-content">跳转到正文</a>`。目标是 `<main id="main-content">`。

**状态**：

- 默认：`top: -40px`，视口外。
- 聚焦：`top: 0`，主色底、白字、字重 600，圆角只在右下。`z-index: 10000`，高于搜索弹窗。

**交互**：Tab 聚焦后可见；Enter 或点击走到 `#main-content`（同时被全局平滑滚动处理）。没有 hover 样式。

**文案**：固定「跳转到正文」。

**无障碍**：真实链接，聚焦即可见。不要改成 `display: none`，否则无法用键盘到达。

---

## 3. 导航栏与主题切换

**用途**：全站吸顶导航。品牌回首页；「文章」「周报」进栏目；「关于」进关于页；搜索与主题在右侧。

**结构**（`_layouts/default.html` + `assets/main.scss`）：

```
nav.navbar
  .navbar-content
    a.navbar-brand          「W」+ .brand-dot + 「ai」
    button#navbar-toggle    汉堡，三条 span
    ul#navbar-nav.navbar-nav
      li.nav-has-dropdown   文章（当前在 /articles/ 时加 .is-active-section）
        a.nav-link[aria-haspopup]
        button.nav-submenu-toggle
        ul.nav-dropdown
      li.nav-has-dropdown   周报（/weekly/）
      li                    关于
      li.nav-actions
        button#navSearchBtn.nav-icon-btn
        button#themeToggle.nav-icon-btn.theme-toggle
```

品牌字标下有眉标 `EXPLORE · BUILD`（`.navbar-brand::after`）。≤768px 隐藏眉标，导航高度从 66px 变为 56px。

**文章下拉文案**：全部文章、Agent 与协议、OpenClaw 实践、大模型与研究、趋势与商业。

**周报下拉文案**：全部周报、AI 动态周报、AI Agent 周报、AI 投资周报、AI 创业公司周报、AI+产业周报、AI Agent 基础设施周报、具身智能机会雷达周报、武汉光谷资讯周报。

**状态**：

| 状态 | 表现 |
|---|---|
| 默认 | 吸顶，`z-index: 1000`。底色 `--navbar-bg`，16px 背景模糊，底边 `--border-light`。不支持 `backdrop-filter` 时回退为不透明白 / 深色近黑 |
| 链接悬停 | 标题色；底部细下划线自中间展开 |
| 当前栏 | `.nav-link.active`：主色下划线、字重 600。所在分区 `.is-active-section > .nav-link` 为主色、字重 600 |
| 桌面菜单 | 悬停 `.nav-has-dropdown` 展开 `.nav-dropdown`（`z-index: 1100`）。点击主链接再切换 `.clicked-open`。点击导航外空白去掉 `.clicked-open` |
| 移动菜单关 | `.navbar-nav` 不显示。汉堡 `aria-expanded="false"` |
| 移动菜单开 | `.navbar-nav.open` 与 `.navbar-toggle.open`。二级默认收起 |
| 二级展开 | `.nav-item.open`；`＋` 按钮旋转 45°，`aria-expanded="true"`。父级 `.nav-link` 的 `aria-expanded` 同步 |
| 主题浅色 | 月亮图标显示，太阳图标 `display: none` |
| 主题深色 | 相反。`html[data-theme="dark"]` |

**交互**：

- 汉堡 `toggleNav()`：切换 `.open`，关闭时收起所有二级菜单。
- 移动端点二级链接、关于、品牌，会关掉整层抽屉。桌面 `＋` 按钮隐藏，手风琴只在 ≤768px。
- 主题 `toggleTheme()`：在 light / dark 间切换，写入 `localStorage.theme`，并换图标。
- 首屏主题在 `_includes/head.html`：已保存的 `theme` 优先；没有保存且系统 `prefers-color-scheme: dark` 时直接设 `data-theme="dark"`，避免闪烁。
- 搜索按钮调用 `openSearchModal()`（见第 4 节）。

**文案**：汉堡 `aria-label="菜单"`。搜索 `aria-label="搜索"`。主题 `aria-label="切换主题"`（不随当前主题改写）。二级按钮为「展开 文章 子菜单」「展开 周报 子菜单」。下拉 caret 是 `▾`，`aria-hidden="true"`。

**无障碍**：导航是 `<nav>`。汉堡、二级按钮、图标按钮都是 `<button>`。下拉容器 `role="menu"`。图标 SVG 设 `aria-hidden`。桌面下拉主要靠悬停，键盘用户仍可 Tab 到主链接与子链接；没有方向键漫游。主题按钮不宣告当前是浅色还是深色，只切换状态。

---

## 4. 首页搜索框与搜索弹窗

**用途**：全站检索。首页搜索框只负责打开弹窗；真正输入在弹窗里。数据是构建期生成的 `/search-index.json`（Fuse.js，本地 `assets/js/fuse.min.js`），字段为标题、URL、日期、系列、标签、分类、摘要，不含正文。

### 4.1 首页搜索框

**结构**（仅 `index.html`，样式 `assets/home.css`）：`.search-wrapper > .search-box`，内有 SVG、`input.search-input[readonly]`、`<kbd class="search-shortcut">⌘K</kbd>`。

**状态**：默认卡片底、1px `--border-color`、圆角 16px。悬停或 `:focus-within` 时描边转主色，并出现主色浅外圈。≤768px 隐藏 `⌘K`。

**交互**：点击整块或只读输入框调用 `openSearchModal()`。框本身不接受查询。键盘唤起靠全局 `⌘K` / `Ctrl+K`，不靠在这个只读框里打字。

**文案**：占位「搜索文章标题和内容...」。整块 `aria-label="搜索文章"`。`.search-box` 是 `<div>`，不是按钮。

### 4.2 搜索弹窗

**结构**（`_includes/search-modal.html`，全站引入）：

```
.search-modal#searchModal
  .search-modal-overlay          点击关闭
  .search-modal-container[role=dialog][aria-modal=true][aria-label=站内搜索]
    .search-modal-header
      SVG + input#searchModalInput + button.search-modal-close
    .search-modal-results
    .search-modal-footer         ⌘K / ESC / ↑↓ / Enter
```

`z-index: 9999`。打开时加 `.active`（`display: flex`），面板最大宽 640px、最大高 70vh、圆角 12px，距顶 10vh。遮罩 `rgba(0,0,0,.6)` 加 4px 模糊。

**状态**：

| 状态 | 表现 |
|---|---|
| 关闭 | `display: none`。关闭时清空输入、回到发现面板，焦点还给打开前的元素 |
| 打开 | 锁住 `body` 滚动，焦点进输入框并全选 |
| 空查询 | 发现面板：8 条周报系列、最新 5 篇、热门标签前 12 |
| 加载索引 | 「搜索中...」 |
| 有结果 | 最多 20 条。深度文章（`seriesSlug === "deep"`）一组，其余按系列分组。命中片段用 `<mark>` |
| 无结果 | 「未找到"…"相关的文章」，并提示换关键词 |
| 索引失败 | 「搜索索引加载失败」/「请刷新页面重试」 |
| 键盘高亮 | 当前项 `.search-result-item.highlighted`，滚入可视区 |

**交互**：

- 打开：导航搜索按钮、首页搜索框、404「搜索文章」、`⌘K` / `Ctrl+K`。已打开时再按 `⌘K` 关闭。
- 输入防抖 250ms 后检索。
- `↓` / `↑` 移动高亮；`Enter` 打开高亮项，没有高亮则打开第一条。
- `Esc` 或点遮罩、点「✕」关闭。
- Tab / Shift+Tab 在弹窗内可聚焦元素间循环。

**文案**：占位「搜索文章标题、标签、系列…」。输入 `aria-label="搜索文章标题和内容"`。关闭按钮 `aria-label="关闭搜索"`，可见字符是 `✕`。页脚提示：`⌘K 打开搜索`、`ESC 关闭`、`↑↓ 导航`、`Enter 选择`。发现面板小标题：周报系列、最新文章、热门标签。

**无障碍**：容器 `role="dialog"`、`aria-modal="true"`。打开移入焦点，关闭归还焦点。索引失败时的空状态图标仍是字符「⚠️」，不是 SVG。

**系列名**：发现面板的 8 条系列与首页周报主线一致。搜索结果里的系列名来自 `search-index.json` 的 `case`：`industry`、`embodied` 没有单独中文标签，会落到 slug 原文；其余系列有中文名。详见 `CONTENT.md`。

---

## 5. 按钮

站内很少用通用按钮类。下表是现行控件，视觉数值回 `DESIGN.md` 第 7.2 节。没有禁用态的统一类；某个控件若不可用，现行代码是不渲染，而不是 `.disabled`。

| 控件 | 结构 | 状态与交互 | 文案 |
|---|---|---|---|
| 次级链接 `.page-btn` | 首页「查看全部文章归档 →」，`<a>` | 卡片底、主色字。悬停变主色实心白字 | 查看全部文章归档 → |
| 图标按钮 `.nav-icon-btn` | 搜索、主题 | 无边框。悬停不透明、三级底、上浮 1px。移动端触控区放大到约 44px | 见第 3 节 |
| 筛选 chip `.filter-chip` | 首页深度文章，`<button>` | 默认三级底、胶囊。悬停描边变深、文字转标题色。`.active` 主色实心白字。点击 `filterPosts`：隐藏不匹配的 `.post-card`（`.is-hidden`），改写区块标题与篇数 | 全部深度、Agent、OpenClaw、LLM / 研究、商业 / 资本、其他（只渲染当前有文章的主题） |
| 404 按钮 `.error-btn` | `<a>` 或 `<button>` | 描边卡片。悬停描边与文字转主色、上浮 2px。`.error-btn--primary` 主色实心白字 | 返回首页、全部文章、搜索文章 |
| 关于页 `.contact-btn` | `<a>` | `.contact-btn-primary` 主色实心；`.contact-btn-outline` 描边。悬停上浮 2px。描边款悬停时描边与文字转主色 | GitHub →；邮箱地址 |
| 目录折叠 `.toc-header` | `<button>` | 见第 8 节 | 本页内容 / `toc_label` |
| 代码 / 表格复制 | 脚本插入的 `<button>` | 见第 9、10 节 | 复制 / 已复制 |
| 返回顶部 | 脚本创建的 `<button>` | 见第 12 节 | `↑`，名称是「返回顶部」 |

筛选 chip 用 `.active` 表示当前项，**没有** `aria-pressed`。同一时刻只有一个 `.active`。键盘可聚焦，Enter / Space 触发 `onclick`。

---

## 6. 卡片

整张卡片是一个链接（或关于页那种不可点的信息块）。卡内不再套第二层链接。颜色、描边、圆角、悬停上浮的数值见 `DESIGN.md` 第 7.3 节。下面只记结构与状态。

### 6.1 首页周报卡

**结构**：`article.weekly-card` > `a.weekly-card-link` > `.weekly-card-img`（图或占位 + `.weekly-pill`）+ `.weekly-card-body`（日期、「最近一周」、标题、摘要）。

**版式**（只渲染最近 7 天、且能归入周报系列的文章；一篇都没有则整块不输出）：

| 序号 | 类 | 结构 |
|---|---|---|
| 第 1 篇 | `.weekly-card-lead` | 图上文下，大卡 |
| 第 2–4 篇 | `.weekly-card-row`，包在 `.weekly-side-list` | 左图右文 |
| 第 5 篇起 | `.weekly-card-mini`，包在 `.weekly-strip` | 图上文下，小卡 |

**状态**：悬停上移，图片放大。胶囊 `.weekly-pill` 盖在图的左下角。

**文案**：胶囊为 AI 动态、AI Agent、AI 投资、AI 创业、AI+产业、Agent 基建、具身智能、武汉光谷。元信息里固定有「最近一周」。区块标题「最近一周周报」，眉标 `Weekly Briefings`，右侧链接「全部周报 →」。

### 6.2 首页精选卡与深度文章卡

**精选**：一条 `a.featured-card`。优先 `featured: true` 的非周报；目前没有文章设置该字段，因此取最新一篇非周报。图上 `.featured-badge` 显示的是**第一分类**，没有分类时为「技术」，不是「精选」二字。右侧标题、日期、作者、摘要、「阅读全文 →」。

**深度文章 Bento**：`article.post-card[data-series]` > `a.post-card-link`。图、元信息（日期 · 分类 · 阅读时长）、标题、摘要、「阅读全文 →」、最多 2 个 `.tag-sm`。筛选后不匹配的卡加 `.is-hidden`。栅格：首卡跨 2 列 × 2 行，第 2、3 张在宽屏横排，≤980px 起改为等宽列。细节见 `DESIGN.md` 第 5.3、9.2 节。

### 6.3 列表页头条与行卡

**结构**（`_layouts/list.html`）：`article.feed-item`（第一篇加 `.feed-item--lead`）> `a.feed-link` > `.feed-thumb` + `.feed-body`。

**状态**：悬停上移约 3px，描边转主色，标题转主色，「阅读 →」右移 3px，缩略图放大。≤768px 全部改为上图下文（行卡图高 180px，头条 200px）。

**文案**：元信息「分类 · 日期」。无封面时缩略图用分类名做占位。标签最多 3 个 `.feed-tag`。空列表：「本栏目暂未有文章，敬请期待 ✨」。页头是标题、可选 `page.description`、计数胶囊「N 篇」。

### 6.4 系列导览卡

仅 `/weekly/` 正文里的「从这里开始」。`a.series-card`：标题、一段说明、「查看 →」。8 张，对应 8 条主线。3 列；≤860px 为 2 列；≤560px 为 1 列。悬停上浮 3px，描边转主色。

### 6.5 相关阅读卡

见第 9 节。

### 6.6 关于页方向卡与分类总览卡

方向卡见第 13 节。分类总览见第 14 节。

---

## 7. 标签、胶囊与筛选

视觉尺寸回 `DESIGN.md` 第 7.4 节。现行落点：

| 类 / 位置 | 内容 | 是否链接 |
|---|---|---|
| `.weekly-pill` | 周报系列短名，盖在封面上 | 否，跟整卡走 |
| `.post-card-cat`、`.feed-cat` | 文章第一分类 | 否 |
| `.tag-sm`、`.feed-tag` | `#` + 标签，卡片上最多 2 或 3 个 | 否 |
| `.filter-chip` | 首页主题筛选 | 是按钮，见第 5 节 |
| `.list-count` | 「N 篇」 | 否 |
| 文末标签 | 「标签：」+ `#标签`，在正文之后 | 否，不可点 |
| `.meta-badge--time` | 阅读时长 | 否 |
| `.meta-badge--diff` | 仅当文章写了 `difficulty` | 否。当前文章都没有这个字段，徽章不出现 |
| `.meta-badge--pv` | 「阅读 N 次」 | 否。默认隐藏，见第 8.6 节 |
| 分类页 `.count-badge`、标签页计数 | 篇数 | 否 |
| `/categories/` 标签云 `.tc-tag` | 标签名 + 上标篇数 | 链到 `/tags/#tag-…` |

文章页头部的时长、难度、阅读量被样式收成纯文本（透明底、无边框），与 `DESIGN.md`「头部元信息是纯文本」一致。列表卡里的 `.meta-badges--inline` 仍是小胶囊；若将来写了 `difficulty: 入门|进阶|高级`，列表上会带对应色点，头部仍是文字「难度 …」。

---

## 8. 文章页骨架

布局：`_layouts/single.html`。顺序是阅读进度条、`.post-layout`（目录槽 + `article.post`）、页脚在 `.post-layout` **之外**。文章内顺序：标题与元信息、封面、正文、文末标签、相关阅读、上一篇/下一篇。没有分享区。

### 8.1 阅读进度条

**用途**：表示整页滚动进度，不是目录进度。

**结构**：`.reading-progress` > `.reading-progress-bar#reading-progress-bar`。`aria-hidden="true"`。固定在视口顶，高 3px，主色，`z-index: 1001`，`pointer-events: none`。

**交互**：`assets/js/reading-progress.js` 用 `requestAnimationFrame` 节流。宽度 = 已滚动距离 /（文档高 − 视口高）。没有键盘操作。

### 8.2 目录

**用途**：跳到正文 H2–H4。少于 2 个标题，或 front matter `toc: false` 时不出现。

**结构**：

```
.post-layout
  .post-toc-slot
    nav#post-toc.post-toc[aria-label=目录]
      button#toc-toggle.toc-header[aria-expanded][aria-controls=toc-body]
        .toc-title + .toc-chevron
      .toc-progress > .toc-progress-bar#toc-progress-bar
      .toc-body#toc-body    脚本填入 ul > li > a
  article.post
```

标题默认「本页内容」，`page.toc_label` 可改（周报常用「本期目录」）。Chevron 是 CSS 边框，不是字符图标。

**状态**：

| 状态 | 表现 |
|---|---|
| 桌面 ≥1200px | `.post-toc-slot` 绝对定位在栏内，宽 232px，对齐到视口左缘约 20px。`.post-toc` 为 `position: sticky; top: 80px`，`max-height` 限制在视口内，目录过长时在栏内滚动。栏的底在 `.post-layout` 结束处，也就是页脚之前，滚出文章后目录跟着离开，不盖住页脚 |
| <1200px | 脚本把 `nav.post-toc` 插到封面（没有封面则插到标题）后面。样式改为通栏卡片，不再 sticky |
| 展开 | `aria-expanded="true"`，chevron 向下，`.toc-body` 可见 |
| 折叠 | `.toc-body.collapsed`（≤768px 同时有 `.mobile-collapsed`）：`max-height: 0`、透明度 0。Chevron 指向右。按钮 `aria-label` 改为「展开目录」 |
| 当前章节 | 链接 `.toc-active`：主色字、2px 主色左边、主色 8% 底 |
| 悬停 | 主色字、主色约 6% 底 |
| 隐藏 | 标题不足 2 个：`display: none` |

≤768px 初次进入默认折叠，仍可点头部展开。

**交互**：`toggleToc()` 只切换 class 与 `aria-expanded`。点击条目平滑滚到标题上方约 80px，并 `pushState` 写入 hash。滚动时（50ms 节流）按 `scrollY + 100` 点亮当前标题，并更新目录顶上那条 2px 进度（这是目录进度，与第 8.1 节的全页进度条不是同一个元素）。H2 / H3 / H4 用缩进、字号、字色区分，不超过三级。

**无障碍**：`<nav aria-label="目录">`。折叠控件是按钮，`aria-controls="toc-body"`。链接文字即标题原文。标题由脚本补 `id`（已有 `id` 则保留）。正文 H2、H3 另有 `scroll-margin-top: 90px`。

### 8.3 标题与元信息

**结构**：`header.post-header` > `h1.post-title` + `.post-meta`（`<time>`、可选作者、分类用逗号拼接、`post-meta-badges.html` 的 header 样式）。

**文案**：日期「YYYY年MM月DD日」。作者默认来自 `_config.yml` 的 `author: W.ai`。阅读时长是估算值：「约 N 分钟阅读」（中文约 350 字/分钟，英文约 220 词/分钟，先去掉 `<pre>` 再估算，最少 1 分钟）。列表卡上同一组件写作「N 分钟」，不带「约」和「阅读」。

### 8.4 封面

**结构**：有 `page.header.overlay_image` 才输出 `.post-cover` > `img` + 可选 `.post-cover-caption`。图片 `width="1200" height="675"`、`loading="lazy"`，`alt` 用文章标题。

**状态**：16:9 区域，最大高 420px（≤768px 为 220px），圆角 16px（窄屏 12px），1px `--hairline`。底部有一层约 100px 的黑色渐变，用来托白字图注（这是封面读图注的遮罩，不是界面装饰渐变）。悬停时图片略放大。

**文案**：图注即 `header.caption`，白字 0.85rem，压在图的底部。写法见 `CONTENT.md`。

### 8.5 正文内组件

容器 `.post-content`，`max-width: 40em`。精修层选择器是 `article.post .post-content …`，盖过同文件前部的旧规则。读者看到的是精修层。

**引用块** `blockquote`：左侧 3px 实色 `--accent`；底为 `color-mix(in srgb, var(--accent) 5%, transparent)`，不是渐变；右侧圆角 12px；内边距 1.25rem 1.6rem；`--shadow-soft`。大引号 `::before` 被关掉。没有折叠态。

**表格**：构建结果仍是 Markdown `<table>`。`post_styles.html` 在浏览器里包成：

```
.table-copy-wrapper
  button.table-copy-btn
  .table-copy-scroll
    table
```

横向滚动只发生在 `.table-copy-scroll`。列宽 `table-layout: auto`，表格按内容撑开，窄于容器时至少 100%。单元格 `min-width: 6em`，`word-break: keep-all`。首列不换行并加粗，末列不换行。行与行之间没有横线；偶数行主色 3.5% 斑马底。外框 1px `--hairline`，投影 `--shadow-soft`。表头不转大写、字距 0，浅色主题文字 `--c-accent-700`、底自 `--c-accent-50` 向下淡出，下面只留 1px `--hairline`。深色主题表头文字改为 `--accent-light`，底色变量没有单独覆写。

复制按钮：悬停表格或键盘聚焦时出现。触屏（`hover: none`）隐藏，避免挡住单元格。成功后文案变为「✅ 已复制」，2 秒后回到「📋 复制」；失败为「❌ 复制失败」。复制内容是 TSV，并在支持时附上 `text/html`。`aria-label="复制表格"`。

**代码块**：Rouge 包成 `.highlighter-rouge`。右上角脚本插入 `button.code-copy-btn`，`aria-label="复制代码"`。桌面默认透明，悬停 `pre` 或按钮 `:focus` 时出现。触屏常显，最小约 44×44px。文案「复制」→ 成功「已复制!」（2 秒，加 `.copied`）→ 失败「复制失败」。`language-mermaid` 的块不加复制按钮，由 `head.html` 换成 `.mermaid`（主题在加载时按当前 `data-theme` 选定，之后切主题不会重绘）。代码块底色不随主题变化，投影 `--shadow-float`，不显示行号和窗口点。

**行内代码**：主色字，圆角 6px，0.85em，主色淡底加淡描边。数值见 `DESIGN.md` 第 7.6 节。

**图片与图注**：正文 `img` 圆角 16px、1px `--border-light`、懒加载由插件补。`figcaption` 居中、斜体、次要文字色。

**分隔线**：正文 `<hr>` 保留在 DOM 里，高度与外边距为 0，看不见。

**列表**：圆点与序号为主色。

**链接**：主色，悬停下划线自左向右展开。

### 8.6 阅读量

`_config.yml` 的 `pageview_api` 有值时，文章页给 `body` 加上 `data-pv-api`，并加载 `assets/js/pageviews.js`。徽章 `.meta-badge--pv` 初始 `display: none`。脚本对当前路径 `POST /api/pv`，成功后显示「阅读 N 次」（等宽数字）；失败保持隐藏。列表页不请求、不显示。

### 8.7 文末标签

有 `page.tags` 才出现。一行「标签：」加若干 `#标签` 胶囊（三级底、1px `--hairline`、圆角 4px）。不是链接。

---

## 9. 相关阅读

**用途**：文末推荐最多 4 篇。

**结构**：`.related-posts` > `h3`（书本 SVG + 「相关阅读」）> `.related-posts-grid` > `a.related-post-card`（`.related-post-title` + `.related-post-meta`）。没有匹配时一段 `.no-related`：「暂无相关文章」。

**选取**：先收集共享任一标签的其他文章，再补上同一分类（取 `categories` 的第一个）的文章，`uniq` 后取前 4。顺序依赖 Jekyll 的标签/分类数组，不是手工精选。

**状态**：卡片纯文字，圆角 8px。悬停上移 2px，标题转为标题色。≤768px 网格改为 1 列。

**无障碍**：每张卡是一个链接，链接名即标题。标题用的是 `h3` 里的文字「相关阅读」，卡片标题是 `div`，避免多级标题跳级。

---

## 10. 上一篇 / 下一篇

**结构**：`.post-nav` > `.post-nav-container`。有 `page.previous` 时输出 `.post-nav-item.left` 和 `.post-nav-divider`；有 `page.next` 时输出 `.post-nav-item.right`。这是 Jekyll 按日期的相邻文章，不按周报系列跳。

**状态**：三栏网格（左 | 1px 分隔 | 右）。标签 0.82rem 主色，左侧标签前有 `←`，右侧标签后有 `→`。标题最多 2 行。悬停时链接底变为 `--bg-tertiary`，标题转主色。≤768px 改为单列、分隔线隐藏、两侧都左对齐。

**文案**：「上一篇」「下一篇」。只有一侧存在时，另一侧不渲染；仅有上一篇时分隔线仍会输出。

---

## 11. 页脚

**结构**：`footer.footer` > `.footer-content`。≥769px 是一行，垂直居中：左 `.footer-brandline`（`.footer-brand` 的 W · ai，与导航同一套字标，加 `.footer-desc`），中 `nav.footer-links`，右 `.footer-copy`。≤768px 收成两行：第一行字标与眉标，第二行 `.footer-meta`（链接与版权并排）。不是四行居中堆叠。

**文案**：描述「Deep Tech Research」。链接：GitHub（`https://github.com/wujiaming88`，新窗口）、关于、RSS（`/feed.xml`），中间用 `·`。版权「© {年} W.ai」。

**状态**：无展开。链接默认主色，悬停转为 `--accent-light`。顶部分隔是 1px `--hairline`。上方外边距 `--sp-5`（24px）；上下内边距窄屏 `--sp-4`（16px）、桌面 `--sp-5`（24px）。行内间距 `--sp-2` / `--sp-3`。窄屏右侧内边距为 `--sp-8` + `--sp-6`（80px），769–1199px 时版权再右移 `--sp-8` + `--sp-1`，避开右下角 44px 的返回顶部。没有「分享」入口，也不加社交图标。

**无障碍**：链接区是 `nav`，`aria-label="页脚"`。GitHub 使用 `target="_blank"` 与 `rel="noopener noreferrer"`，模板没有额外的「新窗口」提示。≤768px 时每个链接热区至少 44×44px，热区之间至少 8px。

---

## 12. 返回顶部

**结构**：`default.html` 在运行时创建 `<button aria-label="返回顶部">`，文字是 `↑`，固定在右下（距边 1.5rem），44×44px，主色圆，`z-index: 1000`。

**状态**：滚动距离不超过一屏时 `opacity: 0` 且 `visibility: hidden`。超过一屏后可见。点击平滑回到顶部。滚动监听用 `requestAnimationFrame`。

**无障碍**：隐藏时 `visibility: hidden`，不在 Tab 序列里。名称是「返回顶部」，不依赖箭头字符。

---

## 13. 关于页

**用途**：站点自述。`about.markdown`，最大宽 800px。

**结构与文案**（自上而下）：

1. `.about-logo`：Space Grotesk 的 W + 主色圆点 + ai。下面一句「探索 AI 前沿 · 记录工程实践」。标题色与次要文字色，无渐变。
2. 「关于博客」三段 `.about-text`。
3. 「研究方向」：四张 `.dir-card`（AI Agent、大语言模型、工程实践、技术调研）。图标容器类名仍是 `.dir-emoji`，内容是 28px 描边 SVG，主色，没有表情符号。悬停描边转主色、上浮 2px。窄屏 1 列。
4. `.stats-row`：篇文章、个分类、个标签。数字是纯 `--accent`，来自 `site.posts.size` 等，不是手写。
5. 「联系方式」：主色实心「GitHub →」（新窗口）与描边按钮「garming.wu@gmail.com」。无渐变。

小节标题下有一条 40×3px 的主色短线，是纯色，不是渐变。

---

## 14. 列表、分类与标签归档

**列表页** `_layouts/list.html`：`/articles/`、`/weekly/` 及子栏目。最大宽 920px。卡片见第 6.3、6.4 节。`list_kind` + `bucket` 决定收录哪些文章，规则在 `CONTENT.md`。

**单个分类 / 标签页** `_layouts/category.html`、`_layouts/tag.html`：最大宽 800px。一行一条 `a`：等宽日期、标题、最多 3 个小标签。悬停为主色约 6% 的底，标题转主色。无缩略图。

**分类总览** `/categories/`：标题「🗂️ 探索分类」。`.cat-card` 是可点击的 `<div>`（`onclick`），展示表情符号、分类名、篇数、最新标题截断。点击展开 `.cat-posts-panel`（`.active`），同时收起上一块。面板里的文章是链接。标签云按篇数分三档（≥8、≥4、其余），链到 `/tags/#tag-slug`。这块总览仍使用表情符号，并且高篇数标签使用了主色渐变；导航、关于页、404 的操作按钮已经改为 SVG。新控件不要仿照这里的表情符号和渐变，视觉以 `DESIGN.md` 为准。分类卡不是 `<button>`，键盘不能展开面板。

---

## 15. 404

**结构**：`.error-page`。大号 `404`（Space Grotesk、纯主色）、标题「页面走丢了」、说明、三个操作、`.error-recent` 最新 6 篇。

**文案**：说明为「抱歉，您访问的页面不存在或已被移动。不妨从下面继续探索 👇」。三个操作：返回首页、全部文章、搜索文章（有 `openSearchModal` 就开弹窗，否则回首页）。列表项是标题 + `YYYY.MM.DD`。

**状态**：主按钮实心主色；其余描边。悬停上浮 2px。操作按钮是 SVG，不是表情符号。

---

## 16. 不存在的组件

当前模板与样式里没有这些交互，文档与新页面都不要当作现有能力：

- 文章分享条，以及微信、小红书、微博、X、复制链接的分享弹窗。
- 评论区。`single.html` 里的 Disqus 片段只在同时设置了 `site.disqus` 与 `page.comments` 时输出；`_config.yml` 没有 `disqus`。
- 首页分页。`.pagination` / `.page-btn` 的样式还在 `home.css`，首页实际出口是「查看全部文章归档 →」，文章列表在页面内一次渲染完。
