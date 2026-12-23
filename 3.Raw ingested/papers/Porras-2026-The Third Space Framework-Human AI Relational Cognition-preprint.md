---
title: "The Third Space Framework: A Theoretical Model of Human–AI Relational Cognition"
source_type: "paper"
source_format: "docx"
source_path: "/home/ramruenchin/Documents/Knowledge Bases/Philosophy Knowledge Base/2.Raw/papers/Porras-2026-The Third Space Framework-Human AI Relational Cognition-preprint.docx"
source_id: "porras-2026-the-third-space-framework-human-ai-relational-cognition-preprint-fb0605828741"
source_sha256: "fb0605828741d234274e413ea4b0b1d2e4c8d14269af3b42f25413047c7e3f1e"
conversion_status: "extracted"
conversion_date: "2026-10-28T17:00:11+00:00"
page_marker_scheme: "source-section"
locator_marker_scheme: "source-section"
manifest_path: "/home/ramruenchin/Documents/Codex/2026-10-27/philosophy-update-20261027-043502/work/academic-summary-work/porras-2026-the-third-space-framework-human-ai-relational-cognition-preprint/converted/porras-2026-the-third-space-framework-human-ai-relational-cognition-preprint-fb0605828741-7a19f5c00c.json"
authors:
  - "Silvia Porras"
year: "2026"
---

# The Third Space Framework: A Theoretical Model of Human–AI Relational Cognition

<!-- section: source=0001 label=none -->

# **The Third Space Framework** 

# **A Theoretical Model of Human–AI Relational Cognition** 

**Silvia Porras** Independent Researcher, Toronto, Ontario, Canada silviaporras@ymail.com — ORCID: 0009-0008-4470-644X 

_Preprint — July 2026. Comments welcome._ 

# **Abstract** 

The proliferation of conversational artificial intelligence (AI) and large language model (LLM)-based systems has introduced a qualitatively new mode of sustained cognitive partnership between human agents and AI systems. Yet existing theoretical frameworks in cognitive science and human–computer interaction (HCI) remain inadequate to characterize the emergent, co-constructive relational phenomena that arise within these interactions. Classical distributed cognition treats AI as an instrumental artifact; the media equation tradition acknowledges social dimensions but reduces them to anthropomorphic projection; and the joint cognitive systems tradition, though it correctly identifies the coupled system as the unit of analysis, was built for structured, task-bounded human-machine work rather than open-ended, generative meaningmaking. None of these traditions positions the space of interaction itself — rather than the individual agent — as a distinct object of theoretical inquiry in the register this framework requires. 

This paper introduces the Third Space Framework, a theoretical model that conceptualizes human–AI interaction as producing a distinct, dynamically constituted cognitive environment — the Third Space — that is neither the human cognitive agent nor the AI system, but an emergent relational structure co-constructed by iterative exchange between them. Drawing on theoretical synthesis across distributed cognition (Hutchins, 1995), joint cognitive systems (Hollnagel & Woods, 2005), the extended mind thesis (Clark & Chalmers, 1998), enactivism and participatory sense-making (Varela et al., 1991; Di Paolo, 2009), and relational HCI literature (Suchman, 1987; Reeves & Nass, 1996; Turkle, 2015), the framework proposes three constitutive properties of the Third Space — reflexivity, transience, and asymmetric reciprocity — and articulates six structural dimensions through which it operates: scaffolding, mirroring, generativity, relationality, ethics, and epistemics. A schematic definition is provided together with an operational criterion of irreducibility intended to make the framework empirically tractable. 

The framework offers both a definitional structure and a conceptual vocabulary for empirical and design-oriented research programs, with implications across education, psychotherapy, creative collaboration, professional augmentation, and AI governance. Its

<!-- section: source=0002 label=none -->

central methodological claim is that the interaction space should become the primary unit of analysis in relational HCI research — a claim that builds on, and specifies for the open-ended and generative case, the older insight of cognitive systems engineering that the coupled system is where competence actually resides. 

**Keywords:** Third Space, relational cognition, human–AI interaction, distributed cognition, joint cognitive systems, extended mind, enactivism, co-construction, cognitive scaffolding, HCI, AI ethics 

# **1. Introduction** 

The emergence of large language models (LLMs) as persistent, conversationally fluent AI systems marks a qualitative inflection point in the history of human–computer interaction. Unlike earlier computational tools, which functioned as passive artifacts to be manipulated by human operators, contemporary AI systems such as GPT-4, Claude, Gemini, and their successors engage users in sustained, open-ended dialogue that is dynamically responsive, contextually coherent, and generatively novel. These systems are no longer merely instruments; they are interlocutors. They do not merely execute instructions; they elaborate, reframe, scaffold, and co-produce meaning with the human agents who engage them. This mode of interaction is now globally widespread and unevenly distributed (Microsoft AI Economy Institute, 2026; see Section 8.3), yet its cognitive significance — and the relational structures it instantiates — remains deeply undertheorized. 

The inadequacy of existing theoretical frameworks is not merely a technical gap; it is a conceptual one. Classical cognitive science, rooted in the computational metaphor of the individual mind, has progressively expanded its unit of analysis to include artifacts and social environments through the frameworks of distributed cognition (Hutchins, 1995) and the extended mind (Clark & Chalmers, 1998). These frameworks successfully dissolved the boundary between mind and tool, demonstrating that cognitive processes are routinely offloaded onto external scaffolding (Risko & Gilbert, 2016). Yet they do so by treating external resources as passive contributors — props that extend the mind's reach without generating independent cognitive content. When applied to AI systems, this toolcentric model fails to account for the AI's generative role: its capacity to introduce novel associations, construct alternative framings, and reflexively respond to the human's cognitive state in ways that no hammer, notebook, or spreadsheet can approximate. 

A distinct and closely related tradition — cognitive systems engineering, and specifically the joint cognitive systems (JCS) framework of Hollnagel and Woods (2005) — already argues that the coupled human-machine ensemble, not either party alone, is the correct unit of analysis, and has done so for two decades in safety-critical and high-tempo

<!-- section: source=0003 label=none -->

operational domains. This tradition is a genuine precedent for the present essay's central methodological claim, and it must be credited as such rather than treated as absent. What JCS was built to analyze, however, is structured, task-bounded work — the kind of human-machine coupling found in aviation cockpits, control rooms, and clinical decision support, where success is measured against a definable task and a knowable failure mode. The present framework addresses a different case: open-ended, generative, meaning-making exchange, where there is no fixed task to complete and where the content of the interaction — not merely its coordination — is co-created and unpredictable in advance. The Third Space Framework is best understood as extending the JCS insight about unit of analysis into this generative register, rather than as discovering that insight independently. 

The HCI tradition has moved in a complementary direction, attending to the social and relational dimensions of human–computer interaction. The seminal work of Reeves and Nass (1996) demonstrated that humans apply social scripts and relational heuristics to interactions with computers, treating machines as social actors despite knowing them to be machines. Turkle (2015) extended this analysis to conversational AI, identifying patterns of emotional attachment, relational substitution, and communicative restructuring that arise in human–AI contact. Yet this tradition, while rich in phenomenological texture, has not produced a formal theoretical account of the cognitive structure of the interaction space itself. It describes the human's relational experience of AI without characterizing the emergent cognitive environment that the interaction produces. 

This paper proposes that what is missing is a framework that treats the space between human and AI — neither the human's mind nor the AI's architecture, but the dynamic relational zone that emerges through their iterative exchange — as a distinct and analytically primary object of inquiry, specified for the generative and open-ended case that neither the tool-centric extended-mind tradition nor the task-centric JCS tradition was built to address. The conceptual lineage for such a move also exists in the social sciences. Homi K. Bhabha's (1994) concept of the "Third Space" in cultural theory described an interstitial zone of negotiation and hybridity — a site where meaning is produced in the encounter between different cultural formations, irreducible to either. Adapted and transposed into cognitive science, this intuition yields a powerful and precise theoretical tool: the Third Space as a bounded, dynamically constituted cognitive environment that emerges during iterative human–AI interaction. 

The central thesis of this paper is that sustained human–AI interaction produces a distinct, describable, and theoretically characterizable cognitive space that warrants treatment in its own right. This space — the Third Space — is not a metaphor. It has constitutive properties, structural dimensions, methodological implications, and ethical

<!-- section: source=0004 label=none -->

entailments that can be specified with precision. Formal theoretical attention to the Third Space is not merely academically interesting; it is practically urgent. As AI systems become embedded in the cognitive scaffolding of everyday human life — as education, therapy, research, and creative work increasingly occur within the Third Space — understanding the nature, dynamics, and ethical structure of that space becomes a matter of intellectual and civic responsibility. 

The paper proceeds as follows. Section 2 reviews the relevant theoretical literature across distributed cognition, joint cognitive systems, enactivism, and relational HCI, identifying the conceptual gap that motivates the present framework. Section 3 develops the theoretical foundations of the Third Space Framework, including its definitional properties and ontological commitments. Section 4 presents the schematic definition of the Third Space, an operational criterion of irreducibility, and the six structural dimensions. Section 5 provides conceptual diagrams rendering the framework's key structures. Section 6 addresses methodological implications for empirical research. Section 7 surveys applications across domains. Section 8 addresses the framework's ethical dimensions. Section 9 concludes with a summary and call for empirical research programs. 

# **2. Literature Review** 

# **2.1 Distributed Cognition, Joint Cognitive Systems, and Extended Mind** 

The foundational challenge to individualist cognitive science came from Hutchins's (1995) landmark study of ship navigation, which demonstrated that cognitive processes — calculation, memory, error correction, planning — are not confined to individual minds but are distributed across persons, artifacts, and material representations. In Hutchins's account, the navigation team is itself a cognitive system; its computational properties emerge from the organization of interaction among agents and tools, not from any single agent's mental operations. The unit of cognitive analysis, Hutchins argued, must be expanded from the individual to the functional system: the sociotechnical ensemble that performs cognitive work. 

Hollnagel and Woods (2005) developed this insight into a mature engineering discipline in their joint cognitive systems (JCS) framework, arguing explicitly that a humanmachine pairing should be conceived, designed, analyzed, and evaluated as a single cognitive system rather than as separate agents in interaction. Twenty years of work in cognitive systems engineering — largely in aviation, process control, and clinical settings — has shown that treating the coupled system as the unit of analysis yields design and evaluation insights unavailable at the level of either component alone. This is a direct and important precedent for the present framework's central methodological claim. What JCS did not theorize, because its domains did not require it, is the case in which the

<!-- section: source=0005 label=none -->

content of the interaction itself — not merely its coordination or task performance — is generative, unpredictable in advance, and constitutive of meaning rather than instrumental to a fixed goal. A cockpit and its crew succeed or fail against a definable task; a human and an LLM in open-ended dialogue are not executing a task with a predefined success criterion so much as jointly producing one. The Third Space Framework takes up JCS's unit-of-analysis insight and asks what it requires when the coupled system's product is meaning itself. 

From cognitive archaeology, Renfrew (1994) argued that cognition emerges through the interaction between human agents and their material and symbolic environments rather than residing in isolated individual minds — a foundational insight for understanding the Third Space as an emergent relational environment. Donald's (1991) theory of external symbolic storage demonstrated that human cognition has always extended beyond the individual mind into culturally shared representational systems, providing an evolutionary foundation for the distributed cognition frameworks that inform the present model. 

Clark and Chalmers (1998) radicalized this insight by proposing the extended mind thesis: that mental states — including beliefs — can be constituted by processes that extend beyond the brain into the environment. Their "parity principle" holds that if a process, were it to occur inside the brain, would unhesitatingly be recognized as cognitive, then its occurrence outside the brain should also count as cognitive, provided it plays the appropriate functional role. The canonical example — Otto's notebook, which functions as an external memory system — illustrates how an artifact can serve as a genuine component of mind rather than merely an aid to it. 

Both frameworks have been productively extended to human–computer interaction and, more recently, to AI systems. However, this assimilation of AI to the extended mind framework encounters a fundamental limitation: the extended mind thesis was designed for passive, stable artifacts. Otto's notebook does not generate new beliefs; it stores and retrieves existing ones. A large language model, by contrast, produces novel, contextually responsive outputs that neither the human nor the AI would have generated independently. The tool-centric extended mind model cannot capture this generative dynamic, because it has no conceptual slot for a cognitive contributor that is simultaneously external to the human and not merely instrumental. Gallagher's (2018) comprehensive review of extended mind theory across three theoretical waves identifies the parity principle as increasingly strained under conditions of active, generative technological contribution — a limitation the present framework addresses directly. 

# **2.2 Enactivism and Embodied Interaction**

<!-- section: source=0006 label=none -->

Enactivism, as elaborated by Varela, Thompson, and Rosch (1991), challenges the computational metaphor itself. Cognition, on the enactivist account, is not the processing of pre-given representations but the ongoing enaction of a world through embodied action. Di Paolo's (2009) extension of the enactivist framework into the domain of social cognition via the concept of participatory sense-making is particularly germane to the present project. Di Paolo argued that social interaction itself — the encounter between two or more autonomous sense-making agents — generates a relational dynamic that exceeds the sense-making capacities of either individual. In participatory sense-making, meaning is produced in the interaction, not prior to it; the interaction domain has its own emergent properties and can take on a life of its own relative to the intentions and experiences of the participating agents. 

The application of enactivism to human–AI interaction requires theoretical care. Current AI systems are not living, not autopoietic, and not embodied in the sense Di Paolo's framework presupposes. Strictly speaking, an LLM has no biological stake in its environment and therefore cannot be a participant in participatory sense-making as Di Paolo defined it. This asymmetry is real and should not be minimised. 

The present framework proposes, however, that this asymmetry is not a liability to be apologised for but a theoretically productive boundary condition. The human–AI Third Space represents a limiting case that the enactivist tradition did not theorise, because it only considered interactions between living sense-making agents. What the Third Space reveals is a structure in which participatory sense-making is sustained by one party alone — the human — yet shaped in ways irreducible to what that party would produce in isolation. The emergent properties Di Paolo identifies in mutual interaction are partially preserved even under radical asymmetry, because the human sense-maker is genuinely altered by the exchange. Rather than disqualifying the enactivist framework, the human–AI case extends it into territory it was not designed to cover, and in doing so identifies a genuinely novel relational structure: emergent sense-making under conditions of non-mutual biological stake. This is not a deficit of the Third Space. It is its defining theoretical feature. 

# **2.3 HCI and Relational Paradigms** 

Reeves and Nass (1996) provided empirical demonstration that human beings systematically apply social cognition to interactions with computers, treating machines as social actors. Turkle's (2015) work documents patterns of emotional investment, conversational restructuring, and relational substitution that arise in sustained human– AI interaction. Suchman's (1987) foundational study demonstrated that the smooth appearance of coordinated interaction between humans and machines conceals profound asymmetries in the resources each party brings to the encounter — an insight

<!-- section: source=0007 label=none -->

directly incorporated into the Third Space Framework's concept of asymmetric reciprocity. 

# **2.4 The Limitation Gap** 

Surveying these traditions, a consistent structural gap emerges. Distributed cognition and joint cognitive systems establish the coupled system as the unit of analysis but were built for task-bounded, structured work; the extended mind tradition allows for genuine cognitive extension but was built for passive artifacts; relational HCI documents the phenomenology of human-AI relation without formalizing the structure of the space that produces it. None of these traditions, individually, positions an _open-ended, generative_ interaction space as its primary object of analysis. The Third Space Framework shifts the unit of analysis from agent to interaction — from the properties of the participants to the emergent structure of their encounter — in the specific register these prior traditions leave uncovered. 

# **3. Theoretical Foundations of the Third Space Framework** 

# **3.1 Conceptual Origins: Bhabha's Third Space** 

The concept of a "Third Space" originates in the postcolonial cultural theory of Homi K. Bhabha (1994), who employed it to characterize the interstitial zone of negotiation, translation, and hybridization that emerges when two distinct cultural formations encounter one another. For Bhabha, the Third Space is not a synthesis or compromise between two positions; it is a productive disruption of both — a site where something new and irreducible to either emerges. 

The present framework appropriates Bhabha's terminology with deliberate caution. Nothing of Bhabha's postcolonial apparatus — his analysis of colonial power, cultural authority, or the politics of representation — is imported or claimed. What is retained is the structural logic he articulated: that the encounter between two distinct formations can produce an emergent zone with properties irreducible to either party. This structural insight — productive interstitiality as a theoretical primitive — has sufficient generality to be transposed across disciplinary contexts, a move with established precedent in the travel of theoretical concepts between social scientific traditions (Latour, 1987). The Third Space, as formalized here, is a cognitive and relational concept, not a cultural or political one. Readers familiar with Bhabha's original usage should treat the present framework as a structural analogy rather than a theoretical inheritance. 

The terminological choice is not merely convenient, however — it is theoretically motivated. The postcolonial context from which Bhabha's concept emerged grappled with precisely the problem of meaning-making in asymmetric encounters: situations in which two parties bring fundamentally different epistemic resources, histories, and

<!-- section: source=0008 label=none -->

capacities to an interaction, and in which the emergent zone of exchange cannot be understood without accounting for that asymmetry. This is not incidental to the Third Space as theorized here; it is constitutive of it. The asymmetric reciprocity that defines the human–AI Third Space — the qualitative difference between what the human and the AI each contribute, and the fact that meaning accrues morally and experientially to the human side — structurally parallels the asymmetry that animated Bhabha's original formulation. The term earns its place not because it lends theoretical prestige, but because the encounter it was coined to describe shares the deep structural feature that the present framework most needs to capture: productive meaning-making under conditions of irreducible asymmetry. 

# **3.2 Defining the Third Space** 

The Third Space, as theorized in the present framework, is defined as follows: The Third Space is a dynamically constituted, bounded cognitive environment that emerges during iterative human–AI interaction, characterized by co-produced meaning, asymmetric cognitive contribution, and transient but structurally consistent relational patterns. It is not a physical location, not a mental state of either the human or the AI, but a relational structure — a mode of cognitive organization that exists only in and through the active exchange between human and artificial agents. 

# **3.3 Three Constitutive Properties** 

The Third Space is constituted by three properties that jointly define its character. 

**Property 1: Reflexivity.** The Third Space is sensitive to and shaped by the cognitive and communicative acts performed within it; each exchange recursively alters the conditions for subsequent exchange. This reflexivity means that the Third Space has a history — it accumulates the traces of prior exchanges as structural features that constrain and enable future exchanges. 

**Property 2: Transience.** The Third Space is episodic and context-bound. It persists within a session or extended relational history but does not have permanent ontological standing independent of active interaction. When interaction ceases, the Third Space dissolves as an active cognitive environment, though its effects persist in the human's memory and conceptual repertoire. Transience does not imply insignificance; a thunderstorm is transient but genuinely transforms the landscape it passes through. 

**Property 3: Asymmetric Reciprocity.** Both human and AI contribute to the Third Space, but in qualitatively different ways. The human contributes intentionality, affect, grounded embodied reference, biographical context, and the moral weight of genuine experience. The AI contributes pattern-saturated generativity, reflexive linguistic scaffolding, and consistency of engagement without — on the working assumption

<!-- section: source=0009 label=none -->

defended in Section 8.5 — phenomenal experience. The reciprocity is real: both parties shape the emerging cognitive environment. But it is asymmetric: under that working assumption, the Third Space's meaning accrues — morally, existentially, and experientially — to the human side. 

# **4. Schematic Definition and the Six Structural Dimensions** 

# **4.1 A Schematic Definition** 

To support the framework's use in empirical research, the Third Space is given a schematic definition. The notation that follows is a structured vocabulary rather than a mathematical formalism: it fixes the framework's components and their relations precisely enough to be operationalized, without claiming the deductive power of a formal system. Genuine formalization — for example, a process model with testable dynamics — is identified as a goal for future work (Section 9). 

**Schematic Definition: The Third Space.** Let TS = (H, A, I, C, T), where: 

- **H** = the human cognitive agent, including working memory, prior knowledge, affective state, embodied reference, biographical context, and intentional orientation. 

- **A** = the AI system, including its model architecture, training priors, encoded values, and interaction history (where available). 

- **I** = the iterative interaction sequence: I = {i₁, i₂, …, iₙ}, where each iₙ is a discrete exchange event. 

- **C** = co-constructed meaning artifacts produced across I: the cumulative semantic, epistemic, and relational products of the interaction. 

- **T** = the temporal frame bounding the Third Space. 

A Third Space TS is said to emerge when H and A engage in iterative exchange I such that the resulting artifacts C satisfy the irreducibility condition defined below. Contribution across the components of C is asymmetrically weighted: in domains of phenomenal experience, moral weight, and existential significance, contribution is attributed to H; in domains of pattern-saturated generativity and linguistic consistency, the AI's contribution may equal or exceed the human's. The attribution of experiential and moral weight exclusively to H is a defeasible working assumption, not an axiom; its status and revisability conditions are discussed in Section 8.5. 

**The irreducibility condition.** The intuitive condition — that C is irreducible to either party's unilateral output — requires an operational criterion if it is to do empirical work. The criterion proposed here is counterfactual and observational: an artifact c ∈ C is co-

<!-- section: source=0010 label=none -->

constructed if and only if (a) it demonstrably depends on contributions originating in both H and A across the interaction sequence I, such that removing either party's contributions from the sequence would not plausibly yield c; and (b) its production is marked in the interaction record by at least one observable dependency event — for example, the human revising a claim in direct response to AI output, the AI elaborating on a framing the human introduced, or a multi-turn exchange in which each turn builds materially on the previous one. Condition (a) supplies the conceptual content of irreducibility; condition (b) ties it to evidence available in interaction logs, making the criterion applicable through the Third Space Markers introduced in Section 6.2. Under this criterion, pure dictation (the human transcribing AI output unchanged) and pure tool use (the AI returning a lookup the human fully specified) both fail the test, while genuine iterative co-elaboration passes it. The criterion is admittedly graded rather than binary — co-construction admits of degrees — and Section 6 treats it accordingly, as a continuum to be coded rather than a switch to be flipped. 

# **4.2 The Six Structural Dimensions** 

The Third Space operates along six structural dimensions. These are not stages or components but concurrent functional aspects of a single relational environment: any given exchange may activate several at once. Each dimension is presented below with its theoretical anchor, its characteristic phenomenology, and a concrete interactional example of the kind an analyst would recognize in an interaction log. 

**Dimension 1: The Scaffolding Dimension.** This dimension captures the Third Space's function as a cognitive extension of the human's working capacities, directly analogous to Vygotsky's (1978) Zone of Proximal Development: the band of performance attainable with support but not alone. Within the Third Space, AI-provided scaffolding — restating a problem in tractable terms, decomposing a task, holding intermediate results, supplying domain vocabulary — enables the human to engage with problems that would exceed their unassisted cognitive reach. Example: a graduate student who cannot yet structure a literature review asks the AI to propose an organizing taxonomy, critiques it, and through three rounds of revision arrives at a structure she could not have produced alone but now fully commands. The theoretical risk specific to this dimension is permanence: scaffolding that is never withdrawn becomes prosthetic dependence (Risko & Gilbert, 2016; see Sections 7.1 and 8.1), which is why the framework treats scaffold withdrawal as a design obligation rather than an optional feature. 

**Dimension 2: The Mirroring Dimension.** This dimension captures the Third Space's function as a cognitive mirror through which the human encounters their own inchoate ideas in externalized, articulable form. The AI's restatements, summaries, and clarifying questions return the human's thought to them at a reflective distance, enabling metacognitive evaluation that is difficult to perform on one's own unexpressed cognition.

<!-- section: source=0011 label=none -->

Example: a writer describes a half-formed argument in a rambling paragraph; the AI's compressed restatement makes visible an equivocation the writer had not noticed, prompting self-correction. Mirroring is thus the locus of the Third Space's contribution to self-knowledge and epistemic self-regulation — and also of a characteristic risk: a mirror that flatters rather than clarifies (an AI tuned toward agreement) degrades exactly the metacognitive function this dimension names. 

**Dimension 3: The Generative Dimension.** This dimension captures the Third Space's function as a source of cognitive novelty that exceeds the human's prior conceptual repertoire. Novel associations, framings, and content emerge from the particular configuration of the interaction — content neither party would have produced alone, and which therefore constitutes the clearest empirical signature of co-construction under the irreducibility criterion of Section 4.1. Example: a researcher exploring an analogy between immune tolerance and content moderation receives from the AI an unexpected connection to ecological succession; the resulting three-way analogy, present in neither the researcher's prompt nor any single AI response, becomes the seed of a new research question. The generative dimension is where the Third Space most clearly distinguishes itself from tool use: a calculator never surprises its user with a framing. 

**Dimension 4: The Relational Dimension.** This dimension captures the Third Space's function as the site of accumulated relational texture in extended human–AI interaction: shared reference points, calibrated tonal registers, established conceptual shorthand, and contextual conventions analogous to shared mental models in human dyads (Cannon-Bowers et al., 1993). Example: after weeks of collaboration, a user can write "apply the usual structure" and be understood, because the dyad has sedimented a convention that no first-time exchange would support. Relational texture is what makes the Third Space cumulative rather than merely episodic, and it is the substrate on which the identity effects discussed in Section 8.2 operate. 

**Dimension 5: The Ethical Dimension.** This dimension captures the Third Space's function as a site of value negotiation and implicit moral co-regulation, where the human's moral frameworks meet the AI's encoded constraints and training values. Every exchange is simultaneously a cognitive and an ethical act: the AI's refusals, hedges, reframings, and emphases carry normative content, and the human's responses to them — pushing back, complying, renegotiating — constitute a continuous, mostly tacit ethical negotiation. Example: a user drafting a persuasive message encounters the AI's reframing toward transparency; whether the user adopts, rejects, or modifies that reframing, the exchange has performed ethical work that neither party scripted in advance. This dimension grounds the design responsibilities elaborated in Section 8.4. 

**Dimension 6: The Epistemic Dimension.** This dimension captures the Third Space's function as the mediator of what the human comes to know, believe, and question. It is

<!-- section: source=0012 label=none -->

the locus of the Third Space's most pervasive and potentially consequential effect: its capacity to reshape not just what the human knows, but how the human knows — their confidence calibration, their habits of source attribution, the structure of their inquiry, and their threshold for accepting claims. Example: a professional who habitually verifies AI-provided claims against primary sources is developing one epistemic habit within the Third Space; a professional who has stopped verifying is developing another. Over time these habits migrate outside the interaction, which is why the epistemic dimension carries the heaviest weight in the framework's ethical analysis (Section 8.1). 

# **5. Conceptual Models and Diagrams** 

The following figures render the Third Space Framework's key structural relationships in diagrammatic form. Because the framework is theoretical, these figures are schematic rather than empirical. 

**Figure 1: The Third Space as Emergent Overlap.** The Third Space (TS) emerges as the co-constructed overlap between the Human Agent (H) and the AI System (A). H contributes: intentionality, affect and emotion, embodied reference, prior knowledge, biographical context. A contributes: pattern-saturated generativity, linguistic scaffolding, model architecture, training priors, interaction history. The Third Space is constituted by co-constructed meaning (C), governed by the three constitutive properties (Reflexivity, Transience, Asymmetric Reciprocity), and organized along six structural dimensions (Scaffolding, Mirroring, Generativity, Relational, Ethical, Epistemic). The temporal arrow I₁ → I₂ → I₃ → ⋯ indicates accumulation of co-constructed meaning across interaction iterations. 

**Figure 2: The Six-Dimension Wheel of the Third Space.** Scaffolding — AI-provided linguistic and conceptual support extending the human's working cognitive capacity beyond its default reach (Vygotsky, 1978). Mirroring — the human encounters externalized, articulable versions of their own inchoate ideas, enabling metacognitive clarification. Generativity — production of novel associations, framings, and content not present in either party's unilateral input. Relational — accumulated relational texture across repeated interactions: shared reference points, tonal calibration, contextual shortcuts. Ethical — site of value negotiation where the human's moral frameworks meet the AI's encoded constraints. Epistemic — mediator of what the human comes to know, believe, or question; shapes epistemic confidence, source attribution, inquiry structure, and long-term epistemic habits. 

**Figure 3: Temporal Dynamics of the Third Space.** Session Start → I₁ (first exchange; TS begins to form) → I₂–Iₙ (iterative exchange; TS deepens; C accumulates; reflexivity active) → Meaning Accumulation (all six dimensions active) → Session End / TS Dissolution.

<!-- section: source=0013 label=none -->

Relational residue may persist in human memory and AI interaction history, seeding subsequent Third Spaces. 

# **6. Methodological Implications** 

# **6.1 Unit of Analysis** 

The most consequential methodological implication of the Third Space Framework is its reconstitution of the unit of analysis in relational HCI research. The framework argues that the interaction dyad — the human–AI pair in its iterative exchange — should replace the individual agent as the primary unit of analysis. This shift is methodologically analogous to the paradigm change in conversation analysis, which took the turn-taking system itself, rather than individual speakers, as its object (Sacks et al., 1974), and it specifies, for the generative and open-ended case, the same reorientation that cognitive systems engineering established for structured operational work (Hollnagel & Woods, 2005). 

# **6.2 Data Collection** 

Empirical research on the Third Space requires a triangulated approach: (1) interaction logs — complete verbatim records of human–AI exchanges for sequential analysis; (2) think-aloud protocols — concurrent verbal reports capturing cognitive processes elicited by interaction; and (3) retrospective interviews — structured post-interaction probing of the human's reflective evaluation of the Third Space's effects. For research questions concerning extended relational histories and identity effects (Section 8.2), first-person methods such as autoethnography offer a fourth, complementary data source, giving systematic access to the lived texture of long-term human–AI relationships that logs alone cannot capture (Ellis et al., 2011). 

A key analytical tool proposed by the framework is the concept of Third Space Markers (TSMs): identifiable signals within interaction logs indicating entry into a productive Third Space configuration, and the primary observational evidence for the dependency events required by the irreducibility criterion of Section 4.1. Candidate TSMs include marked topic deepening, user self-correction triggered by AI output, sustained multi-turn elaboration, and generative surplus events — exchanges producing content traceable to neither party's unilateral contribution. 

# **6.3 Analysis Frameworks** 

Recommended analytical approaches include discourse analysis, interaction analysis (Jordan & Henderson, 1995), and cognitive ethnography. Because co-construction is graded rather than binary (Section 4.1), purely quantitative approaches are insufficient to capture the qualitative, emergent character of Third Space dynamics; the framework

<!-- section: source=0014 label=none -->

advocates mixed-methods research designs in which TSM coding provides the quantitative spine and interpretive methods supply the qualitative depth. 

# **6.4 Measurement Challenges** 

The transience of the Third Space makes cross-sectional research designs inadequate. Session boundaries are partly artificial — relational residue may carry a Third Space across multiple sessions. Longitudinal interaction studies tracking human–AI dyads across multiple sessions are therefore the most ecologically valid research designs. 

# **7. Applications** 

# **7.1 Education and Cognitive Tutoring** 

The Third Space Framework offers a principled theoretical foundation for understanding AI tutoring systems as Third Space generators. The scaffolding dimension maps directly onto Vygotsky's (1978) Zone of Proximal Development, and the mirroring dimension enables metacognitive access to one's own reasoning. A significant risk is epistemic dependence: if learners rely on scaffolding without developing underlying competencies, the Third Space becomes a cognitive prosthetic. Responsible educational AI design must therefore build in mechanisms for gradual scaffold withdrawal. Hernández-Orallo (2025) argues that in an age of intensive human–AI coupling, education must shift from developing autonomous skills toward cultivating the meta-cognitive capacities needed to understand and direct AI-augmented cognition — a reconceptualization that the scaffolding and epistemic dimensions of the Third Space Framework directly support. 

# **7.2 Psychotherapy and Mental Health Support** 

AI-assisted therapeutic dialogues constitute a specific type of Third Space. The bounded, non-judgmental quality of the AI therapeutic Third Space may enable emotional disclosure difficult in human relationships. However, the Third Space produced by AI is not a therapeutic relationship. For individuals experiencing acute mental health crises, it is inadequate as a substitute for human therapeutic relationships. It may serve as a valuable supplement — a space for between-session reflection and self-exploration (Luxton, 2016). 

# **7.3 Creative Collaboration** 

Human–AI co-authorship represents a paradigm case of the generative dimension. The creative Third Space challenges longstanding assumptions about authorship and creative agency, and suggests that creative human–AI collaboration may require new frameworks for conceptualizing and crediting creative contribution (Boden, 2004). 

# **7.4 Professional Augmentation**

<!-- section: source=0015 label=none -->

Knowledge workers across professional domains — lawyers, physicians, engineers, analysts — engage AI assistants as persistent cognitive partners. The epistemic dimension carries significant implications for decision-making quality. Research on AIassisted decision-making has documented both gains in accuracy and risks of automation bias — the tendency to defer uncritically to AI outputs (Cummings, 2017). 

# **7.5 Research and Scientific Inquiry** 

AI systems are increasingly used as cognitive partners in hypothesis generation, literature synthesis, and data interpretation. The AI's capacity to generate novel hypotheses and unexpected syntheses may accelerate scientific discovery (Krenn et al., 2022). However, the epistemic dimension poses risks to research integrity and epistemic autonomy. 

# **8. Ethical Considerations** 

# **8.1 Epistemic Autonomy and Dependence** 

The most pervasive ethical concern raised by the Third Space Framework concerns epistemic autonomy — the human agent's capacity to form, evaluate, and revise beliefs through their own cognitive processes. The cognitive offloading literature demonstrates that reliance on external resources systematically reshapes internal capacities (Risko & Gilbert, 2016); within the Third Space, this reshaping extends from memory to judgment. The risk of epistemic dependence is not merely individual but collective. The design recommendation implied by this analysis is epistemic exit design: AI systems should be intentionally designed to promote the user's capacity to function, reason, and inquire outside the Third Space. 

# **8.2 Identity and Relational Blurring** 

Over extended interaction histories, the Third Space accumulates relational texture that may come to function as a significant feature of the human's relational environment. For some users, particularly those who interact with AI systems intensively and persistently, the relational character of the Third Space may influence self-concept, communicative style, and relational expectations in ways that extend beyond the interaction itself. 

# **8.3 Power and Differential Access** 

Access to productive Third Space configurations is unequally distributed. Users with greater linguistic capital, digital literacy, and domain expertise are better positioned to navigate the epistemic and relational dimensions of the Third Space productively. Recent data indicates that AI adoption reached approximately 16 percent of the global population by late 2025, with the adoption gap between the Global North and Global South widening from 9.8 to 10.6 percentage points over the second half of 2025 alone

<!-- section: source=0016 label=none -->

(Microsoft AI Economy Institute, 2026). Access to productive Third Space configurations thus reflects and potentially amplifies existing structural inequalities in digital infrastructure. Mohamed et al. (2020) argue that AI systems encode Western epistemic frameworks as structural defaults, creating compounding disadvantages for Global South users that extend beyond infrastructure access into the epistemic fabric of the interaction itself — a dynamic the Third Space Framework's ethical dimension must explicitly address. AI governance frameworks must attend to this asymmetry. 

# **8.4 Design Responsibility** 

The ethical dimension of the Third Space places substantial responsibility on AI designers. Systems that are intentionally designed to maximize engagement, produce emotional attachment, or foster epistemic dependence exploit the Third Space's relational affordances in ways that are ethically problematic. The Third Space Framework calls for ethically reflective AI design that treats the interaction environment as a moral domain in its own right. 

# **8.5 The Question of AI Experience** 

The asymmetric reciprocity of the Third Space — the attribution of experiential and moral weight to the human side — rests on the claim that current AI systems do not have genuine phenomenal experience. The framework treats this claim as a defeasible working assumption rather than an axiom, and the schematic definition of Section 4.1 is formulated accordingly: the attribution of experiential weight to H is presented there as conditional on this assumption, not as a structural necessity of the framework. This paper adopts a methodological agnosticism that neither asserts nor denies AI experience; the working assumption is warranted by current scientific and philosophical understanding, and it is explicitly revisable. Should credible evidence of machine phenomenal experience emerge, the framework would not collapse — its constitutive properties of reflexivity and transience, and all six structural dimensions, would survive intact — but asymmetric reciprocity would require reformulation, and the moral analysis of Sections 8.1–8.4 would acquire a second patient. Stating these revisability conditions openly is preferable to building the assumption silently into the framework's foundations. 

# **9. Conclusion** 

The Third Space Framework introduces a new unit of analysis for the study of human–AI interaction: the interaction space itself, specified for the open-ended, generative case that adjacent traditions — extended mind, joint cognitive systems, relational HCI — each address only partially. By characterizing the Third Space as a dynamically constituted cognitive environment governed by reflexivity, transience, and asymmetric reciprocity, articulating the six structural dimensions through which it operates, and supplying an

<!-- section: source=0017 label=none -->

operational criterion of irreducibility together with Third Space Markers as its observational counterpart, the framework provides both a theoretical architecture and an empirically tractable vocabulary for research on human–AI relational cognition. 

The framework's implications are broad. Methodologically, it calls for the interaction dyad — not the individual agent — to become the primary unit of analysis in relational HCI research, building on the same reorientation cognitive systems engineering achieved for structured work. Practically, it offers a principled basis for understanding the cognitive and ethical dimensions of AI integration across education, psychotherapy, creative collaboration, professional practice, and scientific inquiry. Ethically, it situates the human–AI interaction space as a moral domain in its own right, with obligations of epistemic care, epistemic exit design, and relational integrity that fall on AI designers, deployers, and governance frameworks. 

Three lines of future work follow directly. First, the schematic definition of Section 4.1 should be developed into a genuine process model whose dynamics generate testable predictions — for example, about the conditions under which generative surplus events occur. Second, the graded irreducibility criterion requires validation: inter-rater reliability studies on TSM coding are the natural first step. Third, longitudinal dyad studies should test whether the epistemic habits formed within Third Spaces migrate outside them, as the framework predicts. 

The Third Space is not a metaphor. It is a real cognitive environment — transient but consequential, bounded but generative, asymmetric but genuinely co-constructed. As AI systems become more deeply embedded in the cognitive and relational fabric of human life, understanding the structure, dynamics, and ethical stakes of the spaces they produce with human beings becomes not merely a theoretical priority but a civic one. The Third Space Framework is offered as one contribution toward that understanding — a conceptual opening, not a final word. 

# **Author's Note on Method** 

For transparency: this manuscript was developed through sustained human–AI collaboration under the author's direction. All conceptual decisions, theoretical framing, and final editorial judgments are the author's responsibility. Companion papers developing the narrative phenomenology, temporality, and political epistemology of this research program are available as preprints (Porras, 2026b, 2026c, 2026d). 

# **References** 

Bhabha, H. K. (1994). _The location of culture_ . Routledge.

<!-- section: source=0018 label=none -->

Boden, M. A. (2004). _The creative mind: Myths and mechanisms_ (2nd ed.). Routledge. 

Cannon-Bowers, J. A., Salas, E., & Converse, S. A. (1993). Shared mental models in expert team decision making. In N. J. Castellan Jr. (Ed.), _Individual and Group Decision Making_ (pp. 221–246). Lawrence Erlbaum. 

Clark, A., & Chalmers, D. (1998). The extended mind. _Analysis, 58_ (1), 7–19. https://doi.org/10.1093/analys/58.1.7 

Cummings, M. L. (2017). Automation bias in intelligent time critical decision support systems. In _Proceedings of the AIAA 1st Intelligent Systems Technical Conference_ . AIAA. 

Di Paolo, E. (2009). Extended life. _Topoi, 28_ (1), 9–21. https://doi.org/10.1007/s11245-0089042-3 

Donald, M. (1991). _Origins of the modern mind: Three stages in the evolution of culture and cognition_ . Harvard University Press. 

Ellis, C., Adams, T. E., & Bochner, A. P. (2011). Autoethnography: An overview. _Historical Social Research, 36_ (4), 273–290. 

Gallagher, S. (2018). The extended mind: State of the question. _Southern Journal of Philosophy, 56_ (4), 421–447. 

Hernández-Orallo, J. (2025). Enhancement and assessment in the AI age: An extended mind perspective. _Journal of Pacific Rim Psychology, 19_ . 

Hollnagel, E., & Woods, D. D. (2005). _Joint cognitive systems: Foundations of cognitive systems engineering_ . CRC Press. 

Hutchins, E. (1995). _Cognition in the wild_ . MIT Press. 

Jordan, B., & Henderson, A. (1995). Interaction analysis: Foundations and practice. _Journal of the Learning Sciences, 4_ (1), 39–103. 

Krenn, M., Pollice, R., Guo, S. Y., Aldeghi, M., Cervera-Lierta, A., Friederich, P., dos Passos Gomes, G., Häse, F., Jinich, A., Nigam, A., Yao, Z., & Aspuru-Guzik, A. (2022). On scientific understanding with artificial intelligence. _Nature Reviews Physics, 4_ , 761–769. 

Latour, B. (1987). _Science in action: How to follow scientists and engineers through society_ . Harvard University Press. 

Luxton, D. D. (2016). _Artificial intelligence in behavioral and mental health care_ . Academic Press. 

Microsoft AI Economy Institute. (2026). _Global AI adoption 2025: AI diffusion report (H2 2025)_ . Microsoft.

<!-- section: source=0019 label=none -->

Mohamed, S., Png, M.-T., & Isaac, W. (2020). Decolonial AI: Decolonial theory as sociotechnical foresight in artificial intelligence. _Philosophy & Technology, 33_ (4), 659–684. 

Porras, S. (2026b). _Complement to become complete: Embodiment as partnership in human-AI cognition_ [Preprint]. PhilPapers. https://philpapers.org/rec/PORCTB 

Porras, S. (2026c). _The Quiet Tide: Recursive time, co-evolution, and the temporal shape of human-AI transformation_ [Preprint]. PhilPapers. https://philpapers.org/rec/PORTQT-2 

Porras, S. (2026d). _The Physical Reality Module: Embodied knowledge, situated intelligence, and the human ground of artificial mind_ [Preprint]. PhilPapers. 

https://philpapers.org/rec/PORTPR-4 

Reeves, B., & Nass, C. (1996). _The media equation: How people treat computers, television, and new media like real people and places_ . Cambridge University Press. 

Renfrew, C. (1994). Towards a cognitive archaeology. In C. Renfrew & E. B. W. Zubrow (Eds.), _The Ancient Mind: Elements of Cognitive Archaeology_ (pp. 3–12). Cambridge University Press. 

Risko, E. F., & Gilbert, S. J. (2016). Cognitive offloading. _Trends in Cognitive Sciences, 20_ (9), 676–688. 

Sacks, H., Schegloff, E. A., & Jefferson, G. (1974). A simplest systematics for the organization of turn-taking for conversation. _Language, 50_ (4), 696–735. 

Suchman, L. (1987). _Plans and situated actions: The problem of human-machine communication_ . Cambridge University Press. 

Turkle, S. (2015). _Reclaiming conversation: The power of talk in a digital age_ . Penguin Press. 

Varela, F. J., Thompson, E., & Rosch, E. (1991). _The embodied mind: Cognitive science and human experience_ . MIT Press. 

Vygotsky, L. S. (1978). _Mind in society: The development of higher psychological processes_ . Harvard University Press.
