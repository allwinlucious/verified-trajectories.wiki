# 4. Evaluation

We ask what is verified, how large it is, how close the binaries come to their proved bounds, how they relate to an
independent implementation, and what the process found. Proofs establish the guarantees; the measurements in this
section do not add to them.

## 4.1 Verification status

| Binary | Main Lean theorems | Crate | Proved duration bound | Cases passed |
|---|---|---|---|---:|
| `velocity` | `Velocity1D.fastest_isLeast` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/velocity) | $`2\cdot2^{-52}\,T^* + \eta`$ | 81,079 |
| `position` | `Position1D.fastest_isLeast`, `exists_moves_iff` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/position) | $`8\cdot2^{-52}\,T^* + \eta`$ | 40,126 |
| `scurve` | `Jerk1D.fastest_isLeast`, `exists_changes_iff` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/scurve) | $`8\cdot2^{-52}\,T^* + \eta`$ | 40,273 |
| `position_jerk` | `PositionJerk1D.fastest_isLeast` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/position_jerk) | $`8\cdot2^{-52}\,T^* + \eta`$ | 20,259 |
| `brake` | `Brake.optimal_stop`, `exists_stop` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/brake) | $`8\cdot2^{-52}\,T^* + 4\eta`$ | 20,148 |
| `velocity_state` | `VelocityState1D.fastest_isLeast` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/velocity_state) | $`2^{-52}\,T^* + 3\eta`$ | 20,310 |
| `position_state` | `PositionState1D.fastest_isLeast` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/position_state) | $`2^{-52}\,T^* + 3\eta`$ | 20,352 |
| `position_jerk_state` | `PositionJerkState1D.fastest_isLeast` | [code](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/position_jerk_state) | $`2^{-52}\,T^* + 4\eta`$ | 20,046 |

*Table 1. The eight binaries. "Cases passed" counts the test cases of the
[measurement run](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/readme-figures.json), 262,593 in
total.*

For commit `151b888` the continuous-integration runs of the
[Lean proofs](https://github.com/allwinlucious/verified-trajectories/actions/runs/51131794425), the
[Rattle crates](https://github.com/allwinlucious/verified-trajectories/actions/runs/51131794546) and the
[comparison with Ruckig](https://github.com/allwinlucious/verified-trajectories/actions/runs/51131794465) all succeeded.

## 4.2 Size

| Crate | Code and contracts (`src/`) | Definitions (`specs/`) | Proofs (`proofs/`) |
|---|---:|---:|---:|
| `velocity` | 179 | 109 | 952 |
| `position` | 196 | 146 | 2,162 |
| `scurve` | 230 | 238 | 2,368 |
| `position_jerk` | 170 | 224 | 5,781 |
| `brake` | 260 | 238 | 6,099 |
| `velocity_state` | 329 | 152 | 837 |
| `position_state` | 328 | 152 | 837 |
| `position_jerk_state` | 613 | 253 | 5,030 |
| **Total** | **2,305** | **1,512** | **24,066** |

*Table 2. Lines per crate at commit `151b888`, counted with `wc -l`, comments and blank lines included; `src/` includes
the unverified input and output.*

The Lean development is 11,524 lines in 31 modules and one root file
([`lean/`](https://github.com/allwinlucious/verified-trajectories/tree/151b888380c61b9f584ebde344aeb6da75868095/lean)).
The Git history from the first commit to `151b888` spans 20 to 22 December 2026. The repository does not record agent
effort, cost or human time, so we report none.

## 4.3 Accuracy against the proved bounds

Each returned duration was compared with $`T^*`$ evaluated from the specification in high precision, and expressed as a
share of the error that the proof allows. Cases with a prescribed duration have no optimum to compare with and are
excluded from the error statistics
([method](https://github.com/allwinlucious/verified-trajectories/blob/main/tools/readme_figures.py)).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/docs/media/accuracy-dark.png">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/docs/media/accuracy-light.png" width="900" alt="For each of the eight binaries, the median and worst duration error as a share of the proved bound; all are below 100 percent">
</picture>

*Figure 3. Median (bar) and worst (dot) duration error as a share of the proved bound.*

| Binary | Cases timed | Median | 99th percentile | Worst | Worst in ulp |
|---|---:|---:|---:|---:|---:|
| `velocity` | 20,297 | 8.4 % | 33.2 % | 46.0 % | 0.92 |
| `position` | 20,084 | 2.4 % | 8.4 % | 11.7 % | 1.14 |
| `scurve` | 20,133 | 3.0 % | 10.9 % | 14.8 % | 2.14 |
| `position_jerk` | 20,259 | 2.5 % | 10.6 % | 18.0 % | 1.90 |
| `brake` | 20,148 | 49.8 % | 63.0 % | 73.5 % | 10.6 |
| `velocity_state` | 20,310 | 34.7 % | 86.8 % | 99.6 % | 1.54 |
| `position_state` | 20,352 | 34.6 % | 81.4 % | 98.5 % | 1.56 |
| `position_jerk_state` | 20,046 | 25.1 % | 77.6 % | 95.4 % | 1.73 |

*Table 3. Shares of the bound from
[`readme-figures.json`](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/readme-figures.json), which
also records each binary's SHA-256; ulp figures from the
[progress log](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/progress.md).*

Every one of the 161,629 timed cases lies within its bound. For the three `_state` binaries the worst case comes within
5 % of the bound, so little of the allowance is unused there. The test cases were drawn from the earlier input range.

## 4.4 Comparison with Ruckig

Ruckig is an independent time-optimal trajectory generator [[1](References), [2](References)]. It serves here as a check
on the specifications. Within the old test range the two agree apart from differences that the specifications and the
progress log list.

| Problem | Binary, worst duration error (ulp) | Ruckig, worst (ulp) | Remarks |
|---|---:|---:|---|
| velocity, acceleration limit | 0.92 | 0.92 | identical `fastest` durations on all 16,058 shared cases |
| position, rest to rest | 1.14 | 1.57 | |
| velocity, jerk limit | 2.14 | 2.50 | |
| position, rest to rest, jerk limit | 1.90 | 4.56 | |
| braking | 10.6 | 3.1 | Ruckig is closer on ordinary states; on 35 near-rest states it returns a wrong stop |
| velocity, any state | 1.54 | — | one case where Ruckig returns 0 and about $`10^{-16}`$ s is required |
| position, any state | 1.56 | 133 | known differences at a jump of $`T^*`$ excluded |
| position, moving states | 1.73 | 50.7 | four known differences excluded |

*Table 4. From the
[progress log](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/progress.md), the
[comparison report](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/ruckig-comparison.md) and the
crate notes. Ulp means $`2^{-52}`$ relative in most reports and the spacing at $`T^*`$ in the `_state` reports.*

For problems without a binary, Ruckig's durations were compared with the reference solutions: 20,019 general
jerk-limited moves with no unexpected difference, and 10,000 synchronized cases with two to six axes with no unexpected
and three known differences
([progress log](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/progress.md)).

## 4.5 Speed

Solver time only, without text input and output, on native x86-64 (AMD Ryzen 7 9850X3D,
[method and raw data](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/benchmark.md)):

| Binary | Binary (ns per call) | Ruckig (ns per call) |
|---|---:|---:|
| `velocity` | 4.4 | 31.7 |
| `position` | 8.5 | 55.7 |
| `scurve` | 13.5 | 58.3 |
| `position_jerk` | 31.0 | 142.6 |
| `brake` | 25.5 | 60.7 |

*Table 5. Median solver time.*

These figures compare unlike programs. Each binary solves one fixed one-axis problem and returns a compact record,
whereas Ruckig's `calculate` is a general solver for arbitrary states and many axes. The `scurve` and `position_jerk`
binaries have changed since they were timed. The three `_state` binaries are not in this benchmark.
`position_jerk_state` takes about 10 ms per call, measured under x86-64 emulation on Apple silicon
([analysis](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/moving-states-speed.md)).

## 4.6 Demonstration

One [robot demo](Robot-Demos), a camera carriage on a linear rail, replays answers recorded from `position_jerk` and
`position_jerk_state`. The multi-joint demos are not planned by verified code.

## 4.7 Errors found in the specifications

A proof shows that code meets a statement, not that the statement is the right one. Writing specifications, tests and
proofs exposed the following errors in statements
([comparison report](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/ruckig-comparison.md)):

| Error | Found by |
|---|---|
| A promised duration bound of $`10^{12}`$ s although the inputs allow $`2\cdot10^{12}`$ s | writing the test generator |
| `with_duration` admitted two readings of its rounding, and its tolerance was smaller than one rounding step | the implementing agent, before writing code |
| A purely relative error bound is impossible under underflow | the first verified binary, on six cases |

*Table 6. Specification errors and how they surfaced.*

A later review also
[corrected exact limit bounds that are false under rounding](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/progress.md)
in the updated target specifications, which no binary implements yet.

---
Previous: [3. Method](Method) · Next: [5. Limitations and threats to validity](Limitations-and-Threats-to-Validity)
