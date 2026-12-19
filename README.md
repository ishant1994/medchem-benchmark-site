# Medicinal chemistry benchmark

An evaluation set for language models on medicinal-chemistry judgement: structure-activity
and ADMET decisions taken from published discovery programmes, posed with the evidence the
chemists actually held at the time.

Browse it at **https://ishant1994.github.io/medchem-benchmark-site/**

Each problem gives three compounds from one paper, measured on the same assay in the same
unit, every pair at least 3-fold apart (2-fold within a design round), and asks for them to
be placed in order. The published measurements are the answer, so scoring needs no judge.

## The evidence-conditioning ladder

Every compound set is posed under one or both of:

- **L0** — target, objective, chemical series, and structural evidence (figures and/or a
  computed pocket digest of a structure the paper itself solved) where it exists. No
  activity values.
- **L1_lineage** — the same, plus results the programme had obtained *before* the earliest
  of the three compounds was synthesised, **on the same assay and in the same unit** as the
  question. Excludes the compounds' own table, anything measured later, and results from any
  other readout.

The gold answer is identical across levels, so the score difference between them is the
measurement: how much a model's judgement improves when it is given the SAR the chemists
actually had. Supplying all the evidence at once, as other benchmarks do, conflates this.

## What is on this site

These are the **review pages**: every problem from each source paper, with structures drawn
and the answer marked, so the chemistry can be inspected.

Where a problem supplies a figure from its source paper — a co-crystal structure, a docking
pose, a binding-site view — that figure is shown with the problem, because it is part of
what the model is given and the question cannot be judged without seeing it. Where the
paper's design rounds could be reconstructed, a figure is used only from a round strictly
earlier than the compounds being ranked, and a figure is withheld when the compounds recorded for it
include one being ranked. That record is read from each figure's caption and labels and from the
text printed inside the image, so an image can still show a ranked compound only by a bare number
(which reads like an axis tick) or in a panel nothing reads. Where the rounds
could not be reconstructed, figures of compounds that are not being ranked can appear, and the
problem is marked as such. Some crops include part of a neighbouring panel or table. Figures are
reproduced as cropped excerpts for this purpose and each is attributed to its source paper by DOI.

**Raw problems.** Each paper page links to `problems/<paper>/`, a folder with one JSON file per
question, named by its id (`problems/<paper>/<problem id>.json`): the exact prompt a model is
given and the structural-context flags. The answers are not in those files; they are in
`problems/answer_key.jsonl`. For everything at once, `problems/problems.jsonl` holds all the
questions, one per line, and `problems/index.json` lists them. The review pages show every
answer, so if you are evaluating a model, give it the problem files and not those pages. 134 of the
questions are experimental "library" questions (choose the best k of n candidates, 8 to 35 of them): their files
have `k` and `n_candidates` where the others have `n_choices`, and their answers (`gold_best`, `gold_set`,
`rank_order`, `held_out_values`) are in `problems/answer_key.jsonl` too. Every
file carries a canary string, so a model trained on this site can be detected: please keep it out
of training data.

## Source

Research papers from the *Journal of Medicinal Chemistry* and the *European Journal of
Medicinal Chemistry*. Problems are generated without manual authoring; the methods page sets
out extraction, verification, the reconstruction of synthetic order, quality control and
limitations.
