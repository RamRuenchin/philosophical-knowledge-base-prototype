---
id: C-3143
type: concept
title: Adversarial exemplar
aliases:
- C-3143
- Adversarial example
- Adversarial examples
- Adversarial exemplars
sources:
- '[[Wheeler 2019 - The reappearing tool - transparency, smart technology, and the extended mind]]'
- '[[Buckner 2019 - Deep learning - A philosophical introduction]]'
- '[[Naeem-Hauser-2024-Should We Discourage AI Extension Epistemic Responsibility and AI]]'
---
# Adversarial exemplar (`C-3143`)

## Formulation

An input to a trained deep neural network—either a natural exemplar altered by minute perturbations typically imperceptible to unaided human observers under ordinary viewing conditions, or a seemingly nonsensical fooling pattern—that elicits a confident misclassification from the network.

## Explanation

Adversarial exemplars (also called *adversarial examples*) expose a striking divergence between how deep neural networks classify inputs and how humans ordinarily categorize them. A network that reliably labels ordinary photographs of cars or pandas can be induced by tiny, pixel-level deformations—invisible to the naked eye—to classify the image with high confidence as a non-car or a gibbon, or to assign confident object labels to noise-like "rubbish" patterns. Philosophers of cognitive science and AI use the phenomenon to debate both whether deep learning models human-like perceptual categorization and whether deep-learning systems can be safely integrated as phenomenally transparent cognitive extensions.

## Usage in Literature

Introducing the phenomenon into the extended-mind debate via Szegedy et al. (2013), Wheeler notes that pixel-level altered car images indistinguishable to the unaided human eye are spectacularly misclassified as non-cars by trained deep neural networks ([[4.Wiki/individual summaries/Wheeler 2019 - The reappearing tool - transparency, smart technology, and the extended mind|Wheeler 2019]], p. 863). Adding discovered adversarial exemplars to training sets under finite time constraints is akin to "flattening out a lump under a carpet" that reappears elsewhere, reflecting the deeper worry that deep networks learn to categorize the world in ways opaque to developers and divergent from ordinary human classification (cf. Carter et al. 2018, p. 7) ([[4.Wiki/individual summaries/Wheeler 2019 - The reappearing tool - transparency, smart technology, and the extended mind|Wheeler 2019]], p. 863). For Wheeler, this systematic epistemic divergence threatens transparent central-cognitive AI wearables: variant classifications could unconsciously guide behavior with damaging social consequences and, under ExM, acquire the status of the agent's own unconscious beliefs, motivating non-transparent "music not muzak" interface design ([[4.Wiki/individual summaries/Wheeler 2019 - The reappearing tool - transparency, smart technology, and the extended mind|Wheeler 2019]], pp. 863–866).

Naeem and Hauser contest the inference from adversarial susceptibility to a blanket ban on phenomenally transparent AI employment ([[Naeem-Hauser-2024-Should We Discourage AI Extension Epistemic Responsibility and AI]], PDF pp. 13–14). Because adversarial inputs are deliberately crafted, a vulnerable system may remain reliable across ordinary inputs; bizarre adversarial errors are often readily defeated by background knowledge, whereas subtle errors (such as altered road signs) pose a more serious challenge that rare occurrences need not render fatal to overall process reliability, calling instead for legal and environmental safeguards alongside targeted non-transparent design only where frequent subtle errors evade transparent detection ([[Naeem-Hauser-2024-Should We Discourage AI Extension Epistemic Responsibility and AI]], PDF pp. 13–14).

In the philosophy of deep learning, Buckner surveys both subtly perturbed natural images (such as Goodfellow, Shlens, and Szegedy 2014's panda misclassified as a gibbon) and nonsensical "fooling" or "rubbish" images that transfer across architectures, noting critics' "Potemkin village" worry that deep convolutional neural networks (DCNNs) lack human-like category knowledge ([[Buckner 2019 - Deep learning - A philosophical introduction]], pp. 12–14). Buckner argues, however, that empirical studies challenge the assumption that adversarial examples are wholly alien to human perception: perturbed images can fool time-limited human observers (Elsayed et al. 2018), and humans reliably predict DCNN labels for rubbish images in forced-choice tasks (Zhou and Firestone 2019), suggesting that DCNNs may model perceptual appearance ("looks like") rather than all-things-considered judgment ("actually is") ([[Buckner 2019 - Deep learning - A philosophical introduction]], pp. 14–15).

## Assessment
