# Workshop 3 - Automatización
Juan Manuel Parrado y Juanita Sarmiento

El propósito de esta wiki es presentar un registro detallado del proceso llevado a cabo durante el taller, con el fin de automatizar de manera efectiva los niveles de los tanques que contienen líquidos químicos, siguiendo las pautas establecidas y reduciendo así el consumo de energía y el desperdicio de líquidos.
1. [Pasos iniciales](https://github.com/juanitasarco/Workshop-3/wiki/Home/_edit#pasos-iniciales)
2. [Diagrama Ladder](https://github.com/juanitasarco/Workshop-3/wiki/Home/_edit#diagrama-ladder)
3. [HMI en CoDeSys](https://github.com/juanitasarco/Workshop-3/wiki/Home/_edit#hmi-en-codesys)
4. [Solución en OpenPLC](https://github.com/juanitasarco/Workshop-3/wiki/Home/_edit#soluci%C3%B3n-en-openplc)
## Pasos iniciales
Para dar inicio al taller, se realizó un análisis de las entradas y salidas del sistema. Se identificaron tres entradas (B1, B2 y B3), correspondientes a sensores que indican, respectivamente, tanque vacío, nivel mínimo y exceso de líquido. Asimismo, se establecieron cinco salidas (H1, H2, H3, H4 y H5) que visualizan los estados de tanque vacío, nivel bajo, nivel alto, nivel correcto y error.

Para cada una de las salidas del sistema, se construyeron tablas de verdad que describen su comportamiento lógico. En el caso de la salida de error H5, fue necesario utilizar un mapa de Karnaugh para obtener una expresión lógica simplificada, lo cual permitió optimizar el diseño del circuito.

![Tablas de verdad](https://github.com/user-attachments/assets/b564b3dd-a3f3-4b02-ada2-01a7b89ae07b)


Basándose en las tablas de verdad y las simplificaciones realizadas, se procedió a diseñar el diagrama esquemático del sistema digital.

![Esquematico](https://github.com/user-attachments/assets/a92d7b28-4516-40e7-b81e-4bbe424e02a2)

## Diagrama Ladder
Con base en el diagrama esquemático previamente diseñado, se procedió a desarrollar el diagrama Ladder en el entorno de programación CoDeSys. Cada elemento del diagrama Ladder fue rotulado con las variables de entrada y salida definidas anteriormente.

![Ladder](https://github.com/user-attachments/assets/0fc79b56-ed1e-4591-a178-1ddaad841170)

## HMI en CoDeSys
Con la varibales previamente creadas para el diagrama Ladder fue posible reaizar el HMI para evidenciar de manera visual la simulación del proceso.

![HMI full](https://github.com/user-attachments/assets/08033093-707e-415c-a070-41d94b5883e1)

## Solución en OpenPLC
Para la creación de las variables en el programa OpenPLC fue necesario utilizar la [documentación](https://autonomylogic.com/docs/2-4-physical-addressing/) del programa de la dirección para los pines de entradas y salidas para un Arduino Mega.

![Variables OpenPLC](https://github.com/user-attachments/assets/04d57fd8-7d57-485b-89e6-76b6dc95e5e7)

Nuevamente se configuro el diagrama de Ladder para OpenPLC, con el cual se realizaría la validación con el equipo físico.

![Ladder OpenPLC](https://github.com/user-attachments/assets/92884073-89f8-438d-9a27-40551e44ede0)

La evidencia del montaje en físico se presenta mediante un video. Además, en la entrega de la tarea en Teams se encuentra en la carpeta comprimida.


