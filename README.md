# STRANGE
### A Prior-Guided Architecture for Exploring Possible Futures

**Research specification v0.2 — 30 December 2026**

*Cognitive Induction & Structured Dynamics*

> The objective is not merely to predict a future, but to explore, constrain, evaluate and learn the space of possible futures.

STRANGE is a research program investigating whether structured inductive biases inspired by the East Asian philosophy of change (*Yijing*, or the *Book of Changes*) can improve predictive representation learning, information compression and reasoning under incomplete observation.

Its central proposal is to construct a finite, structured possibility space **before** receiving an observation. Evidence constrains that space; a learned dynamical model evaluates how admissible states could evolve. A missing observation is not replaced by an invented fact. Instead, the model retains the alternative hypotheses that remain compatible with the evidence.

The name is inspired by Doctor Strange's fictional exploration of alternative futures in the Marvel Cinematic Universe. The engineering references include Joint-Embedding Predictive Architectures (JEPA), structured quantization, state-space modeling and set-valued inference. The philosophical inspiration is not evidence of supernatural prediction, and the project is independent of Marvel and the JEPA research teams.

## What is new in v0.2

- **Danh–Định–Hệ (DDH):** a proposed cognitive protocol for concept identification, definition (intension and extension), and classification within a declared scheme. It belongs to Mind, not to the invariant numerical Core.
- **Evidence-grounded cognition:** a versioned record contract, independent review, six correctness gates, and a state-projection interface that preserves unknownness and ambiguity.
- **Heart reference:** an internal CPU/Python/NumPy reference with 24 state-evidence channels, 30 phase coordinates, adaptive signed dynamics, finite possibility enumeration and bit-packed FSQ observations.
- **Compositional semantics:** a research plan for grounding trigram lines, the eight macrostates and 64 ordered transition classes; neither the semantic encoder nor a trained Mind is complete.
- **Verification:** the internal Heart and Cognitive Dataset reference suites passed 16/16 and 20/20 automated tests respectively on 30 December 2026. This is software verification, not empirical or clinical validation.

See the [change log](CHANGELOG.md) for scope and limitations.

## Core principles

| Principle | Proposed computational role |
| --- | --- |
| Danh–Định–Hệ | Identify, define and classify concepts before structured induction. |
| Change (*Biến dịch*) | Model a system and its context as evolving, rather than inherently static. |
| Heaven–Earth–Human (*Tam Thể*) | Represent an enveloping context, a supporting substrate and a focal system relative to a specified subject. |
| Yin–Yang | Encode relative polarity using independent channels, preserving coexistence and missingness. |
| Eight Principles (*Bát cương*) | Quantize state descriptions using four paired, non-exclusive dimensions. |
| Five Phases (*Ngũ hành*) | Quantize the nature of movement and influence using anchored dynamical phases. |
| Generation and restraint (*Sinh–Khắc*) | Supply a soft, signed interaction prior that can be corrected by data. |
| Eight trigrams and 64 ordered pairs | Provide an experimental vocabulary of macrostates and macro-transitions. |

For this project, these are **proposed computational interpretations**, not assertions that every natural or social system obeys an ancient doctrine.

## Architecture

```mermaid
flowchart TD
    X["Observations + focal subject + question"] --> P["External perception / interchangeable encoders"]
    P --> D["Mind: Danh–Định–Hệ cognitive protocol"]
    G["Versioned ontology + domain anchors"] --> D
    D --> M["Mind: Cognitive & domain induction"]
    M --> Q["Structured quantizer + masks + evidence"]
    Q --> H["Heart: structured dynamics & consistency"]
    C["A priori possibility vocabulary"] --> H
    H --> R["Macrostates & possible transition classes"]
    R --> O["Domain readout & evidence audit"]
    O -. "New observations, review & correction" .-> D
    O -. "Observed transitions & correction" .-> H
```

**Perception** is a replaceable dependency. **Mind** owns the cognitive protocol and grounded induction. **Heart** owns numerical state propagation and model-relative possibility reasoning. The domain adapter supplies semantics, anchors, applicability, validated hard constraints and readout. An LLM is not the invariant Heart, and a shared architecture does not imply transferable trained weights. The diagram presents the intended integrated system, not a completed end-to-end model.

## Why 64?

An experimental macrostate encoder maps each state to one of eight codes. A prospective trend relates an initial code to an end code at a specified prediction horizon: eight times eight gives 64 ordered classes. Each class can contain many trajectories, durations, magnitudes and mechanisms. The three binary axes have not yet been established. Line-level and trigram-level semantics must be grounded independently and tested for compositional consistency. This temporal interpretation is a STRANGE design proposal, not a claim about the original meaning of traditional hexagrams.

## When evidence is absent

If Heaven or Earth is entirely unknown, Heart should keep a set of possible boundary effects, propagate compatible trajectories, apply independently justified constraints, and report the remaining set. Where probabilities can be learned and calibrated, they may supplement the set, but possibility is not probability.

## Read the research

| Document | Purpose |
| --- | --- |
| [Research foundations](THEORY.md) | Philosophical interpretation, axioms and open questions. |
| [Formal specification](FORMAL_SPEC.md) | State representation, quantization, phase interactions and set-valued inference. |
| [Cognitive protocol](COGNITIVE_PROTOCOL.md) | Danh–Định–Hệ, concept grounding and controlled LLM workflow. |
| [Cognitive dataset](DATASET_SPECIFICATION.md) | Evidence model, review gates and state projection. |
| [Architecture and training](ARCHITECTURE.md) | Mind, Quantizer, Heart, interfaces and learning pipeline. |
| [Evaluation protocol](EVALUATION.md) | Hypotheses, matched baselines, metrics and falsification criteria. |
| [Roadmap](ROADMAP.md) | Staged research milestones and acceptance gates. |
| [Illustrative example](EXAMPLE.md) | An inspectable synthetic case of completely missing boundary conditions. |
| [References](REFERENCES.md) | Selected scientific and philosophical starting points. |
| [Change log and verification](CHANGELOG.md) | Versioned milestones, reported internal tests and limitations. |
| [Community participation](CONTRIBUTING.md) | How to discuss, challenge or propose experiments. |

## Status and scope

**Research specification with an internal reference implementation; not a validated world model.** The numerical Heart v0.1 and data-contract v0.1 are internal development snapshots. The 206-parameter Heart reference supports 54 numerical state coordinates, not a complete semantic model. Its controlled synthetic operator-recovery experiments and unit tests are not evidence of predictive superiority or clinical utility. The cognitive specification has 13 illustrative, non-training fixtures (26 claims, 46 source spans); no training-eligible corpus or trained Mind exists yet. The DDH workflow, independent generation/restraint dynamics and grounded trigram semantics remain research proposals.

This public documentation update contains no source-package release, proprietary weights, patient records, training datasets or clinical decision tool. The reconciled source release, licensing and attribution require maintainer review. Quantization gain, cross-domain transfer, external predictive validity and intervention effectiveness remain open.

## Community

Constructive criticism, competing formalizations, negative results and reproducible benchmark proposals are particularly welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

Public reading is encouraged. Reuse permissions and author attribution will be finalized by the project's rights holders; no open-source or open-content license is asserted in this draft.
