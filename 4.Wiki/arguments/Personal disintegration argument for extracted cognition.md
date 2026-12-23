---
schema_version: 4
id: ARG-62
type: argument
title: "Personal disintegration argument for extracted cognition"
aliases:
  - ARG-62
  - "personal-disintegration argument"
  - "three-criteria argument for extracted cognition"
clause_type: inconsistent_set
inconsistent_literals:
  - P-298
  - P-299
  - P-300
  - ~P-301
topic: T-10
sources:
  - "[[Loock 2025 - The Extracted Mind]]"
  - "[[Clark and Chalmers 1995 - The Extended Mind]]"
  - "[[Naeem-Hauser-2024-Should We Discourage AI Extension Epistemic Responsibility and AI]]"
created: '2026-08-11'
---
# Personal disintegration argument for extracted cognition (`ARG-62`)

## Formulation
- **Inconsistent literal set:** `¬(P-298 ∧ P-299 ∧ P-300 ∧ ¬P-301)`

- **Asserted (`P-298`):** [[Anna AI-Assistant Widened-System and Personal-Disintegration Case]] — (Anna’s AI-mediated cognitive system comprises an agent and an external tool and meets the causal-coupling, cognitive-system, and centralization criteria for a centralized widened cognitive system) ∧ (((the external tool in Anna’s AI-mediated cognitive system takes over the decisional power of the agent in Anna’s AI-mediated cognitive system) ∧ ¬(the agent in Anna’s AI-mediated cognitive system has causal control over the productive means of the external tool in Anna’s AI-mediated cognitive system)) ∧ ¬(the agent in Anna’s AI-mediated cognitive system has epistemic access to the productive means of the external tool in Anna’s AI-mediated cognitive system)).
- **Asserted (`P-299`):** [[Loss of Decisional Power, Causal Control, and Epistemic Access Constitutes Personal Disintegration]] — ∀x (((x comprises an agent and an external tool and meets the causal-coupling, cognitive-system, and centralization criteria for a centralized widened cognitive system) ∧ (((the external tool in x takes over the decisional power of the agent in x) ∧ ¬(the agent in x has causal control over the productive means of the external tool in x)) ∧ ¬(the agent in x has epistemic access to the productive means of the external tool in x))) → (the external tool in x is personally disintegrated with respect to the agent’s cognitive system in x)).
- **Asserted (`P-300`):** [[Personal-Integration Criterion Distinguishes Extracted From Extended Cognition]] — ∀x (((x comprises an agent and an external tool and meets the causal-coupling, cognitive-system, and centralization criteria for a centralized widened cognitive system) ∧ (the external tool in x is personally disintegrated with respect to the agent’s cognitive system in x)) → (x is better classified as extracted cognition rather than extended cognition)).
- **Negated (`~P-301`):** [[Anna's AI-Mediated Cognitive System Is Better Classified as Extracted Cognition]] — Anna’s AI-mediated cognitive system is better classified as extracted cognition rather than extended cognition.

## Explanation
In Loock’s strengthened Anna case, the tool can remain tightly coupled, cognitively useful and reliably accessible even when it takes over the choice and execution of tactics. Giving a prompt or catching a bad output does not by itself restore control over how the task is done. The argument adds a personal-integration criterion to classify that case; it does not infer that the user does no thinking or that no extended system exists ([[Loock 2025 - The Extracted Mind|Loock 2025]], PDF pp. 10–14).

## Usage in Literature

### Classical Argument
[[Loock, Louis]] (`A-91`; [[Loock 2025 - The Extracted Mind]], PDF pp. 10–14) argues from Anna's AI practice against three-stage extensionist sufficiency (`P-302`) to classify a version of Anna’s system that meets those criteria as extracted cognition. Loock allows that Anna’s system can meet the first three stages but does not require every version of the example to do so:

1. (Anna’s AI-mediated cognitive system comprises an agent and an external tool and meets the causal-coupling, cognitive-system, and centralization criteria for a centralized widened cognitive system) ∧ (((the external tool in Anna’s AI-mediated cognitive system takes over the decisional power of the agent in Anna’s AI-mediated cognitive system) ∧ ¬(the agent in Anna’s AI-mediated cognitive system has causal control over the productive means of the external tool in Anna’s AI-mediated cognitive system)) ∧ ¬(the agent in Anna’s AI-mediated cognitive system has epistemic access to the productive means of the external tool in Anna’s AI-mediated cognitive system)). Source: PDF pp. 11–14.
2. ∀x (((x comprises an agent and an external tool and meets the causal-coupling, cognitive-system, and centralization criteria for a centralized widened cognitive system) ∧ (((the external tool in x takes over the decisional power of the agent in x) ∧ ¬(the agent in x has causal control over the productive means of the external tool in x)) ∧ ¬(the agent in x has epistemic access to the productive means of the external tool in x))) → (the external tool in x is personally disintegrated with respect to the agent’s cognitive system in x)). Source: PDF pp. 13–14.
3. ∀x (((x comprises an agent and an external tool and meets the causal-coupling, cognitive-system, and centralization criteria for a centralized widened cognitive system) ∧ (the external tool in x is personally disintegrated with respect to the agent’s cognitive system in x)) → (x is better classified as extracted cognition rather than extended cognition)). Source: PDF pp. 13–14.
4. ((Anna’s AI-mediated cognitive system comprises an agent and an external tool and meets the causal-coupling, cognitive-system, and centralization criteria for a centralized widened cognitive system) ∧ (((the external tool in Anna’s AI-mediated cognitive system takes over the decisional power of the agent in Anna’s AI-mediated cognitive system) ∧ ¬(the agent in Anna’s AI-mediated cognitive system has causal control over the productive means of the external tool in Anna’s AI-mediated cognitive system)) ∧ ¬(the agent in Anna’s AI-mediated cognitive system has epistemic access to the productive means of the external tool in Anna’s AI-mediated cognitive system))) → (the external tool in Anna’s AI-mediated cognitive system is personally disintegrated with respect to the agent’s cognitive system in Anna’s AI-mediated cognitive system). (from 2)
5. The external tool in Anna’s AI-mediated cognitive system is personally disintegrated with respect to the agent’s cognitive system in Anna’s AI-mediated cognitive system. (from 1, 4)
6. ((Anna’s AI-mediated cognitive system comprises an agent and an external tool and meets the causal-coupling, cognitive-system, and centralization criteria for a centralized widened cognitive system) ∧ (the external tool in Anna’s AI-mediated cognitive system is personally disintegrated with respect to the agent’s cognitive system in Anna’s AI-mediated cognitive system)) → (Anna’s AI-mediated cognitive system is better classified as extracted cognition rather than extended cognition). (from 3)
7. Therefore, Anna’s AI-mediated cognitive system is better classified as extracted cognition rather than extended cognition. Source: PDF pp. 13–14. (from 1, 5, 6)

### Premise Rejections and Replies
- **Defending earlier-stage sufficiency:** Reliable availability and trust help explain why Otto’s notebook qualifies in the standing-belief case. The full three-stage hierarchy is Loock’s reconstruction, not a condition asserted by Clark and Chalmers. A version of Anna can pass the earlier stages without preserving access to production, which motivates but does not independently prove the fourth criterion ([[Clark and Chalmers 1995 - The Extended Mind|Clark and Chalmers 1995]], preprint PDF pp. 12–18; [[Loock 2025 - The Extracted Mind|Loock 2025]], PDF pp. 10–14).
- **Continuum and metacognitive-skill pressures (qualifying `P-300` and `P-301`):** Critics may object that human–tool interactions lie on a continuum or that offloading fosters metacognitive management skills; Loock replies that continuum-level interactions do not preclude classifying an individual's overall cognitive pattern and that metacognitive tradeoffs must be assessed case by case without negating local skill blocking or entailing inevitable decline (`P-321`) ([[Loock 2025 - The Extracted Mind]], PDF pp. 15–16, 19–20).
- **Epistemic-integration contrast:** Naeem and Hauser distinguish opacity of how a tool works from phenomenal transparency during routine use. They argue that a reliable AI-involving process may respond appropriately to some malfunctions without the user understanding the internal mechanics; failure can also return the tool to attention. This distinguishes responsible belief from credulous reliance but does not establish user control over the productive means or preservation of a skill. Loock is not thereby committed to treating every epistemically integrated process as personally integrated ([[Naeem-Hauser-2024-Should We Discourage AI Extension Epistemic Responsibility and AI|Naeem and Hauser 2024]], PDF pp. 5–10, 14–15; [[Loock 2025 - The Extracted Mind|Loock 2025]], PDF pp. 13–16).

### Topic and Sources
- Topic: [[Can AI extend cognition without extracting agency]] (`T-10`)
- Sources: [[Loock 2025 - The Extracted Mind]], [[Clark and Chalmers 1995 - The Extended Mind]], [[Naeem-Hauser-2024-Should We Discourage AI Extension Epistemic Responsibility and AI]]

## Assessment

**AI assessment (2026-11-11):**

### Current assessment

- Status: source-backed
- Strengths:
  - Explains why systemic success and strong coupling need not preserve individual cognitive agency.
    Source: [[4.Wiki/individual summaries/Loock 2025 - The Extracted Mind]], PDF pp. 8–9, 13–14.
  - Supplies three separable dimensions for comparing human–tool relations.
    Source: [[4.Wiki/individual summaries/Loock 2025 - The Extracted Mind]], PDF pp. 13–14.
- Weaknesses:
  - The source does not yet operationalize thresholds for sufficient decisional power, causal control, or epistemic access.
    Source: [[4.Wiki/individual summaries/Loock 2025 - The Extracted Mind]], PDF pp. 13–14, 18–19.
- Needs more work:
  - Test whether the three dimensions can diverge and whether any one is necessary or sufficient for extraction.

