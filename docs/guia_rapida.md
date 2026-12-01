# Quick start guide

[Español](guia_rapida.es.md) · [Back to the README](../README.md)

This guide uses the L-shaped profile. The interface is in Spanish, so menu and button names are given as they appear on screen. Follow the tabs from left to right.

## Before you start

Meshing requires [Gmsh](https://gmsh.info/), a separate program. Download it, extract it and choose `gmsh.exe` in **Ayuda › Configurar Gmsh…**.

## 1. Open the case

Open **Archivo › Ejemplos › perfil_L**. To keep your changes and results, first save your own copy with **Archivo › Guardar como…**. The `.satura` file includes any imported part or mesh, the mesh, the results and the latest parametric study: save again after each simulation or study, and submit just that file.

## 2. Geometry, material and zones

1. In **Geometría**, check the part type and dimensions. For a STEP part, check its size to make sure the units are right.
2. In **Material**, choose a preform and its thickness, or **Laminado (varias láminas)**. For a laminate, enter the ply, angle and number of plies of each layer. Then choose the resin.
3. In **Zonas**, turn on race-tracking or a flow runner if you need them.

![Laminate editor (laminado example)](../assets/capturas/laminado.png)

## 3. Mesh

In **Malla**, set the element size and click **Mallar**. Check the element quality and the estimated computing time. To see how much the mesh affects the results, repeat the simulation with smaller elements.

## 4. Inlet and vacuum points

In **Entrada y puntos de vacío**, enter the coordinates or place the points with the mouse (right-click). Points snap to mesh nodes. **Remallar zona de entrada** refines the mesh around the inlet.

![Inlet and vacuum points](../assets/capturas/preparacion.png)

## 5. Process and simulation

In **Proceso**, set the injection and vacuum pressures, temperature, time limit and gravity.

1. In **Modo de llenado**, choose **Sin puntos de vacío** (without vacuum points) to find out where vacuum points are needed, and click **▶ Simular**. You can stop the simulation with **■ Cancelar**.
2. In **Resultados**, click **Usar los puntos de vacío recomendados**. This copies the recommended vacuum points and switches to **Con puntos de vacío** (with vacuum points).
3. Check the vacuum points and simulate again to estimate the trapped air.

Any change that affects the mesh deletes the current mesh and results.

## 6. Results

In **Resultados**:
- Check why the simulation stopped. A simulation that stops early may leave dry zones.
- Choose a field, turn on **Isolíneas del frente**, or click **▶ Reproducir** to replay the filling.
- See the charts and the summary below the 3D view.

![Results](../assets/capturas/resultados.png)

## 7. Compare and export

- **Estudio paramétrico** runs one complete simulation for each value of a parameter. Save the case when it finishes to keep the study.
- **Comparar** overlays the simulations from the current session.
- After an **Estudio paramétrico** (parametric study), **Llenado en paralelo** shows all the parts on the same clock. Click **▶ Reproducir** to see which one fills first and which ones stop because the resin gels. Drag with the mouse to rotate them all together.
- **Exportar** saves VTU, GIF, CSV and PNG files. To save the plotted data, you can also use **Descargar datos (.csv)…** next to the plots.

![Temperature sweep (placa_L example)](../assets/capturas/comparacion.png)

## If something goes wrong

Look at **Problemas** at the bottom of the window. Double-click a problem to go to the step where you can fix it.
