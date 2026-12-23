---
schema_version: 4
id: ARG-64
type: argument
title: "Epistemic possession argument against cloud extension"
aliases:
  - ARG-64
  - "Cloud-Otto epistemic possession argument"
clause_type: inconsistent_set
inconsistent_literals:
  - P-307
  - P-308
  - P-309
  - P-310
topic: T-10
sources:
- '[[Clowes 2015 - Thinking in the Cloud - The Cognitive Incorporation of Cloud-Based Technology]]'
- '[[Clark and Chalmers 1995 - The Extended Mind]]'
- '[[Loock 2025 - The Extracted Mind]]'
- '[[Clark 2010 - Coupling, Constitution and the Cognitive Kind]]'
- '[[Smart 2022 - Minds in the Metaverse Extended Cognition Meets Mixed Reality]]'
created: 2026-08-09
---
# Epistemic possession argument against cloud extension (`ARG-64`)

## Formulation
- **Inconsistent literal set:** `¬(P-307 ∧ P-308 ∧ P-309 ∧ P-310)`

- **Asserted (`P-307`):** [[Unified-Mind Membership Requires Minimal Epistemic Responsibility]] — ∀x (((case x involves an agent paired with a cognitive resource) ∧ (the cognitive resource in case x is a proper part of the agent’s unified mind)) → (the agent in case x can take minimal epistemic responsibility for the cognitive resource)).
- **Asserted (`P-308`):** [[Minimal Epistemic Responsibility Requires Partial Epistemic Possession]] — ∀x (((case x involves an agent paired with a cognitive resource) ∧ ¬(((the agent in case x can minimally cognitively penetrate the cognitive resource) ∧ (the agent in case x can minimally police the cognitive resource)) ∧ (the agent in case x can minimally revise the cognitive resource))) → ¬(the agent in case x can take minimal epistemic responsibility for the cognitive resource)).
- **Asserted (`P-309`):** [[Cloud-Otto Wiki-Map Case Setup]] — ((case Cloud-Otto involves an agent paired with a cognitive resource) ∧ (the collaboratively updated wiki-map in case Cloud-Otto satisfies constancy, facility, trust, personalization, and entrenchment for its user)) ∧ ¬(((the agent in case Cloud-Otto can minimally cognitively penetrate the cognitive resource) ∧ (the agent in case Cloud-Otto can minimally police the cognitive resource)) ∧ (the agent in case Cloud-Otto can minimally revise the cognitive resource)).
- **Asserted (`P-310`):** [[Cloud-Otto's Wiki-Map Is a Proper Part of Cloud-Otto's Unified Mind]] — The cognitive resource in case Cloud-Otto is a proper part of the agent’s unified mind.

## Explanation
Constancy, ease of access, habitual trust, personalization, and entrenchment do not make a collaboratively updated cloud resource a literal constituent of its user's mind. Because membership in a unified mind requires minimal epistemic responsibility—and taking minimal epistemic responsibility requires partial cognitive penetrability, policeability, and revisability—Cloud-Otto's opaque wiki-map does not qualify as part of Cloud-Otto’s unified mind on the proposed conditions. Clowes classifies this particular map as a cognitive scaffold or commons without denying its real contribution to finding the museum. The target is not cloud technology as such.

## Usage in Literature

### Classical Argument
[[Clowes, Robert]] (`A-92`; [[Clowes 2015 - Thinking in the Cloud - The Cognitive Incorporation of Cloud-Based Technology]], pp. 274–280) motivates a reconstruction by modus tollens to reject `P-310` and refute five-condition sufficiency (`P-311`):

1. ∀x (((case x involves an agent paired with a cognitive resource) ∧ (the cognitive resource in case x is a proper part of the agent’s unified mind)) → (the agent in case x can take minimal epistemic responsibility for the cognitive resource)). Source: pp. 279–280.
2. ∀x (((case x involves an agent paired with a cognitive resource) ∧ ¬(((the agent in case x can minimally cognitively penetrate the cognitive resource) ∧ (the agent in case x can minimally police the cognitive resource)) ∧ (the agent in case x can minimally revise the cognitive resource))) → ¬(the agent in case x can take minimal epistemic responsibility for the cognitive resource)). Source: p. 280.
3. ((case Cloud-Otto involves an agent paired with a cognitive resource) ∧ (the collaboratively updated wiki-map in case Cloud-Otto satisfies constancy, facility, trust, personalization, and entrenchment for its user)) ∧ ¬(((the agent in case Cloud-Otto can minimally cognitively penetrate the cognitive resource) ∧ (the agent in case Cloud-Otto can minimally police the cognitive resource)) ∧ (the agent in case Cloud-Otto can minimally revise the cognitive resource)). Source: pp. 276, 279–280.
4. ((case Cloud-Otto involves an agent paired with a cognitive resource) ∧ (the cognitive resource in case Cloud-Otto is a proper part of the agent’s unified mind)) → (the agent in case Cloud-Otto can take minimal epistemic responsibility for the cognitive resource). (from 1)
5. ((case Cloud-Otto involves an agent paired with a cognitive resource) ∧ ¬(((the agent in case Cloud-Otto can minimally cognitively penetrate the cognitive resource) ∧ (the agent in case Cloud-Otto can minimally police the cognitive resource)) ∧ (the agent in case Cloud-Otto can minimally revise the cognitive resource))) → ¬(the agent in case Cloud-Otto can take minimal epistemic responsibility for the cognitive resource). (from 2)
6. ¬(the agent in case Cloud-Otto can take minimal epistemic responsibility for the cognitive resource). Source: p. 280. (from 3, 5)
7. Therefore, ¬(the cognitive resource in case Cloud-Otto is a proper part of the agent’s unified mind). Source: p. 280. (from 3, 4, 6)

### Premise Rejections and Replies
- **Shared map versus personal possession:** In the first Halpin–Clark–Wheeler case, users access the same map. Clowes treats shared representational content as compatible with separate cognitive processes (p. 276). In the second, another user’s correction changes what directs Otto; the map’s availability, personalization, and usefulness are compatible with his inability to review or revise it (pp. 279–280). The verdict rests on stipulated ungovernability, not the mere fact of an edit by someone else. Cloud-Otto also does not show that each newly supplied entry was previously endorsed. The original notebook authors expressly treat prior endorsement as arguable; their stronger case is for a standing belief before consultation, not for accepting new directions on retrieval.
- **Biological opacity objection (targeting `P-308`):** Critics note that biological memory and modular perceptual subsystems are also partly opaque and unpoliceable; [[Clowes, Robert]] (`A-92`; [[Clowes 2015 - Thinking in the Cloud - The Cognitive Incorporation of Cloud-Based Technology]], pp. 279–280, 284–287, especially p. 287 n. 26) replies that [[Epistemic possession]] (`C-55`) is minimal and scalar—requiring partial access sufficient for agential unity rather than complete implementation transparency—while acknowledging that the exact threshold remains open. The appeal to perceptual modularity rebuts exclusion solely on grounds of slow interfaces or lack of full introspective access; it does not make those subsystems answerable to the same standards as a standing knowledge base.
- **Long-timescale influence and cognitive-benefit replies:** A personalized service (such as Clark's Mambo Chicken Bot) can shape an agent over years despite moment-to-moment opacity; Clowes grants its profound cognitive credit and allows that non-constitutive scaffolds can enhance cognition (`P-322`) while keeping constitution distinct from intimate scaffolding ([[Clowes 2015 - Thinking in the Cloud - The Cognitive Incorporation of Cloud-Based Technology]], pp. 289–293).
- **Revising automatic trust vs. adding a sixth condition:** Isaac Record and Boaz Miller argue that epistemic responsibility pressures the automatic-trust criterion of [[Clark and Chalmers 1995 - The Extended Mind]] (PDF pp. 15–18) directly: passive monitoring can be compatible with automatic trust, whereas the stakes sometimes require active checking of personalized outputs—rather than merely appending a sixth condition while leaving automatic endorsement intact ([[Record and Miller 2018 - Taking iPhone Seriously - Epistemic Technologies and the Extended Mind]], PDF pp. 14–16, 21–26). [[Loock, Louis]] (`A-91`) distinguishes epistemic access from decisional power and causal control over productive means, then analyzes consequences for participation and skill development (`ARG-62`, `P-297`) ([[Loock 2025 - The Extracted Mind]], PDF pp. 13–16).

The possession bridge qualifies the move from reliable functional poise to membership of a unified mind. Clark’s reply to a componentwise content restriction concerns what a storage device can contribute to an intrinsically contentful runtime routine. Smart’s hypothetical implemented mechanism further distinguishes constitutive relevance to a task from ownership of that task: the person initiates the mechanism and determines its problem-solving trajectory. Note 14 considers how a machine-centered interpretation gains traction if the technology instead starts prescribing moves. Neither claim settles Clowes’s separate demand for the ongoing ability to scrutinize a standing resource. ([[Clowes 2015 - Thinking in the Cloud - The Cognitive Incorporation of Cloud-Based Technology]], pp. 274–285; [[Clark 2010 - Coupling, Constitution and the Cognitive Kind]], PDF pp. 11–16, 27–31; [[Smart 2022 - Minds in the Metaverse Extended Cognition Meets Mixed Reality]], PDF pp. 17–23).

### Topic and Sources
- Topic: [[Can AI extend cognition without extracting agency]] (`T-10`)
- Sources: [[Clowes 2015 - Thinking in the Cloud - The Cognitive Incorporation of Cloud-Based Technology]], [[Clark and Chalmers 1995 - The Extended Mind]], [[Loock 2025 - The Extracted Mind]]

## Assessment

**AI assessment (2026-11-11):**

### Current assessment

- Status: source-backed
- Strengths:
  - It explains why increasingly personalized cloud services do not automatically become parts of their users.
  - It connects cognitive-system membership with epistemic agency and responsibility.
- Weaknesses:
  - The argument does not specify a non-arbitrary threshold for sufficient cognitive penetrability.
  - It may privilege reflective control more than some accounts of perception or modular cognition permit.
- Needs more work:
  - Compare the condition with location-neutral integration criteria for cognitive-system membership.

### Open questions

- Can a group collectively satisfy epistemic possession even when no individual member does?
- Should epistemic possession be necessary for every mental constituent or only for resources treated as part of an agent's knowledge base?
