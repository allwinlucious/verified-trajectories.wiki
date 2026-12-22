# Measured results and comparisons

The proofs say how far a binary's answer may be from the exact one. These are measurements of how far it is.

## Accuracy of the eight binaries

On 262,593 cases, every answer passed its strict checker, and every fastest duration stayed inside its proved bound
([raw numbers and binary hashes](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/readme-figures.json)).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/docs/media/accuracy-dark.png">
  <img src="https://raw.githubusercontent.com/allwinlucious/verified-trajectories/main/docs/media/accuracy-light.png" width="900" alt="For each of the eight binaries, the middle and worst error in the duration as a share of the proved bound. The worst cases are 46 % for velocity, 12 % for position, 15 % for velocity with a jerk limit, 18 % for the rest-to-rest jerk-limited move, 74 % for the stop, and 99.6 %, 98.5 % and 95 % for the three binaries that start from any or a moving state">
</picture>

The bounds are at most 8 parts in 2⁵², about 2 femtoseconds on a one-second move. For the three binaries that start
from any or a moving state the worst case nearly reaches the bound, so the proofs promise little more error than
really occurs.

## Against Ruckig

[Ruckig](https://github.com/pantor/ruckig), at a pinned commit and through its public API, runs against the same specs
in CI as an independent check. Within the old test range the two agree, apart from known differences listed in the
specs, the [comparison](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/ruckig-comparison.md) and the [progress log](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/progress.md).

Worst duration error, binary and Ruckig, on the cases both solve (1 ulp here is about one last binary digit):

| Binary | Binary's worst | Ruckig's worst | Note |
|---|---:|---:|---|
| `velocity` | 0.92 ulp | 0.92 ulp | identical `fastest` durations on all 16,058 shared cases |
| `position` | 1.14 ulp | 1.57 ulp | |
| `scurve` | 2.14 ulp | 2.50 ulp | |
| `position_jerk` | 1.90 ulp | 4.56 ulp | |
| `brake` | 10.6 ulp | 3.1 ulp | Ruckig is closer on ordinary states; it returns a wrong stop on 35 near-rest states |
| `velocity_state` | 1.54 ulp | | Ruckig returns 0 on one case where about 10⁻¹⁶ s is needed |
| `position_state` | 1.56 ulp | 133 ulp | |
| `position_jerk_state` | 1.73 ulp | 50.7 ulp | Ruckig's figure leaves out four known differences |

## Speed

Solver only, without text input and output, on native x86-64 (AMD Ryzen 7 9850X3D):

| Binary | Binary, ns per call | Ruckig, ns per call |
|---|---:|---:|
| `velocity` | 4.4 | 31.7 |
| `position` | 8.5 | 55.7 |
| `scurve` | 13.5 | 58.3 |
| `position_jerk` | 31.0 | 142.6 |
| `brake` | 25.5 | 60.7 |

Read these with care:

- Each binary solves one fixed one-axis problem in closed form; Ruckig's `calculate` is a general solver. This compares
  speed per problem, not two general libraries.
- `scurve` and `position_jerk` have changed since they were timed.
- The three binaries from any or a moving state are not in this benchmark, and `position_jerk_state` takes about 10 ms
  per call ([analysis](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/moving-states-speed.md)).

Method and reproduction: [docs/benchmark.md](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/benchmark.md).

## Several axes and blends

No binary exists for these. The reference for synchronized axes agrees with Ruckig on 10,000 cases with 2 to 6 axes
(0 unexpected differences, 3 known). Ruckig's local build has no corner blends; the
[comparison](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/ruckig-comparison.md) sets the computed blend beside stopping at the corner.
