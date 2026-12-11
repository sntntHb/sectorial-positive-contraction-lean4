# Negative Resolution of Problems 2 and 7: Positive Contractive Semigroups on UMD-Banach Lattices Failing $\mathcal{R}$-Sectoriality (`arXiv:1407.1142`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4737](https://img.shields.io/badge/unsolved--science-PR%20%234737-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4737)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990780.svg)](https://doi.org/10.5281/zenodo.24990780)
[![Verify Lean 4](https://github.com/sntntHb/sectorial-positive-contraction-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/sectorial-positive-contraction-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) negative resolution of **Problem 2** (bounded $H^{\infty}$-calculus, bounded imaginary powers, $\mathcal{R}$-analyticity) and **Problem 7** (strict and loose UMD dilations) in Stephan Fackler, *Regularity Properties of Sectorial Operators: Counterexamples and Open Problems* (`arXiv:1407.1142`, `ARXM-30153`).

## Main Result

On the complex UMD-Banach lattice $X = (X_0, \lVert \cdot \rVert')$ obtained from $X_0 = \ell_2(\mathbb{N}) \oplus_4 \ell_4(\mathbb{N})$ via the canonical semigroup-orbit lattice renorming $\lVert x \rVert' = \sup_{t \ge 0} \lVert T(t) \lvert x \rvert \rVert_{X_0}$, the direct-sum $2 \times 2$ upper-triangular operator

$$
A = \bigoplus_{m=1}^{\infty} \begin{pmatrix} 2^{2m-1} & -2^{2m-1} \\ 0 & 2^{2m} \end{pmatrix}
$$

is invertible and sectorial with $\omega(A) = 0$ and generates a **positive contractive analytic $C_0$-semigroup** $(T(t))_{t \ge 0}$ on $X$, yet at $q_m = -2^{2m-1}$ satisfies $\mathcal{R}_X\{q_m R(q_m, A) : 1 \le m \le N\} \ge \frac{1}{12} N^{1/4} \to \infty$ (pointwise for every Rademacher sign vector). Thus $A$ is not $\mathcal{R}$-sectorial, simultaneously refuting $\mathcal{R}$-analyticity, BIP, bounded $H^{\infty}$-calculus (**Problem 2**), and both strict and loose UMD dilations (**Problem 7**).

*Scope note:* Completely disjoint from Problem 6 (loose $L^p$ semigroup dilations, open PR `#3236`).

## Files

- [`SectorialCounterexample.lean`](SectorialCounterexample.lean) — 1,236-line standalone pure Lean 4 (`Init`-only) formalization (16 core theorems, 11 with zero axioms `[]`).
- [`verify_all.py`](verify_all.py) — portable stdlib-only exact rational and numerical verifier.
- [`REPORT.md`](REPORT.md) — complete mathematical proof and verification summary.

## Verification

```bash
lean SectorialCounterexample.lean
python verify_all.py
```

Requires Lean 4 `v4.36.0` and Python 3.10+.
