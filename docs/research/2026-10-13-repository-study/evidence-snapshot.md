# 证据快照

## 工作树边界

调研开始前已有以下用户状态，本次未触碰：

```text
M  docs/chapters/chapter2.tex
M  docs/chapters/chapter4.tex
M  docs/chapters/chapter5.tex
M  docs/referfence/default.bib
M  docs/referfence/science.bib
?? docs/TeXstudio_Compile_Settings-backup.txsprofile
```

本调研新增内容仅位于 `docs/research/2026-10-13-repository-study/`。

## 仓库规模快照

- Git 历史：818 个提交（调研时 HEAD `f6f698e`）。
- 仓库约 136 MB；`docs/` 约 93 MB，主要包含已有 29 MB PDF、XDV、SyncTeX、aux、bib 和正文。
- 论文正文文件大小约：chapter2 595 KB、chapter4 286 KB、chapter5 225 KB、chapter3 206 KB。
- 行数并不代表内容量，因为许多公式与段落在单个超长行内。

## 每章字面计数

计数包含注释，只用于比较密度：

| 文件 | 字节 | `\bref` | `\marginLeft` | cite 类 | `\textcolor` | 公式环境起点 |
|---|---:|---:|---:|---:|---:|---:|
| chapter0 | 15,868 | 0 | 5 | 0 | 0 | 0 |
| chapter1 | 30,807 | 10 | 4 | 41 | 223 | 3 |
| chapter2 | 595,049 | 656 | 17 | 144 | 3,881 | 144 |
| chapter3 | 205,651 | 227 | 10 | 97 | 2,437 | 24 |
| chapter4 | 286,009 | 371 | 17 | 16 | 3,253 | 59 |
| chapter5 | 225,493 | 192 | 24 | 8 | 3,085 | 35 |

另有全局 `\mathcolor` 约 13,881 次、`\xint` 约 2,549 次。

## 已有构建产物

`docs/tmp/njuthesis-sample.pdf`：

```text
Pages:      202
Page size:  A4
File size:  28,717,677 bytes
Producer:   xdvipdfmx (20240407)
Created:    2026-09-17 16:34
```

`chapter5.tex` 修改时间为同日 18:34，晚于 PDF。旧构建数据库显示使用 XeLaTeX、Biber 和 xdvipdfmx，并读取仓库外图像。

旧 log 的粗略字面计数：

```text
LaTeX Warning       11
Package Warning    558
Overfull hbox      225
Underfull hbox       3
包含 undefined      10
Fatal error          0
```

这些是旧输出的诊断，不等于当前工作树结果；很多 package warning 是重复的 PDF string/font 信息。

## 本次使用的主要只读方法

- `fd`：文件与目录发现；
- `rg`：标题、命令、label、引用、路径、配置及 log 检索；
- `bat`：主文件、章节、样式和配置阅读；
- `eza`、`dust`：结构与规模；
- `git status/log/ls-files`：用户改动、历史与跟踪边界；
- `kpsewhich`、`Get-Command`、工具 `--version`：真实解析路径和本机工具链；
- `pdfinfo`：已有 PDF 元数据；
- 官方文档/主仓库联网核对：latexmk、TeXpresso、Tectonic、SwiftLaTeX、Typst、modern-nju-thesis、Pandoc、Quarto。

## 事实、推断和未知

### 已验证事实

- `docs/` 是实际论文入口，且包含自定义反链系统。
- 系统实际命中 njuthesis 1.4.2，仓库源码/入口标 1.4.3。
- 真实 bib 为两份大库；图像大量位于仓库之外。
- 现有 TeXstudio quick 链在 latexmk 外又显式调用 biber 和多次 compile。
- Typst 南京模板存在，但 README 自述为民间模板，且路线图仍有研究生页面/环境缺口。
- TeXpresso 是修改 XeTeX 的增量渲染系统，并仍标 early development。

### 有证据支持的推断

- 最低风险提速来自构建自动化、查看器刷新和快速/最终两种模式，而非立即换语言。
- 自定义包的私有宏重写与加载顺序是升级和替代引擎的主要兼容风险。
- Typst 全文迁移的主要成本不是普通正文，而是视觉类型、数学宏、NJU 版式和双向链接系统的重建。

### 尚未知

- 当前工作树能否从干净辅助目录完整编译并收敛；
- 每个编译阶段的真实耗时；
- 旧 PDF 中每类反链的点击正确率和边注碰撞情况；
- LuaLaTeX、Tectonic、TeXpresso 对代表性样章的实际兼容度；
- 作者希望哪些仓库外图/字体进入可复现包，哪些应继续外置；
- 视觉语义中尚未写入附录规范的例外和演化规则。
