
# Secado continuo de orujo de uva para su valorización en Chile

## 1. Descripción general y relevancia sustentable

Chile es uno de los principales productores de vino. En 2025, la producción nacional alcanzó los 838,6 millones de litros, concentrándose cerca del 80 % en las regiones del Maule y O'Higgins [1]. Esta acttividad genera grandes cantidades de orujo de uva, un residuo compuesto por hollejos, semillas y restos de escobajo. Se estima que en Chile se producen entre 130 y 280 mil toneladas de orujo al año [2], [3].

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

**En la superficie ($z=L$):** se considera evaporación del agua y transferencia convectiva de calor con el aire.

$$
-\rho_sD_{\mathrm{eff}} \left.\frac{\partial X}{\partial z}\right|_{z=L}=\dot m''_{\mathrm{evap}}=k_Y(Y^*-Y_\infty)
$$

$$
-k\left.\frac{\partial T}{\partial z}\right|_{z=L}=h_{\mathrm{eff}}(T_s-T_a)+\lambda \dot m''_{\mathrm{evap}}
$$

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

La Figura 1 muestra el sistema físico modelado. Se considera una capa de orujo de uva de espesor \(L=1{,}5\ \text{cm}\), distribuida sobre una cinta transportadora impermeable y adiabática. Sobre la superficie del material incide una corriente de aire caliente caracterizada por su temperatura \(T_a\), velocidad \(u\) y humedad \(Y_\infty\).

En el interior de la capa ocurre conducción de calor y difusión de humedad en la dirección perpendicular a la cinta, por lo que se utiliza un modelo unidimensional y transiente en \(z\). En la superficie superior (\(z=L\)) ocurre transferencia convectiva de calor desde el aire al orujo y evaporación de agua hacia el aire. En la base (\(z=0\)) no existe flujo de calor ni de masa, debido a que la cinta se considera adiabática e impermeable. Las condiciones iniciales del modelo son temperatura y humedad uniformes, dadas por \(T(z,0)=T_0\) y \(X(z,0)=X_0\).
![Esquema del sistema físico de secado continuo de orujo de uva](Esquema_secado_completo.png)

**Figura 1.** Esquema del secado continuo de orujo de uva en cinta transportadora. Se muestran el aire caliente incidente, la transferencia convectiva de calor, la conducción interna de calor, la difusión de humedad, la evaporación superficial, el dominio \(0 \leq z \leq L\) y el movimiento de la cinta.


*Figura 1. Representación del modelo unidimensional y transiente del secado de orujo de uva en una cinta transportadora. Se muestran la transferencia convectiva de calor, la conducción y difusión internas, la evaporación superficial y las condiciones físicas de la base.*



• Descripción del método numérico utilizado en profundidad.

• Análisis de independencia de grilla que justifique la discretización utilizada.

• Instrucciones para ejecutar el código (dependencias, librerías, orden de ejecución).

• Indicar gráficos o tablas que resuman los perfiles obtenidos y sus implicancias
físicas.
