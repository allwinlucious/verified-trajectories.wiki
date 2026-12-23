# Appendix B. Robot demos

The demos pose robots in [MuJoCo](https://mujoco.org) along planned trajectories and plot each joint's motion against
its limits ([`examples/`](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/README.md)).

**Four of the five demos are planned by this repository's verified binaries.** The gantry is planned by
Ruckig [[2](References)], not by verified code: it passes through points while moving, and the verified binary for several
joints ([`multi_axis`](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/multi_axis/NOTES.md)) only
moves from rest to rest.

## B.1 Camera carriage on a rail (1 joint, verified binaries)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/rail-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/rail-light.gif" width="900" alt="A camera carriage moving along a rail, with its position, velocity, acceleration and jerk inside their limits">
</picture>

The demo replays the [recorded answers](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/rail/answers.json)
of `position_jerk` and `position_jerk_state` (the current binaries give the same answers as those first recorded). Each
move is time-optimal between its two states to within the proved
bound; the sequence as a whole is not claimed to be, since the intermediate points and speeds were chosen by hand
([details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/rail/README.md)).

## B.2 Two-joint arm (verified binary)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/two_joint_arm-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/two_joint_arm-light.gif" width="900" alt="A two-joint arm moving, with each joint's motion plotted against its limits">
</picture>

Planned by the verified binary [`multi_axis`](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/multi_axis/NOTES.md), one call per move. Both joints arrive together to within rounding: their
proved durations agree within a factor `1 + 2⁻⁵²`, and no theorem says they are exactly equal.

[Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/two_joint_arm/README.md)

## B.3 Three-axis gantry (planned by Ruckig)

Planned and synchronized by Ruckig, not by verified code, so no animation of it is shown here.

[Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/gantry/README.md)

## B.4 Franka arm, seven joints (verified binary)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/franka-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/franka-light.gif" width="900" alt="A Franka arm moving two cubes between two pedestals, with its seven joints plotted as shares of their limits">
</picture>

Planned by the verified binary [`multi_axis`](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/multi_axis/NOTES.md), one call per move. All seven joints arrive together to within rounding. The
joint positions come from inverse kinematics that is not verified.

[Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/franka/README.md)

## B.5 Unitree G1 humanoid, 29 joints (verified binary)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/humanoid-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/humanoid-light.gif" width="900" alt="A Unitree G1 humanoid posed along a planned motion, with its joints plotted as shares of their limits">
</picture>

Planned by the verified binary [`multi_axis`](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/multi_axis/NOTES.md), one call per move, for all 29 body joints in its straight-line mode. The robot
does not balance.

[Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/humanoid/README.md)

## B.6 What the demos do not show

Nothing is simulated: the robots are posed along the planned motion. Collisions are not checked and grasping is only
drawn. The limit checks on the samples are ordinary Python, not proofs. The proofs cover the solver functions in the
binaries, not their input and output, the sampling, the plots or MuJoCo.

Run a demo with `examples/run.sh rail` (or `two_joint_arm`, `gantry`, `franka`, `humanoid`, `all`).

---
Previous: [A. Reproducing the results](Reproducing-It) · [Contents](Home)
