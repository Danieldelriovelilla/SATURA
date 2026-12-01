# Modelo físico y numérico

[English](modelo.md) · [Volver al README](../README.es.md)

## Flujo

$$\mathbf{u}=-\frac{\mathbf{K}}{\eta}\left(\nabla P-\rho\mathbf{g}\right),\qquad \nabla\cdot\mathbf{u}=0$$

$$\mathbf{K}=\mathbf{R}(\theta)\begin{bmatrix}K_{11}&0\\\\0&K_{22}\end{bmatrix}\mathbf{R}(\theta)^T$$

| Símbolo | Significado | Unidad |
|---|---|---|
| **u** | Velocidad de Darcy (el frente avanza a **u**/φ) | m/s |
| **K** | Permeabilidad en el plano | m² |
| η | Viscosidad | Pa·s |
| P | Presión relativa a la línea de vacío | Pa |
| ρ | Densidad de la resina | kg/m³ |
| **g** | Gravedad, proyectada en cada elemento | m/s² |
| φ | Porosidad | – |
| α | Grado de curado | – |
| T | Temperatura absoluta | K |

**Hipótesis:** resina newtoniana, flujo en el plano, preforma rígida de espesor constante, zona saturada detrás del frente y temperatura impuesta. No se calculan la transferencia de calor ni la exoterma. Las paredes son impermeables. La presión se impone en la entrada. En una zona seca a vacío, la presión relativa es cero.

## Curado y viscosidad

$$\frac{d\alpha}{dt}=\left(A_1e^{-E_1/T}+A_2e^{-E_2/T}\alpha^m\right)(1-\alpha)^n$$

$$\eta=B e^{T_b/T}\left(\frac{\alpha_g}{\alpha_g-\alpha}\right)^{c_1+c_2\alpha}$$

$E_1$, $E_2$ y $T_b$ están en K; $A_1$ y $A_2$, en 1/s; y $B$, en Pa·s. $m$, $n$, $c_1$ y $c_2$ no tienen dimensiones, y $\alpha_g$ es el grado de curado en el punto de gel. La integración empieza con un grado de curado pequeño y positivo. Por defecto, el flujo transporta la edad y el curado de la resina (esquema upwind). También se puede usar una edad uniforme o una resina de viscosidad constante.

## Método numérico

1. La presión se resuelve por elementos finitos con triángulos lineales.
2. Cada nodo tiene un volumen de control. Los caudales nodales actualizan su fracción de llenado.
3. El paso de tiempo se limita para que ningún volumen de control se llene de más. Lo normal es que se llene uno en cada paso.
4. Después se actualizan la presión, el frente, la edad de la resina, el curado y la viscosidad.

Con una entrada puntual, el tiempo de llenado depende mucho de la malla a su alrededor. Comprueba la convergencia refinando esa zona.

## Presiones y modos de llenado

En los dos modos, ΔP es la presión absoluta de inyección menos la de vacío.

- **Sin puntos de vacío:** considera un molde idealmente a vacío. Sirve para decidir dónde hacen falta puntos de vacío: recomienda uno en el último punto en llenarse de cada zona seca separada, sin contar las que son demasiado pequeñas para la malla.
- **Con puntos de vacío:** cada punto de vacío se cierra cuando le llega el frente. Una zona seca sin puntos de vacío abiertos atrapa aire, que se comprime como un gas ideal isotermo (PV = constante). Por defecto, no se tienen en cuenta las bolsas menores que un volumen de control medio.

Sin gravedad, el volumen que queda en una bolsa de aire en equilibrio es

$$V_{eq}=V_0\frac{P_{vac}}{P_{iny}}$$

## Laminados

Con capas de espesor $h_k=N_kt_k$ y un espesor total $h=\sum_kh_k$:

$$\bar{\mathbf{K}}=\frac{1}{h}\sum_kh_k\mathbf{K}_k(\theta_k),\qquad \bar\phi=\frac{1}{h}\sum_kh_k\phi_k$$

Se usan las direcciones principales de $\bar{\mathbf{K}}$. Se supone que la presión es uniforme en el espesor, así que el orden de apilado no influye en el llenado. No se modelan la permeabilidad transversal ni las diferencias del frente entre láminas.

## Criterios de parada

- La pieza se llena.
- La resina gelifica.
- El caudal pasa a ser despreciable.
- El aire atrapado llega al equilibrio.
- Se alcanza el límite de tiempo o de pasos.
- El usuario cancela la simulación.

El límite práctico de viscosidad no detiene la simulación: SATURA indica cuándo se alcanza.

## Referencias

- M. V. Bruschke y S. G. Advani. «A finite element/control volume approach to mold filling in anisotropic porous media». *Polymer Composites* 11 (1990).
- M. R. Kamal y S. Sourour. «Kinetics and thermal characterization of thermoset cure». *Polymer Engineering & Science* 13 (1973).
- J. M. Castro y C. W. Macosko. «Studies of mold filling and curing in the reaction injection molding process». *AIChE Journal* 28 (1982).
