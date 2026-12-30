# Danh–Định–Hệ (DDH) Cognitive Protocol
**STRANGE research specification v0.2 · proposal, not a trained model**

## Purpose

Mind turns incomplete, uncertain or contradictory information into evidence-linked candidate concepts before assigning state and interaction semantics. DDH is a proposed synthesis of concept identification, definition and classification within a declared scheme. It draws on terminology and knowledge organization; its incremental benefit must be tested against existing approaches. It is not a claim to have invented concept learning.

## Three mutually constraining operations

| Operation | Meaning | Required record |
| --- | --- | --- |
| Danh — Concept Identification | Which entity or concept is being referred to? | Referent ID, source labels, canonical candidate IDs, aliases, language, evidence, alternatives |
| Định — Concept Definition | What delimit its intension and extension? | Definition source, meaning/criteria, universe and scope, inclusions, exclusions, counterexamples, applicability, unresolved boundary |
| Hệ — Classification and Regulatory Scheme | In which concept or rule system does it belong, and under what criterion? | Scheme ID, version, authority when applicable, membership criteria, candidate class/path, evidence and decision |

A referent is not identical to a concept label. Intension is defining meaning/characteristics; extension is the set of objects satisfying the definition in a declared universe. For a crisp predicate (P_C), (mathrm{Ext}(C)={xin U:P_C(x)}). Not every concept has necessary-and-sufficient rules or an enumerable extension. Preserve fuzzy membership or abstention, and do not manufacture quantitative probabilities. A classification scheme does not automatically assert facts about the world. Hệ is a scheme, not merely an entity relationship graph. A concept may have different boundaries in two schemes; do not silently merge them.

## Controlled workflow

1. Declare the focal subject, domain, boundary, as-of time, objective and input sources; partition the packet into atomic evidence-linked claims.
2. Propose referents and alternative concept identifiers (Danh).
3. Retrieve or propose explicitly provisional definitions and test inclusion/exclusion (Định).
4. Identify relevant scheme and membership alternatives (Hệ), retaining scheme versions and disagreements.
5. Revisit any unresolved operation with new evidence, validated rules or reviewer instructions. Do not promote a hypothesis to observation. Stop when criteria are met, no progress is possible, or the iteration budget is exhausted. Return unresolved candidates with reasons.
6. Only then induce tripartite roles, bipolar state channels, phases and action/evidence records under domain anchors; quantize a reviewed numeric projection.

Every claim should retain source locator, time, scope and epistemic status. Do not selectively discard real observations inconsistent with a scheme or prior. An asserted definition, reviewer consensus and empirical validity are distinct.

## LLM boundary and reproducibility

A local frozen encoder or external model service may propose structured output. Keep the invariant Heart free of language-model dependencies. Mind owns the protocol, concept dictionary, scheme registry, task heads and validation. Record backbone/checkpoint, tokenizer, prompts/templates, decoding parameters, ontology, schema, rule and rubric versions. Low sampling temperature, valid JSON and model agreement are not proofs of correctness. If a model or scheme changes, run regression and held-out grounding tests before accepting it. Store applicable evidence rather than hidden deliberation. Use a bounded controller initially; autonomous agent behavior is optional, not required.

## Learning and evaluation

Prototype prompting and schema-guided information extraction. Define independent positive/negative/boundary examples and adjudicate concept membership; keep ambiguous cases. Compare frozen-encoder task heads, SFT/LoRA, rule/retrieval baselines and optionally distillation into a smaller model. Evaluate identity, source fidelity, criterion and classification accuracy, abstention/coverage, reproducibility under paraphrase and multilingual alignment, and out-of-domain errors. Distinguish the quality of the semantic annotation from improvement in downstream dynamics.

## Illustrative case (not training data)

A report mentions "the temperature monitor" and states that it records a chamber temperature every five minutes. Danh proposes a sensing device, retaining aliases. Định records the observed function against a specified device definition; it does not infer certification or a medical purpose. Hệ locates a candidate category in an explicitly named equipment classification scheme, or stays unknown if no criteria are available. A changed scheme can alter the membership without changing the original measurement.

The DDH record and iteration controller are planned extensions to the current internal [Cognitive Dataset v0.1](DATASET_SPECIFICATION.md), not a completed code or dataset release.
