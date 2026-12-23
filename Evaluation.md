# 4. Evaluation

This section reports what is verified, how large it is, how close the binaries come to their proved bounds, how they
relate to an independent implementation, how fast they are, and what the process found. Proofs establish the guarantees; the
measurements in this section do not add to them. Unless stated otherwise, they were made on 2026-12-23 on the eight
binaries that existed at commit [`6fda969`](https://github.com/allwinlucious/verified-trajectories/tree/6fda969cac0abab27da467ad26898c84d8501f33). The accuracy measurements were repeated later that day on rebuilt binaries
([`de66835`](https://github.com/allwinlucious/verified-trajectories/commit/de66835)); only the binaries' hashes changed. Except for [section 4.5](#45-speed), the x86-64 binaries ran under
emulation on an Apple Silicon Mac, which affects running time but not the numbers they return.

## 4.1 Verification status

| Binary | Main Lean theorems | Crate | Proved duration bound | Cases passed |
|---|---|---|---|---:|
| `velocity` | `Velocity1D.fastest_isLeast` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/velocity) | $`2\cdot2^{-52}\,T^* + \eta`$ | 174,081 |
| `position` | `Position1D.fastest_isLeast`, `exists_moves_iff` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/position) | $`8\cdot2^{-52}\,T^* + \eta`$ | 119,681 |
| `scurve` | `Jerk1D.fastest_isLeast`, `exists_changes_iff` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/scurve) | $`8\cdot2^{-52}\,T^* + \eta`$ | 72,797 |
| `position_jerk` | `PositionJerk1D.fastest_isLeast` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/position_jerk) | $`8\cdot2^{-52}\,T^* + \eta`$ | 51,549 |
| `brake` | `Brake.optimal_stop`, `exists_stop` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/brake) | $`8\cdot2^{-52}\,T^* + 4\eta`$ | 58,693 |
| `velocity_state` | `VelocityState1D.fastest_isLeast` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/velocity_state) | $`2^{-52}\,T^* + 3\eta`$ | 90,670 |
| `position_state` | `PositionState1D.fastest_isLeast` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/position_state) | $`2^{-52}\,T^* + 3\eta`$ | 68,208 |
| `position_jerk_state` | `PositionJerkState1D.fastest_isLeast` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/position_jerk_state) | $`2^{-52}\,T^* + 4\eta`$ | 78,712 |
| `position_jerk_general` | `PositionJerkGeneral1D.closed_isLeast` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/position_jerk_general) | $`2^{-52}\,T^* + \eta/J`$ | 216,588 |
| `multi_axis` | none: optimal by the theorem of `position_jerk`, in AnTT | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/multi_axis) | $`20u\,T^* + 2^{-1070}`$ | 4,036 |

*Table 1. The ten binaries. All accept limits in $`[10^{-6}, 10^9)`$ and motions of at most $`7\cdot10^3`$ s. For the first eight,
"cases passed" counts the test cases of the [measurement run](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/readme-figures.json), 714,391 in total: the generated
cases that continuous integration uses, random cases over the whole range and boundary cases. The last two have checkers of their own:
[`range_test.py`](https://github.com/allwinlucious/verified-trajectories/blob/main/tests/range_test.py) and [`check_multi_axis.py`](https://github.com/allwinlucious/verified-trajectories/blob/main/tests/check_multi_axis.py). The bound of `multi_axis` is one-sided,
and $`T^*`$ there is the optimum of the chosen mode.*

For commit `6fda969` the continuous-integration runs of the
[Lean proofs](https://github.com/allwinlucious/verified-trajectories/actions/runs/51316490597), the [Rattle crates](https://github.com/allwinlucious/verified-trajectories/actions/runs/51316490600) and the
[comparison of Ruckig with the specifications](https://github.com/allwinlucious/verified-trajectories/actions/runs/51316490661) all succeeded.

## 4.2 Size

| Crate | Code and contracts (`src/`) | Definitions (`specs/`) | Proofs (`proofs/`) |
|---|---:|---:|---:|
| `velocity` | 247 | 217 | 1,954 |
| `position` | 479 | 239 | 3,192 |
| `scurve` | 556 | 345 | 3,713 |
| `position_jerk` | 510 | 359 | 9,634 |
| `brake` | 611 | 366 | 8,056 |
| `velocity_state` | 422 | 191 | 997 |
| `position_state` | 418 | 193 | 997 |
| `position_jerk_state` | 1,084 | 412 | 6,758 |
| **Total** | **4,327** | **2,322** | **35,301** |

*Table 2. Lines per crate at commit `6fda969`, counted with `wc -l`, comments and blank lines included; `src/` includes
the unverified input and output.*

Counted the same way on `main` on 24 December 2026, the later crates have, in the same order of columns: `position_jerk_general`
1,900, 767 and 12,282 lines; `multi_axis` 486, 318 and 3,565; the library `motion` 907, 808 and 5,771; and `ramps`, shared by
`velocity_state` and `position_state`, 485, 82 and 152.

The Lean development is 14,310 lines in 36 modules and one root file ([`lean/`](https://github.com/allwinlucious/verified-trajectories/tree/6fda969cac0abab27da467ad26898c84d8501f33/lean)). The Git history
from the first commit to `6fda969` spans 20 to 23 December 2026. The repository does not record agent effort, cost or
human time, so none are reported.

## 4.3 Accuracy against the proved bounds

Each returned fastest duration was compared with $`T^*`$ evaluated from the specification in high precision, and
expressed as a share of the error that the proof allows. Cases with a prescribed duration have no optimum to compare
with and are excluded from the error statistics ([method](https://github.com/allwinlucious/verified-trajectories/blob/main/tools/readme_figures.sh)).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/docs/media/accuracy-dark.png">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/docs/media/accuracy-light.png" width="900" alt="For each of the eight binaries, the median and worst duration error as a share of the proved bound; all are at most 100 percent">
</picture>

*Figure 3. Median (bar) and worst (dot) duration error as a share of the proved bound.*

| Binary | Cases timed | Median | 99th percentile | Worst | Worst, in $`2^{-52}\,T^*`$ |
|---|---:|---:|---:|---:|---:|
| `velocity` | 29,820 | 6.8 % | 30.7 % | 46.6 % | 0.93 |
| `position` | 46,891 | 2.3 % | 8.2 % | 11.8 % | 0.94 |
| `scurve` | 45,147 | 2.7 % | 10.9 % | 14.8 % | 1.19 |
| `position_jerk` | 44,219 | 2.2 % | 9.5 % | 15.8 % | 1.26 |
| `brake` | 44,375 | 50.0 % | 62.1 % | 74.3 % | 5.94 |
| `velocity_state` | 53,579 | 30.7 % | 87.1 % | over 99.9 % | 1.00 |
| `position_state` | 45,212 | 31.6 % | 87.1 % | 98.5 % | 0.99 |
| `position_jerk_state` | 51,584 | 27.0 % | 81.1 % | 98.5 % | 0.98 |

*Table 3. Shares of the bound from [`readme-figures.json`](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/readme-figures.json), which also records each
binary's SHA-256.*

Every one of the 360,827 timed cases lies within its bound. For the `velocity_state` binary the worst case is equal to
the bound to within rounding of the share, and for the other two `_state` binaries it comes within 2 % of it, so those
bounds cannot be tightened much.

## 4.4 Comparison with Ruckig

Ruckig is an independent time-optimal trajectory generator [[1](References), [2](References)]. It serves as a check on
the specifications and as a point of reference. Each binary and Ruckig (at the pinned commit, through its public API)
received the same inputs; only inputs that the binary answers are compared, 407,285 in all
([full report](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/ruckig-comparison.md), [script](https://github.com/allwinlucious/verified-trajectories/blob/main/tools/ruckig_range.sh)).

| Problem | Cases | Ruckig gives no answer | Binary, worst error | Median error, binary / Ruckig | Ruckig longer | Ruckig shorter |
|---|---:|---:|---:|---:|---:|---:|
| `velocity` | 92,544 | 673 | 0.93 | 0.18 / 0.18 | 0 | 0 |
| `position` | 33,457 | 357 | 0.94 | 0.19 / 0.23 | 0 | 0 |
| `scurve` | 42,602 | 558 | 1.19 | 0.19 / 0.17 | 0 | 0 |
| `position_jerk` | 44,068 | 671 | 1.26 | 0.17 / 0.44 | 0 | 829 |
| `brake` | 44,239 | 358 | 5.94 | 3.99 / 0.26 | 0 | 0 |
| `velocity_state` | 53,579 | 3,859 | 1.00 | 0.35 / 0.30 | 12 | 1,086 |
| `position_state` | 45,212 | 2,010 | 0.99 | 0.35 / 0.31 | 19 | 1,396 |
| `position_jerk_state` | 51,584 | 1,982 | 0.98 | 0.30 / 0.34 | 993 | 1,366 |

*Table 4. Errors in units of $`2^{-52}\,T^*`$; medians over the random cases. "Longer" and "shorter" count Ruckig
durations that differ from $`T^*`$ by more than $`10^{-8}\max(1\,\mathrm{s}, T^*)`$.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/docs/media/ruckig-range-dark.png">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/docs/media/ruckig-range-light.png" width="900" alt="Median and 99th percentile duration error of the binaries and Ruckig on random inputs, log scale">
</picture>

*Figure 4. Duration error on random inputs over the whole range.*

**Where the binaries are worse.** The stop binary's durations are less accurate than Ruckig's (typically 4 units of
$`2^{-52}`$ against a quarter of a unit, both negligible). With Ruckig's returned phases also replayed in exact
arithmetic, the binaries end farther than $`10^{-8}`$ (relative above 1) from the target more often: 439 against 36
cases for the stop, 131 against 69 and 137 against 43 for velocity and position from any state, and 20 against 8 for
moving states. These occur at very large limits. Over all cases the worst miss of a binary is $`2.1\cdot10^{-3}`$, inside the
proved tolerance, which is relative to the limits. The binaries also refuse motions beyond $`7\cdot10^3`$ s, which
Ruckig often answers, and `position_jerk_state` is slower ([section 4.5](#45-speed)).

**Where Ruckig differs from the specification.** It gives no answer on 10,468 of the inputs, and 13 boundary inputs of
the moving-state position problem make it crash. Its longer durations are real extra time; most are moves that need no
time at all, for which it returns a loop. Its shorter durations are not faster solutions of the same problem, which the
optimality theorems exclude: they keep the limits and end within $`10^{-8}`$ of the target without reaching it, at
inputs where $`T^*`$ jumps (4,567 of the 4,568 that could be replayed). Ruckig exceeds a limit by more than $`10^{-9}`$
of it in 121 replayed cases, by at most $`10^{-6}`$.

For two more problems, Ruckig's durations were compared with reference solutions instead of a binary: 20,019 general
jerk-limited moves with no unexpected difference, and 10,000 synchronized cases with two to six axes with no unexpected
and three known differences ([progress log](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/progress.md)).

## 4.5 Speed

Native x86-64 (AMD Ryzen 7 9850X3D, Linux under WSL2), on the ordinary generated cases
([method and raw data](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/benchmark.md)).

| Binary | Binary | Ruckig | Measured |
|---|---:|---:|---|
| `velocity` | 7.6 ns | 29.1 ns | solver only |
| `position` | 10.8 ns | 56.2 ns | solver only |
| `scurve` | 16.3 ns | 57.9 ns | solver only |
| `position_jerk` | 31.0 ns | 143.7 ns | solver only |
| `brake` | 27.1 ns | 58.7 ns | solver only |
| `position_jerk_state` | 38 µs | 3.4 µs | end to end |

*Table 5. Median time per call.*

`velocity_state` and `position_state` took 112 and 150 µs in that run, 40 and 54 times as long as Ruckig. They have since been
made faster with the same output. The current binaries were timed end to end on another x86-64 machine, a cloud one
([data](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/state-speed.json)):

| Binary | Before | Now | Ruckig |
|---|---:|---:|---:|
| `velocity_state` | 228 µs | 7.6 µs | 8.0 µs |
| `position_state` | 259 µs | 6.8 µs | 6.7 µs |

*Table 5b. Median time per case of the two faster solvers.*

`position_jerk_general` takes 81 to 359 µs a call on average, by class of input, on a native x86-64 machine
([notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_jerk_general/NOTES.md#running-time)). `multi_axis` has been timed only
under emulation: 1.7 ms for 7 axes and 7.7 ms for 30 in its mode `together`
([notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/multi_axis/NOTES.md#running-time)).

The first five figures compare unlike programs: each binary solves one fixed one-axis problem and returns a compact
record, whereas Ruckig's `calculate` is a general solver for arbitrary states and many axes. `position_jerk_state`
is 11 times slower than Ruckig: it searches for each duration among the binary64 numbers and decides every probe in
exact arithmetic. Boundary inputs are slower still: the slowest found took about 15 ms for `position_jerk_state` (under
emulation) and 14 ms for `position_jerk_general`. The closed-form solvers became slower with the wider input range (4.3 to 7.6 ns for
`velocity`, 8.5 to 10.8 for `position`, 13.5 to 16.3 for `scurve`, 25.5 to 27.1 for `brake`; `position_jerk` is
unchanged). No running time is proved.

## 4.6 Demonstration

One [robot demo](Robot-Demos), a camera carriage on a linear rail, replays answers recorded from `position_jerk` and
`position_jerk_state`. The two-joint arm, Franka arm and humanoid demos replay answers recorded from
[`multi_axis`](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/multi_axis/NOTES.md); the gantry
demo is planned by Ruckig, not by verified code.

## 4.7 Errors found in the specifications

A proof shows that code meets a statement, not that the statement is the right one. Writing specifications, tests and
proofs exposed the following errors in statements ([comparison report](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/ruckig-comparison.md),
[progress log](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/progress.md)):

| Error | Found by |
|---|---|
| A promised duration bound of $`10^{12}`$ s although the inputs then allowed $`2\cdot10^{12}`$ s | writing the test generator |
| `with_duration` admitted two readings of its rounding, and its tolerance was smaller than one rounding step | the implementing agent, before writing code |
| A purely relative error bound is impossible under underflow | the first verified binary, on six cases |
| Exact limit conditions that no rounded profile can meet in the widened range | a later review, before the code was written |

*Table 6. Specification errors and how they surfaced.*

---
Previous: [3. Method](Method) · Next: [5. Limitations and threats to validity](Limitations-and-Threats-to-Validity)
