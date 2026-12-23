# 1. Introduction and contribution

## 1.1 Motivation

A trajectory generator turns a target state and a set of kinematic limits into a motion over time. It is a small,
mathematical and safety-relevant component: an answer that exceeds a limit, misses the target or is needlessly slow is a
fault, and testing can only sample the space of inputs. These properties make it a suitable object for two questions:

1. Can a planner be specified so precisely that a machine can decide whether a program meets the specification, rounding
   included?
2. Given such specifications, can AI agents produce both the program and the proof?

The repository states its [goal](https://github.com/allwinlucious/verified-trajectories/blob/main/ROADMAP.md) as
demonstrating that from a good specification, AI agents can prove the mathematics, translate it into Rattle and build a
binary that is proved to meet the specification.

The division of labor is that the agents write programs and proofs, and proof checkers decide what counts as proved. A
reader therefore does not need to trust the agents or read their proofs, but does need to trust the statements that were
proved and the tools that checked them ([section 5](Limitations-and-Threats-to-Validity#52-trusted-base)).

## 1.2 Approach

```mermaid
flowchart LR
    S["Specification<br/>(physics terms)"] --> L["Lean 4 proof<br/>time-optimal over the reals"]
    L -->|"restated by hand,<br/>proved again"| A["AnTT theorem"]
    S --> C["Rattle code<br/>and contracts"]
    A --> C
    C -->|"verified backend"| B["x86-64 binary"]
    S --> T["Tests and strict checkers"]
    B --> T
```

*Figure 2. The chain from specification to binary. [Section 3](Method) describes each step.*

## 1.3 Contributions

1. **Time-optimality theorems in Lean 4** for one-axis problems with velocity, acceleration and jerk limits, up to the
   case of arbitrary start and target states, together with braking, partial results for synchronized axes, and results
   on blends through a corner
   ([`lean/`](https://github.com/allwinlucious/verified-trajectories/tree/main/lean), 352 public theorems listed in the
   [axiom check](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/scripts/CheckAxioms.lean)).
2. **Ten verified solvers** in Rattle, nine for one axis and one for several axes from rest to rest, each with a proof
   that the returned motion keeps the limits up to a stated rounding allowance, reaches the target within a stated
   tolerance, and has a duration within a stated bound of the real optimum under binary64 rounding ([`rattle/`](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle)).
3. **A library for one axis**, [`motion`](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/library.md), that chooses the solver for an input and samples the
   motion at any time, with a proof that the samples keep the speed and acceleration limits and that the motion ends on
   the target, each within a stated tolerance. It is called from Python, C, C++ and Rust.
4. **An account of how agents produced them**, including a clean-room rule for the code and the specification errors that
   the process exposed ([section 3.5](Method#35-how-the-agents-did-it), [section 4.7](Evaluation#47-errors-found-in-the-specifications)).
5. **A measured evaluation** of the binaries against their proved bounds and against Ruckig [[1](References),
   [2](References)] used as a black box ([section 4](Evaluation)).

No systematic literature review was carried out, and no claim of priority is made.

## 1.4 Scope

Nine solvers and the library treat **one joint**, up to the general jerk-limited move between arbitrary states. The tenth,
[`multi_axis`](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/multi_axis/NOTES.md), moves several joints together, but only from
rest to rest. The library plans and samples; it has no control loop and does not replan from cycle to cycle. Synchronized
axes that start or end in motion, and corner blends, have partly proved mathematics and no program. The solvers
for jerk-limited moves between moving states are much slower than Ruckig ([section 4.5](Evaluation#45-speed)). [Section 5](Limitations-and-Threats-to-Validity) gives the details.

---
Previous: [Abstract](Home) · Next: [2. Problem definition and guarantees](Problem-Definition)
