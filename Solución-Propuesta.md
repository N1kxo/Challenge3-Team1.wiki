# Restricciones de diseño

Técnicas:
- El sistema debe operar en tiempo real con una tasa de muestreo estable (≤1 Hz) para evitar sobrecarga en la comunicación MQTT.
- El ESP32 debe ejecutar tareas concurrentes bajo **FreeRTOS**, garantizando una lectura sincrónica de sensores y control del buzzer.
- El gateway en Raspberry Pi debe mantener una conexión estable con el broker local Mosquitto y el servicio Ubidots sin pérdida de paquetes.
- El almacenamiento de datos debe realizarse en una base SQLite local con respaldo periódico.
- Las claves privadas de la API Gemini deben manejarse únicamente mediante variables de entorno, evitando cualquier exposición en el firmware o repositorio.

Económicas:
- Se prioriza el uso de hardware accesible: **ESP32 DevKit V1** y **Raspberry Pi 4**.
- Todos los servicios utilizados son gratuitos o de código abierto (Mosquitto, SQLite, Paho MQTT, Ubidots con plan educativo, Gemini API gratuita).

Regulatorias:
- Cumplimiento de normativas de bajo voltaje (&lt;5V DC) y compatibilidad electromagnética básica para entornos de laboratorio.
- La comunicación inalámbrica cumple con la banda ISM 2.4 GHz (Wi-Fi).

De espacio:
- El montaje físico del sistema se limita a una base de laboratorio de 20x15 cm.
- La Raspberry Pi debe permanecer fija como gateway principal; el ESP32 puede ubicarse en campo.

Escalabilidad
- El sistema permite agregar nuevos nodos ESP32 sin modificar la arquitectura general.
- El almacenamiento SQLite puede migrarse a un sistema remoto (MySQL o Firebase) sin cambios en la lógica del suscriptor.

Temporales
- El sistema debe registrar y transmitir datos en intervalos menores a 5 s.
- La latencia máxima permitida entre detección local y actualización en Ubidots es de 5 s.

---

# Arquitectura propuesta

Descripción general

El sistema IoT propuesto se compone de dos niveles:

1. **Sistema Local (Nodo ESP32):** Realiza la adquisición de datos en tiempo real, ejecuta la fusión sensorial, evalúa el nivel de alerta y activa alarmas locales.
2. **Sistema Global (Gateway Raspberry Pi):** Centraliza la información mediante un broker MQTT local, almacena los datos en una base SQLite, sincroniza con Ubidots y consulta una IA para estimar la probabilidad de deslizamiento.

> ```Sensores (ESP32) → MQTT local → Raspberry Pi (Mosquitto) → Base de Datos SQLite → Forwarder MQTT → Ubidots Cloud ↔ Control remoto del buzzer```

El sistema permite la comunicación bidireccional entre Ubidots y los nodos locales a través del Raspberry Pi, funcionando como gateway MQTT.

### Diagrama de bloques

> <img alt="Diagrama de Bloques" src="https://github.com/user-attachments/assets/01833848-52d2-4d04-b129-33c4f8ff82e9" />


---

# Desarrollo teórico modular

El sistema IoT diseñado se divide en dos grandes niveles:
el nodo local (ESP32) y el sistema global (Raspberry Pi + Ubidots + IA).
Esta separación permite escalabilidad, resiliencia y mantenimiento modular del sistema.

Mientras el ESP32 se encarga de la sensórica, lógica de fusión y alarmas locales,
la Raspberry Pi asume el papel de gateway inteligente, procesando información, almacenándola, supervisando el sistema y manejando la comunicación con la nube y la IA.

---

# Criterios de diseño

| Criterio                  | Cómo lo cumple la arquitectura                                  |
| ------------------------- | --------------------------------------------------------------- |
| **Robustez**              | Mensajería MQTT persistente + SQLite + supervisión de procesos. |
| **Seguridad eléctrica**   | Todos los módulos operan en bajo voltaje (≤5 V), lo cual reduce riesgos eléctricos y cumple con normativas de laboratorio académico.    |
| **Escalabilidad**         | Agregar nodos no implica reconfigurar el sistema global.        |
| **Tolerancia a fallos**   | El sistema sigue funcionando incluso sin internet.              |
| **Visibilidad y control** | Dashboard en Ubidots + auditoría local + comandos remotos.      |

---

# Limitaciones del Sistema

Aunque el diseño cumple con los requisitos del reto, se identifican las siguientes limitaciones:

- La comunicación Wi-Fi puede degradarse en zonas rurales con interferencia o poca cobertura.
- El MPU6050 no es un sensor industrial; variaciones térmicas pueden introducir ruido adicional.
- La Raspberry Pi depende de una SD card, sensible a corrupción si hay apagados bruscos.
- El modelo de IA no utiliza datos sensóricos en tiempo real, sino contexto climático general.
- El sistema no implementa aún cifrado TLS en MQTT local (sí en Ubidots), lo cual será considerado para una futura versión.

---

# Seguridad del Sistema

- La API Key de Gemini se almacena únicamente en variables de entorno.
- El broker local opera en red cerrada, accesible solo en LAN.
- Los comandos remotos (`buzzer_override`) se validan mediante whitelisting.
- No se almacena ninguna clave dentro del firmware del ESP32.
- La comunicación con la nube Ubidots utiliza TLS con token de acceso.

---

# Diagramas UML

## Diagrama de casos de uso

> <img alt="Diagrama de casos de uso" src="https://github.com/user-attachments/assets/5e4d787e-7d88-4df5-ae84-a2725c6e9028" />


## Diagrama de Actividades

> <img alt="Diagrama de Actividades" src="https://github.com/user-attachments/assets/d74c7de6-cf2e-4546-8ced-add6516085d5" />


## Diagrama de secuencia (flujo de comunicación MQTT)

> <img alt="Diagrama de Secuencia" src="https://github.com/user-attachments/assets/baeebc67-b826-49aa-b842-0c7aa64e50b0" />


## Diagrama de componentes

> <img alt="Diagrama de Componentes" src="https://github.com/user-attachments/assets/66e9be38-6a94-4854-a156-8966b5432203" />

---

# Estándares de Diseño

Los siguientes estándares fueron definidos para garantizar que el ecosistema IoT fuese robusto, escalable y alineado con buenas prácticas de ingeniería

---

## Estándares de Diseño de Hardware

### **Alimentación y Niveles Lógicos**
- **Voltajes manejados:**
  - Microcontrolador ESP32: **3.3 V** (lógica y alimentación).
  - Sensores externos: **3.3 V – 5 V**, usando conversión si el sensor no es tolerante.
- **Estabilidad eléctrica:**
  - Ruido permitido en línea: **±50 mV**.
  - Desacoplamiento recomendado:
    - 100 nF en cada sensor/módulo.
    - 10 µF cerca del microcontrolador.
- **Protección eléctrica:**
  - Resistencias serie (220–330 Ω) en señales digitales críticas.
  - Pull-up (4.7 kΩ) para líneas I²C.

### **Comunicación Inalámbrica**
- **Estándar:** IEEE 802.11 b/g/n - 2.4 GHz.
- **Modo operativo:** Station.
- **Potencia máxima TX:** 20 dBm.
- **Latencia objetivo:** 3–10 ms en red local.
- **Reconexión automática:** cada 2 segundos ante pérdida de Wi-Fi.

### **Topología Física del Ecosistema IoT**
- **Nodo Sensor (ESP32):**
  - Sensado, preprocesamiento, fusión local, control inmediato.
- **Nodo Hub (Raspberry Pi):**
  - Procesamiento secundario, persistencia en BD, comunicación cloud.
- **Nube (Ubidots):**
  - Visualización, almacenamiento extendido, control remoto.

### **Sensores y Actuadores Integrados**
- **Sensor de movimiento/inclinación:** MPU6050 (I²C @ 400 kHz).
- **Sensor de humedad/lluvia:** entrada digital + comparador analógico.
- **Actuadores:**
  - Buzzer activo 3.3 V.
  - LED indicador.
- **Frecuencia de muestreo objetivo:** 10 Hz (100 ms por ciclo). La elección de 10 Hz garantiza captura suficiente para análisis dinámico sin sobrecargar el bus I²C ni el subsistema de procesamiento.



### **Confiabilidad y Robustez**
- Manejo de fallos: reintento de comunicación local y cloud.
- Tiempos de respuesta máximos:
  - Fusión → 20 ms.
  - Publicación MQTT → 5 ms.
- Diseño con tolerancia al ruido en mediciones del MPU6050.

---

## Estándares de Diseño de Software

### **Lenguajes y Herramientas**
- **Microcontrolador:** C++17 (Arduino Core for ESP32).
- **Sistema Global:** Python 3.11.
- **Librerías clave:**
  - `paho.mqtt.client`
  - `sqlite3`
  - `requests`
  - `json`
  - `airesponse`
  - `threading`
  - `datetime`
  - `database`
  - `tabulate`

### **Arquitectura de Software Multicapa**
- **Capa de Adquisición:** Lectura de sensores vía I²C y GPIO.
- **Capa de Procesamiento:** Filtrado, normalización, fusión y cálculo de alertas.
- **Capa de Comunicación:** Publicación MQTT y recepción de comandos cloud.
- **Capa de Persistencia:** Base SQLite con registros históricos.
- **Capa de Control:** Procesamiento de comandos remotos (buzzer_override).

## **Estándares de Concurrencia (FreeRTOS – ESP32)**
- **Sistema operativo:** FreeRTOS 10.4.3.
- **Distribución de tareas:**
  - `sensorTask` → Core 1  
  - `fusionTask` → Core 1  
  - `mqttTask` → Core 0  
  - `watchdogTask` → Core 0
- **Protección de memoria compartida:** mutex global para variables críticas.
- **Timers:** software timers cada 100 ms.
- **Garantía de tiempo real:** prioridad mayor para fusión y MQTT.

---

## Estándares de Comunicación IoT

### **Protocolo MQTT**
- **Versión:** MQTT v3.1.1.
- **Capas relevantes:** TCP/IP sobre Wi-Fi.
- **Calidad de servicio (QoS):**
  - **QoS 0:** telemetría frecuente (ESP32 → Raspberry).
  - **QoS 1:** controles críticos (Ubidots → ESP32).
- **Estructura del topic:**
  - Local: `localinfo` / `localcontrol/{device_id}`
  - Cloud: `/v1.6/devices/{device_label}`
- **Formato de datos:** JSON validado.

### **Manejo de Fallos**
- Reconexión automática a broker local y cloud.
- Buffer temporal si no hay conexión.
- Publicación a nube solo cuando hay confirmación de conexión.

---

## Estándares de Base de Datos

### **SQLite3 – Raspberry Pi**
- **Motor local:** sin servidor, rápido y embebido.
- **Tabla principal:** `sensor_readings`.
- **Formato de timestamp:** ISO 8601 (compatible con Ubidots).
- **Tiempo objetivo de escritura:** <5 ms por registro.
- **Integridad:** autoincrement en primary key, validación previa de tipos.

---

## Estándares de Integración con la Nube

### **Ubidots Industrial API**
- **Protocolo:** MQTT seguro con Token Authentication.
- **Latencia estimada:** 50–150 ms.
- **Variables publicadas:**
  - `humedad`, `lluvia`, `inclinacion`, `vibracion`, `fusion`, `alert_level`
- **Variables de control remoto:**
  - `buzzer_override`

---

## Estándares de Inteligencia Artificial

### **Google Gemini API**
- **Modelo:** Gemini 2.5 Flash.
- **Formato de entrada:** instrucción textual + restricciones numéricas.
- **Formato de salida:** JSON (float).
- **Seguridad:**
  - Comunicación sobre HTTPS.
  - Token guardado en variable de entorno (no dentro del firmware).
- **Uso:** estimación del riesgo climatológico complementario al monitoreo físico.

---

# Implementación del código fuente

# **Sistema Local – ESP32**

## Arquitectura general del firmware

El firmware del ESP32 está construido sobre una arquitectura concurrente basada en FreeRTOS, lo que permite la ejecución de tareas determinísticas, temporización precisa y sincronización segura mediante primitivas del kernel en múltiples núcleos (FreeRTOS.org, 2024). El objetivo es asegurar estabilidad bajo carga y desacoplar sensado, procesamiento, comunicaciones y visualización local.

Distribución de tareas:

| Tarea          | Rol principal                                                   | Core   | Prioridad |
|----------------|------------------------------------------------------------------|--------|-----------|
| sensorTask     | Adquisición periódica de sensores (MPU6050, humedad, lluvia)     | Core 1 | 3         |
| processingTask | Fusión sensorial, lógica de alerta, actuadores y LCD             | Core 1 | 2         |
| webTask        | Servidor web + endpoints JSON                                    | Core 0 | 1         |
| mqttTask       | Publicación MQTT + recepción de comandos                         | Core 0 | 2         |

---

## Conexión WiFi y MQTT

El ESP32 opera dentro de una red WiFi de 2.4 GHz, funcionando como nodo IoT y comunicándose con la Raspberry Pi mediante el protocolo MQTT. Este protocolo es un estándar ampliamente adoptado en sistemas IoT debido a su ligereza, confiabilidad y estructura basada en tópicos (OASIS, 2019).

Tópicos MQTT usados

- Publicación: `localinfo/ESP32_001`
- Comandos desde la Pi: `localcontrol/ESP32_001`

Mecanismo de reconexión automática:

```cpp
mqttClient.setServer(MQTT_BROKER_IP, MQTT_PORT);
mqttClient.setCallback(mqttCallback);

if (!mqttClient.connected()) reconnectMQTT();
mqttClient.loop();
```
Formato estándar IEEE–JSON utilizado para control:

```json
{
  "device_id": "ESP32_001",
  "buzzer_enabled": false
}
```
Esto garantiza interoperabilidad y compatibilidad con sistemas distribuidos IoT.

---

## Lectura de sensores (`sensorTask` – 10 Hz)

La tarea `sensorTask` opera a 10 Hz mediante `vTaskDelayUntil()`, asegurando un periodo exacto sin jitter y cumpliendo con los lineamientos de diseño de sistemas embebidos basados en FreeRTOS.

### MPU6050 – Inclinación y vibración

El MPU6050 incorpora un acelerómetro y un giróscopo de 6 ejes. Su operación y filtrado se fundamenta en la documentación oficial del dispositivo (InvenSense, 2013).

El sistema implementa:

* Calibración inicial basada en 500 muestras
* Normalización del acelerómetro
* Integración del giroscopio
* Filtro complementario, cuya fundamentación se soporta en técnicas de fusión de sensores para orientación (Sabatini, 2006).
* Buffer circular de 10 muestras para suavizado.

```cpp
angleX = ALPHA * angleX + (1 - ALPHA) * accAngleX;
angleY = ALPHA * angleY + (1 - ALPHA) * accAngleY;
bufferX[indice] = angleX;
bufferY[indice] = angleY;
```

### Humedad del suelo

Sensor analógico mapeado a un rango de 0–100 % con compensación básica de ruido.

### Lluvia

Sensor analógico basado en conductividad superficial.

### Protección mediante mutex

```cpp
portENTER_CRITICAL(&mux);
// actualización de datos
portEXIT_CRITICAL(&mux);
```

Esto garantiza coherencia al compartir datos con `processingTask`.

## Fusión sensorial y lógica de riesgo (`processingTask` – 1 Hz)

La tarea `processingTask` realiza el cálculo del puntaje de riesgo mediante la normalización de variables y una fusión ponderada.

### Cálculo de vibración:

```cpp
mov_metric = fabs(a_total - 1.0f);
```

### Determinación de inclinación compuesta

```cpp
angleTheta = sqrt(angleX * angleX + angleY * angleY);
```

### Normalización de variables

Cada variable sensorial se transforma a una escala normalizada entre 0 y 1.

### Fusión ponderada

```cpp
fusedScore = 
   0.40 * norm_mov +
   0.25 * norm_incl +
   0.20 * norm_hum +
   0.15 * norm_llu;
```

### Reglas de decisión

_Nivel Preventivo_

- `fusedScore > 0.35`

_Nivel de Emergencia_

- `fusedScore > 0.75`
- O bien: si dos o más sensores superan umbrales críticos → emergencia inmediata

Esto demostrando el uso de fusión multisensor bien robusta para el sistema.

### Control de actuadores

| Estado      | LED rojo   | LED verde | Buzzer         |
|-------------|------------|-----------|----------------|
| Normal      | Apagado          | Encendido         | Apagado              |
| Preventiva  | Parpadeante   | Apagado         | Beeps cada 2s  |
| Emergencia  | Encendido          | Apagado         | Activación Total    |

La pantalla LCD se actualiza cada 800 ms para evitar parpadeo perceptible.

## Servidor web local (`webTask`)

El ESP32 implementa un servidor HTTP basado en la API de Espressif (Espressif Systems, 2024), permitiendo control local autenticado.

```txt
usuario: admin  
contraseña: 1234
```

Endpoints Implementados

| Ruta       | Función                                              |
|------------|------------------------------------------------------|
| /          | Dashboard HTML                                       |
| /status    | JSON con todos los datos                             |
| /silence   | Silenciar alarma local + enviar comando al Pi        |
| /download  | Exportar CSV del histórico                           |

El dashboard permite monitoreo en tiempo real, gestión de alertas y exportación de datos sin necesidad de conexión a internet.

## Interfaz LCD

Muestra estados operativos cada 800 ms:

- *Emergencia*

```txt
EMERGENCIA
Evacuar zona
```

- *Preventiva*

```txt
Preventiva
Punt: 0.52
```

- *Normal*

```txt
Hum:35% Llu:20%
Ang: 7° Vib:0.05g
```

Optimizada para lectura rápida en campo.

## Publicación MQTT (`mqttTask` – 1 Hz)

El nodo publica periódicamente:

```json
{
  "device_id":"ESP32_001",
  "humedad": 35,
  "lluvia": 18,
  "inclinacion": 7,
  "vibracion": 0.05,
  "fusion": 0.52,
  "alert_level": "Preventiva",
  "buzzer_enabled": false,
  "buzzer_active": false
}
```
La Raspberry Pi recibe este paquete, lo almacena y lo reenvía a servicios externos como Ubidots.

## Concurrencia, sincronización y estabilidad

Implementación basada en FreeRTOS con:

* Tareas paralelas
* Uso de portMUX_TYPE para sincronización en secciones críticas
* Buffers circulares para filtrado temporal
* Temporización precisa mediante `vTaskDelayUntil()`
* División de responsabilidades por núcleo (sensado/procesamiento en Core 1, comunicaciones/web en Core 0)

**Resultados obtenidos**

* Ausencia de condiciones de carrera
* Ausencia de bloqueos
* Procesamiento determinístico
* Estabilidad incluso durante carga intensa del servidor web

## Histórico interno + exportación CSV

El dispositivo almacena ~120 muestras (≈2 minutos), permitiendo descargar un archivo CSV, esto incluyendo:

- Humedad
- Lluvia
- Vibración
- Ángulos
- Puntaje de Fusión
- Estados preventivo/emergencia
- Timestamps relativos

**Descarga del registro**

> `http://IP-ESP32/download`

Este archivo puede emplearse para análisis de comportamiento del talud sin necesidad de conexión a internet.

## Módulo de alarmas

Estados soportados:

**Emergencia**

- LED rojo fijo
- Buzzer continuo
- LCD: aviso de evacuación

**Preventiva**

- LED rojo parpadeante
- Buzzer intermitente

**Normal**

- LED verde
- Buzzer OFF

El buzzer puede ser silenciado manualmente desde el dashboard o controlado remotamente por la Raspberry Pi mediante MQTT.

## Conclusión del firmware local

El ESP32 opera como un subsistema IoT autónomo, combinando FreeRTOS, fusión multisensor, comunicaciones MQTT y una interfaz web propia. Esto le permite operar con estabilidad determinística, robustez ante fallos y capacidad de diagnóstico local sin dependencias externas.

Esta implementación cumple con los requisitos de diseño rural, operación autónoma y fiabilidad en escenarios de prevención de deslizamientos.

---
## **Sistema Global – Raspberry Pi y Ubidots**

El sistema global funciona como un hub central de comunicaciones, almacenamiento y predicción. La Raspberry Pi es el punto que conecta todos los nodos IoT del campo con servicios externos como Ubidots y Gemini, asegurando continuidad operativa independientemente de la disponibilidad de internet.

Su diseño se basa en los principios de tolerancia a fallos, independencia de la nube y modularidad de procesos.

---

## Arquitectura General del Sistema Global

La Raspberry Pi ejecuta tres componentes principales:

| Componente                  | Descripción                                                      | Archivo                    |
|----------------------------|------------------------------------------------------------------|----------------------------|
| Broker MQTT Local          | Recibe datos del ESP32 y distribuye mensajes en la red local     | `mosquitto.conf`           |
| Subsistema de Ingesta Local| Suscriptor MQTT que almacena datos en SQLite                     | `local_mqtt_subscriber.py` |
| Módulo de sincronización   | Publica datos a Ubidots y recibe comandos remotos                | `ubidots_forwarder.py`     |
| Módulo de IA               | Usa Gemini para generar un pronóstico de condiciones de riesgo   | `airesponse.py`            |

Además, el proceso maestro (main.py) actúa como orquestador, iniciando y supervisando cada componente sin permitir fallos silenciosos.

| Controlador general     | Función                                     | Archivo   |
| ----------------------- | ------------------------------------------- | --------- |
| Sistema de Orquestación | Inicia, monitorea y detiene cada subsistema | `main.py` |

---

## Flujo Global del Sistema

El recorrido completo desde la sensórica hasta la nube es el siguiente:

**ESP32 → Broker MQTT → Subsistema de Ingesta → SQLite → Forwarder → Ubidots → (comandos) → ESP32**

La Raspberry Pi garantiza que:

* Si **no hay internet**, el sistema sigue funcionando localmente;
* Cuando vuelve la conexión, se reanudan las sincronizaciones con Ubidots;
* Los comandos remotos siempre se propagan correctamente al ESP32.

---

## Broker MQTT Local (Mosquitto)

El broker MQTT local es el corazón del sistema de mensajería. Fue elegido por ser un estándar industrial, liviano y altamente confiable. La documentación de OASIS (2019) respalda el uso de MQTT como protocolo ideal para sistemas de telemetría IoT.

Configuración clave del broker:

```properties
listener 1883
allow_anonymous true
persistence true
persistence_location ./mosquitto_data/
max_keepalive 60
```
Características relevantes:

* No depende de internet.
* Es extremadamente rápido (latencias < 10 ms).
* Permite agregar más nodos IoT sin modificar nada.
* Mantiene persistencia del estado y mensajes.


---

## Subsistema de Ingesta – `local_mqtt_subscriber.py`

Este módulo escucha el tópico `localinfo/ESP32_001`

Cada paquete recibido incluye:

* Humedad
* Lluvia
* Ángulo
* Vibración
* Fusión sensorial
* Estado de alerta
* Parámetros del buzzer
* Timestamp

El módulo almacena todo en una base SQLite local mediante ``database.py`.
Esto garantiza auditoría, trazabilidad y análisis incluso sin conexión a internet.

Ejemplo típico de inserción:

```python
self.db.insert_reading(
    data.get('device_id'),
    data.get('humedad'),
    data.get('lluvia'),
    data.get('inclinacion'),
    data.get('vibracion'),
    data.get('fusion'),
    data.get('alert_level'),
    data.get('buzzer_enabled'),
    data.get('buzzer_active'),
    datetime.datetime.now()
)
```
Cada lectura queda registrada para análisis posterior, validación en campo y depuración.

---

## Base Local de datos - `database.py`

La base sensor_data.db se basa en SQLite3, una solución ligera y robusta usada ampliamente en sistemas embebidos y edge computing.

### **Características del modelo**

| Campo          | Explicación                     |
| -------------- | ------------------------------- |
| humedad        | 0–100 %                         |
| lluvia         | 0–100 %                         |
| inclinacion    | Ángulo compuesto                |
| vibracion      | Magnitud vectorial              |
| fusion         | Puntaje de riesgo               |
| alert_level    | Normal, Preventiva o Emergencia |
| buzzer_enabled | Comando remoto                  |
| buzzer_active  | Estado físico                   |
| timestamp      | Fecha y hora                    |

Esto permite una trazabilidad completa del comportamiento del talud.

---

## Modulo de visualización local - `view_db.py`

Para validación y auditoría, se incluye un visualizador CLI que muestra los registros en tablas legibles gracias a `tabulate`.

Ejemplo:

```yaml
Últimos registros en sensor_data.db:
╒════════════╤══════════╤═════════╤════════════╤═══════════╤══════════╤══════════════╤═════════════════╤════════════════╤════════════════════╕
| device_id  | humedad  | lluvia  |inclinacion | vibracion | fusion   | alert_level  | buzzer_enabled  | buzzer_active  | timestamp          |
```

También calcula el total de registros almacenados para verificar la continuidad del sistema.

---

## Forwarder hacia Ubidots - `ubidots_forwarder.py`

Este módulo es el puente entre la base local y la nube.
Sus responsabilidades incluyen:
* Leer el topic local `localinfo`
* Publicar variables en Ubidots (hacia `/v1.6/devices/raspberry-pi-iot`)
* Recibir comandos como `buzzer_override`
* Reenviar comandos al ESP32
* Llamar al módulo de IA (`airesponse.py`)

Ejemplo del payload enviado a Ubidots:

```python
ubidots_payload = {
    'humedad': data.get('humedad'),
    'lluvia': data.get('lluvia'),
    'inclinacion': data.get('inclinacion'),
    'vibracion': data.get('vibracion'),
    'fusion': data.get('fusion'),
    'buzzer_enabled': boolean_map.get(data.get('buzzer_enabled'))
}
```
El sistema es bidireccional:

**Ubidots → Forwarder → ESP32 (MQTT control)**

---

### Integración con IA - `airesponse.py`

El sistema usa Gemini para generar una predicción de riesgo climático.

El módulo hace una consulta basada en:

* Humedad ambiental
* Temperatura
* Pronóstico de lluvia
* Condiciones recientes de vibración

El valor retornado se publica en Ubidots como la variable `forecast`, complementando la sensórica física con un componente predictivo basado en condiciones ambientales recientes.

```python
print(ai_forecast())
```

Esto añade un componente _predictivo_ que complementa la sensórica local.

---

## Sistema de Orquestación - `main.py`

`main.py` inicia y supervisa:

* Mosquitto broker
* Local Subscriber
* Ubidots Forwarder
* AI module

Proporciona:

* Reinicios automáticos
* Logs en tiempo real
* Captura de señales (SIGINT/SIGTERM)
* Apagado ordenado

Ejemplo de inicio:

```python
self.start_component("Local Subscriber", "local_mqtt_subscriber.py")
```

---

## Valor agregado del Sistema Global

El sistema global proporciona:
* Mantiene **operación completa sin internet**
* Garantiza **trazabilidad histórica**
* Integra **IA predictiva**
* Proporciona **redundancia** mediante almacenamiento local
* Permite **control remoto** del buzzer
* Escala fácilmente a **n ≥ 100 nodos ESP32**
* Modularidad total: cada componente puede reiniciarse sin afectar a los otros

---

## Conclusión del sistema global

El sistema global convierte a la Raspberry Pi en un verdadero _gateway inteligente_, capaz de:

* Recopilar datos
* Almacenarlos con seguridad
* Integrarse con servicios industriales (Ubidots)
* Ejecutar predicciones basadas en IA
* Interactuar dinámicamente con los nodos ESP32

Su diseño modular y tolerante a fallos asegura operación continua en entornos rurales, donde la conectividad puede ser inestable, garantizando así un sistema IoT completo, profesional y replicable para monitoreo de deslizamientos u otros riesgos naturales.

---

## Estructura del código

````pgsql
📦 Sistema_IoT_Taludes/
│
├── ESP32/
│   └── ESP32_Grupo_1.ino
│
├── RaspberryPi/
│   ├── local_mqtt_subscriber.py
│   ├── database.py
│   ├── ubidots_forwarder.py
│   ├── airesponse.py
│   ├── view_db.py
│   └── mosquitto.conf
│
├── UML/
│   ├── diagrama_bloques.png
│   ├── uml_casos_uso.png
│   ├── uml_actividades.png
|   ├── uml_componentes.png
│   └── uml_secuencia.png
│
└── README.md
````

---

## Concurrencia y Comunicación

La arquitectura del sistema implementa un modelo de concurrencia distribuida que garantiza estabilidad, operación en tiempo real y sincronización confiable entre componentes locales y globales. Tanto el ESP32 como la Raspberry Pi ejecutan múltiples procesos/tareas en paralelo, asegurando independencia y tolerancia a fallos.

---

### Sistema Local (ESP32 + FreeRTOS)

El firmware del ESP32 utiliza **FreeRTOS** para ejecutar tareas concurrentes de manera determinística en sus dos núcleos.

#### **Estrategia de concurrencia**
- Cada tarea FreeRTOS opera como un proceso independiente con su propia prioridad.
- Se emplea **`vTaskDelayUntil()`** para garantizar tiempos exactos de ejecución sin *jitter*.
- La lectura de sensores, la fusión, el servidor web y MQTT se reparten entre **Core 0 y Core 1** para evitar bloqueo mutuo.

#### **Mecanismos de comunicación interna**
- Se utilizan **colas RTOS** para intercambio seguro de datos entre tareas productoras (sensores) y consumidoras (procesamiento y MQTT).
- Se emplean **mutex/portMUX_TYPE** para proteger variables compartidas críticas (como los ángulos filtrados y el puntaje de riesgo).

#### **Control del módulo MQTT**
- Solo una tarea (`mqttTask`) accede al cliente MQTT.
- Esto:
  - Evita colisiones, reentrancia no deseada y estados inconsistentes dentro de la pila TCP/IP del ESP32.
  - reduce el riesgo de reentrancia,
  - mantiene estable la conexión al broker local.

---

### Sistema Global (Raspberry Pi, Gemini API, Ubidots)

El sistema global está diseñado como un conjunto de **procesos independientes**, permitiendo que el fallo de un módulo no afecte a los demás.

#### **Procesos que se ejecutan en paralelo**
- **Subscriber local:** recibe, valida y almacena datos desde `localinfo`.
- **Forwarder:** publica a Ubidots y reenvía comandos.
- **Módulo IA:** genera predicción de riesgo con Gemini.
- **Broker Mosquitto:** gestiona todos los mensajes MQTT.
- **Orquestador (main.py):** supervisa y reinicia procesos si alguno falla.

Cada módulo se ejecuta como proceso separado usando `subprocess`, cumpliendo con buenas prácticas de diseño distribuido.

#### **Comunicación entre componentes**
- **MQTT local (Mosquitto):** canal principal entre ESP32 ↔ Raspberry Pi.
- **SQLite3:** base de datos compartida, utilizada por subscriber, forwarder y visualizador.
- **MQTT Ubidots:** comunicación en la nube para dashboard remoto.
- **Variables compartidas protegidas:** el forwarder valida tipos y formatos antes de reenviar a Ubidots.

#### **Sincronización y consistencia**
- El forwarder controla sincronización en dos direcciones:
  - Mensajes del ESP32 hacia la nube.
  - Comandos desde la nube hacia el ESP32.
- Esto garantiza un flujo confiable sin duplicación ni pérdidas.

---

### Sincronización general del sistema

El control de publicación MQTT, tanto local como global, está protegido por:
- **colas RTOS** (ESP32),
- **semáforos binarios** (para evitar múltiples publicaciones simultáneas),
- **procesos aislados** en Raspberry Pi,
- **reintentos con backoff exponencial** para reconexión Wi-Fi/MQTT.

Esto evita colisiones en el bus Wi-Fi, pérdida de datos y problemas de concurrencia entre tareas o procesos simultáneos.

---

## Conclusión

El sistema propone una arquitectura IoT distribuida, robusta y completamente funcional que integra:

- **Sensórica local** con procesamiento en tiempo real.  
- **Almacenamiento histórico** mediante SQLite en la Raspberry Pi.  
- **Comunicación confiable** via MQTT local y cloud.  
- **Monitoreo remoto** mediante Ubidots.  
- **Capacidades predictivas** gracias a Google Gemini.  
- **Concurrencia estable** en dispositivos embebidos y gateway.  

La combinación de operación **autónoma local**, **comunicación bidireccional** y **módulo de IA**, junto con un diseño modular y replicable, convierte este sistema en una solución técnicamente sólida, escalable y alineada con estándares modernos de la industria IoT para la **detección temprana de deslizamientos en Chía (Cundinamarca)** y otros escenarios de ingeniería ambiental o infraestructura civil.



