# Review Rubric

Use this file when the user asks for a rigorous review, score, revision checklist, or before/after plan.

## Severity Levels

| Level | Meaning | Action |
| --- | --- | --- |
| P0 | Integrity risk: fabricated citation, unsupported data, impossible method, contradiction with source | Stop polishing; require evidence or remove claim |
| P1 | Core argument risk: missing gap, weak contribution, method-question mismatch, invalid inference | Revise structure before language |
| P2 | Clarity risk: paragraph function unclear, weak transitions, term drift, incomplete figure explanation | Rewrite local sections |
| P3 | Style risk: verbosity, grammar, formatting, mild repetition | Polish after higher risks |

## Scoring Dimensions

Score each dimension as `0 Fail`, `1 Weak`, `2 Adequate`, or `3 Strong`.

| Dimension | Strong evidence of quality |
| --- | --- |
| Research problem | Specific, researchable, bounded, connected to field need |
| Gap and contribution | Gap is explicit; contribution follows from evidence and method |
| Structure | Sections each perform a clear function; order supports the paper story |
| Literature synthesis | Literature is grouped, compared, evaluated, and used to position the study |
| Method fit | Design, data, measures, analysis, and limitations match the question |
| Evidence chain | Main claims map to citations, data, experiments, tables, or figures |
| Results clarity | Results are organized around RQs/hypotheses and do not over-interpret |
| Discussion quality | Explains meaning, compares with prior work, states implications and limits |
| Citation hygiene | Sources are real, relevant, current enough, and traceable |
| EI innovation fit | Engineering novelty is specific, differentiated, evidenced, and bounded |
| EI experiment design | Claims map to baselines, ablations, robustness, failure cases, metrics, and fair protocol |
| Language | Precise, concise, coherent, discipline-appropriate, non-template-like |

## Standard Review Output

```markdown
## 总体判断
[1-3 sentences]

## 优先级问题
| Priority | Issue | Evidence | Action |
| --- | --- | --- | --- |

## 评分表
| Dimension | Score | Reason |
| --- | --- | --- |

## Claim-Evidence 表
| Claim | Evidence | Status | Action |
| --- | --- | --- | --- |

## 下一版修改顺序
1. [highest-impact edit]
2. [next edit]

## 审稿人验收记录
| Priority | Concern | Evidence | Verdict |
| --- | --- | --- | --- |

## 作者修订动作
| Issue | Revision made / proposed | Remaining risk |
| --- | --- | --- |

## 最终验收结论
[Pass / Conditional pass / Fail] - [reason]

## 待核验清单
- [citation/data/current fact needing verification]
```

## Before Rewriting

Do not produce a polished replacement until you can answer:

- What is the section trying to prove?
- Which claims are supported, weak, missing, or overstated?
- Which paragraph functions are missing?
- Which citations or facts require verification?
- For EI papers, which innovation path and evidence plan support the contribution?
- What should be deleted, moved, narrowed, or reframed?

## Reviewer-Author Acceptance Loop

Before final output, run the loop in `references/acceptance-loop.md`:

1. Read the current result as a reviewer and list unresolved P0-P3 issues.
2. Switch to author mode and revise according to the evidence, resolving P0/P1 before language polish.
3. Re-check the revised result and assign `Pass`, `Conditional pass`, or `Fail`.
4. If the verdict is `Fail`, do not present the text as final. Give the blocking issues and the evidence needed.

Minimum final gate:

- No P0 issue remains.
- No `不可使用` claim appears in replaceable text.
- `待核验` items are marked rather than stated as settled facts.
- Wording strength matches the study design and evidence.
- For EI manuscripts, core contribution claims have a `problem -> bottleneck -> novelty -> evidence plan` path.
- For file-based submission checks, local citation scanning has been run or explicitly marked as not possible.

## Red Flags

- “首次”“显著优于”“证明”“完全解决”等强结论没有直接证据。
- 引用只出现在句尾，但没有明确支持哪一个具体 claim。
- 相关工作按年份或作者堆叠，没有抽象出类别、争议或缺口。
- 方法章节没有数据来源、参数、实验环境、评价指标或边界条件。
- 结果没有和研究问题、假设、图表编号对应。
- 讨论不承认局限，或把样本内发现写成普遍规律。
- 中文段落里出现模板化空话而没有对象、条件、指标、证据。

## Response to Reviewer Mode

When the input is reviewer comments:

1. Split each comment into concrete requests.
2. Mark each request as `accept`, `partially accept`, `clarify`, or `respectfully disagree`.
3. Draft a point-by-point response with evidence and exact manuscript change locations.
4. Do not promise experiments, citations, or claims that are not actually added.
