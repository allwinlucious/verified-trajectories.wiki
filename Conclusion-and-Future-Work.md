# 7. Conclusion and future work

## 7.1 Conclusion

For eight one-axis motion problems, AI agents produced programs with machine-checked proofs that reach from a real-valued
optimality theorem through floating-point rounding to an x86-64 binary. Measured durations stayed within the proved
bounds on all timed cases. The process also showed that the specification is where errors remain possible: statements
that were ambiguous or impossible were found while writing the tests, by an implementing agent and by running the first verified binary.

Widening the input range to limits below $`10^9`$ made the guarantees relative to the values, and all eight binaries were
reproved for it. It also made the price visible: tolerances that scale with the limits, somewhat slower closed-form
solvers, and, when compared with Ruckig over the same range, places where the verified binaries are worse.

The result is narrower than a usable planner. The programs are not a library, one axis is treated, one link in the
chain is checked by hand, and a substantial trusted base remains ([section 5](Limitations-and-Threats-to-Validity)).

## 7.2 Future work

The [roadmap](https://github.com/allwinlucious/verified-trajectories/blob/main/ROADMAP.md) is the authoritative plan.

| Item | Current state |
|---|---|
| Tighter end states at large limits | measured ([section 5.1](Limitations-and-Threats-to-Validity#51-where-the-binaries-fall-short)); not started |
| Replace the hand-written AnTT statements by machine translation of the Lean theorems | [one theorem translated and checked](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-translator.md); a bridge proof between the two kinds of real numbers is still needed |
| A binary for one axis from any state to any state | Lean proof done; binary in progress |
| Control-loop library for C++ and Python | [specification](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/library-and-online-loop.md) and [design](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/library-design.md); nothing built or proved |
| Many-axes synchronization modes | [specification](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/many-axes-modes.md); the time-synchronization core is partly proved |
| Limits per direction, states outside the limits, duration settings | [specification](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/limits-and-durations.md) |
| Robot demos in Isaac Sim | not started; [MuJoCo demos](Robot-Demos) exist |
| Intermediate waypoints, position limits, tracking a moving target | not started |
| Faster moving-state solver | [analysis](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/moving-states-speed.md) |

The roadmap releases the library only after the general any-state solver is proved; an importable C++ and Python library
without a proof verdict would then ship beside the verified control program, labeled as such.

## 7.3 Open questions

- What is the exact time-optimal blend for corners beyond $`120^\circ`$, and under a jerk limit
  ([open problems](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/math.md#open-problems))?
- Can Lean statements be carried into AnTT mechanically, or does each need a hand-written bridge?
- How should contracts be presented so that a reader who does not know AnTT can review them? Rattle's authors list this
  as [open](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md#open-questions)
  as well.

---
Previous: [6. Related work](Related-Work) · Next: [8. References](References)
