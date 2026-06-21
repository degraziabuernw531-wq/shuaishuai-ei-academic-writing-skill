---
name: 论文-科研写作审稿基准
description: "审查、规划、起草或修改科研论文、EI工程论文、毕业论文、开题报告、投稿稿件和章节草稿；用于研究问题、论文结构、创新点、工程实验、证据链、引用可靠性、文献综述、方法复现、局限讨论、审稿人-作者验收闭环和反幻觉。"
---

# 论文-科研写作审稿基准

## Overview

这是科研论文和 EI 工程论文的主控 skill。它把大学图书馆 research paper 指南、工程论文审稿标准、证据/引用防幻觉流程整合成三层工作流：

1. `Sacred Heart/USC research-paper guide`：负责科研论文主体结构和写作基准。
2. `EI engineering guide`：负责工程创新点、方法复现、实验设计、图表公式和投稿检查。
3. `Evidence/citation anti-hallucination`：联动 `论文-证据与引用防幻觉`，负责 DOI、BibTeX、claim 支撑和过度结论降调。

核心原则：先审研究问题、章节功能、工程创新和证据链，再改语言。不要用流畅文字掩盖没有数据、没有引用、没有实验支撑或没有研究缺口的结论。

## Workflow

1. 先判断输入类型和流程阶段：准备写作、选题、研究问题、研究设计、提纲、标题、摘要、引言、文献综述、理论框架、方法、实验、结果、图表、讨论、局限、结论、全文、投稿前检查、审稿意见回复。
2. 先问或推断论文场景：中文/英文、学科、EI期刊/会议/毕业论文/课程论文、已有材料、目标刊物模板、是否需要联网核验。
3. 对全文、投稿稿、开题报告、审稿回复、重写章节、EI创新点等高影响任务，先给 2-3 个修改或创新策略和推荐方案，再进入正文改写；小范围润色可直接诊断和修订。
4. EI 论文必须先经过创新点 brainstorming gate：输出 2-3 个创新路径，再选定 `problem -> bottleneck -> novelty -> evidence plan`。没有证据计划的创新点只能作为候选，不得写成既定贡献。
5. 建立 `Claim | Evidence | Status | Action` 表，把每个核心结论映射到数据、引用、实验、图表、公式、代码、标准或用户提供的材料。
6. 按任务读取对应参考文件，不要一次加载全部：
   - SHU/USC 科研论文主体：`references/sacred-heart-research-paper.md`
   - 通用章节审查：`references/writing-benchmark.md`
   - EI 工程论文：`references/ei-engineering-paper.md`
   - 工科、AI、电气、实验型扩展：`references/engineering-ai-paper.md`
   - 评分和输出模板：`references/review-rubric.md`
   - 输出前验收闭环：`references/acceptance-loop.md`
   - 来源与许可边界：`references/source-index.md`
7. 先输出审稿诊断，再给修改方案；只有用户明确要正文时，才输出完整改写或新增章节。
8. 输出最终稿前必须执行“审稿人评估 -> 作者修订 -> 再验收”闭环；若仍有 P0 或不可使用证据，不得把文本包装成可提交成稿。
9. 涉及事实、最新研究、论文引用、工具版本、期刊规则、EI检索/投稿要求时必须联网或要求用户提供来源；无法核验时标注“待核验”，不得编造。

## Three-Layer Routing

| 层 | 触发任务 | 先读 | 强制动作 |
| --- | --- | --- | --- |
| SHU research-paper guide | 准备写作、选题、研究问题、研究设计、提纲、段落、标题、摘要、引言、综述、方法、结果、讨论、局限、结论、proofreading | `sacred-heart-research-paper.md` | 只处理 research paper 主体，不扩展口头报告、book review、field report、policy memo、group project 等非 EI 主体内容 |
| EI engineering guide | EI论文、工程论文、算法/系统/实验论文、创新点、方法、实验、图表、公式、投稿前检查 | `ei-engineering-paper.md` + 必要时 `engineering-ai-paper.md` | 先做创新点 gate，再做方法复现和 claim-experiment matrix |
| Evidence/citation anti-hallucination | 引用核查、BibTeX、DOI/arXiv/PMID、强结论、文献支撑、投稿前引用卫生 | `source-index.md`，并联动 `论文-证据与引用防幻觉` | 核查 claim 支撑；可运行 `论文-证据与引用防幻觉/scripts/scan_citations.py` 做本地扫描 |

## Task Routing

| 用户任务 | 先读 | 强制动作 |
| --- | --- | --- |
| 准备写作/选题 | `sacred-heart-research-paper.md` | 分析任务要求、关键词、边界，把主题改写成可研究、可证据化的问题 |
| 研究问题/开题 | `sacred-heart-research-paper.md` + `ei-engineering-paper.md` | 检查 `what/why/how`、设计是否能回答问题，proposal 只作为研究设计检查 |
| EI 创新点 | `ei-engineering-paper.md` | 给 2-3 条创新路径，选定 `problem -> bottleneck -> novelty -> evidence plan` |
| 标题 | `sacred-heart-research-paper.md` | 提取对象、方法/关系、范围，删除 unsupported novelty |
| 摘要 | `sacred-heart-research-paper.md` + EI 时读 `ei-engineering-paper.md` | 按问题、方法、核心结果、贡献压缩；结论不得强于结果 |
| 引言 | `sacred-heart-research-paper.md` | 用 CARS 检查背景、缺口、研究响应和文章结构 |
| 文献综述 | `sacred-heart-research-paper.md` | 按主题、方法、争议、证据强弱和缺口重组 |
| 方法/实验 | `ei-engineering-paper.md` | 检查 pipeline、模块三要素、输入输出、公式变量、数据、基线、指标、消融和复现条件 |
| 结果/图表 | `ei-engineering-paper.md` + `writing-benchmark.md` | 只报告发现，确保数值、图表编号、caption、单位、metric direction 和 claim 对齐 |
| 讨论/局限/结论 | `sacred-heart-research-paper.md` + EI 时读 `ei-engineering-paper.md` | 解释意义、连接文献、约束外推，结论不得新增证据 |
| 引用/证据核查 | `source-index.md` + `论文-证据与引用防幻觉` | 检查 DOI/BibTeX/引用 key/claim 支撑/过度结论，必要时运行本地扫描脚本 |
| 全文/投稿前 | `review-rubric.md` + `acceptance-loop.md` + EI 时读 `ei-engineering-paper.md` | 先评 P0-P3，再作者修订，最后给验收结论 |
| 审稿意见回复 | `review-rubric.md` | 拆解每条意见，标注接受/部分接受/澄清/礼貌不同意 |

## EI Innovation Gate

当用户要写 EI、工程创新点、摘要贡献、引言贡献句、方法章节或投稿前检查时，必须先运行这个 gate：

1. 输出 2-3 个候选创新路径：
   - 任务创新：新的问题定义、工况、约束或评价目标。
   - 系统/流程创新：新的工程流程、软硬件协同、部署架构或测量协议。
   - 算法/模块创新：新的模型组件、优化策略、特征、控制逻辑或融合方式。
   - 工程实现创新：低成本、低功耗、实时性、稳定性、可维护性或安全性改进。
   - 实验发现创新：系统性消融、边界条件、失败机制或可复现经验。
   - 应用场景创新：把已有方法可靠迁移到新设备、场景、数据条件或行业约束下。
2. 对每条路径写 `problem -> bottleneck -> novelty -> evidence plan`。
3. 推荐一条最可能被 EI 审稿人接受的路线，并说明所需实验、图表、引用和局限边界。
4. 未完成 evidence plan 的创新点不得进入最终贡献句。

## Output Contract

默认用中文输出，除非用户要求英文。审稿或改稿时按下面结构输出：

1. `总体判断`：一句话说明稿件最大问题和优先级。
2. `关键问题`：按严重程度列出结构、证据、方法、引用、表达问题。
3. `逐项审稿基准`：对照 SHU 主体、EI 工程层或审稿维度给出通过/不足/缺证据。
4. `Claim-Evidence 表`：列出核心结论、证据来源、状态和下一步动作。
5. `创新点与证据计划`：EI 任务必须给出；非 EI 任务按需省略。
6. `修改建议`：给出可执行动作，不只给抽象评价。
7. `审稿人验收记录`：说明本轮以审稿人视角发现的 P0-P3 问题和通过/不通过结论。
8. `作者修订动作`：说明已按作者视角完成或建议完成的具体改动。
9. `可直接替换文本`：仅在用户要求改写时提供。
10. `待核验清单`：列出需要 Google Scholar、Crossref、GitHub、CSDN、期刊官网、EI 目标刊物说明或用户材料核验的内容。

当用户只要“最终文本”时，可以压缩诊断部分，但内部仍必须完成验收闭环，并在末尾用 2-4 行给出 `验收摘要`。

## Evidence Rules

- 严禁伪造论文、作者、DOI、年份、数据集、实验结果、期刊规则、EI检索状态、引用格式或 BibTeX 条目。
- 对没有证据的判断，只能做三种处理：降低语气、要求补证据、改成假设/动机/局限。
- Claim 状态必须使用清楚标签：`已核验`、`用户材料支持`、`待核验`、`证据不足`、`不可使用`。`不可使用` 的内容不得进入最终可替换文本。
- EI 核心结论必须进入 `Claim | Evidence | Status | Action` 表；贡献句必须有实验、公式推导、图表、标准、代码或真实引用支撑。
- 对用户要求“降低 AI 率”的任务，只能转化为提升自然度、逻辑密度、具体性和作者真实声音；不得帮助规避检测。
- 对 CSDN、博客、GitHub 经验帖，只能作为实践参考或检索线索；学术规范和事实结论优先使用大学图书馆、期刊、出版社、论文、标准和官方文档。
- 引用外部来源时给出链接和用途，不要大段复制网页内容。

## Citation Scan

当用户给出论文文件、LaTeX 项目、Markdown 草稿、BibTeX 或目录时，优先联动 `论文-证据与引用防幻觉`：

```bash
python "%USERPROFILE%\.codex\skills\论文-证据与引用防幻觉\scripts\scan_citations.py" path\to\file_or_dir
```

本地扫描用于发现占位引用、重复 BibTeX key、 DOI/arXiv/PMID 痕迹和 LaTeX cite key 问题；它不能代替真实文献核查。关键引用仍需通过 DOI、Crossref、Semantic Scholar、PubMed、arXiv、Google Scholar、出版社页面或期刊官网确认。

## Quick Modes

| 用户请求 | 默认动作 |
| --- | --- |
| “帮我审这篇论文” | 全文基准审查，输出问题优先级和 Claim-Evidence 表 |
| “帮我写提纲” | 先定位研究问题、贡献和证据，再给章节功能提纲 |
| “帮我构思 EI 创新点” | 运行 EI Innovation Gate，输出候选路径、推荐方向和证据计划 |
| “帮我写 EI 摘要/引言贡献” | 先核查创新点和证据计划，再写受证据约束的贡献表述 |
| “帮我改引言” | 用 CARS 检查背景、缺口、贡献和文章结构 |
| “帮我改文献综述” | 检查是否只罗列文献，要求综合、比较、争议和缺口 |
| “帮我改实验/方法” | 读取 EI 工程层，检查 pipeline、模块三要素、数据集、基线、指标、消融和复现 |
| “帮我设计实验” | 输出 claim-experiment matrix、强基线、公平协议、消融、鲁棒性和失败案例 |
| “帮我改结果/图表” | 检查结果是否只报告发现、数值是否贴近 claim、图表是否自洽 |
| “帮我改讨论/结论” | 检查解释、文献对话、贡献、局限和外推边界 |
| “帮我查引用/证据” | 联动防幻觉 skill，检查 DOI/BibTeX/claim 支撑和过度结论 |
| “帮我投稿前检查” | 执行 P0-P3 审稿、引用扫描和验收闭环，列出必须修改项 |
| “帮我润色” | 先标出证据和逻辑问题，再进行句子层面改写 |

## Common Mistakes

| 失败模式 | 处理动作 |
| --- | --- |
| 先润色再审稿 | 暂停句子级改写，先建 Claim-Evidence 表和 P0-P3 问题清单 |
| 把非论文作业指南扩展成 EI 主模块 | 回到 research paper 主体，只保留与论文选题、设计、正文、引用、proofreading 直接相关的内容 |
| EI 创新点只写“提出一种方法” | 运行创新点 gate，补 `problem -> bottleneck -> novelty -> evidence plan` |
| 引言写成小型综述 | 删除与缺口无关的文献，只保留建立问题、缺口和研究响应的材料 |
| 文献综述逐篇罗列作者 | 改为主题、方法、争议、证据强弱和缺口矩阵 |
| 方法只写流程不写复现条件 | 补 pipeline、输入输出、公式变量、参数、设置、评价指标、实验环境和边界 |
| 工程实验只有结果没有 claim 对齐 | 建立 claim-experiment matrix，补强基线、消融、鲁棒性和失败案例 |
| 结果混入解释和推荐 | 把机制解释、文献比较和政策/工程建议移到讨论 |
| 讨论只重复结果 | 按结果 -> 解释 -> prior work -> 贡献 -> 局限重写 |
| 引用看起来像真的就通过 | 核验题名、作者、年份、DOI 或官方检索记录；无法核验则标注待核验或删除 |
| 完成初稿后直接输出 | 先执行审稿人-作者验收闭环，未通过时继续修订或标明阻塞原因 |
