# Protocolo de Pruebas del Sistema IoT de Monitoreo y Predicción (ESP32 + MPU6050 + Sensores + Raspberry Pi + MQTT + Ubidots + IA)

Este documento describe el proceso de pruebas del sistema IoT basado en ESP32 y Raspberry Pi, que integra:

- Sensor inercial MPU6050 (acelerómetro y giroscopio)  
- Sensor de humedad de suelo HW-080  
- Sensor de lluvia MH-RD  
- Pantalla LCD 16x2  
- Sistema de alertas mediante LEDs y buzzer  
- Lógica de fusión de datos y multitarea con FreeRTOS 
- Comunicación MQTT
- Almacenamiento local
- Visualizción web y plataforma IoT en la nube

El objetivo es validar el funcionamiento de cada módulo, la integración de los componentes y la respuesta del sistema frente a condiciones preventivas y de emergencia.

---

## Objetivo del Protocolo
Validar lo siguiente:
- La correcta lectura, procesamiento y envío de datos de sensores.
- La comunicación estable entre dispositivo IoT, gateway local y plataforma cloud mediante MQTT.
- La integridad del flujo de datos, la confiabilidad de las alertas y la capacidad del sistema para operar correctamente.
- La interacción de todos los módulos bajo condiciones controladas y su respuesta frente a eventos críticos.

---

## Metodología de Prueba

El protocolo se diseñó con un enfoque incremental y modular, siguiendo buenas prácticas de ingeniería de software y sistemas embebidos y validación de sistemas IoT:

- **Pruebas individuales por módulo** 
 
  Se validó el funcionamiento de cada sensor y actuador por separado con códigos mínimos de prueba antes de integrarlos al sistema principal midiendo valores de inclinación, vibración, humedad y lluvia.

- **Pruebas de integración**  

  Se fueron añadiendo sensores, actuadores y la lógica de fusión progresivamente. Se monitoreó consumo de memoria, tiempos de ejecución y estabilidad de las tareas FreeRTOS.

- **Pruebas en condiciones controladas** 
 
  Se simularon escenarios de humedad e inclinación de manera artificial, con recipientes con diferentes niveles de agua, transportador y vibraciones controladas.  

- **Validación de criterios de aceptación**  

  Los resultados se compararon contra los valores definidos en los umbrales de programación para alertas preventivas y de emergencia. Se documentaron coincidencias y discrepancias.

- **Pruebas de comunicación MQTT**

  Se configuró el broker Mosquitto, se emplearon mensajes de prueba entre el ESP32 y el gateway para verificar la publicación y suscripción con ayuda adicional de logs para monitorear posibles errores.
  
- **Pruebas en entorno simulado (sin Raspberry Pi física)**

  Se creó un entorno simulado que replicara la funcionalidad de la Raspberry Pi ejecutando Mosquitto y SQLite en un computador, permitiendo validar el flujo MQTT completo.

- **Prueba de Ubidots**

  Se conectó el gateway a la plataforma Ubidtos verificando la correcta transmisión de las variables con distintos ensayos independientes de conexión antes de la integración final.

---

## Estándares de Diseño y Codificación

Se aplicaron los siguientes estándares:

- **MISRA-C para Arduino/C++**  
  Tipos de datos explícitos (uint8_t, int16_t, float), inicialización de variables y ausencia de conversiones implícitas.

- **Buenas prácticas en sistemas embebidos**  
  Nombres descriptivos, separación de constantes, variables y funciones, comentarios en bloques críticos, y temporización basada en millis() en lugar de delay prolongado.

- **Buenas prácticas en FreeRTOS**  
  Modularidad, protección de variables compartidas mediante mutex y manejo de interrupciones.

- **Documentación IEEE 829 para pruebas**  
  Protocolos estructurados con objetivos, metodología, casos de prueba, resultados y conclusiones.

---

## Configuración Experimental

Para la implementación física se utilizó:

- ESP32 Devkit V1
- Raspberri Pi
- Sensores: MPU6050, HW-080, MH-RD
- Actuadores: LCD 16x2, Buzzer, LEDs

El código emplea FreeRTOS para multitarea:

- **sensorTask**: lectura periódica de MPU6050 y sensores de humedad/lluvia  
- **processingTask**: cálculo de promedio, fusión de señales y evaluación de alertas  
- **webTask**: servidor web embebido con dashboard, histórico y exportación CSV  

Se utilizaron buffers circulares, filtros complementarios para MPU6050 y mutex para proteger variables compartidas.

Los umbrales de alerta consideraron margen de error de los sensores para evitar falsas alarmas, y se definieron diferenciando condiciones preventivas y de emergencia.

El sistema tiene como componente un gateway con la Raspberry Pi con mosquitto broker, script Python de almacenamiento SQLite, cliente MQTT para retransmisión a Ubidots.

---

## Resultados y Análisis

- Ángulo en reposo: error dentro de ±1°, consistente con especificaciones MPU6050.  
- Filtro complementario permite recuperación rápida tras vibraciones bruscas.  
- Sensor de humedad estable, con filtrado de ruido eléctrico.  
- Alertas preventivas se activan con humedad o inclinación moderada; emergencias solo cuando exceden significativamente los límites. 
- Publicación/suscripción confirmada entre los tres niveles (dispositivo ↔ gateway ↔ nube)
- Ubidots reflejó correctamente las variables y alertas generadas localmente, incluyendo estados de emergencia.
- El sistema demostró robustez y confiabilidad en detección temprana de condiciones de riesgo.

---

## Autoevaluación Protocolo de Pruebas

El equipo validó sistemáticamente el sistema en hardware real:

- Pruebas unitarias e integración confirmaron la correcta operación de tareas FreeRTOS y lógica de fusión.  
- Filtro complementario mejoró estimación de ángulo y mitigó drift.  
- Umbrales diferenciados reforzaron la confiabilidad de alertas.
- Las pruebas modulares, entornos simulados y la implementación de logs permitieron un proceso continuo y con detección de errores tempranos.
- Se logró correctamente la sincronización entre dispositivo, gateway y la nube.

Limitaciones detectadas:

- Vibraciones externas causaron falsas lecturas.  
- Necesidad de calibraciones más finas y técnicas de filtrado adicionales.  

Conclusión:
El protocolo de pruebas demostró una fiabilidad y viabilidad completa del sistema IoT, desde el sensado físico hasta la visualización de las variables en la nube, bajo condiciones simuladas y reales de emergencia. 

