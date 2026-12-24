# Machine-checked time-optimal motion profiles written by AI agents

*A technical report on the [verified-trajectories](https://github.com/allwinlucious/verified-trajectories) repository.
State: 24 December 2026.*

## Abstract

A motion planner decides how a robot joint speeds up and brakes within its limits on velocity, acceleration and jerk.
This report describes a project in which AI agents wrote such planners together with proofs that a machine checks.

For nine problems with one joint, the chain has four links: a written specification; a proof in Lean 4 that an explicit
motion is the fastest one over the real numbers; a program in [Rattle](https://github.com/anthropics/rattle) with a proved
contract; and an x86-64 binary. The contract covers rounding. It says that the returned motion keeps the limits and ends on
the target, each within a stated tolerance, and that its duration is within $`8 \cdot 2^{-52}`$ (relative, plus an underflow
term) of the optimum. No solver's proof uses the Lean proof: the theorem is restated by hand in AnTT, Rattle's proof
language, and proved again there.

Three more solvers move several joints from rest to rest, one moving joint in a given time, and several moving joints to a
common arrival. A library plans and samples motions from Python, C, C++ and Rust, and runs an online control loop with a
protective stop for one joint.

The scope is narrow. Tolerances at the target grow with the limits and can exceed a very small move. Nothing is proved about
running time, about position limits, or about the jump when the input of the control loop changes. The statements were written
by agents, and no human review of them is recorded. Rattle, its proof checker and its machine model have to be trusted.
A comparison with the Ruckig library on 407,285 inputs shows where the two agree, where Ruckig departs from the
specifications, and where Ruckig is the more accurate of the two.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/docs/media/moves-dark.png">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/docs/media/moves-light.png" width="900" alt="Velocity, acceleration and jerk over time for three moves computed by the verified binaries, with limits as dashed lines: a rest-to-rest move of 1 m in 1.483 s, a move from a moving start to a target behind it in 1.084 s, and an emergency stop in 0.517 s">
</picture>

*Figure 1. Three motions computed by the verified binaries of 23 December 2026. The curves are exact integrals of the
returned phases
([inputs and phases](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/readme-figures.json),
[plot script](https://github.com/allwinlucious/verified-trajectories/blob/main/tools/readme_figures.sh)).*

## Contents

| Section | Subject |
|---|---|
| [1. Introduction and contribution](Introduction) | Motivation, question, contributions, scope |
| [2. Problem definition and guarantees](Problem-Definition) | Notation, the problems, what is proved about each program |
| [3. Method](Method) | Specification, Lean, AnTT and Rattle, the binary, the agents, one worked example |
| [4. Evaluation](Evaluation) | Verification status, size, accuracy, comparison, speed, errors found |
| [5. Limitations and threats to validity](Limitations-and-Threats-to-Validity) | Shortfalls, trusted base, what is not proved |
| [6. Related work](Related-Work) | Trajectory generation, verified robotics and numerics, agents and proofs |
| [7. Conclusion and future work](Conclusion-and-Future-Work) | Findings and open items |
| [8. References](References) | Sources |
| [A. Reproducing the results](Reproducing-It) | Commands, requirements, what continuous integration checks |
| [B. Robot demos](Robot-Demos) | Robots posed along planned motions |

Links to source lines are pinned to commit
[`eafd7b1`](https://github.com/allwinlucious/verified-trajectories/tree/eafd7b1c12c8520826631db509d102818ca54edf). Other
links follow the `main` branch.

The project is independent and not affiliated with Anthropic or with the authors of
[Ruckig](https://github.com/pantor/ruckig). It contains no Ruckig code. It is free for noncommercial
use under [PolyForm Noncommercial](https://github.com/allwinlucious/verified-trajectories/blob/main/LICENSE), and [commercial use needs a paid license](https://github.com/allwinlucious/verified-trajectories/blob/main/COMMERCIAL.md); the
Rattle agent skills in [`.claude/skills/`](https://github.com/allwinlucious/verified-trajectories/tree/main/.claude/skills) are Apache-2.0.
