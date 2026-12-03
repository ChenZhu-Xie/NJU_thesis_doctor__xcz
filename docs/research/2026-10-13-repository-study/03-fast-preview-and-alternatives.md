# 快速预览与替代技术

## 结论先行

近期最可靠的路线是保留 XeLaTeX/Biber 和现有 `.sty`，把保存、依赖判断、必要重跑和 PDF 刷新自动化。真正的即时 LaTeX 可用 TeXpresso 做独立样章实验。Typst 值得作为中期研究原型，但当前不能无损接管本论文的南京大学博士版式和自定义双向链接。

## 1. 路线对比

| 路线 | 能带来的收益 | 本仓库的主要障碍 | 建议级别 |
|---|---|---|---|
| XeLaTeX/Biber + `latexmk -pvc` | 零语言迁移；自动依赖和必要轮次；保存后更新 | TeX 本轮仍是全文排版，不是段落级增量 | 立即采用前先做隔离验证 |
| 章节/代表性子文档 | 日常写作只加载必要内容 | 全局反链、页码、目录和文献网络可能不完整 | 适合“快速预览模式”，不能替代最终构建 |
| TeXpresso | 修改版 XeTeX 的局部增量、回滚、快速错误反馈 | 早期开发；官方只称 Linux/macOS 已测试；Windows/TeXstudio 集成与 Biber/aux 语义需实测 | 中期样章实验 |
| Tectonic | 自包含 XeTeX、自动轮次、按需包、可复现 bundle、watch | 不等于段落级增量；biblatex/Biber bundle 版本与本项目私有宏风险 | 可复现构建实验，不作主线替换承诺 |
| SwiftLaTeX/WASM | 浏览器本地 XeTeX；便于嵌入 Web | ICU 数据不完整；字体、宏包、Biber、外部资源和多轮反链均要搬入浏览器环境 | 研究性，不适合作为近期写作链 |
| Typst + modern-nju-thesis | 真增量、实时预览、现代函数/包系统、中文支持 | 语言迁移；不能执行 `.sty`；博士版式和所有反链需重建；模板尚有路线图缺口 | 代表性样章原型 |
| Pandoc/Quarto → LaTeX | 可用 Markdown/计算文档生成普通章节 | 最终仍走 LaTeX；复杂原始命令会侵蚀 Markdown 收益 | 只适合未来的新、低定制内容 |
| Pandoc/Quarto → Typst | 多格式出版和快速 Typst 输出 | 无法自动翻译 TikZ、自定义数学宏、精确反链和版式 | 不宜直接转换现有全文 |

## 2. `latexmk -pvc`：最低风险的即时反馈改善

latexmk 官方手册把 `-pvc` 定义为持续预览：监视主源、被包含文件和相关依赖，在变化后运行生成新输出所需的程序；`-view=none` 可只持续编译，由编辑器/查看器负责展示。

需要准确理解“增量”：

- 它会跳过未变化时的无效构建，并只在需要时调用 Biber/重跑 TeX；
- 但正文变化触发 XeLaTeX 时，XeTeX 通常仍重新处理整份文档；
- 它不是 Typst 或 TeXpresso 那种排版状态/页面级增量引擎。

官方来源：

- [latexmk 官方 PDF 手册](https://mirrors.ibiblio.org/CTAN/support/latexmk/latexmk.pdf)
- [CTAN: latexmk](https://ctan.org/pkg/latexmk)

供后续实验的命令草案（本次没有运行）：

```powershell
latexmk -xelatex -pvc -view=none -synctex=1 `
  -interaction=nonstopmode -file-line-error `
  -outdir='tmp' 'njuthesis-sample.tex'
```

在采用前，要先统一类文件版本、确认 `tmp/chapters` 辅助目录、选择能自动刷新的 PDF 查看器，并避免 TeXstudio quick 链重复调用 Biber。

## 3. TeXpresso：最接近“保留 LaTeX 的真正即时预览”

TeXpresso 使用修改版 XeTeX、增量驱动、MuPDF 和查看器。驱动维护文档状态，支持局部重新渲染、回滚和错误恢复，而不仅仅是文件变化后重跑命令。

但主仓库明确称仍处于 early development，安装说明只声明 Linux/macOS 已测试；编辑器侧有 Emacs、Neovim 和开发中的 VS Code 集成，没有现成 TeXstudio/Windows 保证。

- [TeXpresso 主仓库](https://github.com/let-def/texpresso)
- [TeXpresso 安装说明](https://github.com/let-def/texpresso/blob/main/INSTALL.md)

对本论文必须实测：CTeX、系统中文字体、TikZ、Biber、跨轮 aux、自定义公式 tag、精确引用实例和最终 PDF 的一致性。即时页面正确不等于全局反链已经收敛。

## 4. Tectonic：现代构建器，不应误称为必然更快

Tectonic 是基于 XeTeX/TeX Live 的自包含系统，自动下载支持文件、决定必要轮次并默认减少中间文件；V2 CLI 有 watch。其主要价值是环境与依赖管理、可复现 bundle 和非交互构建。

- [Tectonic 官方介绍](https://tectonic-typesetting.github.io/en-US/)
- [Tectonic 文档](https://tectonic-typesetting.github.io/book/latest/index.html)
- [Tectonic watch](https://tectonic-typesetting.github.io/book/latest/v2cli/watch.html)

对本工程不能从“基于 XeTeX”直接推出兼容：本项目使用 biblatex 私有命令、系统字体、本地样式和复杂辅助文件。Tectonic 的包 bundle 与外部 Biber 版本也需配对。它适合做可复现构建对照，而不是在无基准数据时替换主链。

## 5. SwiftLaTeX / WASM：运行位置改变，兼容负担没有消失

SwiftLaTeX 把 XeTeX/pdfTeX 编译为 WebAssembly，提供浏览器内存文件系统、字体与按需 TeX Live 资源接口。官方同时说明其 XeTeX 不包含完整 ICU 数据；这对中文等 locale 断行是实际风险。

- [SwiftLaTeX 主仓库](https://github.com/SwiftLaTeX/SwiftLaTeX)

要运行本论文，仍需搬运字体、两份大 bib、Biber 流程、图片、本地 `.sty`、多轮辅助文件以及仓库外资源。WASM 是部署方式，不自动带来本文所需的增量排版与功能兼容。

## 6. Typst：非常快，但迁移对象不是“文本”，而是“语言 + 模板 + 阅读系统”

Typst 原生支持增量编译和 watch，Tinymist/官方 Web App 能实时预览。其语法、函数、包系统和中文支持确实更适合现代工程化。

- [Typst 主仓库](https://github.com/typst/typst)
- [Typst：给 LaTeX 用户的指南](https://typst.app/docs/guides/for-latex-users/)
- [Typst bibliography](https://typst.app/docs/reference/model/bibliography/)

南京大学已经有 NJU-LUG 名下的社区模板 `modern-nju-thesis`。截至本次核对，README 使用 `0.4.1`，并明确：

- 这是民间模板，存在不被认可风险；
- 支持实时预览和增量编译；
- 路线图仍列有研究生国家图书馆封面、出版授权书、定理环境等未完成项；
- 2025-02 已迁移到 Typst 0.13；模板继续活跃开发。

来源：

- [modern-nju-thesis 主仓库及路线图](https://github.com/nju-lug/modern-nju-thesis)
- [Typst Universe: modern-nju-thesis](https://typst.app/universe/package/modern-nju-thesis/)

Typst 可以读 BibLaTeX `.bib`，但不会执行 biblatex/Biber 宏或当前文献反链代码。普通图片可以复用；以下必须重建：

- 数学领域命令和视觉类型系统；
- 标题/目录、公式、图表、文本、脚注、参考文献的双向链接；
- 左右边注及碰撞/分页行为；
- TikZ 或对应 Typst 绘图实现；
- NJU 博士版式、附录编号、双语 caption、封面与授权页；
- 现有链接网络的迁移验证。

所以 Typst 样章应被视为新实现的原型，不是格式转换测试。

## 7. Pandoc / Quarto：适合多格式源，不适合自动吃下当前 TeX

Quarto 可以输出 XeLaTeX 或 Typst，允许自定义模板、raw LaTeX、Lua filter 和章节型项目；这适合未来计算性内容、说明文档或低定制章节。

- [Quarto PDF](https://quarto.org/docs/output-formats/pdf-basics)
- [Quarto Typst](https://quarto.org/docs/output-formats/typst.html)
- [Quarto 自定义 Typst 格式](https://quarto.org/docs/output-formats/typst-custom.html)
- [Pandoc 官方手册](https://pandoc.org/MANUAL.html)

现有正文大量依赖 raw TeX 和本地命令。raw LaTeX 可以传给 LaTeX 输出，却不能在 Typst 输出中自动执行。若为了保真而在 Markdown 中保留成片 raw TeX，写作体验和多格式收益会迅速消失。

## 8. 推荐路线图

### 近期：不迁移语言

1. 固定 njuthesis 类版本和资源解析。
2. 统一一个 latexmk 入口。
3. 让编辑器保存后触发依赖感知构建、查看器自动刷新。
4. 创建“快速预览”和“最终全文”两个显式模式。
5. 先测量 XeLaTeX、Biber、PDF 转换、查看器刷新各自耗时。

### 中期：两个互补实验

- TeXpresso：验证保留现有 LaTeX 语言时能否局部即时更新。
- Typst：重做一个代表性样章，测量重建视觉语义和反链的真实成本。

### 决策门槛

只有样章同时覆盖中文、复杂多行公式、颜色语义、文献、双语 caption、图表、各类反链、附录和 NJU 版式，并与最终 XeLaTeX 输出做功能比对，才有资格讨论全文迁移。
