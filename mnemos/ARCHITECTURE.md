# MNEMOS architecture v0.1

## Functional analogy to CLS

The fast system records events without updating model weights; the slower learning process integrates and tests accumulated experiences. Hippocampal indexing inspires links from a distilled record to the evidence needed to reconstruct context. CLS is a scientific inspiration, not proof of a one-to-one mapping between brain regions and software components.

```
User-authorized exports / local documents / agent output
                     |
              Source intake and hashing
                     |
      Immutable source versions + access policy
                     |
             Fast episodic memory
                     |
      Extraction --> IDC normalization --> Review
                     |                     |
          Contradiction and lineage <------+
                     |
               Consolidation
                     |
         Versioned cognitive asset packs
                     |
          Retrieval / context adaptation
                     |
         User's chosen local or remote LLM
                     |
       Optional curated replay / model training
```

## Responsibilities

| Module | Responsibility |
|---|---|
| Intake | Parse supported formats with consent; preserve timestamps, author/role, source IDs and rights declarations. |
| Episodic memory | Store distinct events and full available source records with hashes and position anchors. |
| Cognitive compressor | Extract atomic propositions and concepts, normalize with IDC, find exact and semantic duplicates, surface conflicts, link each derived record to source evidence. |
| Review and revision | Keep proposals separate from reviewed source reports, interpretations and hypotheses. Never equate a statement's provenance with truth. |
| Consolidator | Produce versioned concepts, procedures and generalizations while protecting counterexamples, exceptions, uncertainty and minority perspectives. |
| Vault | Local ownership/control, export, selective share, migration, optional encrypted backup and retention/deletion controls. |
| Readout | Retrieve and adapt bounded context to a chosen model; distinguish externally supplied memory from parametric memory. |
| Optional learning | Curated replay and comparative SFT/LoRA experiments only on independently approved, rights-cleared data; never automatic. |

All named modules are proposed. No claim that the "compressor" reproduces human memory or improves a predictive model before testing.

## Cognitive assets

Store six separable record classes: semantic knowledge, episodes, procedures/skills, reasoning patterns (user-visible methods, not model hidden reasoning), personal frameworks, and belief revisions. Distinguish user-confirmed personal views from assistant suggestions. Never infer a person's private traits or beliefs from a chatbot response without review.

An asset can be reorganized, versioned, transferred with explicit consent, revoked from a local workspace or restored from an authorized archive. A recipient gets only the exported subset, not automatic access to the source account. The term "personal asset" refers to technical possession and control, not a blanket legal determination of IP ownership in third-party sources or generated content.

## Evaluation

Research hypotheses: structured consolidation should reduce redundant context bytes/tokens while retaining independently judged task-relevant claims, exceptions and provenance; retrieval should maintain or improve unseen-task performance at a matched context budget. Neither hypothesis is assumed proven.

Compare with uncompressed history, ordinary summaries, keyword search and standard embedding RAG using the same model, source set, context budget and task split. Record:
- source byte count, source token count, asset payload and index/storage overhead separately; do not conflate context savings with total disk compression;
- evidence span validity, independent entailment, claim coverage, counterexample/conflict retention, abstention, false merge rate and source lineage;
- retrieval recall/precision, downstream answer quality, latency, memory and compute cost;
- import/export round trip, hash integrity and schema migration, access-control leakage and recovery;
- continual learning evaluation (old and new task performance) only when optional replay/fine-tuning is actually performed.

Use synthetic fixtures first; then rights-cleared, consented datasets, separated by source family and derivative lineage. Report failure cases and trade-offs, not just average compression ratio.

## Privacy and deployment limits

Local-first by default; no upload, public sharing, cloud inference or model training without a separate opt-in. Source content is untrusted: isolate parsers, disallow arbitrary executable payloads, require safe extraction paths and bounded resources, do not let embedded prompts authorize tool use. Threat model source poisoning, prompt injection, hostile archives, credential exposure, cross-account access, insecure backups, export leakage and lost keys. Remote services require explicit consent, authenticated and isolated tenants, transport and storage protection, key management, deletion semantics, quota/rate limits, audits and independent security review. No PHI or confidential clinical records in the pilot.
