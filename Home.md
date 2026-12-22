# verified-trajectories

Robot motion code written by AI agents, with machine-checked proofs: Lean for the math,
[Rattle](https://github.com/anthropics/rattle) for the code, down to an x86-64 binary. [Lean](https://lean-lang.org)
checks mathematical proofs. Rattle is a Rust-like language whose build succeeds only if the program is proved to meet
its contracts; AnTT is the language of those proofs.

**The binaries are proved for an earlier input range** than the specs now ask for. See [[Guarantees and Trust]].

| Page | What is in it |
|---|---|
| [[How Agents Prove and Build It]] | The pipeline, the clean room, who did what, and the mistakes it caught |
| [[Guarantees and Trust]] | What is proved, what you have to trust, and the limits |
| [[Reading a Proof]] | One guarantee followed from Lean to AnTT to Rattle |
| [[Robot Demos]] | Five robots in MuJoCo, one of them moved by verified code |
| [[Measured Results]] | Accuracy, speed and the comparison with Ruckig |
| [[Reproducing It]] | Every check, and what it costs |
| [[Roadmap]] | What works, what is partly done, what is not started |

## The eight binaries

All are for one axis (one joint).

| The binary computes the fastest… | Limits | Spec | Lean | Code | Cases passed |
|---|---|---|---|---|---:|
| change of velocity | acceleration | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/velocity-1dof.md) | [proof](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/Velocity1D.lean) | [velocity](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/velocity) | 81,079 |
| change of velocity | + jerk | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/jerk-velocity-1dof.md) | [proof](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/Jerk1D.lean) | [scurve](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/scurve) | 40,273 |
| change of velocity, from any state | + jerk | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/velocity-state-1dof.md) | [proof](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/VelocityState1D.lean) | [velocity_state](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/velocity_state) | 20,310 |
| move, rest to rest | velocity, acceleration | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/position-1dof.md) | [proof](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/Position1D.lean) | [position](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position) | 40,126 |
| move, from any state | velocity, acceleration | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/position-state-1dof.md) | [proof](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/PositionState1D.lean) | [position_state](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_state) | 20,352 |
| move, rest to rest | + jerk | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/position-jerk-1dof.md) | [proof](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/PositionJerk1D.lean) | [position_jerk](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_jerk) | 20,259 |
| move, between moving states ¹ | + jerk | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/position-jerk-state-1dof.md) | [proof](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/PositionJerkState1D.lean) | [position_jerk_state](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_jerk_state) | 20,046 |
| emergency stop, from any state ² | + jerk | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/brake-1dof.md) | [proof](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/Brake.lean) | [brake](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/brake) | 20,148 |

¹ Acceleration must be zero at the start and at the end.<br/>
² Any state within the limits from which the velocity limit can still be kept.

## Find your way around the repository

| Folder | What it holds |
|---|---|
| [spec/](https://github.com/allwinlucious/verified-trajectories/blob/main/spec) | What the code must guarantee; the only description of the problem given for writing it |
| [lean/](https://github.com/allwinlucious/verified-trajectories/blob/main/lean) · [the math explained](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/math.md) | The proofs, with animations, and the open problems |
| [rattle/](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle) · [the code explained](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/verified-code.md) | The eight crates: code, contracts and proofs |
| [tests/](https://github.com/allwinlucious/verified-trajectories/blob/main/tests) · [oracle/ruckig/](https://github.com/allwinlucious/verified-trajectories/blob/main/oracle/ruckig) | Case generators, strict checkers, and the harness that runs Ruckig |
| [tools/](https://github.com/allwinlucious/verified-trajectories/blob/main/tools) · [jobs/](https://github.com/allwinlucious/verified-trajectories/blob/main/jobs) | Figures and numerical checks; remote builds |
| [examples/](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/README.md) | The robot demos |

This project is independent, and not affiliated with Anthropic or with Ruckig's authors. It contains no Ruckig code.
MIT licensed; Rattle's skills in [.claude/skills/](https://github.com/allwinlucious/verified-trajectories/blob/main/.claude/skills) are Apache-2.0.
