# Diagrama de Caso de Uso

## Descripción

El sistema SmartService permite a ciudadanos reportar reclamos municipales a través de distintos canales (WhatsApp, Web, etc.). Un asistente de IA conduce la conversación, valida la zona geográfica y registra el reclamo en la base de datos.

Además, incorpora el **Requerimiento Core 2** de tesis: **generación de rutas optimizadas** para atención operativa territorial, con selección de reclamos, cálculo de recorrido, consulta de ruta asignada, actualización en campo y adjunto de evidencia.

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
actor "Sistema de Rutas" as rutas <<system>>
actor "Administrador Municipal" as admin
actor "Responsable de Área" as responsable
actor "Agente Operativo" as agente
actor "Cuadrilla" as cuadrilla

rectangle "SmartService — Sistema de Reclamos" {

  package "001 - Canales ciudadanos y creación de reclamos (Core 1)" {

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

  package "005 - Rutas de trabajo y planificación (Core 2)" {
    usecase "CU-005-001\nSeleccionar reclamos\npara recorrido" as CU5001
    usecase "CU-005-002\nGenerar ruta optimizada\nde trabajo" as CU5002 <<core>>
    usecase "CU-005-003\nConsultar ruta\nasignada" as CU5003
    usecase "CU-005-004\nActualizar reclamos\ndesde recorrido operativo" as CU5004
    usecase "CU-005-005\nAdjuntar evidencia\nde resolución" as CU5005
  }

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

' Asociaciones Core 2 (rutas)
responsable --> CU5001
responsable --> CU5002
agente --> CU5003
agente --> CU5004
agente --> CU5005
cuadrilla --> CU5003
cuadrilla --> CU5004
cuadrilla --> CU5005
rutas --> CU5002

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

' INCLUDE / EXTEND (flujo core de generación de rutas optimizadas)
CU5001 ..> CU5002 : <<include>>\nselección confirmada
CU5002 ..> CU5003 : <<include>>\nruta disponible para consulta
CU5004 ..> CU5003 : <<include>>\nrequiere ruta asignada
CU5005 ..> CU5004 : <<extend>>\nsi hay evidencia de resolución

' Actores de sistema
ia --> UC6
ia --> UC2
ia --> UC12
ia --> UC16
geo --> UC5

note right of CU5002
Requerimiento Core 2
identificado en tesis:
CU-005-002
end note

@enduml
```

---

## Descripción de Actores

| Actor | Tipo | Descripción |
|---|---|---|
| **Ciudadano** | Primario | Persona que inicia el reclamo a través de un canal (WhatsApp, Web, etc.) |
| **Sistema IA (OpenAI)** | Secundario | Motor de inteligencia artificial que conduce la conversación y clasifica el reclamo |
| **Sistema de Geocodificación (Google Maps)** | Secundario | Convierte una dirección textual en coordenadas y componentes geográficos |
| **Sistema de Rutas** | Secundario | Servicio que calcula el recorrido optimizado de atención territorial |
| **Administrador Municipal** | Primario | Usuario interno que gestiona reclamos, usuarios y configuración operativa |
| **Responsable de Área** | Primario | Usuario que selecciona reclamos y solicita la generación de rutas optimizadas |
| **Agente Operativo** | Primario | Usuario de campo que consulta rutas y actualiza resultados de intervención |
| **Cuadrilla** | Primario | Equipo operativo que ejecuta y reporta intervenciones sobre rutas asignadas |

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
| UC10 | Consultar estado del reclamo | El ciudadano puede consultar por WhatsApp con el código de seguimiento. El bot verifica el número remitente y devuelve solo el estado público del reclamo. |
| UC11 | Gestionar reclamos | El administrador puede ver, filtrar y resolver reclamos en el backoffice |
| UC12 | Solicitar aclaración de datos | El asistente pide precisión cuando faltan datos obligatorios o hay ambigüedad |
| UC13 | Adjuntar evidencia (foto/video) | El ciudadano agrega evidencia visual opcional para mejorar la trazabilidad |
| UC14 | Derivar a operador humano | Un operador interviene cuando el caso requiere validación manual |
| UC15 | Notificar por canal alternativo | Si falla el canal principal, se envía confirmación por otro canal disponible |
| UC16 | Marcar prioridad crítica | El sistema eleva prioridad automáticamente por términos de urgencia |
| CU-005-001 | Seleccionar reclamos para recorrido | El responsable de área selecciona reclamos geolocalizados para conformar una ruta de trabajo |
| CU-005-002 | Generar ruta optimizada de trabajo | El sistema ordena el recorrido sugerido y genera una ruta operativa optimizada |
| CU-005-003 | Consultar ruta asignada | Agente operativo o cuadrilla visualizan ruta, orden de intervención y detalle de reclamos |
| CU-005-004 | Actualizar reclamos desde recorrido operativo | El equipo de campo registra avances, resolución o imposibilidad de intervención |
| CU-005-005 | Adjuntar evidencia de resolución | Se adjunta evidencia (foto/video/documento) asociada a la intervención realizada |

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
| CU-005-001 → CU-005-002 | `<<include>>` | Con la selección confirmada de reclamos, se solicita calcular la ruta optimizada |
| CU-005-002 → CU-005-003 | `<<include>>` | Al generarse la ruta, queda disponible para consulta operativa |
| CU-005-004 → CU-005-003 | `<<include>>` | Para actualizar un reclamo, primero debe consultarse la ruta asignada |
| CU-005-005 → CU-005-004 | `<<extend>>` | Se activa cuando la intervención requiere adjuntar evidencia de resolución |

---

## Validación de Requisito

- Relaciones `<<include>>`: **10**
- Relaciones `<<extend>>`: **8**
- Casos de uso core cubiertos:
  - **Core 1**: UC7 - Crear reclamo persistido
  - **Core 2**: CU-005-002 - Generar ruta optimizada de trabajo
