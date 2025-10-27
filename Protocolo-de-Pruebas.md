# Protocolo de Pruebas del Sistema de Monitoreo (ESP32 + MPU6050 + Sensores de Humedad y Lluvia + LCD)

Este documento describe el proceso de pruebas del sistema de monitoreo basado en ESP32, que integra:

- Sensor inercial MPU6050 (acelerómetro y giroscopio)  
- Sensor de humedad de suelo HW-080  
- Sensor de lluvia MH-RD  
- Pantalla LCD 16x2  
- Sistema de alertas mediante LEDs y buzzer  
- Lógica de fusión de datos y multitarea con FreeRTOS  

El objetivo es validar el funcionamiento de cada módulo, la integración de los componentes y la respuesta del sistema frente a condiciones preventivas y de emergencia.

---

## Metodología de Prueba

El protocolo se diseñó con un enfoque incremental y modular, siguiendo buenas prácticas de ingeniería de software y sistemas embebidos:

- **Pruebas individuales por módulo**  
  Se validó cada sensor y actuador por separado con códigos mínimos de prueba antes de integrarlos al sistema principal.

- **Pruebas de integración**  
  Se fueron añadiendo sensores, actuadores y la lógica de fusión progresivamente. Se monitoreó consumo de memoria, tiempos de ejecución y estabilidad de las tareas FreeRTOS.

- **Pruebas en condiciones controladas**  
  Se simularon escenarios de humedad e inclinación de manera artificial, con recipientes con diferentes niveles de agua, transportador y vibraciones controladas.  

- **Validación de criterios de aceptación**  
  Los resultados se compararon contra los valores definidos en los umbrales de programación para alertas preventivas y de emergencia. Se documentaron coincidencias y discrepancias.

---

## Estándares de Diseño y Codificación

Se aplicaron los siguientes estándares:

- **MISRA-C para Arduino/C++**  
  Tipos de datos explícitos (uint8_t, int16_t, float), inicialización de variables y ausencia de conversiones implícitas.

- **Buenas prácticas en sistemas embebidos**  
  Nombres descriptivos, separación de constantes, variables y funciones, comentarios en bloques críticos, y temporización basada en millis() en lugar de delay prolongado.

- **Documentación IEEE 829 para pruebas**  
  Protocolos estructurados con objetivos, metodología, casos de prueba, resultados y conclusiones.

---

## Configuración Experimental

Para la implementación física se utilizó **ESP32 Devkit V1** con:

- MPU6050  
- Sensor de humedad HW-080  
- Sensor de lluvia MH-RD  
- LCD 16x2  
- LEDs indicadores y buzzer  

El código emplea FreeRTOS para multitarea:

- **sensorTask**: lectura periódica de MPU6050 y sensores de humedad/lluvia  
- **processingTask**: cálculo de promedio, fusión de señales y evaluación de alertas  
- **webTask**: servidor web embebido con dashboard, histórico y exportación CSV  

Se utilizaron buffers circulares, filtros complementarios para MPU6050 y mutex para proteger variables compartidas.

Los umbrales de alerta consideraron margen de error de los sensores para evitar falsas alarmas, y se definieron diferenciando condiciones preventivas y de emergencia.

---

## Resultados y Análisis

- Ángulo en reposo: error dentro de ±1°, consistente con especificaciones MPU6050.  
- Filtro complementario permite recuperación rápida tras vibraciones bruscas.  
- Sensor de humedad estable, con filtrado de ruido eléctrico.  
- Alertas preventivas se activan con humedad o inclinación moderada; emergencias solo cuando exceden significativamente los límites.  
- El sistema demostró robustez y confiabilidad en detección temprana de condiciones de riesgo.

---

## Autoevaluación Protocolo de Pruebas

El equipo validó sistemáticamente el sistema en hardware real:

- Pruebas unitarias e integración confirmaron la correcta operación de tareas FreeRTOS y lógica de fusión.  
- Filtro complementario mejoró estimación de ángulo y mitigó drift.  
- Umbrales diferenciados reforzaron la confiabilidad de alertas.  

Limitaciones detectadas:

- Vibraciones externas causaron falsas lecturas.  
- Necesidad de calibraciones más finas y técnicas de filtrado adicionales.  

Conclusión: el protocolo de pruebas demostró la viabilidad del sistema y permitió identificar áreas de mejora para aumentar confiabilidad en condiciones reales de emergencia.
