En esta sección se incluyen los diagramas UML del sistema, junto con los **datasheets** de los principales componentes electrónicos utilizados y documentos de apoyo consultados durante el desarrollo del proyecto.

---

## Diagramas UML

### Diagrama de bloques

Incluye el **servidor web embebido** y el acceso vía WLAN.  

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
    [Pantalla LCD]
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

' ===============================================================
' CONEXIONES
' ===============================================================

' Sensores → ESP32
[Sensor de Humedad\n(Capacitivo)] --> [Microcontrolador\nESP32]
[Sensor de Inclinación y Vibración\n(MPU6050 - Acelerómetro)] --> [Microcontrolador\nESP32]
[Sensor de Lluvia\n(MH-RD)] --> [Microcontrolador\nESP32]

' ESP32 → Lógica de Fusión → Actuadores
[Microcontrolador\nESP32] --> [Algoritmo de Evaluación\n(Condiciones críticas y alerta local)]
[Algoritmo de Evaluación\n(Condiciones críticas y alerta local)] --> [Buzzer]
[Algoritmo de Evaluación\n(Condiciones críticas y alerta local)] --> [Luz LED]
[Algoritmo de Evaluación\n(Condiciones críticas y alerta local)] --> [Pantalla LCD]

' ESP32 → Gateway (MQTT)
[Microcontrolador\nESP32] --> [Broker MQTT Local\n(Mosquitto)] : MQTT Publish

' Gateway → Base de datos → Plataforma IoT
[Broker MQTT Local\n(Mosquitto)] --> [Base de Datos Local\n(SQLite)]
[Broker MQTT Local\n(Mosquitto)] --> [Plataforma IoT\n(Ubidots)] : MQTT (Cloud Broker)

' Plataforma IoT → IA
[Plataforma IoT\n(Ubidots)] --> [Predicción / Recomendación] : Solicita predicción/recomendación
[Predicción / Recomendación] --> [Plataforma IoT\n(Ubidots)] : Devuelve recomendación o alerta

' Usuario / Autoridad → Tableros
[Autoridad Local\n(PC/Móvil en WLAN)] --> [Microcontrolador\nESP32] : Acceso Web local
[Autoridad Local\n(PC/Móvil en WLAN)] --> [Plataforma IoT\n(Ubidots)] : Acceso remoto

' Energía
[Fuente de Energía\n(Batería / Adaptador)] --> [Microcontrolador\nESP32]
[Fuente de Energía\n(Batería / Adaptador)] --> [Buzzer]
[Fuente de Energía\n(Batería / Adaptador)] --> [Luz LED]
[Fuente de Energía\n(Batería / Adaptador)] --> [Pantalla LCD/OLED]

@enduml
```

### Diagrama de Caso de Uso

Incluye al **técnico local** y a la **autoridad remota vía WLAN**.

```
@startuml
left to right direction

actor "Técnico / Usuario local" as Usuario
actor "Autoridad Local\n(PC/Móvil en WLAN)" as Autoridad

rectangle "Sistema de Alerta Temprana" {
  usecase "Leer sensores" as UC1
  usecase "Evaluar condiciones" as UC2
  usecase "Activar alerta" as UC3
  usecase "Desactivar alerta\n(local o remoto)" as UC4
  usecase "Visualizar tablero de control" as UC5
  usecase "Consultar históricos" as UC6
}

Usuario --> UC1
Usuario --> UC2
Usuario --> UC3
Usuario --> UC4

Autoridad --> UC5
Autoridad --> UC6
Autoridad --> UC4

UC3 .> UC1 : <<include>>
UC3 .> UC2 : <<include>>
UC4 .> UC2 : <<include>>
UC5 .> UC1 : <<include>>
@enduml
```

### Diagrama de Actividades

Ahora contempla el **envío de datos al tablero** y la **desactivación remota**.

```
@startuml 
start 

:Leer sensores; 
:Aplicar lógica de fusión; 
if (¿≥2 condiciones críticas?) then (Sí) 
  :Activar alerta local (buzzer, LED, pantalla); 
  :Enviar estado al servidor web; 
else (No) 
  :Continuar monitoreo; 
endif

:Actualizar tablero de control con datos; 

if (¿Autoridad desactiva alerta?) then (Sí)
  :Desactivar alerta remotamente; 
else (No) 
  :Mantener alerta activa; 
endif 

stop 
@enduml

```

### Diagrama de Secuencia

Incluye la interacción con el **servidor web embebido** y la **autoridad en WLAN**.

```
@startuml
actor "Técnico local" as Usuario
actor "Autoridad Local\n(vía WLAN)" as Autoridad
participant "Sensores" as Sensores
participant "Microcontrolador\n(Lógica de fusión)" as MCU
participant "Actuadores\n(Buzzer/LED/Pantalla)" as Actuadores
participant "Servidor Web Embebido\n(Tablero de Control)" as Web

Usuario -> Sensores : Inicia monitoreo
Sensores -> MCU : Envía datos (humedad, inclinación, lluvia, vibración)
MCU -> MCU : Evaluar condiciones críticas

alt Condiciones críticas
    MCU -> Actuadores : Activar alerta local
    Actuadores -> Usuario : Señales visuales/sonoras
    MCU -> Web : Publicar estado de alerta
    Web -> Autoridad : Notificar evento en tablero
else Condiciones normales
    MCU -> Actuadores : Estado normal
    MCU -> Web : Actualizar datos de sensores
end

Autoridad -> Web : Consulta tablero
Autoridad -> Web : Desactiva alerta
Web -> MCU : Comando desactivar
MCU -> Actuadores : Apagar señales

@enduml

```

### Diagrama de Componentes

Ahora se añade explícitamente el **servidor web embebido** y **cliente en WLAN**.

```
@startuml
package "Sistema de Alerta Temprana" {
  
  [Microcontrolador ESP32] as MCU
  [Módulo Sensores] as Sensores
  [Módulo Actuadores] as Actuadores
  [Módulo Alimentación] as Alimentacion
  [Servidor Web Embebido\n(Tablero de Control)] as Web

  component "Sensor de Inclinación y Vibración\n(MPU6050)" as SensorMPU
  component "Sensor de Humedad\n(Capacitivo)" as SensorHum
  component "Sensor de Lluvia\n(MH-RD)" as SensorLluvia

  component "Buzzer" as Buzzer
  component "Luz LED" as LED
  component "Pantalla LCD/OLED" as Pantalla
}

actor "Autoridad Local\n(PC/Móvil en WLAN)" as Autoridad

' Conexiones sensores → MCU
SensorMPU --> MCU
SensorHum --> MCU
SensorLluvia --> MCU

' Conexiones MCU → Actuadores
MCU --> Buzzer
MCU --> LED
MCU --> Pantalla

' MCU → Web
MCU --> Web
Autoridad --> Web

' Alimentación
Alimentacion --> MCU
Alimentacion --> Buzzer
Alimentacion --> LED
Alimentacion --> Sensores

@enduml

```

## Datasheets y Guías electrónica
* [MPU-6000.PDF](https://github.com/user-attachments/files/21961645/MPU-6000.PDF)
* [HW-080 GUIDE PROJECT.pdf](https://github.com/user-attachments/files/21961646/HW-080.GUIDE.PROJECT.pdf)
* [MANUAL-BASICO-NODEMCU-ESP32-ARDUINO.pdf](https://github.com/user-attachments/files/21961647/MANUAL-BASICO-NODEMCU-ESP32-ARDUINO.pdf)

## Documentos de Apoyo
[Investigación_Consensus.pdf](https://github.com/user-attachments/files/21961886/En_un_sistema_de_monitoreo_de_deslizamientos_que_u.pdf)

---