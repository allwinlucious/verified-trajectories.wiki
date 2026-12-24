# 4. Evaluation

This section reports what is verified, how large it is, how close the answers come to their proved bounds, how they compare
with an independent implementation, how fast the programs are, and what errors the process found. The guarantees come from the
proofs; the measurements do not add to them. Several solvers changed on 24 December 2026, so each table says which version it
measures.

## 4.1 Verification status

| Solver | Main Lean theorem | Code |
|---|---|---|
| `velocity` | `Velocity1D.fastest_isLeast` | [crate](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/velocity) |
| `position` | `Position1D.fastest_isLeast` | [crate](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/position) |
| `scurve` | `Jerk1D.fastest_isLeast` | [crate](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/scurve) |
| `position_jerk` | `PositionJerk1D.fastest_isLeast` | [crate](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/position_jerk) |
| `brake` | `Brake.optimal_stop`, `Brake.exists_stop` | [crate](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/brake) |
| `velocity_state` | `VelocityState1D.fastest_isLeast` | [crate](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/velocity_state) |
| `position_state` | `PositionState1D.fastest_isLeast` | [crate](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/position_state) |
| `position_jerk_state` | `PositionJerkState1D.fastest_isLeast` | [crate](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/position_jerk_state) |
| `position_jerk_general` | `PositionJerkGeneral1D.closed_isLeast` | [crate](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/position_jerk_general) |
| `multi_axis` | `SyncGeneral.sync_isLeast_of_rest`, not restated in AnTT | [crate](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/multi_axis) |
| `fixed_duration` | none for its answers; `PeakSpeed.covers_iff_jerk` for which durations are possible | [crate](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/fixed_duration) |
| `moving_axes` | `ManyAxes.sync_exists_isLeast`, not restated in AnTT | [crate](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle/moving_axes) |

*Table 1. The twelve solvers. [Section 2.9](Problem-Definition#29-what-is-proved-about-a-solver) has their proved bounds.*

At commit `eafd7b1` the continuous-integration runs of the
[Lean proofs](https://github.com/allwinlucious/verified-trajectories/actions/runs/51616743599), the [Rattle crates](https://github.com/allwinlucious/verified-trajectories/actions/runs/51616743567) and the
[comparison of Ruckig with the specifications](https://github.com/allwinlucious/verified-trajectories/actions/runs/51616743885) all succeeded. The second also checks at least
2,000 generated answers of each one-axis binary, 4,036 cases of `multi_axis`, 6,000 of `fixed_duration` and 1,500 of
`moving_axes`.

Larger runs were made by hand. On 23 December the first eight solvers answered
[714,391 cases](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/readme-figures.json), and a strict checker passed every answer. The figure belongs to the binaries of that day. Since then `velocity` and `brake`
compute differently, and the three `_state` solvers use faster shared arithmetic, with
[identical output on 152,090 cases](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/general-solver-speed.md). `position`, `scurve` and `position_jerk` still compute
the same way, but read their text input more strictly.

## 4.2 Size

| Crates | Code and contracts (`src/`) | Definitions (`specs/`) | Proofs |
|---|---:|---:|---:|
| the twelve solvers | 8,053 | 3,716 | 58,105 |
| `ramps`, exact numbers and enclosures shared by the solvers | 1,200 | 140 | 1,924 |
| `motion`, `controller` and `ffi`: library, control loop, C interface | 2,403 | 1,539 | 8,665 |

*Table 2. Lines at commit `eafd7b1`, counted with `wc -l`, comments and blank lines included. `src/` includes the unverified
input and output. Proofs include the `lemmas/` of `fixed_duration`; two files that `multi_axis` shares with `position_jerk` count once.*

The Lean development is 17,587 lines in 45 modules. The Git history starts on 20 December 2026. The repository does not
record agent effort, cost or human time, so none are reported.

## 4.3 Accuracy against the proved bounds

Each duration was compared with the optimum $`T^*`$, evaluated from the specification in high precision. The unit is
$`2^{-52}\,T^*`$, about 2 parts in $`10^{16}`$.

| Solver | Cases | Median error | Worst error | Proved bound |
|---|---:|---:|---:|---:|
| `velocity` | 92,544 | 0.18 | 0.93 | 2 |
| `position` | 33,457 | 0.19 | 0.94 | 8 |
| `scurve` | 42,602 | 0.19 | 1.19 | 8 |
| `position_jerk` | 44,068 | 0.17 | 1.26 | 8 |
| `brake` | 44,239 | 0.10 | 4.59 | 8 |
| `velocity_state` | 53,579 | 0.35 | 1.00 | 1 |
| `position_state` | 45,212 | 0.35 | 0.99 | 1 |
| `position_jerk_state` | 51,584 | 0.30 | 0.98 | 1 |

*Table 3. Error of the duration, leaving out the underflow term of the bound. Medians are over the random cases.
Source: [comparison report](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/ruckig-comparison.md). The current `velocity` and `brake` were measured. The three
`_state` solvers have become faster since, with
[identical output](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/general-solver-speed.md#done-enclosures-first) on 152,090 cases.*

The bounds of the `_state` solvers can hardly be tightened. **The stop has become more accurate:** its median error fell from 4.0 to
0.1 units on random inputs, under the same contract, because it now
[rounds its phase times to nearest](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/brake/NOTES.md#times-rounded-to-nearest) instead of downward.

`position_jerk_general` is not in this table. On 20,019 generated cases its durations are
[within 1.88 units in the last place](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/ruckig-comparison.md#other-comparisons-specs-against-ruckig) of the optimum.

## 4.4 Comparison with Ruckig

Ruckig is an independent time-optimal trajectory generator [[1](References), [2](References)]. It serves as a check on
the specifications and as a point of reference. Each binary and Ruckig (at a pinned commit, through its public API)
received the same inputs. Only inputs that the binary answers are compared: 407,285, from the whole accepted range, extreme
values included ([full report](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/ruckig-comparison.md)).

| Solver | Ruckig gives no answer | Median error, binary / Ruckig | Ruckig longer | Ruckig shorter | Ends off target, binary / Ruckig |
|---|---:|---:|---:|---:|---:|
| `velocity` | 673 | 0.18 / 0.18 | 0 | 0 | 20 / 20 |
| `position` | 357 | 0.19 / 0.23 | 0 | 0 | 0 / 0 |
| `scurve` | 558 | 0.19 / 0.17 | 0 | 0 | 0 / 0 |
| `position_jerk` | 671 | 0.17 / 0.44 | 0 | 829 | 0 / 0 |
| `brake` | 358 | 0.10 / 0.26 | 0 | 0 | 18 / 45 |
| `velocity_state` | 3,859 | 0.35 / 0.30 | 12 | 1,086 | 138 / 78 |
| `position_state` | 2,010 | 0.35 / 0.31 | 19 | 1,396 | 143 / 48 |
| `position_jerk_state` | 1,982 | 0.30 / 0.34 | 993 | 1,366 | 33 / 21 |

*Table 4. Medians in units of $`2^{-52}\,T^*`$, over the random cases. "Longer" and "shorter" count Ruckig durations that differ
from $`T^*`$ by more than $`10^{-8}\max(1\,\mathrm{s}, T^*)`$; no duration of a binary does. "Off target" counts ends more than
$`10^{-8}`$ (relative above 1) from the target, on the 396,346 cases that could be replayed exactly on both sides.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/docs/media/ruckig-range-dark.png">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/docs/media/ruckig-range-light.png" width="900" alt="Median and 99th percentile duration error of the verified binaries and of Ruckig on random inputs over the whole range, on a log scale. Most are near one unit; on four problems Ruckig's 99th percentile reaches 100 percent of the optimum">
</picture>

*Figure 4. Duration error on random inputs over the whole accepted range, with limits from $`10^{-6}`$ to $`10^9`$.*

**Where Ruckig is better.**

- **End states at very large limits.** For joints that already move, the binaries end off the target more often
  (last column), and for `position_state` also farther. Over every case a binary answers, the worst miss is $`2.1\cdot10^{-3}`$.
  That is inside the proved tolerance, which grows with the limits. On the ordinary generated cases neither side misses.
- **The least accurate 1 % of stop durations.** The 99th percentile is 1.32 units on random inputs against Ruckig's 0.98,
  although the typical stop is closer than Ruckig's.
- **Long motions.** The binaries refuse motions beyond $`7\cdot10^3`$ s, many of which Ruckig answers.

**Where Ruckig departs from the specification.** It gives no answer on 10,468 of the inputs; on 13 of these, boundary inputs of the
moving-state position problem, it crashes. Its longer durations are mostly real extra time; many are moves that need almost no
time, for which it returns a loop. Its shorter durations are not faster solutions of the same problem, which the theorems
exclude: 4,676 of these 4,677 motions, replayed exactly, keep the limits and end within $`10^{-8}`$ of the target without
reaching it, at inputs where $`T^*`$ jumps. For practical use such an answer is often the more useful one.

**Other solvers.** `moving_axes` and Ruckig give the same common duration to $`10^{-9}`$ in
[1,311 of 1,496 valid cases](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/moving_axes/NOTES.md#tests). In 169 Ruckig reports an error, of which 167 are
refused here too; in 11 it takes
more than $`7\cdot10^3`$ s; in 4 it is longer, and in 1 shorter. For `position_jerk_general` only ordinary generated cases
have been compared, not the wide range.

## 4.5 Speed

No running time is proved. These are measurements, on different machines, and only figures from one machine can be compared.

**Against Ruckig**, solver only, on the same ordinary cases, native x86-64 (AMD Ryzen 7 9850X3D)
([method](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/benchmark.md#solver-only-the-five-closed-form-binaries)):

| Solver | Binary | Ruckig |
|---|---:|---:|
| `position` | 10.9 ns | 57.5 ns |
| `scurve` | 17.6 ns | 63.5 ns |
| `position_jerk` | 30.8 ns | 144.1 ns |

*Table 5. Median time per call. The programs are unlike: each binary solves one fixed problem, whereas Ruckig's `calculate` is a
general solver for arbitrary states and many axes.*

The other solvers have changed since they were timed next to Ruckig, or never were, so **there is no current comparison for
them**. For jerk-limited moves between moving states, the versions that were timed were slower than Ruckig.

| Program | Time per call | Machine and source |
|---|---:|---|
| `velocity`, ordinary limits | 12 to 13 ns | [three cloud machines](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/benchmark.md#the-stop-and-velocity-since) |
| `brake`, ordinary limits | 41 to 45 ns | the same |
| `velocity_state`, `position_state` | about 6 µs | [Xeon Gold 5218](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/general-solver-speed.md#done-the-shared-faster-numbers), printing included |
| `position_jerk_state` | 26 µs | the same |
| `position_jerk_general` | 4.4 to 7.0 µs by class of input | [cloud machine](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_jerk_general/NOTES.md#running-time), printing included |
| `multi_axis`, `together`: 7 joints, 30 joints | 6.3 µs, 27 µs | [cloud machine](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/multi_axis/NOTES.md#running-time) |
| library, `plan` for one joint | 0.04 to 10.3 µs by kind of motion | [cloud machine](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/benchmark.md#the-librarys-sample-before-and-after) |
| library, `sample` | 0.47 to 0.89 µs by kind of motion | the same |
| control loop, `update` | 1.9 to 8.2 µs by kind of motion (median) | [cloud machine](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/controller/NOTES.md#time-per-call) |
| control loop, `stop` | 0.12 to 0.15 µs (median) | the same |

*Table 6. Current versions, averages unless marked.*

- **Slow inputs exist.** The slowest known input of `position_jerk_general` takes 0.6 ms. A `sample` that needs the exact numbers
  took up to 6.6 µs on planned motions. An `update` took up to 57 µs at the 99th percentile. A stop near the edge of
  what is accepted needs exact arithmetic: over random inputs from the whole range the average is 7 to 13 µs.
- **What became faster on 24 December**, with the same output on all cases tried: `sample` by 11 to 17 times, and `multi_axis` by
  160 to 630 times.
- **Not timed natively:** `fixed_duration` and `moving_axes`. Under emulation on a Mac, `moving_axes` takes
  [2.9 ms for 7 joints](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/moving_axes/NOTES.md#time).

## 4.6 Demonstration

Five [robot demos](Robot-Demos) replay recorded answers of the verified binaries `position_jerk`, `position_jerk_state`,
`multi_axis` and `moving_axes`.

## 4.7 Errors found in the statements

A proof shows that code meets a statement, not that the statement is the right one. Writing specifications, tests and
proofs, and reviewing the contracts, exposed errors in statements
([comparison report](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/ruckig-comparison.md), [progress log](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/progress.md)):

| Error | Found by |
|---|---|
| A promised duration bound of $`10^{12}`$ s although the inputs then allowed $`2\cdot10^{12}`$ s | writing the test generator |
| `with_duration` admitted two readings of its rounding, and its tolerance was smaller than one rounding step | the implementing agent, before writing code |
| A purely relative error bound is impossible under underflow | the first verified binary, on six cases |
| A `position` program that never moves met the contract for every distance below $`10^{-8}`$; the bound is now $`2^{-64}`$ | a review of the contracts |
| The library could refuse some valid moves and still meet its contract | the same review |
| `fixed_duration` could stand still when the speed change did not fit in the given time | a later review |

*Table 7. Errors in specifications and contracts. The last three contracts were tightened.
`fixed_duration` never did what its contract allowed; `position` does stand still, but only below $`2^{-74}`$.*

---
Previous: [3. Method](Method) · Next: [5. Limitations and threats to validity](Limitations-and-Threats-to-Validity)
