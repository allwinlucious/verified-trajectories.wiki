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

## 2.3 The problems with verified binaries

Write $`r(w)`$ for the least time to change velocity by $`w \ge 0`$ from and to zero acceleration under $`A`$ and $`J`$:

```math
r(w) = \begin{cases} 2\sqrt{w/J}, & w \le A^2/J, \\ w/A + A/J, & \text{otherwise.} \end{cases}
```

| Binary | Fixed at the ends | Limits | The optimum $`T^*`$ | Specification |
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

A tenth binary, `multi_axis`, takes any number of axes from rest to rest, each with its own $`D_i, V_i, A_i, J_i`$
([spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/multi-axis-rest.md)). In its mode `together` the axes finish together and the optimum is over all motions
of the axes: the largest of their own $`T^*`$. In its mode `straight` they stay on the straight line in joint space, and the
optimum is over the motions on that line, which can take longer.

## 2.4 Braking

The state must be stoppable within the limits: $`\lvert v_0\rvert \le V`$, $`\lvert a_0\rvert \le A`$ and
$`a_0^2 \le 2J\,(V - \lvert v_0\rvert)`$. Every stop of duration $`T`$ has its acceleration between two envelopes,

```math
H_T(s) = \max(-A,\ a_0 - Js,\ -J(T-s)) \;\le\; a(s) \;\le\; G_T(s) = \min(A,\ a_0 + Js,\ J(T-s)),
```

and $`T^*`$ is the least $`T \ge \lvert a_0\rvert / J`$ with $`\int_0^T H_T \le -v_0 \le \int_0^T G_T`$. A stop also always exists
within $`T_{\text{stop}} = V/A + 2A/J`$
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

## 2.8 Problems with mathematics but no binary

- **Synchronized axes that start or end in motion.** With $`\mathcal T_i`$ the feasible durations of axis $`i`$, the common time is
  $`T_{\text{sync}} = \min \bigcap_i \mathcal T_i`$. It exists and is attained when the intersection is non-empty
  ([spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/sync-ndof.md),
  [`SyncGeneral.lean`](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/SyncGeneral.lean)).
- **Blends through a corner** in the plane
  ([spec](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/blend.md),
  [status by case](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/math.md)).

## 2.9 What is proved about a binary

All ten solver crates accept the same kind of input. Every positive limit, and the magnitude of a negative one, lies in
$`[10^{-6}, 10^9)`$; a motion lasts at most $`T_{\max} = 7\cdot10^3`$ s; states and displacements are finite binary64
numbers that satisfy the problem's own conditions, with no other cap. A solver answers every other input with
`ErrorInvalidInput`, and a valid input whose motion would be longer than $`T_{\max}`$ with `ErrorTrajectoryDuration`.
Let $`\mathcal I`$ be the inputs for which a solver returns a profile. For every input in $`\mathcal I`$:

- **Totality.** The solver terminates without panicking and returns finite numbers.
- **Safety.** The returned motion, replayed in exact real arithmetic, keeps the limits up to a stated rounding
  allowance and reaches the target up to a stated tolerance.
- **Optimality.** There is a real $`T^*`$, attained by an admissible motion and not beaten by any, with

```math
\lvert \hat T - T^* \rvert \;\le\; c \cdot 2^{-52}\, T^* + d \cdot \eta .
```

  For `multi_axis` the bound has another form: every axis finishes within $`(1 + 20u)\,T' + 2^{-1070}`$, where $`T'`$ is the
  duration of any motion of all the axes (`together`) or of any motion on the line (`straight`).
- **Prescribed duration** (`velocity`, `position`, `scurve` only). `with_duration` returns a profile of exactly the
  requested duration when one exists; near the boundary of feasibility the contract states a margin.
- **Refusals.** `ErrorTrajectoryDuration` is returned only when $`T^* > T_{\max}`$, decided exactly. There are two exceptions. `multi_axis` in
  its mode `straight` may refuse when $`T^*`$ is within a relative $`2u`$ below $`T_{\max}`$. And
  `position_jerk_state` may refuse a move whose $`T^*`$ is within its duration error bound below $`T_{\max}`$,
  because its rounded phases would add up to more.

The constants and allowances are as follows. $`u = 2^{-53}`$, $`\eta = 2^{-1074}`$, $`T`$ is the returned duration, and each
limit or target condition is stated over the exact values of the returned binary64 numbers, except where noted.

| Binary | $`c`$ | $`d`$ | Limit allowance | Target tolerance | Contract and proof notes |
|---|---:|---:|---|---|---|
| `velocity` | 2 | 1 | none for `fastest`; relative $`2^{-50}`$ for `with_duration` | velocity error below $`\max(10^{-8},\ 8u\max(\lvert v_0\rvert, \lvert v_f\rvert))`$, computed in binary64 | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/velocity/NOTES.md) |
| `position` | 8 | 1 | peak velocity $`(1 + 10u)V`$ | distance error below $`\max(10^{-8},\ 12uD)`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position/NOTES.md) |
| `scurve` | 8 | 1 | peak acceleration $`(1 + 2^{-50})A`$ | velocity error below $`2^{-49}\lvert\Delta v\rvert + 2^{-900}`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/scurve/NOTES.md) |
| `position_jerk` | 8 | 1 | peaks $`(1 + 5u)`$ times $`A`$, $`V`$ | distance error below $`\max(10^{-8},\ 8uD)`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_jerk/NOTES.md) |
| `brake` | 8 | 4 | none | $`\lvert v(T)\rvert \le 75uV + 4\eta\max(1,V)`$, $`\lvert a(T)\rvert \le 22uA + 4\eta\max(1,A)`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/brake/NOTES.md) |
| `velocity_state` | 1 | 3 | $`(1 + 4u)A`$ | acceleration error $`4uA`$; velocity error $`8uAT + 8\eta\max(1,A)`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/velocity_state/NOTES.md) |
| `position_state` | 1 | 3 | $`(1 + 4u)V`$ | velocity error $`4uV`$; position error $`8uVT + 8\eta\max(1,V)`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_state/NOTES.md) |
| `position_jerk_state` | 1 | 4 | $`(1 + 4u)`$ times $`A`$, $`V`$ | velocity error $`16uV + 10^7\eta\max(1,V)`$; position error $`16uVT + 8\eta\max(1,V)`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_jerk_state/NOTES.md) |
| `position_jerk_general` | 1 | $`1/J`$ | $`(1 + 2^{-43})V`$; none on $`A`$ | acceleration exact; velocity error $`2^{-43}V`$; position error $`2^{-43}V(T + 2^{-1022}/J)`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_jerk_general/NOTES.md) |
| `multi_axis` | see above | | $`(1 + 5u)`$ times $`A_i`$, $`V_i`$ | never past the target; short of it by at most $`1.1\cdot10^{-8} + 2^{-48}\max_i \lvert D_i\rvert`$ | [notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/multi_axis/NOTES.md) |

In the mode `together`, the durations of the axes that move agree within a factor $`1 + 2u`$ (plus $`2^{-1070}`$ s); no theorem
says that they are exactly equal.

The tolerances are relative to the values, because no fixed decimal holds across this range in binary64. For the same
reason an allowance proportional to $`VT`$ can exceed a small displacement: at $`V = 10^9`$ and $`T = 7\cdot10^3`$ s it is
about $`0.0125`$ units of length for the `_state` crates and about $`0.8`$ for `position_jerk_general`
([section 5.1](Limitations-and-Threats-to-Validity#51-where-the-binaries-fall-short)).

The library `motion` adds a contract of its own about the planned motion and its samples
([what is proved](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/library.md#what-is-proved)).

---
Previous: [1. Introduction](Introduction) · Next: [3. Method](Method)
