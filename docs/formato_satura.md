# Formato de los casos `.satura`

[Volver al README](../README.es.md) · [Back to the README](../README.md)

Un caso es un fichero JSON en UTF-8. Esta página describe los campos que definen la simulación. Haz una copia antes de editarlo y, después, ábrelo en SATURA y revisa la pestaña **Problemas**. Los casos guardados desde el programa pueden tener otros campos, que no se describen aquí.

```json
{
  "aplicacion": "SATURA",
  "version": 2,
  "nombre": "mi_caso",
  "descripcion": "Placa a 40 °C",
  "cambios": {"LX": 0.3, "LY": 0.2, "T_RESINA": 40.0},
  "temperatura": null
}
```

`version` es la versión del formato, no la del programa. `cambios` solo contiene los valores distintos de los de por defecto. Las unidades son del SI, salvo los ángulos (grados) y las temperaturas (°C).

## Parámetros de `cambios`

| Grupo | Parámetros |
|---|---|
| Geometría | `LX`, `LY`, `ESPESOR`, `CONTORNO`, `AGUJEROS`, `SUPERFICIE` |
| Malla | `MALLADOR` (`"gmsh"` o `"estructurada"`), `TAMANO_ELEMENTO`, `ELEMENTOS_POR_VUELTA`, `NX`, `NY`, `MALLA_GMSH` |
| Preforma | `GRUPO`, `PREFORMAS`, `LAMINADO`, `DIRECCION_FIBRA_REF` |
| Resina | `CINETICA_ACTIVA`, `ETA_CONST`, `RHO_RESINA`, `ETA_LIMITE`, `ALPHA_GEL` |
| Entrada y venteos | `TIPO_ENTRADA` (`"punto"` o `"linea"`), `PUNTO_ENTRADA`, `LINEA_ENTRADA`, `R_INY`, `PUNTOS_VENTEO` |
| Zonas | `RACE_TRACKING`, `ANCHO_RACE`, `PROP_RACE`, `RUNNER`, `ANCHO_RUNNER`, `PROP_RUNNER`, `RUNNER_TRAZADO` |
| Proceso | `MODO_PRESION` (`"delta"` o `"venteo"`), `DELTA_P`, `P_INY_ABS`, `P_VAC_ABS`, `T_RESINA`, `VISCOSIDAD` (`"transportada"` o `"uniforme"`), `G_VEC`, `T_MAX` |

Los puntos son listas `[x, y]` o, en piezas 3D, `[x, y, z]`.

## Superficies

```json
{"tipo": "perfil_L", "BASE": 0.15, "ALA": 0.10, "RADIO": 0.01, "ANCHO": 0.20}
```

```json
{"tipo": "step", "FICHERO": "01.stp"}
```

Las rutas relativas parten de la carpeta del caso. Guarda el fichero STEP en la misma carpeta que el `.satura`.

## Laminados

`LAMINADO` es una lista de capas, desde la cara del molde hasta la de la bolsa. Sustituye a `GRUPO` y a `ESPESOR`. `N` es el número de láminas iguales y `THETA`, su giro en grados:

```json
{
  "LAMINA": {"nombre": "UD", "PHI": 0.45, "K11": 1.2e-10, "K22": 1.5e-11, "ESPESOR": 0.0003},
  "THETA": 90.0,
  "N": 2
}
```

## Temperatura

Con `null`, la temperatura es uniforme e igual a `T_RESINA`. Para que varíe linealmente entre dos puntos:

```json
{"tipo": "lineal", "P1": [0.0, 0.0], "T1": 25.0, "P2": [0.3, 0.0], "T2": 60.0}
```

Fuera de ese tramo, la temperatura es constante. Esta opción necesita `"VISCOSIDAD": "transportada"`.
