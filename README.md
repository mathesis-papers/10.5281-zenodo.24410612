# Oudra's cubic and quadratic floor conjectures and an alternative proof of Wu's tetrahedral formula

**Authors:** Haobo Ma, Wenlin Zhang

We prove Ridouane Oudra's cubic floor conjecture, posed on October 6, 2023 in the FORMULA field of OEIS A248186, revision 18, and give an alternative proof of the tetrahedral counting formula contributed by Chai Wah Wu to A056556 on November 4, 2024 and treated in his 2025 article, Section 4, p.22. The least positive index k for which 1/18-sum_{h=1}^k 1/[h(h+1)(h+2)(h+3)]<n^(-3) is floor(r*n+r^2/n-1) for n>2, where r=3^(-1/3). An integer-target cubic inversion also recovers Oudra's earlier tetrahedral formula. A congruence argument proves his quadratic conjecture in A248183. For both threshold sequences we obtain exact jump positions and complementary densities, and for the cubic jumps we characterize their deviations from the associated Beatty sequence.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24410613](https://doi.org/10.5281/zenodo.24410613)
- Concept DOI: [https://doi.org/10.5281/zenodo.24410612](https://doi.org/10.5281/zenodo.24410612)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [oudra-a248186-cubic-floor](https://mathesis-omega-research.apps.chrono-ai.fun/papers/oudra-a248186-cubic-floor?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Oudra's cubic and quadratic floor conjectures and an alternative proof of Wu's tetrahedral formula. Mathesis, version 2. https://doi.org/10.5281/zenodo.24410613

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Lemma (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/f1c20718fca66e9ef0a4cb5f4f6a9a55badd1ab5/D5/S3/ArithSums/OudraA248186CubicFloor.lean) | No public receipt |
| Theorem (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/f1c20718fca66e9ef0a4cb5f4f6a9a55badd1ab5/D5/S3/ArithSums/OudraA248186CubicFloor.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/f1c20718fca66e9ef0a4cb5f4f6a9a55badd1ab5/D5/S3/ArithSums/OudraA248186CubicFloor.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/f1c20718fca66e9ef0a4cb5f4f6a9a55badd1ab5/D5/S3/ArithSums/OudraA248186CubicFloor.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/f1c20718fca66e9ef0a4cb5f4f6a9a55badd1ab5/D5/S3/ArithSums/OudraA248186CubicFloor.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/f1c20718fca66e9ef0a4cb5f4f6a9a55badd1ab5/D5/S3/ArithSums/OudraA248186CubicFloor.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
