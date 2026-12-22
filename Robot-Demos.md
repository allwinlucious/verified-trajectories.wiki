# Robot demos

Robots in [MuJoCo](https://mujoco.org), moved by planned trajectories, with every joint's motion drawn against its
limits.

**Only the one-joint demo is planned by this repository's verified binaries.** The multi-joint demos are planned and
synchronised by [Ruckig](https://github.com/pantor/ruckig), not by verified code, because this repository has no
verified multi-joint library yet.

## Camera carriage on a rail (1 joint)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/rail-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/rail-light.gif" width="900" alt="A camera carriage moving along a rail, with its position, velocity, acceleration and jerk inside their limits">
</picture>

**Planned by the verified binaries** `position_jerk` and `position_jerk_state`: their recorded answers are replayed. [Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/rail/README.md)

## Two-joint arm (2 joints)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/two_joint_arm-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/two_joint_arm-light.gif" width="900" alt="A two-joint arm moving, with each joint's motion plotted against its limits">
</picture>

*Planned by Ruckig, not by verified code.* [Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/two_joint_arm/README.md)

## Three-axis gantry (3 joints)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/gantry-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/gantry-light.gif" width="900" alt="A three-axis gantry moving, with each axis plotted against its limits">
</picture>

*Planned by Ruckig, not by verified code.* [Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/gantry/README.md)

## Franka arm (7 joints)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/franka-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/franka-light.gif" width="900" alt="A Franka arm moving two cubes between two pedestals, with its seven joints plotted as shares of their limits">
</picture>

*Planned by Ruckig, not by verified code.* [Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/franka/README.md)

## Unitree G1 humanoid (29 joints)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/humanoid-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/humanoid-light.gif" width="900" alt="A Unitree G1 humanoid posed along a planned motion, with its joints plotted as shares of their limits">
</picture>

*Planned by Ruckig, not by verified code.* [Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/humanoid/README.md)

## What the demos do not show

Nothing is simulated: the robots are posed along the planned motion. Collisions are not checked and grasping is only
drawn. The limit checks on the samples are ordinary Python, not proofs. The proofs cover the solver functions in the
binaries, not the text going in and out, the sampling, the plots or MuJoCo.

Run them with `examples/run.sh rail` (or `two_joint_arm`, `gantry`, `franka`, `humanoid`, `all`); see
[examples/](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/README.md) for what is checked, the planner interface and the model licences.
