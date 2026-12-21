# Method

**组织链：总领段 → 按依赖展开的关键机制 → 学习或求解 → 推断与使用。**

## 总领段

Method 第一段必须总领整个方法，句数随模块数而定（参考模块数加 2 句，有理论小节时再加 1 句），按以下顺序：

1. 直接从总览图开始，说明方法由哪几个模块组成：写 `Figure~X shows the overall pipeline of [方法名], which consists of [N] key modules.`，不写 `in [N] steps`；不复述引言的动机与观察，模块名与总览图一致。
2. 逐个模块：模块名加粗并后接 `module`，括号标出对应小节，用一句说出该模块实际做什么、解决引言中的哪个挑战，如 `The \textbf{Granularity-Aligned Segmentation} module (Section~\ref{sec:align}) splits each document into query-sized passages, removing the mismatch that causes most retrieval errors.`
3. 用一句交代各模块如何串成主流程、最终输出什么（可与最后一个模块合句）。
4. 有理论小节时，用一句指向，写 `A theoretical analysis (Section~X) explains ...` 或 `We analyze ... in Section~X`。

## 模块名与小节

- **模块名贯穿全文：** Introduction 第 4 段列出的关键设计、Method 总领段、小节标题与总览图必须使用同一组模块名，并在后文反复使用这些关键词。关键模块与引言中的挑战对应关系明确（如模块 A 解决挑战 1，模块 B 解决挑战 2）；数量不必相等，不一一对应时，在总领段写明每个模块应对哪项挑战的哪一部分。分类器等标准组件不作为 novelty 陈述。
- **模块名写成功能名：** 模块名用说明该模块完成什么处理的名词短语，中心词用动作名词（如 `Query Granularity Estimation`、`Granularity-Aligned Segmentation`、`Feature Extraction`、`Confidence Estimation`），不用它产出的对象（`Features`）或所用的具体模型（`Classifier`）作中心词。标准组件也按其承担的职能命名。
- **小节与总览图一一对应：** 小节标题、段落标题与关键名词和总览图中对应模块的名称一致；小节按实际计算或论证关系命名。图中的小节标记规则见[图](../presentation/figures.md)。
- **训练后的操作：** 只在训练完成后执行的操作（如部署）所在的小节，首句点明这一点，如 `Once ... is trained, we ...`；训练时也参与的变换不属于此类。

## 段落结构

| 内容块 | 内部逻辑 | 参考占比 |
|---|---|---:|
| 总领段 | 见上文总领段的顺序 | 15% |
| 核心机制 | 本步要解决什么 → 用已有对象如何计算 → 结果为何有用、交给哪一步 | 50% |
| 学习／求解 | 哪些量未知 → 用什么信号与目标估计 → 如何得到最终参数或解 | 20% |
| 推断／使用 | 新输入经过哪些操作 → 得到什么预测或决策 → 必要资源代价 | 15% |

**每个机制的展开：目的与直觉 → 数学或算法定义 → 作用与衔接。** 先说明为什么需要这一步，再给实现。应对引言中某项挑战的模块，先分析困难的来源（如 `Passage boundaries can split an answer for two reasons. First, ... . Second, ... .`），再用 `Hence, we seek to ...` 写出设计目标，然后给出做法及其保证的性质；做法会丢掉信息时，写明丢掉什么，以及设计如何保留或补回。用上一小节已得到的对象解释下一步，不反复重新介绍任务。标准组件简述并引用，主要篇幅给真正新增的机制。公式写法见[公式与理论](../style/math.md)。

## 要求

- **依赖顺序优先：** 先表示再聚合，先定义量再使用量，先目标再求解。介绍多个组件后，用一段、公式或算法把它们合成完整方法，不留给读者自行拼装。没有训练的算法省去学习块，分析型工作展开分析程序，数据集工作展开构建流程。
- **设计理由就近：** 在读者可能问“为什么这样做”处，解释设计所利用的结构、信息或性质。少量动机结果可以辅助说明；完整性能比较、消融和实测效率放 Experiments，不在每个设计后列一段防御性讨论。
- **设计与分析分开：** 各模块小节构成完整设计。迁移时使用的特征变换等组件是引言列出的关键设计时单列为模块；只是实现细节时，与推断流程一起写进所属模块小节的末段。理论块不定义新组件或推断流程。
- **理论与设计必须相互连接：** 理论不能读起来像独立的一节，读者能指出“哪条结论导出了哪个模块”（结论的去处见[公式与理论](../style/math.md)）。按理论与设计的关系选位置：
  - **嵌入模块：** 结论只导出一个模块（或主要导出一个）时，默认放在该模块小节内，困难分析之后先用一句说明它回答的设计问题，结论之后写出由它导出的做法；后续模块用到它时直接引用。
  - **理论单列在 Method 之前：** 结论推出多个模块共同遵循的规则时使用。首段用一句说明这一分析要回答哪个设计问题，并接回 Problem Formulation 中的对象，如 `To decide where GAR should place passage boundaries, we first analyze how recall depends on boundary placement.`。末段默认以 `\paragraph{Implications for the design.}` 起首，逐条写出各结论推出的设计规则，每条一句结论加一句规则，如 `Proposition~\ref{prop:boundary} shows that recall loss grows with the fraction of answers that cross a passage boundary. Hence, GAR places boundaries where an answer is least likely to start.`
  - **Method 中的承接：** 依据某条结论的模块小节，在首句或 `Hence, we seek to ...` 句引用它，如 `Based on Proposition~\ref{prop:boundary}, we design ...`；由结论导出的分数、估计式或决策规则在该小节写成编号公式，并点明来自哪条结论，不只留在理论或附录中。
  - **理论作为 Method 最后一小节：** 只解释已有设计为何可行时使用，标题写分析名（如 `Theoretical Analysis of ...`），开头说明它解释哪个设计，结尾一句写它对设计或参数取值意味着什么；被分析的设计所在小节用一句指向这一分析。
  - **同一组符号：** 理论与方法使用同一组对象和符号，不在理论中另起一套记号；只在理论中用到的量，在理论内定义并只在理论内使用。
- **流程闭合：** 写清哪些量训练、哪些固定，监督或校准信号从哪里来，推断能访问什么，默认方案如何运行；可选变体放主方案之后。方法在不同设置（如有目标标签与无目标标签）下使用不同输入时，按“设置 × 阶段（训练、推断）”写明每种组合的输入；小节顺序与数据流顺序不同时，使用该输入的小节首句写明它在各设置下读入什么。核心算法只靠正文应可理解，工程参数与复现细节可查附录。
- **参数用符号，取值进附录：** 描述机制时，位置数、采样数、候选数、窗口大小、top-$k$ 等可调参数写成符号（如 `$K$ candidate passages`），具体取值、位置列表与选择方式放附录的超参数表或实现细节，符号与正文一致；正文用一句话指向附录（写法见[交叉引用](../style/cross-references.md)）。读者需要默认值才能理解方法规模、成本或变体名时，在首次定义处用括号给出一次，如 `($K=8$ by default)`。只出现一次的参数直接用文字描述（如 `at evenly spaced positions`），不另立符号。同一结构有多套取值（如分析时用的更细网格）时，正文用同一组符号说明关系，各套取值放附录或对应实验。
- **图文分工：** 总览图展示真实数据流，正文解释关键改变及其作用，算法框整理顺序与分支。三者名称和符号一致，不重复维护三套等价解释；图与算法不能替代关键机制的文字说明。总览图的位置与画法见[图](../presentation/figures.md)的 Framework 部分。

## 衔接

可选：`To ... , we ...` 说明目的，`Given ...` 承接输入，`This allows ...` 说明作用，`At inference time ...` 切换阶段。读通依赖比连接词丰富更重要。
