
# Secado continuo de orujo de uva para su valorización en Chile

## Descripción general y relevancia sustentable

Chile es uno de los principales productores de vino y se estima que genera entre 130 y 280 mil toneladas de orujo de uva al año. Este residuo, compuesto por hollejos, semillas y restos de escobajo, presenta una humedad inicial de entre 60 y 74 % en base húmeda, lo que favorece su rápida degradación y puede provocar impactos ambientales si se acumula sin tratamiento.

Sin embargo, el orujo posee un importante potencial de valorización para la elaboración de harinas funcionales, aceite de pepita, extractos antioxidantes y biocombustibles. Para aprovecharlo, es necesario reducir su humedad mediante un proceso de secado eficiente que permita conservar sus compuestos de interés.

Por ello, este proyecto propone desarrollar un modelo matemático unidimensional y transiente del secado convectivo de orujo de uva en un secador continuo de cinta, considerando la transferencia simultánea de calor y masa. El modelo busca predecir la evolución de la humedad y temperatura del material, determinar el tiempo necesario para alcanzar una humedad final del 10 % en base húmeda y estimar los requerimientos del secador.

De esta manera, el proyecto busca contribuir a la reducción del consumo energético, los costos y los impactos ambientales asociados al tratamiento de este residuo, promoviendo su valorización y la economía circular en la industria vitivinícola chilena.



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
