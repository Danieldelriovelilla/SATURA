# Guía rápida

[English](guia_rapida.md) · [Manual completo](manual.es.md) · [Casos de uso](casos_de_uso.es.md) · [Volver al README](../README.es.md)

Esta guía usa el perfil en L. Sigue las pestañas de izquierda a derecha.

## Antes de empezar

Para mallar hace falta [Gmsh](https://gmsh.info/), un programa aparte. Descárgalo, descomprímelo y elige `gmsh.exe` en **Ayuda › Configurar Gmsh…**.

## 1. Abrir el caso

Abre **Archivo › Ejemplos › perfil_L**. Para conservar los cambios y los resultados, guarda antes tu propia copia con **Archivo › Guardar como…**. El `.satura` incluye la pieza o malla importada, la malla, los resultados y el último estudio paramétrico: vuelve a guardar después de simular o de hacer un estudio y entrega solo ese archivo.

## 2. Geometría, material y zonas

1. En **Geometría**, revisa el tipo de pieza y las medidas. Si es una pieza STEP, comprueba sus medidas para asegurarte de que las unidades son correctas.
2. En **Material**, elige una preforma y su espesor, o **Laminado (varias láminas)**. En un laminado, indica la lámina, el giro y el número de láminas de cada capa. Después, elige la resina.
3. En **Zonas**, activa el race-tracking o un flow runner si los necesitas.

![Editor de laminado (ejemplo laminado)](../assets/capturas/laminado.png)

## 3. Malla

En **Malla**, elige el tamaño de elemento y pulsa **Mallar**. Revisa la calidad de los elementos y el tiempo de cálculo estimado. Para ver cuánto influye la malla, repite la simulación con elementos más pequeños.

## 4. Entrada y puntos de vacío

En **Entrada y puntos de vacío**, escribe las coordenadas o coloca los puntos con el botón derecho del ratón. Los puntos se ajustan a los nodos de la malla. **Remallar zona de entrada** refina la malla alrededor de la entrada.

![Entrada y puntos de vacío](../assets/capturas/preparacion.png)

## 5. Proceso y simulación

En **Proceso**, define las presiones de inyección y de vacío, la temperatura, el tiempo máximo y la gravedad.

1. En **Modo de llenado**, elige **Sin puntos de vacío** para ver dónde hacen falta puntos de vacío y pulsa **▶ Simular**. Puedes parar la simulación con **■ Cancelar**.
2. En **Resultados**, pulsa **Usar los puntos de vacío recomendados**. Esto copia los puntos de vacío y pasa a **Con puntos de vacío**.
3. Revisa los puntos de vacío y vuelve a simular para estimar el aire atrapado.

Cualquier cambio que afecte a la malla borra la malla y los resultados actuales.

## 6. Resultados

En **Resultados**:
- Mira por qué ha parado la simulación. Si se ha parado antes de tiempo, pueden quedar zonas secas.
- Elige un campo, activa **Isolíneas del frente** o pulsa **▶ Reproducir** para volver a ver el llenado.
- Consulta las gráficas y el resumen debajo de la vista 3D.

![Resultados](../assets/capturas/resultados.png)

## 7. Comparar y exportar

- **Estudio paramétrico** hace una simulación completa con cada valor de un parámetro. Guarda el caso al terminar para conservar el estudio.
- **Comparar** superpone las simulaciones de la sesión.
- Al terminar un **Estudio paramétrico**, **Llenado en paralelo** muestra todas las piezas con el mismo reloj. Pulsa **▶ Reproducir** para ver cuál se llena antes y cuál se detiene porque la resina gelifica. Arrastra con el ratón para girarlas todas a la vez.
- **Exportar** guarda ficheros VTU, GIF, CSV y PNG. Para guardar los datos de las gráficas, usa también **Descargar datos (.csv)…**, junto a ellas.

![Barrido de temperatura (ejemplo placa_L)](../assets/capturas/comparacion.png)

## Si algo falla

Mira la pestaña **Problemas**, en la parte inferior. Haz doble clic en un problema para ir al paso donde se corrige.
