# Restricciones de diseño

### Técnicas
- El sistema debe operar en tiempo real con una tasa de muestreo estable (≤1 Hz) para evitar sobrecarga en la comunicación MQTT.
- El ESP32 debe ejecutar tareas concurrentes bajo **FreeRTOS**, garantizando una lectura sincrónica de sensores y control del buzzer.
- El gateway en Raspberry Pi debe mantener una conexión estable con el broker local Mosquitto y el servicio Ubidots sin pérdida de paquetes.
- El almacenamiento de datos debe realizarse en una base SQLite local con respaldo periódico.
- La API de Gemini no debe exponer claves privadas en el código fuente.

### Económicas
- Se prioriza el uso de hardware accesible: **ESP32 DevKit V1** y **Raspberry Pi 4**.
- Todos los servicios utilizados son gratuitos o de código abierto (Mosquitto, SQLite, Paho MQTT, Ubidots con plan educativo, Gemini API gratuita).

### Regulatorias
- Cumplimiento de normativas de bajo voltaje (&lt;5V DC) y compatibilidad electromagnética básica para entornos de laboratorio.
- La comunicación inalámbrica cumple con la banda ISM 2.4 GHz (Wi-Fi).

### De espacio
- El montaje físico del sistema se limita a una base de laboratorio de 20x15 cm.
- La Raspberry Pi debe permanecer fija como gateway principal; el ESP32 puede ubicarse en campo.

### Escalabilidad
- El sistema permite agregar nuevos nodos ESP32 sin modificar la arquitectura general.
- El almacenamiento SQLite puede migrarse a un sistema remoto (MySQL o Firebase) sin cambios en la lógica del suscriptor.

### Temporales
- El sistema debe registrar y transmitir datos en intervalos menores a 5 s.
- La latencia máxima permitida entre detección local y actualización en Ubidots es de 5 s.

---

## Arquitectura propuesta

### Descripción general

El sistema IoT propuesto se compone de dos niveles:

1. **Sistema Local (Nodo ESP32):** Realiza la adquisición de datos en tiempo real, ejecuta la fusión sensorial, evalúa el nivel de alerta y activa alarmas locales.
2. **Sistema Global (Gateway Raspberry Pi):** Centraliza la información mediante un broker MQTT local, almacena los datos en una base SQLite, sincroniza con Ubidots y consulta una IA para estimar la probabilidad de deslizamiento.

> Sensores (ESP32) → MQTT local → Raspberry Pi (Mosquitto) → Base de Datos SQLite → Forwarder MQTT → Ubidots Cloud ↔ Control remoto del buzzer

El sistema permite la comunicación bidireccional entre Ubidots y los nodos locales a través del Raspberry Pi, funcionando como gateway MQTT.

### Diagrama de bloques

> <img alt="Diagrama de Bloques" src="https://github.com/user-attachments/assets/01833848-52d2-4d04-b129-33c4f8ff82e9" />


---

## Desarrollo teórico modular

### **Sistema Local – ESP32**

El microcontrolador ESP32 ejecuta las siguientes funciones bajo **FreeRTOS**:

| Módulo | Descripción |
|--------|--------------|
| **Sensor DHT11** | Mide humedad y temperatura. |
| **Sensor de lluvia** | Detecta presencia de agua en la superficie. |
| **Sensor de vibración (SW-420)** | Detecta movimientos bruscos o microvibraciones. |
| **Sensor de inclinación** | Mide cambios angulares en el terreno. |
| **Fusión sensorial** | Calcula un índice combinado (0–1) ponderando los sensores físicos. |
| **Evaluador de alerta** | Clasifica el estado del terreno: *Normal*, *Preventiva*, *Crítica*. |
| **Control del buzzer** | Activa la alarma local según el nivel de riesgo o por comando remoto. |
| **Comunicación MQTT** | Publica las lecturas en el tópico `localinfo` hacia el broker del Pi. |

Cada sensor y tarea del sistema se ejecuta como **tarea independiente de FreeRTOS**, comunicándose mediante colas internas.

El nodo local mantiene comunicación persistente con el broker local en la Raspberry Pi, publicando cada 5 s y permitiendo control remoto del buzzer mediante suscripción al tópico `localcontrol/ESP32_001`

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

## Criterios de diseño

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

## Diagramas UML

### a. Diagrama de casos de uso

> <img alt="Diagrama de casos de uso" src="https://github.com/user-attachments/assets/5e4d787e-7d88-4df5-ae84-a2725c6e9028" />


### b. Diagrama de Actividades

> <img alt="Diagrama de Actividades" src="https://github.com/user-attachments/assets/d74c7de6-cf2e-4546-8ced-add6516085d5" />


### c. Diagrama de secuencia (flujo de comunicación MQTT)

> <img alt="Diagrama de Secuencia" src="https://github.com/user-attachments/assets/baeebc67-b826-49aa-b842-0c7aa64e50b0" />


### d. Diagrama de componentes

> <img alt="Diagrama de Componentes" src="https://github.com/user-attachments/assets/66e9be38-6a94-4854-a156-8966b5432203" />

---

## Estándares de diseño

### Hardware
- **Tensión estándar:** 3.3 V – 5 V.  
- **Comunicación:** Wi-Fi 802.11 b/g/n.  
- **Topología:** Maestro (Raspberry Pi) / Nodos (ESP32).  
- **Sensores compatibles:** Digitales (GPIO) y analógicos (ADC).

### Software
- **Lenguajes:** C++ (Arduino) y Python 3.11.  
- **Protocolo IoT:** MQTT v3.1.1.  
- **Bases de datos:** SQLite3 (local).  
- **Gestión de tareas:** FreeRTOS en microcontrolador.  
- **Nube:** Ubidots Industrial API MQTT.  
- **Inteligencia artificial:** Google Gemini API.

---

## Implementación del código fuente

### **Sistema Local – ESP32**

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
### **Sistema Global – Raspberry Pi**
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

