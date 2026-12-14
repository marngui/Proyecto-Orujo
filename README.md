
# Secado continuo de orujo de uva para su valorización en Chile

## 1. Descripción general y relevancia sustentable

Chile es uno de los principales productores de vino. En 2025, la producción nacional alcanzó los 838,6 millones de litros, concentrándose cerca del 80 % en las regiones del Maule y O'Higgins [1]. Esta actividad genera grandes cantidades de orujo de uva, un residuo compuesto por hollejos, semillas y restos de escobajo. Se estima que en Chile se producen entre 130 y 280 mil toneladas de orujo al año [2], [3].

El orujo presenta una humedad inicial de entre 60 y 74 % en base húmeda, lo que favorece su rápida degradación y puede generar impactos ambientales si se acumula sin tratamiento [4]–[6]. Sin embargo, también contiene compuestos valiosos que pueden aprovecharse para producir harinas funcionales, aceites, extractos antioxidantes y biocombustibles. Para facilitar su conservación y posterior valorización es necesario reducir su humedad mediante un proceso de secado eficiente, procurando minimizar el consumo energético y preservar sus compuestos bioactivos.

En este contexto, el proyecto desarrolla un modelo matemático unidimensional y transiente del secado convectivo de orujo de uva sobre la cinta de un secador continuo. El modelo considera la transferencia simultánea de calor y masa para predecir la evolución de la temperatura y humedad del material, determinar el tiempo necesario para alcanzar una humedad final del 10 % en base húmeda y estimar los requerimientos del secador. De esta manera, se busca contribuir al aprovechamiento de residuos vitivinícolas y promover procesos más eficientes y sustentables, en línea con los principios de economía circular.


## 2. Sistema físico modelado

El sistema consiste en un secador continuo de cinta sobre el cual se distribuye uniformemente una capa de orujo de uva de 1,5 cm de espesor. Desde la parte superior incide una corriente de aire caliente, que proporciona la energía necesaria para evaporar la humedad del material. Esta configuración toma como referencia el secado experimental de orujo de uva realizado por Teles et al. [4].

Durante el proceso ocurren tres fenómenos principales:

- **Convección de calor:** el aire caliente transfiere energía hacia la superficie del orujo.
- **Difusión de humedad y conducción de calor:** el agua se transporta desde el interior hacia la superficie por difusión efectiva, mientras que el calor se distribuye dentro de la capa mediante conducción.
- **Evaporación superficial:** el agua que llega a la superficie se evapora y es transportada hacia el aire, consumiendo calor latente.

Se utiliza un modelo unidimensional y transiente, considerando únicamente las variaciones de temperatura $T(z,t)$ y humedad $X(z,t)$ a través del espesor de la capa. El dominio se define como $0 \leq z \leq L$, donde $z=0$ corresponde a la cinta y $z=L$ a la superficie expuesta al aire.

### 2.1 Ecuaciones gobernantes

**Conservación de masa (segunda ley de Fick):**

$$
\frac{\partial X}{\partial t}=D_{\mathrm{eff}}\frac{\partial^2X}{\partial z^2}
$$

**Conservación de energía (conducción de calor):**

$$
\rho_s(c_{ps}+Xc_{pw})\frac{\partial T}{\partial t} = k\frac{\partial^2 T}{\partial z^2}
$$

Donde $D_{\mathrm{eff}}$ es la difusividad efectiva de humedad, $\rho_s$ es la masa de sólido seco por volumen de capa, $c_{ps}$ y $c_{pw}$ son los calores específicos de la materia seca y del agua, respectivamente, y $k$ es la conductividad térmica efectiva.

### 2.2 Condiciones iniciales y de borde

**Condiciones iniciales:** al comenzar el secado, la temperatura y la humedad del orujo son uniformes.

$$
T(z,0)=T_0
\qquad
X(z,0)=X_0
$$

**En la base ($z=0$):** la cinta se considera impermeable y adiabática, por lo que no existe flujo de masa ni calor.

$$
\left.\frac{\partial X}{\partial z}\right|_{z=0}=0
\qquad
\left.\frac{\partial T}{\partial z}\right|_{z=0}=0
$$


**En la superficie ($z=L$):** se considera que la humedad del orujo alcanza instantáneamente el equilibrio con el aire de secado, despreciando la resistencia externa a la transferencia de masa. Para el caso base a 60 °C se utiliza una humedad de equilibrio constante:

$$
X(L,t)=X_e=0.0186
$$


La condición de borde de energía considera el calor transferido por convección y el consumo energético asociado a la evaporación:

$$
-k\left.\frac{\partial T}{\partial z}\right|_{z=L}
=h_{\mathrm{eff}}(T_s-T_a)+\lambda\dot{m}''_{\mathrm{evap}}
$$

En la implementación numérica, el flujo evaporativo utilizado en el balance energético se limita según el aporte convectivo de calor disponible.


### 2.3 Supuestos del modelo

- El orujo se considera un medio homogéneo equivalente.
- El transporte de calor y humedad es unidimensional, perpendicular a la cinta.
- La temperatura y humedad iniciales son uniformes.
- La temperatura, humedad y velocidad del aire se mantienen constantes.
- La humedad se transporta internamente por difusión efectiva y el calor por conducción.
- La evaporación ocurre únicamente en la superficie expuesta.
- Se consideran propiedades físicas constantes y se desprecia la contracción de la capa.
- Se desprecia la radiación y no se consideran reacciones químicas.
- La cinta es impermeable y adiabática.

## 3. Esquema del sistema físico

La Figura 1 presenta el sistema físico considerado en el modelo. Se muestra la dirección del aire caliente que incide perpendicularmente sobre el orujo y su salida lateral, junto con los mecanismos de transferencia de calor y masa, el dominio unidimensional y las condiciones iniciales y de borde.

![Esquema del sistema físico de secado continuo de orujo de uva](esquema_bueno.png)

**Figura 1.** Esquema del secador continuo de cinta con una capa de orujo de 1,5 cm de espesor. Se representan el flujo de aire, la convección de calor, la difusión de humedad, la conducción térmica, la evaporación superficial y el movimiento de la cinta transportadora.


## 4. Descripción del método numérico

### 4.1. Método FTCS

El modelo se resuelve mediante diferencias finitas explícitas FTCS (*Forward Time, Centered Space*), que aproxima las derivadas temporales hacia adelante y las segundas derivadas espaciales mediante diferencias centradas.

Este método es adecuado para el secado del orujo porque permite estudiar la evolución transiente de la humedad y temperatura a través del espesor, considerando sus gradientes internos.

La capa de espesor L = 0,015 m se discretiza en N = 20 intervalos uniformes (21 nodos):

$$
\Delta z=\frac{L}{N}=0.00075\ \mathrm{m}
$$

### 4.2. Discretización de masa y energía

**Conservación de masa:**

$$
X_i^{n+1}=X_i^n+Fo_m(X_{i+1}^n-2X_i^n+X_{i-1}^n)
$$

$$
Fo_m=\frac{D_{\mathrm{eff}}\Delta t}{(\Delta z)^2}
$$

**Conservación de energía:**

$$
T_i^{n+1}=T_i^n+Fo_{T,i}(T_{i+1}^n-2T_i^n+T_{i-1}^n)
$$

$$
Fo_{T,i}=\frac{k\Delta t}{\rho_s(c_{ps}+X_i^nc_{pw})(\Delta z)^2}
$$

El paso temporal se selecciona considerando la estabilidad del esquema FTCS, manteniendo los números de Fourier de los nodos interiores inferiores o iguales a 0,5.

### 4.3. Condiciones de borde

En la base (z = 0) se imponen condiciones de flujo nulo de masa y calor, representando una cinta impermeable y adiabática.

En la superficie (z = L) se fija la humedad de equilibrio:

$$
X(L,t)=X_e=0.0186
$$

La condición térmica superficial incorpora la convección con el aire y el calor latente de evaporación. En el código se limita el flujo evaporativo utilizado en el balance térmico según el aporte convectivo de calor disponible, como simplificación numérica.

### 4.4. Implementación en Python

Se utiliza NumPy para construir las matrices de diferencias finitas y actualizar los perfiles de humedad y temperatura; Matplotlib permite representar los resultados.

En cada paso temporal se calculan los nuevos perfiles mediante FTCS, se aplican las condiciones de borde y se determina la humedad media como promedio de los nodos. El procedimiento continúa hasta alcanzar una humedad objetivo de 0,111 kg agua/kg sólido seco.

Finalmente, se obtienen el tiempo de secado, la curva de humedad media, la temperatura superficial y los perfiles espaciales de humedad y temperatura.


## 5. Análisis de independencia de grilla

Para evaluar la influencia de la discretización espacial, se realizaron simulaciones con 10, 20, 40 y 80 intervalos, manteniendo constantes las propiedades del material y las condiciones de operación.

La variable de comparación fue el tiempo de secado (τ), definido como el tiempo necesario para alcanzar una humedad media de 0,111 kg agua/kg sólido seco.

Se adoptó como criterio de independencia de grilla una variación relativa inferior al 1 % entre refinamientos sucesivos, calculada mediante:

$$
\varepsilon =
\frac{|\tau_{2N}-\tau_N|}{\tau_{2N}}\times100
$$

**Tabla 1. Análisis de independencia de grilla para el secado a 60 °C.**

| Intervalos (N) | Δz (mm) | Tiempo de secado (h) | Variación relativa (%) |
|---|---|---|---|
| 10 | 1,5000 | 5,5655 | — |
| 20 | 0,7500 | 5,5832 | 0,316 |
| 40 | 0,3750 | 5,5932 | 0,180 |
| 80 | 0,1875 | 5,5986 | 0,095 |

Los resultados muestran una disminución progresiva de las variaciones relativas al refinar la malla. Todas las comparaciones presentan diferencias inferiores al criterio de convergencia del 1 %, incluso entre 10 y 20 intervalos (0,316 %). Sin embargo, se seleccionaron 20 intervalos (21 nodos), con un espaciamiento de 0,75 mm, para obtener una mayor resolución espacial de los perfiles de humedad sin aumentar significativamente el costo computacional.

## 6. Instrucciones para ejecutar el código


## 7. Resultados y gráficos generados

La simulación del secado convectivo de orujo de uva a 60 °C permite analizar la evolución de la humedad y temperatura del material. Para una capa de 1,5 cm de espesor, el modelo predice un tiempo de secado de aproximadamente **5,58 horas**, hasta alcanzar una humedad final del 10 % en base húmeda. La temperatura superficial máxima calculada es de **54,2 °C**.

Los principales resultados se presentan en cuatro gráficos, generados mediante Matplotlib y disponibles en el notebook `codigo_final_orujo.ipynb`:

### 7.1. Curva de secado

Muestra la disminución de la humedad media del orujo con el tiempo. La pérdida de humedad es inicialmente más rápida y disminuye progresivamente, comportamiento característico de un proceso controlado por difusión interna.

### 7.2. Perfiles de humedad

Representan la distribución de humedad a través de los 15 mm de espesor en distintos instantes. Se observan mayores concentraciones de humedad en la base y menores valores en la superficie expuesta al aire, evidenciando los gradientes que impulsan la difusión.

### 7.3. Temperatura superficial

Muestra el aumento de la temperatura superficial desde aproximadamente 25 °C hasta 54,2 °C. Durante la simulación permanece por debajo del límite de referencia de 70 °C, considerado para evaluar condiciones de secado moderadas.

### 7.4. Perfiles de temperatura

Muestran la distribución térmica en distintos instantes. Las pequeñas diferencias de temperatura a lo largo del espesor indican que el calor se distribuye relativamente rápido por conducción, en comparación con la difusión de humedad.

### 7.5. Implicancias sustentables

Los resultados permiten estimar el tiempo de residencia necesario para reducir la humedad del orujo y facilitar su conservación y valorización. Esta información constituye una base para el dimensionamiento preliminar de secadores continuos y el análisis de condiciones de operación que permitan reducir tiempos de procesamiento y consumo energético, favoreciendo el aprovechamiento de residuos de la industria vitivinícola chilena.


