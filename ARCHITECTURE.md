# Architecture and training
**STRANGE · Research specification v0.2**

## 1. Responsibility boundaries

| Component | Responsibility | Domain-dependent? |
| --- | --- | --- |
| Perception / intake (replaceable) | Normalize modalities and propose evidence-linked entities, claims, time and scope | Often |
| Domain grounding / adapter (input) | Define vocabulary, references, focal frame, constraints | Yes |
| Mind: DDH protocol | Identify and define concepts in declared classification schemes; validate and refine | Shared workflow; domain ontology varies |
| Mind: cognitive induction | Ground tripartite roles, relative axes, phase states and interactions | Shared architecture; mappings and weights may vary |
| Quantizer | Produce structured discrete codes, masks and optional residual detail | Interface shared; mappings may vary |
| Heart | Propagate candidate states and phase interactions, estimate dynamics, rank and audit hypothesis sets | Intended to be semantically domain-agnostic |
| Adapter (output) | Decode labels and domain quantities, calibrate and enforce application-specific safety | Yes |

A domain loss written in an adapter can still affect Heart if gradients update it. Separate architecture invariance, operator invariance, parameter invariance and behavior invariance. A universal frozen checkpoint is a future hypothesis, not an architectural guarantee.

## 2. Mind

A practical text prototype can use a compact instruction model that produces schema-validated structured output; each claim should point to evidence. Once the ontology is reliable, compare with a lightweight shared multilingual encoder with task heads for entity/span detection, tripartite roles, multi-label state, phase, action/relation and evidence. A teacher model can propose annotations, but independent human review is required. Modality-specific encoders should share the output contract, not be forced through natural language.

### Controlled language-model use

The LLM is outside the invariant Core but may be deployed either locally or remotely as a replaceable dependency of Mind. Mind owns its protocol, concept dictionary, scheme registry, schema validation, evidence checks and supervised task heads. The [DDH protocol](COGNITIVE_PROTOCOL.md) precedes state induction. A prompt is not a reliability guarantee; freeze/version the encoder, tokenizer, prompts, decoding configuration, ontology and calibration when possible. Test the same independently reviewed cases before swapping backbones; a valid output format does not imply correct semantics. Preserve the raw evidence and record candidate alternatives. Begin with a bounded deterministic controller rather than an autonomous agent.

Suggested first languages: Vietnamese, English and Chinese. Preserve equivalence across translations, while keeping reference and source. Do not train a whole language model from scratch unless experiments justify it.

## 3. Interface
A minimal exchange record (illustrative, not a frozen API):

```json
{
  "schema_version": "0.1",
  "frame": {"subject": "system A", "objective": "predict next state", "t": 0, "horizon": 1},
  "state_names": ["yin", "yang", "deficiency", "excess", "exterior", "interior", "cold", "heat"],
  "components": {
    "heaven": {"state": null, "observed": false},
    "earth": {"state": null, "observed": false},
    "human": {"state": [1, 1, 1, 0, 0, 1, null, null],
              "observed": true,
              "applicable": [true, true, true, true, true, true, false, false],
              "observed_mask": [true, true, true, true, true, true, false, false]}
  },
  "interactions": [],
  "evidence": [],
  "constraints": [],
  "prior_version": "experimental"
}
```

The example above is conceptual, not the executable schema. The current internal v0.1 [dataset contract](DATASET_SPECIFICATION.md) uses a reviewed optional 54-slot projection. Production records should retain separate per-channel masks for all components, known/unknown action and relation status, references, timestamps and evidence spans. An empty evidence record means no recorded edges, not that interactions are absent. In the numerical Heart, an explicitly provided empty action plan denotes a hypothetical no-action step; unknown actions must not be translated into it.

Heart should expose candidate generation, constraint filtering, transition propagation, uncertainty, prior alignment and feasibility audit. Return candidate code sets, witness trajectories or bounds, rejected hypotheses with the reason, whether enumeration was exhaustive, and any out-of-vocabulary alerts. A calibrated probability distribution is optional, not a default when evidence is absent.

## 4. Learning

**Stage 0 — DDH and ontology.** Define concept identities, intensions/extensions and classification-scheme membership with counterexamples.  Define each role, channel, scope, anchor, reference, examples, counterexamples and ambiguous cases. Measure independent annotation agreement. Revise the definitions before scaling data.

**Stage 1 — Semantic grounding.** Prototype bounded prompt workflows first, then use supervised task heads, SFT or LoRA on independently adjudicated data as appropriate. Distillation is optional and requires independent validation. Train Mind with masked, independently annotated targets. Candidate objectives: span classification; multi-label binary cross-entropy for binary state annotations; continuous regression for calibrated intensity; relation extraction; prototype/metric learning for phases. Avoid deriving all auxiliary concepts from the same final label.

**Stage 2 — Quantization.** Fit levels and code allocation on training data only. Compare semantic codebooks with learned, random and standard FSQ codes at the same effective bit budget. Preserve unknown masks and optionally residual representations.

**Stage 3 — Predictive dynamics.** Use histories and next-state observations or designed interventions. A JEPA-inspired candidate predicts target embeddings from context embeddings and actions, with masking and collapse prevention. This is a proposed borrowing, not an implementation of I-JEPA or V-JEPA 2. Distinguish a self-supervised prediction loss from supervised domain labels and train only on available targets.

**Stage 4 — Possibility inference.** Train/evaluate full observations, missing Heaven, missing Earth and jointly missing boundary information, including whole-context masks and naturally missing data. Teach compatibility and transition modeling using records with known conditions; when conditions are unknown, marginalize or preserve alternatives rather than train on fabricated boundary labels.

**Stage 5 — Adaptation.** Compare fixed topology, gated priors, regularized residuals, and unconstrained dynamics. Keep hard constraints separate from learned scores. Audit counter-prior examples and phase anchors for drift.

**Stage 6 — Cross-domain.** Freeze Heart and train new adapters; compare against random frozen cores, separate training, and fine-tuning. Version and hash weights, architecture, ontology and quantizer.

## 5. Current reference implementation and limits

The internal numerical Heart v0.1 uses NumPy on CPU, 206 trainable dynamical parameters, a 24-channel bipolar tensor and 30 local complex phase coordinates. It implements deterministic candidate propagation under declared actions, the signed prior plus residual, configurable FSQ and an optional output STE surrogate. Its energy quantity depends on an explicit reference and weights. The current 64-class vocabulary uses experimental adapter-supplied linear contrasts, not grounded classical trigram identities.

The Cognitive Dataset v0.1 has a text schema, evidence and lineage validation, reviewed state projection and an actual bridge to Heart. The bridge does not synthesize action plans or collapse independent promote/restrain evidence. DDH, independent generation/restraint operators, automatic perception, grounded trigram/hexagram profiles, stochastic propagation and joint Mind–Heart training are not complete. The current NumPy implementation does not backpropagate into an LLM. The public v0.2 documents describe these artifacts, not a source release.

## 6. Practical sequence

Start with a small deterministic synthetic world, then a stochastic or non-conforming world, then longitudinal real-world data. A cross-sectional syndrome classifier is valuable for semantic grounding but insufficient evidence for longitudinal or causal dynamics. Avoid publishing any proprietary samples, models or information not authorized for release.

Keep the existing experimental OM/TCM line separate from the proposed new specification. A scalar-quantized state tensor, complex operations and five-node graph are candidate implementations, not mandatory technology.
