[English](README.md) | **简体中文**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25618045.svg)](https://doi.org/10.5281/zenodo.25618045)

# 人工智能的泛化：定义、澄清、判据与边界

**余玉桂**（余玉桂战略研究室）

[AGI 人本拟合论](https://github.com/yuyuguilab/practice-fitting-theory)系列论文第十二篇。关于大模型能力的断言几乎都要用到“泛化”一词，它有三种用法，尚无公认定义。把泛化当作智能的标志，与把它当作需要提防的风险，两种读法共用一个假定：泛化本身有方向。本文放弃这个假定，追问一条泛化主张要声明什么：

- **定义** — 泛化是能力谓词相对于参照集取值的关系，即系统、能力谓词、参照集、读数方式与资源条件之间的关系，关系本身不带评价方向。这是一句规定，与机器学习里“泛化得好”的通行用法不同。
- **澄清** — 一条泛化主张有两个坐标：范围坐标回答覆盖了哪一种新，评价坐标回答朝哪个方向算好。评价坐标分为两个评价函数：系统实际被优化时所依据的行为评价函数，与主张者据以读数的声明评价函数。行为评价函数没有错时，系统学到的目标仍可能与它分离。智能是能力概念；泛化的诸读数按声明评价函数与合成规则合成，得到的才是对智能的读出。
- **判据** — 一条泛化主张须带八项声明，从分数到能力是一次推断。达标线与读数方式须声明，这两条在欧盟《人工智能法》里已有法规上的形态：它要求在使用说明里声明高风险系统的准确性水平与度量。
- **边界** — 泛化在范围坐标上的另一端是记忆，不是幻觉。本文取较窄的读法：幻觉是输出相对于来源、事实或指令的不一致，落在评价一侧；它的解释按与泛化的关系归为穷尽的六类，其中三类错不在泛化。错误泛化与过度泛化是对一次泛化的负向评价，不是泛化的种类。
- **证伪条款** — 九条条款与五项现在就能做的检验，写明本文的主张及其前提在什么条件下不成立。

## 编译

```bash
tectonic paper_zh.tex   # 中文版（首次编译联网拉取字体）
tectonic paper.tex      # 英文版
```

依赖 [tectonic](https://tectonic-typesetting.dev/)；首次编译从网络下载 CTAN 资源包，之后可用 `tectonic --only-cached` 离线编译。

## 版本

- `paper_zh.tex` / `paper_zh.pdf` — 中文版
- `paper.tex` / `paper.pdf` — 英文版
- `references.bib` — 中文版文献表（112 条，按首现序编号）
- `references_en.bib` — 英文版文献表（同样 112 条；中文文献作者与题名罗马化，题名附英译）

## 引用方式

Yugui Yu. *Generalization in Artificial Intelligence: Definition, Clarification, Criteria, and Boundaries*. Zenodo, v1.0.0. doi:[10.5281/zenodo.25618045](https://doi.org/10.5281/zenodo.25618045) (concept DOI; resolves to the latest version)

```bibtex
@article{yu2026generalization,
  author  = {Yugui Yu},
  title   = {Generalization in Artificial Intelligence: Definition, Clarification, Criteria, and Boundaries},
  journal = {Zenodo},
  year    = {2026},
  version = {v1.0.0},
  doi     = {10.5281/zenodo.25618045},
  url     = {https://doi.org/10.5281/zenodo.25618045}
}
```

## 许可

CC BY 4.0．作者：余玉桂（余玉桂战略研究室）．
