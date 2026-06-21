# Engineering, AI, and Electrical Paper Extension

Use this file for engineering, AI, ML, CV, NLP, NILM, electrical, embedded systems, BMS, signal processing, and experiment-heavy papers.

For generic EI planning, innovation, method, experiment, figure/formula, and submission checks, read `ei-engineering-paper.md` first. Use this file as a domain-specific extension when the manuscript is AI/electrical/experiment-heavy.

## Paper Story

Default story line:

`real problem -> technical bottleneck -> why existing methods are insufficient -> proposed method/system -> experimental evidence -> practical or theoretical implication -> limitations`.

Every section should keep this order consistent. If the introduction says there are three bottlenecks, related work, method, experiments, and discussion should return to those same bottlenecks.

## Contribution Check

A contribution is credible only if it is:

- Specific: names the method, system, dataset, analysis, theorem, device, or protocol.
- Differentiated: states what is new relative to close baselines.
- Evidenced: supported by experiment, proof, ablation, measurement, or authoritative comparison.
- Bounded: states the setting where it holds.

Avoid calling engineering improvements “mechanism” or “theory” unless the paper actually identifies causal mechanisms or formal principles.

## Related Work

Related work should not list every method. It should answer:

- Which categories of prior methods exist?
- What assumption, data condition, hardware condition, or objective does each category rely on?
- Which category is closest to this paper?
- Why do close methods fail or leave a gap under the paper's target condition?
- How does the proposed method differ in objective, input, architecture, training, hardware, or evaluation?

## Method and System Reproducibility

Check whether the method section includes:

- Inputs, outputs, variables, symbols, and units.
- Architecture or algorithm steps.
- Training/inference details if ML is involved.
- Hardware, firmware, sampling rate, sensors, instrument settings, or protocol if experimental hardware is involved.
- Parameter choices and why they are reasonable.
- Complexity, latency, memory, power, safety, or deployment constraints when relevant.
- Enough detail for a skilled reader to reproduce the core result.

## Experiment Design

For each experiment, require:

| Item | Check |
| --- | --- |
| Research question | What claim does this experiment test? |
| Dataset/sample | Source, size, split, preprocessing, representativeness |
| Baselines | Strong, recent, close, and fair comparisons |
| Metrics | Aligned with the research goal and limitations |
| Protocol | Train/test split, cross-validation, random seeds, hardware or measurement setup |
| Ablation | Shows which component contributes what |
| Robustness | Noise, missing data, domain shift, edge conditions, or sensitivity |
| Statistical support | Variation, confidence, significance, or repeated trials when appropriate |
| Negative results | Failure cases or conditions where the method does not work |

## Results and Figures

Figures and tables must:

- Stand alone with captions that define variables, conditions, and key takeaway.
- Match the text claim exactly.
- Avoid decorative visuals that do not support an argument.
- Include units, uncertainty, and baselines where relevant.
- Be cited in the text before or near interpretation.

When text says “significantly better,” require statistical meaning or replace with “higher/lower/better in this setting.”

## Discussion and Limitations

Engineering discussion should explain:

- Why the method performs better or worse under specific conditions.
- Which findings generalize and which are dataset/device/context-specific.
- What practical constraints remain: computation, cost, power, calibration, safety, privacy, deployment, sample size, or measurement error.
- How limitations affect claims, not just a generic future work list.

## Pre-Submission Checklist

- [ ] Contributions match experiments and are not broader than evidence.
- [ ] Introduction problems correspond to experiment research questions.
- [ ] Related work explains categories and closest baselines.
- [ ] Method is reproducible enough for a skilled peer.
- [ ] Baselines are fair and not straw-man comparisons.
- [ ] Ablations isolate key components.
- [ ] Dataset and preprocessing are disclosed.
- [ ] Metrics match the task and real-world objective.
- [ ] Figures and tables have explicit takeaways.
- [ ] Limitations are honest and specific.
- [ ] Citations are real and traceable.
