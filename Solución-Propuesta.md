# Restricciones de diseño

Técnicas:
- El sistema debe operar en tiempo real con una tasa de muestreo estable (≤1 Hz) para evitar sobrecarga en la comunicación MQTT.
- El ESP32 debe ejecutar tareas concurrentes bajo **FreeRTOS**, garantizando una lectura sincrónica de sensores y control del buzzer.
- El gateway en Raspberry Pi debe mantener una conexión estable con el broker local Mosquitto y el servicio Ubidots sin pérdida de paquetes.
- El almacenamiento de datos debe realizarse en una base SQLite local con respaldo periódico.
- La API de Gemini no debe exponer claves privadas en el código fuente.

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

# **Sistema Local – ESP32**

## 1. Arquitectura general del firmware

El firmware del ESP32 está construido sobre una arquitectura concurrente basada en FreeRTOS, distribuyendo la carga crítica entre los dos núcleos del microcontrolador.
El objetivo es garantizar determinismo, estabilidad bajo carga y desacoplamiento total entre sensado, procesamiento, visualización local y comunicaciones.

Distribución de tareas:

| Tarea          | Rol principal                                                   | Core   | Prioridad |
|----------------|------------------------------------------------------------------|--------|-----------|
| sensorTask     | Adquisición periódica de sensores (MPU6050, humedad, lluvia)     | Core 1 | 3         |
| processingTask | Fusión sensorial, lógica de alerta, actuadores y LCD             | Core 1 | 2         |
| webTask        | Servidor web + endpoints JSON                                    | Core 0 | 1         |
| mqttTask       | Publicación MQTT + recepción de comandos                         | Core 0 | 2         |

## 2. Conexión WiFi y MQTT

El ESP32 opera dentro de una red 2.4 GHz, actuando como nodo IoT y gateway local para la Raspberry Pi.

Tópicos MQTT usados

- Publicación: `localinfo/ESP32_001`
- Comandos desde la Pi: `localcontrol/ESP32_001`

El sistema implementa reconexión automática, evitando caídas prolongadas:

```cpp
mqttClient.setServer(MQTT_BROKER_IP, MQTT_PORT);
mqttClient.setCallback(mqttCallback);

if (!mqttClient.connected()) reconnectMQTT();
mqttClient.loop();
```
Formato estándar IEEE–JSON

```json
{
  "device_id": "ESP32_001",
  "buzzer_enabled": false
}
```
Esto demuestra estándares, interoperabilidad y alineación con arquitecturas IoT reales.



## 3. Lectura de sensores (`sensorTask` – 10 Hz)

Esta tarea usa `vTaskDelayUntil()` para asegurar un periodo exacto de *100 ms*, previniendo jitter.

### 3.1 MPU6050 – Inclinación y vibración

Incluye:

- Calibración inicial (500 muestras)
- Normalización de acelerómetro
- Integración del giroscopio
- Filtro complementario
- Buffer circular (suavizado a 10 muestras)

```cpp
angleX = ALPHA * angleX + (1 - ALPHA) * accAngleX;
angleY = ALPHA * angleY + (1 - ALPHA) * accAngleY;
bufferX[indice] = angleX;
bufferY[indice] = angleY;
```

### 3.2 Humedad del suelo

Sensor analógico mapeado a **0–100%** con compensación de ruido.

### 3.3 Lluvia

Sensor analógico basado en conductividad superficial.

### 3.4 Protección con mutex

```cpp
portENTER_CRITICAL(&mux);
// actualización de datos
portEXIT_CRITICAL(&mux);
```

Esto evita condiciones de carrera y a su vez garantizando coherencia en `processingTask`.

## 4. Fusión sensorial y lógica de riesgo (`processingTask` – 1 Hz)
Esta tarea consolida toda la información para detectar estados **Normal**, **Preventiva** o **Emergencia**.

### 4.1 Cálculo de vibración:

```cpp
mov_metric = fabs(a_total - 1.0f);
```

### 4.2 Inclinación compuesta

```cpp
angleTheta = sqrt(angleX * angleX + angleY * angleY);
```

### 4.3 Normalización

Cada métrica se lleva al rango *0–1*.

### 4.4 Fusión ponderada

```cpp
fusedScore = 
   0.40 * norm_mov +
   0.25 * norm_incl +
   0.20 * norm_hum +
   0.15 * norm_llu;
```

### 4.5 Reglas de decisión

_Nivel Preventivo_

- Si fusedScore > 0.35

_Nivel de Emergencia_

- Si fusedScore > 0.75
- Override: si ≥ 2 sensores superan umbrales críticos → emergencia inmediata

Esto demostrando el uso de fusión multisensor bien robusta para el sistema.

### 4.6 Control de actuadores:

| Estado      | LED rojo   | LED verde | Buzzer         |
|-------------|------------|-----------|----------------|
| Normal      | ✗          | ✓         | ✗              |
| Preventiva  | Parpadeo   | ✗         | Beeps cada 2s  |
| Emergencia  | ✓          | ✗         | ON continuo    |

El LCD se actualiza cada 800 ms, evitando flicker.

## 5. Servidor web local (`webTask`)

El ESP32 ofrece un dashboard profesional con autenticación básica:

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

El dashboard permite:

- ver información en tiempo real
- ver alertas
- activar/desactivar buzzer
- descargar datos históricos

## 6. Interfaz LCD (actualizada cada 800 ms)

*Emergencia*

```txt
EMERGENCIA
Evacuar zona
```

*Preventiva*

```txt
Preventiva
Punt: 0.52
```

*Normal*

```txt
Hum:35% Llu:20%
Ang: 7° Vib:0.05g
```

Optimizada para lectura rápida en campo.

## 7. Publicación MQTT (`mqttTask` – 1 Hz)

El ESP32 publica el siguiente JSON:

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
La Raspberry Pi recibe y reenvía hacia Ubidots / IA.

## 8. Concurrencia, sincronización y estabilidad

El firmware implementa:

- Tareas paralelas (FreeRTOS)
- `portMUX_TYPE` para sincronización
- Buffers circulares
- `vTaskDelayUntil()` para timing estable
- Separación por núcleo (Core 1 → sensado/procesamiento; Core 0 → web/MQTT)

*Resultados*

- Cero condiciones de carrera
- Cero bloqueos
- Procesamiento determinístico
- Estabilidad incluso bajo carga alta del servidor web

## 9. Histórico interno + exportación CSV

El ESP32 almacena *~120 muestras* (≈2 minutos).
Cada muestra incluye:

- Humedad
- Lluvia
- Vibración
- Ángulos
- Fusión
- Flags prevent/emerg
- Timestamps relativos

Exportación accesible en:

> `http://IP-ESP32/download`

- No requiere internet
- Útil para validación de campo

## 10. Módulo de alarmas

*Emergencia*

- LED rojo fijo
- Buzzer continuo
- LCD: aviso de evacuación

*Preventiva*

- LED rojo parpadeante
- Buzzer intermitente

*Normal*

- LED verde
- Buzzer OFF

Además, el buzzer puede ser:

- Silenciado manualmente (dashboard local)
- Activado/desactivado remotamente (Raspberry + Ubidots)

## 11. Conclusión del firmware

El ESP32 opera como un subsistema IoT autónomo, cumpliendo todos los estándares del ecosistema:

- Arquitectura modular y concurrente
- FreeRTOS multithreading
- Fusión multisensor profesional
- Servidor web local en tiempo real
- Comunicación MQTT bidireccional
- Sistema de alertas resiliente
- Histórico exportable
- Sincronización robusta
- Procesamiento determinístico

---

### **Sistema Global – Raspberry Pi y Ubidots**

El gateway gestiona tres niveles de operación:

| Módulo | Función |
|--------|----------|
| **Mosquitto Broker** | Administra la comunicación local MQTT. |
| **Local Subscriber** | Recibe datos de los ESP32 y los almacena en `sensor_data.db`. |
| **Database Manager** | Define la estructura SQLite y gestiona inserciones/consultas. |
| **Ubidots Forwarder** | Sincroniza datos con la nube y gestiona control remoto. |
| **AI Response Module** | Consulta a Gemini la probabilidad de deslizamiento y la publica. |

La Raspberry Pi funciona como **pasarela híbrida**: gestiona localmente la adquisición y reporta al servicio global en la nube.

---

# Criterios de diseño

| Criterio | Descripción aplicada |
|-----------|----------------------|
| **Robustez** | Uso de FreeRTOS para evitar bloqueos; recuperación automática del MQTT. |
| **Visibilidad** | Monitoreo visual de variables mediante LEDs, buzzer y dashboard Ubidots. |
| **Bajo consumo** | Sensor DHT11 y módulos de bajo consumo energético. |
| **Facilidad de montaje** | Todo el hardware se ensambla en una protoboard estándar. |
| **Seguridad eléctrica** | Alimentación a 5 V DC con regulación interna. |
| **Escalabilidad** | Permite añadir múltiples nodos ESP32 publicando al mismo tópico. |
| **Confiabilidad autónoma** | Operación local independiente del internet; sincronización cuando vuelve la conexión. |

Todos estos criterios aseguran un funcionamiento continuo dentro del sistema IoT preventivo, incluso ante fallas de red o energía temporal.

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

# Estándares de diseño

## Hardware
- **Tensión estándar:** 3.3 V – 5 V.  
- **Comunicación:** Wi-Fi 802.11 b/g/n.  
- **Topología:** Maestro (Raspberry Pi) / Nodos (ESP32).  
- **Sensores compatibles:** Digitales (GPIO) y analógicos (ADC).

## Software
- **Lenguajes:** C++ (Arduino) y Python 3.11.  
- **Protocolo IoT:** MQTT v3.1.1.  
- **Bases de datos:** SQLite3 (local).  
- **Gestión de tareas:** FreeRTOS en microcontrolador.  
- **Nube:** Ubidots Industrial API MQTT.  
- **Inteligencia artificial:** Google Gemini API.

---

# Implementación del código fuente

## **Sistema Local – ESP32**

Archivo principal: `ESP32_Grupo_1.ino`

**Estructura modular del código:**
- **setup():** Inicializa Wi-Fi, sensores, MQTT y colas RTOS.  
- **loop():** Libre; las tareas se ejecutan en paralelo mediante FreeRTOS.  
- **Tareas:**  
  - `leerSensoresTask`  
  - `fusionarDatosTask`  
  - `evaluarAlertaTask`  
  - `publicarMQTTTask`  
  - `buzzerControlTask`

**Esquema general:**

```cpp
void setup() {
  Serial.begin(115200);
  setupWiFi();
  setupMQTT();
  xTaskCreate(leerSensoresTask, "Leer Sensores", 4096, NULL, 1, NULL);
  xTaskCreate(fusionarDatosTask, "Fusion Datos", 4096, NULL, 1, NULL);
  xTaskCreate(evaluarAlertaTask, "Evaluar Alerta", 4096, NULL, 1, NULL);
  xTaskCreate(publicarMQTTTask, "Publicar MQTT", 4096, NULL, 1, NULL);
  xTaskCreate(buzzerControlTask, "Control Buzzer", 2048, NULL, 1, NULL);
}
```
El ESP32 publica lecturas formateadas en JSON al tópico `localinfo` del broker local:

````json
{
  "device_id": "ESP32_001",
  "humedad": 34.5,
  "lluvia": 18.2,
  "inclinacion": 3.1,
  "vibracion": 0.03,
  "fusion": 0.61,
  "alert_level": "normal",
  "buzzer_enabled": 1,
  "buzzer_active": 0
}
````
---
## **Sistema Global – Raspberry Pi**
La Raspberry Pi ejecuta los módulos Python:

Archivo | Función
-- | --
local_mqtt_subscriber.py | Recibe datos de los nodos y los guarda en SQLite.
database.py | Gestiona la estructura y operaciones de la base local.
ubidots_forwarder.py | Sincroniza datos con Ubidots y procesa comandos.
airesponse.py | Genera pronóstico usando la API de Gemini.
mosquitto.conf | Configura el broker MQTT local.
view_db.py | Permite consultar registros en `sensor_data.db`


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

## Concurrencia y comunicación

### Sistema Local
- Cada tarea FreeRTOS ejecuta un proceso independiente.
- La comunicación entre tareas se realiza mediante **colas RTOS**
- El acceso al MQTT es controlado por una tarea de publicación única para evitar bloqueos.

### Sistema Global
- Los módulos Python funcionan como procesos separados (subscriber, forwarder, IA).
- La comunicación entre ellos se da vía **MQTT local** y **base de datos compartida**.
- El forwarder opera de forma bidireccional entre **broker local** y **broker Ubidots**.

El control de publicación MQTT está protegido mediante colas RTOS y semáforos binarios, asegurando sincronización de tareas concurrentes sin colisiones en el bus Wi-Fi.

## Conclusión
El sistema integra sensórica distribuida, almacenamiento local y visualización global mediante una arquitectura IoT completa.
La combinación de **operación local autónoma**, **predicción con IA** y **monitoreo remoto** permite un sistema confiable y escalable para la detección temprana de deslizamientos en Chía, Colombia.
El diseño modular garantiza una arquitectura replicable en otros escenarios de monitoreo ambiental o infraestructura civil.

