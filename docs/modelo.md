# Physical and numerical model

[Español](modelo.es.md) · [Back to the README](../README.md)

## Flow

$$\mathbf{u}=-\frac{\mathbf{K}}{\eta}\left(\nabla P-\rho\mathbf{g}\right),\qquad \nabla\cdot\mathbf{u}=0$$

$$\mathbf{K}=\mathbf{R}(\theta)\begin{bmatrix}K_{11}&0\\\\0&K_{22}\end{bmatrix}\mathbf{R}(\theta)^T$$

| Symbol | Meaning | Unit |
|---|---|---|
| **u** | Darcy velocity (the front moves at **u**/φ) | m/s |
| **K** | In-plane permeability | m² |
| η | Viscosity | Pa·s |
| P | Pressure relative to the vacuum line | Pa |
| ρ | Resin density | kg/m³ |
| **g** | Gravity, projected onto each element | m/s² |
| φ | Porosity | – |
| α | Degree of cure | – |
| T | Absolute temperature | K |

**Assumptions:** Newtonian resin, in-plane flow, a rigid preform of constant thickness, a saturated zone behind the front, and a prescribed temperature. Heat transfer and exotherm are not computed. Walls are impermeable. Pressure is prescribed at the inlet. In a dry zone under vacuum, the relative pressure is zero.

## Cure and viscosity

$$\frac{d\alpha}{dt}=\left(A_1e^{-E_1/T}+A_2e^{-E_2/T}\alpha^m\right)(1-\alpha)^n$$

$$\eta=B e^{T_b/T}\left(\frac{\alpha_g}{\alpha_g-\alpha}\right)^{c_1+c_2\alpha}$$

Here $E_1$, $E_2$ and $T_b$ are in K, $A_1$ and $A_2$ in 1/s, and $B$ in Pa·s. $m$, $n$, $c_1$ and $c_2$ are dimensionless, and $\alpha_g$ is the degree of cure at the gel point. Integration starts from a small positive degree of cure. By default, resin age and cure are carried by the flow (upwind scheme). A uniform resin age and a constant-viscosity resin are also available.

## Numerical method

1. Pressure is solved on linear triangles with the finite element method.
2. Each node has a control volume. Nodal flow rates update its fill fraction.
3. The time step is limited so that no control volume overfills. Normally, one is filled at each step.
4. Pressure, front, resin age, cure and viscosity are then updated.

With a point inlet, the filling time is sensitive to the mesh around it, so check convergence by refining that area.

## Pressures and filling modes

In both modes, ΔP is the absolute injection pressure minus the absolute vacuum pressure.

- **Sin puntos de vacío (without vacuum points):** assumes a mould ideally under vacuum. It is used to decide where vacuum points are needed: it recommends a vacuum point at the last point to fill in each separate dry zone, ignoring zones too small for the mesh to resolve.
- **Con puntos de vacío (with vacuum points):** each vacuum point closes when the front reaches it. A dry zone with no open vacuum point traps air, which is compressed as an isothermal ideal gas (PV = constant). By default, pockets smaller than one average control volume are ignored.

Without gravity, the remaining volume of an air pocket at equilibrium is

$$V_{eq}=V_0\frac{P_{vac}}{P_{inj}}$$

## Laminates

For layers of thickness $h_k=N_kt_k$ and total thickness $h=\sum_kh_k$:

$$\bar{\mathbf{K}}=\frac{1}{h}\sum_kh_k\mathbf{K}_k(\theta_k),\qquad \bar\phi=\frac{1}{h}\sum_kh_k\phi_k$$

The principal directions of $\bar{\mathbf{K}}$ are used. Pressure is assumed uniform through the thickness, so the stacking order does not affect filling. Through-thickness permeability and differences in the front between plies are not modelled.

## Stopping criteria

- The part is full.
- The resin gels.
- The flow rate becomes negligible.
- The trapped air reaches equilibrium.
- The time or step limit is reached.
- The user cancels the simulation.

The practical viscosity limit does not stop the simulation. SATURA reports when it is reached.

## References

- M. V. Bruschke and S. G. Advani. "A finite element/control volume approach to mold filling in anisotropic porous media." *Polymer Composites* 11 (1990).
- M. R. Kamal and S. Sourour. "Kinetics and thermal characterization of thermoset cure." *Polymer Engineering & Science* 13 (1973).
- J. M. Castro and C. W. Macosko. "Studies of mold filling and curing in the reaction injection molding process." *AIChE Journal* 28 (1982).
