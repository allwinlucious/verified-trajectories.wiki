# Reproducing it

Everything runs in Docker, on Linux or macOS. The commands are run from a clone of the repository; the full list is in
[docs/reproduce.md](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/reproduce.md).

| To check | Run | Needs |
|---|---|---|
| The test checkers catch bad answers | `docker compose run --rm -T py python -m unittest discover -s tests -p 'test_*_checker.py'` | seconds, once the image is built |
| The math | `cd lean`, then `docker compose run --rm lean sh -c 'lake exe cache get && lake build && lake env lean scripts/CheckAxioms.lean'` | a download of about 5 GB |
| Ruckig against the specs | [these commands](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/reproduce.md#the-tests) | a few minutes |
| The binaries and their proofs | [build Rattle](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/reproduce.md#the-rattle-binaries), then `bazel build //...` | 32 GB of memory and 3–6 hours to build the compiler, once |

On macOS, Lean may run out of file handles; [the fix](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/reproduce.md#the-lean-proofs) is to build one module at
a time.

## What CI checks

The [CI runs](https://github.com/allwinlucious/verified-trajectories/actions) cover:

- [Lean proofs](https://github.com/allwinlucious/verified-trajectories/blob/main/.github/workflows/lean.yml): every proof builds, and no main theorem rests on `sorry`.
- [Rattle crates](https://github.com/allwinlucious/verified-trajectories/blob/main/.github/workflows/rattle.yml): all eight crates are built and proved, with no unproved modules or
  extra axioms allowed. To avoid the hours-long compiler build it downloads a prebuilt community toolchain, pinned by
  checksum; the workflow notes that its compiler hash equals that of this project's own from-source build.
- [Ruckig vs spec](https://github.com/allwinlucious/verified-trajectories/blob/main/.github/workflows/spec-tests.yml): the checkers' own tests, the doc links, the rail demo's
  recorded answers, and Ruckig against the specs.

CI does **not** run the case files on the built binaries. That is done with the binaries at hand:
[tools/readme_figures.sh](https://github.com/allwinlucious/verified-trajectories/blob/main/tools/readme_figures.sh) runs all eight on 262,593 cases, checks every answer and redraws
the figures, in about a minute once they are built.
