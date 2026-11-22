---
name: chinese-epub-duku-style
description: 按《读库2200》的视觉语言制作中文可重排 EPUB 3，复现其衬线正文、1.6 倍行距、无首行缩进、0.8em 段后距、克制的标题层级、灰色引用和简洁图片布局。适用于随笔、访谈、长文合集和杂志式读物；卡片、教程或明确要求苹方无衬线体时，应使用其他风格或只借用本 Skill 的间距规则。
---

# 中文 EPUB：读库风格

把中文长文、访谈、随笔或杂志式内容制作成具有《读库2200》阅读气质的可重排 EPUB 3。重点复现其版式关系，不照搬原文件中陈旧的 EPUB 2 结构、Calibre 自动类名或不利于深色模式的技术细节。

## 参考样式的事实基线

《读库2200》参考文件的实际 CSS 特征如下：

- 没有内嵌字体文件。
- `body` 使用通用 `serif`，因此中文通常由设备的宋体、明朝体或其他系统衬线字体显示。
- 正文为 `1em`，正常字重。
- 正文区域行距为 `1.6`。
- 正文段落不首行缩进，段落样式为 `margin: 0 0 0.8em`。
- 文章标题约 `1.83333em`，字重 `700`，行高 `1.2`。
- 二级标题约 `1.41667em`，字重 `700`，行高 `1.2`。
- 目录页标题为 `2em`、居中、字重 `700`。
- 标题上下间距为 `1.2em 0 0.8em`。
- 正文左右页边距约 `5pt`，页面上下边距约 `5pt`。
- 引用文字为灰色，左侧有浅灰竖线，左右留白明显。
- 图片保持原比例，最大宽度为页面宽度，并避免从中间分页。
- 链接使用克制的蓝色 `#4183c4`。
- 章节正文未使用首行缩进，也没有用空行堆叠段落。

不要把参考文件描述成使用了某个确定的商业字体；它只声明了通用衬线字体。

## 风格优先级

选择本 Skill 即表示本次成品默认采用“读库式衬线正文”。它是此前苹方无衬线风格的独立替代方案，不混合、不覆盖另一个 Skill。

如果用户明确要求“保留读库排版，但改成无衬线字体”，只替换字体栈，保留这里的字号、行距、段间距、标题比例和引用样式：

```css
font-family: "PingFang SC", "Noto Sans SC", "Source Han Sans SC", sans-serif;
```

若用户没有提出这项变体，不要擅自改成无衬线体。

## 出版格式

默认生成：

- EPUB 3。
- 可重排布局，不制作整页截图式正文。
- UTF-8。
- 简体中文使用 `lang="zh-CN"` 和 `xml:lang="zh-CN"`。
- 横排、从左到右。
- 每篇主要文章或章节独立为一个 XHTML 文件。
- 语义化 `nav.xhtml`，并可附带 `toc.ncx` 兼容旧阅读器。

参考书是 EPUB 2，但新成品必须采用合规的 EPUB 3 包结构；不要复制其旧版 OPF、隐藏标题或 Calibre 自动生成的 `calibre1`、`calibre2` 等类名。

## 字体

### 默认衬线字体

正文和标题统一继承中文衬线字体栈：

```css
html,
body {
  font-family:
    "Songti SC",
    "Noto Serif CJK SC",
    "Noto Serif SC",
    "Source Han Serif SC",
    serif;
  font-weight: 400;
}

h1, h2, h3, h4,
p, li, blockquote, table,
pre, code {
  font-family: inherit;
}
```

要求：

- 默认不嵌入中文字体，保持参考 EPUB 的轻量和阅读器可替换性。
- 不为英文、数字另设 Georgia、Times New Roman 等英文字体。
- 不宣称各设备显示效果完全相同；最终字体取决于设备和阅读器。
- 只有用户要求跨设备统一时，才考虑嵌入经过授权并子集化的中文字体。
- 嵌入字体前确认授权、文件体积和阅读器兼容性。

### 字重

- 正文：`400`。
- 文章主标题：`700`。
- 二级标题：`700`。
- 三级标题：可使用 `600`，避免所有层级都同样粗重。
- 正文中的强调优先使用语义化 `<strong>`，不要整段加粗。

## 字号、行距与间距

以正文 `1em` 为基准，使用相对字号，不锁死读者的字号设置。

| 元素 | 字号 | 行距 | 字重 | 外边距 |
|---|---:|---:|---:|---:|
| 正文 | `1em` | `1.6` | 400 | `0 0 0.8em` |
| 文章主标题 | `1.83333em` | `1.2` | 700 | `1.2em 0 0.8em` |
| 二级标题 | `1.41667em` | `1.2` | 700 | `1.2em 0 0.8em` |
| 三级标题 | `1.2em` | `1.3` | 600 | `1.1em 0 0.7em` |
| 目录页标题 | `2em` | `1.2` | 700 | `1.2em 0 0.8em` |
| 引用 | `1em` | 继承 `1.6` | 400 | `0 0 0.8em` |
| 图注、辅助信息 | `0.9em` | `1.5` | 400 | `0.4em 0 0.8em` |

不要使用 `!important` 阻止阅读器覆盖字体、字号、颜色或行距。

## 段落排版

正文采用不缩进、留段距的方式：

```css
p {
  margin: 0 0 0.8em;
  text-indent: 0;
  orphans: 3;
  widows: 3;
}
```

必须遵守：

- 不使用 `text-indent: 2em`。
- 不同时使用首行缩进和明显段后距。
- 不用连续 `<br>`、空段落或全角空格模拟段距。
- 署名、日期、对谈人名仍作为普通段落保留，除非原文有明确结构。
- 访谈、对话和长篇叙述都沿用同一正文节奏，避免频繁切换样式。

## 标题与分页

每个章节文件使用一个可见的 `h1`。参考 EPUB 使用“隐藏 `h1` + 可见 `h2`”的结构，不要复制这种做法。

```css
h1 {
  margin: 1.2em 0 0.8em;
  font-size: 1.83333em;
  font-weight: 700;
  line-height: 1.2;
  break-before: page;
  page-break-before: always;
  break-after: avoid;
  page-break-after: avoid;
}

h2 {
  margin: 1.2em 0 0.8em;
  font-size: 1.41667em;
  font-weight: 700;
  line-height: 1.2;
  break-after: avoid;
  page-break-after: avoid;
}
```

要求：

- 章节通过文件拆分或分页属性开始新页，不靠空行。
- 标题层级按语义使用 `h1`、`h2`、`h3`，不以字号冒充层级。
- 避免标题单独落在页底。
- 主标题默认左对齐；只有目录页标题居中。
- 不把每个很小的内部标题都加入总目录。

## 页面边距

参考 EPUB 使用约 `5pt` 的窄边距。基础实现可保留这一数值，让阅读器再叠加自身页边距：

```css
@page {
  margin-top: 5pt;
  margin-bottom: 5pt;
}

body {
  margin: 0 5pt;
  padding: 0;
}
```

不要设置固定页面宽度、固定正文高度或印刷页尺寸。

## 引用

引用框复现参考书的灰色文字、浅灰竖线与简洁留白：

```css
blockquote {
  margin: 0 0 0.8em;
  padding: 0 0.95em;
  color: #858585;
  border-left: 0.25em solid #e5e5e5;
  break-inside: avoid;
  page-break-inside: avoid;
}

blockquote p:last-child {
  margin-bottom: 0;
}
```

不要用背景大色块、阴影、圆角卡片或装饰图标替代这种克制样式。若深色模式下固定灰色对比不足，可改用 `color: inherit` 和半透明边框，但保持结构不变。

## 图片与图注

```css
img {
  display: block;
  width: auto;
  height: auto;
  max-width: 100%;
  margin: 0 auto;
  break-inside: avoid;
  page-break-inside: avoid;
}

figure {
  margin: 1em 0;
  break-inside: avoid;
  page-break-inside: avoid;
}

figcaption {
  margin: 0.4em 0 0.8em;
  font-size: 0.9em;
  line-height: 1.5;
  text-align: center;
}
```

要求：

- 图片全部本地化，不依赖远程网址。
- 保持原图比例，不设置固定高度。
- 有意义的图片提供准确 `alt`；装饰图使用空 `alt`。
- 图片与图注相邻，并尽量避免跨页分离。
- 未经用户允许，不重新设计或修改原作品图片和封面。

## 列表

列表保持正文大小和 `0.8em` 的段后节奏：

```css
ul,
ol {
  margin: 0 0 0.8em;
  padding-left: 1.6em;
}

li {
  margin: 0.2em 0;
}

ul ul {
  list-style-type: circle;
  margin-bottom: 0;
}
```

使用真实 `ul`、`ol`、`li`，不要用手打圆点或数字模拟列表。

## 目录

生成 EPUB 3 Navigation Document，并让每个条目链接到实际章节。

视觉目录可借用参考 EPUB 的简洁列表和浅灰点线分隔，但不要复制其“1.1、1.2”之类的虚构页码；可重排 EPUB 的页码会随设备和字号变化。

```css
nav h1 {
  font-size: 2em;
  text-align: center;
}

nav ol {
  list-style: none;
  padding-left: 0;
}

nav li {
  padding: 0.35em 0;
  border-bottom: 1px dotted #eeeeee;
}

a {
  color: #4183c4;
  text-decoration: none;
}
```

目录层级以篇章和主要内部小节为限，不把每一段小标题都塞入目录。

## 表格、脚注与代码

参考书没有形成独特的表格和代码样式。遇到这些内容时，以兼容性为优先：

- 表格保留为真实 HTML 表格，不转换为截图。
- 不设置固定像素列宽；允许单元格换行。
- 特别宽的表格改成纵向字段列表或拆表。
- 脚注使用语义化注释和返回链接，不使用 JavaScript 弹窗。
- 代码和提示词使用 `<pre><code>`，保留换行并允许长行折行。
- 代码块可以使用支持中文的等宽字体；若无严格对齐需求，也可继承正文衬线字体。

## 颜色与阅读器主题

参考 EPUB 把正文固定为黑色并对正文容器使用 `overflow: hidden`。新成品不要照搬这两点：

- 正文颜色默认使用阅读器主题，不强制 `#000`。
- 正文容器不要使用 `overflow: hidden`，以免裁切内容。
- 不锁定纯白背景。
- 链接蓝、引用灰在深色模式下若对比不足，应允许阅读器覆盖。
- 不仅依赖颜色传达含义。

## 内容清理与语义

从网页或其他文档转换时：

- 移除导航栏、广告、分享按钮、搜索框、字号控件和 JavaScript。
- 保留正文、署名、日期、图片、图注、引用、列表、脚注和必要链接。
- 不擅自改写作者用词、繁简、标点或标题。
- 书内链接改为 EPUB 内部相对链接。
- 外部链接可以保留，但不得作为正文资源的唯一载体。
- 为每篇文章设置一个语义清晰、可见的标题。
- 不复制参考书中的自动类名；使用 `chapter`、`article-title`、`section-title`、`quotation`、`figure` 等可维护类名。

## 推荐基础 CSS

生成时以此为起点，再按内容类型补充表格、脚注或代码样式：

```css
@page {
  margin-top: 5pt;
  margin-bottom: 5pt;
}

html {
  -webkit-text-size-adjust: 100%;
  text-size-adjust: 100%;
}

body {
  margin: 0 5pt;
  padding: 0;
  font-family: "Songti SC", "Noto Serif CJK SC", "Noto Serif SC",
    "Source Han Serif SC", serif;
  font-size: 1em;
  font-weight: 400;
  line-height: 1.6;
  overflow-wrap: break-word;
}

p {
  margin: 0 0 0.8em;
  text-indent: 0;
  orphans: 3;
  widows: 3;
}

h1,
h2,
h3 {
  font-family: inherit;
  break-after: avoid;
  page-break-after: avoid;
  orphans: 3;
  widows: 3;
}

h1 {
  margin: 1.2em 0 0.8em;
  font-size: 1.83333em;
  font-weight: 700;
  line-height: 1.2;
}

.chapter > h1:first-child {
  break-before: page;
  page-break-before: always;
}

h2 {
  margin: 1.2em 0 0.8em;
  font-size: 1.41667em;
  font-weight: 700;
  line-height: 1.2;
}

h3 {
  margin: 1.1em 0 0.7em;
  font-size: 1.2em;
  font-weight: 600;
  line-height: 1.3;
}

blockquote {
  margin: 0 0 0.8em;
  padding: 0 0.95em;
  color: #858585;
  border-left: 0.25em solid #e5e5e5;
  break-inside: avoid;
  page-break-inside: avoid;
}

img {
  display: block;
  width: auto;
  height: auto;
  max-width: 100%;
  margin: 0 auto;
  break-inside: avoid;
  page-break-inside: avoid;
}

ul,
ol {
  margin: 0 0 0.8em;
  padding-left: 1.6em;
}

li {
  margin: 0.2em 0;
}

a {
  color: #4183c4;
  text-decoration: none;
}
```

## 元数据与包结构

至少写入：书名、作者或编者、语言、唯一标识符、修改日期、内容来源和权利说明。不要凭空编造 ISBN、出版社或版权状态。

EPUB 包必须包含正确的 `mimetype`、`META-INF/container.xml`、Package Document、Navigation Document、spine、manifest、XHTML、CSS 和本地图片。`mimetype` 必须是 ZIP 中第一个文件且不压缩。

## 验证

交付前必须：

1. 使用 EPUBCheck 验证 EPUB 3，修复全部错误。
2. 检查 manifest、spine、目录、内部锚点和本地资源。
3. 至少用两个独立阅读器或解析器打开测试。
4. 检查正文确实为 `1em / 1.6`、无首行缩进、段后距 `0.8em`。
5. 检查文章标题约 `1.83333em`、二级标题约 `1.41667em`。
6. 检查引用、图片、列表、脚注和深色模式。
7. 确认未误用此前的苹方无衬线样式，除非用户明确要求变体。

交付时说明成品位置、是否嵌入字体、实际字体回退方案、测试工具和 EPUBCheck 结果。
