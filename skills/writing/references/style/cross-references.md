# 交叉引用

本文件管正文如何提及图、表、章节和附录，以及标签与文件命名，是这类规则的唯一来源。文献引用见[引用](../presentation/citations.md)。

## 写法

- **写进句子：** 引用图、表、章节和附录时，让引用成为句子成分，不在句末加括号。
  - ✗ `Most retrieval errors come from granularity mismatch (Figure~\ref{fig:teaser}).`
  - ✓ `As shown in Figure~\ref{fig:teaser}, most retrieval errors come from granularity mismatch.`
  - ✓ `Table~\ref{tab:main} reports ...`、`We describe ... in Section~\ref{sec:align}`、`Appendix~\ref{app:setup} lists the full configuration.`
- **Section 不作主语：** ✗ `Section~\ref{sec:align} aligns the query granularity ...` ✓ `We describe granularity alignment in Section~\ref{sec:align}.` 只在读者确需跳转时引用章节，删去不必要的 `Section~X`。
- **指向附录说明内容：** 每处说明附录里有什么，可按内容选用 `provides`、`presents`、`lists` 等。正文指向附录参考约 8–14 处。
- 一段默认只引用一组图表。

## 各章节的限制

| 章节 | 要求 |
|---|---|
| Abstract | 不含任何图、表、章节或附录引用 |
| Introduction | 只引用 Teaser 和一个主结果图或表；不引用 Section 与 Appendix；贡献列表后不加逐节导航段。Teaser 的引用位置见[引言](../sections/introduction.md) |
| Problem Formulation | 不出现 `built in Section~X` 式的前向章节引用 |
| Method 总领段 | 例外：模块名后用括号标注小节，见[方法](../sections/method.md)总领段。指向附录的完整算法或例子时用 `provides`、`presents`，不用 `gives` |
| Experiments Setup | 各类的附录指向见[实验](../sections/experiments.md) Setup |

## 标签与文件命名

- **前缀：** 正文章节 `sec:`，附录 `app:`，另有 `fig:`、`tab:`、`eq:`、`alg:`；定理类用 `thm:`、`prop:`、`lem:`、`cor:`、`def:`。
- **名称：** 小写英文全词，用连字符连接，取自标题或内容关键词；不用缩写或无含义编号。✗ `app:nval`、`tab:allcal`、`fig:teaser-a` ✓ `app:few-labels`、`tab:calibrator-probes`、`fig:teaser-routing`
- **功能节固定标签：** `sec:introduction`、`sec:preliminaries`、`sec:method`、`sec:experiments`、`sec:setup`、`sec:related`、`sec:conclusion`、`sec:limitations`、`sec:ethics`；附录 `app:proofs`、`app:implementation`、`app:details`、`app:results`、`app:prompts`。章节标签与标题写在同一行。
- **文件与标签同名：** `figs/<name>.pdf` 对应 `fig:<name>`，`tables/<name>.tex` 对应 `tab:<name>`；子图用 `<整图名>-<内容>`，如 `teaser-routing`。同一职能的表图用同一名称，如 `results`、`results-full`、`ablation`、`datasets`。
- **改名与清理：** 改名时同步全部引用和生成脚本，重新生成不恢复旧名；稿件目录只保留编译用到的文件。改名后编译无未定义或重复标签，PDF 正文不变。
