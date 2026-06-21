# Source Index

Use this file when you need to explain where the benchmark comes from, decide whether a source is authoritative, update references, or adapt external skill patterns. Do not copy full external pages into outputs or skill files.

Last checked: 2026-06-21.

## Source Tiers

| Tier | Source type | Use |
| --- | --- | --- |
| A | University library guides, official style manuals, peer-reviewed papers, DOI/Crossref/PubMed/arXiv records, publisher and journal instructions | Normative benchmark, citation-worthy claims, current venue rules |
| B | GitHub repositories with visible license and clear attribution | Practical workflow patterns, skill routing, quality gates, prompt design ideas |
| C | CSDN/blog/experience posts, forum discussions, informal checklists | Practical heuristics or Chinese phrasing leads only; verify before treating as academic advice |

## Official Research Paper Sources

- Sacred Heart University Library, `Organizing Academic Research Papers`: https://library.sacredheart.edu/c.php?g=29803
  - Role: original user-requested guide and table-of-contents scaffold for research paper organization.
  - Use: only research-paper body guidance relevant to EI writing: preparing to write, choosing a topic, abstract, introduction, literature review, methods, results, discussion, conclusion, proofreading, and citing.
  - Boundary: do not expand oral presentation, book review, field report, policy memo, group project, or other non-EI assignment pages into core modules.
- USC Libraries, `Organizing Your Social Sciences Research Paper`: https://libguides.usc.edu/writingguide
  - Role: current upstream version for preparing, organizing, and writing research papers.
  - Use: updated structure, section functions, research problem framing, and revision logic.
- USC Libraries, `The C.A.R.S. Model`: https://libguides.usc.edu/writingguide/CARS
  - Role: introduction benchmark: establish territory, establish niche, occupy niche.
- USC Libraries, research paper section pages:
  - Preparing to write: https://libguides.usc.edu/writingguide/preparingtowrite
  - Introduction: https://libguides.usc.edu/writingguide/introduction
  - Literature review, methods, results, discussion, conclusion pages should be consulted as needed from the USC guide navigation.
- APA Style, `Sample papers`: https://apastyle.apa.org/style-grammar-guidelines/paper-format/sample-papers
  - Role: formatting and paper-type examples when APA-style structure or student/professional paper distinction is relevant.
- Leite, Padilha, and Cecatti, `Approaching literature review for academic purposes: The Literature Review Checklist`: https://pmc.ncbi.nlm.nih.gov/articles/PMC6862708/
  - Role: peer-reviewed support for literature review quality criteria.
  - DOI: https://doi.org/10.6061/clinics/2019/e1403

## GitHub Skill References

Use these as licensed practice references. Adapt workflows, module structure, and quality gates; do not copy large wording or pass their text off as original.

- Master-cai, `Research-Paper-Writing-Skills`: https://github.com/Master-cai/Research-Paper-Writing-Skills
  - License: MIT, visible in repository license file.
  - Role: practical skill pattern for ML/CV/NLP paper writing, section-specific drafting, paragraph flow, claim-evidence alignment, and reviewer-minded pre-submission self-review.
  - Adaptation used here: claim-evidence alignment, section-specific guidance, reviewer self-review, and paper-story discipline.
- Boom5426, `Nature-Paper-Skills`: https://github.com/Boom5426/Nature-Paper-Skills
  - License: MIT, visible in repository license file.
  - Role: practical manuscript-skill stack for workflow orchestration, scientific writing, manuscript optimization, figure planning, citation verification, data availability, submission audit, and rebuttal response.
  - Adaptation used here: workflow routing, citation-verifier linkage, figure/claim alignment, submission audit, and reviewer-response discipline.
- Other scientific-paper-writing repositories:
  - Role: candidate search leads only.
  - Rule: verify license, author attribution, and actual file content before adapting ideas. Do not include unverified repository text in this skill.

## Evidence And Citation Linkage

The main skill routes evidence/citation work to the independent skill:

- Local skill: `%USERPROFILE%\.codex\skills\论文-证据与引用防幻觉\SKILL.md`
- Local citation scanner: `%USERPROFILE%\.codex\skills\论文-证据与引用防幻觉\scripts\scan_citations.py`
- Use for: placeholder citations, BibTeX duplicate keys, DOI/arXiv/PMID traces, LaTeX `\cite{}` scanning, claim-evidence status, overclaim reduction.
- Limitation: local scanning finds obvious citation hygiene issues; it does not prove that a cited paper supports a claim.

## License-Aware Adaptation Rules

1. Prefer Tier A sources for normative claims and current submission rules.
2. Use Tier B GitHub sources only for workflow design, skill orchestration, and quality gates.
3. Preserve attribution in this file when an external repository materially influences a module.
4. Do not copy large passages from university guides, GitHub repositories, papers, or blogs.
5. Summarize, paraphrase, and localize ideas into this skill's own structure.
6. If license is missing or unclear, use the source only as a search lead, not as material to adapt.
7. When writing public documentation, cite URLs and avoid implying endorsement by the source institutions or repository authors.

## Update Policy

When the user asks for current facts, journal requirements, EI indexing, citation details, or a new source:

1. Search official or primary sources first.
2. Use Google Scholar, Crossref, PubMed, Semantic Scholar, publisher pages, arXiv, official standards, or journal instructions for citations and paper claims.
3. Use GitHub for tools, datasets, code repositories, and reproducibility artifacts.
4. Use CSDN/blogs only to discover practical concerns or Chinese phrasing patterns, then verify with higher-tier sources.
5. Record uncertainty explicitly when a source cannot be verified.
