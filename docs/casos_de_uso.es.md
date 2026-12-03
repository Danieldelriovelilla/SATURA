# Casos de uso de SATURA 0.10.0

[Descargar en PDF](casos_de_uso_SATURA.pdf) · [Manual](manual.es.md) · [Guía rápida](guia_rapida.es.md) · [Volver al README](../README.es.md)

Esta guía son recetas paso a paso para las tareas más habituales. Cada caso dice **qué vas a conseguir**, **qué pulsar** y **cómo comprobar** que ha salido bien. Los nombres de botones y menús son los de **SATURA 0.10.0**: compruébalo en **Ayuda › Acerca de SATURA**. En otras versiones pueden cambiar.

Si te pierdes, mira la pestaña **Problemas** (abajo) y haz doble clic en el mensaje: te lleva al paso donde se corrige.

**En las capturas, los círculos rojos numerados marcan dónde hay que pulsar o escribir, y el número es el del paso del texto.**

## Índice

1. [Crear un caso nuevo y guardarlo](#caso-1-crear-un-caso-nuevo-y-guardarlo)
2. [Definir la geometría de la pieza](#caso-2-definir-la-geometría-de-la-pieza)
3. [Crear una preforma nueva](#caso-3-crear-una-preforma-nueva)
4. [Crear un laminado](#caso-4-crear-un-laminado)
5. [Orientar las fibras](#caso-5-orientar-las-fibras)
6. [Elegir la resina](#caso-6-elegir-la-resina)
7. [Añadir race-tracking](#caso-7-añadir-race-tracking)
8. [Añadir un flow runner](#caso-8-añadir-un-flow-runner)
9. [Mallar la pieza](#caso-9-mallar-la-pieza)
10. [Colocar la entrada de resina](#caso-10-colocar-la-entrada-de-resina)
11. [Configurar un llenado completo](#caso-11-configurar-un-llenado-completo)
12. [Temperatura variable y gravedad](#caso-12-temperatura-variable-y-gravedad)
13. [Leer los resultados](#caso-13-leer-los-resultados)
14. [Estudio paramétrico de temperatura](#caso-14-estudio-paramétrico-de-temperatura)
15. [Comparar dos diseños](#caso-15-comparar-dos-diseños)
16. [Exportar y guardar los resultados](#caso-16-exportar-y-guardar-los-resultados)

### Antes de empezar: cómo se escriben los datos

- **Longitudes en mm**, presiones en **kPa**, temperaturas en **°C**, permeabilidades en **m²**. La unidad aparece junto a cada campo.
- **Decimales con punto** (`0.45`). Si escribes una coma, se cambia por un punto.
- Permeabilidades en notación científica: `8e-11` significa 8·10⁻¹¹ m².
- Un campo en **negrita** tiene un valor distinto del de por defecto. El botón **↺** de su derecha lo devuelve a ese valor.
- Al pasar el ratón por un campo se ve su descripción.

### La ventana

La Figura 1 muestra las cuatro zonas de la ventana.

![Figura 1: La ventana de SATURA: ① pestañas de los pasos, de izquierda a derecha; ② panel del paso activo, donde se escriben los datos; ③ vista 3D de la pieza; ④ Registro y Problemas](../assets/casos/ventana.png)
*Figura 1: La ventana de SATURA: ① pestañas de los pasos, de izquierda a derecha; ② panel del paso activo, donde se escriben los datos; ③ vista 3D de la pieza; ④ Registro y Problemas*

- **Clic derecho** en la vista 3D: coloca puntos cuando hay una herramienta activa («…con el ratón»); si no, muestra el nodo y el elemento.
- **Intro** o **doble clic derecho** terminan una línea; **Esc** sale de la herramienta.
- Arrastrar con el botón izquierdo gira la vista; la rueda acerca y aleja.

---

## Caso 1. Crear un caso nuevo y guardarlo

**Objetivo:** tener tu propio fichero `.satura` donde se guarda todo tu trabajo.

1. **Archivo › Nuevo** (Ctrl+N). Se abre el caso por defecto: una placa de 305 × 200 mm, preforma A, entrada en el centro del borde inferior y punto de vacío en el centro del borde superior.
   - Si prefieres partir de un ejemplo: **Archivo › Ejemplos** y elige uno (`placa_L`, `perfil_L`, `laminado`, `pieza_01`…).
2. **Inmediatamente**, **Archivo › Guardar como…** (Ctrl+Shift+S), elige tu carpeta y un nombre claro, por ejemplo `placa_con_agujero.satura`.
3. A partir de aquí, guarda con **Archivo › Guardar** (Ctrl+S) cada vez que hagas algo importante, **sobre todo después de simular**.

**Comprobación:** el título de la ventana muestra el nombre de tu fichero.

---

## Caso 2. Definir la geometría de la pieza

**Objetivo:** dibujar la pieza que vas a llenar.

Pestaña **Geometría** › grupo **Tipo de pieza**. Elige una opción en el desplegable:

### a) Placa rectangular

1. Elige **Rectángulo**.
2. Escribe **Anchura LX** (eje x) y **Altura LY** (eje y), en mm.

### b) Placa con otra forma o con agujeros (insertos, recortes)

1. Elige **Contorno poligonal** (Figura 2).
2. En la tabla, cada fila es un vértice: la columna de anillo indica a qué contorno pertenece. **Anillo 0 es el contorno exterior; 1, 2… son agujeros.** Las coordenadas van en mm y **en orden** alrededor del contorno.
3. Usa **Añadir punto** y **Quitar punto** para cambiar el número de vértices.

![Figura 2: Contorno poligonal con un agujero: ① tipo de pieza, ② tabla de vértices, ③ añadir o quitar vértices](../assets/casos/geometria.png)
*Figura 2: Contorno poligonal con un agujero: ① tipo de pieza, ② tabla de vértices, ③ añadir o quitar vértices*

Ejemplo: placa de 300 × 200 mm con un agujero cuadrado de 40 mm en el centro (Tabla 1):

**Tabla 1:** Vértices de una placa de 300 × 200 mm con un agujero cuadrado de 40 mm.

| Anillo | x [mm] | y [mm] |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 300 | 0 |
| 0 | 300 | 200 |
| 0 | 0 | 200 |
| 1 | 130 | 80 |
| 1 | 170 | 80 |
| 1 | 170 | 120 |
| 1 | 130 | 120 |

### c) Perfil en L 3D

1. Elige **Perfil L (lámina 3D)**.
2. Escribe **Base**, **Ala**, **Radio** (de la esquina) y **Ancho** (longitud de extrusión a lo largo de y), en mm.

### d) Pieza de CAD

1. Elige **Pieza .stp (lámina 3D)** y pulsa **Examinar…** para elegir el fichero.
2. **Comprueba las medidas** que muestra el panel. Si salen 1000 veces mayores o menores de lo esperado, las unidades del fichero no son las que creías.

**Comprobación:** la vista 3D muestra la pieza antes de mallar. No debe aparecer ningún error en **Problemas**.

> El espesor no se define aquí, sino en **Material**.

---

## Caso 3. Crear una preforma nueva

**Objetivo:** usar un refuerzo con tus propios valores de porosidad, permeabilidad y espesor.

Las preformas **A, B, C y D** son las del enunciado y están bloqueadas (solo se puede cambiar su espesor). Para usar otros valores hay que crear una copia.

1. Pestaña **Material** › grupo **Preforma**. En el primer desplegable deja **Una sola preforma**. Los pasos están marcados en la Figura 3.
2. En **Preforma de la pieza**, elige la preforma más parecida a la tuya (por ejemplo, `B: UD 0`).
3. Pulsa **Nueva (duplicar)**. Aparece una preforma nueva llamada `P1: … (copia)` y queda seleccionada.
4. Cambia el **nombre** (campo de texto encima de los valores), por ejemplo `Mi UD`. Pulsa Intro.
5. Escribe sus propiedades (Tabla 2):

   **Tabla 2:** Propiedades de una preforma propia, con valores de ejemplo.

   | Campo | Significado | Ejemplo |
   |---|---|---|
   | **Porosidad φ** | Fracción de huecos (1 − V_f) | `0.5` |
   | **K11** | Permeabilidad en la dirección 1 (fibras) [m²] | `8e-11` |
   | **K22** | Permeabilidad en la dirección 2 [m²] | `2e-11` |
   | **Espesor** | Espesor de la pieza [mm] | `2` |

6. Guarda el caso (Ctrl+S). La preforma se guarda dentro del `.satura`.

![Figura 3: Preforma propia: ① una sola preforma, ② preforma elegida, ③ Nueva (duplicar), ④ nombre, ⑤ propiedades](../assets/casos/preforma.png)
*Figura 3: Preforma propia: ① una sola preforma, ② preforma elegida, ③ Nueva (duplicar), ④ nombre, ⑤ propiedades*

**Comprobación:** en el desplegable aparece `P1: Mi UD` y sus campos se pueden editar.

- Para crear otra, selecciona la que quieras copiar y vuelve a pulsar **Nueva (duplicar)** (se llamará P2, P3…).
- **Borrar** quita la preforma propia seleccionada. Las A–D no se pueden borrar.
- La dirección 1 de la preforma sigue la **dirección de referencia de la fibra** (caso 5).
- Cambiar el espesor no borra la malla, pero sí los resultados.

---

## Caso 4. Crear un laminado

**Objetivo:** definir la pieza como un apilado de láminas, por ejemplo [0/90]s.

### 4.1 Crear la lámina en la base de datos (solo la primera vez)

La base de datos de láminas es **tuya** y la comparten todos tus casos. Al principio está vacía.

1. Pestaña **Material** › **Preforma** › en el primer desplegable elige **Laminado (varias láminas)**. Los pasos de este caso están marcados en la Figura 4.
2. En **Base de datos de láminas**, pulsa **Nueva**. Si la base está vacía, la lámina se crea con φ, K11 y K22 de la preforma del caso.
3. Escribe el **nombre** (no se puede repetir), por ejemplo `UD carbono 0.3`, y sus valores: **Porosidad φ**, **K11**, **K22** y **Espesor** de **una** lámina (por ejemplo, 0,3 mm).

Los cambios en la base se guardan al momento.

### 4.2 Montar el apilado

4. Pulsa **Añadir** para crear una capa (cópiala tantas veces como capas quieras).
5. Rellena la tabla. Cada fila es una **capa**: **Lámina**, **Giro [°]** y **N** (número de láminas iguales seguidas). **La fila 1 es la capa junto al molde.** Ejemplo [0/90₂/0], con láminas de 0,3 mm (Tabla 3):

   **Tabla 3:** Capas del laminado [0/90₂/0] de ejemplo, de la cara del molde a la de la bolsa.

   | Lámina | Giro [°] | N |
   |---|---|---|
   | UD carbono 0.3 | 0 | 1 |
   | UD carbono 0.3 | 90 | 2 |
   | UD carbono 0.3 | 0 | 1 |

6. Botones útiles: **Subir** y **Bajar** reordenan; **Quitar** borra la capa seleccionada; **Simetrizar** añade las capas en orden inverso ([0/90] pasa a [0/90/90/0]).

![Figura 4: Laminado [0/90₂/0]: ① tipo de preforma; ② y ③ lámina en la base de datos; ④ a ⑥ capas; ⑦ propiedades equivalentes](../assets/casos/laminado.png)
*Figura 4: Laminado [0/90₂/0]: ① tipo de preforma; ② y ③ lámina en la base de datos; ④ a ⑥ capas; ⑦ propiedades equivalentes*

**Comprobación (7):** debajo de la tabla aparecen las propiedades equivalentes: espesor total (1,2 mm en el ejemplo), φ, K11, K22 y θ del laminado.

- **El orden de las capas no cambia el llenado** en SATURA: se usa una capa equivalente con la media de las permeabilidades.
- El caso guarda una copia de sus láminas. Si cambias una lámina en la base, el panel avisa: **Actualizar** copia al caso los valores de la base; **Guardar en base** añade a la base las láminas del caso que no estén.
- Si vuelves a **Una sola preforma**, **se borran las capas** del laminado.

---

## Caso 5. Orientar las fibras

**Objetivo:** decir hacia dónde apunta la dirección 1 (K11) de la preforma.

1. Pestaña **Material** › grupo **Dirección de referencia de la fibra** (Figura 5).
2. Escribe el vector en **x**, **y**, **z**. Ejemplos:
   - `x: 1, y: 0, z: 0` → fibras a lo largo del eje x (por defecto).
   - `x: 0, y: 1, z: 0` → fibras a lo largo de y. **En el perfil L conviene esta.**
   - `x: 1, y: 1, z: 0` → fibras a 45°.
3. Marca **Mostrar flechas de la dirección 1 sobre la malla** (necesita la pieza mallada).

![Figura 5: Dirección de la fibra a 45°: ② vector de referencia, ③ flechas sobre la malla](../assets/casos/fibra.png)
*Figura 5: Dirección de la fibra a 45°: ② vector de referencia, ③ flechas sobre la malla*

**Comprobación:** las flechas apuntan en la dirección que querías. El frente de resina avanzará más deprisa en esa dirección si K11 > K22.

---

## Caso 6. Elegir la resina

**Objetivo:** decidir si la resina cura durante el llenado y comprobar cuánto tiempo hay para llenar la pieza.

1. Pestaña **Material**, grupo **Resina** (más abajo, después de la dirección de la fibra).
2. En el desplegable, elige el tipo de resina:
   - **Reactiva (con curado)** (por defecto): la viscosidad sube con el curado y depende de la temperatura (Figura 6).
   - **Viscosidad constante (sin curado)**: no hay curado ni gel. Útil para comprobar resultados con fórmulas analíticas (Figura 7).
3. Con resina reactiva, los parámetros de Kamal-Sourour y Castro-Macosko son los del enunciado y están bloqueados. Solo si tienes que usar otros, marca **Editar (por defecto, los valores del enunciado)**.
4. Con la casilla marcada, escribe los parámetros: **m**, **n**, **A1**, **A2**, **E1/R**, **E2/R**, **B**, **Tb**, **c1**, **c2**, **α gel** y **Densidad**. El botón **↺** de cada campo devuelve el valor del enunciado.

   Con viscosidad constante, en lugar de lo anterior escribe solo **Viscosidad η** [Pa·s] y **Densidad** [kg/m³] (③ en la Figura 7).

![Resina reactiva](../assets/casos/resina.png)
*Figura 6: Resina reactiva: ② tipo de resina, ③ Editar, ④ parámetros de la cinética y la viscosidad, ⑤ aviso y gráfica α(t), η(t)*

![Resina de viscosidad constante](../assets/casos/resina_constante.png)
*Figura 7: Resina de viscosidad constante: ② tipo de resina, ③ viscosidad y densidad*

**Comprobación (5):** con resina reactiva, debajo de los parámetros hay un aviso y una gráfica de α(t) y η(t) a la temperatura del proceso (Figura 6). El aviso dice cuándo se alcanzan la η límite y el gel (en el ejemplo, a 25 °C no se alcanzan en 7200 s). **Ese es el tiempo máximo del que dispones para llenar la pieza.** Si cambias la temperatura en Proceso, la gráfica se actualiza.

---

## Caso 7. Añadir race-tracking

**Objetivo:** simular el canal rápido que se forma entre el borde de la preforma y el molde.

1. Pestaña **Zonas** › grupo **Race-tracking** (Figura 8).
2. Marca **Race-tracking**.
3. Ajusta **Anchura** (por defecto, 5 mm): ancho de la banda a lo largo de todo el contorno.
4. En **Propiedades**, revisa **K11** y **K22**. Por defecto son 5·10⁻¹⁰ m², unas **10 veces** la K de la preforma A. Si usas otra preforma, ajústalas a unas 10 veces su K.
5. Deja **Porosidad φ** vacía para usar la de la preforma.

![Figura 8: Race-tracking activado y mallado (color «Zona»): ② casilla, ③ anchura, ④ permeabilidades, ⑤ porosidad](../assets/casos/race_tracking.png)
*Figura 8: Race-tracking activado y mallado (color «Zona»): ② casilla, ③ anchura, ④ permeabilidades, ⑤ porosidad*

**Comprobación:** tras mallar (caso 9), elige **Color: Zona** en la vista 3D: verás una banda de otro color por todo el borde.

> Activar el race-tracking **borra la malla**: Gmsh refina la malla dentro de la banda. Vuelve a mallar.

**Para qué sirve:** compara el mismo caso con y sin race-tracking (caso 15). Si el llenado cambia mucho, tu diseño es sensible a un defecto que en el taller no siempre se controla.

---

## Caso 8. Añadir un flow runner

**Objetivo:** añadir un canal de distribución que reparta la resina rápidamente.

1. Pestaña **Zonas** › grupo **Flow runner** (Figura 9).
2. Marca **Flow runner**. Aparece el aviso «Sin trazado»: el runner no tiene ningún tramo todavía.
3. Ajusta **Anchura** (por defecto, 5 mm) y, en **Propiedades**, **K11** y **K22** (por defecto, 5·10⁻⁹ m², unas **100 veces** la de la preforma A).
4. Pulsa **Añadir tramo con el ratón**. En la vista 3D:
   - **clic derecho** en cada punto del tramo;
   - **Intro** o **doble clic derecho** para terminar;
   - **Esc** para salir sin terminar.
5. Para añadir otro tramo (separado o que cruce el anterior), vuelve a pulsar **Añadir tramo con el ratón**.
6. Para corregir un tramo, elígelo en **Tramo** y:
   - edita sus coordenadas (en mm) en la tabla, o
   - pulsa **Redibujar tramo**, o
   - pulsa **Borrar tramo**.

![Figura 9: Flow runner de (50, 20) a (255, 20) mm: ② casilla, ③ anchura y permeabilidades, ④ dibujar un tramo, ⑥ editar el tramo elegido](../assets/casos/runner.png)
*Figura 9: Flow runner de (50, 20) a (255, 20) mm: ② casilla, ③ anchura y permeabilidades, ④ dibujar un tramo, ⑥ editar el tramo elegido*

Ejemplo: en la placa por defecto, un runner horizontal cerca de la entrada, de (50, 20) a (255, 20) mm.

**Comprobación:** tras mallar, con **Color: Zona** se ve el canal. Al simular, el frente avanza muy deprisa a lo largo de él.

> **Aviso de la versión 0.10.0:** con un flow runner, **Remallar zona de entrada** (caso 10) da un error de Gmsh. Si usas runner, **no remalles la zona de entrada**: usa un tamaño de elemento más pequeño en Malla.

---

## Caso 9. Mallar la pieza

**Objetivo:** dividir la pieza en elementos para poder simular.

> Define antes la geometría, el material y las zonas: cambiar cualquiera de ellas después borra la malla.

1. Pestaña **Malla** (Figura 10).
2. Escribe el **Tamaño de elemento** (por defecto, 6 mm). Otros campos (**Elementos en bandas**, **Elementos por vuelta**…) se pueden dejar por defecto.
3. Pulsa **Mallar**. Debajo aparecen el progreso y **■ Cancelar**.

![Figura 10: Malla: ② tamaño de elemento, ③ Mallar, ④ datos y calidad de la malla](../assets/casos/malla.png)
*Figura 10: Malla: ② tamaño de elemento, ③ Mallar, ④ datos y calidad de la malla*

**Comprobación:** el panel muestra:

- **Nodos** y **Elementos**;
- **Tamaño** mínimo y máximo de los elementos;
- **Relación de aspecto** media y máxima (cuanto más cerca de 1, mejor), con su histograma;
- **Tiempo de cálculo estimado**. Si aparece «⚠ La simulación puede tardar más de 5 min», usa elementos más grandes.

**Convergencia:** repite la simulación con la mitad del tamaño de elemento. Si el tiempo de llenado cambia poco (por ejemplo, menos de un 5 %), la malla es suficiente.

---

## Caso 10. Colocar la entrada de resina

Pestaña **Entrada y puntos de vacío** › grupo **Entrada** (Figura 11). **Solo funciona con la pieza mallada.**

### a) Entrada puntual

1. En **Tipo de entrada**, elige **punto**.
2. Escribe el **Radio de entrada** (por defecto, 5 mm).
3. Coloca el punto de una de estas formas:
   - escribe x, y (y z en piezas 3D) en la tabla, en mm;
   - pulsa **Colocar con el ratón** y haz **clic derecho** sobre la pieza;
   - **Por defecto** la pone en el centro del borde inferior (y = 0).
4. Recomendado: pulsa **Remallar zona de entrada**. Refina la malla alrededor de la entrada; el tiempo de llenado de una entrada puntual depende mucho de esa zona. (No lo hagas si hay flow runner: ver el aviso del caso 8).

![Figura 11: Entrada puntual: ① tipo, ② radio, ③ posición, ④ Remallar zona de entrada](../assets/casos/entrada.png)
*Figura 11: Entrada puntual: ① tipo, ② radio, ③ posición, ④ Remallar zona de entrada*

**Comprobación:** el punto aparece en azul en la vista 3D. Bajo el botón se lee «Malla refinada en esta entrada». Si mueves la entrada después, aparece «⚠ La malla está refinada en la entrada anterior: vuelve a remallar».

### b) Entrada en línea

1. En **Tipo de entrada**, elige **linea**.
2. Pulsa **Dibujar con el ratón** (clic derecho en cada punto, Intro para terminar) o **Todo el borde y = 0**.

Los puntos se ajustan al nodo más cercano de la malla. Mover la entrada no borra la malla.

---

## Caso 11. Configurar un llenado completo

**Objetivo:** decidir dónde poner los puntos de vacío y estimar el aire atrapado. Es el flujo de trabajo principal.

### 11.1 Definir el proceso

Pestaña **Proceso** (Figura 12):

1. **Presiones:** **P inyección (abs)** y **P vacío (abs)**, en kPa **absolutos**. Por defecto 101,3 kPa (atmosférica) y 10,1 kPa. El panel muestra el ΔP que empuja la resina.
2. **Criterio de fin:** **Tiempo máximo** (por defecto, 7200 s) y **η límite** (por defecto, 0,5 Pa·s; se informa cuándo se alcanza, pero no para la simulación).
3. **Temperatura y viscosidad:** deja **Uniforme** y escribe la **Temperatura** (°C). **Viscosidad: transportada** (por defecto).

![Figura 12: Proceso: ① presiones, ② criterio de fin, ③ temperatura y viscosidad (apartado 11.1); ④ modo de llenado y ⑤ ▶ Simular (pasos 1 y 2 del apartado 11.2)](../assets/casos/proceso.png)
*Figura 12: Proceso: ① presiones, ② criterio de fin, ③ temperatura y viscosidad (apartado 11.1); ④ modo de llenado y ⑤ ▶ Simular (pasos 1 y 2 del apartado 11.2)*

### 11.2 Primer llenado: sin puntos de vacío

1. En **Modo de llenado**, elige **Sin puntos de vacío**. Todo el molde se considera a vacío.
2. Pulsa **▶ Simular**. Verás el tiempo simulado y el % lleno. **■ Cancelar** (o Esc) la detiene.
3. Ve a **Resultados**. Con **Campo: tiempo de llenado** verás en qué orden se llena la pieza. Los marcadores muestran el **último punto en llenarse** y los **puntos de vacío recomendados** (uno por cada zona que queda aislada al final).

![Figura 13: Resultado del llenado sin puntos de vacío: la pieza se llena y recomienda dos puntos de vacío (V1 y V2, en verde) en las esquinas superiores. ① Usar los puntos de vacío recomendados](../assets/casos/recomendados.png)
*Figura 13: Resultado del llenado sin puntos de vacío: la pieza se llena y recomienda dos puntos de vacío (V1 y V2, en verde) en las esquinas superiores. ① Usar los puntos de vacío recomendados*

### 11.3 Usar los puntos de vacío recomendados

1. En **Resultados**, pulsa **Usar los puntos de vacío recomendados** (Figura 13). Los puntos se copian a **Entrada y puntos de vacío** y el modo pasa a **Con puntos de vacío**.
2. Revisa los puntos en **Entrada y puntos de vacío** › **Puntos de vacío** (Figura 14). Si quieres cambiarlos:
   - **Añadir con el ratón**, **Mover con el ratón**, **Borrar con el ratón** (clic derecho sobre la pieza), o
   - edita la tabla (columnas **al nodo** y **al borde**, en mm).
   - Un punto lejos del contorno se marca con **⚠ lejos del borde**: en la práctica, los puntos de vacío van en el borde.

![Figura 14: Puntos de vacío copiados (V1 y V2, en rojo): ② botones del ratón y tabla para revisarlos](../assets/casos/vacios.png)
*Figura 14: Puntos de vacío copiados (V1 y V2, en rojo): ② botones del ratón y tabla para revisarlos*

### 11.4 Segundo llenado: con puntos de vacío

1. Comprueba en **Proceso** que **Modo de llenado** es **Con puntos de vacío**.
2. Pulsa **▶ Simular**.
3. En **Resultados**, mira el **motivo de parada**, el % lleno y el campo **aire atrapado**. Cada punto de vacío se cierra cuando le llega la resina; si una zona seca se queda sin punto de vacío, atrapa aire.
4. **Guarda el caso** (Ctrl+S).

**Comprobación:** si los puntos de vacío están bien colocados, el motivo de parada es que la pieza se ha llenado y el aire atrapado es nulo o muy pequeño.

---

## Caso 12. Temperatura variable y gravedad

### Temperatura lineal

1. **Proceso** › **Temperatura y viscosidad** › elige **Lineal entre dos puntos**.
2. Escribe el **punto 1** y su **Temperatura en el punto 1**, y el **punto 2** con la suya. Fuera de ese tramo la temperatura es constante.

Ejemplo: 25 °C en la entrada (x = 0) y 60 °C en el extremo opuesto (x = 300 mm): la resina se calienta y fluye mejor al alejarse de la entrada, pero también cura antes.

### Gravedad

1. **Proceso** › **Gravedad** › elige **Vector en ejes globales** (Figura 15).
2. Escribe la **Dirección (ejes globales)** y el **Módulo g [m/s²]** (9,81 por defecto). Ejemplos:
   - placa vertical con la entrada abajo (infusión ascendente): dirección `(0, -1, 0)`;
   - perfil L apoyado en su base: dirección `(0, 0, -1)`.
3. Una flecha gris en la vista 3D muestra hacia dónde va la gravedad. Debajo se lee si la infusión es **ascendente, descendente u horizontal**.
4. En una pieza 3D mallada puedes pulsar **Apoyar sobre la cara seleccionada** y hacer clic derecho en la cara que apoya en el molde: la gravedad se pone perpendicular a ella.

![Figura 15: Gravedad en el perfil L: ① vector en ejes globales, ② dirección y módulo, ③ sentido de la infusión, ④ apoyar sobre una cara. La flecha gris de la vista 3D es la gravedad](../assets/casos/gravedad.png)
*Figura 15: Gravedad en el perfil L: ① vector en ejes globales, ② dirección y módulo, ③ sentido de la infusión, ④ apoyar sobre una cara. La flecha gris de la vista 3D es la gravedad*

**Comprobación:** en el **Resumen** de resultados aparecen el desnivel **H** y **ρgH/ΔP**. Si este último se acerca a 1, el peso de la resina casi anula el empuje de la presión.

---

## Caso 13. Leer los resultados

Pestaña **Resultados** (Figura 16):

1. **Motivo de parada** (arriba, destacado). Lo primero que hay que mirar:
   - pieza llena → bien;
   - gelificada → la resina ha curado antes de llenar: baja la temperatura, sube ΔP, acerca la entrada o añade un runner;
   - tiempo máximo → aumenta **Tiempo máximo** o revisa el caso.
2. **Campo:** tiempo de llenado, presión, f (llenado), α, edad, η, T, aire atrapado o zona.
3. **Colores:** mapa de colores. Marca **Rango fijo** y escribe mínimo y máximo para comparar varias simulaciones con la misma escala.
4. **Isolíneas del frente:** posición del frente a intervalos de tiempo regulares.
5. **Avance del frente:** mueve el deslizador o pulsa **▶ Reproducir** (y **❚❚ Pausa**). Lo que aún no se ha llenado se ve en gris.
6. **Marcadores:** último punto en llenarse, puntos de vacío recomendados y puntos de vacío abiertos o cerrados.
7. **Gráficas** y **Resumen**, debajo de la vista 3D: % llenado, caudal y volumen inyectados, aire atrapado, curado y viscosidad, y la tabla con los números principales.

![Figura 16: Resultados con puntos de vacío: ① motivo de parada, ② campo, ③ colores y rango fijo, ④ isolíneas, ⑤ avance del frente, ⑥ marcadores. V1 y V2 se cierran a los 583 s](../assets/casos/resultados.png)
*Figura 16: Resultados con puntos de vacío: ① motivo de parada, ② campo, ③ colores y rango fijo, ④ isolíneas, ⑤ avance del frente, ⑥ marcadores. V1 y V2 se cierran a los 583 s*

---

## Caso 14. Estudio paramétrico de temperatura

**Objetivo:** ver cómo cambia el llenado con la temperatura y elegir la mejor.

1. Prepara y comprueba un caso que funcione (casos 1 a 11).
2. Pestaña **Estudio paramétrico** (Figura 17).
3. **Parámetro:** **Temperatura [°C]**. **Desde** 25, **Hasta** 85, **Número de valores** 7 (cada 10 °C; son los valores por defecto).
4. En **Gráfica (eje derecho)**, elige la segunda magnitud: α final, % llenado o % de aire atrapado.
5. Pulsa **▶ Ejecutar estudio**. Cada valor es una simulación completa; puede tardar varios minutos.
6. Al terminar verás una gráfica y una tabla con el tiempo de llenado de cada valor. **Exportar CSV…** guarda la tabla.
7. **Llenado en paralelo** muestra todas las piezas llenándose a la vez con el mismo reloj: se ve cuál se llena antes y cuál gelifica.
8. **Guarda el caso**: el último estudio se guarda dentro del `.satura`.

![Figura 17: Barrido de temperatura en placa_L: ③ parámetro y valores, ④ magnitud del eje derecho, ⑤ ▶ Ejecutar estudio, ⑥ Exportar CSV…, ⑦ llenado en paralelo (aquí, a los 94 s: a 85 °C ya está llena)](../assets/casos/estudio.png)
*Figura 17: Barrido de temperatura en placa_L: ③ parámetro y valores, ④ magnitud del eje derecho, ⑤ ▶ Ejecutar estudio, ⑥ Exportar CSV…, ⑦ llenado en paralelo (aquí, a los 94 s: a 85 °C ya está llena)*

**Qué buscar:** al subir la temperatura la resina es menos viscosa y llena antes, pero también gelifica antes. La mejor temperatura es la que da el menor tiempo de llenado **con la pieza llena**.

Otros parámetros que se pueden barrer: presiones, η límite, espesor, radio de entrada, tamaño de elemento (para estudiar la convergencia) y anchura de las bandas de race-tracking y runner.

---

## Caso 15. Comparar dos diseños

**Objetivo:** por ejemplo, comparar el llenado con y sin race-tracking, o con la entrada en dos posiciones.

1. Simula el primer diseño (▶ Simular).
2. Cambia lo que quieras comparar (por ejemplo, marca **Race-tracking**), vuelve a mallar si hace falta y simula de nuevo.
3. Pestaña **Comparar** (Figura 18). Cada simulación de la sesión aparece en la lista **Simulaciones**. **Haz doble clic para renombrarlas** con un nombre claro («sin RT», «con RT»).
4. Marca las que quieras comparar: se superponen en la gráfica (% llenado, caudal, α, η o aire atrapado) y se resumen en la tabla.
5. **Exportar CSV…** guarda la tabla. Desde el **Estudio paramétrico**, **Añadir a la comparación** añade sus simulaciones a esta lista.

![Figura 18: Comparar: ③ simulaciones de la sesión (las marcadas se dibujan), ④ magnitud de la gráfica, ⑤ Exportar CSV…](../assets/casos/comparar.png)
*Figura 18: Comparar: ③ simulaciones de la sesión (las marcadas se dibujan), ④ magnitud de la gráfica, ⑤ Exportar CSV…*

> La lista de Comparar es de la sesión: se pierde al cerrar el programa. Exporta lo que necesites antes de cerrar.

---

## Caso 16. Exportar y guardar los resultados

### Exportar figuras y datos

Menú **Exportar** (Tabla 4):

**Tabla 4:** Opciones del menú Exportar.

| Opción | Para qué |
|---|---|
| **Vista 3D (.png)…** | Captura de la vista 3D, para informes o presentaciones |
| **Gráfica actual (.png)…** | La gráfica visible |
| **Animación del frente (.gif)…** | Animación del llenado |
| **Resumen (.csv)…** | Tabla del resumen |
| **Datos de las gráficas (.csv)…** | Una fila por instante: llenado, caudal, volumen, presión del aire, α y η |
| **Resultado para ParaView (.vtu)…** | Para postprocesar en ParaView |

Los CSV usan `;` como separador y **punto decimal**. En un Excel en español, impórtalos con **Datos › Obtener datos › Desde texto/CSV** y una configuración regional con punto decimal (por ejemplo, «Inglés (Estados Unidos)»). Si los abres con doble clic, Excel puede convertir números en fechas.

### Guardar los resultados

El fichero `.satura` guarda los parámetros, la pieza importada (`.stp` o `.msh`), la malla, los resultados y el último estudio paramétrico. Para conservarlos, **Archivo › Guardar** (Ctrl+S) después de cada simulación o estudio: si no, se pierden al cerrar.

**Comprobación:** cierra SATURA, vuelve a abrir el `.satura` con **Archivo › Abrir…** y comprueba que en **Resultados** aparecen los resultados sin volver a simular.
