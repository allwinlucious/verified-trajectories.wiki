# 5. Limitations and threats to validity

## 5.1 The binaries implement an earlier input range

The current specifications state a **target**: positive limits in $`[10^{-6}, 10^9)`$, durations of at most
$`7\cdot10^3`$ s, an error for anything else, and accuracy bounds relative to the values. **No binary implements this
yet.** The proofs cover the earlier specifications
([as of commit `9d6362e`](https://github.com/allwinlucious/verified-trajectories/tree/9d6362ef1cbe5fa57fff555b7047777ce8e21219/spec)):

| Binary | Positive limits | States and displacement | Durations |
|---|---|---|---|
| `velocity` | $`[10^{-6}, 10^6]`$ | $`\lvert v_0\rvert, \lvert v_f\rvert \le 10^6`$ | up to $`10^{13}`$ s |
| `position` | $`[10^{-6}, 10^6]`$ | $`0 \le D \le 2000`$ | up to $`10^{13}`$ s |
| `scurve` | $`[10^{-6}, 10^6]`$ | $`\lvert v_0\rvert, \lvert v_f\rvert \le 2000`$ | up to $`10^{13}`$ s |
| `position_jerk` | $`[10^{-6}, 10^6]`$ | $`0 \le D \le 2000`$ | up to $`10^{13}`$ s |
| `brake` | $`[10^{-6}, 10^6]`$ | stoppable states | below $`10^{13}`$ s |
| `velocity_state` | $`[10^{-6}, 10^6]`$ | $`\lvert v_0\rvert, \lvert v_f\rvert \le 2000`$ | up to $`10^{13}`$ s |
| `position_state` | $`[10^{-6}, 10^6]`$ | $`\lvert D\rvert \le 10000`$ | up to $`10^{13}`$ s |
| `position_jerk_state` | $`[10^{-6}, 10^6]`$ | $`\lvert D\rvert \le 2000`$ | up to $`10^{13}`$ s |

*Table 7. Proved input domains; exact statements are in each crate's `specs/` and `NOTES.md`
([summary](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/verified-code.md)).*

The fixed tolerances of the earlier specifications can be weak on extreme inputs. For `position_jerk_state` on a
reversal lasting about $`4\cdot10^{12}`$ s, exact replay of the returned profile ends near $`-180`$ when the target is $`1`$,
about 181 units of length away, and the contract permits it because the allowance there is about 40,000
([notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_jerk_state/NOTES.md)). The
target specification rejects that duration. Closing the gap requires new code and new proofs
([plan](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/input-range-work.md),
[derivation of the new bounds](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/wide-limit-bounds.md)).

Invalid input is not reported uniformly. `brake` returns a profile with all durations zero, `velocity`, `position` and
`scurve` print `none`, and `position_jerk` and the three `_state` programs abort.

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
| The toolchain used in continuous integration | A [prebuilt community archive, pinned by checksum](https://github.com/allwinlucious/verified-trajectories/blob/main/.github/workflows/rattle.yml), to avoid the hours-long compiler build |

Rattle is a [research preview that is not security audited](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md)
and whose authors advise against production use [[13](References)].

The Lean axiom check in continuous integration fails on any axiom other than `propext`, `Classical.choice` and
`Quot.sound`, and on a public theorem missing from its list. It does not cover private declarations no public theorem uses.

## 5.3 What is not proved

- **Input and output.** Parsing, printing and the diagnostic replay in `main.rt` have no contracts.
- **Execution.** The contracts say nothing about running time, memory use or side channels, and a verified program can
  still [abort on resource exhaustion](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md#what-a-verified-build-guarantees).
- **Use of a profile.** The guarantees concern the exact real motion described by the returned numbers. A controller that
  evaluates that motion in floating point, samples it or tracks it is outside them.
- **Which motion.** Optimality concerns the duration. The specifications do not select among several optimal motions.
- **Durations other than the optimum.** `position_jerk` and the `_state` crates have no `with_duration`. For jerk-limited
  rest-to-rest moves the set of feasible durations is not characterized in Lean.
- **Missing solvers.** There is no binary for the general jerk-limited move, for synchronized axes or for blends, and no
  control-loop library ([specification only](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/library-and-online-loop.md)).
- **Blends.** Several cases remain open. In particular, for a blend zone under an acceleration limit, Lean proves the
  full-speed blend optimal for $`\cos(\theta/2) \ge 0.51`$, that is $`\theta \le 118.7^\circ`$
  ([`zone_isLeast`](https://github.com/allwinlucious/verified-trajectories/blob/151b888380c61b9f584ebde344aeb6da75868095/lean/Trajectories/BlendZone.lean#L1041-L1046)),
  and not optimal for $`\theta > 120^\circ`$
  ([`zone_not_optimal`](https://github.com/allwinlucious/verified-trajectories/blob/151b888380c61b9f584ebde344aeb6da75868095/lean/Trajectories/BlendSharp.lean#L324-L329)).
  Between the two, the [specification states the theorem](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/blend.md)
  for all $`\theta < 120^\circ`$ and argues it, but Lean does not prove it.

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

**Measurements.** The test corpora come from the earlier input range and from generators written within the project.
Continuous integration proves the crates but does **not** run the case files on the built binaries; the measurements
come from a [local run](https://github.com/allwinlucious/verified-trajectories/blob/main/tools/readme_figures.sh), tied to
binaries by their SHA-256.

**Review.** The reviews recorded in the repository were performed by other agents. They are not a substitute for human
review of the statements, and this report is not peer reviewed.

---
Previous: [4. Evaluation](Evaluation) · Next: [6. Related work](Related-Work)
