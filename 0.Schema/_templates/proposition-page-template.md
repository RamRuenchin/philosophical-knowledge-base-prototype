---
id: P-NN
type: proposition
kind: "{{thesis|definition|theory|case-setup|case-verdict|bridge}}"
title: "{{Proposition Title}}"
aliases:
  - P-NN
status_kind: "{{sharpened|umbrella}}"
defines: "[[{{Concept Name}}]]"
constituted_by:
  - "[[{{Concept Name}}]]"
interpretations:
  D-01: P-02
  D-02: P-03
conjuncts:
  - P-11
  - P-12
incompatible_with:
  - P-XX
schools:
  - "[[{{School Name}}]]"
plausibility: unassessed
sources:
  - "[[{{Source Summary}}]]"
---
<!-- v4 Proposition template (4.Wiki/propositions/).
- id: use D-NN iff kind: definition (with status_kind: sharpened and required defines); use P-NN otherwise.
- constituted_by: list of Concept wikilinks (may be [] for domain-general claims or direct list-style umbrellas).
- interpretations: required iff status_kind: umbrella; omit on sharpened propositions. Supports EITHER concept-induced dict ({ D-01: P-02, "D-01 & D-03": P-10 }) OR direct proposition-level list ([P-41, P-42], >= 2 distinct valid IDs, no self-reference).
- conjuncts: optional on kind: theory (>= 2 acyclic Proposition IDs); omit otherwise.
- incompatible_with: optional list of Proposition IDs for direct symmetric pairwise contradictories; omit if none.
- schools: optional list of School wikilinks (outside SAT); omit if none.
- plausibility: high | medium | low | contested | unassessed.
- Allowed H2 sequence: Formulation -> [Explanation] -> [Inferential Relations] -> Usage in Literature -> Assessment. Use ### for internal subsections; leave ## Assessment bare during ingestion/rebuilding. -->
# {{Proposition Title}} (`P-NN`)

## Formulation
{{Single canonical CSOML-S5 controlled-natural-language sentence per `$formal-argument-writing` (`Both ... and ...`, `If ..., then ...`, `Either ... or ..., inclusively`, `It is not the case that ...`, `Possibly, ...`, `Necessarily, ...`, `Every F is G`). No `◇S:`, `S □-> V:`, or `**Formal statement:**` prefixes, commentary, or lists.}}

## Explanation
<!-- Optional: omit only when a short 1-sentence Formulation is completely self-explanatory. Plain-language gist understandable without reading any other note. -->
{{Accessible plain-language gist unpacking jargon, acronyms, or case details.}}

<!-- Include on kind: definition only:
**Defines:** [[{{Concept Name}}]] (`C-NN`)
-->

<!-- Include on status_kind: umbrella only:
### Disambiguation Sharpenings
- Under `D-01` ([[{{Definition 1}}]]): reduces to `P-02` ([[{{Sharpened Proposition 1}}]]).
- Under `D-02` ([[{{Definition 2}}]]): reduces to `P-03` ([[{{Sharpened Proposition 2}}]]).
-->

## Inferential Relations
<!-- Optional: OMIT completely when no genuine 1-to-1 inferential relations exist. Strictly 1-to-1 proposition-to-proposition relations only (theory conjuncts, direct 1-to-1 incompatibilities, 1-to-1 non-deductive evidential/heuristic support). NEVER list sharpenings/disambiguations (use ## Explanation) or multi-proposition arguments (use ## Usage in Literature). -->
- {{Direct 1-to-1 relation, e.g., Direct structural unpacking (conjuncts): entails `P-11` ([[{{Conjunct 1}}]]) and `P-12` ([[{{Conjunct 2}}]]).}}

## Usage in Literature
{{Sourced dialectical prose reporting who endorses, rejects, refines, or contests this claim, citing [[{{Source Summary}}]].}}

### Participating Arguments
- [[{{Argument Title}}]] (`ARG-NN`, {{asserted|negated}})

## Assessment
