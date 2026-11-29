# UAV Control Engineering — Volume 1
## Ideal Vertical-Plant Modeling, Simulation & Independent Verification

**Status: COMPLETE — 7/7 learning days**  
**Capstone date:** 29 November 2026  
**Primary tools:** MATLAB, Simulink; Python/NumPy/SciPy for independent reference checks

Volume 1 develops and verifies the ideal one-dimensional vertical dynamics of a multirotor UAV. The work progresses from kinematics and force balance to the deviation-form plant, transfer functions, continuous state-space realization, Simulink model equivalence, initial-condition behavior, and mass sensitivity.

> **Scope boundary:** This repository verifies an ideal vertical plant. It is not a complete multirotor model, closed-loop flight controller, experimentally validated aircraft model, or flight-ready system.

## Results at a glance

The capstone applies the same thrust-increment pulse to three masses and compares independent mathematical and simulation representations against a closed-form reference.

| Mass | Hover thrust | Final altitude change | Maximum reported implementation residual |
|---:|---:|---:|---:|
| 1 kg | 9.81 N | 1.600 m | 1.84 × 10⁻¹⁴ m |
| 2 kg | 19.62 N | 0.800 m | 9.22 × 10⁻¹⁵ m |
| 4 kg | 39.24 N | 0.400 m | 4.61 × 10⁻¹⁵ m |

Acceptance criterion: (E_\infty < 10^{-5}\,\mathrm{m}). The reported residuals are floating-point-scale numerical differences, not physical measurement accuracy. The results are documented in [Day 7 notebook](docs/notebook_d07.md) and [reference validation](docs/reference_validation.md).

## Core model

Upward is positive. Total thrust (T) acts upward and (g=9.81\,\mathrm{m/s^2}) is the positive magnitude of gravitational acceleration.

[
m\ddot z=T-mg,\qquad T_0=mg,\qquad u=T-T_0
]

Therefore, for the ideal vertical deviation model:

[
\boxed{m\ddot z=u}
qquad
\boxed{G(s)=\frac{Z(s)}{U(s)}=\frac{1}{ms^2}}
]

The physical state is (x=[z\;v]^T):

[
\dot x=
\begin{bmatrix}0&1\\0&0\end{bmatrix}x+
\begin{bmatrix}0\\1/m\end{bmatrix}u,
\quad
y=\begin{bmatrix}1&0\end{bmatrix}x
]

The transfer function describes the zero-initial-condition input/output relation. Nonzero initial altitude and velocity must be represented separately, for example through the state-space initial state.

## Learning path and notebooks

The daily notebooks are the authoritative engineering learning records.

| Day | Focus | Notebook |
|---:|---|---|
| 1 | Vertical kinematics, derivatives, integrators, initial conditions | [Day 1](docs/notebook_d01.md) |
| 2 | Coordinate convention, forces, weight and hover | [Day 2](docs/notebook_d02.md) |
| 3 | Hover equilibrium, thrust increment, ODE formulation | [Day 3](docs/notebook_d03.md) |
| 4 | Laplace transform, transfer function and double-integrator response | [Day 4](docs/notebook_d04.md) |
| 5 | Integrator, Transfer Fcn and continuous State-Space equivalence | [Day 5](docs/notebook_d05.md) |
| 6 | Physical state coordinates and nonzero initial motion | [Day 6](docs/notebook_d06.md) |
| 7 | Independent analytical verification and mass sensitivity | [Day 7](docs/notebook_d07.md) |

See [milestones](docs/milestones.md) for the concise completion tracker.

## Repository layout

```text
docs/          Daily engineering notebooks, milestone tracker, validation note
experiments/   Independent Python reference-check source and test plan
figures/       Learner-generated plots
matlab/        Daily MATLAB scripts and shared helper functions
results/       Exported CSV and MAT experiment results
simulink/      Native Simulink models and optional model builder
```

### Key capstone artifacts

- MATLAB experiment: [day07_weekly_experiment.m](matlab/day07_weekly_experiment.m)
- Shared model parameters: [volume1_parameters.m](matlab/volume1_parameters.m)
- Piecewise analytical reference: [pulse_reference.m](matlab/pulse_reference.m)
- Piecewise ODE helper: [piecewise_ode.m](matlab/piecewise_ode.m)
- Simulink capstone model: [v1_weekly.slx](simulink/v1_weekly.slx)
- Equivalent-representation model: [v1_equivalent.slx](simulink/v1_equivalent.slx)
- Mass-sensitivity figure: [day07_mass_sweep.png](figures/student/day07_mass_sweep.png)
- Summary data: [day07_summary.csv](results/day07_summary.csv)

## Run the project

1. Clone the repository and open MATLAB.
2. Set MATLAB's Current Folder to the repository root.
3. Initialize project paths:

   ```matlab
   run(fullfile(pwd, 'matlab', 'startup_volume1.m'))
   ```

4. Run a lesson script:

   ```matlab
   day01_kinematics
   day02_forces
   day03_ode
   day04_transfer_function
   day06_state_space
   day07_weekly_experiment
   ```

Day 5's comparison script is part of the documented workflow where present in the local working copy; inspect the repository's current `matlab/` directory before invoking it. The committed `v1_equivalent.slx` model preserves the three-branch comparison artifact.

The Day 7 experiment requires MATLAB, Simulink and Control System Toolbox. The optional model builder is [build_volume1_models.m](simulink/build_volume1_models.m). It creates missing models only; it is not a substitute for inspecting the committed models.

## Verification methodology

The capstone compares:
1. MATLAB transfer-function simulation.
2. MATLAB continuous state-space simulation.
3. Piecewise numerical ODE integration.
4. Three Simulink branches: cascaded continuous integrators, Transfer Fcn, and continuous State-Space.
5. An independently derived closed-form position and velocity reference.

For each implementation:

[
E_\infty=\max_t\left|z_{\mathrm{implementation}}(t)-z_{\mathrm{exact}}(t)\right|
]

The acceptance gate is (E_\infty<10^{-5}\,\mathrm{m}). The experiment also checks velocity and compares the effect of mass under (A) identical thrust-increment histories and (B) fixed total thrust.

The separate [reference validation note](docs/reference_validation.md) describes Python-based checks. Do not conflate those checks with native MATLAB/Simulink execution. Numerical agreement verifies implementation consistency against the stated equations; it does not validate the equations against a physical vehicle.

## Modeling assumptions and limitations

- One-dimensional vertical translation; level attitude.
- Constant mass and gravitational acceleration.
- Hover equilibrium is represented by (T_0=mg).
- Control input is incremental thrust (u=T-mg), in newtons.
- No aerodynamic/rotor drag, motor or ESC lag, thrust saturation, battery-voltage effects, wind, attitude coupling, sensor dynamics, or ground effect.
- No feedback controller, state estimator, or flight test is implemented.

## Next engineering stage

Volume 1 establishes the ideal plant baseline. A subsequent volume can add physical effects one at a time—such as velocity-dependent drag, actuator dynamics, thrust limits and then feedback control—while retaining the Volume 1 analytical cases as regression tests.

## Reproducibility and attribution

Baseline values are illustrative model parameters, not measured aircraft properties. Preserve units, solver settings and MATLAB/toolbox versions when reproducing results. All numerical claims should remain traceable to their notebook, source script and saved result artifact.
