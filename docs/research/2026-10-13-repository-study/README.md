# NJU 博士论文仓库调研（2026-10-13）

本目录是一次只读调研的结果。调研基于 2026-10-13 的当前工作树；除本目录外，没有修改论文正文、模板、样式、文献库或编辑器配置。

## 一句话结论

本仓库不是一份普通的 `njuthesis` 文稿，而是三个系统叠在一起：

1. 保留下来的 NJUThesis 上游模板开发/发布工程；
2. 一篇仍在持续生长的理论光学博士论文；
3. 作者自行开发的“视觉语义 + 双向导航”阅读系统。

第三层不是装饰。颜色承担术语分类和变量类型信息；公式、图表、章节、正文节点、脚注、文献的反向链接把线性论文改造成可从不同入口进入的知识网络。未来工程化的首要约束是保留这些语义，再减少重复书写和隐式耦合。

## 报告导航

- [01-structure-and-intent.md](01-structure-and-intent.md)：仓库分层、论文内容链、作者在内容与形式上的意图。
- [02-latex-engineering.md](02-latex-engineering.md)：现行 LaTeX 架构、编译链、反链实现、依赖耦合、可移植性与性能风险。
- [03-fast-preview-and-alternatives.md](03-fast-preview-and-alternatives.md)：`latexmk -pvc`、TeXpresso、Tectonic、SwiftLaTeX、Typst、Pandoc/Quarto 的适配评估。
- [04-next-experiments.md](04-next-experiments.md)：在不触碰正文的前提下，下一阶段可验证的实验与未来命令抽象候选。
- [evidence-snapshot.md](evidence-snapshot.md)：本次调研范围、关键量化结果、已验证与未验证边界。

## 当前最值得记住的五件事

1. 作者已经在 `chapters/chapter0.tex` 中直接解释了写作哲学：第一性原理出发、尽量保留全部推导信息、用颜色消歧、用反向链接支持非线性阅读。
2. `docs/` 是实际论文；`source/`、`test/`、`scripts/`、`.github/` 主要仍服务上游模板开发。二者目前没有清晰的工程边界。
3. 当前从 `docs/` 编译时，`kpsewhich njuthesis.cls` 命中系统 TeX Live 中的 `njuthesis` 1.4.2；仓库 `source/njuthesis.dtx` 与论文入口标为 1.4.3。修改仓库模板源码不会自然改变论文行为。
4. 快速反馈的近期正确方向是保留 XeLaTeX/Biber，通过 `latexmk` 持续构建、合适的 PDF 查看器和代表性子文档降低等待；Typst 值得做独立样章实验，但不是无损替换。
5. 自定义反链包重写了 LaTeX、amsmath、hyperref、biblatex 的内部命令，并共享未声明状态；在抽象命令前应先建立最小验证样例和输出基线。

## 调研边界

- 已扫描仓库结构、全部章节标题、主文件、设置文件、自定义 `.sty`、构建/编辑器配置、已有 `.aux/.log/.fdb_latexmk/PDF` 元数据及 Git 历史。
- 已完整阅读前言，并抽样阅读各章开头、结尾和代表性推导。
- 已联网核对相关工具的官方文档或主仓库。
- 没有逐式审查物理正确性，没有编译当前工作树，没有逐页目视验收 PDF，也没有迁移或改写任何内容。
- 已有 PDF 是 2026-09-17 16:34 生成的 202 页文件；`chapter5.tex` 在同日 18:34 又被修改，且当前还有未提交修改，因此该 PDF 不能证明当前工作树已正确排版。
