# 7. Conclusion and future work

## 7.1 Conclusion

For nine one-axis motion problems, and for several axes from rest to rest, AI agents produced programs with machine-checked proofs that reach from a real-valued
optimality theorem through floating-point rounding to an x86-64 binary. Measured durations stayed within the proved
bounds on all timed cases, taken from eight of the ten binaries. The process also showed that the specification is where errors remain possible: statements
that were ambiguous or impossible were found while writing the tests, by an implementing agent and by running the first verified binary.

Widening the input range to limits below $`10^9`$ made the guarantees relative to the values, and the binaries were reproved
for it. It also made the price visible: tolerances that scale with the limits, somewhat slower closed-form
solvers, and, when compared with Ruckig over the same range, places where the verified binaries are worse.

The result is narrower than a complete planner. A library plans and samples motions of one axis, without a control loop;
several axes move only from rest to rest; one link in the
chain is checked by hand, and a substantial trusted base remains ([section 5](Limitations-and-Threats-to-Validity)).

## 7.2 Future work

The [roadmap](https://github.com/allwinlucious/verified-trajectories/blob/main/ROADMAP.md) is the authoritative plan.

| Item | Current state |
|---|---|
| Tighter end states at large limits | measured ([section 5.1](Limitations-and-Threats-to-Validity#51-where-the-binaries-fall-short)); not started |
| Replace the hand-written AnTT statements by machine translation of the Lean theorems | [one theorem translated and checked](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-translator.md); a bridge proof between the two kinds of real numbers is still needed |
| Control-loop library for C++ and Python | planning and sampling for one axis [built and proved](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/library.md); the control loop has a [specification](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/library-and-online-loop.md) and a [design](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/library-design.md), and is not built |
| Several axes | from rest to rest [built and proved](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/multi_axis/NOTES.md), in time or on a straight line; moving states and other modes have a [specification](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/many-axes-modes.md) only |
| Limits per direction, states outside the limits, duration settings | [specification](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/limits-and-durations.md) |
| Robot demos in Isaac Sim | not started; [MuJoCo demos](Robot-Demos) exist |
| Intermediate waypoints, position limits, tracking a moving target | not started |
| Faster solvers for moving states | `velocity_state` and `position_state` are done; for `position_jerk_state` there is an [analysis](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/moving-states-speed.md), and `position_jerk_general` has [further steps](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/general-solver-speed.md) |

The roadmap releases the library only after the general any-state solver is proved, which was done on 23 December 2026.
There is no installable package yet: the library is built from the repository.

## 7.3 Open questions

- What is the exact time-optimal blend for corners beyond $`120^\circ`$, and under a jerk limit
  ([open problems](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/math.md#open-problems))?
- Can Lean statements be carried into AnTT mechanically, or does each need a hand-written bridge?
- How should contracts be presented so that a reader who does not know AnTT can review them? Rattle's authors list this
  as [open](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md#open-questions)
  as well.

---
Previous: [6. Related work](Related-Work) · Next: [8. References](References)
