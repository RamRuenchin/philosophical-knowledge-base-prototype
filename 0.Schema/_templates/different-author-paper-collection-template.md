---
title: "{{Editor Year - Collection Title}}"
authors:
  - "{{Editor or collection author name}}"
year: "{{YYYY}}"
type: summary
collection_authorship: "{{different-author|same-author}}"
publisher: "{{Complete APA style reference}}"
source_pdf: "[[2.Raw/collections of paper/{{Raw Filename}}.pdf]]"
converted_markdown: "[[3.Raw ingested/collections of paper/{{CollectionFolder}}/index]]"
source_word_count: "{{Exact or estimated word count for processed front matter and abstracted papers, with basis}}"
main_summary_word_count: "{{Collection navigation note Main Summary word count}}"
summary_ratio: "{{main_summary_word_count / source_word_count, or N/A with basis}}"
summary_status: draft
created: "{{date}}"
tags:
  - llm-wiki/individual-summary
aliases:
  - "{{Original Collection Title}}"
  - "{{Editor Year short label}}"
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
  - "[[4.Wiki/individual summaries/{{Item Author Year - Item Title}}]]"
related_others:
  - "[[{{Related other note}}]]"
---
# {{Editor Year - Collection Title}}

**Raw source:** [[2.Raw/collections of paper/{{Raw Filename}}.pdf|PDF]] · **Converted Markdown:** [[3.Raw ingested/collections of paper/{{CollectionFolder}}/index|Converted Markdown]]

<!-- v4 Paper Collection navigation template (4.Wiki/individual summaries/). Use for multi-item paper collections via `$paper-collection-summary`. Every non-front-matter paper receives its own standalone `individual-summary-template` note; copy returned front-matter summaries and standalone paper abstracts verbatim without revising substantive content. Keep strict 7-H2 order; leave ## Assessment bare during ingestion. -->

## Abstract

{{Concise collection scope, processed-item coverage, and editor/volume overview.}}
Source: {{pp. N-M.}}

## Main Summary

### Included Papers

- {{Front matter author(s)}}. "{{Front matter title}}." {{preface|introduction|foreword|editor overview}}. Source: {{pp. N-M.}}
- {{Paper author(s)}}. "{{Paper title}}." Full summary: [[4.Wiki/individual summaries/{{Item Author Year - Item Title}}]]. Source: {{pp. N-M.}}

### Full Front-Matter Summaries

#### {{Front Matter Author Year - Front Matter Title}}

##### Abstract
{{Copy the returned front-matter Abstract verbatim.}}
Source: {{pp. N-M.}}

##### Main Summary
{{Copy the returned front-matter Main Summary verbatim, adjusting heading levels only.}}

### Paper Abstracts and Links

#### {{Paper Author Year - Paper Title}}

Full summary: [[4.Wiki/individual summaries/{{Item Author Year - Item Title}}]]

{{Copy the standalone paper summary's `## Abstract` verbatim.}}
Source: {{pp. N-M.}}

## Relevant Literature

- {{Front-matter Author Year, Title}} — {{One short sentence on direct engagement; omit items covered only in standalone paper summaries.}} ([[4.Wiki/individual summaries/{{path-to-summary}}|Summary]]; [[3.Raw ingested/encyclopedia/{{path-to-entry}}|Encyclopedia]]; [[2.Raw/{{path/to/source.ext}}|Raw]])
<!-- Omit unavailable link targets from the parenthetical. -->

## Concepts

- **{{Front-Matter Concept}}** ([[{{Front-Matter Promoted Concept}}]] `C-NN`, pp. X–Y): {{One-sentence pure Formulation; omit items belonging only to standalone paper summaries.}}

## Arguments

### {{Front-Matter Argument}} ([[{{Front-Matter Promoted Argument}}]] `ARG-NN`) *({{endorses|opponent argument; rejects N|reductio}}, pp. X–Y)*
1. {{Premise 1 (`CSOML-S5`).}} Source: p. N. ([[{{Front-Matter Promoted Proposition}}]] `P-NN`)
2. Therefore, {{Conclusion (`CSOML-S5`).}} Source: p. M. (from 1)

## Propositions

- **{{Front-Matter Unargued Claim}}** ([[{{Front-Matter Promoted Proposition}}]] `P-NN`, *{{stance}}, pp. X–Y*): {{One-sentence pure CSOML-S5 Formulation for front-matter claims not already appearing as steps in Arguments.}}

## Assessment
