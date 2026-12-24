# 7. Conclusion and future work

## 7.1 Conclusion

For nine motion problems with one joint and three with a given duration or several joints, AI agents produced programs with
machine-checked proofs that reach through floating-point rounding to an x86-64 binary. For the nine, the proof includes that
no motion within the limits is faster, up to a stated error. A library makes the one-joint solvers and the rest-to-rest solver
for several joints usable from Python, C, C++ and Rust, with a proved control loop and protective stop for one joint.

The statements are where errors remain possible. Ambiguous, impossible and too weak ones were found while writing the tests, by
an implementing agent, by running the first verified binary, and by reviews that looked for wrong programs that would still
meet a contract.

The wide input range has a visible price: tolerances that scale with the limits, and end states that at very large limits
miss the target more often than Ruckig's.

The result is narrower than a complete planner. Nothing is proved about position limits, about the jump when the
input of the control loop changes, or about time per call; the step from Lean to AnTT is checked by hand; and a substantial trusted base remains
([section 5](Limitations-and-Threats-to-Validity)).

## 7.2 Future work

The [roadmap](https://github.com/allwinlucious/verified-trajectories/blob/main/ROADMAP.md) is the authoritative plan.

| Item | Current state |
|---|---|
| Replace the hand-written AnTT statements by machine translation of the Lean theorems | [tried on two solvers](https://github.com/allwinlucious/verified-trajectories/blob/main/translated/README.md), with two axioms that the shipped crates do not use ([section 3.3](Method#a-trial-theorems-translated-from-lean)) |
| Control loop | [built and proved](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/controller/NOTES.md) for one joint; open are guarantees across a change of the input, the extreme positions of a motion, and several joints |
| Several joints that already move | a program for [zero end accelerations](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/moving_axes/NOTES.md), not yet in the library; for the general case [Lean theorems](Problem-Definition#28-problems-with-mathematics-but-no-program) only |
| Other ways to synchronize, disabled axes | [specification](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/many-axes-modes.md) only |
| Limits per direction, recovery from states outside the limits, minimum and discrete durations | [specification](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/limits-and-durations.md) and part of the mathematics in Lean; no program |
| Intermediate waypoints, position limits, tracking a moving target | not started |
| Robot demos in Isaac Sim | not started; [MuJoCo demos](Robot-Demos) exist |

There is no download yet. The library can be [packaged from a build](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/install.md), as a shared library and a
Python wheel for x86-64 Linux, but nothing is published.

## 7.3 Open questions

- What is the exact time-optimal blend for corners beyond $`120^\circ`$, and under a jerk limit
  ([open problems](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/math.md#open-problems))?
- Are two axioms an acceptable price for replacing hand-written restatements by translated theorems?
- How should contracts be presented so that a reader who does not know AnTT can review them? Rattle's authors list this
  as [open](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md#open-questions)
  as well.

---
Previous: [6. Related work](Related-Work) · Next: [8. References](References)
