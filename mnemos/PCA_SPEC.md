# Personal Cognitive Asset (PCA) — draft format

Version: 0.1. This is a proposed interchange format, not an accepted industry standard. The .pca extension is provisional. Do not represent this draft as an implemented secure container.

## Proposed logical package

```
asset.pca/
  manifest.json
  sources/index.jsonl
  records/concepts.jsonl
  records/claims.jsonl
  records/episodes.jsonl
  records/procedures.jsonl
  records/frameworks.jsonl
  records/revisions.jsonl
  evidence/index.jsonl
  attachments/                 # optional, user-authorized files
  policy.json
  integrity.json
```

Each entity carries a stable ID, schema version, creation/modification time, status, source lineage, sensitivity/access designation and optional version predecessor. Source records carry kind (document, conversation, generated answer, personal note), origin metadata, declared rights and content digest. Evidence anchors refer to a source version and byte or character offsets with an explicitly declared encoding. A hash proves integrity, not authenticity or factual validity.

Claim records distinguish observations, source-reported claims, interpretations, hypotheses, personal views and procedures; permit uncertainty, scoped polarity, conflicts and reviewer decisions. User-generated and model-generated material must remain distinguishable. A reviewed note does not become an independently verified fact; training eligibility is false by default.

IDC concept records carry identification, definition/intension, extension, classification scheme, alternative interpretations, examples, counterexamples and unresolved fields. Use stable IDs across revisions and do not force one classification where multiple are warranted.

Manifest should include asset ID, format version, export timestamp, included/omitted record counts, source dependencies, review state, policy summary and integrity algorithm. Policy specifies intended audience and permissions, but a portable artifact cannot enforce downstream recipient conduct by itself. Private notes and unreleased originals must be excluded from a share by default; include only explicitly selected records and permissible evidence. Supply offline human-readable export as well as machine-readable JSONL.

## Compression contract

Proposed compressor outputs a reduced representation, explicit mapping to original evidence, and loss report. Semantic compression is lossy unless reversibility has been demonstrated for a specific representation. Preserve the original or a user-managed authorized reference by default. Report omitted information, unresolved conflicts, unsupported inference and source dependencies. A portable context package must not silently imply that unavailable sources were included.

## Minimum trust gates before release

- Schema validation and deterministic import/export.
- Verified hashes, content-addressed source IDs, revision integrity.
- Safe archive extraction (no traversal or symlink escape; limits on files/decompressed size).
- Fail closed for unsupported versions, invalid schema, corrupt evidence and unsafe content.
- Encryption/key recovery and authenticated sharing designed and tested before any hosted vault.
- Data no-training default, consent and separation of private vs shareable views.
- Attribution and rights checks; no broad claim of copyright transfer.
