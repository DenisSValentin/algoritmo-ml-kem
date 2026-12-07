# Security policy

## Scope

This is an **educational** implementation of ML-KEM (FIPS 203). It is tested against the official NIST ACVP vectors, but Python cannot guarantee constant-time execution or wipe secrets from memory. **Do not use it to protect real data**: use an audited library (Go `crypto/mlkem`, BoringSSL, OpenSSL 3.5+, liboqs).

| Code | Status |
|---|---|
| `mlkem/` (current implementation) | Supported. Reports are welcome. |
| `visualizer/` (local server and [GitHub Pages site](https://denissvalentin.github.io/algoritmo-ml-kem/)) | Supported. It runs the same `mlkem/` code; the optional "seed" mode is deterministic on purpose, to replay an exchange. |
| `legacy/` (original 2024 thesis code) | **Not supported.** Kept unchanged because the thesis cites it. It has known defects, listed below. |

## Reporting a vulnerability

Please report privately through GitHub: **Security** tab → **Report a vulnerability**. If that button is not available, open an issue that only asks for a private contact, without any details of the problem. Include the commit you looked at; reports pinned to a commit are the easiest to check.

## Known issues in the 2024 code (fixed)

The code submitted with the thesis in September 2024 (`legacy/ml_kem.py`, and the repository history before November 2026) has these defects. All of them are fixed in `mlkem/` since commit `b6263a5` (2 November 2026), and each one has a regression test.

| Issue | Effect | Fix | Test |
|---|---|---|---|
| Matrix Â expanded from `ρ‖i‖j` (draft order) instead of `ρ‖j‖i` (FIPS 203, Alg. 13–14) | Keys not interoperable with other FIPS 203 implementations | `mlkem/kpke.py`, `expand_matrix` | NIST ACVP KeyGen vectors; `test_matrix_uses_final_index_order_rho_j_i` |
| `Decompress` used floats and Python's `round()` (ties to even: 1664.5 → 1664 instead of 1665) | Part of the ciphertexts differ from the standard | Exact integer arithmetic, ties rounded up: `(q·y + 2^(d−1)) >> d` | `test_rounding_ties_go_up`, exact-rational tests, NIST ACVP Encaps/Decaps vectors |
| Seeds `d`, `z` and `m` drawn from `np.random` (Mersenne Twister, predictable) | Private keys and shared secrets could be predicted | `secrets.token_bytes(32)`, the operating system's CSPRNG | `test_public_api_draws_seeds_from_os_csprng_not_numpy` |

In December 2026 an external research review of a snapshot taken before the rewrite (`0cd1a2aa`) reported these same three issues independently. The full errata, with the other findings of the 2026 review, is in [docs/review.md](docs/review.md) (Spanish).

## Acknowledgements

- **Liheng Ji** ([@jiliheng0123](https://github.com/jiliheng0123)) reported the three issues above privately in December 2026, following coordinated disclosure.
