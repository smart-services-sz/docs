# Diagrama de Dominio - SmartService

## Descripción

El diagrama de dominio representa los principales conceptos del negocio que intervienen en el flujo actual de SmartService. A diferencia del diagrama de clases, no incluye controladores, servicios técnicos, DTOs, adapters, bases de datos ni patrones de diseño, sino las entidades conceptuales del problema que el sistema administra.

El modelo se centra en el proceso mediante el cual un ciudadano se comunica por un canal digital, mantiene una conversación asistida, aporta los datos necesarios del problema y, finalmente, genera un reclamo formal con ubicación geográfica, categoría, prioridad, estado e historial de mensajes.

Este diagrama se encuentra alineado con el diseño actual de la aplicación, cuyo flujo principal contempla la recepción de mensajes por WhatsApp, consolidación de entrada, interpretación mediante inteligencia artificial, validación de datos, geocodificación de dirección y creación persistida del reclamo.

---

## PlantUML

```plantuml
@startuml dominio_smartservice_mvp

skinparam classAttributeIconSize 0
skinparam classFontStyle bold
skinparam linetype ortho
skinparam nodesep 70
skinparam ranksep 80
hide methods

title Diagrama de Dominio - SmartService

' ======================================================
' ENTIDADES DEL DOMINIO
' ======================================================

class Ciudadano {
  contactKey : String
  nombre : String
  telefono : String
  dni : String
  correo : String
}

class CanalAtencion {
  tipo : CanalTipo
  activo : Boolean
}

class IdentidadCanal {
  idExterno : String
  telefono : String
  nombreMostrado : String
}

class VentanaRespuesta {
  inicio : DateTime
  fin : DateTime
  estado : EstadoVentana
}

class Conversacion {
  contactKey : String
  fase : FaseConversacion
  saludoRealizado : Boolean
  problema : String
  direccion : String
  categoriaSugerida : CategoriaReclamo
  prioridadSugerida : PrioridadReclamo
  actualizadaEn : DateTime
}

class MensajeConversacion {
  origen : OrigenMensaje
  texto : String
  creadoEn : DateTime
}

class Reclamo {
  id : UUID
  codigoSeguimiento : String
  correlationId : String
  contactKey : String
  canal : CanalTipo
  problema : String
  direccion : String
  categoria : CategoriaReclamo
  prioridad : PrioridadReclamo
  estado : EstadoReclamo
  creadoEn : DateTime
}

class MensajeHistorial {
  origen : OrigenMensaje
  texto : String
  creadoEn : DateTime
  metadata : Json
}

class UbicacionGeografica {
  direccionTexto : String
  latitud : Float
  longitud : Float
  pais : String
  provincia : String
  localidad : String
  validada : Boolean
}

class ZonaServicio {
  nombre : String
  paisesHabilitados : String[]
  areasAdministrativas : String[]
}

class InterpretacionIA {
  problemaDetectado : String
  direccionDetectada : String
  categoriaSugerida : CategoriaReclamo
  prioridadSugerida : PrioridadReclamo
  confianza : Float
}

class AsistenteIA <<servicio externo>> {
  modelo : String
  proveedor : String
}

class ServicioGeocodificacion <<servicio externo>> {
  proveedor : String
}

' ======================================================
' ENUMERACIONES COMO NOTAS
' ======================================================

note bottom of CanalAtencion
  CanalTipo:
  whatsapp
  web
  manual
  email
  instagram
  facebook
  other
end note

note bottom of VentanaRespuesta
  EstadoVentana:
  abierta
  cerrada
  expirada
end note

note bottom of Conversacion
  FaseConversacion:
  awaiting_identity_and_claim
  collecting_claim_data
  closed
end note

note right of Reclamo
  EstadoReclamo:
  pendiente
  en_proceso
  resuelto
  rechazado
  cerrado

  CategoriaReclamo:
  alumbrado
  poda
  obra_publica
  zanjeo
  desmalezamiento
  higiene_urbana
  residuos
  transito
  otros

  PrioridadReclamo:
  baja
  media
  alta
  critica
end note

note bottom of MensajeConversacion
  OrigenMensaje:
  usuario
  asistente
  sistema
end note

' ======================================================
' RELACIONES
' ======================================================

Ciudadano "1" --> "1..*" CanalAtencion : se comunica por
CanalAtencion "1" *-- "1" IdentidadCanal : identifica al contacto
CanalAtencion "1" *-- "0..1" VentanaRespuesta : posee

Ciudadano "1" --> "0..*" Conversacion : mantiene
Conversacion "1" *-- "1..*" MensajeConversacion : acumula

AsistenteIA "1" ..> "0..*" Conversacion : asiste
AsistenteIA "1" ..> "0..*" InterpretacionIA : genera

Conversacion "1" --> "0..*" InterpretacionIA : recibe
Conversacion "0..1" ..> "0..1" Reclamo : genera al completarse

Ciudadano "1" --> "0..*" Reclamo : realiza

Reclamo "1" *-- "1" UbicacionGeografica : registra ubicación
Reclamo "1" *-- "0..*" MensajeHistorial : preserva historial
Reclamo "0..*" --> "1" ZonaServicio : pertenece a

UbicacionGeografica "0..*" --> "1" ZonaServicio : se valida contra
ServicioGeocodificacion "1" ..> "0..*" UbicacionGeografica : geocodifica

@enduml
```

---

## Justificación del modelo

Este diagrama representa el dominio actual de SmartService sin incorporar componentes que pertenecen al diseño técnico o a módulos futuros.

| Concepto incluido           | Motivo                                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Ciudadano**               | Representa a la persona que inicia el reclamo.                                                               |
| **CanalAtencion**           | Representa el medio por el cual ingresa la interacción, principalmente WhatsApp o web.                       |
| **IdentidadCanal**          | Modela la identidad externa del ciudadano dentro del canal, como número de teléfono o identificador externo. |
| **VentanaRespuesta**        | Representa la ventana temporal de respuesta del canal, especialmente relevante en WhatsApp.                  |
| **Conversacion**            | Representa el estado transitorio donde se recolectan los datos necesarios antes de crear el reclamo.         |
| **MensajeConversacion**     | Representa cada mensaje intercambiado durante la conversación activa.                                        |
| **AsistenteIA**             | Representa el servicio externo que interpreta el mensaje y asiste la clasificación.                          |
| **InterpretacionIA**        | Representa el resultado conceptual de la IA: problema, dirección, categoría, prioridad y confianza.          |
| **Reclamo**                 | Es la entidad central del dominio. Representa el problema formalmente registrado.                            |
| **MensajeHistorial**        | Conserva los mensajes relevantes una vez creado el reclamo.                                                  |
| **UbicacionGeografica**     | Representa dirección, coordenadas y datos territoriales del reclamo.                                         |
| **ZonaServicio**            | Define el área donde el sistema acepta reclamos.                                                             |
| **ServicioGeocodificacion** | Representa el servicio externo utilizado para convertir direcciones en coordenadas.                          |

---

## Elementos que no se incluyen en el dominio actual

| Elemento                                                               | Motivo de exclusión                                                                                                                                                                                                   |
| ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **WebhooksController**                                                 | Es una clase técnica del diagrama de clases, no una entidad del dominio.                                                                                                                                              |
| **WebhooksService**                                                    | Es un servicio de aplicación, no un concepto del mundo real del negocio.                                                                                                                                              |
| **InboundService**                                                     | Representa lógica técnica de recepción y consolidación de mensajes.                                                                                                                                                   |
| **DTOs**                                                               | Son estructuras de transferencia de datos, no entidades del dominio.                                                                                                                                                  |
| **RedisService / Redis**                                               | Pertenece a infraestructura técnica.                                                                                                                                                                                  |
| **NatsClientProxy / NATS**                                             | Pertenece a integración y mensajería técnica.                                                                                                                                                                         |
| **PrismaService / PrismaClient / PrismaPg**                            | Pertenece a persistencia e infraestructura.                                                                                                                                                                           |
| **Handlers de Chain of Responsibility**                                | Representan un patrón de diseño aplicado al procesamiento, no entidades del dominio.                                                                                                                                  |
| **Strategies de seguridad**                                            | Representan reglas técnicas de validación, no entidades principales del dominio.                                                                                                                                      |
| **Controllers y Services de NestJS**                                   | Deben permanecer solo en el diagrama de clases.                                                                                                                                                                       |
| **Rutas operativas, reportes, usuarios municipales, roles y permisos** | Pertenecen al alcance funcional ampliado, pero no aparecen todavía como núcleo del diseño actual de clases. Pueden incorporarse en una versión futura del dominio cuando el diagrama de clases también los contemple. |

---

## Relación con el diagrama de clases

El diagrama de dominio queda alineado con el diagrama de clases de la siguiente manera:

| Diagrama de dominio         | Diagrama de clases                                             |
| --------------------------- | -------------------------------------------------------------- |
| **CanalAtencion**           | `ChannelType`, `CreateInboundMessageDto`, `ClaimCanal`         |
| **IdentidadCanal**          | `ChannelIdentityDto`                                           |
| **VentanaRespuesta**        | `ResponseWindowDto`                                            |
| **Conversacion**            | `ConversationState`                                            |
| **MensajeConversacion**     | `MensajeEntry`                                                 |
| **AsistenteIA**             | `AiInterpreterService`, `AiProcessService`                     |
| **InterpretacionIA**        | Resultado conceptual de `parseClaimText`                       |
| **UbicacionGeografica**     | `GeocodeAddressDto`, `GeoService`, `GoogleGeocodingAPI`        |
| **ServicioGeocodificacion** | `IGeoCodingProvider`, `GeoService`, `GoogleGeocodingAPI`       |
| **Reclamo**                 | `Reclamo`, `CreateReclamoDto`, `ReclamosService`               |
| **MensajeHistorial**        | `MensajeHistorial`, `MensajeHistorialDto`                      |
| **ZonaServicio**            | Validación territorial realizada sobre la ubicación geográfica |

---

## Lectura conceptual

El flujo del dominio puede leerse de la siguiente manera:

Un **Ciudadano** se comunica mediante un **Canal de Atención**, como WhatsApp o formulario web. Ese canal posee una **Identidad de Canal**, que permite reconocer al ciudadano dentro del medio utilizado, y puede contar con una **Ventana de Respuesta** para controlar la posibilidad de contestar dentro del plazo permitido.

A partir del mensaje recibido, el sistema mantiene una **Conversación**, en la cual se acumulan los **Mensajes de Conversación** necesarios para comprender el problema, solicitar datos faltantes y avanzar hasta contar con información suficiente.

La conversación es asistida por un **Asistente de Inteligencia Artificial**, que genera una **Interpretación IA** con el problema detectado, dirección, categoría sugerida y prioridad sugerida. Cuando la conversación reúne los datos mínimos requeridos, genera un **Reclamo** formal.

El **Reclamo** queda identificado mediante un código de seguimiento, contiene la descripción del problema, canal de ingreso, categoría, prioridad, estado y dirección. Además, conserva un **Mensaje de Historial** con los mensajes relevantes de la conversación.

La dirección del reclamo se transforma en una **Ubicación Geográfica** mediante un **Servicio de Geocodificación**. Esa ubicación se valida contra una **Zona de Servicio**, que define el área territorial habilitada para aceptar reclamos.

De esta forma, el dominio representa el proceso completo actualmente modelado por la aplicación: recepción del mensaje, conversación, interpretación, geocodificación, creación del reclamo e historial.
