# Engineering notebook — Day 7: Independent verification and mass sensitivity

- **Date:** 2026-11-29
- **Milestone:** Volume 1 capstone
- **Status:** Completed
- **MATLAB source:** [day07_weekly_experiment.m](../matlab/day07_weekly_experiment.m)
- **Simulink model:** [v1_weekly.slx](../simulink/v1_weekly.slx)
- **Shared helpers:** [volume1_parameters.m](../matlab/volume1_parameters.m), [pulse_reference.m](../matlab/pulse_reference.m), [piecewise_ode.m](../matlab/piecewise_ode.m)
- **Figure:** [day07_mass_sweep.png](../figures/student/day07_mass_sweep.png)
- **Summary:** [day07_summary.csv](../results/day07_summary.csv)
- **Detailed data:** [mass 1 kg](../results/day07_m1.csv), [mass 2 kg](../results/day07_m2.csv), [mass 4 kg](../results/day07_m4.csv)

## 1. Objective

Independently verify the ideal vertical plant using several computational representations and examine how mass changes the response to a fixed thrust-increment history. The experiment also separates the effect of identical incremental thrust from the effect of identical total thrust.

## 2. Plant formulation

With upward-positive altitude and level attitude:

\[
\sum F_z=T-mg=m\ddot z
\]

At hover, \(T_0=mg\). Define the signed thrust increment:

\[
u=T-T_0=T-mg
\]

Then:

\[
\boxed{m\ddot z=u}
\]

Gravity is not being ignored: it is balanced by the hover support thrust in this ideal affine model.

The equivalent zero-state transfer function and physical continuous state-space model are:

\[
G(s)=\frac{Z(s)}{U(s)}=\frac{1}{ms^2}
\]

\[
\dot x=
\begin{bmatrix}0&1\\0&0\end{bmatrix}x+
\begin{bmatrix}0\\1/m\end{bmatrix}u,
\quad x=\begin{bmatrix}z\\v\end{bmatrix},
\quad y=\begin{bmatrix}1&0\end{bmatrix}x
\]

## 3. Test input

The open-loop thrust increment is a three-event pulse:

\[
u(t)=U H(t-1)-2U H(t-3)+U H(t-5),\qquad U=0.4\;\mathrm N
\]

| Time interval | Incremental thrust | Acceleration |
|---|---:|---:|
| 0 ≤ t < 1 s | 0 N | 0 |
| 1 ≤ t < 3 s | +0.4 N | +U/m |
| 3 ≤ t < 5 s | −0.4 N | −U/m |
| t ≥ 5 s | 0 N | 0 |

The committed MATLAB experiment uses a 0–6 s time vector with 0.01 s output spacing. Thus, the stationary verification interval in the committed run is 5–6 s. The input has zero net impulse, so the final velocity is zero, but the final altitude is nonzero.

## 4. Analytical reference

Define \(r_a(t)=\max(t-a,0)\). Starting from \(z(0)=0\), \(v(0)=0\):

\[
v_{exact}(t)=\frac{U}{m}\left[r_1(t)-2r_3(t)+r_5(t)\right]
\]

\[
z_{exact}(t)=\frac{U}{2m}\left[r_1(t)^2-2r_3(t)^2+r_5(t)^2\right]
\]

For \(t\geq5\), velocity is zero and altitude remains:

\[
z_{final}=\frac{4U}{m}=\frac{1.6}{m}\;\mathrm m
\]

## 5. Experiment A — identical thrust increment, different mass

All three vehicles receive the same ±0.4 N incremental thrust profile. Since \(a=u/m\), acceleration is inversely proportional to mass.

| Mass | Hover thrust \(mg\) | Final altitude |
|---:|---:|---:|
| 1 kg | 9.81 N | 1.600 m |
| 2 kg | 19.62 N | 0.800 m |
| 4 kg | 39.24 N | 0.400 m |

The heavier ideal vehicle experiences less acceleration and therefore less displacement under the same force history.

## 6. Experiment B — fixed total thrust

Set total thrust to the nominal 2 kg hover value:

\[
T=19.62\;\mathrm N,\qquad a=\frac{T-mg}{m}
\]

| Mass | Weight | Net force | Acceleration | Interpretation |
|---:|---:|---:|---:|---|
| 1 kg | 9.81 N | +9.81 N | +9.810 m/s² | Upward acceleration |
| 2 kg | 19.62 N | 0 N | 0 m/s² | Hover equilibrium |
| 4 kg | 39.24 N | −19.62 N | −4.905 m/s² | Downward acceleration |

This is a different experiment from applying the same thrust increment. Here total thrust is held constant, so the net force changes with mass.

## 7. Verification architecture and acceptance gate

The comparison uses:

1. MATLAB Transfer Function model.
2. MATLAB continuous State-Space model.
3. Piecewise numerical ODE45 integration, split at input discontinuities.
4. Simulink cascaded continuous integrators.
5. Simulink Transfer Fcn branch.
6. Simulink continuous State-Space branch.
7. Independent closed-form position and velocity reference.

The position error metric is:

\[
E_\infty=\max_{t\in[0,6]}|z_{implementation}(t)-z_{exact}(t)|
\]

Acceptance criterion:

\[
\boxed{E_\infty<10^{-5}\;\mathrm m}
\]

The experiment evaluates the analytical reference at each Simulink logged timestamp before calculating the logged-output residual. This avoids introducing an unnecessary interpolation mismatch.

### Reported numerical results

| Mass | MATLAB TF | MATLAB SS | ODE | Simulink integrators | Simulink TF/SS max |
|---:|---:|---:|---:|---:|---:|
| 1 kg | 1.82e−14 m | 1.84e−14 m | 8.88e−16 m | 3.55e−15 m | 3.55e−15 m |
| 2 kg | 9.10e−15 m | 9.21e−15 m | 4.44e−16 m | 1.78e−15 m | 1.78e−15 m |
| 4 kg | 4.55e−15 m | 4.61e−15 m | 2.22e−16 m | 8.88e−16 m | 8.88e−16 m |

All reported values satisfy the 1e−5 m acceptance gate. The largest listed residual is approximately 1.84e−14 m. These residuals are consistent with floating-point roundoff for the evaluated numerical runs; they do not imply physical accuracy at that scale.

## 8. Engineering observations

1. **Zero net impulse does not imply zero displacement.** The positive and negative force intervals cancel velocity change, but altitude is the integral of velocity. The vehicle ends at rest at a higher altitude.
2. **Mass changes acceleration.** For equal force input, doubling mass halves acceleration and the resulting displacement for this linear model.
3. **Total thrust and thrust increment are not interchangeable.** The plant input is \(u=T-mg\), not absolute rotor thrust.
4. **Continuous and discrete state-space blocks are different.** Continuous physical dynamics require a continuous state-space realization or a correctly discretized model with a specified sample time and hold assumption.
5. **Independent agreement is stronger than comparing two implementations alone.** The closed-form trajectory acts as the reference rather than treating one software implementation as ground truth.

## 9. Assumptions and limitations

This is an ideal, unconstrained, one-dimensional double-integrator plant. It omits aerodynamic and rotor drag, motor/ESC lag, thrust saturation, wind, attitude coupling, sensor dynamics, ground effect, and mass variation. It does not include a feedback controller and is not flight-ready.

The reported capstone residuals are learner-reported results from the MATLAB/Simulink experiment and saved summary. The separate [reference validation note](reference_validation.md) documents Python reference checks; Python verification is not evidence that MATLAB/Simulink ran.

## 10. Volume 1 conclusion

The ideal vertical plant has been derived and represented using elementary integrators, a transfer function, and physical continuous state-space equations. The capstone extends the work to independent analytical verification and mass sensitivity. Volume 1 is complete within this defined scope.

The next modeling stage should add physical fidelity incrementally and retain these ideal analytical cases as regression tests. Controller design belongs after the plant limitations and actuator behavior are understood.
