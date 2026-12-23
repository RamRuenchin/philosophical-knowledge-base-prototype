---
title: "{{Author Year - Book Title}}"
authors:
  - "{{Author Name}}"
year: "{{YYYY}}"
type: summary
publisher: "{{Complete APA style reference}}"
source_pdf: "[[2.Raw/books/{{Raw Filename}}.pdf]]"
converted_markdown: "[[3.Raw ingested/books/{{BookFolder}}/index]]"
source_word_count: "{{Exact or estimated substantive source-division word count, with basis}}"
main_summary_word_count: "{{Combined Main Summary word count across substantive divisions}}"
summary_ratio: "{{main_summary_word_count / source_word_count}}"
summary_status: draft
created: "{{date}}"
tags:
  - llm-wiki/individual-summary
aliases:
  - "{{Original Book Title}}"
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
# {{Author Year - Book Title}}

**Raw source:** [[2.Raw/books/{{Raw Filename}}.pdf|PDF]] · **Converted Markdown:** [[3.Raw ingested/books/{{BookFolder}}/index|Converted Markdown]]

<!-- v4 Book Summary template (4.Wiki/individual summaries/). Use for books, monographs, dissertations, theses, lecture series, and long reports. Build incrementally one division at a time via `$book-summary` from `$literature-to-markdown` manifests; structural-only divisions (e.g., Part title pages) stay bare `###` headings. Formal prose: `$formal-argument-writing`; Cross-Source Promotion Rule: `0.Schema/LLM Wiki Schema.md`. Keep strict 7-H2 order; leave ## Assessment bare during ingestion. -->

## Abstract

{{State the book's topic, central problem, main thesis, dialectical route, division-level architecture, and conclusion.}}
Source: {{pp. N-M.}}

## Main Summary

### {{Substantive source division title}}

{{Optional brief division-role paragraph if needed before subsections. Source: pp. N-M.}}

#### {{Source subsection title}}

{{Summarize internal subsections in source order (target local/cumulative ratio band 0.07-0.15; mandatory local band 0.05-0.25). Source: pp. N-M.}}

### {{Structural-only part heading}}

### {{Next substantive source division title}}

{{Optional brief division-role paragraph if needed before subsections. Source: pp. N-M.}}

#### {{Source subsection title}}

{{Continue in source order. Source: pp. N-M.}}

## Relevant Literature

- {{Author Year, Title}} — {{One short sentence on substantive engagement (not mere citation).}} ([[4.Wiki/individual summaries/{{path-to-summary}}|Summary]]; [[3.Raw ingested/encyclopedia/{{path-to-entry}}|Encyclopedia]]; [[2.Raw/{{path/to/source.ext}}|Raw]])
<!-- Omit unavailable link targets from the parenthetical. -->

## Concepts

- **{{Concept}}** ([[{{Promoted Concept}}]] `C-NN`; uses [[{{Promoted Definition}}]] `D-NN`, Ch. X, p. N): {{One-sentence pure Formulation of a central non-truth-apt term, predicate, property, relation, capacity, or phenomenon (suggestive: usually 1–5 per chapter; never truth-apt views, theories, or principles); omit wiki links when single-source.}}

## Arguments

### {{Argument Title}} ([[{{Promoted Argument}}]] `ARG-NN`) *({{endorses|opponent argument; rejects N|reductio}}, Ch. X, pp. N–M)*
1. {{Premise 1 (`CSOML-S5`).}} Source: p. N. ([[{{Promoted Proposition}}]] `P-NN`)
2. {{Bridging premise (`CSOML-S5`).}} (implicit)
3. Therefore, {{Conclusion (`CSOML-S5`).}} Source: p. M. ([[{{Promoted Proposition}}]] `P-NN`; from 1–2)
<!-- Select central arguments per substantive chapter (suggestive: usually 1–3 per chapter). -->

## Propositions

- **{{Unargued Claim Label}}** ([[{{Promoted Proposition}}]] `P-NN`, *{{endorses|rejects|conditional|discusses}}, Ch. X, pp. N–M*): {{One-sentence pure CSOML-S5 Formulation for a central truth-apt claim not already appearing as a step in Arguments (suggestive: usually < 5 per chapter); omit wiki link when single-source.}}

## Assessment
