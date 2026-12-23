# Machine-checked time-optimal motion profiles written by AI agents

*A technical report on the [verified-trajectories](https://github.com/allwinlucious/verified-trajectories) repository.*

## Abstract

A motion planner decides how a robot joint accelerates and brakes within its velocity, acceleration and jerk limits. This
report describes a project in which AI agents produced such planners together with machine-checked proofs. For nine
one-axis problems the chain consists of a written specification; a proof in Lean 4 that an explicit motion is time-optimal over
the real numbers; a program in [Rattle](https://github.com/anthropics/rattle) whose contracts are proved, down to
IEEE 754 binary64 rounding, to keep the limits, reach the target and return a duration within a stated bound of the
optimum; and an x86-64 binary produced by Rattle's verified backend. The Lean optimality theorems are restated by hand
in AnTT, the proof language of Rattle, and proved again there. A tenth binary moves several axes together from rest to
rest, and a library plans and samples motions of one axis from Python, C, C++ and Rust. The proved duration errors of
the one-axis binaries are at most $`8 \cdot 2^{-52}`$ relative, plus an underflow term. All ten accept limits in
$`[10^{-6}, 10^9)`$ and motions of at most $`7 \cdot 10^3`$ s. For eight of them, every answer on 714,391 test cases
passed a strict checker, and on the 360,827 cases that have an optimum to compare with, every duration lay within its
bound. A comparison with the Ruckig library on 407,285
inputs shows agreement on ordinary inputs, disagreements at the edges of the range, and places where the verified
binaries are worse: less accurate stops, larger end-state errors at very large limits and, for jerk-limited moves between
moving states, 11 times the running time. The scope is narrow: the library treats one axis and has no control loop,
several axes move only from rest to rest, the step from Lean to AnTT is checked only by human reading, and Rattle, its proof checker and its machine model belong
to the trusted base.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/docs/media/moves-dark.png">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/docs/media/moves-light.png" width="900" alt="Velocity, acceleration and jerk over time for three moves computed by the verified binaries, with limits as dashed lines: a rest-to-rest move of 1 m in 1.483 s, a move from a moving start to a target behind it in 1.084 s, and an emergency stop in 0.517 s">
</picture>

*Figure 1. Three motions computed by the verified binaries. The curves are exact integrals of the returned phases
([inputs and phases](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/readme-figures.json),
[plot script](https://github.com/allwinlucious/verified-trajectories/blob/main/tools/readme_figures.sh)).*

## Contents

| Section | Subject |
|---|---|
| [1. Introduction and contribution](Introduction) | Motivation, question, contributions, scope |
| [2. Problem definition and guarantees](Problem-Definition) | Notation, the problems, what is proved about each binary |
| [3. Method](Method) | Specification, Lean, AnTT and Rattle, the binary, the agents, one worked example |
| [4. Evaluation](Evaluation) | Verification status, size, accuracy, comparison, speed, errors found |
| [5. Limitations and threats to validity](Limitations-and-Threats-to-Validity) | Shortfalls, trusted base, what is not proved |
| [6. Related work](Related-Work) | Trajectory generation, verified robotics and numerics, agents and proofs |
| [7. Conclusion and future work](Conclusion-and-Future-Work) | Findings and open items |
| [8. References](References) | Sources |
| [A. Reproducing the results](Reproducing-It) | Commands, requirements, what continuous integration checks |
| [B. Robot demos](Robot-Demos) | Simulator renderings, and which of them use verified code |

Links to source lines are pinned to commit
[`6fda969`](https://github.com/allwinlucious/verified-trajectories/tree/6fda969cac0abab27da467ad26898c84d8501f33). Other
links follow the `main` branch.

The project is independent and not affiliated with Anthropic or with the authors of
[Ruckig](https://github.com/pantor/ruckig). It contains no Ruckig code. It is free for noncommercial
use under [PolyForm Noncommercial](https://github.com/allwinlucious/verified-trajectories/blob/main/LICENSE), and [commercial use needs a paid license](https://github.com/allwinlucious/verified-trajectories/blob/main/COMMERCIAL.md); the
Rattle agent skills in [`.claude/skills/`](https://github.com/allwinlucious/verified-trajectories/tree/main/.claude/skills) are Apache-2.0.
