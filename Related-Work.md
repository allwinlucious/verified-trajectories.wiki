# 6. Related work

This is a selective account, not a systematic review. Numbers refer to the [references](References).

## 6.1 Time-optimal trajectory generation

Ruckig [[1](References), [2](References)] computes time-optimal state-to-state trajectories for several degrees of
freedom under velocity, acceleration and jerk limits, including non-zero target acceleration, online. Its README reports
validation by a large suite of random trajectories with stated numerical tolerances. It covers far more than the solvers
reported here; it serves as an independent test oracle, and no code is derived from it.

A second line of work fixes a geometric path and optimizes its timing: Kunz and Stilman [[3](References)] follow
differentiable joint-space paths under velocity and acceleration bounds, adding circular blends to non-differentiable
paths, and TOPP-RA [[4](References)] solves time-optimal path parameterization by reachability analysis. The blends of
[section 2.8](Problem-Definition#28-problems-with-mathematics-but-no-program) differ in that the path through the corner is
itself optimized within a zone.

## 6.2 Verified robotics, control and numerics

VeriPhy [[5](References)] transforms verified models of cyber-physical systems in differential dynamic logic into
verified controller executables, with runtime monitors that check the faithfulness of the environment model. ROSCoq
[[6](References)] develops robot programs in Coq with exact constructive reals, with axiomatized physics and devices.
These works address closed-loop behavior and physical safety, which this project does not: it verifies a planner, its
optimality and its floating-point rounding. Its control loop computes the next state to command and does not look at what the
machine did.

For numerical code, Flocq [[9](References)] formalizes floating-point arithmetic for Coq (now Rocq), and Boldo et al.
[[8](References)] mechanically verify a C program for the wave equation, bounding both method and round-off errors.
The solvers here are closed-form or bisection algorithms, so there is no discretization error, only rounding.

## 6.3 Verified compilation and program verification

CompCert [[7](References)] established end-to-end compiler correctness for a large subset of C. Verus [[11](References)]
verifies Rust programs with an SMT solver, and Aeneas [[12](References)] verifies Rust by translating it into a
functional model for a proof assistant. Rattle [[13](References)], used here, is a Rust-like language whose contracts are
proved in AnTT [[14](References)] and whose verified backends reach the executable for a model of x86 and Linux.

## 6.4 Language models and formal proof

LeanDojo [[15](References)] provides tooling and models for theorem proving in Lean with retrieval-augmented language
models. For verified code generation, Clover [[16](References)] checks consistency between code, docstrings and formal
annotations, AlphaVerus [[17](References)] bootstraps verified code by translating programs and using verifier feedback,
and DafnyBench [[18](References)] and VERINA [[19](References)] are benchmarks for verification and verifiable code
generation. This project is a case study rather than a method or a benchmark: the specifications are documents that
a person can read, for one engineering domain, and the target includes floating-point behavior and a binary.

---
Previous: [5. Limitations](Limitations-and-Threats-to-Validity) · Next: [7. Conclusion and future work](Conclusion-and-Future-Work)
