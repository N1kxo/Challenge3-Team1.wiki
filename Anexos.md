# Diagramas UML y Documentación de Apoyo

En esta sección se presentan los **diagramas UML** que describen la arquitectura general, la interacción funcional y la estructura del sistema IoT de **Alerta Temprana ante Deslizamientos**.  
Además, se incluyen los **datasheets** de los principales componentes electrónicos utilizados y los **documentos de apoyo técnico y de investigación** que sustentaron el desarrollo del proyecto.

> **Nota sobre el uso de IA:**  
> Parte del contenido técnico y los diagramas fueron elaborados y optimizados con la asistencia de **ChatGPT (OpenAI)**, empleando su capacidad para generar documentación estructurada y diagramas UML compatibles con PlantUML.  
> Esta colaboración permitió mejorar la claridad, coherencia y presentación de la arquitectura del sistema.

---

## Diagramas UML

### 1. Diagrama de Bloques

Representa la **arquitectura completa del sistema**, mostrando los módulos físicos y lógicos que lo componen, así como las conexiones entre ellos.  
Incluye el **servidor web embebido**, el **Gateway IoT (Raspberry Pi)**, la **Plataforma IoT en la nube (Ubidots)**, y la **integración con el módulo de Inteligencia Artificial (Gemini API)** para generación de predicciones y recomendaciones.



```
@startuml
skinparam componentStyle rectangle
skinparam packageStyle rectangle
skinparam shadowing false
skinparam arrowThickness 1.2
skinparam dpi 150

title Sistema IoT de Alerta Temprana ante Deslizamientos\n(Arquitectura General)

' ==== BLOQUE DE SENSORES ====
package "Sensores" {
  together {
    [Sensor de Humedad\n(Capacitivo)]
    [Sensor de Inclinación y Vibración\n(MPU6050 - Acelerómetro)]
    [Sensor de Lluvia\n(MH-RD)]
  }
}

' ==== BLOQUE MCU ====
[Microcontrolador\nESP32]

package "Lógica de Fusión" {
  [Algoritmo de Evaluación\n(Condiciones críticas y alerta local)]
}

' ==== BLOQUE DE ACTUADORES ====
package "Actuadores / Notificación In Situ" {
  together {
    [Buzzer]
    [Luz LED]
    [Pantalla LCD/OLED]
  }
}

' ==== BLOQUE GATEWAY ====
package "Gateway IoT\n(Raspberry Pi)" {
  together {
    [Broker MQTT Local\n(Mosquitto)]
    [Base de Datos Local\n(SQLite)]
  }
}

' ==== BLOQUE PLATAFORMA IOT ====
package "Plataforma IoT\n(Ubidots)" {
  together {
    [Visualización global]
    [Históricos de variables]
    [Gestión de alertas y comandos]
  }
}

' ==== BLOQUE IA ====
package "Módulo de Inteligencia Artificial\n(API Gemini)" {
  [Predicción / Recomendación]
}

' ==== ACTORES Y FUENTE ====
[Autoridad Local\n(PC/Móvil en WLAN)]
[Fuente de Energía\n(Batería / Adaptador)]

' ==== CONEXIONES ====
[Sensor de Humedad\n(Capacitivo)] --> [Microcontrolador\nESP32]
[Sensor de Inclinación y Vibración\n(MPU6050 - Acelerómetro)] --> [Microcontrolador\nESP32]
[Sensor de Lluvia\n(MH-RD)] --> [Microcontrolador\nESP32]

[Microcontrolador\nESP32] --> [Algoritmo de Evaluación\n(Condiciones críticas y alerta local)]
[Algoritmo de Evaluación\n(Condiciones críticas y alerta local)] --> [Buzzer]
[Algoritmo de Evaluación\n(Condiciones críticas y alerta local)] --> [Luz LED]
[Algoritmo de Evaluación\n(Condiciones críticas y alerta local)] --> [Pantalla LCD/OLED]

[Microcontrolador\nESP32] --> [Broker MQTT Local\n(Mosquitto)] : MQTT Publish
[Broker MQTT Local\n(Mosquitto)] --> [Base de Datos Local\n(SQLite)]
[Broker MQTT Local\n(Mosquitto)] --> [Plataforma IoT\n(Ubidots)] : MQTT (Cloud Broker)

[Plataforma IoT\n(Ubidots)] --> [Predicción / Recomendación] : Solicita predicción/recomendación
[Predicción / Recomendación] --> [Plataforma IoT\n(Ubidots)] : Devuelve recomendación o alerta

[Autoridad Local\n(PC/Móvil en WLAN)] --> [Microcontrolador\nESP32] : Acceso Web local
[Autoridad Local\n(PC/Móvil en WLAN)] --> [Plataforma IoT\n(Ubidots)] : Acceso remoto

[Fuente de Energía\n(Batería / Adaptador)] --> [Microcontrolador\nESP32]
[Fuente de Energía\n(Batería / Adaptador)] --> [Buzzer]
[Fuente de Energía\n(Batería / Adaptador)] --> [Luz LED]
[Fuente de Energía\n(Batería / Adaptador)] --> [Pantalla LCD/OLED]

@enduml
````

---

### 2. Diagrama de Caso de Uso

Describe las **interacciones funcionales** entre los actores principales (técnico local, autoridad y módulos externos) y el sistema.
Incorpora tanto la operación local (ESP32) como el acceso remoto a través de la **Plataforma IoT** y el uso del **módulo IA**.


```
@startuml
left to right direction
title Casos de Uso - Sistema IoT de Alerta Temprana ante Deslizamientos

actor "Técnico / Usuario local" as Usuario
actor "Autoridad Local o Remota\n(PC/Móvil en WLAN o Internet)" as Autoridad
actor "Plataforma IoT\n(Ubidots)" as Plataforma
actor "Módulo IA\n(Gemini API)" as IA

rectangle "Sistema de Alerta Temprana" {
  usecase "Leer sensores" as UC1
  usecase "Evaluar condiciones y activar alerta" as UC2
  usecase "Desactivar alerta\n(local o remoto)" as UC3
  usecase "Transmitir datos vía MQTT" as UC4
  usecase "Visualizar tablero local\n(Servidor web embebido)" as UC5
  usecase "Visualizar tablero global\n(Plataforma IoT)" as UC6
  usecase "Generar predicción o recomendación" as UC7
  usecase "Consultar históricos de variables" as UC8
}

Usuario --> UC1
Usuario --> UC2
Usuario --> UC3
Usuario --> UC5

Autoridad --> UC3
Autoridad --> UC6
Autoridad --> UC8

UC4 .> UC1 : <<include>>
UC4 .> UC2 : <<include>>
UC6 .> UC4 : <<include>>
UC6 .> UC8 : <<include>>
UC7 .> UC6 : <<extend>>

Plataforma --> UC7
IA --> UC7

@enduml
```

---

### 3. Diagrama de Actividades

Representa el **flujo operativo del sistema**, desde la adquisición de datos hasta la desactivación de alertas.
El flujo contempla la **almacenación local de datos en SQLite**, la **publicación vía MQTT**, y la **generación de predicciones por IA**.

```
@startuml
title Diagrama de Actividades - Sistema IoT de Alerta Temprana

start
:Leer sensores (humedad, inclinación, lluvia);
:Aplicar lógica de fusión;

if (¿≥ 2 condiciones críticas?) then (Sí)
  :Activar alerta local (buzzer, LED, pantalla);
else (No)
  :Continuar monitoreo;
endif

:Enviar datos al Gateway IoT (MQTT);
:Guardar datos en base de datos local (SQLite);
:Publicar datos a la Plataforma IoT (MQTT);
:Actualizar tablero local y global;

:Solicitar predicción o recomendación al módulo IA;
:Recibir resultado IA (recomendación/predicción);

if (¿Autoridad desactiva alerta?) then (Sí)
  :Desactivar alerta local y remota;
else (No)
  :Mantener alerta activa;
endif

stop
@enduml
```

---

### 4. Diagrama de Secuencia

Muestra la **secuencia temporal de interacciones** entre los diferentes componentes y actores del sistema, destacando la comunicación mediante el protocolo **MQTT** y la interacción con el **módulo de IA**.



```
@startuml
title Diagrama de Secuencia - Flujo IoT Completo

actor "Técnico local" as Usuario
actor "Autoridad Local/Remota" as Autoridad
participant "Sensores" as Sensores
participant "ESP32\n(Lógica de fusión)" as MCU
participant "Gateway IoT\n(Raspberry Pi)" as Gateway
participant "Broker MQTT" as Broker
participant "Plataforma IoT\n(Ubidots)" as Nube
participant "Módulo IA\n(Gemini)" as IA
participant "Actuadores\n(Buzzer/LED/Pantalla)" as Actuadores

Usuario -> Sensores : Inicia monitoreo
Sensores -> MCU : Envía datos (humedad, inclinación, lluvia)
MCU -> MCU : Evalúa condiciones críticas

alt Condiciones críticas
  MCU -> Actuadores : Activar alerta local
  MCU -> Gateway : Envía datos MQTT
  Gateway -> Broker : Almacena en base local (SQLite)
  Broker -> Nube : Publica datos MQTT
  Nube -> IA : Solicita predicción/recomendación
  IA --> Nube : Envía resultado IA
  Nube -> Autoridad : Notificación en tablero global
else Condiciones normales
  MCU -> Gateway : Envía datos normales
  Gateway -> Broker : Actualiza BD local
  Broker -> Nube : Envía actualización
end

Autoridad -> Nube : Consulta tablero o desactiva alerta
Nube -> MCU : Envía comando de desactivación
MCU -> Actuadores : Apagar señales

@enduml
```

---

### 5. Diagrama de Componentes

Define la **estructura modular** del sistema y las **interconexiones entre hardware y software**.
Incluye la división entre el **dispositivo IoT (ESP32)**, el **Gateway IoT**, la **Plataforma IoT** y el **módulo de IA**.

```
@startuml
title Diagrama de Componentes - Sistema IoT de Alerta Temprana

package "Dispositivo IoT (ESP32)" {
  [Módulo Sensores]
  [Lógica de Fusión]
  [Servidor Web Embebido (Tablero Local)]
  [Actuadores (Buzzer/LED/Pantalla)]
}

package "Gateway IoT (Raspberry Pi)" {
  [Broker MQTT Local (Mosquitto)]
  [Base de Datos SQLite]
}

package "Plataforma IoT (Ubidots)" {
  [Dashboard Global]
  [Gestión de alertas]
  [API MQTT/HTTP]
}

package "Módulo de Inteligencia Artificial" {
  [Motor de Predicción / Recomendación (Gemini API)]
}

actor "Autoridad Local o Remota\n(PC/Móvil)" as Autoridad

[Módulo Sensores] --> [Lógica de Fusión]
[Lógica de Fusión] --> [Actuadores (Buzzer/LED/Pantalla)]
[Lógica de Fusión] --> [Servidor Web Embebido (Tablero Local)]
[Lógica de Fusión] --> [Broker MQTT Local (Mosquitto)] : MQTT Publish
[Broker MQTT Local (Mosquitto)] --> [Base de Datos SQLite]
[Broker MQTT Local (Mosquitto)] --> [Plataforma IoT (Ubidots)] : MQTT Transfer

[Plataforma IoT (Ubidots)] --> [Motor de Predicción / Recomendación (Gemini API)] : Request
[Motor de Predicción / Recomendación (Gemini API)] --> [Plataforma IoT (Ubidots)] : Response

Autoridad --> [Servidor Web Embebido (Tablero Local)]
Autoridad --> [Plataforma IoT (Ubidots)]

@enduml
```


---

## Datasheets y Guías Electrónicas

* [[MPU-6000.PDF](https://github.com/user-attachments/files/21961645/MPU-6000.PDF)](https://github.com/user-attachments/files/21961645/MPU-6000.PDF)
* [[HW-080 GUIDE PROJECT.pdf](https://github.com/user-attachments/files/21961646/HW-080.GUIDE.PROJECT.pdf)](https://github.com/user-attachments/files/21961646/HW-080.GUIDE.PROJECT.pdf)
* [[MANUAL-BASICO-NODEMCU-ESP32-ARDUINO.pdf](https://github.com/user-attachments/files/21961647/MANUAL-BASICO-NODEMCU-ESP32-ARDUINO.pdf)](https://github.com/user-attachments/files/21961647/MANUAL-BASICO-NODEMCU-ESP32-ARDUINO.pdf)

---

## Documentos de Apoyo

* [[Investigación_Consensus.pdf](https://github.com/user-attachments/files/21961886/En_un_sistema_de_monitoreo_de_deslizamientos_que_u.pdf)](https://github.com/user-attachments/files/21961886/En_un_sistema_de_monitoreo_de_deslizamientos_que_u.pdf)
