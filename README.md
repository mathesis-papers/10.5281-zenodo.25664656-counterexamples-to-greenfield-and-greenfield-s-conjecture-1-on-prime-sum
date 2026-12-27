# Counterexamples to Greenfield and Greenfield's Conjecture 1 on prime-sum pairings

**Authors:** Haobo Ma, Wenlin Zhang

We refute the sufficiency assertion in Greenfield and Greenfield's Conjecture 1 (Journal of Integer Sequences 1 (1998), Article 98.1.2, “Conjectures”) by counting indices modulo a prime. For f(n) = n² + 2, the polynomial f(x) + f(y) is irreducible and has content one, yet no positive even prefix of the sequence admits a pairing with all sums prime. For every odd prime p we give a polynomial satisfying the same algebraic conditions for which at most a fraction 2/p of any prefix can be paired. We also prove necessity for nonconstant polynomials and identify the constant exception.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25664657](https://doi.org/10.5281/zenodo.25664657)
- Concept DOI: [https://doi.org/10.5281/zenodo.25664656](https://doi.org/10.5281/zenodo.25664656)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [greenfield-greenfield-conjecture-one-refutation](https://mathesis-omega-research.apps.chrono-ai.fun/papers/greenfield-greenfield-conjecture-one-refutation?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Counterexamples to Greenfield and Greenfield's Conjecture 1 on prime-sum pairings. Mathesis, version 1. https://doi.org/10.5281/zenodo.25664657

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ee4601fbbbdee9b9942514460e812a4bc5b6a07b/D5/S0/Certificates/Polynomials/GreenfieldCBRefutation.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ee4601fbbbdee9b9942514460e812a4bc5b6a07b/D5/S0/Certificates/Polynomials/GreenfieldCBRefutation.lean) | No public receipt |
| Proposition (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ee4601fbbbdee9b9942514460e812a4bc5b6a07b/D5/S0/Certificates/Polynomials/GreenfieldCBRefutation.lean) | No public receipt |
| Proposition (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ee4601fbbbdee9b9942514460e812a4bc5b6a07b/D5/S0/Certificates/Polynomials/GreenfieldCBRefutation.lean) | No public receipt |
| Proposition (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ee4601fbbbdee9b9942514460e812a4bc5b6a07b/D5/S0/Certificates/Polynomials/GreenfieldCBRefutation.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
