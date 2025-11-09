## Configuración Experimental

### Componentes Físicos y Lógicos

Para la implementación del sistema se utilizó un **microcontrolador ESP32 Devkit V1** conectado a los siguientes componentes:

* **Sensor de movimiento e inclinación MPU6050**
* **Sensor de humedad de suelo HW-080**
* **Sensor de lluvia MH-RD**
* **Pantalla LCD 16x2** para visualización de estados y alertas
* **LEDs indicadores** para alertas preventivas y de emergencia
* **Buzzer piezoeléctrico**

Por otro lado, se realizó una **Raspberry Pi** para la funcionalidad de un gateway IoT:

- Ejecución del broker Mosquitto para gestionar la comunicación MQTT.
- Almacenamiento local en SQLite.
- Reenvío de datos hacia la plataforma Ubidots mediante cliente MQTT.

Para poder tener una conexión en la nube, se utilizó la **plataforma Ubidots**
- Ubidots para almacenamiento remoto, visualización global, análisis histórico y gestión de alertas.
- Integración con módulo de IA para análisis predictivo.

### Arquitectura de Software

El código fue desarrollado en **Arduino IDE**, organizando la ejecución en **tres tareas principales mediante FreeRTOS**:

1. **sensorTask**: lectura periódica de sensores.
2. **processingTask**: cálculo de métricas, fusión de señales y evaluación de alertas.
3. **webTask**: sirve el **dashboard web local** con histórico de datos y exportación a CSV.
4. **mqttTask**: publicación de datos al gateway mediante protocolo MQTT.

Esta arquitectura multitarea permitió que la adquisición de datos críticos se realizara de manera continua, sin interferencias por la actualización de la interfaz web ni por la activación de alertas físicas.

Se utilizó un **filtro complementario** para la fusión de acelerómetro y giroscopio, mejorando la estimación de los ángulos de inclinación y reduciendo el drift. Las lecturas se almacenaron en **buffers circulares**, permitiendo calcular promedios y suavizar el ruido natural del MPU6050. La **calibración inicial** promedió múltiples muestras en reposo para compensar offsets de aceleración y rotación, aumentando la precisión de las mediciones.

Se definieron **umbrales diferenciados** para alertas preventivas y de emergencia considerando inclinación, movimiento, humedad y lluvia. La activación de las alertas se realizó de forma simultánea en la **pantalla LCD, el buzzer y los LEDs**, diferenciando claramente entre riesgo moderado y emergencia.

> El MPU6050 presenta un margen de error típico de ±0.05 g en acelerómetro y ±0.5°/s en giroscopio, mientras que el sensor de humedad puede presentar fluctuaciones por ruido eléctrico o temperatura; estas se mitigaron mediante promedios de lectura y temporización controlada.

La **Raspberry Pi** ejecutó:
- Servicio Mosquitto como broker local.
- Cliente MQTT de recepción de datos y almacenamiento en SQLite.

### Validación de comunicación de datos

Se validarón los tres niveles de comunicación del sistema:

1. **ESP32 → Gateway**: Comunicación MQTT local estable.
2. **Gateway → Ubidots**: Transmisión mediante MQTT validada con actualización en dashboards en tiempo real.
3. **Plataforma Cloud → IA**: Se probaron consultas a la API predictiva, generando alertas anticipadas con base en combinaciones de variables.

---

## Resultados y Análisis

El sistema logró **detectar de manera confiable condiciones anómalas** de inclinación, vibración, humedad y lluvia, cumpliendo con los objetivos de alerta temprana.

* **Error angular en reposo**: ±0.1°, consistente con las especificaciones del MPU6050.
* **Recuperación ante movimiento brusco**: ~150 ms gracias al filtro complementario.
* **Sensor de humedad**: lecturas estables entre 0 y 100%, con fluctuaciones de ±3–5% mitigadas mediante buffers circulares.

La **lógica de fusión ponderada** permitió activar alertas preventivas ante condiciones moderadas y alertas de emergencia únicamente cuando múltiples sensores excedían los límites críticos simultáneamente, confirmando la robustez del sistema frente a variaciones aisladas.

La **comuncación MQTT** se logró de manera correcta y eficiente demostrando gran estabilidad en el sistema y con confirmación de entrega QoS 1 para datos críticos.

Las variables se visualizaron correctamente, con una actualización considerablmente rápida. El tablero mostró concordancia con los datos registrados localmente.

El módulo de IA predictiva se implementó y funcionó correctamente dando recomendaciones coherentes con los patrones detectados, apoyando la anticipación de alertas.

**Limitaciones observadas:**

* Vibraciones externas prolongadas podrían generar falsas alertas preventivas.
* Sensibilidad del sensor de humedad a cambios bruscos de temperatura, afectando la precisión en ~5%.
* El módulo IA requiere calibración adicional para mejorar precisión en recomendaciones predictivas.

> La arquitectura multitarea y la lógica de fusión minimizaron significativamente los efectos de estas interferencias, evitando activaciones incorrectas de alertas de emergencia.

---

## Dashboard Web Local

El dashboard web se ejecuta en **webTask** y permite monitorear el sistema en tiempo real.

<img alt="image" src="https://github.com/user-attachments/assets/2ce909fd-f203-4544-8f85-0c593f38e665" />


*Nota: Dashboard web local mostrando estado del sistema, gráficos históricos y controles de usuario.*

* Los gráficos se actualizan automáticamente cada segundo.
* Botones permiten **interacción local** (silenciar buzzer, exportar CSV) sin afectar la ejecución de las tareas críticas.
* La separación de prioridades en FreeRTOS asegura que el **dashboard no bloquee** la adquisición de datos.

---

## Conclusión de la Configuración Experimental

El prototipo demostró **desempeño confiable y estable**, integrando sensores, procesamiento concurrente con FreeRTOS, dashboard web local, y la integración de IA y plaraforma IoT para monitoreo en tiempo real. La arquitectura demostró robustez, tolerancia a fallos y gran capacidad de respuesta, dejando un sistema sólido para la aleta temprana. La arquitectura modular permite futuras mejoras como:

* Filtros para fusión más precisa.
* Blindaje eléctrico para sensores de humedad.
* Optimización del consumo energético del ESP32 para prolongar autonomía.