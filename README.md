# wildpoppyclub/tbox

Canonical T-box for Wild Poppy Engineering multi-terminal orchestration.

## What lives here

Three things. No code. No prompts. No skills. No adapters.

1. **`terms.yaml`** — the taxonomy. Every T-box term with its definition, closed value set (if any), and namespace.
2. **`ontology.yaml`** — the relationships between terms. What is-a, what has-a, what governs what, what mirrors what.
3. **`SIGNATURES.md`** — the SHA registry. Each term and each relation has a stable content hash. Terminals verify against these.

## What does NOT live here

- System prompts → each terminal owns its own operator config.
- Skill bodies → Perplexity skill store, mirrored by reference only.
- Adapters, cron code, MCP servers → separate repos.
- Grammars, register schemas, verification prompts → all folded into `terms.yaml` as terms with values.

## Version

T-box version = short SHA of `main`. That SHA is what every terminal reports on session preamble.

## Governance

Every change to `terms.yaml`, `ontology.yaml`, or `SIGNATURES.md` is a TCR under **WPE-89** (Skills.md Schema (T-box) Register). No exceptions.

Governing ADR: **ADR-WPE-016** (Proposed).
