**English** | [简体中文](README.zh-CN.md)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25618045.svg)](https://doi.org/10.5281/zenodo.25618045)

# Generalization in Artificial Intelligence: Definition, Clarification, Criteria, and Boundaries

**Yugui Yu** (YYG Strategy Lab)

Twelfth paper of the [human-referential fitting theory](https://github.com/yuyuguilab/practice-fitting-theory) program. Nearly every claim about the capabilities of large models rests on the word “generalization”, which is used in three ways and has no accepted definition. This paper gives up the assumption, shared by the interpretation that takes generalization as a mark of intelligence and the interpretation that takes it as a risk, that generalization has a direction of its own, and asks what a generalization claim must declare:

- **Definition** — generalization is the relation by which a capacity predicate takes a value relative to a reference set, a relation among a system, a capacity predicate, a reference set, a reading method, and resource conditions. That the relation itself carries no evaluative direction is a stipulation, and it differs from the common usage in machine learning, where a model is said to generalize well.
- **Clarification** — a generalization claim has two coordinates: the range coordinate answers which kind of novelty is covered, and the evaluation coordinate what counts as better. The evaluation coordinate is divided into the behavioral evaluation function, which the system is actually optimized against, and the declared evaluation function, by which the claimant reads the system off. The goal the system learns can still depart from the behavioral evaluation function even when that function is not at fault. Intelligence is a capacity concept; the reading of intelligence is the aggregate of the readings of generalization under the declared evaluation function and its aggregation rule.
- **Criteria** — a generalization claim must carry eight declarations, and the step from a score to a capacity is an inference. The attainment threshold and the reading method must be declared, and these two requirements already have a legal form: the EU AI Act requires that the levels and metrics of accuracy of high-risk AI systems be declared in the instructions of use.
- **Boundaries** — the opposite end of generalization on the range coordinate is memorization, not hallucination. On the narrower interpretation taken here, hallucination is an inconsistency between an output and a source, the facts, or an instruction; it lies on the evaluation side. Its explanations fall by relation to generalization into six exhaustive classes, three of which are cases in which the fault does not lie in generalization. Misgeneralization and overgeneralization are negative evaluations of a particular generalization, not kinds of generalization.
- **Falsification clauses** — nine clauses and five tests that can be run now state the conditions under which the paper's claims, or their premises, fail.

## Build

```bash
tectonic paper_zh.tex   # Chinese edition (Fandol fonts fetched on first run)
tectonic paper.tex      # English edition
```

Requires [tectonic](https://tectonic-typesetting.dev/). The first run downloads the CTAN bundle over the network; later builds work offline with `tectonic --only-cached`.

## Contents

- `paper_zh.tex` / `paper_zh.pdf` — Chinese edition
- `paper.tex` / `paper.pdf` — English edition
- `references.bib` — bibliography of the Chinese edition (112 entries, numbered by first citation)
- `references_en.bib` — bibliography of the English edition (the same 112 entries; Chinese-language entries romanized, with English titles)

## Cite

Yugui Yu. *Generalization in Artificial Intelligence: Definition, Clarification, Criteria, and Boundaries*. Zenodo, v1.0.0. doi:[10.5281/zenodo.25618045](https://doi.org/10.5281/zenodo.25618045) (concept DOI; resolves to the latest version)

```bibtex
@article{yu2026generalization,
  author  = {Yugui Yu},
  title   = {Generalization in Artificial Intelligence: Definition, Clarification, Criteria, and Boundaries},
  journal = {Zenodo},
  year    = {2026},
  version = {v1.0.0},
  doi     = {10.5281/zenodo.25618045},
  url     = {https://doi.org/10.5281/zenodo.25618045}
}
```

## License

CC BY 4.0. Author: Yugui Yu (YYG Strategy Lab).
