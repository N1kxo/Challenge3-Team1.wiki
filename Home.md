Bienvenido a la documentación del Proyecto Monitor IoT de Taludes, desarrollado en el marco del Challenge IoT 2025-2 de la Facultad de Ingeniería de la Universidad de La Sabana.

## Contexto del Reto
En 2025, en la región Sabana Centro-Cundinamarca, eventos recientes de fuertes precipitaciones han provocado deslizamientos de tierra que afectaron decenas de viviendas, vías y dejaron a más de 2,200 familias damnificadas. Ante esta situación, se hace indispensable un sistema de monitoreo y la detección temprana de inestabilidad en taludes para proteger vidas y minimizar daños.

El reto consistió en diseñar un sistema IoT funcional capaz de:

- Medir en tiempo real variables críticas: inclinación del talud, vibración, humedad del suelo y precipitación.
- Combinar estas señales mediante una lógica de fusión ponderada para generar alertas válidas.
- Emitir alertas locales inmediatas y mostrar información en un tablero web accesible a las autoridades locales dentro de la WLAN de la zona.
- Integrar tecnología de IA para fortalecer las capacidades de predicción, análisis y respuesta ante posibles desplazamientos.
- Transmitir datos desde un dispositivo IoT hacia un Gateway IoT mediante el protocolo MQTT, donde son almacenados y procesados localmente antes de ser enviados a la nube.
- Publicar la información en una plataforma IoT en la nube, accesible de forma local y remota desde cualquier parte de Colombia.

## Objetivo de la Wiki
Esta wiki documenta todo el proceso de desarrollo del prototipo funcional, incluyendo:

- Resumen general: motivación, justificación y estructura de la documentación.
- Solución propuesta: restricciones de diseño, arquitectura del sistema, criterios de diseño y diagramas UML.
- Implementación del código fuente: estructura, FreeRTOS, tareas concurrentes, lógica de fusión y dashboard web.
- Configuración experimental y resultados: pruebas de funcionamiento, análisis de datos y autoevaluación del protocolo de pruebas.
- Conclusiones y aprendizajes: retos enfrentados, mejoras futuras y reflexiones del equipo.
- Anexos: códigos, diagramas, datasheets y documentos de apoyo.

## Enlaces a las secciones principales de la Wiki
- [Home](https://github.com/N1kxo/Challenge3-Team1/wiki/Home)  
- [Anexos](https://github.com/N1kxo/Challenge3-Team1/wiki/Anexos)  
- [Conclusiones](https://github.com/N1kxo/Challenge3-Team1/wiki/Conclusiones)  
- [Protocolo de Pruebas](https://github.com/N1kxo/Challenge3-Team1/wiki/Protocolo-de-Pruebas)  
- [Resultados y Análisis](https://github.com/N1kxo/Challenge3-Team1/wiki/Resultados-y-Analisis)  
- [Resumen Proyecto IoT](https://github.com/N1kxo/Challenge3-Team1/wiki/Resumen-Proyecto-IoT)  
- [Solución Propuesta](https://github.com/N1kxo/Challenge3-Team1/wiki/Soluci%C3%B3n-Propuesta)

## Resumen del Sistema
El prototipo utiliza un ESP32 como controlador principal, integrado con:

- Sensores: MPU6050 para inclinación y vibración, sensores de humedad y lluvia.
- Actuadores: LEDs, buzzer y LCD para alertas locales.
- Servidor web embebido: dashboard con autenticación, histórico de datos y exportación CSV.
- Arquitectura multitarea (FreeRTOS): tres tareas principales para sensado, procesamiento y servicio web, con mutex para protección de variables compartidas y gestión eficiente de la concurrencia.
- Lógica de fusión: pondera señales de distintos sensores para generar alertas preventivas y de emergencia.
- Gateway IoT (Raspberry Pi): gestiona la comunicación MQTT, almacena los datos en SQLite, y retransmite la información hacia la plataforma IoT en la nube (Ubidots).
- Plataforma IoT en la nube: visualización global de datos, alertas y panel de control accesible para las autoridades.
- Módulo de Inteligencia Artificial: integración con una API predictiva (Gemini) para emitir alertas anticipadas y recomendaciones preventivas.

El sistema está diseñado para ser modular, escalable y autónomo, permitiendo monitoreo constante de taludes y facilitando la toma de decisiones rápidas por parte de las autoridades locales.

Navega por las secciones de la wiki utilizando los enlaces anteriores para profundizar en el desarrollo, implementación y validación del prototipo.

# Video Resumen

El siguiente video es un resumen de la funcionalidad del Dispositivo IoT

* [Enlace video Youtube](https://youtu.be/B4qilMqNtDo)

# Actas de reuniones

* [Acta_de_Reunion_3.pdf](https://github.com/N1kxo/Challenge3-Team1/blob/7ea1978c5547d65c9de88d0c8a52d96a7ed91765/Acta%20de%20Reuni%C3%B3n%20No3%20-%20Challenge%203.pdf)
* [Acta_de_Reunion_2.pdf](https://github.com/N1kxo/Challenge3-Team1/blob/7ea1978c5547d65c9de88d0c8a52d96a7ed91765/Acta%20de%20Reuni%C3%B3n%20No2%20-%20Challenge%203.pdf)
* [Acta_de_Reunion_1.pdf](https://github.com/N1kxo/Challenge3-Team1/blob/7ea1978c5547d65c9de88d0c8a52d96a7ed91765/Acta%20de%20Reuni%C3%B3n%20No1%20-%20Challenge%203.pdf)

# Declaración sobre el uso de herramientas de Inteligencia Artificial generativa

En cumplimiento de las directrices establecidas para la elaboración de la documentación del proyecto, el equipo declara que durante la redacción de esta wiki se emplearon herramientas de Inteligencia Artificial generativa exclusivamente como apoyo en la formulación, estructuración y mejora estilística de los textos.

El contenido técnico relacionado con la arquitectura del sistema, desarrollo de código, integración de sensores, diseño con FreeRTOS, comunicaciones MQTT, implementación del gateway local, modelo en la nube, metodología de pruebas y análisis de resultados fue concebido, desarrollado y validado directamente por los integrantes del equipo. Las herramientas de IA no intervinieron en la toma de decisiones técnicas ni en la construcción del sistema.

El uso de IA se limitó estrictamente a funciones de apoyo editorial, tales como:

- Reformulación de párrafos para mayor claridad,

- Verificación lingüística,

- Estandarización de la estructura documental,

- Asistencia en la redacción de secciones descriptivas no críticas.

El equipo asume plena responsabilidad por el contenido técnico, los resultados y las conclusiones presentadas, garantizando que la documentación refleja fielmente el trabajo realizado en el marco del Challenge IoT 2025-2.

# Referencias

> [1] Normas y estándares de cableado estructurado.

> [2] IEEE Std 1100, "Recommended Practice for Powering and Grounding Electronic Equipment," IEEE, 2005.  

> [3] L. Bohórquez, S. Martínez, and H. A. Gallego, "Diseño y construcción de un prototipo autónomo para la práctica experimental de laboratorios de física," *Scientia et Technica*, vol. 17, no. 52, pp. 155–164, 2012.  

> [4] IPC-2221, "Generic Standard on Printed Board Design," IPC, 2012.  

> [5] J. A. Lozano Ruiz, *Lineamientos de documentación de código para proyectos de software*, Universidad Distrital, 2022.  

> [6] D. Narváez-Narváez, "Deuda de la documentación en el desarrollo ágil de software," SciELO, 2023.  

> [7] ISO/IEC/IEEE 24765:2017, *Systems and software engineering — Vocabulary*, ISO/IEC/IEEE, 2017.  

> [8] IEEE 829, "Standard for Software Test Documentation," IEEE, 2008.  

> [9] G. Galeano, *Programación de sistemas embebidos en C*.  

> [10] B. A. Torres, "Deslizamientos en taludes inducidos por altas precipitaciones en vías intermunicipales en Colombia," 2012. [Online]. Available: Recuperado de 198441822.  

> [11] T. P. Gosteva and M. A. G. Moreno, "Análisis de variables físicas relacionadas con taludes de tierra," *Desarrollo e Innovación en Ingeniería*, no. 109, 2021.  

> [12] E. Serna, *Desarrollo e innovación en ingeniería*, Antioquia: Instituto Antioqueño de Investigación, 2021.

> [13] D. Sanan, L. Yang, Y. Zhao, Z. Xing y M. Hinchey, "Verifying FreeRTOS' Cyclic Doubly Linked List Implementation: From Abstract Specification to Machine Code," Proceedings of the 2015 20th International Conference on Engineering of Complex Computer Systems (ICECCS), Gold Coast, Australia, 2015, pp. 120–129, doi: 10.1109/ICECCS.2015.23.

> [14] Random Nerd Tutorials, "ESP32 with FreeRTOS (Arduino IDE) – Getting Started: Create Tasks," Random Nerd Tutorials. accedido el 27 de septiembre de 2025.

> [15] FreeRTOS. (2024). *FreeRTOS Quick Start Guide*.

> [16] Espressif Systems. (2024). ESP-IDF Programming Guide.

> [17] InvenSense. (2013). MPU-6000 and MPU-6050 Product Specification (Revision 3.4).

> [18] OASIS. (2019). MQTT Version 5.0: OASIS Standard.

> [19] Sabatini, A. M. (2006). Quaternion-based extended Kalman filter for determining orientation by inertial and magnetic sensing. IEEE Transactions on Biomedical Engineering, 53(7), 1346–1356.

> [20] Google AI Developers. (2025) Gemini API Reference, Google.


