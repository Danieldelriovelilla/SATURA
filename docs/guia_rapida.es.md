# Guía rápida

[English](guia_rapida.md) · [Volver al README](../README.es.md)

Esta guía usa el perfil en L. Sigue las pestañas de izquierda a derecha.

## Antes de empezar

Para mallar hace falta [Gmsh](https://gmsh.info/), un programa aparte. Descárgalo, descomprímelo y elige `gmsh.exe` en **Ayuda › Configurar Gmsh…**.

## 1. Abrir el caso

Abre **Archivo › Ejemplos › perfil_L**. Para conservar los cambios y los resultados, guarda antes tu propia copia con **Archivo › Guardar como…**. Cuando el caso está guardado, sus resultados se guardan a su lado en un fichero `.npz`.

## 2. Geometría, material y zonas

1. En **Geometría**, revisa el tipo de pieza, las medidas y el espesor. Si es una pieza STEP, comprueba sus medidas para asegurarte de que las unidades son correctas.
2. En **Material**, elige una preforma o **Laminado (varias láminas)**. En un laminado, indica la lámina, el giro y el número de láminas de cada capa. Después, elige la resina.
3. En **Zonas**, activa el race-tracking o un flow runner si los necesitas.

![Editor de laminado (ejemplo laminado)](../assets/capturas/laminado.png)

## 3. Malla

En **Malla**, elige el tamaño de elemento y pulsa **Mallar**. Revisa la calidad de los elementos y el tiempo de cálculo estimado. Para ver cuánto influye la malla, repite la simulación con elementos más pequeños.

## 4. Entrada y venteos

En **Entrada y venteos**, escribe las coordenadas o coloca los puntos con el botón derecho del ratón. Los puntos se ajustan a los nodos de la malla. **Remallar zona de entrada** refina la malla alrededor de la entrada.

![Entrada y venteos](../assets/capturas/preparacion.png)

## 5. Proceso y simulación

En **Proceso**, define las presiones, la temperatura, el tiempo máximo y la gravedad.

1. Elige el modo **delta** para ver dónde hacen falta venteos y pulsa **▶ Simular**. Puedes parar la simulación con **■ Cancelar**.
2. En **Resultados**, pulsa **Usar los venteos recomendados**. Esto copia los venteos y pasa al modo **venteo**.
3. Revisa los venteos y vuelve a simular para estimar el aire atrapado.

Cualquier cambio que afecte a la malla borra la malla y los resultados actuales.

## 6. Resultados

En **Resultados**:
- Mira por qué ha parado la simulación. Si se ha parado antes de tiempo, pueden quedar zonas secas.
- Elige un campo, activa **Isolíneas del frente** o pulsa **▶ Reproducir** para volver a ver el llenado.
- Consulta las gráficas y el resumen debajo de la vista 3D.

![Resultados](../assets/capturas/resultados.png)

## 7. Comparar y exportar

- **Estudio paramétrico** hace una simulación completa con cada valor de un parámetro.
- **Comparar** superpone las simulaciones de la sesión.
- **Exportar** guarda ficheros VTU, GIF, CSV y PNG.

![Barrido de temperatura (ejemplo placa_L)](../assets/capturas/comparacion.png)

## Si algo falla

Mira la pestaña **Problemas**, en la parte inferior. Haz doble clic en un problema para ir al paso donde se corrige.
