# An AI-written proof that rank equals analytic rank for every elliptic curve over Q

## About

Title : On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over Q

Links :

- <https://github.com/openai/math/blob/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/paper.pdf>
- <https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture>
- <https://math.mit.edu/~drew/openai-bsd/> (independent Lean checks)

Company : OpenAI

Date : 12/19/2026

## Synthesis

**TLDR**

OpenAI posted an 896-page preprint claiming that for every elliptic curve over Q, the number of independent rational points (the rank) equals the order of vanishing of its L-function at s = 1. This is the rank half of the Birch and Swinnerton-Dyer (BSD) conjecture, the form stated in the Clay Millennium problem. A Lean version of the main theorem compiles and passed 48 independent checks at MIT. The 896 pages themselves have no public expert review yet, and the exact leading coefficient of the full BSD formula is not determined in general.

**The problem in plain words**

An elliptic curve over Q is a curve such as y^2 = x^3 + ax + b with rational a and b. Two numbers describe it:

- **Algebraic rank**: how many independent rational points generate all its rational points (0 means finitely many points, 1 or more means infinitely many).
- **Analytic rank**: how flat its L-function is at s = 1. The L-function is built by counting the curve's solutions modulo every prime.

BSD says these two numbers are equal. The full conjecture also predicts the exact value of the first non-zero coefficient of the L-function in terms of arithmetic invariants, including the Tate-Shafarevich group (Sha).

Baseline before this work: equality was known when the analytic rank is 0 or 1 (Kolyvagin, 1989, with the modularity theorem). OpenAI's own October 2026 preprints gave the full formula only for curves with Selmer corank 0 or 1. The new claim covers every rank.

**What was posted (four manuscripts, 12/19/2026, family 386 of the repository)**

| Manuscript | Claim | Pages |
|---|---|---|
| On the BSD Conjecture for elliptic curves over Q | Rank = order of vanishing of L(E, s) at 1, for every E over Q. Leading coefficient left undetermined in general | 896 |
| The Riemann hypothesis for elliptic curves over Q and their symmetric powers | Zeros of the completed L-function (and of its symmetric powers) lie on the critical line | 988 |
| Finiteness of Tate-Shafarevich groups of abelian varieties over number fields | Sha is finite for every abelian variety over a number field | 606 |
| The Tate conjecture for divisors in positive characteristic | The conjecture in characteristic p, from which full BSD and finiteness of Sha follow over function fields | 79 |

Total: 2,569 pages. The repository README calls the manuscripts "raw research data" produced by an unnamed internal model, and says some results that are not formalized could have issues.

**Proof outline (as summarized by Polbyte, an outside article, not by the paper)**

- Two inequalities. "Points give vanishing" (rank is at most the analytic rank) and "vanishing gives points" (the reverse).
- Starting idea: Weil's proof of the Riemann hypothesis for curves over finite fields, which counts intersections of Frobenius graphs. The preprint builds an arithmetic analogue over the integers, with congruences modulo prime powers and an inequality on heights playing the role of positivity.
- Points to vanishing: take an orthonormal basis of rational points for the height, translate vanishing conditions by these points, compare two estimates of the height change, and average. The explicit formula then gives the bound.
- Vanishing to points: vary the vanishing conditions and study Gram matrices. Their rank is claimed to reach 4 times the analytic rank, which produces that many independent translation directions and hence rational points.
- The argument uses the companion papers: the Riemann hypothesis for L(E, s), finiteness of Sha and the symmetric-power results. These are themselves new claims.
- Side results: an unconditional Tunnell criterion for the congruent number problem, and an algorithm that terminates and returns the rank and a basis of generators, with no running-time estimate.

**Independent checks of the Lean formalization**

| Check | Result |
|---|---|
| Andrew Sutherland (MIT, with Claude Code), commit 25d68c071b48 | All 48 checks passed: 8 per challenge on 6 challenges (5 from OpenAI plus the elliptic-curve Riemann hypothesis extracted from the BSD proof). Isolated AWS machines, comparator plus four independent kernels (Lean paranoid, nanoda, con-leche, con-ron) |
| Size of the formalization | ~19,775 Lean modules, ~2.9 million lines in total, exports of several GB |
| Axioms used | Only propext, Classical.choice, Quot.sound |
| Jack McCarthy (reported by Polbyte) | Unmodified build with Lean 4.34.1, no errors, no sorry |
| Statement match | The weak BSD statement is identical, as text, to the one in Google DeepMind's Formal Conjectures library (compared, not compiled) |

What the Lean theorem states: for an elliptic curve E over Q, there is a function L, meromorphic on the complex plane and equal to the L-series where Re s > 3/2, whose order of vanishing at s = 1 equals the rank of the Mordell-Weil group of E. The page of the MIT checks calls this the rank part of BSD plus meromorphic continuation, not the full conjecture.

Outside the Lean scope: the higher symmetric-power Riemann hypothesis (paper 3) and the Tate conjecture in arbitrary dimension (paper 4).

**Caveats**

- Sutherland's checks show that the Lean proofs typecheck against the stated challenges. They do not show that the 896-page paper is correct or that every Lean definition (Mathlib's L-series, the group of points, rank) matches the mathematical object. Sutherland himself says the kernel "does not say what the theorems state" (as quoted by Polbyte).
- As of 12/20/2026, Polbyte found no public independent review of the text and no public opinion from a specialist in elliptic-curve arithmetic.
- Polbyte reports, via Kevin Buzzard, that in about 38 of roughly 290 OpenAI papers with Lean code, the code does not state the paper's main theorem. It also reports that 3 preprints from OpenAI's October batch were withdrawn within a day and 14 were revised.
- Clay Mathematics Institute still lists BSD as unsolved. Its rules require publication in a qualifying outlet, two years since publication and general acceptance. The official problem statement concerns the rank part, so the undetermined leading coefficient does not by itself rule out a claim, but the decision rests with Clay.

If the proof holds up, the rank half of BSD would be settled for every curve over Q after decades of results limited to analytic rank 0 and 1. The open step is human verification of the 2,569 pages, not the formal check, and the full BSD formula for curves over Q remains open.
