# Diagrama de Caso de Uso

## Descripción

El sistema SmartService permite a ciudadanos reportar reclamos municipales a través de distintos canales (WhatsApp, Web, etc.). Un asistente de IA conduce la conversación, valida la zona geográfica y registra el reclamo en la base de datos.

---

## PlantUML

```plantuml
@startuml caso-de-uso

left to right direction
skinparam packageStyle rectangle
skinparam actorStyle awesome

actor "Ciudadano" as ciudadano
actor "Sistema IA\n(OpenAI)" as ia <<system>>
actor "Sistema de Geocodificación\n(Google Maps)" as geo <<system>>
actor "Administrador" as admin

rectangle "SmartService — Sistema de Reclamos" {

  usecase "Enviar mensaje\npor canal" as UC1
  usecase "Iniciar conversación\ncon asistente" as UC2
  usecase "Proveer datos\ndel reclamo" as UC3
  usecase "Validar zona\ngeográfica" as UC4
  usecase "Geocodificar\ndirección" as UC5
  usecase "Clasificar reclamo\n(categoría y prioridad)" as UC6
  usecase "Crear reclamo\npersistido" as UC7
  usecase "Recibir confirmación\ndel reclamo" as UC8
  usecase "Reintentar con\ndirección corregida" as UC9
  usecase "Consultar estado\ndel reclamo" as UC10
  usecase "Gestionar reclamos\nen el sistema" as UC11

}

' Asociaciones Ciudadano
ciudadano --> UC1
ciudadano --> UC3
ciudadano --> UC8
ciudadano --> UC9
ciudadano --> UC10

' Asociaciones Administrador
admin --> UC11

' Include: UC1 siempre incluye UC2
UC1 ..> UC2 : <<include>>

' Include: Proveer datos siempre incluye clasificación por IA
UC3 ..> UC6 : <<include>>

' Include: Clasificar siempre incluye geocodificar
UC6 ..> UC5 : <<include>>

' Include: Geocodificar incluye validar zona
UC5 ..> UC4 : <<include>>

' Include: Cuando datos son completos y zona válida, siempre crea el reclamo
UC4 ..> UC7 : <<include>>

' Include: Crear reclamo siempre incluye emitir confirmación
UC7 ..> UC8 : <<include>>

' Extend: Solo se extiende si la zona es inválida
UC9 ..|> UC4 : <<extend>>\ncondición: zona fuera de área

' Extend: Consultar estado es opcional, extiende el ciclo de vida
UC10 ..|> UC7 : <<extend>>\ncondición: reclamo existente

' Actores de sistema
ia --> UC6
ia --> UC2
geo --> UC5

@enduml
```

---

## Descripción de Actores

| Actor | Tipo | Descripción |
|---|---|---|
| **Ciudadano** | Primario | Persona que inicia el reclamo a través de un canal (WhatsApp, Web, etc.) |
| **Sistema IA (OpenAI)** | Secundario | Motor de inteligencia artificial que conduce la conversación y clasifica el reclamo |
| **Sistema de Geocodificación (Google Maps)** | Secundario | Convierte una dirección textual en coordenadas y componentes geográficos |
| **Administrador** | Primario | Usuario interno que gestiona los reclamos en el backoffice |

---

## Descripción de Casos de Uso

| ID | Caso de Uso | Descripción |
|---|---|---|
| UC1 | Enviar mensaje por canal | El ciudadano envía un mensaje de texto a través de WhatsApp, web u otro canal habilitado |
| UC2 | Iniciar conversación con asistente | El sistema inicia o retoma un estado de conversación para el contacto. Siempre ocurre al recibir un mensaje |
| UC3 | Proveer datos del reclamo | El ciudadano proporciona los datos necesarios: correo, DNI, problema, dirección |
| UC4 | Validar zona geográfica | Se verifica si la dirección geocodificada pertenece al área de servicio permitida |
| UC5 | Geocodificar dirección | Se convierte la dirección en coordenadas lat/lng y componentes (país, provincia, localidad) |
| UC6 | Clasificar reclamo | La IA extrae categoría (ej: `baches_y_pavimento`) y prioridad (`alta`, `media`, `baja`) |
| UC7 | Crear reclamo persistido | Se guarda el reclamo con todo el historial de mensajes en PostgreSQL |
| UC8 | Recibir confirmación | El ciudadano recibe un mensaje de confirmación con el ID del reclamo |
| UC9 | Reintentar con dirección corregida | Si la zona no es válida, el ciudadano puede proporcionar una nueva dirección |
| UC10 | Consultar estado del reclamo | Caso de uso futuro: el ciudadano puede consultar el estado de su reclamo |
| UC11 | Gestionar reclamos | El administrador puede ver, filtrar y resolver reclamos en el backoffice |

---

## Relaciones

| Relación | Tipo | Descripción |
|---|---|---|
| UC1 → UC2 | `<<include>>` | Todo mensaje siempre inicia o retoma una conversación |
| UC3 → UC6 | `<<include>>` | Los datos provistos siempre son interpretados y clasificados por la IA |
| UC6 → UC5 | `<<include>>` | La clasificación siempre requiere geocodificar la dirección |
| UC5 → UC4 | `<<include>>` | La geocodificación siempre es seguida por la validación de zona |
| UC4 → UC7 | `<<include>>` | Si la zona es válida, siempre se crea el reclamo |
| UC7 → UC8 | `<<include>>` | Crear el reclamo siempre genera una confirmación al ciudadano |
| UC9 → UC4 | `<<extend>>` | Solo se activa cuando la zona es inválida (dirección fuera del área de servicio) |
| UC10 → UC7 | `<<extend>>` | Solo se activa si existe un reclamo previo creado |
