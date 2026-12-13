
# Secado continuo de orujo de uva para su valorización en Chile

## Descripción general y relevancia sustentable

Chile es uno de los principales productores de vino. En 2025, la producción nacional alcanzó los 838,6 millones de litros, concentrándose cerca del 80 % en las regiones del Maule y O'Higgins [1]. Esta acttividad genera grandes cantidades de orujo de uva, un residuo compuesto por hollejos, semillas y restos de escobajo. Se estima que en Chile se producen entre 130 y 280 mil toneladas de orujo al año [2], [3].

El orujo presenta una humedad inicial de entre 60 y 74 % en base húmeda, lo que favorece su rápida degradación y puede generar impactos ambientales si se acumula sin tratamiento [4]–[6]. Sin embargo, también contiene compuestos valiosos que pueden aprovecharse para producir harinas funcionales, aceites, extractos antioxidantes y biocombustibles. Para facilitar su conservación y posterior valorización es necesario reducir su humedad mediante un proceso de secado eficiente, procurando minimizar el consumo energético y preservar sus compuestos bioactivos.

En este contexto, el proyecto desarrolla un modelo matemático unidimensional y transiente del secado convectivo de orujo de uva sobre la cinta de un secador continuo. El modelo considera la transferencia simultánea de calor y masa para predecir la evolución de la temperatura y humedad del material, determinar el tiempo necesario para alcanzar una humedad final del 10 % en base húmeda y estimar los requerimientos del secador. De esta manera, se busca contribuir al aprovechamiento de residuos vitivinícolas y promover procesos más eficientes y sustentables, en línea con los principios de economía circular.



## Sistema físico modelado

El sistema corresponde a un secador continuo de cinta, en el cual una capa de orujo de uva de 1,5 cm de espesor se distribuye uniformemente sobre una cinta transportadora y se expone a una corriente de aire caliente que circula por encima del material.

Durante el secado ocurren simultáneamente fenómenos de transferencia de calor y masa:

- **Transferencia de calor:** el aire caliente entrega energía a la superficie del orujo mediante convección. En el interior de la capa, el calor se transporta por conducción.
- **Transferencia de masa:** la humedad se desplaza desde el interior del orujo hacia la superficie mediante difusión efectiva, siguiendo la ley de Fick.
- **Evaporación superficial:** el agua se evapora únicamente en la superficie expuesta al aire. Este proceso consume calor latente y acopla los balances de masa y energía.

Para representar estos fenómenos, se utiliza un modelo unidimensional (1-D) y transiente, donde la temperatura T(z,t) y el contenido de humedad X(z,t) varían con el tiempo y a través del espesor de la capa.

La coordenada z se define perpendicularmente a la cinta, de modo que:

- **z = 0:** base del orujo en contacto con la cinta, considerada impermeable y adiabática. No existe transferencia de calor ni masa a través de esta frontera.
- **z = L:** superficie superior del orujo, expuesta al aire caliente, donde ocurren la convección de calor y la evaporación del agua.

El aire de secado se caracteriza por su temperatura (Tₐ), humedad (Y∞) y velocidad (u), consideradas constantes durante el proceso.

Como la cinta avanza a velocidad constante (v_c), la posición de una porción de orujo en el secador está dada por x = v_c·t. El tiempo necesario para alcanzar la humedad objetivo del 10 % en base húmeda corresponde al tiempo de residencia (τ), que permite dimensionar el largo de la cinta y el área de transferencia requerida.

### Esquema del sistema físico

![Esquema del sistema físico de secado continuo de orujo de uva](esquema_secado.png)

*Figura 1. Representación del modelo unidimensional y transiente del secado de orujo de uva en una cinta transportadora. Se muestran la transferencia convectiva de calor, la conducción y difusión internas, la evaporación superficial y las condiciones físicas de la base.*



• Descripción del método numérico utilizado en profundidad.

• Análisis de independencia de grilla que justifique la discretización utilizada.

• Instrucciones para ejecutar el código (dependencias, librerías, orden de ejecución).

• Indicar gráficos o tablas que resuman los perfiles obtenidos y sus implicancias
físicas.
