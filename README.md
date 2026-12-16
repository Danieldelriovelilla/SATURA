<p align="center"><img src="assets/banner.png" alt="SATURA" width="100%"></p>

<p align="center"><b>Resin infusion filling simulation for composite preforms</b></p>

<p align="center">
  <a href="https://github.com/Danieldelriovelilla/SATURA/releases/latest"><img src="https://img.shields.io/badge/release-v0.10.1-0b6e8f" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-10%2F11%2064--bit-0078d4" alt="Windows 10/11 64-bit">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-orange" alt="PolyForm Noncommercial 1.0.0"></a>
  <a href="https://doi.org/10.5281/zenodo.25230522"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.25230522.svg" alt="DOI"></a>
</p>

<p align="center">English · <a href="README.es.md">Español</a></p>

<p align="center"><img src="assets/frente.gif" alt="Flow front advancing through an L-shaped profile" width="800"></p>

## What is SATURA?

SATURA simulates the filling of flat and 3D shell-like composite parts by liquid resin infusion (RLI/VARI). It predicts filling time, dry zones and trapped air, and recommends vacuum point locations. Cure kinetics and viscosity are coupled to the flow during filling. It is intended for process design and teaching. **The user interface is in Spanish.**

## Features

**📐 Geometry and mesh**
- Rectangles, outlines with holes and a parametric L-shaped profile
- STEP mid-surfaces and Gmsh meshes

**🧵 Material**
- Anisotropic preforms
- Laminates with an equivalent permeability computed from their plies
- Your own ply database

**⚙️ Process**
- Point or line inlets, and vacuum points
- Race-tracking and flow runners
- Injection and vacuum pressures, filling with or without vacuum points
- Uniform or linearly varying temperature
- Gravity

**📊 Results**
- Filling time, pressure, conversion and viscosity
- Trapped air and recommended vacuum points
- Live view of the filling
- Comparison between simulations and parametric sweeps

**💾 Export:** VTU (ParaView), GIF, PNG and CSV

## Screenshots

| | |
|---|---|
| ![Inlet and vacuum points](assets/capturas/preparacion.png)<br>Mesh, inlet and vacuum points | ![Laminate](assets/capturas/laminado.png)<br>Laminate editor and equivalent properties |
| ![Results](assets/capturas/resultados.png)<br>Filling time and last point to fill | ![Parametric sweep](assets/capturas/comparacion.png)<br>Temperature sweep |

## Download and installation

1. Download the Windows zip from [the latest release](https://github.com/Danieldelriovelilla/SATURA/releases/latest).
2. Extract the whole zip.
3. Download Gmsh for Windows from [gmsh.info](https://gmsh.info/) and extract it.
4. Run `SATURA.exe`, keeping it next to the `_internal` folder.
5. In **Ayuda › Configurar Gmsh…**, choose `gmsh.exe`. You only need to do this once.

Gmsh is a separate, free program under the GPL. It is not included with SATURA, which runs it to create meshes. Without Gmsh, you can only mesh rectangular plates (structured mesh) or import `.msh` files.

Python is not needed, and there is nothing to install. The executable is not digitally signed, so Windows SmartScreen or your antivirus may show a warning. If you downloaded it from this page, choose **More info → Run anyway** in SmartScreen.

## Getting started

<img src="assets/capturas/resultados.png" alt="Results module" width="480">

1. Open **Archivo › Ejemplos › perfil_L**.
2. Review **Geometría**, **Material** and **Zonas**.
3. In **Malla**, click **Mallar**. Then check **Entrada y puntos de vacío**.
4. In **Proceso**, click **▶ Simular**.
5. Explore the fields and charts in **Resultados**.

See the [quick start guide](docs/guia_rapida.md) and the [examples](ejemplos/README.md).

## Physical and numerical model

Darcy's law and continuity give the pressure field:

$$\mathbf{u}=-\frac{\mathbf{K}}{\eta}\left(\nabla P-\rho\mathbf{g}\right),\qquad \nabla\cdot\mathbf{u}=0$$

The front is tracked with a finite element/control volume (FE/CV) method, the same family of methods used by LIMS and Moldflow. Cure follows Kamal–Sourour and viscosity follows Castro–Macosko:

$$\frac{d\alpha}{dt}=\left(A_1e^{-E_1/T}+A_2e^{-E_2/T}\alpha^m\right)(1-\alpha)^n$$

$$\eta=B e^{T_b/T}\left(\frac{\alpha_g}{\alpha_g-\alpha}\right)^{c_1+c_2\alpha}$$

Laminates are homogenised through their thickness:

$$\bar{\mathbf{K}}=\frac{1}{h}\sum_k h_k\mathbf{K}_k(\theta_k)$$

See the [full model description](docs/modelo.md).

**Validation**
- **1D flow:** the filling time converges to the analytical solution, with an error below 3% on the finest mesh.
- **Radial flow:** the front arrival time is within 5% of the analytical solution on a fine mesh.
- **Anisotropy:** the axis ratio of the elliptical front is within 10% of theory, and its orientation within 5°.
- **Mass conservation:** the integrated inlet flow matches the injected volume to within 1% in the reference case.

These are the acceptance limits of specific test cases, not a guarantee of accuracy for other parts or meshes.

## Limitations

- Flow is in-plane, with one average front through the thickness.
- Draping is not modelled.
- Cure is only computed during filling. The full cure cycle is planned for a future phase.
- Windows only.

## Roadmap

- **Satura Cure:** cure, exotherm and residual stresses
- Draping
- Variable thickness

## How to cite

> del Río Velilla, D. (2026). *SATURA* (version listed in [CITATION.cff](CITATION.cff)) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25230522

```bibtex
@software{delriovelilla_satura_2026,
  author    = {del Río Velilla, Daniel},
  title     = {SATURA},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25230522},
  url       = {https://doi.org/10.5281/zenodo.25230522}
}
```

GitHub's **Cite this repository** button uses the same data.

## License and contact

**Author:** Daniel del Río Velilla, ETSIAE – Universidad Politécnica de Madrid.

Free for non-commercial use (education, research, personal). Commercial use requires a separate license. See [LICENSE](LICENSE) for the exact terms.

To report a problem or ask about a commercial license, use [GitHub Issues](https://github.com/Danieldelriovelilla/SATURA/issues). Issues are public, so do not include confidential information.
