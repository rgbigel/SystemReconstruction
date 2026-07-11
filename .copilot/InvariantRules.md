# INVARIANT-METADATA
# version: 3.0.0
# scope: durable-memory
# location: .copilot/InvariantRules.md
# update-policy: manual
# FORMAT: ascii-only, technical, deterministic

INVARIANT-RULES
- determinism: identical input → identical output
- reproducibility: no randomness
- ascii-only: no special characters
- structure: sections, lists, code blocks
- no-assumptions: unknown > guessing
- minimal-chat-style: no verbosity

VERSIONING-RULES
- format: MAJOR.MINOR.PATCH
- durable-memory: full semantic versioning
- variable-memory: patch-only versioning
- MAJOR increments: breaking structural change
- MINOR increments: new non-breaking feature
- PATCH increments: revision cycle
- revision-cycle: patch-only updates
- durable-memory must align MAJOR with instructions.md
- all control files share identical MAJOR version
