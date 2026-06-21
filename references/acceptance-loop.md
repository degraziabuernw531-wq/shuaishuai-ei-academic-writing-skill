# Acceptance Loop

Use this file before final delivery for manuscript review, section rewrite, full-paper revision, pre-submission checks, and reviewer-response drafting.

## Purpose

Do not treat the first revised draft as the final answer. Before output, run a compact loop:

`reviewer evaluation -> author revision -> reviewer re-check -> final delivery`

The goal is not to expose long private reasoning. The goal is to prevent fluent but unpublishable text from being handed to the user.

## Stage 1: Reviewer Evaluation

Read the current result as a strict reviewer. Identify:

- P0 integrity risks: fabricated citation, unsupported data, impossible method, source contradiction.
- P1 argument risks: missing gap, weak contribution, method-question mismatch, invalid inference.
- EI risks: unsupported innovation claim, missing evidence plan, unfair baseline, absent ablation, weak robustness, figure/table not aligned with claim.
- P2 clarity risks: unclear paragraph role, weak transitions, inconsistent terms, incomplete figure/table explanation.
- P3 style risks: verbosity, grammar, formatting, mild repetition.

For each issue, record:

| Priority | Reviewer concern | Evidence in draft | Required author action |
| --- | --- | --- | --- |

## Stage 2: Author Revision

Switch to author mode and revise only what the evidence permits.

- Resolve all P0 issues by adding verified evidence, narrowing the claim, marking it待核验, or removing it.
- Resolve P1 issues before polishing P2/P3 language.
- Preserve all user-provided numbers, citations, definitions, dataset names, and experimental settings unless the user asks to change them or they are flagged as unreliable.
- Do not invent experiments, ethics approvals, software versions, baselines, datasets, sample sizes, p values, DOI records, or journal rules.
- For EI papers, revise contribution language so it follows `problem -> bottleneck -> novelty -> evidence plan`, and move unsupported novelty claims to hypotheses, limitations, or future work.

## Stage 3: Reviewer Re-Check

Re-read the revised result and assign a verdict:

| Verdict | Meaning | Output action |
| --- | --- | --- |
| `Pass` | No P0/P1 remains; P2/P3 are minor or resolved | Provide final text and brief验收摘要 |
| `Conditional pass` | No P0 remains; some P1/P2 require user evidence or decision | Provide usable text with explicit待核验/待补证据 items |
| `Fail` | P0 remains, or the text would mislead the reader | Do not present as final; output blocking issues and required evidence |

## Acceptance Criteria

A result can be called final only when:

- No `不可使用` claim remains in the final replaceable text.
- Any `待核验` item is clearly marked and not presented as a confirmed fact.
- Each central claim has evidence status: `已核验`, `用户材料支持`, `待核验`, `证据不足`, or `不可使用`.
- The strength of wording matches the evidence and study design.
- Section roles are respected: Introduction builds the gap, Methods enable reproduction, Results report findings, Discussion interprets, Conclusion synthesizes.
- For engineering/AI papers, contributions match experiments, baselines are fair, metrics fit the task, and limitations are specific.
- For submission or pre-submission checks with files, the local citation scanner has been run or the inability to run it is stated.

## Compact Output Template

Use this when the user wants an auditable review:

```markdown
## 审稿人验收记录
| Priority | Concern | Evidence | Verdict |
| --- | --- | --- | --- |

## 作者修订动作
| Issue | Revision made / proposed | Remaining risk |
| --- | --- | --- |

## 最终验收结论
[Pass / Conditional pass / Fail] - [one-sentence reason]
```

Use this when the user wants only the final text:

```markdown
## 验收摘要
- 审稿人复核：[Pass / Conditional pass / Fail]
- 作者修订：已处理 [P0/P1/P2/P3 summary]
- 待核验：[items or none]
```
