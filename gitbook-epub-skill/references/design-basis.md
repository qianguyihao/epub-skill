# 设计依据与 EPUB 适配

核对日期：2026-11-22。该主题是针对流式电子书重新编写的样式表，没有打包 GitBook 前端代码、商标或字体文件。

## 一手参考

- [GitBook 官方文档首页](https://gitbook.com/docs)：参考当前产品文档的视觉语言。
- [Quickstart](https://gitbook.com/docs/getting-started/quickstart)：本次直接读取页面 HTML 与页面引用 CSS 的主要取样页。
- [站点定制](https://gitbook.com/docs/manage-your-site/customization)：GitBook 站点可修改字体、颜色和主题；不存在覆盖所有 GitBook 站点的唯一固定样式。
- [Hints](https://gitbook.com/docs/create-content/blocks/hint)：info、success、warning、danger 四种提示框的语义。
- [Code blocks](https://gitbook.com/docs/create-content/blocks/code-block)：代码语言、文件标题、换行与多标签代码等内容结构。
- [EPUB 3.3](https://www.w3.org/TR/epub-33/)：出版物、资源、导航和容器结构的标准依据。
- [EPUBCheck](https://www.w3.org/publishing/epubcheck/)：标准合规检查工具。工具可用性与当前版本应在执行时核实。

## 本次实际观察

直接检查的 HTML 主题类包括 `theme-clean`、`circular-corners`、`links-accent`、`depth-flat`。这是取样页面当时的配置，不是产品对全部站点的保证。

| 观察项 | 官方网页取样 | 本 EPUB 主题的处理 |
| --- | --- | --- |
| 字体 | `CustomFont_content` 常规字重指向 Inter，600/700 字重指向 General Sans Medium；代码变量指向 IBM Plex Mono | 按用户偏好，中文优先苹方（PingFang SC/TC）、西文优先 Inter、代码优先 Consolas，代码中的中文回退到苹方；不分发字体文件；标题继承正文的字体栈 |
| 正文与背景 | `--tint-12: 29 29 29`；`--tint-1: 255 255 255` | 保留 `#1d1d1d` 和 `#ffffff` |
| 次要文字 | `--tint-11: 110 110 110` | 保留 `#6e6e6e`，不将正文整体变浅 |
| 橙色品牌强调 | `--primary-9: 254 85 27` | `#fe551b` 作为强调；正文链接加深为 `#9b3517` 并保留下划线以改善可读性 |
| 章标题 | h1 使用响应式 `text-2xl / text-3xl / text-4xl`，最大 `2.25rem`、bold、tight | 使用 `2.25em` 与 `1.22` 行高，随读者字号缩放 |
| 网页内容列 | `max-w-3xl` 对应 `48rem` | EPUB 不固定网页栏宽，使用阅读器可用宽度和相对页边距 |
| 段落留白 | 取样正文兄弟块 `mt-5`，基础 spacing 为 `0.25rem`，即约 `1.25rem` 块间距 | 段后 `0.9em`，中文行高 `1.75`，控制窄屏上的信息密度 |
| 圆角与边框 | 代码块有浅色背景、细边框和圆角，当前页面采用 circular corners | 以较小 `em` 圆角适配书页，去除复制按钮等 UI |

上表区分了观察值与适配值；不得把中文行高、链接深色、提示框具体配色或字号表描述为 GitBook 官方设计 token。

字体偏好于 2026-12-10 按用户要求确定；取样网页的核对日期仍为 2026-11-22。网页样式会变；后续成书继续使用这份已确定的 CSS。只有用户要求重新对齐新版本时才调整，调整后保留明确的取样日期。

## 阅读器与内容边界

- EPUB 阅读器可能覆盖字体、字号、背景、行距与页边距；字体不嵌入时，实际字形受设备字体影响。视觉重点是层级、疏密、灰度与内容块形态。
- 先保证语义和流式阅读，再追求装饰。颜色和圆角不支持时，标题、边框、标签和阅读顺序仍须成立。
- 浏览器截图只能证明 XHTML 在该浏览器/视口下的显示；不能据此声称 Apple Books、微信读书或 Kindle 的导入、分页均已测试。
- 网站是否能完整抓取依赖其可访问性与内容结构。此 skill 固定转换与排版流程，无法替代源站访问权限，也不应掩盖抓取失败。
- 本 skill 的样书使用原创中文示例，仅演示排版；不能把它当作已经完成某个外部网站抓取的证据。
