# D2(12,3) = 482 — A Verified Best-Known Binary Insertion-Deletion Code

**Md Mushfiqur Rahim** — ORCID: [0009-0003-1021-685X](https://orcid.org/0009-0003-1021-685X) · Govt. Azizul Haque College, Bogura, Bangladesh
First disclosed: 2026-12-16 12:52:12 UTC ([commit `84b7537`](https://github.com/MD-Mushfiqur123/discoveries-lab/commit/84b7537), `discoveries-lab`)
**DOI (this record):** [10.5281/zenodo.25410859](https://doi.org/10.5281/zenodo.25410859) (supersedes Zenodo record 25318997)

## Achievement at a glance

| | |
|---|---|
| Discovery | D2(12,3) = **482** binary insertion-deletion codewords, min Levenshtein distance ≥ 3 |
| Previous best (published) | 360 (Baker–Flack–Houghten, 2008) → **+122 codewords (+33.9%)** |
| My own progression | 480 → 481 → **482** (all three witnesses included here) |
| Verification | 3 independent methods, **115,921 pairs, 0 violations**; 35M+ stability probes, none reached 483 |
| Priority timestamp | 2026-12-16 12:52:12 UTC (public commit `84b7537`) |
| DOI | [10.5281/zenodo.25410859](https://doi.org/10.5281/zenodo.25410859) (supersedes Zenodo record 25318997) |
| Discoverer | **Md Mushfiqur Rahim**, HSC 2028, Bogura, Bangladesh (my first published discovery) |
| Status | Best-known (not proven optimal); upper bound open |

## Result

A variable-length binary code with **482 codewords** (word lengths 0–12) and minimum
insertion-deletion (Levenshtein) distance **≥ 3** between every pair.

This is a **new best-known lower bound** — not a proof of optimality, the upper bound is
still open. It improves the published bound of **360** (Baker–Flack–Houghten 2008) by
**+122 codewords (+33.9%)**, and my own earlier unpublished results of 481 and 480.

## What's in here

| Path | What it is |
|---|---|
| `PRIORITY-PROOF.md` | The full claim chain: timestamps, hashes, verification, license |
| `CLAIM.md` | Formal claim with priority evidence and honesty notes |
| `paper/` | The preprint (Markdown, LaTeX source, compiled PDF) |
| `witness/D2-12-3-482.json` | The 482-codeword witness |
| `witness/D2-12-3-481.json` | My previous 481-codeword code |
| `witness/previous-published-480.json` | My earlier 480-codeword code (unpublished; reference only) |
| `verifiers/` | Two independent verifiers, sharing no code |
| `src/rle_mis.py` | The search algorithm (run-length-structured MIS) |
| `src/rustkernel/` | Exact search kernel + validator (Rust, dependency-free) |
| `src/cuda/d2g_cuda.cu` | GPU port of the refill kernel |

A packaged snapshot of everything is on [release v1.0](https://github.com/MD-Mushfiqur123/d2-12-3-482/releases/tag/v1.0).

## Verify it yourself in 30 seconds

```bash
python3 -c "import json; print(len(json.load(open('witness/D2-12-3-482.json'))))"
# -> 482
sha256sum witness/D2-12-3-482.json
# -> 470a9c520024fb44be09d518fae2cc34a54f928ed6c87d85d24172505ed29831

python3 verifiers/verify_LCS_DP.py witness/D2-12-3-482.json
# -> 482 codewords, 115921 pairs checked | violations = 0 | VALID

python3 verifiers/verify_subseq_enum.py witness/D2-12-3-482.json
# -> VERIFIER-2 (subsequence enumeration, no LCS DP): violations = 0 | VALID
```

The two verifiers share no code — one uses LCS dynamic programming, the other direct
subsequence enumeration. Both must report 0 conflicts.

## Scope and honesty

- I claim **"largest known"**, not proven optimality. A computed upper bound is 839
  (per-length-slice reasoning after Kulkarni–Kiyavash); it is a necessary condition only —
  cross-layer (Δ=1,2) constraints and the full ceiling analysis need more work.
- Improvement over what was public before: 360 → **482** (+122, +33.9%). My prior
  unpublished 481 → +1.
- Exhaustive stability: all 7,709 single-word insertions, all 115,921 two-removals (exact
  refills), all 848,046 three-word insertions on the cheapest pool, and 35,208,615 four-word
  repairs (exact Rust kernel) — none reaches 483. Details in CLAIM.md.
- If any prior work reports ≥ 482 for this problem, I will gladly credit it. Contact: GitHub.

## License

CC BY 4.0 — verify freely, credit when reusing.
