# shuaishuai / 论文-科研写作审稿基准

作者：shuaishuai

一个面向中文科研写作和通用 EI 工程论文的 Codex skill。它不是“论文代写提示词”，而是一个以审稿人为核心的论文规划、写作、证据核查和投稿前验收流程。

## 它能帮助什么

- 把宽泛选题压缩成可研究、可验证、可投稿的问题。
- 帮你设计 EI 论文创新点：从 `problem -> bottleneck -> novelty -> evidence plan` 建立贡献链。
- 检查摘要、引言、综述、方法、实验、结果、讨论、局限和结论是否各司其职。
- 用 `Claim | Evidence | Status | Action` 表防止强结论、假引用和证据不足。
- 用审稿人视角先挑 P0-P3 问题，再以作者视角修订，最后给 `Pass / Conditional pass / Fail` 验收结论。

## 三层结构

1. **Sacred Heart/USC research-paper guide**
   - 覆盖科研论文主体：准备写作、选题、研究问题、研究设计、提纲、段落、标题、摘要、引言、文献综述、方法、结果、讨论、局限、结论、proofreading 和 citing sources。
   - 不扩展口头报告、book review、field report、policy memo、group project 等非 EI 论文主体任务。

2. **EI engineering guide**
   - 面向通用 EI 工程论文，不绑定单一学科或期刊。
   - 覆盖创新点、pipeline、模块三要素、公式变量、实验矩阵、基线、消融、鲁棒性、失败案例、图表公式和投稿检查。

3. **Evidence/citation anti-hallucination**
   - 联动独立 skill `论文-证据与引用防幻觉`。
   - 处理 DOI、BibTeX、arXiv/PMID、LaTeX cite key、claim 支撑、过度结论降调和投稿前引用卫生。

## 默认工作流

1. 判断用户处于论文流程的哪个阶段。
2. 对高影响任务先给 2-3 个策略或创新路径。
3. 建立核心 claim 的证据表。
4. 按任务读取对应 reference。
5. 先以审稿人视角诊断，再以作者视角修改。
6. 输出前执行审稿人-作者验收闭环。

## 快速使用

仓库地址：

```text
https://github.com/degraziabuernw531-wq/shuaishuai-ei-academic-writing-skill
```

从 GitHub 克隆后安装到 Codex skills 目录：

```powershell
git clone https://github.com/degraziabuernw531-wq/shuaishuai-ei-academic-writing-skill.git
Copy-Item -Recurse -Force ".\shuaishuai-ei-academic-writing-skill" "$env:USERPROFILE\.codex\skills\论文-科研写作审稿基准"
```

把整个目录复制到 Codex skills 目录：

```bash
cp -R 论文-科研写作审稿基准 "$CODEX_HOME/skills/"
```

Windows PowerShell:

```powershell
Copy-Item -Recurse -Force ".\论文-科研写作审稿基准" "$env:USERPROFILE\.codex\skills\"
```

常用触发：

```text
使用 $论文-科研写作审稿基准 帮我构思一篇 EI 工程论文的创新点。
使用 $论文-科研写作审稿基准 审查我的引言，重点看研究缺口和贡献是否成立。
使用 $论文-科研写作审稿基准 帮我设计实验矩阵，检查 claim、baseline、ablation 和 robustness。
使用 $论文-科研写作审稿基准 对全文做投稿前检查，并给出验收结论。
```

## 引用扫描

当用户提供 LaTeX、Markdown、BibTeX 或论文目录时，可联动本地扫描脚本：

```bash
python "%USERPROFILE%\.codex\skills\论文-证据与引用防幻觉\scripts\scan_citations.py" ".\path\to\paper_or_project"
```

扫描只能发现明显引用卫生问题，不能替代 DOI、Crossref、Google Scholar、PubMed、arXiv、出版社页面或期刊官网核验。

## 来源与借鉴

本项目采用 license-aware adaptation：

- 官方指导来源：Sacred Heart University Library `Organizing Academic Research Papers`、USC Libraries `Organizing Your Social Sciences Research Paper`、USC CARS model、APA sample papers。
- GitHub 借鉴来源：`Master-cai/Research-Paper-Writing-Skills`、`Boom5426/Nature-Paper-Skills`。
- 所有外部来源仅用于方法论、结构和质量门借鉴；不复制大段原文，不暗示上述机构或作者认可本项目。

详见 `references/source-index.md` 和 `NOTICE.md`。

## 适用边界

- 适合：EI 工程论文、实验型论文、毕业论文、开题报告、投稿前审查、审稿意见回复、章节重写。
- 不适合：伪造数据、伪造引用、规避 AI 检测、替代导师/期刊/学校的正式要求。
- 当前事实、期刊模板、EI 检索状态和投稿规则必须以最新官方来源为准。

## License

MIT License. See `LICENSE`.
