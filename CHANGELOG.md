# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.10.1] - 2026-12-15

The program is the same as in 0.10.0.

### Added

- SATURA now has a DOI on Zenodo, and `CITATION.cff` gives the author's ORCID, so it can be cited.

## [0.10.0] - 2026-12-01

Cases saved with this version cannot be opened in earlier versions. Cases from earlier versions still open.

### Added

- A single `.satura` file now holds the case, its mesh, the current results, the latest completed parametric study and any imported STEP part or Gmsh mesh. Save the case after each simulation or study to keep them. The simulations listed under **Comparar** are not saved.
- Parametric studies can play all their fillings side by side on the same clock, so you can see which part fills first or stops. The view can be rotated, and all parts rotate together.
- The data behind the result plots can be exported to CSV.

### Changed

- Injection and vacuum pressures are always set. Filling with or without vacuum points is a separate choice.
- "Vents" ("venteos") are now called "vacuum points" ("puntos de vacío").
- Thickness is set with the preform or laminate, not with the geometry. New preforms ask for K11, K22, thickness and porosity, but not an angle.
- Numbers use a decimal point in the program and in CSV files.
- Results are no longer saved automatically to a separate `.npz` file, nor study tables to a CSV file. Existing `.npz` results can still be opened.
- The mouse wheel no longer changes numeric fields or drop-down lists; it scrolls the panel instead.

### Fixed

- Remeshing the whole part no longer keeps the inlet refinement. To refine the new mesh, use **Remallar zona de entrada**.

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
