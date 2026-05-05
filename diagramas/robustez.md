# Diagrama de Robustez — CR-01: Crear Reclamo

## Requerimiento Core
**CR-01 — Crear Reclamo**: Un ciudadano envía mensajes por un canal (WhatsApp/Web), el asistente IA conduce la conversación hasta obtener todos los datos necesarios, valida la dirección geográficamente y persiste el reclamo con su historial de mensajes en la base de datos.

---

## Estereotipos utilizados

| Estereotipo | Símbolo | Descripción |
|---|---|---|
| **Actor** | `actor` | Entidad externa que inicia o recibe la interacción |
| **Boundary** | `boundary` | Interfaz de entrada/salida del sistema (controladores, buses, APIs externas) |
| **Control** | `control` | Componente con lógica de negocio u orquestación |
| **Entity** | `entity` | Almacenamiento o estado persistente |

---

## PlantUML

```plantuml
@startuml robustez-crear-reclamo

skinparam roundcorner 8
skinparam responseMessageBelowArrow true
skinparam sequenceArrowThickness 1.5
skinparam sequenceGroupBorderThickness 1
skinparam sequenceGroupBorderColor #999999
skinparam sequenceGroupBackgroundColor #f9f9f9

' ═══════════════════════════════════════
' ACTORES
' ═══════════════════════════════════════
actor "Ciudadano" as ciudadano

' ═══════════════════════════════════════
' BOUNDARIES — GATEWAY
' ═══════════════════════════════════════
boundary "InboundController\n[gateway]" as InboundController
boundary "NATS Bus" as NATS

' ═══════════════════════════════════════
' CONTROLS — GATEWAY
' ═══════════════════════════════════════
control "InboundService\n[gateway]" as InboundService

' ═══════════════════════════════════════
' ENTITIES — GATEWAY
' ═══════════════════════════════════════
entity "RedisService\n[gateway]\nidempotencia + debounce" as RedisGW

' ═══════════════════════════════════════
' BOUNDARIES — MS-AI
' ═══════════════════════════════════════
boundary "AiProcessController\n[ms-ai]" as AiProcessController

' ═══════════════════════════════════════
' CONTROLS — MS-AI
' ═══════════════════════════════════════
control "AiProcessService\n[ms-ai]" as AiProcessService
control "AiInterpreterService\n[ms-ai]" as AiInterpreterService

' ═══════════════════════════════════════
' ENTITIES — MS-AI
' ═══════════════════════════════════════
entity "RedisService\n[ms-ai]\nConversationState" as RedisAI

' ═══════════════════════════════════════
' BOUNDARIES — MS-GEO
' ═══════════════════════════════════════
boundary "GeoController\n[ms-geo]" as GeoController
boundary "Google Geocoding API\n[externo]" as GoogleAPI

' ═══════════════════════════════════════
' CONTROLS — MS-GEO
' ═══════════════════════════════════════
control "GeoService\n[ms-geo]" as GeoService

' ═══════════════════════════════════════
' BOUNDARIES — MS-RECLAMOS
' ═══════════════════════════════════════
boundary "ReclamosController\n[ms-reclamos]" as ReclamosController

' ═══════════════════════════════════════
' CONTROLS — MS-RECLAMOS
' ═══════════════════════════════════════
control "ReclamosService\n[ms-reclamos]" as ReclamosService

' ═══════════════════════════════════════
' ENTITIES — MS-RECLAMOS
' ═══════════════════════════════════════
entity "PrismaService\n[ms-reclamos]\nPostgreSQL" as PrismaService

' ═══════════════════════════════════════════════════════
' FLUJO PRINCIPAL — CR-01: Crear Reclamo
' ═══════════════════════════════════════════════════════

ciudadano -> InboundController : POST /api/inbound/messages\n{ channel, channelIdentity,\n  externalMessageId, messageText }

InboundController -> InboundService : handleInbound(InboundMessageDto)

InboundService -> InboundService : sanitizePayload(dto)

InboundService -> RedisGW : checkIdempotency\n(key: gateway:inbound:{externalMessageId})
RedisGW --> InboundService : existe? → descartar mensaje duplicado

InboundService -> RedisGW : scheduleDebounce\n(key: gateway:debounce:{contactKey})\nacumular mensajes del canal

note right of InboundService
  Espera el window de debounce
  (ej: 2000ms para WhatsApp)
  antes de despachar a ms-ai
end note

InboundService -> NATS : emit: ai.process-inbound-message\n{ contactKey, canal, mensajes[] }

NATS -> AiProcessController : deliver: ai.process-inbound-message

AiProcessController -> AiProcessService : processInboundMessage(payload)

AiProcessService -> RedisAI : getConversationState\n(key: ai:conv:{contactKey})
RedisAI --> AiProcessService : ConversationState\n(existente o nuevo)

AiProcessService -> AiInterpreterService : interpret(mensajes[], state)

AiInterpreterService -> AiInterpreterService : llamada a OpenAI GPT-4o-mini\n→ JSON estructurado:\n{ phase, respuesta,\n  correo, dni, problema,\n  direccion, categoria, prioridad }

AiInterpreterService --> AiProcessService : InterpretResult

AiProcessService -> AiProcessService : actualizar ConversationState\n(fase, datos extraídos, mensajes[])

AiProcessService -> RedisAI : saveConversationState\n(key: ai:conv:{contactKey}, TTL: 24h)

' ─────────────────────────────────────
' BIFURCACIÓN: ¿Faltan datos?
' ─────────────────────────────────────
group Faltan datos del reclamo [phase != ready_for_claim_creation]

  AiProcessService --> AiProcessController : AiResponse\n{ respuesta: "siguiente pregunta..." }
  AiProcessController --> NATS : reply con respuesta parcial
  NATS --> InboundService : respuesta del asistente
  InboundService -> InboundController : emitChannelResponse(contactKey, texto)
  InboundController --> ciudadano : mensaje del asistente\n(próxima pregunta)

end

' ─────────────────────────────────────
' TODOS LOS DATOS COMPLETOS
' ─────────────────────────────────────
group Datos completos [phase == ready_for_claim_creation]

  ' — Paso 1: Geocodificación —
  AiProcessService -> NATS : request: geo.geocode-address\n{ address: state.direccion }
  NATS -> GeoController : deliver: geo.geocode-address

  GeoController -> GeoService : geocodeAddress(address)
  GeoService -> GoogleAPI : GET /geocode/json?address=...&key=...
  GoogleAPI --> GeoService : results[]\n{ lat, lng, address_components[] }
  GeoService -> GeoService : extractAddressComponents()\n→ { country, adminArea, locality }
  GeoService --> GeoController : GeocodeResult\n{ lat, lng, addressComponents }
  GeoController --> NATS : reply con GeocodeResult
  NATS --> AiProcessService : GeocodeResult

  ' — Paso 2: Validación de zona —
  AiProcessService -> AiProcessService : isWithinServiceArea(geocodeResult)\nverifica:\n  country ∈ GEO_ALLOWED_COUNTRIES\n  adminArea ∈ GEO_ALLOWED_ADMIN_AREAS

  ' ─────────────────────────────
  ' SUB-BIFURCACIÓN: Zona válida vs inválida
  ' ─────────────────────────────
  group Dirección fuera del área de servicio

    AiProcessService -> RedisAI : limpiar state.direccion
    AiProcessService --> AiProcessController : AiResponse { status: "address_out_of_service_area",\n  respuesta: "Dirección fuera del área..." }
    AiProcessController --> NATS : reply
    NATS --> InboundService : respuesta
    InboundService -> InboundController : emitChannelResponse
    InboundController --> ciudadano : "La dirección está fuera\ndel área de servicio.\nIngresá una dirección en\nFunes o Santa Fe."

  end

  group Dirección válida dentro del área

    ' — Paso 3: Persistencia del reclamo —
    AiProcessService -> NATS : request: reclamos.create\n{ correlationId, contactKey, canal,\n  correo, dni, problema, direccion,\n  lat, lng, categoria, prioridad,\n  mensajes[] }

    NATS -> ReclamosController : deliver: reclamos.create

    ReclamosController -> ReclamosService : create(CreateReclamoDto)

    ReclamosService -> PrismaService : $transaction:\n  reclamo.create({ ...datos })\n  mensajeHistorial.createMany([...mensajes])

    PrismaService --> ReclamosService : Reclamo { id, creadoEn, ... }

    ReclamosService --> ReclamosController : ReclamoResponseDto\n{ reclamoId, status: "created",\n  createdAt, data: { categoria,\n  prioridad, lat, lng } }

    ReclamosController --> NATS : reply con ReclamoResponseDto
    NATS --> AiProcessService : ReclamoResponseDto

    ' — Paso 4: Confirmación al ciudadano —
    AiProcessService -> RedisAI : marcar state.phase = "done"
    AiProcessService --> AiProcessController : AiResponse\n{ respuesta: "Tu reclamo fue creado.\nID: {reclamoId}" }
    AiProcessController --> NATS : reply
    NATS --> InboundService : respuesta final
    InboundService -> InboundController : emitChannelResponse(contactKey, texto)
    InboundController --> ciudadano : "Tu reclamo fue creado\ncorrectamente. ID: <uuid>"

  end

end

@enduml
```

---

## Componentes identificados

| Componente | Estereotipo | Microservicio | Responsabilidad en CR-01 |
|---|---|---|---|
| **InboundController** | Boundary | gateway | Punto de entrada HTTP; recibe el POST del ciudadano |
| **InboundService** | Control | gateway | Sanitiza, verifica idempotencia, aplica debounce, despacha a NATS |
| **RedisService [gateway]** | Entity | gateway | Almacena claves de idempotencia y estado de debounce por canal |
| **NATS Bus** | Boundary | infraestructura | Bus de mensajería; enruta request/reply entre microservicios |
| **AiProcessController** | Boundary | ms-ai | Suscriptor NATS; recibe y devuelve mensajes al bus |
| **AiProcessService** | Control | ms-ai | Máquina de estados conversacional; orquesta geocodificación y creación |
| **AiInterpreterService** | Control | ms-ai | Extrae datos del reclamo usando OpenAI GPT-4o-mini |
| **RedisService [ms-ai]** | Entity | ms-ai | Persiste el `ConversationState` con TTL de 24hs |
| **GeoController** | Boundary | ms-geo | Suscriptor NATS; recibe solicitudes de geocodificación |
| **GeoService** | Control | ms-geo | Llama a Google Geocoding API y extrae componentes de dirección |
| **Google Geocoding API** | Boundary | externo | Convierte dirección textual en lat/lng + componentes administrativos |
| **ReclamosController** | Boundary | ms-reclamos | Suscriptor NATS; recibe el payload de creación de reclamo |
| **ReclamosService** | Control | ms-reclamos | Valida y persiste el reclamo + historial de mensajes en DB |
| **PrismaService** | Entity | ms-reclamos | Ejecuta la transacción en PostgreSQL (reclamos + mensajes_historial) |

---

## Flujo de datos del requerimiento core

```
Ciudadano
  │ POST /api/inbound/messages
  ▼
InboundController ──► InboundService
                           │ checkIdempotency ──► RedisService[gw]
                           │ scheduleDebounce ──► RedisService[gw]
                           │ emit: ai.process-inbound-message
                           ▼
                         NATS
                           │
                           ▼
                    AiProcessController ──► AiProcessService
                                                │ getState ──► RedisService[ai]
                                                │ interpret ──► AiInterpreterService ──► OpenAI
                                                │ saveState ──► RedisService[ai]
                                                │
                                      [faltan datos] ──► respuesta parcial al ciudadano
                                                │
                                      [datos completos]
                                                │ request: geo.geocode-address
                                                ▼
                                              NATS ──► GeoController ──► GeoService ──► Google Maps
                                                │                                           │
                                                │◄──────────────── GeocodeResult ───────────┘
                                                │
                                      [zona inválida] ──► pide nueva dirección
                                                │
                                      [zona válida]
                                                │ request: reclamos.create
                                                ▼
                                              NATS ──► ReclamosController ──► ReclamosService
                                                                                    │ $transaction
                                                                                    ▼
                                                                              PrismaService ──► PostgreSQL
                                                │◄──── ReclamoResponseDto { reclamoId } ────────────────┘
                                                ▼
                                     confirmación al ciudadano
```


---

## PlantUML

```plantuml
@startuml robustez

skinparam sequenceArrowThickness 1.5
skinparam roundcorner 8
skinparam responseMessageBelowArrow true
skinparam sequenceGroupBorderThickness 1

actor "Ciudadano\n(WhatsApp/Web)" as ciudadano

boundary "HTTP API\n(InboundController)" as httpApi
control "InboundService\n(Gateway)" as inboundSvc
entity "Redis\n(Idempotencia\n+ Debounce)" as redis

boundary "NATS Bus" as nats

control "AiProcessService\n(ms-ai)" as aiSvc
control "AiInterpreterService\n(OpenAI)" as aiInterpreter
entity "Redis\n(ConversationState)" as redisAi

control "GeoService\n(ms-geo)" as geoSvc
boundary "Google Geocoding\nAPI" as googleApi

control "ReclamosService\n(ms-reclamos)" as reclamosSvc
entity "PostgreSQL\n(Reclamos + Mensajes)" as db

' ─────────────────────────────────────────
' FLUJO PRINCIPAL
' ─────────────────────────────────────────

ciudadano -> httpApi : POST /api/inbound/messages\n{ channel, channelIdentity,\n  messageText, externalMessageId }

httpApi -> inboundSvc : sanitizePayload()\nvalidar DTO

inboundSvc -> redis : checkIdempotency(externalMessageId)
redis --> inboundSvc : duplicado? → descartar

inboundSvc -> redis : scheduleDebounce(contactKey)\nacumular mensajes

note right of inboundSvc
  Espera debounce (ej: 2000ms WhatsApp)
  antes de despachar a ms-ai
end note

inboundSvc -> nats : emit: ai.process-inbound-message\n{ contactKey, canal, mensajes[] }

nats -> aiSvc : recibe tópico

aiSvc -> redisAi : getConversationState(contactKey)
redisAi --> aiSvc : ConversationState (o nuevo)

aiSvc -> aiInterpreter : interpret(mensajes, state)
aiInterpreter -> aiInterpreter : llamada a OpenAI GPT-4o-mini\n→ JSON estructurado\n(fase, datos, categoria, prioridad)

aiInterpreter --> aiSvc : InterpretResult

aiSvc -> aiSvc : actualizar estado\n(correo, dni, problema,\ndirección, categoria, prioridad)

aiSvc -> redisAi : saveConversationState(state)

alt Estado: faltan datos
  aiSvc --> nats : respuesta con\n"siguiente pregunta"
  nats --> inboundSvc : respuesta
  inboundSvc --> ciudadano : mensaje asistente
end

alt Estado: ready_for_claim_creation
  aiSvc -> nats : request: geo.geocode-address\n{ address: state.direccion }
  nats -> geoSvc : recibe tópico

  geoSvc -> googleApi : GET /geocode/json?address=...
  googleApi --> geoSvc : lat, lng, addressComponents

  geoSvc --> nats : { lat, lng, country,\n  adminArea, locality }
  nats --> aiSvc : GeocodeResult

  aiSvc -> aiSvc : isWithinServiceArea(geocodeResult)\nverifica GEO_ALLOWED_COUNTRIES\ny GEO_ALLOWED_ADMIN_AREAS

  alt Dirección válida
    aiSvc -> nats : request: reclamos.create\n{ ...state, lat, lng, mensajes[] }
    nats -> reclamosSvc : recibe tópico

    reclamosSvc -> db : $transaction:\n  reclamo.create()\n  mensajes_historial.create()

    db --> reclamosSvc : Reclamo { id, ... }

    reclamosSvc --> nats : ReclamoResponseDto\n{ reclamoId, status: "created", ... }
    nats --> aiSvc : respuesta

    aiSvc --> nats : respuesta con confirmación
    nats --> inboundSvc : mensaje final
    inboundSvc --> ciudadano : "Tu reclamo fue creado.\nID: <uuid>"

  else Dirección fuera del área
    aiSvc -> redisAi : limpiar direccion del state
    aiSvc --> nats : respuesta "fuera de área"
    nats --> inboundSvc : mensaje
    inboundSvc --> ciudadano : "La dirección está fuera\ndel área de servicio.\nIngresá una dirección en\nFunes o Santa Fe."
  end
end

@enduml
```

---

## Flujo Resumido

```
Ciudadano
  → [Boundary] HTTP API (Gateway)
    → [Control] InboundService
      → [Entity] Redis (idempotencia + debounce)
      → [Boundary] NATS
        → [Control] AiProcessService (ms-ai)
          → [Entity] Redis (ConversationState)
          → [Control] AiInterpreterService → OpenAI
          → [Boundary] NATS → [Control] GeoService (ms-geo)
            → [Boundary] Google Geocoding API
          → [Boundary] NATS → [Control] ReclamosService (ms-reclamos)
            → [Entity] PostgreSQL (reclamos + mensajes_historial)
```

---

## Notas Importantes

| Componente | Mecanismo | Propósito |
|---|---|---|
| **InboundService / Redis** | Idempotencia por `externalMessageId` | Evitar procesar el mismo mensaje dos veces (TTL: 24hs) |
| **InboundService / Redis** | Debounce por `contactKey` | Acumular múltiples mensajes enviados en rápida sucesión antes de despachar a IA |
| **AiProcessService / Redis** | Estado de conversación | Persistir el progreso de la conversación entre mensajes (TTL: 24hs) |
| **AiProcessService** | Máquina de estados | Controla las fases: `greeting` → `collecting_data` → `confirming` → `done` |
| **ReclamosService / PostgreSQL** | Transacción | Garantiza atomicidad al crear el reclamo y su historial de mensajes |
