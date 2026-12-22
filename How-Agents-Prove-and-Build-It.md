# How agents prove and build it

A motion planner is small, safety-relevant and mathematical: a good place to ask whether agents can deliver code
together with its proof. The goal is to demonstrate that from a good spec, AI agents can prove the math, translate it
into Rattle, and build a binary that is proved to meet the spec.

## Four steps per problem

1. **Spec.** What every correct answer must satisfy, in physics terms ([spec/](https://github.com/allwinlucious/verified-trajectories/blob/main/spec)).
2. **Lean.** The math, proved: the answer is time-optimal, and the feasible durations are what the spec says.
3. **Rattle.** The code, written from the spec alone, proved to meet it down to floating point, and built to a
   verified x86-64 binary. The Lean optimality theorem is restated in AnTT and proved again ([[Reading a Proof]]).
4. **Tests.** Every guarantee checked on tens of thousands of cases, with
   [Ruckig](https://github.com/pantor/ruckig), an established open-source trajectory generator, run as an independent
   check that the spec says the right thing ([[Measured Results]]).

## The clean room

One agent writes the spec. A fresh one, without this project's history, writes the code. It gets the spec, the
repository rules, Rattle's documentation and skills, a compiler and the case checker. It does not get the source of
Ruckig or any other trajectory library, nor the session that wrote the spec. The full brief is in
[docs/clean-room.md](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/clean-room.md).

## Who did what

Claude, Codex, Gemini, Cursor's GPT-6.3 Astra and Meta's Muse Wonder have all taken part. Later crates were also
reviewed by another agent. None of them decides what counts as proved: Lean and Rattle do. The
[progress log](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/progress.md) says who did what.

The log runs from 20 to 22 December 2026. Along the way:

- The first verified binary (velocity control), then the first binary that also proves it is time-optimal.
- The stop was built by three clean-room agents in turn, as quotas ran out.
- All eight binaries now carry their optimality theorem.
- A trial of Rattle's automatic Lean-to-AnTT translator passed on one theorem
  ([docs/lean-translator.md](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/lean-translator.md)).

## The mistakes it caught in the specs

A proof can't tell you that the spec is wrong. Writing the specs, tests and code this way caught real mistakes:

| Mistake in the spec | Caught by |
|---|---|
| It promised durations below 10¹² s, but its own inputs allow 2·10¹² s | writing the test generator |
| "Fails only when it must" could be read in two ways | the agent implementing it, before writing any code |
| Its error bound was impossible for the smallest floating-point numbers | running the first verified binary |

More findings are listed with the [comparison with Ruckig](https://github.com/allwinlucious/verified-trajectories/blob/main/docs/ruckig-comparison.md).
