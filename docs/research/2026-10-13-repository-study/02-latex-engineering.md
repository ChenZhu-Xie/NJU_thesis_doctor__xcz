# LaTeX 工程与编译链

## 1. 现行入口与依赖

实际论文入口是 `docs/njuthesis-sample.tex`：

- `:47-74`：博士类型、`fontset=none`；未关闭默认 `biblatex` 和 `unicode-math`。
- `:93`：载入被 Git 跟踪的 `docs/njuthesis-setup.def`。
- `:113-197`：大量通用宏包、八个当前启用的本地样式包，以及一个已注释的 `tocformat`；入口 `:189` 已明确说明这些包共享命令、存在加载顺序耦合。
- `:213-218`：正文中西文使用 LXGW WenKai GB。
- `:248-259`：XeCJK 字符类与 Source Han Serif SC 带圈数字字体。
- `:332-342`：装配六章。
- `:349`：打印参考文献。

`njuthesis-setup.def:132` 加载真实文献库 `referfence/default.bib` 与 `referfence/science.bib`；`njuthesis-sample.bib` 只是上游示例残留。

## 2. 一个会造成误判的版本漂移

在 `docs/` 中运行：

```powershell
kpsewhich njuthesis.cls
```

命中：

```text
e:/Runtime/texlive/2024/texmf-dist/tex/latex/njuthesis/njuthesis.cls
```

已核对版本：

| 位置 | 版本 |
|---|---|
| 系统实际命中的 `njuthesis.cls:27` | 1.4.2，2024-11-08 |
| `source/njuthesis.dtx:115` | 1.4.3，2025-05-21 |
| `docs/njuthesis-sample.tex:3` | 示例模板 1.4.3 |

结论：当前“论文源”和“实际类文件”不一致。除非显式生成、安装或指定搜索路径，否则修改 `source/njuthesis.dtx` 不会影响论文。这应是后续工程化的 P0 问题。

## 3. 当前有三套编译配置

### TeXstudio（实际论文倾向）

`docs/TeXstudio_Compile_Settings.txsprofile`：

- `:34`：`latexmk.exe -xelatex -silent -synctex=1 --output-directory=tmp %`。
- `:37`：compile 指向 latexmk。
- `:40`：bibliography 指向 biber。
- `:36`：quick 又执行 `compile → bibliography → compile → compile → view`。

问题：latexmk 本已根据 `.bcf/.bbl/.aux` 调度 biber 和重跑；quick 再固定调用 biber 和两轮 latexmk 可能重复工作，也把“收敛到稳定”误写成“固定两轮”。

### VS Code / LaTeX Workshop

`docs/.vscode/settings.json`：

- `:10`：输出到 `./tmp`。
- `:13`：默认使用上次配方。
- `:46-172`：同时保留 XeLaTeXmk、PDFLaTeXmk、单轮引擎和手动 BibTeX 链。
- `:199-214`：外部 PDF 查看器及 SyncTeX 路径硬编码到特定磁盘。

对当前 XeCJK + biblatex/Biber 论文而言，选择 PDFLaTeX 或 BibTeX 配方会走错路线。“lastUsed”增加了这种隐性风险。

### 上游模板手册

`source/latexmkrc` 是模板文档配置，不是论文配置：它启用 `-shell-escape`、XeLaTeX→XDV→xdvipdfmx、索引和术语表处理。当前从 `docs/` 启动的命令没有显式 `-r source/latexmkrc`，不应把它当作现行论文构建契约。

## 4. 实际完整链路

当前论文应按 XeLaTeX 工程看待：

```text
XeLaTeX
  → 生成 aux/toc/bcf 与自定义反链记录
Biber
  → 读取两份大文献库并生成 bbl
XeLaTeX 若干轮
  → 目录、页码、公式/图表/文本/文献反链收敛
xdvipdfmx / XeLaTeX PDF 阶段
  → 最终 PDF + SyncTeX
```

入口注释虽然允许 LuaLaTeX，但正文显式使用 `xeCJKfntef` 和 `\xeCJKDeclareCharClass`；LuaLaTeX 不是当前已验证目标。具体重跑次数应由依赖是否改变决定。

本机只读探测：

```text
TeX Live 2024
XeTeX 0.999996
latexmk 4.85
biber 2.20
```

latexmk/biber 有 locale 回退警告；这在中文路径环境下值得记录，但没有证据表明它已导致构建失败。

## 5. 反向链接系统的实现关系

| 包 | 主要行为 | 脆弱点 |
|---|---|---|
| `secbacklinktoc.sty` | 重定义章/节命令，让标题返回目录；重写 `\contentsline` 和私有 `\@sect` | 与 ctex、hyperref、编号和附录初始化顺序耦合 |
| `amseqfloatbackref.sty` | `\bref` 登记每次引用；公式/图表/章节边注；重写 amsmath tag | 直接使用 `\df@label`、hypcap/hyperref 内部状态；共享大量全局计数器和颜色 |
| `bibbackref.sty` | 重写 biblatex 的精确反向引用登记和书目条目布局 | 使用私有 `\blx@addbackref@i`；依赖前包提供的命令和长度却未声明 |
| `textbackref.sty` | 文本节点 `\blabel`、`\bypertarget`、`\byperref` | 复用前包的引用登记与全局列表 |
| `footnotebacklink.sty` | 自定义 `\Footnote` 返回正文 | 可选参数分支宏未在该文件定义；全局改写 `\@makefntext`，普通脚注混用需测试 |
| `optsection.sty` | 临时改写章节编号，加可选星号 | 依赖已被重定义的章节命令及 begin-document 捕获顺序 |
| `apptoc.sty` | 把附录条目写入独立 `.app` 并复用目录生成 | 直接操作内部文件句柄 `\tf@toc` 与 `\@starttoc` |

反链记录的大致过程：

```text
\bref{target}
  ├─ 正向显示 cleveref 链接
  ├─ 为本次引用创建 target-BR.N 标签
  └─ 写入主 aux 的 target → [引用实例] 列表

目标对象排版
  ├─ 读取 target 的引用实例列表
  ├─ 计算引用页和显示颜色
  └─ 在左右边缘绘制返回链接
```

这意味着反链天然需要多轮编译。`\includeonly`、清理 aux、改变输出目录或只编译一个片段，都会影响全局网络的完整性。

## 6. 当前规模与性能含义

静态字面统计（包含注释，不能等同于可见对象数）：

```text
886   \label
1456  \bref
79    \marginLeft
306   cite 类命令
12918 \textcolor
13881 \mathcolor
2549  \xint
265   equation/align/gather/multline 类环境起点
```

文献库以 `^@` 粗略计数约为 5445 + 734 条；反链为每次引用再创建目标。已有构建数据库显示主 XDV 约 7 MB、PDF 约 29 MB、SyncTeX 约 2.4 MB。性能负担不是单一宏包造成，而是：大文献库、长公式、成千上万颜色命令、精确引用实例、跨轮 aux 收敛与外部大图共同作用。

没有看到 TikZ externalization；但正文大部分主要插图是外部 PDF/PNG，实际热点仍需计时而不能凭宏包名判断。

## 7. 可移植性风险

- `njuthesis-sample.tex:166-177` 通过 `kpsewhich --var-value Desktop` 得到桌面路径。
- 主要插图位于仓库外 `Desktop/article_fig/phd_thesis_fig/...`，例如 `chapter2.tex:86`、`chapter3.tex:202`、`chapter5.tex:70`。
- 路径包含中文、空格和全角标点；当前机器可解析不代表其他机器或 CI 可复现。
- 字体依赖 LXGW WenKai GB、Source Han Serif SC、Arial Italic、Lato-Italic 等；模板设置 `fontset=none`，因此不会为这些字体提供可移植兜底。
- TeXstudio/VS Code 查看器和旧 TeX Live 路径含本机绝对地址。
- 安装/发布脚本只处理上游 sample、`.cls/.def`、示例 bib 和校徽，漏掉自定义 `.sty`、chapters 与真实文献库；它们不能作为论文打包流程使用。
- CI 只编译上游测试，不编译实际论文，也不能证明自定义反链收敛。

## 8. 已有输出说明

`docs/tmp/njuthesis-sample.pdf` 的元数据：202 页、A4、约 28.7 MB，生成时间 2026-09-17 16:34。当前 `chapter5.tex` 的时间为同日 18:34，工作树另有未提交修改。因此：

- 该 PDF 可证明仓库曾生成过长篇输出；
- 它不能证明当前工作树成功构建；
- 旧 log 中有大量 hyperref/font/overfull 警告和若干未定义引用，不能直接当成当前错误清单；
- 未来需要一次隔离、可复现的当前构建作为基线。

## 9. 工程化优先级

| 优先级 | 工作 | 完成标准 |
|---|---|---|
| P0 | 区分论文构建与模板开发，固定实际类文件来源 | 构建日志能明确报告类版本和搜索路径 |
| P0 | 统一 XeLaTeX + latexmk + biber 的入口 | 终端、TeXstudio、VS Code 调同一契约，输出统一到隔离目录 |
| P0 | 建立资源清单 | 字体、外部图、两份 bib、样式包的存在性可检查 |
| P1 | 为反链系统建立最小验证文档 | 覆盖公式、图表、双语 caption、文本、脚注、文献、附录、同页重复引用 |
| P1 | 将共享状态变成明确的公共接口 | 每个包声明依赖；包顺序错误能明确失败或不再重要 |
| P2 | 计时并优化写作预览 | 分离 XeLaTeX、Biber、PDF 转换、查看器刷新时间后再优化 |
| P2 | 设计领域语义命令 | 用输出回归证明抽象不改变视觉与链接行为 |
