# Diagrama de Dominio

## Descripción

Representa **todas las entidades del mundo real** del dominio de SmartService, considerado como un sistema completo. No incluye clases de código ni artefactos técnicos, sino los conceptos del negocio, sus atributos y cómo se relacionan entre sí.

---

## PlantUML

```plantuml
@startuml dominio

skinparam classAttributeIconSize 0
skinparam classFontStyle bold
skinparam linetype ortho
skinparam nodesep 60
skinparam ranksep 80

' ─────────────────────────────────────────
' ENTIDADES DEL DOMINIO
' ─────────────────────────────────────────

class Ciudadano {
  contactKey : String
  correo : String
  dni : String
}

class Canal {
  tipo : CanalTipo
}

class Conversacion {
  fase : FaseConversacion
  greeted : Boolean
  updatedAt : DateTime
}

class MensajeConversacion {
  origen : OrigenMensaje
  texto : String
  creadoEn : DateTime
}

class Reclamo {
  id : UUID
  correlationId : String
  problema : String
  estado : EstadoReclamo
  categoria : CategoriaReclamo
  prioridad : PrioridadReclamo
  creadoEn : DateTime
}

class MensajeHistorial {
  origen : OrigenMensaje
  texto : String
  creadoEn : DateTime
}

class UbicacionGeografica {
  direccionTexto : String
  lat : Float
  lng : Float
  pais : String
  provincia : String
  localidad : String
}

class ZonaDeServicio {
  nombre : String
  paisesHabilitados : String[]
  areasAdministrativas : String[]
}

class AsistenteIA {
  modelo : String
  prompt : String
}

class ServicioGeocodificacion {
  proveedor : String
  apiUrl : String
}

' ─────────────────────────────────────────
' ENUMERACIONES (como notas)
' ─────────────────────────────────────────

note bottom of Canal
  CanalTipo:
  whatsapp | web | email
  instagram | facebook
  manual | other
end note

note bottom of Conversacion
  FaseConversacion:
  greeting | collecting_data
  confirming | ready_for_claim_creation
  done
end note

note right of Reclamo
  EstadoReclamo:
  pendiente | en_proceso
  resuelto | rechazado | cerrado

  CategoriaReclamo:
  agua_y_cloacas | alumbrado
  baches_y_pavimento | arbolado
  residuos | electricidad | gas
  transporte | infraestructura | otros

  PrioridadReclamo:
  alta | media | baja
end note

note right of MensajeHistorial
  OrigenMensaje:
  usuario | asistente
end note

' ─────────────────────────────────────────
' RELACIONES
' ─────────────────────────────────────────

' El ciudadano usa un canal para comunicarse
Ciudadano "1" --> "1..*" Canal : se comunica por

' El ciudadano mantiene una conversación activa
Ciudadano "1" *-- "0..1" Conversacion : mantiene

' La conversación acumula mensajes mientras se recolectan datos
Conversacion "1" *-- "1..*" MensajeConversacion : acumula

' La conversación es guiada por el asistente IA
AsistenteIA "1" --> "0..*" Conversacion : conduce

' Cuando todos los datos están completos, la conversación genera un reclamo
Conversacion "1" ..> "0..1" Reclamo : genera al completarse

' El reclamo guarda el historial de mensajes de la conversación
Reclamo "1" *-- "1..*" MensajeHistorial : preserva historial de

' El reclamo tiene una ubicación geográfica validada
Reclamo "1" --> "1" UbicacionGeografica : registra ubicación en

' La ubicación es obtenida a través del servicio de geocodificación
ServicioGeocodificacion "1" ..> "0..*" UbicacionGeografica : resuelve

' La ubicación es validada contra la zona de servicio habilitada
UbicacionGeografica "0..*" --> "1" ZonaDeServicio : es validada por

' Un ciudadano puede tener múltiples reclamos en el tiempo
Ciudadano "1" --> "0..*" Reclamo : realiza

@enduml
```

---

## Descripción de Entidades

| Entidad | Descripción |
|---|---|
| **Ciudadano** | Persona que reporta un problema. Se identifica por su `contactKey` (ej: número de teléfono) y el canal que utiliza |
| **Canal** | Medio de comunicación utilizado para interactuar con el sistema (WhatsApp, Web, Email, etc.) |
| **Conversacion** | Estado transitorio de la interacción activa con el ciudadano. Acumula datos parciales del reclamo a medida que avanza la conversación |
| **MensajeConversacion** | Cada turno de intercambio entre el ciudadano y el asistente durante la conversación activa |
| **AsistenteIA** | Entidad que representa el motor de inteligencia artificial que conduce la conversación, extrae datos y clasifica el reclamo |
| **Reclamo** | Registro formal y persistido del problema reportado, con categoría, prioridad, estado y ubicación validada |
| **MensajeHistorial** | Copia permanente de los mensajes de la conversación, vinculada al reclamo creado |
| **UbicacionGeografica** | Representación de la dirección con coordenadas exactas y componentes administrativos (país, provincia, localidad) |
| **ZonaDeServicio** | Define el área geográfica dentro de la cual el sistema acepta reclamos (ej: Funes y Santa Fe, Argentina) |
| **ServicioGeocodificacion** | Entidad externa (Google Maps) que convierte una dirección textual en coordenadas y datos geográficos estructurados |

---

## Relaciones Clave

| Relación | Tipo | Descripción |
|---|---|---|
| Ciudadano → Conversacion | **Composición** | La conversación pertenece al ciudadano; no existe sin él |
| Conversacion → MensajeConversacion | **Composición** | Los mensajes de la conversación no existen fuera de ella |
| Conversacion → Reclamo | **Dependencia** | La conversación genera el reclamo al completarse todos los datos requeridos |
| Reclamo → MensajeHistorial | **Composición** | El historial de mensajes no existe sin el reclamo; se elimina en cascada |
| Reclamo → UbicacionGeografica | **Asociación 1:1** | Todo reclamo tiene una única ubicación validada |
| UbicacionGeografica → ZonaDeServicio | **Asociación N:1** | Cada dirección es validada contra la zona habilitada antes de crear el reclamo |
| Ciudadano → Reclamo | **Asociación 1:N** | Un ciudadano puede tener múltiples reclamos a lo largo del tiempo |
| AsistenteIA → Conversacion | **Asociación 1:N** | El asistente puede conducir múltiples conversaciones simultáneamente |

