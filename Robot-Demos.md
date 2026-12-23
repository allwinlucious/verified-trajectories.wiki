# Appendix B. Robot demos

The demos pose robots in [MuJoCo](https://mujoco.org) along planned trajectories and plot each joint's motion against
its limits ([`examples/`](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/README.md)).

**Only the one-joint demo is planned by this repository's verified binaries.** The multi-joint demos are planned and
synchronized by Ruckig [[2](References)], not by verified code, because the repository has no verified multi-joint
library.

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

## B.2 Two-joint arm (planned by Ruckig)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/two_joint_arm-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/two_joint_arm-light.gif" width="900" alt="A two-joint arm moving, with each joint's motion plotted against its limits">
</picture>

[Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/two_joint_arm/README.md)

## B.3 Three-axis gantry (planned by Ruckig)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/gantry-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/gantry-light.gif" width="900" alt="A three-axis gantry moving, with each axis plotted against its limits">
</picture>

[Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/gantry/README.md)

## B.4 Franka arm, seven joints (planned by Ruckig)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/franka-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/franka-light.gif" width="900" alt="A Franka arm moving two cubes between two pedestals, with its seven joints plotted as shares of their limits">
</picture>

[Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/franka/README.md)

## B.5 Unitree G1 humanoid, 29 joints (planned by Ruckig)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/humanoid-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/humanoid-light.gif" width="900" alt="A Unitree G1 humanoid posed along a planned motion, with its joints plotted as shares of their limits">
</picture>

[Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/humanoid/README.md)

## B.6 What the demos do not show

Nothing is simulated: the robots are posed along the planned motion. Collisions are not checked and grasping is only
drawn. The limit checks on the samples are ordinary Python, not proofs. The proofs cover the solver functions in the
binaries, not their input and output, the sampling, the plots or MuJoCo.

Run a demo with `examples/run.sh rail` (or `two_joint_arm`, `gantry`, `franka`, `humanoid`, `all`).

---
Previous: [A. Reproducing the results](Reproducing-It) · [Contents](Home)
