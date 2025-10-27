# Aprendizajes y Reflexiones

Este proyecto permitió comprender la complejidad de diseñar sistemas IoT para monitoreo de taludes. Se aprendió que los sensores por sí solos no garantizan información confiable; es fundamental integrarlos correctamente, sincronizar sus lecturas y gestionar los datos en tiempo real. Cada sensor tiene limitaciones, y su lectura aislada puede ser insuficiente para decisiones críticas.

El uso de FreeRTOS en el ESP32 resultó clave para ejecutar tareas concurrentes. Se organizaron tres tareas principales: adquisición de sensores, procesamiento y fusión de señales, y servidor web local para el dashboard y exportación de datos. Esta arquitectura permitió lecturas continuas y alertas confiables, sin que la interfaz web afectara la operación crítica.

El manejo de mutex aseguró que variables compartidas como humedad, lluvia y ángulos no se corrompieran. Los buffers circulares y el filtro complementario del MPU6050 mejoraron la estabilidad de los datos, reduciendo falsas alarmas. La fusión ponderada de señales y un mecanismo de override permitieron activar alertas de emergencia solo cuando era necesario, reforzando la robustez del sistema.

El dashboard local demostró la importancia de mostrar datos en tiempo real y consultar históricos sin interferir con las tareas críticas. La calibración inicial de sensores y la definición de umbrales adecuados fueron esenciales para mejorar la precisión y evitar alertas incorrectas.

En conjunto, la experiencia mostró que un sistema IoT confiable depende de la integración cuidadosa de hardware, software y conectividad, priorizando precisión, concurrencia y robustez ante variaciones externas.
