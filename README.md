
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



## 4. Descripción del método numérico utilizado

### 4.1. Fundamento del método FTCS

Para resolver las ecuaciones de transferencia de calor y masa se utiliza el método de diferencias finitas explícitas FTCS (*Forward Time, Centered Space*).

Este método transforma las ecuaciones diferenciales parciales en expresiones algebraicas que permiten calcular la humedad y temperatura del orujo en distintos instantes. Se aproxima la primera derivada temporal mediante una diferencia hacia adelante y la segunda derivada espacial mediante una diferencia centrada.

La aproximación temporal de una variable genérica U es:

$$
\frac{\partial U}{\partial t}
\approx
\frac{U_i^{n+1}-U_i^n}{\Delta t}
$$

Mientras que la aproximación espacial es:

$$
\frac{\partial^2 U}{\partial z^2}
\approx
\frac{U_{i+1}^n-2U_i^n+U_{i-1}^n}{(\Delta z)^2}
$$

Aquí, i identifica la posición espacial y n el instante temporal. De esta manera, el valor de cada nodo en el siguiente paso de tiempo se calcula utilizando los valores conocidos del paso anterior.

FTCS resulta adecuado para este problema porque el secado es transiente, las principales variaciones ocurren a través del espesor de la capa y las ecuaciones gobernantes presentan términos de difusión espacial. Además, permite representar los gradientes internos de humedad y temperatura sin suponer que ambas propiedades son uniformes durante todo el proceso.

### 4.2. Discretización espacial y temporal

El dominio se representa como una placa plana unidimensional de espesor L = 0,015 m, comprendida entre la base impermeable (z = 0) y la superficie expuesta al aire caliente (z = L).

Para el caso base se utilizan N = 20 intervalos espaciales, equivalentes a 21 nodos. El espaciamiento uniforme se calcula mediante:

$$
\Delta z=\frac{L}{N}
=\frac{0.015}{20}
=0.00075\ \mathrm{m}
$$

El paso temporal se selecciona considerando la estabilidad del método explícito. En el código se utiliza:

$$
\Delta t=
0.4\frac{(\Delta z)^2}
{2k/(\rho_s c_{ps})}
$$

Esta expresión considera la difusividad térmica máxima asociada al calor específico del sólido seco y proporciona un margen de seguridad respecto del criterio de Fourier para los nodos interiores.

Los números de Fourier utilizados son:

$$
Fo_m=\frac{D_{\mathrm{eff}}\Delta t}{(\Delta z)^2}
$$

$$
Fo_{T,i}=
\frac{k\Delta t}
{\rho_s(c_{ps}+X_i^nc_{pw})(\Delta z)^2}
$$

Se procura mantener ambos valores inferiores o iguales a 0,5 para asegurar la estabilidad del esquema de difusión explícito en los nodos interiores.

### 4.3. Discretización de la ecuación de masa

La evolución de la humedad se describe mediante la segunda ley de Fick. Al aplicar FTCS y despejar la humedad del siguiente paso temporal, se obtiene:

$$
X_i^{n+1}=X_i^n+
Fo_m(X_{i+1}^n-2X_i^n+X_{i-1}^n)
$$

Esta expresión se aplica a los nodos interiores de la capa.

**Condición de borde en la base (z = 0):**

La cinta es impermeable, por lo que se considera flujo nulo de humedad. Mediante una aproximación de diferencias finitas, el nodo de la base se actualiza como:

$$
X_0^{n+1}=X_0^n+
2Fo_m(X_1^n-X_0^n)
$$

**Condición de borde en la superficie (z = L):**

Se considera que la superficie alcanza instantáneamente la humedad de equilibrio con el aire de secado. Para el caso base a 60 °C se impone:

$$
X_N^{n+1}=X_e=0.0186
$$

Esta condición simplifica el tratamiento de la transferencia de masa al despreciar la resistencia externa.

En Python, la ecuación se implementa mediante una matriz A_X de tamaño (N+1) × (N+1), cuyos coeficientes representan las diferencias finitas en los nodos interiores y la base. La humedad superficial se mantiene fija en X_e.

La actualización matricial se realiza mediante:

$$
\mathbf{X}^{n+1}
=
\mathbf{X}^{n}
+\Delta t(A_X\mathbf{X}^{n}+b_X)
$$

### 4.4. Discretización de la ecuación de energía

La transferencia interna de calor se representa mediante conducción. La capacidad calorífica del orujo depende de su humedad local:

$$
c_p(X)=c_{ps}+Xc_{pw}
$$

Por lo tanto, la difusividad térmica utilizada en cada nodo es:

$$
\alpha_i^n=
\frac{k}{\rho_s(c_{ps}+X_i^nc_{pw})}
$$

La ecuación FTCS para los nodos interiores queda:

$$
T_i^{n+1}=T_i^n+
Fo_{T,i}(T_{i+1}^n-2T_i^n+T_{i-1}^n)
$$

**Condición de borde en la base (z = 0):**

La cinta se considera adiabática, por lo que no existe flujo de calor a través de ella. El nodo inferior se actualiza mediante:

$$
T_0^{n+1}=T_0^n+
2Fo_{T,0}(T_1^n-T_0^n)
$$

**Condición de borde en la superficie (z = L):**

La superficie intercambia calor por convección con el aire y consume energía mediante la evaporación del agua. La ecuación discretizada utilizada en el código es:

$$
T_N^{n+1}=T_N^n+
2Fo_{T,N}
\left[
T_{N-1}^n-T_N^n+
\frac{\Delta z}{k}
\left(h_{\mathrm{eff}}(T_a-T_N^n)
-\lambda\dot m''_{\mathrm{evap}}\right)
\right]
$$

El flujo de humedad que llega a la superficie se estima mediante una aproximación de diferencias finitas de segundo orden:

$$
\dot m''_{\mathrm{Fick}}=
-\rho_sD_{\mathrm{eff}}
\frac{3X_N^n-4X_{N-1}^n+X_{N-2}^n}
{2\Delta z}
$$

En la implementación se incorpora una simplificación energética: el flujo evaporativo utilizado para calcular la temperatura se limita según el calor convectivo disponible.

$$
\dot m''_{\max}=
\frac{\max[h_{\mathrm{eff}}(T_a-T_s),0]}{\lambda}
$$

$$
\dot m''_{\mathrm{evap}}=
\min\left[
\max(\dot m''_{\mathrm{Fick}},0),
\dot m''_{\max}
\right]
$$

Esta limitación afecta al balance térmico, mientras que el transporte de humedad continúa resolviéndose mediante la ecuación de Fick y la condición superficial de equilibrio. Por ello, constituye una aproximación del modelo que debe considerarse al interpretar las temperaturas obtenidas.

En Python, la conducción y las condiciones térmicas se implementan mediante la matriz A_T y el vector b_T. La actualización se expresa como:

$$
\mathbf{T}^{n+1}
=
\mathbf{T}^{n}
+\Delta t(A_T\mathbf{T}^{n}+b_T)
$$

### 4.5. Procedimiento de implementación en Python

El código utiliza NumPy para crear vectores y matrices, realizar operaciones numéricas y actualizar los perfiles de humedad y temperatura. Matplotlib se emplea para visualizar los resultados.

El procedimiento de simulación consiste en:

1. Definir los parámetros físicos del orujo y las condiciones del aire de secado.
2. Construir la malla espacial y calcular el paso temporal.
3. Inicializar la temperatura del orujo en 25 °C y su humedad en 1,64 kg agua/kg sólido seco, imponiendo la humedad de equilibrio en la superficie.
4. Construir la matriz de difusión de masa y calcular el nuevo perfil de humedad mediante FTCS.
5. Estimar el flujo evaporativo superficial y determinar el valor utilizado en el balance energético.
6. Calcular las difusividades térmicas locales, construir la matriz de conducción y actualizar el perfil de temperatura.
7. Registrar la humedad media, la temperatura superficial y los perfiles espaciales en distintos instantes.
8. Repetir los cálculos hasta alcanzar la humedad media objetivo de 0,111 kg agua/kg sólido seco.

En el código, la humedad media se aproxima mediante el promedio aritmético de los valores nodales:

$$
\overline X(t)\approx
\frac{1}{N+1}\sum_{i=0}^{N}X_i(t)
$$

El tiempo transcurrido hasta alcanzar el valor objetivo corresponde al tiempo de secado y se interpreta como el tiempo de residencia requerido para una porción de orujo que avanza sobre la cinta transportadora.

Esta metodología permite obtener las curvas de secado, los perfiles espaciales de humedad y temperatura y la evolución térmica superficial, proporcionando información para el análisis preliminar del secador continuo.


• Análisis de independencia de grilla que justifique la discretización utilizada.

• Instrucciones para ejecutar el código (dependencias, librerías, orden de ejecución).

• Indicar gráficos o tablas que resuman los perfiles obtenidos y sus implicancias
físicas.
