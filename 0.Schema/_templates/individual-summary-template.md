---
title: "{{Author Year - Title}}"
authors:
  - "{{Author Name}}"
year: "{{YYYY}}"
type: summary
publisher: "{{Complete APA style reference}}"
source_pdf: "[[2.Raw/papers/{{Raw Filename}}.pdf]]"
converted_markdown: "[[3.Raw ingested/papers/{{Converted Stem}}]]"
source_word_count: "{{Exact or estimated word count, with basis}}"
main_summary_word_count: "{{Main Summary word count}}"
summary_ratio: "{{main_summary_word_count / source_word_count}}"
summary_status: draft
created: "{{date}}"
tags:
  - llm-wiki/individual-summary
aliases:
  - "{{Original Title}}"
  - "{{Author Year short label}}"
related_topics:
  - "[[{{Related topic page}}]]"
related_authors:
  - "[[{{Related author page}}]]"
related_concepts:
  - "[[{{Related concept page}}]]"
related_schools:
  - "[[{{Related school page}}]]"
related_propositions:
  - "[[{{Related proposition page}}]]"
related_arguments:
  - "[[{{Related argument page}}]]"
related_individual_summaries:
  - "[[{{Related individual summary note}}]]"
related_others:
  - "[[{{Related other note}}]]"
---
# {{Author Year - Title}}

**Raw source:** [[2.Raw/papers/{{Raw Filename}}.pdf|PDF]] · **Converted Markdown:** [[3.Raw ingested/papers/{{Converted Stem}}|Converted Markdown]]

<!-- v4 Individual Summary template (4.Wiki/individual summaries/). Use for papers, standalone chapters, preprints, short reports, and individual processed papers from multi-item collections. Drafting rules: `$paper-summary`; formal prose: `$formal-argument-writing`; Cross-Source Promotion Rule: `0.Schema/LLM Wiki Schema.md`. Keep strict 7-H2 order; use ### / #### for internal divisions; leave ## Assessment bare during ingestion. -->

## Abstract

{{Copy the author's original abstract verbatim if present (normalize line wrapping only); otherwise write a concise abstract covering topic, central problem, main thesis, dialectical route, and conclusion.}}
Source: {{pp. N-M.}}

## Main Summary

### {{Source section title}}

#### {{Source subsection title}}

{{Full section-by-section narrative summary in source order (mini-paper format; target ratio ~0.15, mandatory band 0.05-0.25). Source: pp. N-M.}}

## Relevant Literature

- {{Author Year, Title}} — {{One short sentence on substantive engagement (not mere citation).}} ([[4.Wiki/individual summaries/{{path-to-summary}}|Summary]]; [[3.Raw ingested/encyclopedia/{{path-to-entry}}|Encyclopedia]]; [[2.Raw/{{path/to/source.ext}}|Raw]])
<!-- Omit unavailable link targets from the parenthetical. -->

## Concepts

- **{{Concept}}** ([[{{Promoted Concept}}]] `C-NN`; uses [[{{Promoted Definition}}]] `D-NN`, pp. X–Y): {{One-sentence pure Formulation of a central non-truth-apt term, predicate, property, relation, capacity, or phenomenon (suggestive: usually 1–5 per paper; never truth-apt views, theories, or principles); omit parenthetical wiki links when single-source.}}

## Arguments

### {{Argument Title}} ([[{{Promoted Argument}}]] `ARG-NN`) *({{endorses|opponent argument; rejects N|reductio}}, pp. X–Y)*
1. {{Premise 1 (`CSOML-S5`).}} Source: p. N. ([[{{Promoted Proposition}}]] `P-NN`)
2. {{Bridging premise (`CSOML-S5`).}} (implicit)
3. Therefore, {{Conclusion (`CSOML-S5`).}} Source: p. N. ([[{{Promoted Proposition}}]] `P-NN`; from 1–2)
<!-- Select central arguments (suggestive: usually 1–3 per paper); omit parenthetical wiki links on single-source arguments/steps. -->

## Propositions

- **{{Unargued Claim Label}}** ([[{{Promoted Proposition}}]] `P-NN`, *{{endorses|rejects|conditional|discusses}}, pp. X–Y*): {{One-sentence pure CSOML-S5 Formulation for a central truth-apt claim not already appearing as a step in Arguments (suggestive: usually < 5 per paper); omit wiki link when single-source.}}

## Assessment
