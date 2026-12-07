# 北师大 Beamer 模板

改编自 Yiran Rex Ma（马义然）的北京大学风格 Beamer 模板 `minimalist-pku-beamer-2026`。适合中英文课程汇报和学术报告，默认使用 16:9 宽屏，包含师大蓝、章节导航、校徽组合和页码。 [上游模板固定版本](https://github.com/rexera/minimalist-pku-beamer-2026/tree/0d8daf5e9ff3022bb7933e4d07ce9205532749d7)

## 从哪里开始写

1. **打开 [main.tex](main.tex)。** 下载解压或克隆后，在编辑器中打开包含这个文件的整个项目文件夹。在 Overleaf 中，从左侧文件列表打开项目根目录的 `main.tex`。
2. **先改封面，再改正文。** 文件开头的 `\title`、`\subtitle`、`\author`、`\institute` 和 `\date` 分别填写标题、副标题、姓名、单位和日期。从 `\begin{document}` 往下编辑正文。普通的一页从 `\begin{frame}{页标题}` 开始，到 `\end{frame}` 结束。需要新的一页时，可以复制一整段，再替换页标题和内容。
3. **复制你需要的示例页。** 列表用 `\item` 添加条目，独立成行的公式写在 `\[` 和 `\]` 之间。
   - 插图示例使用现成的 `figures/bnu-emblem-and-names.pdf`。换图时，把自己的图片放在 `figures/`，替换 `\includegraphics` 里的文件路径，用 `width` 调整图的宽度，用 `\caption` 修改图注。
   - 改三线表时，用 `\caption` 修改表题，用 `&` 分开同一行的单元格，用 `\\` 结束一行。增减列时，也要调整 `tabular` 的列格式。

文献条目写在 [ref.bib](ref.bib)，在幻灯片里用 `\cite{文献键}` 引用。更多写法可以看 [examples/showcase.tex](examples/showcase.tex)，其中有定义、定理、证明、伪代码和三线表。从项目根目录运行 `latexmk examples/showcase.tex` 可生成 `build/showcase.pdf`。

## 下载和使用

### 在 Overleaf 编译

1. 在 GitHub 仓库页面点击 **Code → Download ZIP**。 [GitHub 仓库](https://github.com/StarChino/beamer-bnu)
2. 在 Overleaf 的项目列表点击 **New Project → Existing project (.zip)**（部分界面显示 **Upload Project**），上传下载的 ZIP。确认 `main.tex`、`ref.bib` 和 `figures/` 都位于项目根目录。 [Overleaf 上传说明](https://docs.overleaf.com/managing-projects-and-files/uploading-a-project)
3. 打开 **Settings** 中的 **Compiler**，把编译器设为 **XeLaTeX**，把 **Main document** 设为 `main.tex`。打开 `main.tex`，点击 **Recompile** 预览。正式使用时可直接在网页中编辑幻灯片和文献，然后重新编译。 [编译器设置](https://docs.overleaf.com/getting-started/recompiling-your-project/selecting-a-tex-live-version-and-latex-compiler) · [主文档设置](https://docs.overleaf.com/getting-started/recompiling-your-project/the-main-document)

### 在本地编译（下载 ZIP）

1. 在 GitHub 仓库页面点击 **Code → Download ZIP**，然后解压。 [GitHub 仓库](https://github.com/StarChino/beamer-bnu)
2. 用编辑器打开解压后包含 `main.tex` 的文件夹，开始编辑。
3. 安装 TeX Live 后，在终端进入同一个文件夹，运行 `latexmk main.tex`。打开 `build/main.pdf` 查看结果。

### 在本地编译（使用 Git）

安装 Git 和 TeX Live 后，在终端运行以下命令。

```sh
git clone https://github.com/StarChino/beamer-bnu.git
cd beamer-bnu
latexmk main.tex
```

用编辑器打开克隆得到的 `beamer-bnu` 文件夹。修改 `main.tex` 后重新运行 `latexmk main.tex`，在 `build/main.pdf` 中查看结果。

每次新建汇报时，可以重新克隆模板，为新目录另取名字，例如 `git clone https://github.com/StarChino/beamer-bnu.git my-talk`。已有本地模板仓库时，也可以把命令里的 URL 换成该仓库的本地路径。

本地使用 XeLaTeX，需要 Beamer、CTeX、Fandol、PGF/TikZ、algorithmicx 和 booktabs。示例优先使用可用的 XCharter 西文字体。通过 ZIP 或 Git 下载后，项目的 `.latexmkrc` 都会设置 XeLaTeX 和 `build/` 输出目录，`latexmk` 会按需运行 BibTeX 和重复编译。

### 交给 AI 协助制作

把仓库链接发给能联网的 AI，让它先克隆模板。AI 能访问你的电脑时，也可以直接给本地路径，或上传模板 ZIP。把下面的提示词和汇报材料一起发给它。

```text
请用北师大 Beamer 模板制作汇报。模板来源是【仓库链接、本地模板目录或随消息上传的 ZIP】。
汇报主题是【主题】，面向【听众】，时长【分钟】。请根据【讲义、论文、提纲或数据】组织内容。

请另建一份汇报目录，保留主题、校徽和页脚。修改 main.tex 中的标题、汇报人、单位、日期和幻灯片，需要的图放进 figures/。把已核对的文献 BibTeX 写入 ref.bib，在对应幻灯片里用 \cite{文献键} 引用。
在项目根目录运行 latexmk main.tex，检查 PDF 的中文、公式、图表、引用和页数，最后交付可继续编辑的项目和 PDF。若当前环境无法编译，请注明未验证的部分。
```

## 添加参考文献

### 获取 BibTeX

- 在**出版社或期刊网站**打开论文详情页，找 **Cite**、**Export citation** 或 **Download citation**，选择 **BibTeX**，下载 `.bib` 文件或复制网页上的条目。
- 在 **Google Scholar** 按标题搜索，点对应结果下面的 **引用（Cite）**，选择 **BibTeX**。 [Google Scholar 帮助](https://scholar.google.com/intl/en/scholar/help.html#export)

### 写进幻灯片

1. 打开下载的 `.bib` 文件，把从 `@article{...`、`@book{...` 或 `@misc{...` 开头到对应末尾 `}` 的整条记录复制到 [ref.bib](ref.bib)。对照论文页面核对作者、标题、出版年份、期刊、页码和 DOI 等信息。
2. 条目首行第一个逗号前的名字是**文献键**，例如模板自带的 `dlmf-quadrature`。每条文献用一个唯一的键，在介绍这篇文献的幻灯片里写 `\cite{dlmf-quadrature}`。修改键时，也把正文里的 `\cite` 改成同一个名字。
3. 模板尾页已有下方的参考文献代码。`unsrt` 会把正文引用过的文献按首次出现的顺序编号。把正文里的示例引用换成你的文献后，运行 `latexmk main.tex` 或在 Overleaf 点 **Recompile**。如果 PDF 里显示 `[?]`，先核对引用键和 `ref.bib` 条目是否一致，再查看编译日志。

```latex
\begin{frame}[allowframebreaks]{参考文献}
  \bibliographystyle{unsrt}
  \bibliography{ref}
\end{frame}
```

需要在参考文献页显示链接时，可以像模板自带的条目一样，在 `note` 字段中写 `\url{链接}`。`unsrt` 默认不会排印单独的 `doi` 和 `url` 字段。

## 主题和讲义环境

- `\usetheme{BNU}` 加载主题，`nosectionpage` 关闭每节开始时的目录页，`nologo` 隐藏封面和标题旁的校徽，两个选项可以合用。
- 若要在旧稿里只用主题，复制 `BNU.sty`、`beamerthemeBNU.sty` 和 `figures/bnu-emblem-and-names.pdf`，保留目录层级。旧稿可继续写 `\usepackage{BNU}`。
- 页脚可以通过 `\title[短标题]{完整标题}` 和 `\author[短名]{汇报人姓名}` 缩短文字。替换校徽时，在加载主题后写 `\renewcommand{\BNUWordmark}{figures/your-logo.pdf}`。
- 模板已用 `\usepackage[chinese]{bnu-lecture}` 开启中文讲义环境。`theorem`、`lemma`、`corollary`、`proposition`、`definition`、`example` 共享编号，添加 `envcountsect` 文档类选项可按节编号。`remark` 和 `proof` 分别排印无编号的注记和证明。省略宏包的 `chinese` 选项可使用英文标题。
- 用 `\begin{bnualgorithm}[算法名][alg:demo]` 排印带独立编号的算法。使用 `\Require`、`\Ensure`、`\State`、`\For` 等命令写伪代码，`\ref{alg:demo}` 引用算法。具体写法见 [完整示例](examples/showcase.tex)。

## 许可和校徽来源

模板源代码和文档沿用上游 MIT 许可证。 [LICENSE](LICENSE)

随附的校徽与中英文校名组合取自北京师范大学党委宣传部《视觉形象识别系统（2008 年版）》的“标准组合（左右）”。师大蓝采用《北京师范大学章程》（2024 年修订稿）第八十五条所列色值。 [视觉识别资料](https://xcb.bnu.edu.cn/fwzn/xzzx/) · [学校章程](https://zwb.bnu.edu.cn/gzzd/xxgz/1412cb80af0947f98f6595c3c28d0ab4.htm)

## 相比原模板的改动

- 把北大红和北大标识换成师大蓝和北师大矢量校标。沿用原模板的页眉导航和页脚，调整帧标题右侧校标的尺寸和留白。
- 中文默认使用 TeX Live 自带的 Fandol，西文优先使用 XCharter，便于在不同系统上编译。
- 增加标准的 `\usetheme{BNU}` 加载方式和控制分节目录、校徽显示的选项，已有稿件仍可使用 `\usepackage{BNU}`。
- 提供精简起步文件和完整示例。可选的中英文讲义宏包统一数学环境编号，并提供带行号的算法块。
- 文献沿用 BibTeX，把原来的 `natbib` 和 `apalike` 换成 `\cite` 和 `unsrt`，按引用顺序编号。新增 `.latexmkrc`，一条命令就能编译并把产物放到 `build/`。
