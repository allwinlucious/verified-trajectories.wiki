# Roadmap

The goal is to demonstrate that from a good spec, AI agents can prove the math, translate it into Rattle, and build a
binary that is proved to meet the spec. A feature counts as done only when its guarantees are machine-checked.
[ROADMAP.md](https://github.com/allwinlucious/verified-trajectories/blob/main/ROADMAP.md) is the authoritative plan.

## Where each problem stands

| Problem | Spec | Lean proof | Verified binary |
|---|---|---|---|
| Velocity, acceleration limit | done | done | done ¹ |
| Position, rest to rest | done | done | done ¹ |
| Velocity, jerk limit | done | done | done ¹ |
| Position, jerk limit, rest to rest | done | done | done ¹ |
| Braking from any state | done | done | done ¹ |
| Arbitrary start and target states | done | done | partly: the general jerk-limited move has no binary |
| Many axes, time-synchronized | done | partly | not started |
| Blends through a corner | done | partly | not started |

¹ Proved for the earlier input range ([[Guarantees and Trust]]).

The history of this table is in the [progress log](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/progress.md).

## Next steps

| Step | Status |
|---|---|
| Translate the Lean theorems into AnTT by machine instead of by hand | trial on [one theorem](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-translator.md); a bridge proof is still needed |
| A binary for one axis from any state to any state | in progress |
| Control-loop library for C++ and Python | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/library-and-online-loop.md) and a [design](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/library-design.md); nothing built or proved |
| Many-axes modes | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/many-axes-modes.md); nothing built or proved for the modes |
| Limits per direction, states outside the limits, duration settings | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/limits-and-durations.md); nothing built for it |
| Robot demos | [MuJoCo demos](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/README.md) exist; the Isaac Sim demos in the roadmap do not |
| Intermediate waypoints, position limits, tracking | not started |

The library is released only after the general any-state solver is proved. An importable C++/Python library without a
verdict will then ship beside the verified control program, labelled as such.

## Open questions

- Exact blend optima above 120° and under a jerk limit are research problems ([spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/blend.md),
  [math](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/math.md#open-problems)).
- Can the Lean statements be carried into AnTT mechanically, or does each need a hand-written bridge?
