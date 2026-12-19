# PRIORITY-PROOF: D2(12,3) = 482 — Legal Claim Chain

**Claimant:** Md Mushfiqur Rahim (GitHub: [MD-Mushfiqur123](https://github.com/MD-Mushfiqur123),
ORCID: [0009-0003-1021-685X](https://orcid.org/0009-0003-1021-685X)),
Govt. Azizul Haque College, Bogura, Bangladesh.

This document is the single index of all priority evidence for the discovery claim of a
**482-codeword binary insertion-deletion code** (max length 12, min Levenshtein distance ≥ 3),
to our knowledge the **best-known result for this problem**.

**DOI (Zenodo record):** [10.5281/zenodo.25410859](https://doi.org/10.5281/zenodo.25410859) (supersedes Zenodo record 25318997)

## 1. Priority timestamp (earliest public disclosure)

- **Commit:** [`84b7537`](https://github.com/MD-Mushfiqur123/discoveries-lab/commit/84b7537)
  ("NEW WORLD RECORD: D2(12,3) 481 -> 482 via RLE-MIS algorithm")
- **Repository:** `discoveries-lab`, branch `main` (public, immutable history)
- **Date:** **2026-12-16 12:52:12 UTC** — this is the claimed date of first public disclosure.

## 2. Verification (three independent methods, all agree)

| Method | Implementation | Result |
|---|---|---|
| LCS dynamic programming | `verifiers/verify_LCS_DP.py` | 482 codewords, 115,921 pairs, **0 violations** |
| Subsequence enumeration (DP-free) | `verifiers/verify_subseq_enum.py` | **0 violations** |
| Fully independent third-party reimplementation | run by reviewing agent, own LCS code | **0 violations**, min distance exactly 3 |

All witnesses are binary, unique, word length 0–12.

## 3. Hash chain (SHA-256)

| Artifact | Hash |
|---|---|
| `witness/D2-12-3-482.json` | `470a9c520024fb44be09d518fae2cc34a54f928ed6c87d85d24172505ed29831` |
| `clean-package.zip` (original package snapshot) | `e296b815843f973bc5673d592f6397b0cc878a180889bc38b13041ab4edaef01` |
| `d2-12-3-482-main.zip` (release snapshot of main) | `5cbcd15c3bce3fb9cd67140966b7e44e593c656bd02fd45accdcac18b69a02b6` |

## 4. Public anchors

- **This repository** (`d2-12-3-482`): full package, commit history with clean single-author trail.
- **Release [v1.0](https://github.com/MD-Mushfiqur123/d2-12-3-482/releases/tag/v1.0)**: both
  package snapshots attached with hashes in the notes.
- **License:** CC BY-NC-ND 4.0 — free to verify, no commercial use, no derivative redistribution.

## 5. Magnitude of the claim

| Reference | Value | Improvement |
|---|---|---|
| Published lower bound (Baker–Flack–Houghten 2008) | 360 | **+122 codewords (+33.9%)** |
| Claimant's prior unpublished results | 480 / 481 | +2 / +1 |
| Computed upper bound (per-length-slice, Kulkarni–Kiyavash style) | 839 | gap 357 — optimality open |

Honesty: claimed as **best-known**, not proven optimal. The per-length-slice upper bound is a
necessary condition only; cross-layer (Δ=1,2) constraints and the full 839 ceiling need more work.

## 6. Statement

To the best of our knowledge, no prior public work reports ≥ 482 for D2(12,3). Any prior art will
be gladly credited — contact via GitHub. All interaction records documenting the construction,
verification, and publication of this claim are preserved in the claimant's local agent history
archive under `users/mushfiqur/history/`.

**— Md Mushfiqur Rahim, 2026-12-17**
