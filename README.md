# 北师大 Beamer 模板

适用于中文和中英混排的课程汇报、学术报告。主题沿用师大蓝、章节导航、标题右侧校徽组合和带页码的页脚。起步文件采用 16:9 宽屏。

## 开始使用

把 `main.tex`、`BNU.sty`、`beamerthemeBNU.sty`、`bnu-lecture.sty`、`figures/`、`LICENSE`、`README.md`、`.latexmkrc` 和 `.gitignore` 复制到新的汇报目录。编辑 [main.tex](main.tex) 中的标题、汇报人、单位、日期和正文。在该目录编译，生成 `build/main.pdf`。

```sh
latexmk main.tex
```

[examples/showcase.tex](examples/showcase.tex) 演示公式、定义、定理、证明、伪代码和三线表。从项目根目录编译，生成 `build/showcase.pdf`。

```sh
latexmk examples/showcase.tex
```

本地编译需安装带 XeLaTeX、Beamer、CTeX、Fandol、PGF/TikZ 和 algorithmicx 的 TeX Live，完整示例还用到 booktabs。示例在可用时采用 XCharter 排印西文，否则沿用默认西文字体。项目的 `.latexmkrc` 配置了 XeLaTeX 和 `build/` 输出目录。没有 `latexmk` 时，可在项目根目录连续运行两遍 XeLaTeX，更新章节导航和总页数。PDF 生成在当前目录。

```sh
xelatex main.tex
xelatex main.tex
```

在 Overleaf 中上传项目文件并保留目录层级，将编译器设为 XeLaTeX，主文档设为 `main.tex`。

## 调整主题

已有 Beamer 源文件时，把 `BNU.sty`、`beamerthemeBNU.sty` 和 `figures/bnu-emblem-and-names.pdf` 复制到主文件所在目录，保留 `figures/` 层级。在导言区加载主题。旧稿中的 `\usepackage{BNU}` 也可以直接使用。

```latex
\usetheme{BNU}
```

- 用 `\usetheme[nosectionpage]{BNU}` 关闭每节开头自动插入的目录页。
- 用 `\usetheme[nologo]{BNU}` 隐藏封面和帧标题旁的校徽组合。两个选项可以合用。
- 如需替换校徽组合，在加载主题后、`\begin{document}` 前加入 `\renewcommand{\BNUWordmark}{figures/your-logo.pdf}`。
- 标题或姓名较长时，用 `\title[页脚短标题]{汇报完整标题}` 和 `\author[页脚短名]{汇报人姓名}` 为页脚留出空间。

## 讲义环境

`main.tex` 和完整示例都已加载 `\usepackage[chinese]{bnu-lecture}`。在其他 Beamer 文档中，可复制 `bnu-lecture.sty` 后按需加载。带 `chinese` 选项时使用中文标题，直接用 `\usepackage{bnu-lecture}` 时使用英文标题。

- `theorem`、`lemma`、`corollary`、`proposition`、`definition`、`example` 共享计数器，均可用 `\begin{环境名}[名称]` 加小标题，用 `\label` 和 `\ref` 交叉引用。需要按节编号时，为 `beamer` 文档类加上 `envcountsect`。
- `remark` 和 `proof` 分别排印无编号的注记与证明。
- `bnualgorithm` 排印单独编号的算法块和伪代码行号，可直接写在 `frame` 中。块内使用 algorithmicx 的 algpseudocode 命令，包括 `\Require`、`\Ensure`、`\State`、`\For`、`\If` 和 `\Return`。第二个方括号可填算法标签，例如 `[alg:scan]`，用 `\ref{alg:scan}` 引用。若要引用某行，将 `\label` 写在对应的 `\State` 行。

```latex
\begin{frame}{最小值}
  \begin{definition}[最小值]
    若 $m$ 是序列中的一项且 $m\le x_i$ 对所有 $i$ 成立，则称 $m$ 为最小值。
  \end{definition}
  \begin{theorem}[线性扫描]\label{thm:scan}
    给定非空数列，从首项起逐项更新当前最小值，扫描结束时得到全局最小值。
  \end{theorem}
\end{frame}

\begin{frame}{扫描算法}
  \begin{bnualgorithm}[寻找最小值][alg:scan]
    \Require 数列 $x_1,\ldots,x_n$，其中 $n\ge 1$
    \Ensure 数列的最小值
    \State $m\gets x_1$
    \For{$i=2,\ldots,n$}
      \If{$x_i<m$}
        \State $m\gets x_i$
      \EndIf
    \EndFor
    \State \Return $m$
  \end{bnualgorithm}
\end{frame}
```

## 来源与许可

主题提取自 ScienceCalculate 的 `beamer-bnu/` 目录，来源提交为 `441d036`。主题改编自 Yiran Rex Ma（马义然）的 Beamer 模板，源代码和文档沿用 MIT 许可证。 [提取来源](https://github.com/StarChino/ScienceCalculate/tree/441d0368c03612f0c5de83f246664dbfe12bd377/beamer-bnu) · [上游模板固定版本](https://github.com/rexera/minimalist-pku-beamer-2026/tree/0d8daf5e9ff3022bb7933e4d07ce9205532749d7) · [LICENSE](LICENSE)

随附的校徽与中英文校名组合取自北京师范大学党委宣传部《视觉形象识别系统（2008 年版）》的“标准组合（左右）”。源项目将官方 EPS 转为 PDF，保留了矢量形状、比例和透明底。使用该图请参考学校视觉识别规范。主题采用《北京师范大学章程》（2024 年修订稿）第八十五条所列的师大蓝。 [视觉识别资料](https://xcb.bnu.edu.cn/fwzn/xzzx/) · [学校章程](https://zwb.bnu.edu.cn/gzzd/xxgz/1412cb80af0947f98f6595c3c28d0ab4.htm)
