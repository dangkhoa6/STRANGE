# Cognitive Dataset and Grounding Contract
**STRANGE research specification v0.2 · internal schema reference v0.1**

## Purpose and provenance

The dataset supports source-faithful recognition, independently reviewed semantic induction, missing-data preservation and future transition learning. It is not a clinical training corpus. Separate reported records, theory texts, authored vignettes, synthetic counterfactuals, controlled simulations and observed longitudinal records. Reserve the last two (when appropriate and independently grounded) for testing dynamics, not merely agreement with a doctrine. Maintain rights and de-identification controls; do not release private clinical material.

## Corpus layers

1. Immutable raw source and manifest with modality, language, provenance, usage permission and available-at time.
2. Atomic reported/derived/hypothetical assertions, exact evidence locators, entities, relations, scope, time, units and references.
3. Reviewed grounding and annotation targets; revisions, independent reviewers, adjudication, ambiguity and abstention.
4. Versioned numeric projections and action/transition records; evidence and applicability masks remain independent.
5. Predictions, observed outcomes and audit decisions with independent external reference IDs.

DDH (Danh–Định–Hệ) fields are a **planned extension** for identity candidates, definition/criterion sources, extension boundaries and scheme membership; do not claim these are already implemented in the v0.1 schema.

## Current internal record contract

| Field group | Responsibility |
| --- | --- |
| schema_version, record_id, lineage_group, split, domain, task_tags | Identity, provenance and leakage control |
| frame, documents, evidence, entities | Focal subject, boundary, question, as-of time, original sources and source spans |
| role_assignments, claims | Candidate tripartite roles and atomic scoped assertions; evidence and derivation links |
| groundings, interactions | Domain anchors, axes/poles, source/target role and phase, independent promote/restrain evidence, duration, review |
| external_references, audits | Independent reference knowledge, named rules and separate verdicts |
| core_projections, review | Optional time-indexed 54-slot numeric projection and adjudication/training eligibility |

The v0.1 text prototype uses Unicode code-point spans [start,end) and an executable JSON Schema. A claim may be affirmed, negated or uncertain, and may be reported, derived or hypothetical. A source reporting a fact does not establish the fact. “Not reported” differs from “observed absent”; ambiguous and contradictory assertions survive.

## Numeric handoff

| Slot status | Numeric value | Evidence mask | Applicability mask |
| --- | --- | --- | --- |
| known (including anchored zero) | Valid anchored number | true | true |
| unknown | null | false | true |
| disputed | null; retain claims | false | true |
| not applicable | null + rationale | false | false |
| applicability unresolved | null | unresolved | unresolved; block v0.1 projection |

The current bridge takes exactly one reviewed time-indexed projection with 24 B channels and 30 Z coordinates, preserves masks, and blocks illustrative or unreviewed records by default. It does not create action plans: an unknown action is not absence of action. It retains separate promoting/restraining evidence in the dataset rather than destroying it by conversion to one net sign. Numeric intensity must have an operational anchor and reference, not be inferred from a language model's confidence. Non-numeric semantics may remain unprojected.

## Correctness gates

| Gate | Distinct question | Reference |
| --- | --- | --- |
| G0 Provenance | Origin and permitted use? | Controlled source manifest |
| G1 Source fidelity | Does the extraction reflect the source? | Evidence locator and independent annotation |
| G2 Logical conformance | Are frame, identifiers, time, units and claims consistent? | Applicable logical/structural checks |
| G3 Semantic grounding | Are concept, role, polarity and phase mappings warranted? | Definitions, scheme, anchors, counterexamples, review |
| G4 Empirical plausibility | Could the event/state/trajectory occur in reality? | Independent domain evidence and applicability |
| G5 Prior compatibility | Is it compatible with the declared STRANGE prior? | Versioned prior and separately grounded axes/phases |

No gate certifies the others. In particular G5 is a soft compatibility result, not a proof of G4. A source-grounded unusual case can violate the theory; a coherent authored case may never have occurred. The current validator checks structure, evidence links, provenance, selected document conflicts and masks, not comprehensive empirical/clinical plausibility. Apply independent and validated hard constraints only within their declared scope.

## Annotation, splits and evaluation

Use independent experts to review definitions, examples, contraindications to classification, rare supported states and disagreements, rather than forcing consensus. Group subjects, source documents, translations, case families and counterfactual variants by lineage before splitting. Keep labels and future outcomes unavailable at input time from leaking into symptoms or training examples. Distinguish syndrome/pattern, traditional disease name, biomedical disease, treatment category and observed outcome.

Prepare a small adjudication/calibration pilot before scaling; use independently held-out and external/time/site evaluation when relevant. Report all uncertainty and source types. The public specification is not a clinical interoperability standard or a complete regulatory process.

## Current internal status (30 December 2026)

13 original illustrative fixtures, 26 atomic claims, 46 source spans, zero training-eligible records. All 20 automated dataset tests passed on a fresh run, including the actual Heart bridge. Tests validate the contract and controlled examples, not clinical truth, semantic model accuracy or predictive performance. The private source corpus, fixtures and executable package are not distributed in this public documentation update.
