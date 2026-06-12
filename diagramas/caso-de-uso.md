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
  usecase "Solicitar aclaración\nde datos" as UC12
  usecase "Adjuntar evidencia\n(foto/video)" as UC13
  usecase "Derivar a operador\nhumano" as UC14
  usecase "Notificar por\ncanal alternativo" as UC15
  usecase "Marcar prioridad\ncrítica" as UC16

}

' Asociaciones Ciudadano
ciudadano --> UC1
ciudadano --> UC3
ciudadano --> UC8
ciudadano --> UC9
ciudadano --> UC10
ciudadano --> UC13

' Asociaciones Administrador
admin --> UC11
admin --> UC14

' INCLUDE (obligatorios en el flujo core de creación de reclamo)
UC1 ..> UC2 : <<include>>
UC2 ..> UC3 : <<include>>
UC3 ..> UC6 : <<include>>
UC6 ..> UC5 : <<include>>
UC5 ..> UC4 : <<include>>
UC4 ..> UC7 : <<include>>
UC7 ..> UC8 : <<include>>

' EXTEND (comportamientos opcionales o condicionales)
UC9 ..> UC4 : <<extend>>\ncondición: zona fuera de área
UC12 ..> UC3 : <<extend>>\ncondición: datos incompletos o ambiguos
UC13 ..> UC3 : <<extend>>\ncondición: ciudadano aporta evidencia adicional
UC14 ..> UC7 : <<extend>>\ncondición: reglas de negocio solicitan revisión humana
UC15 ..> UC8 : <<extend>>\ncondición: canal primario no disponible
UC16 ..> UC6 : <<extend>>\ncondición: palabras clave de riesgo/urgencia
UC10 ..> UC7 : <<extend>>\ncondición: reclamo existente

' Actores de sistema
ia --> UC6
ia --> UC2
ia --> UC12
ia --> UC16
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
| UC12 | Solicitar aclaración de datos | El asistente pide precisión cuando faltan datos obligatorios o hay ambigüedad |
| UC13 | Adjuntar evidencia (foto/video) | El ciudadano agrega evidencia visual opcional para mejorar la trazabilidad |
| UC14 | Derivar a operador humano | Un operador interviene cuando el caso requiere validación manual |
| UC15 | Notificar por canal alternativo | Si falla el canal principal, se envía confirmación por otro canal disponible |
| UC16 | Marcar prioridad crítica | El sistema eleva prioridad automáticamente por términos de urgencia |

---

## Relaciones

| Relación | Tipo | Descripción |
|---|---|---|
| UC1 → UC2 | `<<include>>` | Todo mensaje siempre inicia o retoma una conversación |
| UC2 → UC3 | `<<include>>` | Para avanzar en la conversación siempre se deben capturar datos del reclamo |
| UC3 → UC6 | `<<include>>` | Los datos provistos siempre son interpretados y clasificados por la IA |
| UC6 → UC5 | `<<include>>` | La clasificación siempre requiere geocodificar la dirección |
| UC5 → UC4 | `<<include>>` | La geocodificación siempre es seguida por la validación de zona |
| UC4 → UC7 | `<<include>>` | Si la zona es válida, siempre se crea el reclamo |
| UC7 → UC8 | `<<include>>` | Crear el reclamo siempre genera una confirmación al ciudadano |
| UC9 → UC4 | `<<extend>>` | Solo se activa cuando la zona es inválida (dirección fuera del área de servicio) |
| UC12 → UC3 | `<<extend>>` | Se activa si faltan datos o hay inconsistencias en lo informado |
| UC13 → UC3 | `<<extend>>` | El ciudadano puede agregar evidencia opcional durante la carga de datos |
| UC14 → UC7 | `<<extend>>` | Se activa si el caso requiere revisión manual antes de cierre operativo |
| UC15 → UC8 | `<<extend>>` | Se activa solo si falla la notificación por el canal principal |
| UC16 → UC6 | `<<extend>>` | Se activa cuando la IA detecta patrones de urgencia o riesgo |
| UC10 → UC7 | `<<extend>>` | Solo se activa si existe un reclamo previo creado |

---

## Validación de Requisito

- Relaciones `<<include>>`: **7**
- Relaciones `<<extend>>`: **7**
- Caso de uso core cubierto: **UC7 - Crear reclamo persistido**
