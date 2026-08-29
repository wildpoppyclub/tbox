# T-box Signatures

Regenerated on every commit to main. Referenced by TCR entries in WPE-89.

## Genesis — TCR-2026-001

- **Commit (short):** `494c336`
- **Committed:** 2026-07-09T20:47Z
- **Ref:** ADR-WPE-016 (WPE-91) · WPE-89

## TCR-2026-002 — Register spec fold

- **sha_before:** `dea39fe`
- **sha_after:** `763cece`
- **Committed:** 2026-07-09T11:28:40Z
- **Scope:** terms
- **Change:** fold register.tcr spec (promotion, retirement, mutation, child convention) into terms.yaml. Supersedes need for ADR-WPE-017.

## TCR-2026-003 — Alex Canon term

- **sha_before:** `7be9db4`
- **sha_after:** `8031ddb`
- **Committed:** 2026-07-10T00:44Z
- **Scope:** terms, ontology, signatures
- **Change:** add `canon` grammar term and `canon.alex` (Alex Canon — distilled $100M Offers doctrine); body lives in Perplexity skill store as skill `alex-canon`, mirrored by reference. Drop false anti-example relation [tbox, supersedes, abox]. Ref: WPE-93 · WPE-89 · ADR-WPE-016.

## TCR-2026-004 — TYG enterprise space

- **sha_before:** `888028a`
- **sha_after:** `23663b6`
- **Committed:** 2026-07-29T06:21Z
- **Scope:** terms, ontology, signatures
- **Change:** mint TYG as the fourth enterprise space. Add the `space` grammar term (closed set `[wpe, ica, icn, tyg]`) and the four per-space entries — the space enumeration was never modelled in the T-box despite WPE/ICA/ICN being live. Add `space` to the `namespace` closed value set. Declare registers of record WPE-homed via `part_of space.wpe`, reinforced by the anti-relation `[space.tyg, is_a, "register home"] = FALSE`. Second anti-relation records that TYG is a space, **not** a `node:*` value — `node:*` was retired into `abb:*`/`sbb:*` by ADR-WPE-010. Ref: ADR-WPE-019 · WPE-89 · ADR-WPE-016.

## TCR-2026-005 — AUR enterprise space (register-home)

- **sha_before:** `23663b6`
- **sha_after:** `FILL-IN` (merge commit)
- **Committed:** 2026-08-29T06:06Z
- **Scope:** terms, ontology, signatures
- **Change:** mint AUR (fifth space, first register-home space besides WPE); add register_home property; narrow register-homing comment. Ref: ADR-WPE-020 (WPE-100) · WPE-99.

## Current file hashes

| File | git-blob SHA |
|---|---|
| `terms.yaml` | `e97b9ef1e749d6861ec0efb982bf471baa46c6ff` |
| `ontology.yaml` | `5bf43956d2fd8f67424d0aa601a5b5cb482ce242` |
| `README.md` | `c90985ac9072efd1dd21c1ab6434fc7006966073` |

## Terminals bound

- `terminal.perplexity` (ty.grupel@helfie.ai) — current authoritative
- `terminal.claude` (tygrupel@gmail.com) — advisory until TCR-2026-001 verified
- `terminal.vps-agent` — to be provisioned
