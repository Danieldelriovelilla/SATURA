<p align="center"><img src="assets/banner.png" alt="SATURA" width="100%"></p>

<p align="center"><b>Simulación del llenado por infusión de preformas de material compuesto</b></p>

<p align="center">
  <a href="https://github.com/Danieldelriovelilla/SATURA/releases/latest"><img src="https://img.shields.io/badge/release-v0.10.1-0b6e8f" alt="Última versión"></a>
  <img src="https://img.shields.io/badge/Windows-10%2F11%2064--bit-0078d4" alt="Windows 10/11 de 64 bits">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-orange" alt="PolyForm Noncommercial 1.0.0"></a>
  <a href="https://doi.org/10.5281/zenodo.25230522"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.25230522.svg" alt="DOI"></a>
</p>

<p align="center"><a href="README.md">English</a> · Español</p>

<p align="center"><img src="assets/frente.gif" alt="Avance del frente en un perfil en L" width="800"></p>

## ¿Qué es SATURA?

SATURA simula el llenado por infusión de resina líquida (RLI/VARI) de piezas de material compuesto, planas o 3D tipo lámina. Predice el tiempo de llenado, las zonas secas y el aire atrapado, y recomienda dónde poner los puntos de vacío. La cinética de curado y la viscosidad se acoplan al flujo durante el llenado. Está pensado para el diseño de procesos y la docencia. **La interfaz está en español.**

## Funcionalidades

**📐 Geometría y malla**
- Rectángulos, contornos con agujeros y un perfil en L paramétrico
- Superficies medias en STEP y mallas de Gmsh

**🧵 Material**
- Preformas anisótropas
- Laminados con permeabilidad equivalente calculada a partir de sus láminas
- Base de láminas propia

**⚙️ Proceso**
- Entradas puntuales o lineales y puntos de vacío
- Race-tracking y flow runners
- Presiones de inyección y vacío, con llenado con o sin puntos de vacío
- Temperatura uniforme o con variación lineal
- Gravedad

**📊 Resultados**
- Tiempo de llenado, presión, conversión y viscosidad
- Aire atrapado y puntos de vacío recomendados
- Llenado en vivo
- Comparación entre simulaciones y barridos paramétricos

**💾 Exportación:** VTU (ParaView), GIF, PNG y CSV

## Capturas

| | |
|---|---|
| ![Entrada y puntos de vacío](assets/capturas/preparacion.png)<br>Malla, entrada y puntos de vacío | ![Laminado](assets/capturas/laminado.png)<br>Editor de laminado y propiedades equivalentes |
| ![Resultados](assets/capturas/resultados.png)<br>Tiempo de llenado y último punto en llenarse | ![Estudio paramétrico](assets/capturas/comparacion.png)<br>Barrido de temperatura |

## Descarga e instalación

1. Descarga el zip para Windows de [la última versión](https://github.com/Danieldelriovelilla/SATURA/releases/latest).
2. Descomprímelo entero.
3. Descarga Gmsh para Windows de [gmsh.info](https://gmsh.info/) y descomprímelo.
4. Ejecuta `SATURA.exe` sin separarlo de la carpeta `_internal`.
5. En **Ayuda › Configurar Gmsh…**, elige `gmsh.exe`. Solo hay que hacerlo una vez.

Gmsh es un programa gratuito e independiente, con licencia GPL. No se incluye con SATURA, que lo ejecuta para generar las mallas. Sin Gmsh, solo se pueden mallar placas rectangulares (malla estructurada) o importar ficheros `.msh`.

No necesita Python ni instalación. El ejecutable no tiene certificado digital, así que Windows SmartScreen o el antivirus pueden mostrar un aviso. Si lo has descargado de esta página, elige **Más información → Ejecutar de todas formas** en SmartScreen.

## Primeros pasos

<img src="assets/capturas/resultados.png" alt="Módulo Resultados" width="480">

1. Abre **Archivo › Ejemplos › perfil_L**.
2. Revisa **Geometría**, **Material** y **Zonas**.
3. En **Malla**, pulsa **Mallar**. Después, revisa **Entrada y puntos de vacío**.
4. En **Proceso**, pulsa **▶ Simular**.
5. Consulta los campos y las gráficas en **Resultados**.

Consulta la [guía rápida](docs/guia_rapida.es.md), el [manual de uso](docs/manual.es.md), los [casos de uso paso a paso](docs/casos_de_uso.es.md) y los [ejemplos](ejemplos/README.md).

## Modelo físico y numérico

La ley de Darcy y la continuidad dan el campo de presión:

$$\mathbf{u}=-\frac{\mathbf{K}}{\eta}\left(\nabla P-\rho\mathbf{g}\right),\qquad \nabla\cdot\mathbf{u}=0$$

El frente se sigue con un método de elementos finitos y volúmenes de control (FE/CV), de la misma familia que los de LIMS y Moldflow. El curado sigue el modelo de Kamal–Sourour y la viscosidad, el de Castro–Macosko:

$$\frac{d\alpha}{dt}=\left(A_1e^{-E_1/T}+A_2e^{-E_2/T}\alpha^m\right)(1-\alpha)^n$$

$$\eta=B e^{T_b/T}\left(\frac{\alpha_g}{\alpha_g-\alpha}\right)^{c_1+c_2\alpha}$$

Los laminados se homogeneizan en el espesor:

$$\bar{\mathbf{K}}=\frac{1}{h}\sum_k h_k\mathbf{K}_k(\theta_k)$$

Consulta la [descripción completa del modelo](docs/modelo.es.md).

**Validación**
- **Flujo 1D:** el tiempo de llenado converge a la solución analítica, con un error menor del 3 % en la malla más fina.
- **Flujo radial:** con una malla fina, el tiempo de llegada del frente difiere menos del 5 % de la solución analítica.
- **Anisotropía:** la relación de semiejes del frente elíptico difiere menos del 10 % de la teórica, y su orientación, menos de 5°.
- **Conservación de la masa:** en el caso de referencia, el caudal de entrada integrado y el volumen inyectado difieren menos del 1 %.

Son los límites de aceptación de casos de prueba concretos. No garantizan esa precisión con otras piezas o mallas.

## Limitaciones

- El flujo es en el plano, con un frente medio en el espesor.
- No se modela el drapeado.
- El curado solo se calcula durante el llenado. El ciclo completo está previsto para una fase futura.
- Solo funciona en Windows.

## Hoja de ruta

- **Satura Cure:** curado, exoterma y tensiones residuales
- Drapeado
- Espesor variable

## Cómo citar

> del Río Velilla, D. (2026). *SATURA* (versión indicada en [CITATION.cff](CITATION.cff)) [Software]. Zenodo. https://doi.org/10.5281/zenodo.25230522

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

El botón **Cite this repository** de GitHub usa los mismos datos.

## Licencia y contacto

**Autor:** Daniel del Río Velilla, ETSIAE – Universidad Politécnica de Madrid.

Uso no comercial gratuito (educación, investigación y uso personal). El uso comercial requiere una licencia aparte. Los términos exactos están en [LICENSE](LICENSE).

Para informar de un problema o consultar una licencia comercial, usa [GitHub Issues](https://github.com/Danieldelriovelilla/SATURA/issues). Las Issues son públicas: no incluyas información confidencial.
