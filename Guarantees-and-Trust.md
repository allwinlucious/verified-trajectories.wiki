# Guarantees and what you trust

## What a binary is proved to do

- **Safety.** The returned motion keeps the limits and reaches the target, within bounds stated in the contract, with
  floating-point rounding included.
- **Optimality.** No motion within the limits is faster (for `brake`: no stop is sooner), and the returned duration is
  within a proved rounding error of that optimum. The bounds are in [[Reading a Proof]].

The repository's [axiom check](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/scripts/CheckAxioms.lean) lists 126 main Lean theorems; CI fails if any of
them rests on `sorry`.

## The input range: read this first

The specs state the **target** range (limits in `[1e-6, 1e9)`, duration at most `7e3 s`, errors otherwise) and
relative, ulp-floored accuracy bounds. **The eight binaries are still proved against the earlier specs** and do not
implement that yet:

- limits up to `1e6`, durations up to `1e13`;
- old caps (`±1e6` / `±2000` velocities, `2000` / `10000` displacements);
- fixed tolerances, for example `1e-8` on distances and velocities, `1e-12` limit allowances, and `T_stop < 1e13`
  for the stop. Velocity and acceleration may exceed a limit by up to one part in 10¹², and the target is normally
  reached to within 10⁻⁸.

Each crate's `specs/` and `NOTES.md`, and each spec's status paragraph, record them exactly. The work to close the gap
is in [docs/input-range-work.md](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/input-range-work.md), and the new bounds are derived in
[docs/wide-limit-bounds.md](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/wide-limit-bounds.md).

## What you have to trust

You don't have to trust the agents, or read their 24,000 lines of AnTT proofs: a machine checks those. You do have
to trust:

- **The statements.** Read the [specs](https://github.com/allwinlucious/verified-trajectories/blob/main/spec), the Lean definitions and theorem statements, and the Rattle
  contracts.
- **The step from Lean to AnTT.** Agents restated each theorem by hand and proved it again. No machine checks that the
  two statements mean the same; [the guide](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-to-antt.md) lets you compare them. Rattle's automatic
  translator has [worked on a trial theorem](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-translator.md), but no binary uses it yet.
- **The checkers.** Lean's kernel with its three standard axioms, and Rattle's trusted base: its front end, its logic
  and its models of x86 and Linux. Rattle is a research preview with
  [known holes](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md).

## Where the proofs stop

- The contracts cover the solver functions, for the input ranges each binary implements. The text input and output
  around them is not verified, and neither is speed.
- The three `_state` binaries still carry the old fixed allowances on extreme inputs. For example, on a reversal
  lasting 4·10¹² s, `position_jerk_state` ends
  [about 181 m from its target](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/position-jerk-state-1dof.md#binary64-guarantees), and its old contract allows
  it. The updated spec rejects that duration (above `7e3 s`) and uses relative bounds instead.
- `position_jerk_state` is slow: about 10 ms per call, too slow for a fast control loop
  ([analysis](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/moving-states-speed.md)).
- There is no library, no verified binary for the general jerk-limited move, and nothing verified for several axes
  ([[Roadmap]]).
