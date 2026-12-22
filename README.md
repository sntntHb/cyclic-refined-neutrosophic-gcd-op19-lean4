# Complete Resolution of Open Problem 19: GCD Dichotomy in $`n`$-Cyclic Refined Neutrosophic Rings of Integers

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue)](https://lean-lang.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![unsolved-science PR #5014](https://img.shields.io/badge/unsolved--science-PR%20%235014-brightgreen.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5014) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542596.svg)](https://doi.org/10.5281/zenodo.25542596)

This folder contains a complete, machine-verified resolution of **Open Problem 19** from:

- A. Alrida Basheer, Katy D. Ahmad, and Rozina Ali, *"On Some Open Problems About n-Cyclic Refined Neutrosophic Rings And Number Theory"*, *Journal of Neutrosophic and Fuzzy Systems* (JNFS), Vol. 3, No. 2, pp. 37–42, 2022, DOI `10.54216/jnfs.030204`.

## Problem Statement (Verbatim, p. 39)

> **Open Problem 19:** Find an algorithm to compute GCD in the $`n`$-cyclic refined neutrosophic ring of integers?

Here $`\mathbb{Z}_n(I) = \{a_0 + a_1 I_1 + \dots + a_n I_n : a_i \in \mathbb{Z}\}`$ is the $`n`$-cyclic refined neutrosophic ring of integers (Definition [20], p. 37–38), with cyclic sub-indeterminacy multiplication $`I_i I_j = I_{(i+j) \bmod n}`$ where the residue class $`0 \bmod n`$ is represented by $`I_n`$. Divisibility and greatest common divisors follow the standard commutative-ring definition used in Ref. [25] (Ibrahim & Abobala, *Neutrosophic Sets and Systems* 45, 2021): $`d = \gcd(a, b)`$ iff $`d \mid a`$, $`d \mid b`$, and every common divisor $`c`$ of $`a`$ and $`b`$ divides $`d`$.

## Main Results

We prove a sharp dichotomy for all $`n \ge 1`$:

1. **Positive case ($`n = 1`$):** $`\mathbb{Z}_1(I)`$ is a Bézout ring and hence a GCD ring. Every pair $`x = x_0 + x_1 I_1`$, $`y = y_0 + y_1 I_1`$ in $`\mathbb{Z}_1(I)`$ has a GCD computed explicitly by
   $$d_0 = \gcd_{\mathbb{Z}}(x_0, y_0), \qquad d_1 = \gcd_{\mathbb{Z}}(x_0 + x_1, y_0 + y_1) - \gcd_{\mathbb{Z}}(x_0, y_0),$$
   together with explicit Bézout witnesses $`u, v \in \mathbb{Z}_1(I)`$ satisfying $`u x + v y = d`$.
2. **Negative case ($`n \ge 2`$):** $`\mathbb{Z}_n(I)`$ is **not** a GCD ring (and therefore not a Bézout ring). For every $`n \ge 2`$, the explicit pair of **regular (non-zero-divisor)** elements
   $$X_n = n^3, \qquad Y_n = n^3 - n(n - 1)\sum_{k=1}^n I_k \;\in\; \mathbb{Z}_n(I)$$
   has **no greatest common divisor** in $`\mathbb{Z}_n(I)`$: both $`C_1 = n`$ and $`C_2 = n^2 - (n - 1)\sum_{k=1}^n I_k`$ are common divisors of $`X_n`$ and $`Y_n`$, yet no element $`D \in \mathbb{Z}_n(I)`$ can simultaneously satisfy $`C_1 \mid D`$, $`C_2 \mid D`$, $`D \mid X_n`$, and $`D \mid Y_n`$.
3. **Algorithmic consequence:** No total algorithm computing $`\gcd(a, b)`$ in $`\mathbb{Z}_n(I)`$ can exist for any $`n \ge 2`$, even when inputs are restricted to pairs of regular (non-zero-divisor) elements.

## Files

- `CyclicRefinedNeutrosophicGCD.lean`: Standalone pure Lean 4 (`leanprover/lean4:v4.36.0`, `Init`-only, zero external imports) formalization of the ring $`\mathbb{Z}_n(I)`$, verification of Example (c) on p. 38, the explicit $`n = 1`$ GCD/Bézout algorithm, the uniform $`n \ge 2`$ regular counterexample family, and the dichotomy theorems.
- `lean-toolchain`: Specifies `leanprover/lean4:v4.36.0`.
- `verify_all.py`: Portable stdlib-only Python verification and hygiene audit script.
- `REPORT.md`: Full technical report including literature novelty audit, proof architecture, axiom audit, and verification output.

## Verification

Run the standalone Python verifier (which also invokes `lean` when available):

```bash
python verify_all.py
```

Or compile the Lean 4 proof directly:

```bash
lean CyclicRefinedNeutrosophicGCD.lean
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542596](https://doi.org/10.5281/zenodo.25542596)
- **Concept DOI (all versions):** [10.5281/zenodo.25542595](https://doi.org/10.5281/zenodo.25542595)
- **Zenodo Record:** https://zenodo.org/record/25542596
