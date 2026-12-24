# 3. Method

Each problem passes through four steps
([roadmap](https://github.com/allwinlucious/verified-trajectories/blob/main/ROADMAP.md)): a specification, a Lean proof,
a Rattle program with its proof, and tests. A feature counts as done only when its guarantees are machine-checked.

## 3.1 Specification

A file in [`spec/`](https://github.com/allwinlucious/verified-trajectories/tree/main/spec) states what every correct
answer must satisfy: the motion model, the accepted inputs, the optimum, the error bounds and the text format of the test
program. The repository treats the [specification as the contract](https://github.com/allwinlucious/verified-trajectories/blob/main/CLAUDE.md):
a change in behavior starts as a change to the specification, with the reason written there.

## 3.2 Proof in Lean

The mathematics is proved in [Lean 4](https://lean-lang.org) with Mathlib [[10](References)], over Mathlib's real numbers
and integrals ([`lean/Trajectories/`](https://github.com/allwinlucious/verified-trajectories/tree/main/lean/Trajectories)).
The usual statement is `IsLeast S t`: the time `t` belongs to the set `S` of durations of admissible motions, and no
member of `S` is smaller. The first half is shown by constructing a motion, the second typically by bounding every
admissible motion pointwise by an envelope and integrating.

Continuous integration builds the proofs and
[rejects every axiom but `propext`, `Classical.choice` and `Quot.sound`](https://github.com/allwinlucious/verified-trajectories/blob/main/.github/workflows/lean.yml), and any public
theorem it does not check; `sorryAx`, the marker of an unfinished proof, is among the rejected. It covers all
470 public theorems of the library, and also checks its private declarations.

## 3.3 Restatement and proof in AnTT, code in Rattle

[Rattle](https://github.com/anthropics/rattle) is a Rust-like language whose functions carry `requires` and `ensures`
contracts, written in the proof language AnTT [[13](References), [14](References)]. A build succeeds only if the
contracts are proved. Each problem is one crate with `src/` (code and contracts), `specs/` (definitions used by
contracts), `proofs/` (AnTT) and `NOTES.md`
([layout](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/verified-code.md)).

Lean and AnTT are separate systems with separate real numbers, so the optimality theorem is **written again by hand** in
AnTT and proved again. The AnTT model replaces integrals by inequalities on every subinterval, for example

```math
a_{\min}\,(s - r) \;\le\; v(s) - v(r) \;\le\; a_{\max}\,(s - r), \qquad 0 \le r \le s \le T,
```

in place of a Lebesgue integral of a bounded control. No solver's proof uses a Lean proof: a binary's guarantee is AnTT's
theorem, and Lean is a second formalization of the same mathematics. That the two say the same is argued in prose. The [side-by-side guide](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-to-antt.md)
pairs the two statements for the nine one-axis crates; a
[test](https://github.com/allwinlucious/verified-trajectories/blob/main/tests/test_lean_antt_doc.py) in continuous
integration keeps its excerpts equal to the sources. It does not check that the two statements mean the same.

The two crates for several axes rest on the definitions and theorems of one-axis crates, and `fixed_duration` has no Lean
theorem for its answers.

The code is binary64. Its proof has to bound every rounding, underflow included. Two techniques appear in the crates:

- **Formulas with error analysis**, in the five crates from `velocity` to `brake`. They use exact arithmetic only where rounding
  cannot settle a yes-or-no question, such as whether a motion fits in $`7\cdot10^3`$ s.
- **A search over binary64 numbers** in which every comparison is decided exactly, in the other crates.

Speed comes from two additions that need little trust. A search starts at a **floating-point guess**, about which nothing is
assumed: a wrong one costs time, not accuracy. And `position_jerk_general` and the library's `sample` first compute with
**128-bit enclosures**, that is, numbers with a proved error bound; when these cannot decide a comparison, the exact numbers
do ([how](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/general-solver-speed.md#done-enclosures-first)). The stop works in a similar way: it rounds its phase times to
nearest and returns them only if a few tests prove the contract for them
([notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/brake/NOTES.md#times-rounded-to-nearest)).

### A trial: theorems translated from Lean

Rattle's own translator can turn a Lean theorem into AnTT. A [trial](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-translator.md) did so for two solvers,
as a cross-check on the restatement by hand. Both AnTT kernels accepted the translation, 41,200 declarations of Lean, Mathlib
and this repository. Copies of the two crates were then built on it, with the same specifications and code as the originals:

- `velocity`: the least-time theorem comes from Lean entirely, through a bridge of 59 lines.
- `position_jerk`: the lower bound (no motion is faster) comes from Lean. That the profile attains the time is still proved
  by hand.

The price is **two axioms**: excluded middle, and a choice function. The original crates use none, so they are unchanged and
do not depend on the trial, which continuous integration does not build. That the translated statement says what the Lean
statement says is still for a person to read ([statements](https://github.com/allwinlucious/verified-trajectories/tree/main/translated/statements)).

## 3.4 Verified binary and tests

Rattle's compiler lowers the program to an x86-64 Linux executable through a backend that carries its own proof of
semantic preservation; the translation from source to Rattle's intermediate representation is trusted
[[13](References)]. The text input and output in each crate's `src/main.rt` has no contract.

Tests then run each binary on generated cases and check every answer against the specification with exact or
high-precision arithmetic ([`tests/`](https://github.com/allwinlucious/verified-trajectories/tree/main/tests)). Ruckig
[[2](References)] is run through its public API, at a pinned commit
([harness](https://github.com/allwinlucious/verified-trajectories/tree/main/oracle/ruckig)), as an independent check
that the specification says the intended thing.

The library [`motion`](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/library.md) and the control loop
[`controller`](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/controller/NOTES.md) call the solver crates and have contracts of their own, and so do their C
functions. The step that joins the proved crates into one shared library compiles them again, and no theorem covers that machine
code. The C headers and the Python package are not proved either. Tests plan 1,182 motions and compare their durations with
Ruckig's, and run 196 control loops with a changed target and a stop in each.

## 3.5 How the agents did it

**Roles.** One agent writes a specification. For the code, a fresh agent without the project's history receives the
specification, the repository rules, Rattle's documentation and skills, a compiler and the case checker. It does not
receive the source of Ruckig or of any other trajectory library, nor the session that wrote the specification, which had
read Ruckig's velocity code. The [brief](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/clean-room.md)
also tells the agent to stop and report an ambiguous or unprovable clause rather than weaken a contract. The rule is an
instruction to the agent; [section 5.4](Limitations-and-Threats-to-Validity#54-threats-to-validity) discusses what it
does not ensure.

**Agents.** The [progress log](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/progress.md) names
Claude, Codex, Gemini, Cursor's GPT-6.3 Astra and Meta's Muse Wonder as authors or reviewers. It records, for example,
that the braking crate was written by three clean-room agents in turn as usage quotas ran out, that the `position` crate
with its safety proof was written in 20 minutes and `position_jerk` in 30, and that review by a second agent led to
`velocity_state` being made total with a tighter bound.

**Gate.** No agent decides whether something is proved. A build fails on an unproved obligation, and the continuous
integration of the crates also
[rejects unproved modules and declared axioms](https://github.com/allwinlucious/verified-trajectories/blob/main/.github/workflows/rattle.yml).
The promises themselves are recorded in [`statements/`](https://github.com/allwinlucious/verified-trajectories/tree/main/statements):
a contract that changes without its record, for example a weakened `ensures`, also fails the run. A change that rewrites the
record too passes, so reading that difference is a person's job. The Lean statements have no such record.

**Checking that bounds are not vacuous or loose.** For several crates the notes record that tightening a constant of the
error bound makes the build fail; for `velocity_state` and `position_jerk_state` they also give concrete inputs that exceed the
tighter bound
([example](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/position_jerk_state/NOTES.md#verification)).

## 3.6 Worked example: from theorem to code

This section follows one guarantee of the simplest solver, `velocity`: the axis goes from velocity $`v_0`$ to $`v_f`$ with
acceleration in $`[a_{\min}, a_{\max}]`$, and the claim is $`T^* = (v_f - v_0)/a^*`$, where $`a^*`$ is the limit in the
direction of travel.

### Step 1: the specification

[Guarantee 6](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/velocity-1dof.md#what-fastest-guarantees)
asks that every admissible control take at least $`T^*`$, and guarantee 7 that the returned binary64 time `p.t` satisfy
$`\lvert \texttt{p.t} - T^*\rvert \le 2^{-51}\,T^* + 2^{-1074}`$.

### Step 2: the Lean theorem

[`Velocity1D.lean`, lines 93–97](https://github.com/allwinlucious/verified-trajectories/blob/eafd7b1c12c8520826631db509d102818ca54edf/lean/Trajectories/Velocity1D.lean#L93-L97):

```lean
/-- **spec/velocity-1dof.md, `fastest`, item 6.** `tStar` is the least time in which an acceleration
within `[aMin, aMax]` takes the velocity from `v0` to `vf`. -/
theorem fastest_isLeast (hmin : aMin < 0) (hmax : 0 < aMax) :
    IsLeast {T | ∃ u, Reaches v0 vf aMax aMin T u} (tStar v0 vf aMax aMin) :=
  ⟨⟨_, reaches_aStar hmin hmax⟩, fun _ ⟨_, h⟩ => tStar_le hmin hmax h⟩
```

The witness is a constant acceleration (`reaches_aStar`); the lower bound integrates $`u \le a_{\max}`$ or
$`u \ge a_{\min}`$ (`tStar_le`).

### Step 3: the same claim in AnTT

[`specs/Motion.antt`, lines 6–15](https://github.com/allwinlucious/verified-trajectories/blob/eafd7b1c12c8520826631db509d102818ca54edf/rattle/velocity/specs/Motion.antt#L6-L15):

```agda
abbrev pub Reaches : ℝ → ℝ → ℝ → ℝ → ℝ → (ℝ → ℝ) → Type 1
Reaches v0 vf hi lo t v =
    (𝟘 ≤ t) × (v 𝟘 ≡ v0) × (v t ≡ vf)
    × ((s r : ℝ) → 𝟘 ≤ s → s ≤ r → r ≤ t →
        (lo * (r - s) ≤ v r - v s) × (v r - v s ≤ hi * (r - s)))

abbrev pub IsLeast : ℝ → ℝ → ℝ → ℝ → ℝ → Type 1
IsLeast v0 vf hi lo best =
    ((v : ℝ → ℝ) × Reaches v0 vf hi lo best v)
    × ((t : ℝ) (v : ℝ → ℝ) → Reaches v0 vf hi lo t v → best ≤ t)
```

It is proved in
[`proofs/Motion.antt`](https://github.com/allwinlucious/verified-trajectories/blob/eafd7b1c12c8520826631db509d102818ca54edf/rattle/velocity/proofs/Motion.antt#L22):
the lower bound applies the acceleration inequality to the whole interval $`[0, t]`$, and the witness is the affine path
$`v_0 + a^* t`$.

### Step 4: from the reals to binary64

[`specs/Lib.antt`](https://github.com/allwinlucious/verified-trajectories/blob/eafd7b1c12c8520826631db509d102818ca54edf/rattle/velocity/specs/Lib.antt#L106-L113)
joins the real optimum to the returned float:

```agda
abbrev pub Accurate : ℚ → Float → Type 0
Accurate best t = abs (val t - best) ≤ 1 // (2 ^ 51) * best + 1 // (2 ^ 1074)

abbrev pub Optimal : Float → Float → Float → Float → Float → Type 1
Optimal v0 vf hi lo t =
    let best = t_star v0 vf hi lo in
    (t ≡ fast_time v0 vf hi lo) × Accurate best t
    × Motion.IsLeast (real v0) (real vf) (real hi) (real lo) (rat best)
```

`best` is an exact rational, because the inputs are binary64 numbers. The lemma
[`accurate`](https://github.com/allwinlucious/verified-trajectories/blob/eafd7b1c12c8520826631db509d102818ca54edf/rattle/velocity/proofs/Kinematics.antt#L870)
bounds the two roundings, one subtraction and one division. The difference of two binary64 numbers is a whole number of
smallest steps, so the subtraction has a relative error only; the division can underflow, which is the reason for the
absolute term $`2^{-1074}`$. That term was
[added to the specification](https://github.com/allwinlucious/verified-trajectories/blob/main/spec/velocity-1dof.md#what-fastest-guarantees)
after the first verified build failed six test cases whose $`T^*`$ is below the smallest binary64 number
([notes](https://github.com/allwinlucious/verified-trajectories/blob/main/rattle/velocity/NOTES.md)).
[`fast-optimal`](https://github.com/allwinlucious/verified-trajectories/blob/eafd7b1c12c8520826631db509d102818ca54edf/rattle/velocity/proofs/Kinematics.antt#L911)
combines this with `IsLeast`.

### Step 5: the code and its contract

[`src/motion.rt`](https://github.com/allwinlucious/verified-trajectories/blob/eafd7b1c12c8520826631db509d102818ca54edf/rattle/velocity/src/motion.rt#L54-L91),
shortened here to the lines that compute the answer:

```rust
pub fn plan(v0: f64, vf: f64, a_max: f64, a_min: f64) -> Result<Profile, Error>
    requires { specs.Inputs v0 vf a_max a_min }
    ensures planned { specs.Planned v0 vf a_max a_min result }
{
    let a = if vf < v0 { a_min } else { a_max };
    // ... settle velocities beyond 1e30
    let delta = vf - v0;
    let quotient = delta / a;
    // ... return a quotient up to 6999 at once; refuse a move longer than 7000 s, decided over the reals
    // Rounding can carry a quotient that is at most 7000 over the reals one step above it.
    let t = if 7000.0 < quotient { 7000.0 } else { quotient };
    Ok(Profile { a, t })
}

pub fn fastest<level l>(v0: f64, vf: f64, a_max: f64, a_min: f64) -> Result<Profile, Error>
    where l >= 1, logic l
    requires { specs.Inputs v0 vf a_max a_min }
    ensures outcome { specs.Fastest v0 vf a_max a_min result }
    ensures optimal { specs.OptimalResult v0 vf a_max a_min result }
{
    plan(v0, vf, a_max, a_min)
}
```

The arithmetic is a few lines; the contract is the specification. `specs.Fastest` states all the guarantees of a returned
profile, and that an error is returned only for a move longer than $`7000`$ s. Its `Reaches` is a binary64 condition
(the residual computed in floating point), distinct from the real-valued `Motion.Reaches` of step 3. The marks
`<level l>` and `logic l` are bookkeeping for the proof checker, needed because the contract speaks about all motions over the
real numbers. They do not affect what the program computes.

### Step 6: binary and test

The build proves the obligations and emits the executable, which then has to pass the strict checker on generated cases
([section 4](Evaluation)).

---
Previous: [2. Problem definition](Problem-Definition) · Next: [4. Evaluation](Evaluation)
