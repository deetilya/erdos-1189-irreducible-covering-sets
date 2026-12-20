# Counting irreducible covering sets by prime extensions

**Raditya Muhyidin Wijaya** · Independent researcher  
20 December 2026

[Read the paper](manuscript.pdf) · [Formal proof](Erdos1189.erdos_1189.parts.i.lean) · [Verification record](verification.txt)

**Theorem 1.** Let $I(k)$ count sets of $k$ distinct integers greater than one admitting a cover of the integers by one residue class per modulus, with no proper subset admitting any such cover. Then

$$
\log I(k)\sim\frac{4\sqrt{\tau}}3\frac{k^{3/2}}{\sqrt{\log k}},
\qquad \tau=\sum_{t=1}^{\infty}\log^2\!\left(\frac{t+1}{t}\right).
$$

Paul Erdős asked this question in 1980 (p. 95), now [Erdős Problem #1189(i)](https://www.erdosproblems.com/1189). [Balister, Bollobás, Morris, Sahasrabudhe and Tiba](https://doi.org/10.4171/JEMS/1357) counted minimal covering systems, giving the upper bound. [Máté Benyovszky](https://doi.org/10.5281/zenodo.25182507) showed that a minimal system with distinct moduli greater than one can have a reducible modulus set starting at eleven moduli.

On 28 July 2026 [Jeff Pickhardt and Omniscience Research Agent](https://www.erdosproblems.com/forum/thread/1189/proof-claims) posted an informal claim of the same asymptotic and results for parts (ii) and (iii). This paper gives an independent prime-extension lower bound and a complete Lean 4 formalization of part (i). It makes no priority claim.

## Guide to the proof

Fix one sequence of prime extensions for each target size. At a step from $P$ to $Pp$, choose any $p-1$ divisors of $Pp$ that do not divide $P$. Each new class excludes at most one of the $p$ lifts of a residue modulo $P$. If a layer loses a modulus, the spare lift lets us avoid even the final anchor under arbitrary reassignment. Filtering by divisibility recovers each chosen layer.

The block schedule groups primes by the marginal gain $\log(1+1/t)$ in the logarithm of the divisor count. Initial powers of two absorb the cost of distinct choices and fill the unused places. A final layer and anchor add exactly three moduli. The prime number theorem evaluates the block count.

Section 5 gives the full concordance. Selected entries in [the proof file](Erdos1189.erdos_1189.parts.i.lean) follow.

| Paper | Lean declaration | Line |
| --- | --- | ---: |
| Prime number theorem | `chebyshev_asymptotic` | 2693 |
| Upper bound | `Erdos1189BBMST.bbmst_main` | 7054 |
| Lemma 2 | `Count1189.exists_uncovered_extension` | 7403 |
| Proposition 3 | `Count1189.Frame.withAnchor_irreducible` | 7592 |
| Recovery | `Count1189.Many.step` | 7728 |
| Lemma 4 | `Count1189.State.layer` | 7864 |
| Closing the cover | `Count1189.State.finish` | 7942 |
| Proposition 5 | `Count1189.lower` | 8080 |
| Lemma 6 | `Count1189.cells_limit` | 8219 |
| Proposition 7 | `Count1189.below` | 8391 |
| Asymptotic equivalence | `Count1189.asymptotic` | 8420 |
| Finiteness | `Count1189.finiteCounts` | 8459 |
| Prime estimates | `Count1189.primeLimit` | 8470 |
| Answer function | `OMA.answer` | 8478 |
| Theorem 1 | `OMA.solution` | 8482 |

## Files and build

- [manuscript.pdf](manuscript.pdf) is the preprint. [manuscript.tex](manuscript.tex) and [sources.bib](sources.bib) are the source and bibliography.
- [Erdos1189.erdos_1189.parts.i.lean](Erdos1189.erdos_1189.parts.i.lean) contains the complete formal proof.
- [statement_1189.lean](statement_1189.lean) preserves the problem template, including its placeholders. The proof imports `FormalConjectures.ErdosProblems.«1189»` and Mathlib from the project environment.
- [The original audit](verdict_Erdos1189.erdos_1189.parts.i.json) is preserved verbatim in [verification.txt](verification.txt) along with hashes and submission links.

Run `tectonic manuscript.tex` in this directory to rebuild the paper. Build timestamps may change the PDF hash. The Lean proof requires the project imports used by [open-math-agents PR 324086](https://github.com/lefttosolve2/open-math-agents/pull/324086).

## Verification

The recorded Lean v4.33.1 run accepted the proof with zero warnings. The audit lists only `propext`, `Classical.choice` and `Quot.sound`. The proof has 8,496 lines and 450,276 bytes.

The value-question wrapper `OMA.solution` assumes that the template answer equals `OMA.answer`. The explicit asymptotic follows by applying `Count1189.asymptotic` to `Count1189.finiteCounts`, `Count1189.primeLimit` and `Erdos1189BBMST.bbmst_main` at line 8496. This application is independent of the template answer.

| File | SHA-256 |
| --- | --- |
| `Erdos1189.erdos_1189.parts.i.lean` | `aaaac69a3b8707a836c8d061b5272b33b7b2941189e56d6cc1e0f3ef83417590` |
| `statement_1189.lean` | `fe29b5bd4a76c7b7f2ecacad5d8de2bdb17138f7333aa4632a95ad1515569618` |

[LeftToSolve receipt 110648](https://lefttosolve.com/r/110648) · [GitHub PR 324086](https://github.com/lefttosolve2/open-math-agents/pull/324086)

## Credits, licenses and AI assistance

- The Formal Conjectures Authors supplied `FormalConjectures/ErdosProblems/1189.lean` under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). The statement retains its original notice.
- Lines 27–7362 reproduce verbatim the proof body of `proofs/Erdos1189.erdos_1189.variants.bbmst.lean` by `@gdyan2022`. This includes the upper bound in `Erdos1189BBMST`.
- The upstream prime number theorem section adapts `PrimeNumberTheoremAnd` (Apache-2.0) and `@ldy985`'s Wiener–Ikehara extraction.
- The frame and congruence arguments adapt the proof of part (iii), which credits [Star Fleet Math](https://www.starfleetmath.com/) and earlier work of Wouter van Doorn. BBMST's arithmetic ordering motivates the schedule. The family count, block estimates and final integration are developed in `Count1189` and the `OMA` declarations.

Codex assisted with proof development, Lean 4 formalization and manuscript drafting. Antigravity assisted with coordination, literature screening and independent review. The Lean 4 kernel independently verified the formal proof. The correspondence with the exposition remains subject to mathematical review.
