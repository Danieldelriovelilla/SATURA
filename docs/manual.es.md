# Manual de uso de SATURA

[Descargar en PDF](manual_SATURA.pdf) · [Casos de uso paso a paso](casos_de_uso.es.md) · [Guía rápida](guia_rapida.es.md) · [Modelo físico](modelo.es.md) · [Volver al README](../README.es.md)

Este manual explica cómo preparar, simular e interpretar un caso de infusión con SATURA. Si solo quieres probar el programa, empieza por la [guía rápida](guia_rapida.es.md). Si quieres saber qué ecuaciones resuelve, consulta el [modelo físico y numérico](modelo.es.md).

## Índice

1. [Instalación](#1-instalación)
2. [Conceptos básicos](#2-conceptos-básicos)
3. [La ventana del programa](#3-la-ventana-del-programa)
4. [Paso 1: Geometría](#4-paso-1-geometría)
5. [Paso 2: Material](#5-paso-2-material)
6. [Paso 3: Zonas especiales](#6-paso-3-zonas-especiales)
7. [Paso 4: Malla](#7-paso-4-malla)
8. [Paso 5: Entrada y puntos de vacío](#8-paso-5-entrada-y-puntos-de-vacío)
9. [Paso 6: Proceso y simulación](#9-paso-6-proceso-y-simulación)
10. [Paso 7: Resultados](#10-paso-7-resultados)
11. [Estudio paramétrico y comparación](#11-estudio-paramétrico-y-comparación)
12. [Guardar y exportar](#12-guardar-y-exportar)
13. [Flujo de trabajo recomendado](#13-flujo-de-trabajo-recomendado)
14. [Problemas frecuentes](#14-problemas-frecuentes)
15. [Glosario](#15-glosario)

---

## 1. Instalación

SATURA funciona en Windows 10 y 11 de 64 bits. No hace falta instalar Python.

1. Descarga el zip de [la última versión](https://github.com/Danieldelriovelilla/SATURA/releases/latest) y **descomprímelo entero** en una carpeta tuya (por ejemplo, `Documentos\SATURA`). No lo ejecutes desde dentro del zip.
2. Descarga Gmsh para Windows de [gmsh.info](https://gmsh.info/) y descomprímelo. Gmsh es el programa que genera las mallas.
3. Abre `SATURA.exe`. No lo separes de la carpeta `_internal`, que va a su lado.
4. En **Ayuda › Configurar Gmsh…**, elige el fichero `gmsh.exe`. Solo hay que hacerlo una vez.

> **Windows SmartScreen** puede avisar la primera vez porque no reconoce al editor del programa. Pulsa «Más información» y después «Ejecutar de todas formas».

Sin Gmsh solo se pueden mallar placas rectangulares (con malla estructurada) o abrir mallas `.msh` ya hechas.

---

## 2. Conceptos básicos

SATURA simula la **infusión de resina líquida** (RLI/VARI): una preforma seca de fibra se cierra en una bolsa, se hace vacío y la resina entra por una o varias entradas empujada por la diferencia de presión.

El programa resuelve la **ley de Darcy** en el plano de la pieza: la resina avanza más deprisa cuanto mayor es la permeabilidad **K** de la preforma y el gradiente de presión, y más despacio cuanto mayor es su viscosidad **η**. Mientras llena, la resina cura (su grado de curado **α** aumenta) y se vuelve más viscosa, hasta que gelifica y deja de fluir.

Con cada simulación responderás preguntas como:

- ¿Cuánto tarda en llenarse la pieza?
- ¿Se llena entera antes de que la resina gelifique?
- ¿Dónde hay que poner los puntos de vacío?
- ¿Queda aire atrapado? ¿Cuánto?
- ¿Cómo cambia todo lo anterior con la temperatura, la presión, el material o la posición de la entrada?

**Hipótesis importantes** (conviene recordarlas al interpretar los resultados):

- La pieza es una lámina: el flujo es en el plano y el espesor es constante. No hay flujo a través del espesor.
- La preforma es rígida (no se compacta con la presión).
- La temperatura es impuesta: no se calcula el calor ni la exoterma del curado.
- En un laminado se usa una capa equivalente, así que el orden de las láminas no influye en el llenado.

---

## 3. La ventana del programa

La Figura 1 muestra la ventana con un perfil en L ya mallado. Tiene cuatro zonas:

![Figura 1: Ventana de SATURA](../assets/capturas/preparacion.png)
*Figura 1: Ventana de SATURA en el paso Entrada y puntos de vacío, con un perfil en L mallado*

- **Pestañas de pasos** (arriba): Geometría, Material, Zonas, Malla, Entrada y puntos de vacío, Proceso, Resultados, Estudio paramétrico y Comparar. **Sigue el orden de izquierda a derecha.**
- **Panel lateral izquierdo:** el formulario del paso activo.
- **Vista 3D** (centro): la pieza, la malla y los resultados.
- **Registro y Problemas** (abajo): los mensajes del programa y la lista de errores y avisos.

### Campos de los formularios

- Al pasar el ratón por un campo se ven su **unidad** y su **descripción**.
- Un campo en **negrita** tiene un valor distinto del valor por defecto; **↺** lo devuelve a ese valor.
- Los decimales se escriben con **punto**. Si escribes una coma, se cambia sola por un punto.
- La rueda del ratón no cambia los campos numéricos ni los desplegables, para evitar cambios accidentales al desplazarte.

### Ratón en la vista 3D

La Tabla 1 resume qué hace cada acción del ratón y del teclado.

**Tabla 1:** Acciones del ratón y del teclado en la vista 3D.

| Acción | Efecto |
|---|---|
| Arrastrar con el botón izquierdo | Girar la vista |
| Rueda | Zoom |
| Clic derecho (sin herramienta activa) | Muestra el nodo y el elemento en el Registro |
| Clic derecho (con herramienta activa) | Coloca un punto |
| Doble clic derecho o Intro | Termina una polilínea |
| Esc | Sale de la herramienta (o cancela la simulación) |

Las vistas XY, XZ, YZ, isométrica y **Ajustar** están en los botones de la vista. También puedes cambiar el modo de dibujo (superficie, aristas, nodos) y colorear por zona, calidad o tamaño de elemento.

### La pestaña Problemas

Si algo no está bien definido, aparece aquí. **Haz doble clic en un problema para ir al paso donde se corrige.** No se puede simular con errores; los avisos sí permiten simular, pero léelos.

### Abrir un caso de ejemplo

La forma más rápida de empezar es partir de un ejemplo. Ve a **Archivo › Ejemplos** y elige uno de la Tabla 2:

**Tabla 2:** Casos de ejemplo incluidos en SATURA.

| Ejemplo | Qué muestra |
|---|---|
| `placa_L` | Placa plana en L con un inserto y race-tracking |
| `perfil_L` | Perfil en L 3D con gravedad |
| `laminado` | Laminado [0/90₂/0] |
| `pieza_01` – `pieza_04` | Piezas 3D importadas de CAD (`01.stp` – `04.stp`) |

Los mismos ficheros están en la carpeta `ejemplos` del programa y se pueden abrir con **Archivo › Abrir…** (o arrastrando el `.satura` sobre `SATURA.exe`).

- **Antes de cambiar nada, haz Archivo › Guardar como…** con tu propio nombre y en tu carpeta. Así no modificas el ejemplo y tus resultados quedan en tu fichero.
- En las piezas `pieza_01` a `pieza_04`, la entrada y el punto de vacío son **provisionales**: cámbialos antes de sacar conclusiones. Con la entrada provisional, la pieza 03 no se llena antes del tiempo máximo.
- Los materiales de los ejemplos son valores orientativos, no datos medidos.
- Para usar **tu propia pieza** de CAD, crea un caso nuevo (**Archivo › Nuevo**) y en Geometría elige **Pieza .stp (lámina 3D)** (ver la sección 4).

---

## 4. Paso 1: Geometría

Elige el **tipo de pieza** (Tabla 3):

**Tabla 3:** Tipos de pieza del paso Geometría.

| Tipo | Cuándo usarlo |
|---|---|
| **Rectángulo** | Placas planas de largo × ancho. |
| **Contorno poligonal** | Placas planas con cualquier forma. Los vértices y los agujeros (insertos, recortes) se escriben en una tabla, en mm. |
| **Perfil L** | Lámina 3D con base, ala, radio de esquina y ancho. |
| **Pieza .stp (lámina 3D)** | Superficie media de una pieza de CAD. |
| **Importar .msh** | Malla hecha aparte en Gmsh. |

Antes de mallar ves una vista previa de la pieza.

**Con un .stp, comprueba siempre las medidas** que muestra el programa: si la pieza mide 1000 veces más o menos de lo esperado, las unidades del fichero no son las que creías. El `.stp` debe ser una superficie (la superficie media de la lámina), no un sólido; si trae un sólido, se usan sus caras.

El espesor no se define aquí, sino en Material.

---

## 5. Paso 2: Material

### Preforma

Tienes dos opciones:

**Una sola preforma.** Elige una de las predefinidas (Tabla 4) o crea una propia:

**Tabla 4:** Preformas predefinidas A–D.

| Preforma | Nombre | φ | K11 [m²] | K22 [m²] | θ |
|---|---|---|---|---|---|
| A | 5HS (tejido) | 0,45 | 5,0·10⁻¹¹ | 5,0·10⁻¹¹ | 0° |
| B | UD 0 | 0,45 | 1,2·10⁻¹⁰ | 1,5·10⁻¹¹ | 0° |
| C | UD 45 | 0,45 | 1,2·10⁻¹⁰ | 1,5·10⁻¹¹ | 45° |
| D | alta V_f | 0,38 | 2,0·10⁻¹¹ | 2,0·10⁻¹¹ | 0° |

Las preformas A–D están bloqueadas (solo se cambia el espesor). Para cambiar sus propiedades, pulsa **Nueva (duplicar)**: se crea una copia (P1, P2…) que sí puedes editar. Las preformas propias se guardan en el caso.

- **φ** es la porosidad (fracción de volumen que ocupará la resina).
- **K11** y **K22** son las permeabilidades en las direcciones principales del material (en notación científica, por ejemplo `1.2e-10`).
- La **dirección de referencia de la fibra** indica hacia dónde apunta K11. Puedes activar flechas sobre la malla para comprobarla.

**Laminado (varias láminas).** La pieza es un apilado de capas, de la cara del molde a la de la bolsa. En la tabla, cada fila es una capa con su **lámina**, su **giro θ** y el **número N** de láminas iguales. Hay botones para añadir, quitar, ordenar y simetrizar capas. Debajo se ven las propiedades equivalentes (espesor total, φ̄ y K̄).

Las láminas se toman de la **base de datos de láminas**, que es tuya y común a todos tus casos. Al principio está vacía: crea láminas con **Nueva**. El caso guarda una copia de sus láminas, así que se abre igual en otro ordenador. La Figura 2 muestra el editor de laminado.

![Figura 2: Editor de laminado](../assets/capturas/laminado.png)
*Figura 2: Editor de laminado del ejemplo laminado, con las propiedades equivalentes*

### Resina

- **Reactiva:** la viscosidad depende de la temperatura y del curado (modelos de Kamal-Sourour y Castro-Macosko). Los parámetros están bloqueados salvo que marques **Editar**.
- **Viscosidad constante:** solo se da η y la densidad. No hay curado ni gel, y la temperatura no influye. Útil para comparar con soluciones analíticas.

La gráfica de α(t) y η(t) a la temperatura del proceso muestra cuándo se alcanzan la **η límite** y el **gel**. Es tu primera estimación del tiempo de trabajo disponible: si el llenado tarda más que eso, la pieza no se llenará.

---

## 6. Paso 3: Zonas especiales

Son bandas de la pieza con permeabilidad distinta de la preforma. Van **antes de la malla** porque la malla se refina en ellas.

- **Race-tracking:** canal de alta permeabilidad por todo el contorno, por el hueco que deja el corte de las telas junto al molde. Suele tener unas 10 veces la K de la preforma. Puede cambiar por completo el patrón de llenado: pruébalo para ver lo sensible que es tu diseño.
- **Flow runner (canal de distribución):** malla o espiral que reparte la resina rápidamente. Suele tener unas 100 veces la K de la preforma. Se dibuja con el ratón con **Añadir tramo con el ratón**: clic derecho para cada vértice y Intro o doble clic para terminar el tramo. Puede tener varios tramos.

Si dejas φ vacía en una zona, se usa la de la preforma.

---

## 7. Paso 4: Malla

Elige el **tamaño de elemento** y pulsa **Mallar**. Al terminar verás el número de nodos y elementos, la calidad (relación de aspecto, con histograma) y el **tiempo de cálculo estimado**.

- Elementos más pequeños = resultado más preciso pero simulación más lenta. Si el tiempo estimado pasa de 5 min, el programa avisa.
- La calidad ideal es próxima a 1. Los elementos muy alargados empeoran el resultado.
- **Comprueba la convergencia:** repite la simulación con un tamaño de elemento menor (por ejemplo, la mitad). Si el tiempo de llenado cambia poco, la malla es suficiente.

> Cualquier cambio que afecte a la malla (geometría, zonas, tamaño de elemento…) **borra la malla y los resultados**. El Registro te lo avisa.

---

## 8. Paso 5: Entrada y puntos de vacío

Este paso solo está disponible con la pieza mallada.

### Entrada de resina

- **Puntual:** un punto (por coordenadas o con clic derecho) con su **radio**. El tiempo de llenado es muy sensible a la malla alrededor de una entrada puntual. Usa **Remallar zona de entrada** para refinar la malla alrededor de ella.
- **En línea:** una polilínea dibujada con clics, o todo el borde y = 0. Equivale a un canal de entrada a lo largo de un borde.

### Puntos de vacío

Se añaden, mueven y borran con el ratón o en la tabla. Todos los puntos se ajustan al **nodo más cercano** de la malla. Los puntos lejos de un borde se marcan con ⚠: en la práctica, los puntos de vacío suelen ir en el contorno.

Si mueves la entrada después de remallar, el programa avisa de que el refino está en la posición antigua: vuelve a pulsar **Remallar zona de entrada**.

---

## 9. Paso 6: Proceso y simulación

### Parámetros

La Tabla 5 recoge los parámetros del paso Proceso.

**Tabla 5:** Parámetros del paso Proceso y sus valores por defecto.

| Parámetro | Qué significa | Valor por defecto |
|---|---|---|
| Presión de inyección (absoluta) | Presión en la entrada; con la resina a la atmósfera, ~1 atm | 101 325 Pa |
| Presión de vacío (absoluta) | Presión en los puntos de vacío y en la preforma seca | 10 132,5 Pa |
| ΔP | Diferencia que empuja la resina (se muestra) | ≈ 0,9 atm |
| Modo de llenado | Sin puntos de vacío / Con puntos de vacío (ver abajo) | — |
| Tiempo máximo | La simulación se detiene si se alcanza | 7200 s |
| η límite | Viscosidad a partir de la cual la infusión deja de ser práctica (se informa, no para la simulación) | 0,5 Pa·s |
| Temperatura | Uniforme, o lineal entre dos puntos | 25 °C |
| Viscosidad | Transportada (cada zona de resina tiene su edad) o uniforme (más rápida) | Transportada |
| Gravedad | Desactivada o vector en ejes globales | Desactivada |

Las presiones son **absolutas**: no escribas presiones manométricas.

### Modos de llenado

- **Sin puntos de vacío:** supone que todo el molde está a vacío y se llena entero. **Sirve para decidir dónde poner los puntos de vacío**: al terminar, recomienda uno en el último punto en llenarse de cada zona seca que queda aislada.
- **Con puntos de vacío:** cada punto de vacío se cierra cuando le llega la resina. Una zona seca que se queda sin ningún punto de vacío abierto **atrapa aire**, que se comprime hasta el equilibrio. Es el modo realista para estimar defectos.

### Gravedad

Activa el **vector en ejes globales** e indica la dirección. Una flecha gris en la vista 3D muestra hacia dónde apunta. Debajo, el programa dice si la infusión es **ascendente, descendente u horizontal** y a qué altura están la entrada y el punto de vacío más alto. En una lámina 3D, **Apoyar sobre la cara seleccionada** pone la gravedad perpendicular a la cara que pulses con el botón derecho (útil para colocar la pieza como en el molde).

En el resumen aparece **ρgH/ΔP**: el peso de la columna de resina frente a la presión disponible. Si se acerca a 1, la gravedad casi detiene el llenado ascendente.

### Simular

Pulsa **▶ Simular**. El programa valida el caso, malla si hace falta y simula. Mientras calcula verás el tiempo simulado, el % lleno y el paso. **■ Cancelar** (o Esc) para y muestra el resultado parcial (los resultados cancelados no se guardan).

---

## 10. Paso 7: Resultados

La Figura 3 muestra el paso Resultados después de simular.

![Figura 3: Resultados](../assets/capturas/resultados.png)
*Figura 3: Paso Resultados: tiempo de llenado y último punto en llenarse*

### Lo primero: ¿por qué ha parado?

El **motivo de parada** aparece destacado. La Tabla 6 explica cada posibilidad:

**Tabla 6:** Motivos de parada y cómo interpretarlos.

| Motivo | Interpretación |
|---|---|
| Pieza llena | El caso ideal. |
| La resina gelifica | No ha dado tiempo: la pieza queda incompleta. Reduce el tiempo de llenado (más ΔP, mejor posición de la entrada, runner) o la reactividad (menos temperatura). |
| Caudal despreciable | El frente se ha detenido (por ejemplo, por la gravedad o por una viscosidad muy alta). |
| Aire atrapado en equilibrio | Solo en modo con puntos de vacío: las bolsas de aire ya no se reducen. |
| Límite de tiempo o de pasos | Aumenta el tiempo máximo o revisa el caso. |
| Cancelado | Lo has parado tú. |

### Campos que puedes ver

- **Tiempo de llenado:** cuándo llega la resina a cada punto. Es el campo más útil para entender el patrón de llenado.
- **Presión** relativa o absoluta.
- **f:** fracción de llenado de cada volumen de control (0 seco, 1 lleno).
- **α** (grado de curado), **edad** de la resina, **η** y **T**.
- **Aire atrapado** y **zona** (preforma, race-tracking, runner).

Opciones útiles:

- **Rango fijo** del mapa de colores: imprescindible para comparar varias simulaciones con la misma escala.
- **Isolíneas del frente:** la posición del frente a intervalos de tiempo regulares. Donde se juntan, el frente va despacio.
- **Deslizador de tiempo** y **▶ Reproducir:** volver a ver el avance de la resina. Lo no llenado se ve en gris.
- **Marcadores:** último punto en llenarse, puntos de vacío recomendados y puntos de vacío con su instante de cierre.

### Gráficas y resumen

Debajo de la vista 3D:

- **Gráficas:** % de llenado, caudal y volumen inyectado (con la masa de resina), aire atrapado, curado y viscosidad frente al tiempo.
- **Resumen:** tabla con los resultados principales (tiempo de llenado, % lleno, aire residual, desnivel…).

### Usar los puntos de vacío recomendados

Tras simular en modo **Sin puntos de vacío**, el botón **Usar los puntos de vacío recomendados** copia esos puntos al paso 5 y cambia a **Con puntos de vacío**. Así puedes simular directamente el caso realista.

---

## 11. Estudio paramétrico y comparación

### Estudio paramétrico

Barre un parámetro (temperatura, presiones, η límite, espesor, radio de entrada, tamaño de elemento o anchura de las bandas) entre dos valores con n valores. Cada valor es una simulación completa. El resultado es una gráfica del tiempo de llenado (y, en el eje derecho, α final, % llenado o % de aire atrapado) y una tabla exportable a CSV.

Por defecto, la temperatura va de 25 a 85 °C con 7 valores. Es un estudio clásico: al subir la temperatura la resina es menos viscosa y llena antes, pero también cura antes. Busca la temperatura que da el menor tiempo de llenado **sin que gelifique**.

Al terminar, **Llenado en paralelo** muestra todas las piezas con el mismo reloj y la misma escala de colores: se ve cuál se llena antes y cuál se detiene. Arrastra con el ratón para girarlas todas a la vez (Figura 4).

![Figura 4: Estudio paramétrico](../assets/capturas/comparacion.png)
*Figura 4: Estudio paramétrico de temperatura con el llenado en paralelo*

### Comparar

Cada simulación de la sesión se añade a la lista. Marca las que quieras para superponerlas en una gráfica (% llenado, caudal, α, η o aire atrapado) y en una tabla. Haz doble clic para renombrarlas con un nombre que tenga sentido («T=45 °C con runner», etc.).

---

## 12. Guardar y exportar

### El fichero .satura

Un `.satura` contiene **todo**: parámetros, pieza importada (`.stp` o `.msh`), malla, resultados y el último estudio paramétrico.

- Antes de modificar un ejemplo, haz **Archivo › Guardar como…** con tu propio nombre.
- **Vuelve a guardar después de simular** o de hacer un estudio: si no, los resultados no quedan en el fichero.
- **Basta con el .satura** para abrir el caso en otro ordenador con sus resultados, sin volver a simular.

### Exportar

La Tabla 7 indica para qué sirve cada formato.

**Tabla 7:** Formatos de exportación.

| Formato | Para qué |
|---|---|
| `.png` | La vista 3D o la gráfica visible, para informes o presentaciones |
| `.gif` | Animación del avance del frente |
| `.csv` | Resumen, datos de las gráficas (**Descargar datos (.csv)…**), tablas del estudio y de Comparar |
| `.vtu` | Resultados para abrir en ParaView |

Los CSV usan `;` como separador y **punto decimal**. Si tu Excel usa coma decimal, no los abras con doble clic: impórtalos desde **Datos › Obtener datos › Desde texto/CSV** y elige una configuración regional con punto decimal (por ejemplo, «Inglés (Estados Unidos)»). Si no, Excel puede convertir números en fechas.

---

## 13. Flujo de trabajo recomendado

1. **Define la pieza, el material y las zonas** (pasos 1 a 3).
2. **Malla** con un tamaño razonable y revisa la calidad y el tiempo estimado.
3. **Coloca la entrada.** Si es puntual, refina con **Remallar zona de entrada**.
4. **Simula en modo Sin puntos de vacío.** Mira el patrón de llenado y dónde recomienda los puntos de vacío.
5. **Usa los puntos de vacío recomendados** (o colócalos tú) y **simula en modo Con puntos de vacío** para estimar el aire atrapado.
6. **Comprueba la convergencia de malla**: repite con elementos más pequeños.
7. **Estudia la sensibilidad** con un estudio paramétrico (temperatura, presión…) y compara alternativas de diseño (posición de la entrada, runner, race-tracking) con **Comparar**.
8. **Guarda el .satura** y exporta las figuras y tablas que necesites.

### Qué revisar en los resultados

- ¿Se llena la pieza? Si no, ¿por qué ha parado?
- ¿Cuál es el tiempo de llenado y cuánto margen hay hasta el gel o la η límite?
- ¿Dónde está el último punto en llenarse? ¿Coincide con un punto de vacío?
- ¿Queda aire atrapado? ¿Dónde y cuánto?
- ¿Es el resultado independiente de la malla?
- ¿Cómo cambia el resultado si aparece race-tracking (un defecto que no siempre se controla)?

---

## 14. Problemas frecuentes

Si algo no funciona, busca el síntoma en la Tabla 8.

**Tabla 8:** Problemas frecuentes y su solución.

| Problema | Solución |
|---|---|
| «No se encuentra Gmsh» o no malla | Configura `gmsh.exe` en **Ayuda › Configurar Gmsh…**. |
| No puedo colocar la entrada | Hay que mallar antes (paso 4). |
| Han desaparecido la malla y los resultados | Has cambiado algo que afecta a la malla. Vuelve a mallar y simular. |
| La pieza .stp es enorme o diminuta | Las unidades del fichero no son las esperadas. Revisa las medidas en Geometría. |
| El tiempo de llenado cambia mucho al cambiar la malla | La malla no ha convergido, sobre todo alrededor de una entrada puntual. Usa **Remallar zona de entrada** o elementos más pequeños. |
| La resina gelifica antes de llenar | Baja la temperatura, aumenta ΔP, acerca la entrada a las zonas lejanas, usa entrada en línea o un runner. |
| La simulación es muy lenta | Aumenta el tamaño de elemento, usa viscosidad uniforme para pruebas rápidas o cancela y revisa el tiempo estimado en Malla. |
| Al abrir el caso dice que los resultados no corresponden | Los parámetros o la malla del caso han cambiado desde que se simuló. Vuelve a simular. |
| Un punto de vacío marcado con ⚠ | Está lejos del borde. Revisa si es intencionado. |
| Excel muestra fechas en lugar de números | Importa el CSV indicando punto decimal (sección 12). |
| No sé qué falla | Mira la pestaña **Problemas** y haz doble clic en el mensaje. |

---

## 15. Glosario

La Tabla 9 define los términos que aparecen en este manual.

**Tabla 9:** Glosario.

| Término | Significado |
|---|---|
| **RLI / VARI** | Infusión de resina líquida / infusión asistida por vacío. |
| **Preforma** | Refuerzo seco de fibra que se impregna. |
| **Permeabilidad K** [m²] | Facilidad con la que la resina atraviesa la preforma. K11 y K22 son sus valores en las direcciones principales. |
| **Porosidad φ** | Fracción de volumen de la preforma que ocupa la resina. φ = 1 − V_f. |
| **Viscosidad η** [Pa·s] | Resistencia de la resina a fluir. Aumenta con el curado y disminuye con la temperatura. |
| **Grado de curado α** | De 0 (resina sin curar) a 1 (curada del todo). |
| **Gel (α_g)** | Grado de curado en el que la resina deja de fluir. |
| **η límite** | Viscosidad a partir de la cual se considera que ya no es práctico infundir. |
| **Frente de flujo** | Límite entre la zona impregnada y la seca. |
| **Punto de vacío** | Salida conectada a la bomba de vacío. Se cierra cuando le llega la resina. |
| **Race-tracking** | Flujo preferente por el hueco entre la preforma y el borde del molde. |
| **Flow runner** | Canal o malla de distribución de alta permeabilidad. |
| **Volumen de control** | Pequeño volumen alrededor de cada nodo de la malla, que se va llenando de resina. |
| **Convergencia de malla** | Comprobar que el resultado no cambia apreciablemente al refinar la malla. |
