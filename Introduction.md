# 1. Introduction and contribution

## 1.1 Motivation

A trajectory generator turns a target state and a set of limits into a motion over time. It is a small, mathematical and
safety-relevant component: an answer that exceeds a limit, misses the target or is needlessly slow is a fault, and testing
can only sample the space of inputs.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/race-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/race-light.gif" width="900" alt="A race over one metre, from rest to rest. A blue dot, the proved move, comes to rest at 1 m after 1.483 s. 240 grey dots, other moves within the same limits, all come to rest later; some are ahead for a moment but overshoot">
</picture>

*Figure 2. One metre from rest to rest, with at most 1 m/s, 3 m/s² and 20 m/s³. The blue move was planned by the verified
binary `position_jerk`. The 240 grey ones were made up in ordinary Python and keep the same limits to within $`10^{-9}`$
([how](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/README.md#run-them)). A test shows that none
of the 240 is faster. The theorem says so of every motion within the limits.*

This makes a trajectory generator a suitable object for two questions:

1. Can a planner be specified so precisely that a machine can decide whether a program meets the specification, rounding
   included?
2. Given such specifications, can AI agents produce both the program and the proof?

The repository states its [goal](https://github.com/allwinlucious/verified-trajectories/blob/main/ROADMAP.md) as
demonstrating that from a good specification, AI agents can prove the mathematics, translate it into Rattle and build a
binary that is proved to meet the specification.

The agents write programs and proofs; proof checkers decide what counts as proved. A reader therefore does not need to trust
the agents or read their proofs, but does need to trust the statements that were proved, which agents wrote too, and the
tools that checked them ([section 5](Limitations-and-Threats-to-Validity#52-trusted-base)).

## 1.2 Approach

```mermaid
flowchart LR
    S["Specification<br/>(physics terms)"] --> L["Lean 4 proof<br/>time-optimal over the reals"]
    L -.->|"restated by hand,<br/>proved again"| A["AnTT theorem"]
    S --> C["Rattle code<br/>and contracts"]
    A --> C
    C -->|"verified backend"| B["x86-64 binary"]
    S --> T["Tests and strict checkers"]
    B --> T
```

*Figure 3. The chain from specification to binary. The dashed step is checked by no program.
[Section 3](Method) describes each step.*

## 1.3 Contributions

1. **Theorems in Lean 4** on the fastest motions of one joint under velocity, acceleration and jerk limits, up to arbitrary
   start and target states; on stops; on several joints that arrive together; and partial results on blends through a corner
   ([`lean/`](https://github.com/allwinlucious/verified-trajectories/tree/main/lean), 470 public theorems in the
   [axiom check](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/scripts/CheckAxioms.lean)).
2. **Twelve verified solvers** in Rattle
   ([`rattle/`](https://github.com/allwinlucious/verified-trajectories/tree/main/rattle)): nine for the fastest motion of one
   joint, and one each for several joints from rest to rest, one moving joint in a given time, and several moving joints
   together. [Section 2.9](Problem-Definition#29-what-is-proved-about-a-solver) states what is proved about each.
3. **A library with an online control loop**,
   [`motion`](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/library.md) and
   [`controller`](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/controller/NOTES.md): it chooses the
   solver, samples the motion at any time, and for one joint follows, replans and stops once per control cycle. It is called
   from Python, C, C++ and Rust.
4. **An account of how agents produced them**, including a clean-room rule for the code and the errors in specifications and
   contracts that the process exposed ([section 3.5](Method#35-how-the-agents-did-it),
   [section 4.7](Evaluation#47-errors-found-in-the-statements)).
5. **A measured evaluation** against the proved bounds and against Ruckig [[1](References), [2](References)] used as a black
   box ([section 4](Evaluation)).

No systematic literature review was carried out, and no claim of priority is made.

## 1.4 Scope

| | Covered | Not covered |
|---|---|---|
| One joint | any state to any state, to a position or a speed; stop; control loop | position limits, limits that differ by direction, states well outside the limits |
| Several joints | rest to rest, together or on a straight line; between moving states with zero acceleration at both ends | nonzero end accelerations, a control loop |
| Paths | | waypoints and blends through a corner have no program |

The library offers the solvers for one joint and the rest-to-rest solver for several. The two for joints that already move
and have to arrive at a given or a common time are separate programs.
[Section 5](Limitations-and-Threats-to-Validity) gives the details.

---
Previous: [Abstract](Home) · Next: [2. Problem definition and guarantees](Problem-Definition)
