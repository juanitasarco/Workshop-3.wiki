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
Para facilitar la programación y la comprensión del sistema, se optó por desarrollar el diagrama Ladder en el entorno CoDeSys. Esta herramienta visual permite representar de forma intuitiva la lógica de control mediante elementos gráficos similares a los circuitos eléctricos. Cada elemento del diagrama Ladder fue cuidadosamente rotulado con las variables de entrada y salida, lo que facilita la depuración y la modificación del programa. Además, CoDeSys ofrece una amplia gama de funciones y bibliotecas predefinidas que agilizan el desarrollo del proyecto.

![Ladder](https://github.com/user-attachments/assets/0fc79b56-ed1e-4591-a178-1ddaad841170)

## HMI en CoDeSys
Con las variables previamente creadas para el diagrama Ladder, se procedió a desarrollar la interfaz HMI. Esta interfaz permite una interacción más intuitiva con el sistema, visualizando de manera clara y concisa el estado de las variables del proceso.

![HMI full](https://github.com/user-attachments/assets/08033093-707e-415c-a070-41d94b5883e1)

## Solución en OpenPLC
Nuevamente se configuró el diagrama Ladder en OpenPLC, asegurando que la lógica de control implementada coincida exactamente con el diseño del sistema, fue necesario utilizar la [documentación](https://autonomylogic.com/docs/2-4-physical-addressing/) del programa de la dirección para los pines de entradas y salidas para un Arduino Mega. Esta etapa de configuración es crucial para garantizar un proceso de validación preciso y confiable con el equipo físico, minimizando el riesgo de errores y optimizando el tiempo de puesta en marcha.

![Variables OpenPLC si](https://github.com/user-attachments/assets/48ab51df-e69e-42d1-87a3-159e6effc711)


Nuevamente se configuro el diagrama de Ladder para OpenPLC, con el cual se realizaría la validación con el equipo físico.

![Ladder OpenPLC](https://github.com/user-attachments/assets/92884073-89f8-438d-9a27-40551e44ede0)

Para la implementación física del sistema, se asignaron los pines 24, 26 y 28 del Arduino Mega a las entradas digitales, y los pines 25, 27, 29, 31 y 33 a las salidas digitales. Esta asignación de pines se realizó de acuerdo con el diagrama de conexiones y el programa en OpenPLC, garantizando una correcta comunicación entre el hardware y el software.

![WhatsApp Image 2024-09-30 at 12 10 51 PM](https://github.com/user-attachments/assets/c6e5d631-489c-4a52-b9de-ac6530389ee0)

La evidencia del correcto funcionamiento del sistema se presenta a través de un video que muestra el montaje físico en operación. Este material visual permite comprobar de manera tangible la implementación de la lógica de control diseñada en OpenPLC y la correcta interacción con el hardware.


