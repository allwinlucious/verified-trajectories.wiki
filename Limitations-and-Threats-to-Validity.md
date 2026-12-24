# 5. Limitations and threats to validity

## 5.1 Where the programs fall short

- **Range.** Limits must lie in $`[10^{-6}, 10^9)`$ and the longest duration is $`7\cdot10^3`$ s. Everything else is
  refused. In `position_jerk_general` and `multi_axis` the limit applies before rounding, so a returned duration can be about
  $`1.6\cdot10^{-12}`$ s longer.
- **Tolerances grow with the limits.** The end state is reached only within a tolerance, which for joints that already move is
  relative to the limits. For a small move it can exceed the move itself
  ([section 2.9](Problem-Definition#29-what-is-proved-about-a-solver)). At limits near $`10^9`$ and moves near
  $`7\cdot10^3`$ s, observed misses reach $`2\cdot10^{-3}`$, and Ruckig's end states are more often on target
  ([section 4.4](Evaluation#44-comparison-with-ruckig)).
- **Answers that come too early** (known, being worked on). `fixed_duration` and `moving_axes` allow an end error that grows with
  the speed limit, even one the joint never gets near. For a tiny move under a very large limit, `moving_axes` can answer
  $`0.0704`$ s where an exact motion takes $`3.17`$ s, with a joint that hardly moves
  ([example](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/fixed-duration.md#several-joints)). A limit that the joint can reach avoids this.
- **States that are refused.** Some starts and targets close to the speed limit are refused although a motion exists, because the
  solvers accept only states from which every displacement can be reached. A state past a limit is refused, not recovered. The
  library allows the current state a relative $`10^{-12}`$ past one; what it proves, the least time included, is then
  for the limit raised that far.
- **Several joints.** From moving states, the accelerations at both ends must be zero. Nothing limits where a joint goes on the
  way, and it may take a detour to use up time. The proof bounds the common duration on one side only.
- **The control loop** is for one joint. Nothing is proved across a change of its input, and it replans from the numbers it is
  given. A `stop` that is refused, for example for a limit out of range, does not stop.
- **Planning again in every cycle** (known, being worked on). A caller that passes in the measured state each time starts a new
  plan each time, and the target may never be reached: a tiny difference in the state can make the fastest motion much longer
  ([open question](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/library-and-online-loop.md#open-questions)). Passing back the commanded state
  avoids this, because the loop then follows one motion.
- **Speed.** Nothing is proved about running time, and some inputs take a hundred times longer than typical ones
  ([section 4.5](Evaluation#45-speed)).

## 5.2 Trusted base

A reader of the results relies on the following without machine proof, or on proofs about only part of them. The repository
keeps [its own list](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/trust.md).

| Trusted | Remark |
|---|---|
| The statements: specifications, Lean theorems, Rattle contracts | Agents wrote them, and no human review of them is recorded. A contract [can say less than it appears to](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md#known-holes) |
| The restatement from Lean to AnTT | Written by hand and argued in prose. It matters only for reading the Lean theorem as a statement about the program: a binary's guarantee is AnTT's theorem |
| Lean's kernel, Mathlib with its prebuilt cache, and the axioms `propext`, `Classical.choice`, `Quot.sound` | Applies to the Lean theorems |
| AnTT's kernel, elaborator and cache | Described upstream as new; [no person has read the kernel line by line](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md#what-is-trusted) |
| Rattle's front end | Upstream reports that it [silently miscompiles some programs](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md#known-bugs-in-the-front-end) |
| The semantics of Rattle's intermediate representation, the logic, the standard library's contracts | Definitions |
| The model of x86 and Linux | [Tested, not proved](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md#the-machine) |
| The `rattle` executable, its bootstrap, Bazel and caches | The backend's source is verified, the executable that runs is not. Continuous integration uses a [prebuilt one, pinned by checksum](https://github.com/allwinlucious/verified-trajectories/blob/main/.github/workflows/rattle.yml) |
| The code around the solvers | [No proof covers](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/library.md#what-no-proof-covers) each program's text input and output, the step that joins the crates into `libmotion.so`, the C headers, the Python package, and the pointers that a caller passes in |
| The machine that runs it | An x86-64-v3 processor and the default floating-point environment. Nothing checks either: a program built with `-ffast-math` can void the bounds unnoticed |

Rattle is a [research preview that is not security audited](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md)
and whose authors advise against production use [[13](References)].

## 5.3 What is not proved

- **The whole motion, for eight solvers.** The contracts of `velocity`, `position`, `scurve`, `position_jerk`, `brake` and the
  three `_state` solvers bound the peaks or the phase ends of a profile of fixed shape, not every instant. The library states the limits at every rational time
  ([section 2.10](Problem-Definition#210-what-is-proved-about-the-library-and-the-control-loop)).
- **Execution.** The contracts say nothing about running time, memory use or side channels, and a verified program can
  still [abort on resource exhaustion](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md#what-a-verified-build-guarantees).
- **The machine code of the library.** The theorems of `motion`, `controller` and `ffi` are checked, but the step that joins them
  into `libmotion.so` compiles them again, and no theorem covers the result.
- **What the machine does.** A controller that evaluates a profile with other code, or a drive that does not follow it, is outside
  the guarantees.
- **Which motion.** Optimality concerns the duration. The specifications do not select among several optimal motions.
- **Exactly equal durations.** `multi_axis` in its mode `together` proves the axes' durations equal within a factor
  $`1 + 2^{-52}`$ plus $`2^{-1070}`$ s, not exactly, and an axis with almost nothing to move may stay still. `moving_axes` returns one number for all.
- **The Lean theorems on joints in motion** ([section 2.8](Problem-Definition#28-problems-with-mathematics-but-no-program))
  are about real numbers. Some hold only for jerk limit 1, and no program is joined to them.
- **Blends.** No program exists, and several cases are open. For a blend zone under speed and acceleration limits, without a jerk
  limit, Lean proves the full-speed blend optimal for turns $`\theta \le 120^\circ`$ when the turn fits the zone and both legs reach it
  ([`zone_isLeast`](https://github.com/allwinlucious/verified-trajectories/blob/eafd7b1c12c8520826631db509d102818ca54edf/lean/Trajectories/BlendZone.lean#L1300-L1305)). For
  $`\theta > 120^\circ`$ it is not optimal in a zone with room for a slowdown
  ([`zone_not_optimal`](https://github.com/allwinlucious/verified-trajectories/blob/eafd7b1c12c8520826631db509d102818ca54edf/lean/Trajectories/BlendSharp.lean#L324-L329)); the fastest
  blend there is [described and computed](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/blend.md), not proved. With a jerk limit, only bounds from both sides are
  proved, under [conditions on the zone and the limits](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/math.md#with-the-jerk-limit-everywhere).

## 5.4 Threats to validity

**Is the specification right?** A wrong specification yields a proved wrong program. Tests and the comparison with
Ruckig reduce this risk for the inputs they sample; they do not remove it. [Section 4.7](Evaluation#47-errors-found-in-the-statements)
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

**Measurements.** The test inputs come from generators written within the project. Continuous integration checks a few thousand
answers of each binary; the larger figures come from [runs made by hand](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/reproduce.md#the-measured-figures), tied to
binaries by their SHA-256. The reference computations are ordinary code and can be wrong themselves. The comparison with Ruckig
is exact on the binaries' side. On Ruckig's side it relies on the values Ruckig reports and, for end states and limits, on
replaying the phases returned by its Python package, which is not the pinned commit, where both give bit-identical durations.

**Review.** The reviews recorded in the repository were performed by other agents. They are not a substitute for human
review of the statements, and this report is not peer reviewed.

---
Previous: [4. Evaluation](Evaluation) · Next: [6. Related work](Related-Work)
