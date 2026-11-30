# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.9.1] - 2026-11-30

### Changed

- Gmsh is no longer included. SATURA now runs it as a separate program: download it from [gmsh.info](https://gmsh.info/) and choose `gmsh.exe` in **Ayuda › Configurar Gmsh…**.
- Without Gmsh, rectangular plates use the structured mesh, with a warning. Parts with outlines, holes or 3D surfaces show an error instead of being meshed as a rectangle.
- Cancelling now stops Gmsh while it is meshing.

### Fixed

- Mesh nodes exactly on the edge of a point inlet are now always part of the inlet. Filling times may change slightly (by about 0.4% in the two affected test cases).

## [0.9.0] - 2026-11-29

First public release. Windows 10/11, 64-bit. The user interface is in Spanish.

### Added

- Filling simulation for flat and 3D shell-like parts, with gravity.
- Outlines with holes, an L-shaped profile, STEP mid-surfaces and Gmsh meshes.
- Anisotropic preforms, laminates with equivalent permeability and a ply database.
- Point and line inlets, vents, race-tracking and flow runners.
- Coupled cure kinetics and viscosity, with uniform or linearly varying temperature.
- Trapped air and recommended vents.
- Live view of the filling, comparison between simulations and parametric sweeps.
- VTU, GIF, PNG and CSV export.
