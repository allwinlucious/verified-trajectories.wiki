# Appendix A. Reproducing the results

Everything runs in Docker, on Linux or macOS, from a clone of the repository. The full list of commands is in
[`docs/reproduce.md`](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/reproduce.md).

## A.1 Pinned versions

| Component | Version | Where pinned |
|---|---|---|
| Lean and Mathlib | 4.35.0 | [`lean-toolchain`](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/lean-toolchain), [`lakefile.toml`](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/lakefile.toml) |
| Rattle | commit `3237c14` | [`rattle.yml`](https://github.com/allwinlucious/verified-trajectories/blob/main/.github/workflows/rattle.yml) |
| Ruckig | commit `4b30fdc` | [`oracle/ruckig/`](https://github.com/allwinlucious/verified-trajectories/tree/main/oracle/ruckig) |

## A.2 Checks

| To check | Run | Needs |
|---|---|---|
| The test checkers reject bad answers | `docker compose run --rm -T py python -m unittest discover -s tests -p 'test_*_checker.py'` | seconds, once the image is built |
| The Lean proofs | `cd lean`, then `docker compose run --rm lean sh -c 'lake exe cache get && lake build && lake env lean scripts/CheckAxioms.lean'` | a download of about 5 GB |
| Ruckig against the specifications | [these commands](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/reproduce.md#the-tests) | a few minutes |
| The binaries and their proofs | [build Rattle, then the crates](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/reproduce.md#the-rattle-binaries) | x86-64 Linux; 32 GB of memory and 3–6 hours to build the compiler, once |
| The `multi_axis` binary on its cases | [these commands](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/multi_axis/NOTES.md#tests) | the built crates |
| `fixed_duration` and `moving_axes` on their cases | [`tests/check_fixed_duration.py`](https://github.com/allwinlucious/verified-trajectories/blob/main/tests/check_fixed_duration.py), with the commands of [the workflow](https://github.com/allwinlucious/verified-trajectories/blob/main/.github/workflows/rattle.yml) | the built crates |
| The library in Python, C++ and Rust | [these commands](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/library.md) | the built crates |
| The control loop and the stop | `docker compose run --rm rattle python3 tests/check_controller.py` | the built library |
| The trial with [translated theorems](Method#a-trial-theorems-translated-from-lean) | [`translated/generate.sh`, then a build](https://github.com/allwinlucious/verified-trajectories/blob/main/translated/README.md#build) | the built compiler; minutes |
| The accuracy measurements of [section 4.3](Evaluation#43-accuracy-against-the-proved-bounds) | [`tools/ruckig_range.sh`](https://github.com/allwinlucious/verified-trajectories/blob/main/tools/ruckig_range.sh) | the built crates; under an hour |
| The comparison of [section 4.4](Evaluation#44-comparison-with-ruckig) | the same, then [`tools/ruckig_replay.py`](https://github.com/allwinlucious/verified-trajectories/blob/main/tools/ruckig_replay.py) | the built crates |
| The speed next to Ruckig of [section 4.5](Evaluation#45-speed) | [`jobs/bench_job.sh`](https://github.com/allwinlucious/verified-trajectories/blob/main/jobs/bench_job.sh) | native x86-64 Linux |

On macOS, Lean may run out of file handles when it checks modules in parallel;
[building one module at a time](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/reproduce.md#the-lean-proofs)
avoids this.

## A.3 What continuous integration checks

- [Lean proofs](https://github.com/allwinlucious/verified-trajectories/blob/main/.github/workflows/lean.yml): every proof
  builds, and no declaration uses an axiom beyond `propext`, `Classical.choice` and `Quot.sound`.
- [Rattle crates](https://github.com/allwinlucious/verified-trajectories/blob/main/.github/workflows/rattle.yml): all twelve solver crates, the arithmetic they share, the library, the
  control loop and the C interface are built and proved on pull requests and on pushes to `main`, with no unproved modules or
  declared axioms, using a checksum-pinned prebuilt compiler. The contracts must match their record in
  [`statements/`](https://github.com/allwinlucious/verified-trajectories/tree/main/statements). Every binary then answers generated
  cases, at least 2,000 for each one-axis solver, and exact checkers judge the answers. The library is tested through Python
  against Ruckig's durations, the control loop on 196 loops, and the examples run in Python, C++ and Rust.
- [Ruckig against the specifications](https://github.com/allwinlucious/verified-trajectories/blob/main/.github/workflows/spec-tests.yml): the checkers' own tests, the links in the documents,
  the recorded answers of the five demos, and Ruckig on the generated cases.

It does not repeat the larger runs of [section 4](Evaluation), and it does not build the trial with translated theorems.

---
Previous: [8. References](References) · Next: [B. Robot demos](Robot-Demos)
