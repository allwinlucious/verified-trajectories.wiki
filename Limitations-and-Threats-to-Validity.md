# 5. Limitations and threats to validity

## 5.1 Where the binaries fall short

- **Range.** Limits must lie in $`[10^{-6}, 10^9)`$ and a motion may last at most $`7\cdot10^3`$ s. Everything else is
  refused with `ErrorInvalidInput` or `ErrorTrajectoryDuration`.
- **Tolerances grow with the limits.** The end state is reached only within a tolerance relative to the limits. At
  limits near $`10^9`$ and moves near $`7\cdot10^3`$ s the position allowance is about $`0.0125`$ units of length, and
  observed misses reach $`2\cdot10^{-3}`$. For `position_jerk_general` the allowance is wider, about $`0.8`$ units at
  that extreme; its measured errors stay below 2 % of it. Where Ruckig answers the same input, its end states are often closer
  ([section 4.4](Evaluation#44-comparison-with-ruckig)).
- **Braking accuracy.** The stop's duration is proved within $`8\cdot2^{-52}`$ of the optimum and measured at up to
  $`5.94`$; Ruckig's is typically closer.
- **Speed.** For jerk-limited moves between moving states, `position_jerk_state` takes 38 µs per call, 11 times as long as
  Ruckig, and `position_jerk_general` 81 to 359 µs on average by class of input. `multi_axis` takes milliseconds under
  emulation ([section 4.5](Evaluation#45-speed)). Nothing is proved about running time.

## 5.2 Trusted base

A reader of the results relies on the following without machine proof, or on proofs about only part of them.

| Trusted | Remark |
|---|---|
| The statements: specifications, Lean definitions and theorems, Rattle contracts | A contract [can say less than it appears to](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md#known-holes) |
| The restatement from Lean to AnTT | Written by hand; equivalence of meaning is argued in prose |
| Lean's kernel and the axioms `propext`, `Classical.choice`, `Quot.sound` | Applies to the Lean theorems |
| AnTT's kernel, elaborator and cache | Described upstream as new; [no person has read the kernel line by line](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md#what-is-trusted) |
| Rattle's front end | Upstream reports that it [silently miscompiles some programs](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md#known-bugs-in-the-front-end) |
| The semantics of Rattle's intermediate representation, the logic, the standard library's contracts | Definitions |
| The model of x86 and Linux | [Tested, not proved](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md#the-machine) |
| The `rattle` executable, its bootstrap, Bazel and caches | The backend's source is verified, the executable that runs is not |
| The code around the library | [Not proved](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/library.md#what-no-proof-covers): the step that joins the crates into one shared library, the C header and the Python package |
| The toolchain used in continuous integration | A [prebuilt community archive, pinned by checksum](https://github.com/allwinlucious/verified-trajectories/blob/main/.github/workflows/rattle.yml), to avoid the hours-long compiler build |

Rattle is a [research preview that is not security audited](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md)
and whose authors advise against production use [[13](References)].

The Lean axiom check in continuous integration fails on any axiom other than `propext`, `Classical.choice` and
`Quot.sound`, and on a public theorem missing from its list. It does not cover private declarations no public theorem uses.

## 5.3 What is not proved

- **Input and output.** Parsing, printing and the diagnostic replay in `main.rt` have no contracts.
- **Execution.** The contracts say nothing about running time, memory use or side channels, and a verified program can
  still [abort on resource exhaustion](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md#what-a-verified-build-guarantees).
- **Use of a profile.** The solvers' guarantees concern the exact real motion described by the returned numbers. The
  library's contract [extends them to its samples](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/library.md#what-is-proved), with $`2\cdot10^{-12}`$ of relative room on the
  acceleration limit and, in position control until the motion ends, on the speed limit. It does not state the jerk limit
  for differences of rounded samples. A controller that evaluates a profile with other code, or tracks it, is outside the
  guarantees.
- **Optimality through the library.** `plan` answers under the contract of the solver it chooses. For rest-to-rest moves
  without a jerk limit, the contract it uses leaves out the optimality clause, which is proved of the solver itself.
- **Which motion.** Optimality concerns the duration. The specifications do not select among several optimal motions.
- **Durations other than the optimum.** Only `velocity`, `position` and `scurve` have `with_duration`. For jerk-limited
  rest-to-rest moves the set of feasible durations is not characterized in Lean.
- **Missing solvers.** There is no binary for blends or for several axes that start or end in motion. The library treats
  one axis and has no control loop: it plans and samples, and does not replan from cycle to cycle
  ([specification](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/library-and-online-loop.md)). Position limits are not supported.
- **Exactly equal durations.** `multi_axis` in its mode `together` proves the axes' durations equal within a factor
  $`1 + 2^{-52}`$, not exactly.
- **Blends.** Several cases remain open. For a blend zone under an acceleration limit, Lean proves the
  full-speed blend optimal for turns $`\theta \le 120^\circ`$
  ([`zone_isLeast`](https://github.com/allwinlucious/verified-trajectories/blob/6fda969cac0abab27da467ad26898c84d8501f33/lean/Trajectories/BlendZone.lean#L1299-L1305))
  and not optimal for $`\theta > 120^\circ`$ where the turn has room
  ([`zone_not_optimal`](https://github.com/allwinlucious/verified-trajectories/blob/6fda969cac0abab27da467ad26898c84d8501f33/lean/Trajectories/BlendSharp.lean#L321-L329)). The fastest blend above
  $`120^\circ`$ is [described and computed](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/blend.md), not proved.

## 5.4 Threats to validity

**Is the specification right?** A wrong specification yields a proved wrong program. Tests and the comparison with
Ruckig reduce this risk for the inputs they sample; they do not remove it. [Section 4.7](Evaluation#47-errors-found-in-the-specifications)
shows that such errors occurred.

**Independence of the clean room.** The clean room restricts what an agent is given, by instruction. It cannot exclude
that a model's training data contained trajectory libraries, including Ruckig. It therefore supports a claim about the
inputs of a session, not about the originality of an algorithm.

**How much the specification gives away.** Several specifications state the optimum in closed form and sketch why it is
optimal, so the implementing agent did not have to discover the profile; its task was rounding and proof. Specifications
were also revised during implementation. In one case the
[section describing the algorithm](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/position-jerk-state-1dof.md#algorithm)
entered the specification in the same commit as the binary
([`6e0f0e9`](https://github.com/allwinlucious/verified-trajectories/commit/6e0f0e9)).

**Generalization about agents.** This is one project on one problem family, without a control condition and without
recorded effort or cost. It shows that such artifacts were produced; it does not measure how reliably or how cheaply
agents produce them.

**Measurements.** The test inputs come from generators written within the project. Continuous integration proves the
crates, and runs case files only for `multi_axis` and the library, **not** for the other nine binaries; the measurements
come from
[local runs](https://github.com/allwinlucious/verified-trajectories/blob/main/tools/readme_figures.sh), tied to binaries by their SHA-256, mostly under x86-64 emulation. The
reference computations are ordinary code and can be wrong themselves: while these measurements were made, an optimum
evaluated with 100 decimal digits turned out wrong in every digit on inputs that mix subnormal and ordinary numbers, and
is now recomputed with 1,000 digits where it disagrees with the answer. The comparison with Ruckig is exact on the
binaries' side; on Ruckig's side it relies on the values Ruckig reports and, for end states and limits, on replaying the
phases returned by its Python package where that gives bit-identical durations.

**Review.** The reviews recorded in the repository were performed by other agents. They are not a substitute for human
review of the statements, and this report is not peer reviewed.

---
Previous: [4. Evaluation](Evaluation) · Next: [6. Related work](Related-Work)
