# 检查单

全面检查与交付核对使用本检查单。每项只列检查点，强度与例外以分组标题所链文件的原文为准，默认项按 [SKILL](../SKILL.md) 规则强度表允许的情形调整；论文类型或稿件内容不涉及的项判为不适用。全面检查时每项都要给出结论。

## 全文：[general](general.md)

- **G1** 问题、缺口、挑战、设计、证据、总体洞察依次成立，一句话能说清本文的中心判断。
- **G2** 问题名默认取自标题，在 Abstract 方法句、Introduction 第 1 段末句与 Conclusion 首句原样复用。
- **G3** 挑战、观察、设计、模块与验证相互对应，不一一对应时写明分担关系。
- **G4** 每个设计在 Abstract、Introduction、Method 与总览图中是同一名词短语，形式符合[术语](style/terminology.md)。
- **G5** 主结果数值在 Abstract、Introduction、Conclusion 与图表之间一致。
- **G6** Novelty 落到与最接近工作的具体比较；方法论文的总体洞察在 Abstract 与 Conclusion 各一句且表述一致，Introduction 与 Method 不单列。
- **G7** 正文不依赖附录也能读懂；无版本演变、防御性表述与新增的不利内容。

## Abstract：[摘要](sections/abstract.md)

- **A1** 依次为问题、缺口、洞察句（方法论文默认）、方法句、设计句、结果，字数符合目标。
- **A2** 设计名与正文一致，每项写出做什么、带来什么；只有对应 Method 模块时才后接 `module`。
- **A3** 方法比较写成相对最强基线的提升，条件写清。
- **A4** 无图、表、章节或附录引用；默认无公式、文献引用与未解释缩写。

## Introduction：[引言](sections/introduction.md)

- **I1** 恰为 5 段加贡献列表，各段职责与顺序符合段落结构表。
- **I2** 第 1 段以 `Therefore, in this paper, we study ...` 收束到问题。
- **I3** 第 2 段首句给出分类，末句缺口对每类成立。
- **I4** 第 3 段每项挑战有原因与后果，不用后文才定义的术语。
- **I5** 第 4 段以 `To address ...` 开头，每个设计加粗并先写观察，再写做法、对应挑战与作用；无总体洞察句。
- **I6** 第 5 段有评估范围、主结果数值与有主次的补充结果。
- **I7** 贡献三条起首词正确且各一句，Empirically 的对比对象确为同条件下最强基线。
- **I8** 只引用 Teaser 与一个主结果图表。

## Problem Formulation 与 Method：[问题定义](sections/problem-formulation.md)、[方法](sections/method.md)

- **P1** 依次给出任务与输入输出、从正面写的可用信息、`Our goal is ...`；只引入后文使用的符号，无前向章节引用。
- **M1** 总领段从总览图开始，逐个模块加粗、标小节、说明做什么与对应挑战，并交代主流程。
- **M2** 模块名为功能名，小节标题与总览图一致。
- **M3** 应对挑战的模块写出困难来源、`Hence, we seek to ...`、做法、性质与代价。
- **M4** 写清各设置在训练与推断时的输入和监督来源；小节顺序与数据流不同时，使用方小节写明输入。
- **M5** 参数用符号、取值进附录；理论小节用分析名。
- **M6** 理论与设计相互连接：位置符合理论与设计的关系，理论先交代服务的设计问题、再写出对设计的含义；对应模块引用该结论，导出的规则写成公式，符号一致。

## 其余章节：[实验](sections/experiments.md)、[相关工作](sections/related-work.md)、[结论](sections/conclusion.md)、[局限](sections/limitations.md)、[伦理考量](sections/ethical-considerations.md)、[附录](sections/appendix.md)

- **E1** Setup 按 Datasets、Models、Baselines、Metrics 组织，各类末句指向附录。
- **E2** 结果按总体比较、消融、机制验证、进一步分析排列，每节首句点明所答问题或所验观察。
- **R1** Related Work 首句分类、末句写本文的不同，分类与引言第 2 段一致。
- **C1** Conclusion 依次为问题与方法、关键设计、总体洞察、带数值的主结果、泛化。
- **L1** Limitations 与 Ethical Considerations 只写本文相关的真实条件，不新增不利条目。
- **X1** 附录有导航与固定功能节标题，指标有形式化定义，复现信息完整。

## 表达：[语言](style/language.md)、[术语](style/terminology.md)、[数字](style/numbers.md)、[交叉引用](style/cross-references.md)、[公式与理论](style/math.md)

- **S1** 无分号连接的分句、过度压缩的长链、LLM 文风词与模板句式。
- **S2** 显式连接用法正确；描述他人方法不绝对化，本文结果不加限定。
- **S3** 术语、方法名与符号全文一致，缩写首次展开，定义先于使用。
- **S4** 加粗、斜体与 `\emph` 只用于规定位置。
- **S5** 各位置报数数量、比较写法与汇总口径符合要求。
- **S6** 引用写进句子，Section 不作主语，标签命名符合要求。
- **S7** 公式先说用途，正文形式化结论的数量与位置符合要求。

## 图、表与引用：[图](presentation/figures.md)、[绘图规格](presentation/figure-drawing.md)、[表格](presentation/tables.md)、[引用](presentation/citations.md)

- **V1** Teaser 面板依次为问题、解决机制、代表效果。
- **V2** Framework 面板标题为模块名加小节，变换画在使用方之前，默认位于 Method 开始的那一页。
- **V3** 图注精简、不重复图中信息，图注首句为说明展示内容的描述句，不写口号或发现，Framework 图注按数据流说明各模块的输入与输出，图中数值写明含义与尺度，示意与证据区分；修改过的图像符合绘图规格。
- **V4** 表格分组、加粗、精度与表注符合要求，表注首句说明表格内容而非发现。
- **V5** 引用经原文核验，缺失处为 `[TODO: cite ...]`。

## 源码与交付：[SKILL](../SKILL.md)

- **K1** 源码每段一行，标点用 LaTeX 写法；编译通过，无未定义或重复标签，版面已检查。无法构建时只把编译与版面部分判为不适用，并写明已做的检查。
- **K2** 全部 TODO 已列出，新增或改写的结果数字可追溯。
