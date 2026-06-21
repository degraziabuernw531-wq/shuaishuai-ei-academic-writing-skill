# EI Engineering Paper Guide

Use this file for generic EI-oriented engineering papers: electrical, AI, mechanical, civil, materials, embedded systems, signal processing, control, measurement, optimization, software/hardware systems, and other experiment-heavy engineering manuscripts.

This is not tied to one journal or discipline. When a target journal or conference is named, verify its current author instructions before making format or submission claims.

## EI Paper Story

Default story:

`engineering problem -> technical bottleneck -> limitations of close work -> proposed novelty -> reproducible method/system -> experimental evidence -> bounded engineering contribution`

Every major section should return to the same bottleneck and evidence plan.

## Innovation Brainstorming Gate

Before writing EI contributions, abstract, introduction contribution paragraphs, method novelty, or conclusion claims, generate 2-3 candidate innovation paths.

| Innovation path | What counts | Evidence needed |
| --- | --- | --- |
| Task innovation | New problem definition, constraint, target condition, metric, or scenario | Need literature gap and clear engineering value |
| System/process innovation | New pipeline, architecture, protocol, measurement flow, soft-hard integration | Need system diagram and end-to-end comparison |
| Algorithm/module innovation | New model component, optimization, feature, control logic, fusion rule | Need ablation and close baseline comparison |
| Engineering implementation innovation | Better latency, cost, power, stability, robustness, safety, maintainability | Need measurement protocol and deployment constraints |
| Experimental finding innovation | New boundary condition, failure mechanism, sensitivity pattern, reproducibility insight | Need systematic experiments and cautious interpretation |
| Application scenario innovation | Reliable transfer to new device, dataset, environment, industry, or operating condition | Need domain justification and external validity boundary |

For each candidate, write:

`problem -> bottleneck -> novelty -> evidence plan -> risk`

Recommend the strongest path using these filters:

- It answers a real engineering bottleneck, not only a writing slogan.
- It differs from the closest prior work in objective, input, architecture, protocol, deployment, or evaluation.
- It can be supported by experiments the user actually has or can run.
- It can be stated with bounded wording without pretending to be a universal theory.

## Contribution Rules

A valid EI contribution must be:

- Specific: names the method, module, system, protocol, dataset, experiment, formula, device, or application condition.
- Differentiated: states what changes relative to close work or common practice.
- Evidenced: backed by experiment, ablation, measurement, proof, simulation, standard, or traceable citation.
- Bounded: states where it works and what it does not prove.

Do not use "first", "novel", "significant", "prove", or "solve" unless the source review and evidence directly support that wording.

## Method Writing Module

The method section should make the engineering work inspectable and reproducible.

Required components:

- Pipeline figure: stages, data flow, modules, inputs, outputs, and evaluation points.
- Module triad: for each module, state `motivation / design / technical advantage`.
- Inputs and outputs: data type, variables, dimensions, units, sampling rate, signal ranges, boundary conditions.
- Formula layer: symbols, units, assumptions, objective functions, constraints, loss terms, control laws, or physical equations.
- Implementation details: hardware, software, firmware, parameter settings, training/inference protocol, computational cost, latency, memory, power, calibration, or safety constraints when relevant.
- Reproducibility notes: dataset split, random seed, preprocessing, measurement protocol, versioned tools, environment, and code/data availability if applicable.

If a detail cannot be disclosed, state the reason and provide enough abstract information for review.

## Claim-Experiment Matrix

Every central EI claim needs a matching experiment.

| Claim type | Minimum experiment |
| --- | --- |
| Accuracy/performance improvement | Strong close baselines, fair protocol, metric direction, repeated runs when relevant |
| Efficiency improvement | Runtime, memory, power, cost, throughput, latency, or complexity measurement |
| Robustness | Noise, missing data, domain shift, parameter sensitivity, environmental change, edge cases |
| Module usefulness | Ablation isolating each module or design choice |
| Generalization | Cross-dataset, cross-device, cross-condition, or scenario transfer test |
| Practical feasibility | Deployment setup, constraint measurement, stability, maintainability, safety or usability evidence |
| Failure/boundary | Negative cases, stress tests, limitations, conditions where the method degrades |

Default output for experiment design:

| Claim | Experiment | Baseline/control | Metric | Expected evidence | Risk |
| --- | --- | --- | --- | --- | --- |

## Baseline And Fairness Protocol

Baselines should be:

- Close to the proposed method's task and setting.
- Strong enough to convince a skeptical reviewer.
- Recent enough for the field, unless an older classic baseline remains standard.
- Reproduced or cited with transparent implementation conditions.

Fairness checks:

- Same data split, preprocessing, hardware condition, training budget, evaluation metric, and tuning budget where possible.
- No straw-man baseline.
- Explain unavailable baselines honestly instead of pretending they were unnecessary.

## Ablation, Robustness, And Failure Cases

Require ablation when the paper claims a module or design choice matters.

Robustness tests may include:

- Noise, missing values, sensor drift, load variation, domain shift, weather/environment changes, hardware tolerance, rare classes, small samples, perturbations, and parameter sensitivity.

Failure-case reporting should explain:

- What fails.
- Under what condition.
- Why the result matters.
- How it bounds the contribution.

## Figures, Tables, Formulas

Figures and tables must support the argument, not decorate the paper.

Checklist:

- Caption states object, condition, metric, and takeaway.
- Units are present and consistent.
- Metric direction is clear: higher is better, lower is better, or target is closer.
- Decimal precision is consistent and justified.
- Figure/table number matches the text.
- Statistical markers, confidence intervals, repeated-run variation, or error bars are used when appropriate.
- Tables use clean academic formatting; LaTeX `booktabs` style is preferred when available.
- Formula variables are defined near first use and use consistent notation.

If a figure is central, map it to the claim it supports.

## Abstract, Introduction, And Conclusion For EI

Abstract:

- Problem and bottleneck.
- Proposed method/system.
- Experimental setup or evaluation setting.
- Key result if available.
- Bounded contribution.

Introduction:

- Engineering context and practical stakes.
- Close work and unresolved bottleneck.
- Research question or design objective.
- Contribution bullets tied to evidence, not slogans.

Conclusion:

- Answer what the study demonstrated.
- State the engineering value and limitation.
- Avoid adding new evidence, new references, or broader claims than the experiments support.

## Submission Check

Before submission or pre-submission review, verify:

- Target EI journal/conference author instructions, template, length, abstract word limit, keyword count, figure rules, reference style, ethics/data/code policy.
- Title and keywords match the engineering topic and indexing language.
- Abstract length and structure match the venue.
- References are real, traceable, formatted, and current enough for the field.
- Figures are legible in grayscale and final PDF size.
- Units, symbols, equations, metrics, and abbreviations are consistent.
- Data/code/ethics/funding/conflict-of-interest statements are included when required.
- The final text has passed the reviewer-author acceptance loop.

Do not claim EI indexing, acceptance probability, journal rank, or current submission rules without checking current official sources.
