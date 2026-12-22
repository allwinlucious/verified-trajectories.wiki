# Reading a proof: from Lean to AnTT to Rattle

One guarantee followed down the chain, for the simplest binary, `velocity`.

## In Lean: the math

The least time in which any acceleration `u` within the limits takes the velocity from `v0` to `vf` is `tStar`.

[lean/Trajectories/Velocity1D.lean:64-65](https://github.com/allwinlucious/verified-trajectories/blob/main/lean/Trajectories/Velocity1D.lean#L64-L65)

```lean
theorem fastest_isLeast (hmin : aMin < 0) (hmax : 0 < aMax) :
    IsLeast {T | ∃ u, Reaches v0 vf aMax aMin T u} (tStar v0 vf aMax aMin) :=
```

## In AnTT: the same claim in Rattle's logic

Some motion takes the time `best`, and every motion takes at least that.

[rattle/velocity/specs/Motion.antt:12-15](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/velocity/specs/Motion.antt#L12-L15)

```antt
abbrev pub IsLeast : ℝ → ℝ → ℝ → ℝ → ℝ → Type 1
IsLeast v0 vf hi lo best =
    ((v : ℝ → ℝ) × Reaches v0 vf hi lo best v)
    × ((t : ℝ) (v : ℝ → ℝ) → Reaches v0 vf hi lo t v → best ≤ t)
```

## In Rattle: the code

The last `ensures` ties the returned duration to that least time. If any of these clauses could fail for any allowed
input, the proof would not go through.

[rattle/velocity/src/motion.rt:20-39](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/velocity/src/motion.rt#L20-L39)

```rt
#[total]
pub fn fastest<level l>(v0: f64, vf: f64, a_max: f64, a_min: f64) -> Profile
    where l >= 1, logic l
    requires { specs.Inputs v0 vf a_max a_min }
    ensures finite { IsFinite result.0 × IsFinite result.1 }
    ensures limits { T (le a_min result.0) × T (le result.0 a_max) }
    ensures duration { T (le specs.zero result.1) × T (le result.1 specs.t_hi) }
    ensures reaches { specs.Reaches v0 vf result.0 result.1 }
    ensures direction {
        (T (lt v0 vf) → T (lt specs.zero result.0))
        × (T (lt vf v0) → T (lt result.0 specs.zero))
        × (T (eq v0 vf) → T (eq result.1 specs.zero))
    }
    ensures optimal { specs.Optimal v0 vf a_max a_min result.1 }
{
    let a = if vf < v0 { a_min } else { a_max };
    let delta = vf - v0;
    let t = delta / a;
    Profile { a, t }
}
```

## All eight crates

The last column bounds the error of the returned duration against the optimum `T*`. The guide, linked from each crate
name, shows every pair of statements side by side.

| Crate | Lean theorem | Proved error bound |
|---|---|---|
| [velocity](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-to-antt.md#velocity) | `Velocity1D.fastest_isLeast` | `2⁻⁵¹·T* + 2⁻¹⁰⁷⁴` |
| [position](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-to-antt.md#position) | `Position1D.fastest_isLeast`, `Position1D.exists_moves_iff` | `8·2⁻⁵²·T* + 2⁻¹⁰⁷⁴` |
| [scurve](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-to-antt.md#scurve) | `Jerk1D.fastest_isLeast`, `Jerk1D.exists_changes_iff` | `8·2⁻⁵²·T* + 2⁻¹⁰⁷⁴` |
| [position_jerk](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-to-antt.md#position_jerk) | `PositionJerk1D.fastest_isLeast` | `8·2⁻⁵²·T* + 2⁻¹⁰⁷⁴` |
| [brake](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-to-antt.md#brake) | `Brake.optimal_stop`, `Brake.exists_stop` | `8·2⁻⁵²·T* + 4·2⁻¹⁰⁷⁴` |
| [velocity_state](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-to-antt.md#velocity_state) | `VelocityState1D.fastest_isLeast` | `2⁻⁵²·T* + 3·2⁻¹⁰⁷⁴` |
| [position_state](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-to-antt.md#position_state) | `PositionState1D.fastest_isLeast` | `2⁻⁵²·T* + 3·2⁻¹⁰⁷⁴` |
| [position_jerk_state](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-to-antt.md#position_jerk_state) | `PositionJerkState1D.fastest_isLeast` | `2⁻⁵²·T* + 4·2⁻¹⁰⁷⁴` |

## What the machine does not check

The AnTT statement was written by hand from the Lean one. Lean integrates a bounded acceleration with Mathlib's reals;
AnTT bounds the change of a velocity path with its own reals. Checking that the two agree takes a human reader
([[Guarantees and Trust]]).

More: [the verified code](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/verified-code.md) · [the math, problem by problem](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/math.md)
