# STRANGE
### A Prior-Guided Architecture for Exploring Possible Futures

**Research specification v0.1 — December 2026**

> The objective is not merely to predict a future, but to explore, constrain, evaluate and learn the space of possible futures.

STRANGE is a research program investigating whether structured inductive biases inspired by the East Asian philosophy of change (*Yijing*, or the *Book of Changes*) can improve predictive representation learning, information compression and reasoning under incomplete observation.

Its central proposal is to construct a finite, structured possibility space **before** receiving an observation. Evidence constrains that space; a learned dynamical model evaluates how admissible states could evolve. A missing observation is not replaced by an invented fact. Instead, the model retains the alternative hypotheses that remain compatible with the evidence.

The name is inspired by Doctor Strange's fictional exploration of alternative futures in the Marvel Cinematic Universe. The engineering references include Joint-Embedding Predictive Architectures (JEPA), structured quantization, state-space modeling and set-valued inference. The philosophical inspiration is not evidence of supernatural prediction, and the project is independent of Marvel and the JEPA research teams.

## Core principles

| Principle | Proposed computational role |
| --- | --- |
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
    X["Observations + focal subject + question"] --> A["Intake & domain grounding"]
    A --> M["STRANGE Mind"]
    M --> Q["Structured quantizer"]
    Q --> H["STRANGE Heart"]
    P["A priori possibility space"] --> H
    H --> R["Admissible futures & transition classes"]
    R --> O["Domain readout & evidence audit"]
    O -. "Observed outcomes and corrections" .-> H
```

- **Mind:** domain-conditioned perception, semantic extraction, context and phase grounding.
- **Quantizer:** feature, state and action compression with independent evidence masks.
- **Heart:** structured latent dynamics, phase interactions, set-valued feasibility reasoning and adaptive learning.
- **Domain adapter:** domain-specific semantics, constraints, calibration and readout; it does not secretly implement the entire predictor.

Heart is intended to be modality- and domain-agnostic in architecture. Cross-domain reuse of identical trained weights is a stronger **unproven** hypothesis.

## Why 64?

An experimental macrostate encoder maps each state to one of eight codes. A prospective trend relates an initial code to an end code at a specified prediction horizon: eight times eight gives 64 ordered classes. Each class can contain many trajectories, durations, magnitudes and mechanisms. The three binary axes have not yet been established. This temporal interpretation is a STRANGE design proposal, not a claim about the original meaning of traditional hexagrams.

## When evidence is absent

If Heaven or Earth is entirely unknown, Heart should keep a set of possible boundary effects, propagate compatible trajectories, apply independently justified constraints, and report the remaining set. Where probabilities can be learned and calibrated, they may supplement the set, but possibility is not probability.

## Read the research

| Document | Purpose |
| --- | --- |
| [Research foundations](THEORY.md) | Philosophical interpretation, axioms and open questions. |
| [Formal specification](FORMAL_SPEC.md) | State representation, quantization, phase interactions and set-valued inference. |
| [Architecture and training](ARCHITECTURE.md) | Mind, Quantizer, Heart, interfaces and learning pipeline. |
| [Evaluation protocol](EVALUATION.md) | Hypotheses, matched baselines, metrics and falsification criteria. |
| [Roadmap](ROADMAP.md) | Staged research milestones and acceptance gates. |
| [Illustrative example](EXAMPLE.md) | An inspectable synthetic case of completely missing boundary conditions. |
| [References](REFERENCES.md) | Selected scientific and philosophical starting points. |
| [Community participation](CONTRIBUTING.md) | How to discuss, challenge or propose experiments. |

## Status and scope

**Early-stage research proposal.** The framework is not a validated universal world model. A demonstration in an application domain does not establish the validity of every proposed prior. The example is a transparent synthetic illustration, not the trained STRANGE model.

This documentation release contains no proprietary model weights, patient records, training datasets, or clinical decision tool. Clinical or operational deployment requires independent evidence, governance and appropriate safeguards.

## Community

Constructive criticism, competing formalizations, negative results and reproducible benchmark proposals are particularly welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

Public reading is encouraged. Reuse permissions and author attribution will be finalized by the project's rights holders; no open-source or open-content license is asserted in this draft.
