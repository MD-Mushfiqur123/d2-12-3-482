# A 482-Codeword Variable-Length Binary Insertion-Deletion Code: Construction, Verification, and Bounds for D2(12, 3)

**Md Mushfiqur Rahim** — ORCID: [0009-0003-1021-685X](https://orcid.org/0009-0003-1021-685X)
Govt. Azizul Haque College, Bogura, Bangladesh
GitHub: [MD-Mushfiqur123](https://github.com/MD-Mushfiqur123)
First public disclosure: 2026-12-16 12:52:12 UTC (commit `84b7537`, `discoveries-lab`)

**DOI:** [10.5281/zenodo.25318997](https://doi.org/10.5281/zenodo.25318997)

---

## Abstract

We present a binary code of **482 codewords** over words of length at most 12, with minimum
insertion-deletion (Levenshtein) distance at least 3 between every pair of codewords — a
best-known lower bound for the quantity we denote D2(12, 3). This improves the published
lower bound of **360** (Baker–Flack–Houghten, 2008) by **+122 codewords (+33.9%)** and a
computed upper bound of **1023** to **839** (a per-length-slice bound in the style of
Kulkarni–Kiyavash). The code was constructed by a run-length-structured maximum independent
set search (RLE-MIS) seeded with a prior 481-codeword code of the author. The witness is
verified by three independent methods — LCS dynamic programming, subsequence enumeration,
and a `difflib`-based mechanism distinct from both exact verifiers — together with property
audits; all report zero violations over all 115,921 pairs. We claim *largest known*, not
proven optimality. The complete witness, verifiers, and search source are publicly released
under CC BY 4.0 with a hash-anchored priority chain.

**Keywords:** insertion-deletion codes, Levenshtein distance, coding theory, combinatorics,
maximum independent set, edit metric

---

## 1. Introduction

Insertion-deletion correcting codes protect data against synchronization errors — lost or
inserted symbols — a problem dating to Levenshtein's classical 1966 work. For binary words,
the natural distance is the *insertion-deletion distance*: the minimum number of symbol
insertions and deletions transforming one word into the other. This equals
|u| + |v| − 2·LCS(u, v), where LCS is the longest common subsequence.

When codewords may have *mixed lengths* bounded by n (the variable-length case), one asks
for the largest code with minimum distance δ. Baker, Flack and Houghten [2] published
computational tables for this setting; for the parameter point we write D2(12, 3) — binary
alphabet, maximum length 12, minimum ins/del distance 3 — their published lower bound is
**360**, with a trivial upper bound of 2^12 − 1 = 4095, refined in their table to **1023**.

This paper reports a 482-codeword construction, improving both ends of the published
interval, together with a complete verification and priority framework designed for
independent reproduction.

**Contributions.**
1. A 482-codeword witness for D2(12, 3) (best-known lower bound), publicly disclosed
   2026-12-16 with SHA-256 anchoring.
2. An improved upper bound of 839 via per-length-slice counting.
3. A three-method independent verification protocol, all methods agreeing on zero
   violations.
4. Full public release of witnesses, verifiers, and search code under CC BY 4.0.

## 2. Preliminaries

**Definition 1 (ins/del distance).** For binary words u, v, let d(u, v) = |u| + |v| − 2·LCS(u, v),
where LCS is the longest-common-subsequence length. This is the minimum number of insertions
and deletions needed to transform u into v.

**Definition 2 (D2(n, δ)).** Let D2(n, δ) denote the maximum cardinality of a set
C ⊆ {0,1}* with max length ≤ n and d(u, v) ≥ δ for all distinct u, v ∈ C.

Note that d(u, v) ≥ 3 implies: no two codewords are equal; neither is a subsequence of the
other (that would give distance ≤ 1); and no single-symbol change plus one insertion/deletion
relates them. For equal-length words, d(u, v) is even, so d ≥ 3 means d ≥ 4, equivalently
Hamming distance ≥ 4 *after* the standard prefix/suffix trimming.

**Observation 1 (conflict graph).** Build the graph G on all binary words of length ≤ n,
joining u, v when d(u, v) ≤ δ − 1 = 2. Then D2(n, δ) = α(G), the independence number of G.
The search space for n = 12 has 2^13 − 1 = 8191 vertices.

**Definition 3 (run count).** The run count r(w) of a word w is the number of maximal blocks
of equal symbols; r(ε) = 0. Run count is an ins/del-distance *lower-bound witness* for some
pairs and correlates with degree in G; it drives the heuristic below.

## 3. The Construction: RLE-MIS Search

The code was found by a stochastic maximum-independent-set search over G with three
interleaved moves, seeded from the author's prior 481-codeword code:

1. **Removal + min-degree refill.** Remove k ∈ {1,…,10} random codewords, then greedily
   refill the freed neighbourhood, always inserting the available vertex of minimum degree
   (ties broken toward low run count, random among the 20 best).
2. **Expensive-word swap.** Identify a codeword with high run count r ≥ 5 ("expensive":
   high-degree in G), remove it, and attempt to replace it with two or more low-run words
   from the freed neighbourhood.
3. **Targeted replacement.** Remove one codeword and insert the available neighbour with
   the fewest conflicts, restricted to candidates with run count no larger than the removed
   word's.

Every candidate improvement is re-checked internally against the adjacency bitmask before
being accepted, so the search cannot emit an invalid code. The 482nd codeword was found by
this loop; the final witness is a *new* code, not a superset of the 481 seed.

**Why run length?** Words with many runs have more neighbours in G (more subsequences to
share), so low-run words are cheaper to keep. The swap and replacement moves exploit this
by exchanging expensive words for cheaper ones — a mechanism that pure degree-greedy MIS
does not exploit as directly.

## 4. Verification

Because the search is stochastic, the result rests on verification, which we treat as the
primary artifact. Three methods, sharing no code:

- **V1 — LCS-DP.** Classic O(|u||v|) dynamic programming computes LCS for all
  482·481/2 = 115,921 pairs; asserts d ≥ 3 and |C| = 482.
- **V2 — subsequence enumeration.** No LCS DP: for equal-length pairs, enumerate all
  single-deletions of one word and test subsequence membership against the other (this
  decides whether d ≤ 2); for unequal lengths, test direct subsequence containment.
- **V3 — `difflib` mechanism.** Python's `SequenceMatcher`-based matching — a mechanism
  distinct from V1's exact DP — as an additional cross-check. (We note honestly that
  `SequenceMatcher` is heuristic and need not compute the true LCS; it can only
  *underestimate* matches, so agreement here is corroborative, not self-sufficient.)

All three report **zero violations**. Property audits confirm: all 482 words are binary,
unique, of length ≤ 12 (the witness includes the empty word, which is pairwise-far from
every non-empty word of length ≥ 3).

## 5. Results and Bounds

**Theorem 1.** D2(12, 3) ≥ 482.
*Proof.* The witness `witness/D2-12-3-482.json` (SHA-256
`470a9c520024fb44be09d518fae2cc34a54f928ed6c87d85d24172505ed29831`) together with any
verifier of Section 4 constitutes a constructive certificate. ∎

**Bounds summary.**

| Reference point | Value | This work | Improvement |
|---|---|---|---|
| Published LB (Baker–Flack–Houghten [2]) | 360 | **482** | +122 (+33.9%) |
| Claimant's prior unpublished results | 480 / 481 | **482** | +2 / +1 |
| Published UB ([2]) | 1023 | **839** | −184 |

The 839 upper bound is obtained by per-length-slice counting in the style of
Kulkarni–Kiyavash [4]: partition the code by word length, bound each slice's size via the
single-deletion balls of radius ⌊(δ−1)/2⌋ within that length class, and sum. We emphasize
that this bound is a **necessary condition only**: cross-layer couplings (Δ = 1, 2
constraints between codewords of different lengths) are not yet incorporated, and closing
the 839 → 482 gap remains open.

**Exhaustive local stability.** The following neighbourhoods of the witness were searched
exhaustively without finding a 483rd codeword: all 7,709 single-word insertions, all
115,921 two-removals with exact refill, all 848,046 three-word insertions on the cheapest
pool, and 35,208,615 four-word repairs (exact Rust kernel).

## 6. Scope and Honesty

- We claim **largest known**, not proven optimality.
- The witness is a new code, not a superset of the author's earlier 481-word code.
- We are not aware of any accepted public registry validating 482 for this problem; the
  public Git history (commit `84b7537`, 2026-12-16 12:52:12 UTC) is our priority evidence.
  Any prior work reporting ≥ 482 will be gladly credited.

## 7. Related Work

Levenshtein [1] established ins/del codes and the single-deletion reconstruction result.
Varshamov–Tenengolts codes [3] solve the single-deletion case optimally but do not extend
competitively to δ = 3 at these lengths. Baker–Flack–Houghten [2] published the
variable-length computational tables this work directly improves. Kulkarni–Kiyavash [4]
supply the slice-counting technique behind our upper bound.

## 8. Reproducibility

Repository: https://github.com/MD-Mushfiqur123/d2-12-3-482 (release v1.0, CC BY 4.0).

```bash
git clone https://github.com/MD-Mushfiqur123/d2-12-3-482.git
cd d2-12-3-482
python3 verifiers/verify_LCS_DP.py witness/D2-12-3-482.json     # V1
python3 verifiers/verify_subseq_enum.py witness/D2-12-3-482.json # V2
```

Expected: 482 codewords, 115,921 pairs, 0 violations.

## References

1. V. I. Levenshtein, *Binary codes capable of correcting deletions, insertions, and
   reversals*, Soviet Physics Doklady 10 (1966) 707–710.
2. G. Baker, H. Flack, S. Houghten, *Optimal variable-length insertion-deletion correcting
   codes and edit metric codes*, Congressus Numerantium 186 (2008) 65–80. Live tables:
   https://www.cosc.brocku.ca/~shoughten/insdel.html
3. R. R. Varshamov, G. M. Tenengolts, *Codes which correct single asymmetric errors*
   (in Russian), Avtomatika i Telemekhanika 26 (1965) 288–292.
4. M. Kulkarni, A. Kiyavash, *Nonasymptotic upper bounds for deletion correcting codes*,
   IEEE Transactions on Information Theory 59(8) (2013) 5115–5130.

---

*Author's note: all artifacts — witnesses, verifiers, search source, and this paper — are
the original work of the author, with priority anchored by the public commit cited above.*
