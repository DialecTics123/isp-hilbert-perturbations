# Cyclic roots, spectra and perturbations of Hilbert-space operators

**3 December 2026** · **[Manuscript (PDF)](paper.pdf)** · **[LaTeX source](paper.tex)** · **[License (CC BY 4.0)](LICENSE)**

> [!IMPORTANT]
> **AI-Generated Draft & No-Authorship-Claim Notice**
>
> - **Unverified proposed proofs:** All mathematical derivations, parameter schedules and prose in this repository were generated and cross-checked by AI agents (Codex and Gemini). The human initiator (`Dialectics`, [@DialecTics123](https://github.com/DialecTics123)) is **not** a specialist in operator theory and has **not** independently read through and verified all functional-analytic details by hand. Until audited line-by-line by human specialists or formalized in Lean 4, treat Theorems 1.1–1.4 strictly as **proposed proofs**, not established results.
> - **No claim of authorship or priority (open handover):** The initiator does **not** claim this work as a personal scholarly achievement, asserts **no claim of personal authorship, co-authorship or academic priority**, and will **not** submit this unverified draft to peer-reviewed journals so as not to burden refereeing queues. Any mathematician, early-career researcher, doctoral student or volunteer formalization team (e.g. via [Proofs and People](https://proofsandpeople.org/)) is welcome to verify, simplify, correct, formalize in Lean 4 or extend these arguments—and to publish the resulting human-verified scholarship **under the authorship of the human researchers who perform that work**, without listing `Dialectics` (`@DialecTics123`) as a co-author (requiring only an honest provenance/AI acknowledgement citing this public repository and its upstream sources).

Can a bounded operator on complex Hilbert space have only the two trivial closed invariant subspaces while its square splits into two identical summands? Conditional on the finite-block replication construction in [Hexagon 2612.00240v1](https://hexagonmath.org/2612.00240v1), this preprint constructs such examples simultaneously for every integer power $r \ge 2$ over a single base operator, proves that every admissible run of the concrete replication tower forces the singleton spectrum $\{0\}$, and establishes sharp finite-rank perturbation and Calkin-distance results.

## Main results

| Theorem | Summary |
| --- | --- |
| **1.1** | For one norm-one quasinilpotent base $`Q_*`$, every cyclic root $`W_r(Q_*)`$ ($r \ge 2$) on $H^{\oplus r}$ is transitive while $`W_r(Q_*)^r = Q_*^{\oplus r}`$ admits a continuum of reducing half-spaces (answering questions of Halmos and Pearcy for $r = 2$). For $`W = W_2(Q_*)`$ and $p(z) = az^2 + bz + c$ ($a \ne 0$), $p(W)$ is transitive if and only if $b \ne 0$, and has a continuum of reducing half-spaces when $b = 0$. Both $`W_2(Q_*)`$ and $`W_2(-Q_*)`$ are transitive, and $`Q_*`$ has no bounded $r$th root on $H$. |
| **1.2** | Every admissible run of the concrete replication tower has spectrum $\{0\}$, with recursive block-power decay $\alpha_n \le \alpha_{n-1}^{4/3} \to 0$. Consequently no parameter schedule in the unshifted replication scheme can produce a disk or nonsingleton spectrum. |
| **1.3** | Every nonzero rank-one perturbation of $`Q_*`$ or $`W_r(Q_*)`$ produces infinitely many distinct nonzero eigenvalues accumulating at $0$ and an invariant half-space, whereas an entire complex line of rank-two perturbations consists of operators similar to the unperturbed operator. More generally, under minimal exponential resolvent type $\log \max_{|z|=R} \|(I - zS)^{-1}\| = o(R)$, a quasinilpotent operator $S$ has a nontrivial closed invariant subspace if and only if some nonzero rank-one perturbation remains quasinilpotent. |
| **1.4** | Orthogonal sums of finite-dimensional nilpotent blocks approximate $`Q_*`$ and $`W_r(Q_*)`$ within any prescribed positive singular-value envelope (giving zero trace-class quasicentral modulus). Every normalized cyclic root $`W_r(Q_*)`$ has exact operator-norm distance $1/2$ both to the essentially normal class $\mathcal E$ and to the union $\mathcal H_+ \cup \mathcal H_-$ of essentially hyponormal and cohyponormal operators, while the selected base satisfies $49/101 \le \operatorname{dist}(Q_*, \mathcal H_+ \cup \mathcal H_-) \le \operatorname{dist}(Q_*, \mathcal E) \le 1/2$ (and approaches $1/2$ along a parameter family). |

## Assumptions and verification scope

The mathematical input is the **paper construction in Sections 2–5 of v1** of Claude (Anthropic), *A counterexample to the invariant subspace problem on $\ell^2$*. In particular, Theorem 1.2 relies on the explicit single-step link matrices in the paper construction. The upstream Lean 4 development formalizes the original existence theorem and documents differences between the formalized limit passage and the paper version. Theorems 1.1–1.4 in this repository are AI-generated paper proofs cross-checked across separate AI agents, with **no independent verification by a human specialist** and **no Lean 4 formalization of their own**. Full provenance, AI disclosures and the open handover policy appear in Section 7 of [`paper.pdf`](paper.pdf).

- [Upstream preprint, v1 (Hexagon 2612.00240v1)](https://hexagonmath.org/2612.00240v1)
- [Upstream Lean 4 development (`anthropics/formal-math`)](https://github.com/anthropics/formal-math/tree/main/isp-hilbert-spaces)
- [Documented paper-vs-Lean differences (`DEVIATIONS.md`)](https://github.com/anthropics/formal-math/blob/main/isp-hilbert-spaces/DEVIATIONS.md)

## Files and build

| File | Description |
| --- | --- |
| [`paper.pdf`](paper.pdf) | Typeset English preprint (14 pages) |
| [`paper.tex`](paper.tex) | Self-contained LaTeX source, including bibliography |
| [`README.md`](README.md) | Repository overview, disclaimers and open collaboration guide |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 International (CC BY 4.0) |

With `pdflatex`, AMS-LaTeX, `geometry` and Latin Modern installed, build `paper.pdf` from the repository root with two passes to resolve cross-references:

```sh
pdflatex -interaction=nonstopmode -halt-on-error paper.tex
pdflatex -interaction=nonstopmode -halt-on-error paper.tex
```

## Call for collaborators and open tasks

Contributions from operator theorists, [Proofs and People](https://proofsandpeople.org/) participants and Lean 4 formalizers are warmly invited. When opening an issue or pull request, please cite the theorem, lemma or open problem number, pinpoint the estimate under review, and attach a self-contained argument, simplification, counterexample or Lean file where available.

1. **Independent specialist audit.** Check the tensor-factorized link-matrix bound in Theorem 1.2 (§2.2), the simultaneous diagonalized schedule across all $r \ge 2$ in Theorem 1.1 (§3), and the Calkin-distance bounds in Theorem 1.4 (§5). Shorter proofs or concrete counterexamples to any step are equally welcome.
2. **Formalize the finite-level cyclic chain in Lean 4.** Working against the pinned upstream toolchain (`Lean 4.34.1` and its pinned `mathlib` in [`isp-hilbert-spaces`](https://github.com/anthropics/formal-math/tree/main/isp-hilbert-spaces)), formalize the $rq$-dimensional cyclic nilpotent chain $U = W_r(S)$ in §3.1, establish the endpoint range inclusions and finite-level reach bound, and bridge §2.2 to the upstream matrix definitions.
3. **Formalize Theorems 1.1–1.4.** Modular targets that can be claimed independently include: (a) the limit passage for cyclic roots and intrinsic quasinilpotency; (b) the Hadamard-factorization single-amplitude rank-one criterion under minimal exponential type (§4); and (c) the singular-value envelope and exact $1/2$ Calkin-distance equality (§5).
4. **Investigate Open Problems 6.1–6.3** (see Section 6 of [`paper.pdf`](paper.pdf)):
   - *Problem 6.1 (All analytic germs / powers on one base):* Is there $Y \in \mathcal B(\ell^2)$ such that $f(Y)$ is transitive for every nonconstant holomorphic germ $f$ at $0$ (in particular, all $Y^k$ for $k \ge 1$)? Section 6 records the finite-level dimension obstruction already arising at $k = 2$.
   - *Problem 6.2 (Order-one positive exponential type endpoint):* Can a transitive quasinilpotent $S \in \mathcal B(\ell^2)$ whose resolvent $(I - zS)^{-1}$ has order $1$ and finite positive exponential type admit a nonzero rank-one perturbation $S + F$ that remains quasinilpotent? Section 6 derives the exact moment-functional boundedness criterion valid for all resolvent orders $< 2$.
   - *Problem 6.3 (Nonsingleton connected spectrum):* Does there exist a bounded transitive operator on $\ell^2$ whose spectrum contains at least two points (e.g. a closed disk of positive radius)? Theorem 1.2 rules this out for every admissible run of the unshifted replication tower.

---

This manuscript is released under [CC BY 4.0](LICENSE) with **no claim of personal authorship or academic priority** by the initiator (`Dialectics`, `@DialecTics123`). When adapting, formalizing or publishing human-verified follow-ups, please credit this public repository, the AI involvement and the upstream sources in a provenance/acknowledgement note and identify your changes; listing the repository initiator as a co-author is neither required nor expected.
