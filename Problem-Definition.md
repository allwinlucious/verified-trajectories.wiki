# 2. Problem definition and guarantees

## 2.1 Notation

| Symbol | Meaning |
|---|---|
| $`p, v, a`$ | position, velocity, acceleration of the axis |
| $`V, A, J`$ | positive limits on speed, acceleration and jerk |
| $`(p_0, v_0, a_0),\ (p_f, v_f, a_f)`$ | start and target states |
| $`D = p_f - p_0`$, $`\Delta v = v_f - v_0`$ | displacement and velocity change |
| $`T`$ | duration of a motion |
| $`T^*`$ | least duration of any admissible motion |
| $`\hat T`$ | duration of the profile that a binary returns: the exact real sum of its returned binary64 durations |
| $`u = 2^{-53}`$, $`\eta = 2^{-1074}`$ | unit roundoff of binary64 and its smallest positive number |

## 2.2 Admissible motions

A motion of duration $`T \ge 0`$ is a function of time on $`[0, T]`$ that takes the start state to the target state and
respects the limits at every instant. The jerk limit is stated without derivatives, as a Lipschitz condition on the
acceleration. For the jerk-limited problems:

```math
\begin{aligned}
& a(0) = a_0,\quad a(T) = a_f,\quad \lvert a(t)\rvert \le A,\quad \lvert a(t) - a(s)\rvert \le J\,\lvert t - s\rvert, \\
& v(t) = v_0 + \int_0^t a,\quad v(T) = v_f,\quad \lvert v(t)\rvert \le V, \\
& p(t) = p_0 + \int_0^t v,\quad p(T) = p_f .
\end{aligned}
```

The problems without a jerk limit impose the Lipschitz condition on $`v`$ (or bound a control $`u = \dot v`$) instead.
Let $`\mathcal M_T`$ be the set of admissible motions of duration $`T`$ for the given inputs. The planner is asked for

```math
T^* = \min \{\, T \ge 0 : \mathcal M_T \neq \varnothing \,\}
```

and a motion that attains it.

## 2.3 The problems with verified solvers

Write $`r(w)`$ for the least time to change velocity by $`w \ge 0`$ from and to zero acceleration under $`A`$ and $`J`$:

```math
r(w) = \begin{cases} 2\sqrt{w/J}, & w \le A^2/J, \\ w/A + A/J, & \text{otherwise.} \end{cases}
```

| Solver | Fixed at the ends | Limits | The optimum $`T^*`$ | Specification |
|---|---|---|---|---|
| `velocity` | $`v_0 \to v_f`$ | $`a \in [a_{\min}, a_{\max}]`$ | $`\Delta v / a_{\max}`$ if $`\Delta v \ge 0`$, else $`\Delta v / a_{\min}`$ | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/velocity-1dof.md) |
| `position` | rest to rest, $`D \ge 0`$ | $`V, A`$ | $`2\sqrt{D/A}`$ if $`D \le V^2/A`$, else $`D/V + V/A`$ | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/position-1dof.md) |
| `scurve` | $`v_0 \to v_f`$, zero end accelerations | $`A, J`$ | $`r(\lvert \Delta v\rvert)`$ | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/jerk-velocity-1dof.md) |
| `position_jerk` | rest to rest, $`D \ge 0`$ | $`V, A, J`$ | $`r(V) + D/V`$ if $`V r(V) \le D`$, else $`2\,r(w)`$ with $`w\,r(w) = D`$ | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/position-jerk-1dof.md) |
| `brake` | $`(v_0, a_0) \to (0, 0)`$ | $`V, A, J`$ | envelope condition (2.4) | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/brake-1dof.md) |
| `velocity_state` | $`(v_0, a_0) \to (v_f, a_f)`$ | $`A, J`$ | closed form (2.5) | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/velocity-state-1dof.md) |
| `position_state` | $`(p_0, v_0) \to (p_f, v_f)`$ | $`V, A`$ | closed form (2.6) | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/position-state-1dof.md) |
| `position_jerk_state` | $`(p_0, v_0, 0) \to (p_f, v_f, 0)`$ | $`V, A, J`$ | envelope root (2.7) | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/position-jerk-state-1dof.md) |
| `position_jerk_general` | $`(p_0, v_0, a_0) \to (p_f, v_f, a_f)`$ | $`V, A, J`$ | least of finitely many candidates (2.7) | [spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/position-jerk-general-1dof.md) |

Three more solvers build on these:

- **`multi_axis`** takes any number of axes from rest to rest, each with its own $`D_i, V_i, A_i, J_i`$
  ([spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/multi-axis-rest.md)). In its mode `together` the optimum is over all motions of the axes, and is the
  largest of their own $`T^*`$. In its mode `straight` the axes stay on the straight line in joint space, and the optimum is
  over the motions on that line, which can take longer.
- **`fixed_duration`** takes one axis from $`(p_0, v_0, 0)`$ to $`(p_f, v_f, 0)`$ in **exactly** the duration it is given, or
  answers that this is impossible ([spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/fixed-duration.md)). It claims no fastest motion.
- **`moving_axes`** takes any number of axes between such states in one common duration (same spec). The optimum
  $`T_{\text{sync}}`$ is the least duration that every axis can meet. It can be longer than every axis's own $`T^*`$, because
  an axis that is already moving cannot always wait: it may have a gap in its possible durations.

## 2.4 Braking

The solver accepts states with $`\lvert v_0\rvert \le V`$, $`\lvert a_0\rvert \le A`$ and
$`a_0^2 \le 2J\,(V - \lvert v_0\rvert)`$: room to bring the acceleration to zero before the speed passes $`V`$. When $`a_0`$
slows the axis down this asks more than is needed, so some states that could stop are refused.

Every stop of duration $`T`$ has its acceleration between two envelopes,

```math
H_T(s) = \max(-A,\ a_0 - Js,\ -J(T-s)) \;\le\; a(s) \;\le\; G_T(s) = \min(A,\ a_0 + Js,\ J(T-s)),
```

and $`T^*`$ is the least $`T \ge \lvert a_0\rvert / J`$ with $`\int_0^T H_T \le -v_0 \le \int_0^T G_T`$. From these states a stop also always
exists within $`T_{\text{stop}} = V/A + 2A/J`$
([`Brake.lean`](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/Brake.lean)).

## 2.5 Velocity between arbitrary states

Let $`\Delta v_d = (a_0 + a_f)\,\lvert a_f - a_0\rvert / (2J)`$, the velocity change of the direct ramp between the two
accelerations. If $`\Delta v = \Delta v_d`$, then $`T^* = \lvert a_f - a_0\rvert / J`$. If $`\Delta v > \Delta v_d`$, put
$`q = J\,\Delta v + (a_0^2 + a_f^2)/2`$; then

```math
T^* = \begin{cases} (2\sqrt q - a_0 - a_f)/J, & q \le A^2, \\ \Delta v / A + \big((A - a_0)^2 + (A - a_f)^2\big)/(2JA), & q > A^2. \end{cases}
```

The case $`\Delta v < \Delta v_d`$ is the mirror image under $`(\Delta v, a_0, a_f) \mapsto (-\Delta v, -a_0, -a_f)`$. $`T^*`$ can
jump as $`\Delta v`$ crosses $`\Delta v_d`$.

## 2.6 Position between arbitrary states without a jerk limit

Let $`D_r = (v_0 + v_f)\,\lvert v_f - v_0\rvert / (2A)`$ and $`D_s = (2V^2 - v_0^2 - v_f^2)/(2A)`$. Then

```math
T^* = \begin{cases}
\lvert v_f - v_0\rvert / A, & D = D_r, \\
\big(2\sqrt{AD + (v_0^2 + v_f^2)/2} - v_0 - v_f\big)/A, & D_r < D \le D_s, \\
D/V + \big((V - v_0)^2 + (V - v_f)^2\big)/(2AV), & D > \max(D_r, D_s),
\end{cases}
```

and $`D < D_r`$ follows by negating $`(D, v_0, v_f)`$. The feasible durations need not be an interval: when $`v_0`$ and $`v_f`$
have the same sign and the displacement is short, there is one open blocked interval of impossible durations above
$`T^*`$.

## 2.7 Position between moving states with a jerk limit

For a peak velocity $`m`$ let $`R(m) = r(m - v_0) + r(m - v_f)`$ and
$`B(m) = \big((m + v_0)\,r(m - v_0) + (m + v_f)\,r(m - v_f)\big)/2`$, and let $`T_0 = r(\lvert \Delta v\rvert)`$,
$`D_0 = (v_0 + v_f)\,T_0/2`$. If $`D = D_0`$, then $`T^* = T_0`$. If $`D < D_0`$, negate $`(D, v_0, v_f)`$. If $`D > D_0`$ and
$`D \ge B(V)`$, then $`T^* = R(V) + (D - B(V))/V`$. Otherwise $`T^* = R(m)`$ at the first root of $`B(m) = D`$ on
$`(\max(v_0, v_f), V)`$. These moves may first travel away from the target or overshoot it.

With arbitrary end accelerations $`a_0, a_f`$, Lean proves that $`T^*`$ exists and is the least of finitely many explicit
candidates, under conditions that the end accelerations can be removed within the speed limit
([`PositionJerkGeneral1D.lean`](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/PositionJerkGeneral1D.lean)). The binary
`position_jerk_general` does not evaluate those candidates: AnTT proves the least time by another route, from the furthest
profile of each duration ([notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_jerk_general/NOTES.md)).

## 2.8 Problems with mathematics but no program

These results are Lean theorems over the real numbers. No program is joined to them
([what is proved and what is open](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/progress.md#joints-in-motion-the-specs-against-the-lean-proofs)).

- **Several axes between arbitrary states**, nonzero end accelerations included, under the conditions of section 2.7 on every
  axis. A least common duration exists
  ([`sync_exists_isLeast`](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/ManyAxes.lean)). Whether one axis has a motion of a given duration is decided by
  explicit comparisons, and that motion is written down with at most 12 switch times
  ([`FixedDuration.lean`](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/FixedDuration.lean)). The least common duration is the least of finitely many
  candidates that passes this test ([`SyncSearch.lean`](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/SyncSearch.lean)). There is no closed form.
- **Gaps in the possible durations.** With jerk limit 1 and zero end accelerations, the durations without a motion are two
  intervals at most, among those with room for the speed change
  ([`Blocked.lean`](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/Blocked.lean)).
- **Limits that differ by direction, and states outside the limits.** The least duration is attained, a stop exists within a
  stated time, and there is a formula for the least time to get back inside the limits when the velocity range is wide enough
  ([`Directional.lean`](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/Directional.lean),
  [`RecoveryCases.lean`](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/RecoveryCases.lean)).
- **Blends through a corner** in the plane
  ([spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/blend.md), [status by case](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/math.md#blends-through-a-corner)).

## 2.9 What is proved about a solver

All twelve solvers accept the same range of input. Every positive limit, and the magnitude of a negative one, lies in
$`[10^{-6}, 10^9)`$; the longest duration is $`T_{\max} = 7\cdot10^3`$ s; states and displacements are finite binary64
numbers that satisfy the problem's own conditions, with no other cap. Every other input is refused with
`ErrorInvalidInput`, and a valid input whose fastest motion takes longer than $`T_{\max}`$ with `ErrorTrajectoryDuration`.
`fixed_duration` is given its duration, so there a longer one is an invalid input. The contracts say:

- **It returns.** The solver ends on every input that its contract admits, without a panic. How long that takes is not proved.
- **The limits hold**, up to the rounding allowance in the table. The contracts of `position_jerk_general`, `multi_axis`,
  `fixed_duration` and `moving_axes` state this at every instant. The others bound the peaks or the phase ends of a profile
  of fixed shape; that this bounds the whole motion is not part of their contract.
- **The motion ends on the target**, up to the tolerance in the table.
- **No motion is faster** (the nine one-axis solvers of section 2.3). There is a real $`T^*`$, attained by an admissible motion
  and not beaten by any, with

```math
\lvert \hat T - T^* \rvert \;\le\; c \cdot 2^{-52}\, T^* + d \cdot \eta .
```

- **For several axes the duration is bounded on one side only.** For `multi_axis`, every axis finishes within
  $`(1 + 20u)\,T' + 2^{-1070}`$, where $`T'`$ is the duration of any motion of all the axes (`together`) or of any motion on the
  line (`straight`). For `moving_axes`, the common duration is at most one binary64 number later than
  $`T_{\text{sync}}`$. It can be earlier, with no bound on how much, because each axis only has to end within its tolerance.
- **A given duration.** `fixed_duration` takes exactly the duration asked for. `velocity`, `position` and `scurve` also have a
  function `with_duration`; near the boundary of feasibility its contract states a margin.
- **Refusals are truthful.** `ErrorTrajectoryDuration` is returned only when $`T^* > T_{\max}`$, with two exceptions for a
  $`T^*`$ just below $`T_{\max}`$: `multi_axis` in its mode `straight` may refuse within a relative $`2u`$, and
  `position_jerk_state` within about $`1.6\cdot10^{-12}`$ s. `fixed_duration` answers `ErrorImpossible` only when no motion of
  that duration ends within $`2^{-47}V(T + 2^{-1022})`$ of the target.

In the table, $`u = 2^{-53}`$, $`\eta = 2^{-1074}`$ and $`T`$ is the returned duration. Each
limit or target condition is stated over the exact values of the returned binary64 numbers, except where noted.

| Solver | $`c`$ | $`d`$ | Limit allowance | Target tolerance | Contract and proof notes |
|---|---:|---:|---|---|---|
| `velocity` | 2 | 1 | none for `fastest`; relative $`2^{-50}`$ for `with_duration` | velocity error below $`\max(10^{-8},\ 8u\max(\lvert v_0\rvert, \lvert v_f\rvert))`$, computed in binary64 | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/velocity/NOTES.md) |
| `position` | 8 | 1 | peak velocity $`(1 + 10u)V`$ | distance error below $`\max(2^{-64},\ 12uD)`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position/NOTES.md) |
| `scurve` | 8 | 1 | peak acceleration $`(1 + 2^{-50})A`$ | velocity error below $`2^{-49}\lvert\Delta v\rvert + 2^{-900}`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/scurve/NOTES.md) |
| `position_jerk` | 8 | 1 | peaks $`(1 + 5u)`$ times $`A`$, $`V`$ | distance error below $`\max(10^{-8},\ 8uD)`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_jerk/NOTES.md) |
| `brake` | 8 | 4 | none | $`\lvert v(T)\rvert \le 75uV + 4\eta\max(1,V)`$, $`\lvert a(T)\rvert \le 22uA + 4\eta\max(1,A)`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/brake/NOTES.md) |
| `velocity_state` | 1 | 3 | $`(1 + 4u)A`$ | acceleration error $`4uA`$; velocity error $`8uAT + 8\eta\max(1,A)`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/velocity_state/NOTES.md) |
| `position_state` | 1 | 3 | $`(1 + 4u)V`$ | velocity error $`4uV`$; position error $`8uVT + 8\eta\max(1,V)`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_state/NOTES.md) |
| `position_jerk_state` | 1 | 4 | $`(1 + 4u)`$ times $`A`$, $`V`$ | velocity error $`16uV + 10^7\eta\max(1,V)`$; position error $`16uVT + 8\eta\max(1,V)`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_jerk_state/NOTES.md) |
| `position_jerk_general` | 1 | $`1/J`$ | $`(1 + 2^{-43})V`$; none on $`A`$ | acceleration exact; velocity error $`2^{-43}V`$; position error $`2^{-43}V(T + 2^{-1022}/J)`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_jerk_general/NOTES.md) |
| `multi_axis` | see above | | $`(1 + 5u)`$ times $`A_i`$, $`V_i`$ | never past the target; short of it by at most $`1.1\cdot10^{-8} + 2^{-48}\max_i \lvert D_i\rvert`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/multi_axis/NOTES.md) |
| `fixed_duration`, `moving_axes` | see above | | none | acceleration exact; velocity error $`2^{-47}V`$; position error $`2^{-46}V(T + 2^{-1022})`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/fixed_duration/NOTES.md), [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/moving_axes/NOTES.md) |

In the mode `together`, the durations of the axes agree within a factor $`1 + 2u`$ (plus $`2^{-1070}`$ s), except for axes with
so little to move that they may stay still. No theorem about the program says that they are exactly equal.

**Read the target tolerances with care.** They are relative to the values, because no fixed decimal holds across this range in
binary64. For the four solvers of moving states, `fixed_duration` and `moving_axes`, the tolerance scales with the limit and
the duration, not with the size of the move. At $`V = 10^9`$ and $`T = 7\cdot10^3`$ s it reaches $`0.0125`$ units of length for
`position_jerk_state`, $`0.1`$ for `fixed_duration` and $`0.8`$ for `position_jerk_general`. For a small move it can exceed the move
itself, and then the contract permits an answer that gets no closer to the target. The same holds for `velocity` with a change
below $`10^{-8}`$, `position_jerk` with $`D`$ below $`10^{-8}`$, `position` with $`D`$ below $`2^{-64}`$, and a `multi_axis` axis
within its allowance ([details](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/verified-code.md#how-close-to-the-target)).

## 2.10 What is proved about the library and the control loop

The library has contracts of its own ([in words](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/library.md#what-is-proved),
[in full](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/library-and-online-loop.md)).

- **`plan`, one joint.** The answer is that of the solver that fits the input, under that solver's contract. (A start slightly
  past a limit is a [special case](Limitations-and-Threats-to-Validity#51-where-the-programs-fall-short).) At every rational
  time, for the exact motion and for its samples, the acceleration keeps its limit to within a relative $`2\cdot10^{-12}`$. In
  position control the speed does too, until the motion ends. Velocity control has no speed limit. The jerk limit is stated
  for the exact motion before its end, not for differences of rounded samples.
- **`plan_axes`, several joints from rest to rest** (up to 32 from C and Python). The same for every joint, with a relative room
  of $`5u`$ on speed and acceleration, and the end within $`1.2\cdot10^{-8} + 2^{-47}D`$ of the target for the longest distance
  $`D`$. The least time is proved for the distances rounded to binary64.
- **`sample`** returns the exact state of the planned phases, each value rounded toward zero.
- **The control loop, one joint.** `update` is called once per cycle. It plans when the input changes and otherwise follows the
  motion it holds, so calls without a new input give the samples of one motion at exactly one, two, three
  and more cycle times. For a
  controller that only these calls have changed, every commanded state keeps the bounds of `plan`. An error leaves the
  controller as it was.
- **The protective stop.** `stop` brakes from the last commanded state, whatever the input says, until it is released. From a
  state that `brake` accepts, the stop keeps the speed and acceleration limits exactly and is the shortest, up to the rounding
  in the table above. Otherwise it is the fastest change to rest under velocity control, which does not bound the speed.
  A `stop` that is refused, for example for a limit out of range or an acceleration well past its limit, does not stop.

**Nothing is proved across a change of the input:** the commanded position may jump if the caller passes in another state.
The control loop is software, not a certified safety function, and it does not check that a drive follows it.

---
Previous: [1. Introduction](Introduction) · Next: [3. Method](Method)
