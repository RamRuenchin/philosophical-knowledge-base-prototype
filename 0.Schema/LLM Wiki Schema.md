---
title: LLM Wiki Schema
tags:
  - llm-wiki/meta
  - llm-wiki/schema
created: 2026-06-02
updated: 2026-12-12
---
# LLM Wiki Schema

## Folder functions

- [[0.Schema/]] - stable descriptions of the knowledge base, including the folder schema, navigation index, and note templates; dynamic maintenance records belong in [[5.Maintanence/]].
- [[0.Schema/_templates/]] - reusable v4 note templates for source summaries, concepts, schools, propositions, arguments, topics, and authors.
- [[1.Inbox/]] - staging area for newly added or skipped source materials before classification.
- [[1.Inbox/inbox skipped/]] - holding area for duplicate raw materials, unrequested source bundles, unnamed paper collections awaiting explicit item selection, and skipped inbox items.
- [[2.Raw/]] - original or minimally renamed source materials.
- [[2.Raw/papers/]] - academic papers, articles, preprints, dissertations, and theses.
- [[2.Raw/collections of paper/]] - curated bundles or collections containing multiple academic papers kept together as a source set.
- [[2.Raw/books/]] - books, monographs, edited volumes, chapters, and long-form texts.
- [[2.Raw/classics/]] - philosophical classics: works that receive extensive scholarly interpretation where interpreting the text itself has become an academic question.
- [[2.Raw/raw encyclopedia and research/]] - original non-Markdown encyclopedia/reference and AI deep research files.
- [[2.Raw/others/]] - uncertain or miscellaneous raw material.
- [[3.Raw ingested/]] - source-level ingested Markdown derived from raw sources.
- [[3.Raw ingested/papers/]] - faithful Markdown conversions of papers, articles, preprints, dissertations, theses, and similar article-length sources.
- [[3.Raw ingested/collections of paper/]] - faithful Markdown conversions of multi-paper collections, including complete transcriptions and validated contribution divisions.
- [[3.Raw ingested/books/]] - faithful Markdown conversions of books, monographs, edited volumes, chapters, and other long-form sources.
- [[3.Raw ingested/classics/]] - faithful Markdown conversions of canonical philosophical classics.
- [[3.Raw ingested/encyclopedia/]] - source-derived Markdown conversions of encyclopedia and reference entries.
- [[3.Raw ingested/ai deep research/]] - source-derived Markdown conversions of AI deep research reports and source packs.
- [[4.Wiki/]] - AI-generated source summaries and reusable v4 formal knowledge base.
- [[4.Wiki/individual summaries/]] - structured 7-H2 AI summaries (linking both `2.Raw/` and `3.Raw ingested/`) for individual papers, standalone chapters, preprints, short reports, books, and collection navigation notes, plus the permanent home for single-source concepts, propositions, and arguments. Every multi-item paper collection also has one normal individual summary for each non-front-matter item.
- [[4.Wiki/concepts/]] (`C-NN`) - cross-source or partition-anchoring sub-propositional terms and predicates (non-truth-apt); contested concepts anchor competing `D-NN` sharpening definitions.
- [[4.Wiki/schools/]] (`S-NN`) - non-truth-apt broad philosophical research programs, methodologies, and camps evaluated as flourishing vs. strained (outside SAT).
- [[4.Wiki/propositions/]] (`P-NN` / `D-NN`) - truth-apt claims (`definition`, `thesis`, `theory`, `case-setup`, `case-verdict`, `bridge`), including concept-induced and direct-list umbrella propositions and symmetric pairwise `incompatible_with` relations.
- [[4.Wiki/arguments/]] (`ARG-NN`) - cross-source substantive arguments pairing a strictly minimal directionless logical tautology (`inconsistent_literals` in YAML) with `CSOML-S5` reconstruction and dialectical usage.
- [[4.Wiki/topics/]] (`T-NN`) - picture-based erotetic problem spaces and dialectical maps pairing a 2D hybrid layered dialectical web PNG in `4.Wiki/topics/_media/` with research questions, round-by-round dialectical mapping, and camp/school breakdowns.
- [[4.Wiki/authors/]] (`A-NN`) - author provenance, categorical synchronic attitudes (`endorses`, `rejects`, `invokes_arguments` in YAML), and non-categorical attitudes under body `## Other Attitudes`.
- [[5.Maintanence/]] - dynamic maintenance records, update logs, knowledge-base review records, source-needs registers, and development directions.
- [[5.Maintanence/log/]] - dated daily maintenance and update logs; [[5.Maintanence/log/log|log]] is the folder index note.
- [[5.Maintanence/review report/]] - philosophical knowledge-base review reports and related quality reports.
- [[6.Outputs/]] - AI-generated research results and deliverables.
- [[6.Outputs/short answers/]] - AI-generated answers to the user's questions.
- [[6.Outputs/research reports/]] - literature analyses, comparative syntheses, research reports, and exploratory research memos.
- [[6.Outputs/papers/]] - standalone AI-written papers and competition submissions, each in its own `<Paper Short Title>/` subfolder alongside any companion methodology or debate reports.
- [[6.Outputs/personal feedback/]] - evaluations, commentaries, proofreading, draft sections, and manuscript-tied debate reports on the user's own manuscripts in [[8.Personal/]] (grouped in `<Manuscript>/` subfolders when multiple files target the same manuscript).
- [[6.Outputs/debates/]] - standalone `$philosophy-debate-workflow` reports not tied to a specific paper or personal manuscript.
- [[6.Outputs/dialectical findings/]] - formal or technical dialectical findings and counterexamples.
- [[7.Projects/]] - temporary project-specific assemblies of mixed notes, reading sets, working indexes, drafts, and source-summary-like materials; not part of the core reusable wiki or source-ingest pipeline unless explicitly brought into scope.
- [[8.Personal/]] - the user's own writings.

Legacy `4.Wiki/theories/` and `4.Wiki/thought experiments/` notes are governed only by `maintain-knowledge-base/references/legacy-compatibility.md`.

## v4 Wiki Contracts

- **ID prefixes** (zero-padded `>= 2` digits, globally unique across `4.Wiki/`, always included in `aliases`): `C-NN` (`concepts/`), `S-NN` (`schools/`), `D-NN` (`propositions/`, `kind: definition`), `P-NN` (`propositions/`, `thesis` / `theory` / `case-setup` / `case-verdict` / `bridge`), `ARG-NN` (`arguments/`), `T-NN` (`topics/`), `A-NN` (`authors/`).
- **YAML reference types:** Use canonical IDs (`C-01`, `S-01`, `P-01`, `D-01`, `ARG-01`) in ID-typed fields (`interpretations`, `conjuncts`, `incompatible_with`, `inconsistent_literals`, `answers`, `endorses`, `rejects`, `invokes_arguments`, `core_concepts`, `core_propositions`, `core_arguments`, and `schools` on `topics/`). Use quoted wikilinks (`"[[Note Stem]]"`) in link-typed fields (`defines`, `constituted_by`, `schools` on `propositions/`, `sources`, and summary `source_pdf` / `converted_markdown` / `related_*`).
- **Cross-Source Promotion Rule:** Keep single-source concepts, propositions, and arguments inside their Individual Summary (`4.Wiki/individual summaries/<Title>.md`) unless they either (a) bridge `>= 2` sources, or (b) complete a cross-source Concept sharpening partition (`D-NN`) or a cross-source umbrella Proposition sharpening partition (`P-NN`, concept-induced or direct). If work B discusses a concept, argument, or proposition from work A that was omitted from A's initial summary, it still counts as bridging `>= 2` sources (promotable with both A and B in `sources`) and must be back-populated into the matching section of A's summary (`## Concepts`, `## Arguments`, or `## Propositions`, verified against A's summary or `3.Raw ingested/`).
- **Body H2 contracts** (all internal subsections use `###`; leave `## Assessment` bare/empty during ingestion and rebuilding; canonical skeletons live in [[0.Schema/_templates/]]):
  - `concepts/` and `arguments/`: `Formulation` → `[Explanation]` → `Usage in Literature` → `Assessment`.
  - `propositions/`: `Formulation` (single `CSOML-S5` sentence) → `[Explanation]` → `[Inferential Relations]` (strictly 1-to-1 proposition-to-proposition inferential relations; never sharpenings or multi-proposition arguments) → `Usage in Literature` → `Assessment`.
  - `schools/`: `Guiding Idea` → `Core Apparatus` → `Development Across Literature` → `Assessment`.
  - `topics/`: `Picture` (2D hybrid layered dialectical web PNG in `4.Wiki/topics/_media/`, no Mermaid) → `Central Question` → `Dialectical Map` → `Camps and Schools` → `Assessment`.
  - `authors/`: summary paragraph → `Other Attitudes` (categorical commitments in YAML `endorses`/`rejects`/`invokes_arguments`; non-categorical attitudes in body `## Other Attitudes`; never `finds_plausible`).
  - `individual summaries/`: `Abstract` → `Main Summary` → `Relevant Literature` → `Concepts` → `Arguments` → `Propositions` → `Assessment`, with dual provenance links (`source_pdf` and `converted_markdown`) in YAML and directly beneath `# <Title>`. Full formulations and `$formal-argument-writing` `CSOML-S5` derivations appear in the summary, attaching `([[Wiki Note]] ID)` links when cross-source; `Propositions` holds only claims not already appearing as steps in `Arguments`.
- **SAT boundary:** `propositions/` (`P-NN`/`D-NN`), `arguments/` (`ARG-NN`), and categorical author `endorses`/`rejects` compile into Hard CNF; `schools/` (`S-NN`), `schools:` links, `plausibility`, and `## Other Attitudes` remain outside Hard CNF.

## Source ingest authority

- `$philosophy-update` owns inbox intake, duplicate and skip decisions, raw routing, source-worker dispatch, wiki merge, validation, and index/log reconciliation.
- `$literature-to-markdown` is the sole conversion authority. Every in-scope non-skipped source is converted once before downstream processing; publishable converted Markdown belongs under [[3.Raw ingested/]] in the source-kind subfolder, while manifests, reports, caches, and other control artifacts remain under `/home/ramruenchin/Documents/Codex/<task-start-date>/<task-folder>/work/`.
- Academic source workers pass converted Markdown and its manifest to `$paper-summary`, `$book-summary`, or `$paper-collection-summary` (or `$academic-summary-router` when explicitly invoked), writing final source summaries under [[4.Wiki/individual summaries/]]; academic summary skills do not independently extract, render, OCR, or read raw sources during update runs.
- Encyclopedia and AI deep-research workers pass the same conversion artifacts to `$obsidian-reference-cleaner`, which adds vault frontmatter and Obsidian structure without reconverting or summarizing the source.
- Classics are archived under [[2.Raw/classics/]] and converted, but `$philosophy-update` does not summarize them or create wiki candidates from them.
