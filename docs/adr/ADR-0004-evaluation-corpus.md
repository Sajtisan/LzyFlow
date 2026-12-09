# ADR-0004: Evaluation corpus and labeling protocol

**Status:** Accepted
**Date:** 2026-12-08
**Supersedes:** the open dataset decisions in technical-design §27 and
ai-research.md "Data and training discipline" (discipline rules remain)

## Context

Research performed 2026-12-08 found **no public corpus for personal file
organization with organizational ground truth**. Nearest assets:

- Email foldering corpora (Enron, ~200k messages with real human folder
  assignments; SRI/Avocado) — 20 years of literature on the placement task's
  nearest analog (Klimt & Yang 2004; Bekkerman et al. 2005; EmFore, CIKM 2023).
- HippoCamp (2026), a simulated personal-computer file benchmark — candidate
  source for realistic initial hierarchies, license to be checked.
- Bergman et al., *The Scale and Structure of Personal File Collections*
  (CHI 2019; 348 real collections) — measured folder-tree statistics usable
  to parameterize a constructed corpus.
- 2026 hobbyist organizers (HushFile, TidyMind, Sloth Sorter) all evaluate on
  self-made synthetic data — citable evidence that the benchmark gap is real.

## Decision

**Primary evaluation corpus: constructed (LzyFlow Corpus v1).**

- **Size:** 300–500 documents (before pair expansion), chosen to fit the
  40–60 h construction/labeling budget; external validity is covered by the
  Enron track below.
- **Sources:** public documents (open courseware, papers, manuals), EN + HU
  mixed. Jev-safe by construction: nothing private is ever sent off-machine.
- **Hierarchy shape:** parameterized on CHI 2019 measured statistics (tree
  depth/width, files-per-folder distributions) to defuse the "toy world"
  objection.
- **Ground truth by design:** each document's intended destination, group
  membership, and arrival step are fixed at construction; arrival sequences
  include quiet periods, cross-course confusers, gradual accumulation, and
  subdivision triggers.
- **Splits:** by course/topic, not by document; pairs/hard
  negatives/prototypes for `b3` training are derived only within partitions.
- **Human-rated labels:** name acceptability and group utility are rated by
  the author plus 2–3 peer raters against written rubrics; inter-rater
  agreement (e.g. Cohen's kappa) is reported.
- **Versioning:** item/group IDs, source relationships, snapshots, splits,
  sequence order, and annotation policy are versioned; the corpus is a
  releasable thesis artifact.

**Secondary sanity track: Enron-Bekkerman foldering.**

The placement components (b1, b2, b3; optionally b4_jev, since Enron is
public) run as message→folder prediction on the standard 7-user subset,
reported in one table. No grouping, naming, or filesystem behavior. Purpose:
external validity on a benchmark nobody in this project designed — the answer
to "was the corpus designed to flatter the system?"

## Consequences

- The corpus construction starts early (it gates the 2027-02-28 checkpoint in
  ADR-0001) and is the longest-lead-time workstream.
- HippoCamp license/contents check is a small follow-up task; using its
  profile trees is optional, not blocking.
- The thesis may claim: no public benchmark exists for this task; the
  released corpus with scripted arrival sequences is itself a contribution.
- The labeling rubrics (name acceptability, group utility) must be written and
  piloted before large-scale rating begins; rubric drafts are due with the
  corpus plan in January.
