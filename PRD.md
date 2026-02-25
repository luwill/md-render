# 产品需求文档 (PRD)：ModernMD - 现代审美 Markdown 在线编辑器

## 1. 产品概述
**产品名称**：ModernMD (暂定名)
**产品定位**：一款追求极致排版美学、专为开发者与科研工作者设计的 Markdown 在线编辑器。
**核心价值**：提供开箱即用的现代排版规范，拥有顶级的代码高亮（Shiki）与数学公式（KaTeX）渲染体验，支持丰富的扩展语法与高质量导出。

## 2. 目标用户
*   **开发者/程序员**：需要编写技术博客、开源项目 README、API 文档，对代码高亮要求极高。
*   **科研人员/学生**：需要频繁输入复杂的数学公式、绘制流程图。
*   **内容创作者**：追求排版美感，需要将内容导出为精美长图或 PDF 进行跨平台分享。

## 3. 核心功能需求 (Functional Requirements)

### 3.1 编辑与预览核心体验
*   **双栏布局**：左侧为纯文本编辑区，右侧为实时渲染预览区。
*   **同步滚动**：编辑区与预览区实现按节点同步滚动（Sync Scroll）。
    *   **实现要求**：在 remark/rehype AST 阶段为每个块级节点注入 `data-source-line` 属性，CodeMirror 与预览区通过行号映射表双向驱动滚动。
    *   **风险提示**：这是整个项目中实现难度最高的功能之一，需在 Phase 2 前做独立技术 spike，验证方案可行性后再排期。
*   **专注模式 (Zen Mode)**：支持隐藏侧边栏和工具栏，全屏沉浸式写作。
*   **本地存储**：内容实时自动保存到浏览器 LocalStorage，防止意外丢失。支持通过 [File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API) 打开和保存本地 `.md` 文件（浏览器兼容时启用，否则降级为下载）。
*   **键盘快捷键**：支持常用格式化操作：
    *   `Ctrl/Cmd + B`：加粗
    *   `Ctrl/Cmd + I`：斜体
    *   `Ctrl/Cmd + K`：插入链接
    *   `Ctrl/Cmd + Shift + C`：插入代码块
    *   `Tab` / `Shift+Tab`：列表缩进/反缩进

### 3.2 顶级渲染引擎 (核心卖点)
*   **基础语法**：完全支持 GitHub Flavored Markdown (GFM) 标准（表格、删除线、任务列表等）。
*   **代码高亮 (Shiki)**：
    *   采用 Shiki 引擎，提供与 VS Code 完全一致的准确语法高亮。
    *   **UI 增强**：代码块顶部带有 Mac 风格的红黄绿控制点（可选）、显示当前语言名称、一键复制按钮。
    *   **高级特性**：支持特定行高亮（如 `// [!code highlight]`）、行号显示、代码块圆角与柔和阴影。
*   **数学公式 (KaTeX)**：
    *   支持行内公式 `$E=mc^2$` 和块级公式 `$$...$$`。
    *   渲染速度极快，排版符合 LaTeX 印刷规范。
    *   错误容忍：公式语法错误时，在原位置显示优雅的红色错误提示框，不阻塞整体页面渲染。

### 3.3 现代扩展语法
*   **图表渲染 (Mermaid.js)**：支持在代码块中声明 `mermaid`，实时渲染流程图、时序图、甘特图、状态图等。
    *   **性能要求**：Mermaid.js 未压缩体积约 2.5MB+，**必须**通过动态 `import()` 按需懒加载，不得打包进主 bundle。
*   **提示块 (Admonitions/Callouts)**：支持类似 GitHub/Obsidian 的块引用扩展语法（如 `> [!info]`, `> [!warning]`, `> [!danger]`），渲染为带有图标和背景色的精美卡片。
*   **任务列表增强**：渲染为现代 UI 风格的 Checkbox。
    *   **Phase 2 可选**：支持点击预览区 Checkbox 反向修改源码（需将点击事件映射回 AST 节点的源码行号，实现难度较高，需单独评估）。

### 3.4 交互与导航
*   **大纲目录 (TOC)**：根据 H1-H6 标题自动生成悬浮目录树，支持点击平滑滚动跳转，当前阅读位置高亮。移动端或窄视口下收起为浮动按钮触发的抽屉。
*   **图片缩放 (Image Zoom)**：类似 Medium 的图片交互，点击图片可平滑放大查看细节，支持 ESC 退出。
*   **主题切换**：支持浅色 (Light) / 深色 (Dark) 模式无缝切换，跟随系统偏好 (`prefers-color-scheme`) 初始化，主题配色参考 Vercel / GitHub 的现代极简风格。

### 3.5 导出与分享
*   **导出为长图**：一键将预览区内容生成高清长图（PNG/JPEG），适合在微信公众号、微博等平台分享。
    *   **风险提示**：`html2canvas` 对 SVG（Mermaid 输出）、自定义字体、复杂 CSS 支持不完善，存在样式丢失风险。需在 Phase 3 前验证 Shiki 代码块、KaTeX 公式、Mermaid 图表在截图中的还原度，必要时通过 `foreignObject` 或服务端截图方案替代。
*   **导出为 PDF**：使用浏览器 `window.print()` + 精心调优的 `@media print` 样式实现（保留文本矢量特性、合理分页），不使用 `jspdf`（jspdf 对复杂富文本布局支持差）。
*   **导出为 HTML/MD**：支持下载包含内联样式的单文件 HTML 或原始 Markdown 文件。

## 4. 审美与排版规范 (UI/UX & Typography)

*   **字体系统 (Typography)**：
    *   **正文/UI**：优先使用系统级无衬线现代字体（如 `Inter`, `Roboto`, `San Francisco`, `PingFang SC`）。
    *   **代码/等宽**：使用支持连字 (Ligatures) 的现代等宽字体（如 `JetBrains Mono`, `Fira Code`）。
*   **排版间距 (Spacing)**：
    *   行高 (Line-height)：正文设为 `1.6` 到 `1.75`，提升阅读呼吸感。
    *   段落间距：段落之间保持 `1.5em` 的间距。
    *   标题层级：H1 到 H6 具有明显的字号阶梯与字重对比，H1/H2 底部带有浅色分割线。
*   **色彩系统 (Colors)**：
    *   背景色：浅色模式使用纯白或极浅的灰（如 `#FAFAFA`），深色模式使用深灰（如 `#121212` 或 `#0D1117`），避免纯黑刺眼。
    *   强调色：使用克制的主题色（如 Vercel Blue 或 GitHub 蓝），仅用于链接、按钮和激活状态。
*   **细节打磨**：
    *   表格：表头带有浅色背景，支持横向滚动条（防止撑破页面），单元格边框细腻。
    *   行内代码：带有浅色背景圆角和微小的字号缩放（如 `0.9em`），颜色与正文略有区分（如暗红色或主题色）。

## 5. 非功能性需求 (Non-Functional Requirements)

*   **性能基准**：
    *   首屏可交互时间 (TTI) < 2s（排除 Mermaid 等懒加载资源）。
    *   输入响应延迟（击键到预览更新）< 100ms（使用 debounce，建议 150ms 去抖）。
    *   主 bundle（不含懒加载）< 500KB gzip。
*   **浏览器兼容性**：支持 Chromium 90+、Firefox 90+、Safari 15+。不需要支持 IE。
*   **移动端**：
    *   平板（≥ 768px）：双栏布局保留，可通过标签页切换编辑/预览。
    *   手机（< 768px）：单栏布局，底部 Tab 切换编辑与预览。核心渲染功能需在移动端正常运行。
*   **可访问性 (Accessibility)**：
    *   预览区的语义化 HTML 结构需符合基本的 WCAG 2.1 AA 标准（标题层级、图片 alt、色彩对比度）。
    *   所有按钮和交互控件需有 `aria-label`。

## 6. 技术栈 (Technical Architecture)

> 以下为确定方案，不再保留多选项。

*   **前端框架**：**Vite + React 18**。纯客户端应用，无 SEO 需求，不引入 Next.js 以避免不必要的 SSR 复杂度。
*   **样式方案**：**Tailwind CSS**（配合 `@tailwindcss/typography` 插件快速实现基础排版，再进行深度定制）。
*   **Markdown 解析链**：**unified 生态 (remark + rehype)**
    *   `remark-parse`: 解析 MD 为 AST。
    *   `remark-gfm`: 支持表格、删除线等。
    *   `remark-math` + `rehype-katex`: 处理数学公式。
    *   `rehype-pretty-code` (基于 Shiki): 处理代码高亮。
    *   `rehype-react`: 将 AST 转换为 React 组件。
    *   自定义 rehype 插件：为块级节点注入 `data-source-line` 属性（用于同步滚动）。
*   **编辑器组件**：**CodeMirror 6**。Monaco Editor 体积约 5MB，不适合 Web 应用场景；CodeMirror 6 模块化、体积小、扩展性强。
*   **状态管理**：**Zustand**。轻量级，API 简洁，适合管理编辑器内容、主题、TOC 等全局状态。
*   **导出工具**：
    *   图片导出：`html2canvas`（需充分测试，见 3.5 风险说明）。
    *   PDF 导出：浏览器原生 `window.print()` + `@media print` CSS。
    *   HTML/MD 导出：原生 `Blob` + `URL.createObjectURL`。

## 7. 实施阶段规划 (Phases)

### Phase 1a — 基础可运行 (MVP Shell)
**目标**：双栏布局跑通，Markdown 能正确渲染为 HTML。

*   搭建 Vite + React + Tailwind 项目骨架
*   集成 CodeMirror 6 作为编辑区
*   接入 `remark-parse` + `remark-gfm` + `rehype-react`，渲染基础 GFM（段落、标题、表格、列表）
*   应用 `@tailwindcss/typography` 完成基础排版样式
*   接入暗黑模式切换（跟随系统 + 手动切换）

**完成标准**：可以编辑并实时预览基础 Markdown，暗黑模式可切换。

### Phase 1b — 核心渲染引擎
**目标**：接入 Shiki 与 KaTeX，完成"核心卖点"。

*   集成 `rehype-pretty-code`（Shiki），完成代码块 UI 增强（复制按钮、语言标签、行高亮）
*   集成 `remark-math` + `rehype-katex`，完成行内/块级公式渲染与错误容忍
*   实现 LocalStorage 自动保存
*   实现键盘快捷键（加粗、斜体、插入链接等）

**完成标准**：代码高亮视觉与 VS Code 一致，KaTeX 公式正确渲染，错误公式显示红色提示框。

### Phase 2 — 体验进阶
**目标**：完成核心交互体验，提升编辑效率。

*   **[需先做 Spike]** 同步滚动：验证 `data-source-line` 映射方案，确认可行后实现。
*   TOC 目录：提取标题树，实现悬浮目录与滚动高亮。
*   Mermaid 图表：按需懒加载，支持常用图表类型。
*   Admonitions 提示块：自定义 rehype 插件解析 `> [!type]` 语法。
*   图片缩放 (Image Zoom)。
*   专注模式 (Zen Mode)。

### Phase 3 — 完善与导出
**目标**：完成导出功能，打磨 UI 细节。

*   **[需先做 Spike]** 导出长图：验证 `html2canvas` 对 Shiki、KaTeX、Mermaid 的还原度，制定 fallback 方案。
*   导出 PDF（`window.print()` + `@media print` 样式调优）。
*   导出 HTML/MD（原始文件下载）。
*   File System Access API（打开/保存本地文件）。
*   UI 动画与细节打磨（过渡动画、加载态、空状态）。
*   Checkbox 双向同步（评估后决定是否排入此阶段）。

## 8. 成功指标 (Success Metrics)

*   **性能**：主 bundle gzip < 500KB，首屏 TTI < 2s，输入响应 < 100ms。
*   **渲染正确性**：针对 CommonMark 测试集的通过率 ≥ 95%。
*   **导出质量**：长图导出中 Shiki 代码块样式还原度 100%，KaTeX 公式还原度 100%（Mermaid SVG 可接受降级为位图）。
*   **可用性**：核心编辑-预览流程在 Chrome / Firefox / Safari 最新版本均无功能性 Bug。
