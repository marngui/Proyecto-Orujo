
# Secado continuo de orujo de uva para su valorización en Chile

## Descripción general y relevancia sustentable

Chile es uno de los principales productores de vino y se estima que genera entre 130 y 280 mil toneladas de orujo de uva al año. Este residuo, compuesto por hollejos, semillas y restos de escobajo, presenta una humedad inicial de entre 60 y 74 % en base húmeda, lo que favorece su rápida degradación y puede provocar impactos ambientales si se acumula sin tratamiento.

Sin embargo, el orujo posee un importante potencial de valorización para la elaboración de harinas funcionales, aceite de pepita, extractos antioxidantes y biocombustibles. Para aprovecharlo, es necesario reducir su humedad mediante un proceso de secado eficiente que permita conservar sus compuestos de interés.

Por ello, este proyecto propone desarrollar un modelo matemático unidimensional y transiente del secado convectivo de orujo de uva en un secador continuo de cinta, considerando la transferencia simultánea de calor y masa. El modelo busca predecir la evolución de la humedad y temperatura del material, determinar el tiempo necesario para alcanzar una humedad final del 10 % en base húmeda y estimar los requerimientos del secador.

De esta manera, el proyecto busca contribuir a la reducción del consumo energético, los costos y los impactos ambientales asociados al tratamiento de este residuo, promoviendo su valorización y la economía circular en la industria vitivinícola chilena.


• Explicación del sistema físico modelado, con diagrama o esquema descriptivo.

## Sistema físico modelado

El sistema corresponde a un secador continuo de cinta, donde una capa uniforme de orujo de uva de 1,5 cm de espesor avanza sobre una cinta transportadora y se encuentra expuesta a una corriente de aire caliente que circula por encima del material.

Durante el proceso, el aire transfiere calor por convección hacia la superficie del orujo. En el interior de la capa, el calor se transporta por conducción y la humedad mediante difusión efectiva, siguiendo la ley de Fick. El agua se evapora únicamente en la superficie expuesta al aire, mientras que la cinta transportadora se considera impermeable y adiabática, por lo que no permite transferencia de masa ni calor a través de la base.

El modelo es unidimensional y transiente, considerando únicamente las variaciones de temperatura T(z,t) y humedad X(z,t) a través del espesor de la capa, en la dirección perpendicular a la cinta (z). La posición z = 0 corresponde a la base y z = L a la superficie expuesta al aire caliente.

Una porción de orujo avanza a velocidad constante v_c, de modo que su posición en el secador se expresa como x = v_c·t. El tiempo necesario para alcanzar la humedad objetivo corresponde al tiempo de residencia, utilizado posteriormente para dimensionar el secador.

### Esquema del sistema físico

```mermaid
flowchart TB
    A["Aire caliente: Tₐ, Y∞, velocidad u"]
    B["Superficie del orujo (z = L)"]
    C["Capa de orujo — L = 1,5 cm"]
    D["Cinta impermeable y adiabática (z = 0)"]
    E["Avance de la cinta: x = v_c · t"]

    A -->|"Convección de calor"| B
    B -->|"Conducción de calor y difusión interna de humedad"| C
    C --- D
    D --> E
    B -->|"Evaporación de agua"| F["Vapor de agua hacia el aire"]
```


• Descripción del método numérico utilizado en profundidad.

• Análisis de independencia de grilla que justifique la discretización utilizada.

• Instrucciones para ejecutar el código (dependencias, librerías, orden de ejecución).

• Indicar gráficos o tablas que resuman los perfiles obtenidos y sus implicancias
físicas.
