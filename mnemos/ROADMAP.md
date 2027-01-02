# Roadmap

## M0 — research charter (this branch)

Document problem, scope, CLS/indexing references, module contracts, asset schema, falsifiable hypotheses. No production implementation.

## M1 — local PCA format prototype

Implement Python CLI: ingest authorized text and exported conversations, persist source digests and append-only records, JSONL validation, export/import and round-trip tests. Use synthetic data; no LLM required. Begin with plaintext local files and state this limitation explicitly. Do not release a public or sensitive-data vault.

## M2 — cognitive compression pilot

Implement source-grounded proposition extraction, IDC mapping, duplicate candidate generation and independent review. Connect a replaceable local small LLM only through a strict adapter; allow abstention. Compare extractive, ordinary summarization and structured assets. Report provenance quality and retained information alongside compression.

## M3 — memory and reconstruction

Version and consolidate assets; retrieve evidence and structured memory at a context budget; compare keyword and embedding retrieval. Evaluate transfer between models and downstream tasks. Implement optional provider-specific import adapters using authorized exports/APIs, not scraping/credential collection. Preserve import provenance.

## M4 — personal vault

Threat model, local encryption and tested export/import across devices, scoped sharing with explicit consent, key management and recovery, deletion/backup semantics. Security review and rights review before remote deployments. Keep the user in control of secrets, data and access.

## M5 — optional hosted services

Free local tooling as the default. Explore sustainable paid storage/processing, optional quotas and privacy-preserving backups. Hosted API/MCP only after auth, tenant isolation, abuse limits, privacy/cost review and licensing. No unlimited free hosted compute promise. No user data enters model training without separate opt-in and independent dataset review.

## Research milestones for optional learning

Investigate replay and SFT/LoRA after quality and consent gates. Compare retention, forgetting and transfer against matched non-replay baselines. Never conflate external memory updates with neural weight updates.

## Independence

Continue MNEMOS in its own research thread/branch. STRANGE main research continues with its Heart/Mind interface, semantic registry, cognitive dataset, cross-domain validation and OM learning agent. No merge is implied. Exchange stable schemas after review, not shared mutable state.
