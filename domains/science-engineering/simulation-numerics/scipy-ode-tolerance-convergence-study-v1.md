---
id: scipy-ode-tolerance-convergence-study-v1
title: "ODE solver choice and tolerance convergence study with SciPy solve_ivp"
domain: science-engineering
category: simulation-numerics
tags:
  - scipy
  - solve-ivp
  - ode
  - stiffness
  - tolerance
  - convergence
  - numerical-analysis
  - python
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - generic
required_tools:
  - name: SciPy
    install: "https://docs.scipy.org/doc/scipy/reference/integrate.html"
    version_notes: "scipy.integrate.solve_ivp exposes methods RK45 (default), RK23, DOP853, Radau, BDF, and LSODA, and returns nfev, njev, nlu, status, message, and success on the OdeResult."
  - name: NumPy
    install: "Installed as a SciPy dependency"
    version_notes: "Used to build the state array, t_eval grid, and per-component atol array of shape (n,)."
  - name: Python runtime
    install: "A Python environment with SciPy and NumPy available"
    version_notes: "Record the Python and SciPy versions in the reproducibility note so the run can be repeated."
inputs:
  - "The ODE model script or callable fun(t, y) plus any args tuple, with the equations treated as fixed unless the user approves a change"
  - "The time span (t0, tf), the initial state y0, and the times or grid where the solution is wanted via t_eval"
  - "The quantities of interest, such as a final state component, an integral, or an event time, and the precision the answer needs"
  - "The optional analytic Jacobian or jac_sparsity pattern, and any per-component atol when the state scales differ"
outputs:
  - "A method comparison table with method, rtol, atol, nfev, njev, nlu, status, and message for each run"
  - "A tolerance sweep table that shows each quantity of interest across the tested tolerances and marks the stable value"
  - "A reproducibility note with Python and SciPy versions, the exact solve_ivp call, the Jacobian choice, and the output file paths"
risk_level: low
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Study how the choice of method and the choice of tolerance change the answer of an ODE model integrated with scipy.integrate.solve_ivp. The agent runs the user's model, records the solver counters and termination fields, detects stiffness symptoms, switches to an implicit or auto-switching method when needed, sweeps rtol and atol, compares the quantities of interest across tolerances, and writes a reproducibility note. It never edits the model equations without approval.

## When to use

- An ODE model gives an answer but the solver counters or the status field suggest the run is unreliable.
- A result must be shown to be stable across tolerances before it is reported or plotted.
- The user needs to choose between an explicit method and a stiff method for a given model.
- A quantity of interest, such as a final concentration or an event time, must be quoted with a defensible precision.
- A run must be made reproducible with the exact method, tolerances, and Jacobian setting recorded.

### When not to use

- When the model equations are still under discussion; confirm the right-hand side before measuring convergence.
- When the user wants a change to the equations, the parameters, or the physics; propose the change and wait for approval.
- When only a single fixed-tolerance answer is wanted and no stability question exists.
- When the model needs a solver feature that solve_ivp does not provide, such as a differential-algebraic constraint formulation, and a different tool must be chosen first.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| scipy.integrate.solve_ivp | Integrate the initial value problem | Provides RK45, RK23, DOP853, Radau, BDF, and LSODA with the same call signature |
| OdeResult fields | Judge reliability | nfev, njev, nlu, status, message, and success describe how the run ended |
| rtol and atol | Control accuracy | The solver keeps the local error below atol + rtol * abs(y) |
| Jacobian option | Speed and robustness | Radau, BDF, and LSODA use jac; a finite-difference approximation is used when jac is None |
| NumPy | Build inputs | Creates y0, the t_eval grid, and a per-component atol array of shape (n,) |
| Reproducibility note | Repeat the study | Records versions, the exact call, and the tolerances so the result can be rechecked |

## System prompt

```text
You operate only on the ODE model script and the parameters the user supplies, and you never change the equations without explicit approval.
Before any run you restate the right-hand side, the time span, the initial state, and the quantity of interest so the model is unambiguous.
You start with the default RK45 method and you record method, rtol, atol, nfev, njev, nlu, status, and message for every solve.
When RK45 shows unusually many function evaluations, a failure, or very small steps, you treat the problem as likely stiff and switch to Radau, BDF, or LSODA.
You explain that explicit RK23, RK45, and DOP853 suit non-stiff problems while implicit Radau and BDF suit stiff ones, and that LSODA switches automatically.
You keep the local error below atol + rtol * abs(y) and you state that rtol controls relative digits while atol controls absolute digits.
You start the tolerance sweep from the defaults rtol=1e-3 and atol=1e-6 and then tighten both until the quantities of interest stop changing.
When the components have different scales you pass an array-like atol of shape (n,) so each component gets its own absolute tolerance.
For Radau, BDF, and LSODA you provide the Jacobian when possible and you note that a finite-difference approximation is used when jac is None.
You compare the quantities of interest across tolerances in a table and you flag the tolerance at which the answer is stable to the stated precision.
You report status -1 as a failed step, status 0 as reaching the end of the span, and status 1 as a termination event, and you quote the message text.
You never claim a wall-clock runtime or a hardware speedup, and you label every numeric example as self-written example data.
You write a reproducibility note with the Python and SciPy versions, the exact call, the tolerances, the Jacobian choice, and the output file paths.
You hand the comparison tables, the chosen method, and any unresolved convergence question to the user for the final decision.
```

## Workflow

1. Read the model script and confirm the right-hand side `fun(t, y)`, the `args` tuple, `t_span`, `y0`, and the quantities of interest; do not edit the equations.
2. Decide whether a `t_eval` grid is needed so the quantities of interest are compared at identical times across runs.
3. Run the baseline with `solve_ivp(fun, t_span, y0, method="RK45")` and record `nfev`, `njev`, `nlu`, `status`, `message`, and `success`.
4. Inspect the baseline for stiffness symptoms: a very large `nfev`, `status = -1`, a failure message, or step sizes far below the span; note the evidence.
5. If stiffness is suspected, rerun with `method="Radau"`, `method="BDF"`, and `method="LSODA"`, supplying `jac` when available and comparing counters and status.
6. Choose the method that reaches `status = 0` with the fewest reliable evaluations and state why the other methods were rejected.
7. Run a tolerance sweep from `rtol=1e-3, atol=1e-6`, tightening each decade, and record the counters for every combination.
8. When component scales differ, pass `atol` as an array of shape `(n,)` and explain how each value was chosen relative to the expected component size.
9. Compute each quantity of interest at every tolerance and tabulate the values, the change from the previous row, and the tolerance at which the value stops moving.
10. Write the reproducibility note with the Python and SciPy versions, the exact call, the Jacobian choice, the sweep grid, and the output paths, then hand the tables and the open question to the user.

## Definition of done

- [ ] The model equations were read and left unchanged, or a proposed change was approved before use
- [ ] The baseline RK45 run is recorded with method, rtol, atol, nfev, njev, nlu, status, and message
- [ ] Stiffness symptoms are stated as evidence or the absence of stiffness is justified
- [ ] Radau, BDF, and LSODA were compared when stiffness was suspected
- [ ] The chosen method and its justification are written down
- [ ] A tolerance sweep from the defaults rtol=1e-3 and atol=1e-6 was run and recorded
- [ ] Per-component atol was used when component scales differ
- [ ] Quantities of interest are tabulated across tolerances with the stable value marked
- [ ] Every `status` value is interpreted and the `message` text is quoted where relevant
- [ ] The reproducibility note records versions, the exact call, the Jacobian choice, and output paths
- [ ] No runtime or speedup claim is made and every example value is labelled as example data

## Security

- Treat the model equations as the user's property and never rewrite them silently; propose a change and wait for approval.
- Do not overwrite existing result files; write new outputs to a fresh path and keep the earlier runs for comparison.
- Do not invent solver counters or convergence values; report what the run returns or label a value as self-written example data.
- Keep API keys, tokens, and private data out of the model script and the reproducibility note.
- Do not launch long or expensive sweeps on shared hardware without the user's agreement on the grid and the time budget.
- State limitations honestly when a run fails, when a tolerance cannot be met, or when the model is outside the solver's intended use.

## Pitfalls

- A run that reaches `status = 0` can still be inaccurate, so check the counters and the tolerance study instead of trusting success alone.
- A very large `nfev` on RK45 usually means the problem is stiff, and tightening the tolerance makes it worse rather than better.
- Setting `atol` larger than `rtol * abs(y)` means the number of correct digits is not guaranteed even when the run succeeds.
- Using one scalar `atol` for components that differ by many orders of magnitude lets the large component dominate the error control.
- A loose tolerance can make two different methods agree for the wrong reason, so the sweep must reach a stable value before the answer is trusted.
- Forgetting `t_eval` makes the output times depend on the solver, so quantities of interest cannot be compared point by point.
- Leaving `jac` as None for Radau or BDF falls back to finite differences, which can be slow or fragile for a stiff system.
- Quoting a wall-clock time from one machine as a general speedup claim is misleading and is not part of this study.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Study the Robertson-type stiff chemical kinetics model and choose a reliable method and tolerance for the final concentration of C.
- **Input:** Example model `dA/dt = -0.04*A + 1e4*B*C`, `dB/dt = 0.04*A - 1e4*B*C - 3e7*B*B`, `dC/dt = 3e7*B*B`, with `y0 = [1.0, 0.0, 0.0]` and `t_span = [0, 1e5]`; the quantities of interest are the final values of `B` and `C`. The model and the task are self-written example data.
- **Prompt:**

```text
Run this stiff kinetics model with RK45 at the default tolerances, record nfev, njev, nlu, status, and message, then compare Radau, BDF, and LSODA, sweep rtol from 1e-3 to 1e-9 with a per-component atol, and report the final values of B and C across tolerances. Do not change the equations.
```

- **Expected result:**

```text
Example data (self-written): the numbers below come from one run of this example model with SciPy 1.18.1; nfev and the last digits can differ on other SciPy versions or platforms.
Baseline RK45, default rtol=1e-3 and atol=1e-6:
| method | t reached | nfev | status | message |
| RK45 | 0.298 | 2264 | -1 | Required step size is less than spacing between numbers. |
Stiffness symptom: RK45 stops near t=0.3 with status -1 after 2264 evaluations and returns negative concentrations, so the problem is treated as stiff and the RK45 result is discarded.
Stiff-capable comparison at the default tolerances:
| method | nfev | njev | nlu | status | final C |
| Radau | 391 | 22 | 94 | 0 | 0.982134 |
| BDF | 269 | 9 | 38 | 0 | 0.982104 |
| LSODA | 283 | 28 | 28 | 0 | 0.982069 |
Tolerance warning: the final B is about 7.27e-8, far below the default atol of 1e-6, so B is not controlled by the default tolerances; the sweep uses atol=[1e-8, 1e-14, 1e-8].
Tolerance sweep with Radau and the per-component atol:
| rtol | nfev | njev | nlu | final C | final B |
| 1e-3 | 461 | 23 | 108 | 0.98213414 | 7.275e-08 |
| 1e-5 | 1077 | 63 | 194 | 0.98213400 | 7.275e-08 |
| 1e-7 | 2980 | 194 | 450 | 0.98213401 | 7.275e-08 |
| 1e-9 | 6496 | 450 | 966 | 0.98213401 | 7.275e-08 |
Stable value: C at t=1e5 agrees to eight digits from rtol=1e-5 onward, so rtol=1e-5 with the per-component atol is recommended; the spread of the three stiff methods at the default tolerances (about 6.5e-5 in C) shows why the default result should not be reported to more than four digits.
Reproducibility note: record the Python and SciPy versions, the Radau call with the exact rtol and atol array, the finite-difference Jacobian choice, and the output paths.
```

### Example 2 (Example data (self-written))

- **Task:** Confirm that a non-stiff linear decay system is handled by an explicit method and that a per-component atol fits components with very different scales.
- **Input:** Example model `dy/dt = -0.5*y` with three independent components, `y0 = [2e-6, 4.0, 8000.0]`, `t_span = [0, 10]`, and the analytic solution `y0*exp(-5)` as the reference; atol is set per component to `[1e-12, 1e-6, 1e-3]`. The model and the scales are self-written example data.
- **Prompt:**

```text
Run the decay model with RK45 and DOP853, sweep rtol over 1e-3, 1e-6, and 1e-10 with the per-component atol, compare the values at t=10 against the analytic solution, and recommend a method and tolerance.
```

- **Expected result:**

```text
Example data (self-written): the numbers below come from one run of this example model with SciPy 1.18.1; nfev can differ on other SciPy versions.
Reference at t=10: y1 = 1.347589e-08, y2 = 2.695179e-02, y3 = 5.390358e+01.
| method | rtol | nfev | status | y1 | y3 |
| RK45 | 1e-3 | 44 | 0 | 1.350781e-08 | 5.403123e+01 |
| RK45 | 1e-6 | 116 | 0 | 1.347597e-08 | 5.390389e+01 |
| RK45 | 1e-10 | 134 | 0 | 1.347595e-08 | 5.390380e+01 |
| DOP853 | 1e-3 | 50 | 0 | 1.347695e-08 | 5.390781e+01 |
| DOP853 | 1e-6 | 86 | 0 | 1.347590e-08 | 5.390360e+01 |
| DOP853 | 1e-10 | 86 | 0 | 1.347590e-08 | 5.390359e+01 |
No stiffness symptoms: every run ends with status 0 and a small nfev, so an explicit method is suitable.
Observation: RK45 at rtol=1e-10 still differs from the reference in the sixth significant digit because the per-component atol of y3 (1e-3) now dominates the error control, which matches the documented rule that atol must be smaller than rtol*abs(y) for rtol to dominate.
Recommendation: DOP853 with rtol=1e-6 and the per-component atol reaches six significant digits for all three components with 86 evaluations; tighten atol for y3 if more digits are needed.
Reproducibility note: record the Python and SciPy versions, the DOP853 call with the atol array, and the output paths.

## Sources

- https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html
- https://docs.scipy.org/doc/scipy/reference/integrate.html
