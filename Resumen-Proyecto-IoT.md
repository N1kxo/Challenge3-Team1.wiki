## Resumen general

En la región de Sabana Centro-Cundinamarca, las fuertes precipitaciones registradas en los últimos años han desencadenado graves deslizamientos de tierra que han afectado a comunidades enteras, causando daños en viviendas, bloqueos viales y la declaración de estados de calamidad pública. Solo en mayo de 2025, en municipios como Tabio y Cajicá, estos eventos dejaron más de 2.200 familias damnificadas y colapsos viales de gran impacto
. Esta realidad pone en evidencia la necesidad de contar con herramientas tecnológicas que permitan monitorear y detectar señales tempranas de inestabilidad en taludes, de manera que se puedan prevenir desastres y proteger vidas humanas.

El presente proyecto busca dar respuesta a este desafío mediante el desarrollo de un prototipo IoT funcional diseñado para la detección temprana de deslizamientos. El sistema integra sensores capaces de medir variables críticas como inclinación del terreno, vibración y humedad del suelo. A partir de la fusión lógica de al menos tres de estas señales, se genera una alerta válida y confiable, que es emitida “in situ” por medio de alarmas físicas y visualización local de datos, sin necesidad de depender de redes de comunicación externas.

La propuesta no solo se centra en el aspecto tecnológico, sino también en el impacto social y ambiental que tiene. Al brindar un mecanismo preventivo, se busca reducir el número de familias afectadas, mejorar la capacidad de reacción de las autoridades locales y promover la resiliencia de las comunidades asentadas en zonas de alto riesgo. Asimismo, este prototipo contribuye a fortalecer la cultura de prevención y a demostrar cómo la ingeniería puede convertirse en un aliado estratégico en la gestión de riesgos naturales.

En el proceso de desarrollo se abordan todas las etapas de diseño ingenieril: desde la identificación de restricciones técnicas, económicas y ambientales, hasta la implementación de la arquitectura hardware–software, la validación experimental del sistema y la documentación en formato wiki.

## Motivación

Diversas variables y condiciones como las fuertes precipitaciones que afectan interrumpidamente a regiones como la Sabana Centro-Cundinamarca han provocado en los ultimos años graves deslizamientos de tierra en taludes, con perdias humanas, daños en infraestructura vial, afectaciones economicas y sociales y demás. La magnitud de estos sucesos, sumados a la vulnerabilidad presente en las comunidades asesntadas en estas zonas, evidencian una necesidad clara de desarrollar soluciones tecnológicas que permitan detectar de forma temprana la inestabilidad en estos taludes y poder tener mecanismos de alerta oportuna.

La motivación de este proyecto radica en aportar a la prevencion de desastres a través de la integración de IoT con un enfoque de sostenibilidad y apoyo comunitario. Queremos ofrecer una posible solución adaptada al contexto local y condiciones de la región para minimiar riesgos y proteger vidas. Este reto se alinea con la responsabilidad ética y social que se señala en _Serna, E. (2021), Desarrollo e innovación en ingeniería_: “La profesión del ingeniero tiene una responsabilidad ética fundamental para ayudar en los movimientos locales, nacionales, regionales y globales hacia una sociedad más social y ecológicamente sostenible”.

## Justificación

La problemática de los deslizamientos en zonas de alta pendiente y fuertes precipiraciones es un desafóo social y ambiental. Estudios como el de _Arias (2012), Deslizamientos en taludes inducidos por altas precipitaciones en vías intermunicipales en Colombianos_, señalan lo siguiente:  “La principal causa de los deslizamientos es la alta precipitación (70.3%), seguida por el corte en la pata del talud”. La ausencia de sistemas de monitoreo continuo y alerta temprana limita la capacidad de reacción de las autoridades y comunidades.

Este proyecto se justifica en la necesidad de tener un sistema confiable que mida parámetros clave como inclinación, humedad, vibración y precipitación, combinando dichas señales para emitir alertas locales inmediatas sin dependender de redes de comunicación externas. La implementación de un prototipo IoT con estas características contibuye en fortalecer la gestión de riesgo y prevenir impactos negativos causados por deslizamientos.


## Estructura de la documentación

La presente documentación se encuentra organizada de manera estructurada para garantizar una mayor claridad y coherencia del desarrollo del proyecto. En primer lugar, se expone un resumen además de la motivación y la justificación, donde se enmarcan las razones técnicas y sociales que sustentan el trabajo. Posteriormente, se describe la solución propuesta, junto con las restricciones de diseño, los criterios de diseño y la arquitectura planteada, complementados con un desarrollo teórico modular y los correspondientes diagramas UML (caso de uso, actividades, secuencia y componentes) que facilitan la comprensión del sistema.

Más adelante, se presentan los estándares de diseño a nivel de hardware y software, considerando buenas prácticas en programación embebida (MISRA-C/MISC, Arduino/ESP32). A continuación, se detalla la implementación del código fuente y el flujo de funcionamiento del sistema.

La siguiente sección aborda la metodología de prueba aplicada, el protocolo de pruebas, la configuración experimental y la validación en simulador, los resultados obtenidos y su análisis. Además, se incluyen las conclusiones derivadas del proceso y un resumen general de los hallazgos.

Finalmente, se añaden los anexos y las referencias bibliográficas, con el propósito de complementar la información presentada y sustentar el desarrollo del proyecto.