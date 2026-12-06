# Checking untrusted predictions under a hard activation budget: an exact game, a barrier and a certified rate

Code, certificates and derived data for the paper of the same title (Dat Lam Quoc). A policy activates at most
*m* of *N* blocks online; each activation reveals whether an event occupies the block, and an untrusted prediction
marks *m* blocks. The scripts solve the advice-last minimax game by linear programming, produce the exact-rational
certificates of the computer-assisted proofs (point and interval certificates, hybrid policy), run the machine
checks of the lemmas and the independent re-computations, and regenerate every number and table of the paper.

Release tag of the submitted version: **`v5-tcs-submission`**.

## Requirements

Python 3 with `numpy`, `scipy`, `highspy` (and `matplotlib` for `theory/validate_frontier.py` only):

```bash
python -m venv .venv
.venv/Scripts/pip install -r requirements.txt      # .venv/bin/pip on Linux/macOS
```

Tested with Python 3.11.9, numpy 2.4.6, scipy 1.17.1, highspy 1.16.1, matplotlib 3.11.2 (Windows 11).

## Reproduction (the commands of Appendix B, from the repository root)

```bash
python theory/p6b_cert.py exact 17 1/10:53/50 1/5:59/50 3/10:53/40 2/5:3/2 1/2:69/40 3/5:1999/1000 7/10:119/50 3/4:529/200 4/5:2999/1000 9/10:2179/500
python theory/p6c_cert.py results/v4/p6c_specs.json
python theory/p8_regen_interval.py run      # about six minutes
python theory/p8_run_checks.py              # about 15 minutes
python theory/p6b_checks.py                 # about 25 s
python theory/p6_checks.py
python theory/p6_rate_lp.py 10              # about 35 minutes
python theory/p6b_na.py                     # about 30 minutes
python theory/p8_position_lp.py
python theory/v5_numbers.py                 # every number and table of the paper
```

| Command | Output (`results/v4/` unless stated) |
|---|---|
| `p6b_cert.py exact …` | ten point certificates, `p6b_cert.json` |
| `p6c_cert.py results/v4/p6c_specs.json` | ten hybrid certificates (L = 6 and 8), `p6c_cert.json` |
| `p8_regen_interval.py run` | runs `p6c_interval.py` with `check`; `cover2 3/10 3/4 1/100`; `cover2 3/4 9/10 1/100`; `hybrid 3/10 3/4 1/40 6`, writes `p6c_interval.json` and compares it with the stored file (`p8_interval_compare.json`) |
| `p8_run_checks.py` | runs `p6c_checks.py`, `p6b_checks.py`, `p6_checks.py`, `p6d_checks.py` and the independent checkers `p6/pc_independent_P6C.py`, `p6/pc_independent_P6B.py`; summary `p8_checks_summary.json` |
| `p6b_checks.py`, `p6_checks.py` | machine checks of the lemmas (`p6b_checks.json`, `p6_checks.json`) |
| `p6_rate_lp.py 10`, `p6b_na.py` | exact game and policy-class programs for n ≤ 10 (`p6_rate_lp.json`, `p6b_na.json`) |
| `p8_position_lp.py` | full game at N = 8, m = 6, x = 1, prediction first and last, with rational certificates (`p8_position_lp.json`) |
| `v5_numbers.py` | `tables/`: every macro and table of the paper; map from each number to its source: `tables/NUMBERS_MAP_v5.md` |

Notes.
- `p6b_na.py` resumes from an existing `results/v4/p6b_na.json`. To re-solve every cell, move that file away first.
  One solve (n = m = 12) stops at its time limit and is recorded under `capped`.
- `p6b_checks.py` and `p6/pc_independent_P6B.py` record their wall-clock time in their JSON. `v5_numbers.py` prints
  these times in the paper (about 25 s and about 400 s), so they change when the checks are re-run on another machine.
- `results/v4/p9_clean_repro.json` records the re-run of every command above from a clean checkout (3 December 2026).
  The outputs coincided with the stored ones, the floating-point LP values up to 4·10⁻¹⁶.

Supplement S1 also cites `theory/p5_checks.py` (part B1; output `results/p5_checks.json`, under 5 minutes) and
`theory/validate_frontier.py` (the gaps stated in S1, N = 2000; output `results/frontier_general.csv`,
`results/fig3_frontier_general.png`).

## Layout

```
theory/      generators, certificates and machine checks
p6/          independent checkers, their outputs, and THEORY_P6C_03.md (pc_independent_P6C.py reads its
             statement table and compares it with p6c_cert.json)
results/v4/  certificates, LP values, check summaries (outputs of the commands above)
results/     p5_checks.json, frontier_general.csv, fig3_frontier_general.png,
             video_macros.tex (macros of the 121-video illustration of Appendix C, read by v5_numbers.py)
tables/      numbers_v5.json, NUMBERS_MAP_v5.md (written by v5_numbers.py; the .tex tables are regenerated locally)
```

The raw video corpora (BMC, LASIESTA, CDnet2014) are not redistributed. They are available from their maintainers.

## Licence

MIT, see `LICENSE`.
