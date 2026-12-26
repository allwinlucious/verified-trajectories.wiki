# Appendix B. Robot demos

The demos pose robots in [MuJoCo](https://mujoco.org) along planned trajectories and plot each joint's motion against
its limits ([`examples/`](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/README.md)).

**All six demos are planned by this repository's verified binaries.** The demos replay recorded answers; the Franka's fingers
are not planned.

## B.1 Camera carriage on a rail (1 joint, verified binaries)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/rail-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/rail-light.gif" width="900" alt="A camera carriage moving along a rail, with its position, velocity, acceleration and jerk inside their limits">
</picture>

The demo replays the [recorded answers](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/rail/answers.json)
of `position_jerk` and `position_jerk_state`. Each move is time-optimal between its two states to within the proved
bound; the sequence as a whole is not claimed to be, since the intermediate points and speeds were chosen by hand
([details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/rail/README.md)).

## B.2 Two-joint arm (verified binary)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/two_joint_arm-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/two_joint_arm-light.gif" width="900" alt="A two-joint arm moving, with each joint's motion plotted against its limits">
</picture>

Planned by the verified binary [`multi_axis`](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/multi_axis/NOTES.md), one call per move. Both joints arrive together to within rounding: their
proved durations agree to about one part in `2⁵²`, unless a joint has almost nothing to move and stays still
([section 2.9](Problem-Definition#29-what-is-proved-about-a-solver)).

[Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/two_joint_arm/README.md)

## B.3 Three-axis gantry (verified binary)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/gantry-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/gantry-light.gif" width="900" alt="A three-axis gantry picks three boxes and stacks them, with the gripper's path in 3D and the three axes' motion as shares of their limits">
</picture>

Planned by the verified binary [`moving_axes`](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/moving_axes/NOTES.md), one call per move. The gripper passes the
points above the boxes while moving, and all three axes take exactly the same time for each move. That time is at most one
binary64 number later than the shortest in which all three can end exactly on target. The planner does not limit where an axis
goes on the way. A point added in the middle of each crossing keeps the lift below its end stop, which is checked, not proved.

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

## B.6 Delta robot within its torque limits (3 motors, verified binary)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/delta-dark.gif">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/examples/media/delta-light.gif" width="900" alt="A delta robot picks up a box and places it, once with guessed acceleration limits, where two motors pass their torque limit, and once with limits from the torques, with the torque of each motor plotted beside it">
</picture>

A pick-and-place delta robot moves a box in six moves. Its shape is the model [`irb360`](https://github.com/micmzr/MecHaRo-Lab_IRB360); masses and motor limits are made up for the demo. The torque of each motor
depends on the pose, the speed and the load, so each move gets its own limits: a move is a straight line in the three motor
angles, and limits on the progress along it are worked out from a model of the robot with its closed chain, with margins
from bounds on how fast the model changes. The verified binary
[`position_jerk`](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_jerk/NOTES.md) plans that progress from rest to rest.

The finished motion is checked at every moment: torques at samples, plus the most they can change in between.

| Acceleration limits | Cycle | Largest torque |
|---|---:|---:|
| guessed, 200 rad/s² | 0.716 s | 171 % of the limit |
| from the torque limits | 0.727 s | 95.8 % of the limit |

This is a calculation with margins for a model, not a machine-checked proof. Only the planner's
solver is proved. The model has no friction, and rounding is not bounded.

[Details](https://github.com/allwinlucious/verified-trajectories/blob/main/examples/delta/README.md)

## B.7 What the demos do not show

Nothing is simulated: the robots are posed along the planned motion. Collisions are not checked and grasping is only
drawn. The limit checks on the samples are ordinary Python, not proofs. The proofs cover the solver functions in the
binaries, not their input and output, the sampling, the plots or MuJoCo.

Run a demo with `examples/run.sh rail` (or `two_joint_arm`, `gantry`, `franka`, `humanoid`, `delta`, `all`).

---
Previous: [A. Reproducing the results](Reproducing-It) · [Contents](Home)
