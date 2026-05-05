# Diagrama de Clases

## Descripción

Muestra el sistema SmartService como un todo, con todos sus módulos, clases y las relaciones estructurales entre ellos. Cada microservicio se representa como un paquete. Se aplican las relaciones UML formales: herencia, realización, composición, agregación, dependencia y asociación.

---

## Convención de Relaciones

| Relación | Notación PlantUML | Significado |
|---|---|---|
| Herencia / Extensión | `<\|--` | La clase hija extiende a la clase padre |
| Realización (interfaz) | `<\|..` | Implementa una interfaz |
| Composición | `*--` | El hijo no existe sin el padre (ciclo de vida compartido) |
| Agregación | `o--` | Relación "tiene un", pero el hijo puede existir independientemente |
| Dependencia | `..>` | Una clase usa a otra (método, parámetro, tipo retornado) |
| Asociación directa | `-->` | Referencia directa unidireccional |

---

## PlantUML

```plantuml
@startuml clases-sistema

skinparam classAttributeIconSize 0
skinparam classFontStyle bold
skinparam linetype ortho
skinparam nodesep 40
skinparam ranksep 60
skinparam packageStyle rectangle

' ═══════════════════════════════════════════
' GATEWAY
' ═══════════════════════════════════════════
package "gateway" {

  class AppModule_GW <<Module>> {
  }

  class InboundModule <<Module>> {
  }

  class InboundController {
    + handleInbound(dto: InboundMessageDto): Promise<void>
  }

  class InboundService {
    - natsClient: ClientProxy
    - redisService: RedisService
    + handleInbound(dto: InboundMessageDto): Promise<void>
    - sanitizePayload(dto): SanitizedPayload
    - checkIdempotency(id: string): Promise<boolean>
    - scheduleDebounce(contactKey: string): void
    - consolidateAndDispatch(contactKey: string): Promise<void>
    - emitChannelResponse(contactKey: string, msg: string): void
  }

  class RedisService_GW <<Singleton>> {
    - client: Redis
    + get(key: string): Promise<string | null>
    + set(key: string, value: string, ttl?: number): Promise<void>
    + del(key: string): Promise<void>
  }

  class InboundMessageDto {
    + channel: string
    + channelIdentity: ChannelIdentityDto
    + externalMessageId: string
    + messageText: string
    + responseWindow: ResponseWindowDto
  }

}

' ═══════════════════════════════════════════
' MS-AI
' ═══════════════════════════════════════════
package "ms-ai" {

  class AppModule_AI <<Module>> {
  }

  class AiProcessModule <<Module>> {
  }

  class AiProcessController {
    + processInboundMessage(payload): Promise<AiResponse>
  }

  class AiProcessService {
    - redisService: RedisService
    - natsClient: ClientProxy
    - aiInterpreter: AiInterpreterService
    + processInboundMessage(payload): Promise<AiResponse>
    - getOrCreateState(contactKey: string): Promise<ConversationState>
    - saveState(contactKey: string, state: ConversationState): Promise<void>
    - isWithinServiceArea(geocode: GeocodeResult): boolean
    - makeMensaje(origen: string, texto: string): MensajeEntry
    - appendAsistente(state: ConversationState, texto: string): void
  }

  class AiInterpreterService {
    - openai: OpenAI
    + interpret(mensajes: MensajeEntry[], state: ConversationState): Promise<InterpretResult>
    - normalizeCategoria(raw: string): ClaimCategoria
    - normalizePrioridad(raw: string): ClaimPrioridad
  }

  class RedisService_AI <<Singleton>> {
    - client: Redis
    + get(key: string): Promise<string | null>
    + set(key: string, value: string, ttl?: number): Promise<void>
    + del(key: string): Promise<void>
  }

  class ConversationState {
    + contactKey: string
    + phase: string
    + greeted: boolean
    + correo?: string
    + dni?: string
    + problema?: string
    + direccion?: string
    + categoria?: ClaimCategoria
    + prioridad?: ClaimPrioridad
    + mensajes?: MensajeEntry[]
    + updatedAt: string
  }

  class MensajeEntry {
    + origen: string
    + texto: string
    + creadoEn: string
  }

  class InterpretResult {
    + phase: string
    + respuesta: string
    + correo?: string
    + dni?: string
    + problema?: string
    + direccion?: string
    + categoria?: ClaimCategoria
    + prioridad?: ClaimPrioridad
  }

}

' ═══════════════════════════════════════════
' MS-GEO
' ═══════════════════════════════════════════
package "ms-geo" {

  class AppModule_GEO <<Module>> {
  }

  class GeoModule <<Module>> {
  }

  class GeoController {
    + geocodeAddress(payload: GeocodeRequestDto): Promise<GeocodeResult>
  }

  class GeoService {
    - httpService: HttpService
    + geocodeAddress(address: string): Promise<GeocodeResult>
    - extractAddressComponents(components: any[]): AddressComponents
  }

  class GeocodeResult {
    + lat: number
    + lng: number
    + formattedAddress: string
    + addressComponents: AddressComponents
  }

  class AddressComponents {
    + country: string
    + adminArea: string
    + locality: string
  }

}

' ═══════════════════════════════════════════
' MS-RECLAMOS
' ═══════════════════════════════════════════
package "ms-reclamos" {

  class AppModule_RC <<Module>> {
  }

  class ReclamosModule <<Module>> {
  }

  class ReclamosController {
    + create(payload: CreateReclamoDto): Promise<ReclamoResponseDto>
  }

  class ReclamosService {
    - prisma: PrismaService
    + create(payload: CreateReclamoDto): Promise<ReclamoResponseDto>
  }

  class PrismaModule <<Module>> {
  }

  class PrismaClient {
    + reclamo: ReclamoDelegate
    + mensajeHistorial: MensajeHistorialDelegate
    + $transaction(fn): Promise<T>
  }

  class PrismaService <<Singleton>> {
    + $connect(): Promise<void>
    + $disconnect(): Promise<void>
  }

  interface OnModuleInit {
    + onModuleInit(): Promise<void>
  }

  interface OnModuleDestroy {
    + onModuleDestroy(): Promise<void>
  }

  class CreateReclamoDto {
    + correlationId: string
    + contactKey: string
    + canal: string
    + correo?: string
    + dni?: string
    + problema: string
    + direccion: string
    + lat: number
    + lng: number
    + categoria: string
    + prioridad: string
    + mensajes?: MensajeHistorialDto[]
  }

  class MensajeHistorialDto {
    + origen: string
    + texto: string
    + creadoEn?: string
    + metadata?: object
  }

  class ReclamoResponseDto {
    + id: string
    + correlationId: string
    + reclamoId: string
    + status: string
    + createdAt: string
    + data: object
  }

}

' ═══════════════════════════════════════════
' INFRAESTRUCTURA COMPARTIDA
' ═══════════════════════════════════════════
package "infraestructura" {
  database "Redis" as Redis
  database "PostgreSQL" as Postgres
  cloud "OpenAI API\n(gpt-4o-mini)" as OpenAI
  cloud "Google Geocoding\nAPI" as GoogleMaps
  queue "NATS\nMessage Bus" as NATS
}

' ─────────────────────────────────────────────────────────
' RELACIONES INTERNAS — GATEWAY
' ─────────────────────────────────────────────────────────
AppModule_GW *-- InboundModule : contiene
AppModule_GW *-- RedisService_GW : contiene (global)

InboundModule *-- InboundController : contiene
InboundModule *-- InboundService : contiene

InboundController --> InboundService : usa
InboundController ..> InboundMessageDto : recibe
InboundService ..> InboundMessageDto : procesa
InboundService --> RedisService_GW : usa

' ─────────────────────────────────────────────────────────
' RELACIONES INTERNAS — MS-AI
' ─────────────────────────────────────────────────────────
AppModule_AI *-- AiProcessModule : contiene
AppModule_AI *-- RedisService_AI : contiene (global)

AiProcessModule *-- AiProcessController : contiene
AiProcessModule *-- AiProcessService : contiene
AiProcessModule *-- AiInterpreterService : contiene

AiProcessController --> AiProcessService : usa
AiProcessService --> AiInterpreterService : usa
AiProcessService --> RedisService_AI : usa
AiProcessService o-- ConversationState : gestiona
ConversationState *-- MensajeEntry : contiene
AiInterpreterService ..> InterpretResult : produce

' ─────────────────────────────────────────────────────────
' RELACIONES INTERNAS — MS-GEO
' ─────────────────────────────────────────────────────────
AppModule_GEO *-- GeoModule : contiene
GeoModule *-- GeoController : contiene
GeoModule *-- GeoService : contiene

GeoController --> GeoService : usa
GeoService ..> GeocodeResult : produce
GeocodeResult *-- AddressComponents : contiene

' ─────────────────────────────────────────────────────────
' RELACIONES INTERNAS — MS-RECLAMOS
' ─────────────────────────────────────────────────────────
AppModule_RC *-- ReclamosModule : contiene
ReclamosModule *-- ReclamosController : contiene
ReclamosModule *-- ReclamosService : contiene
ReclamosModule *-- PrismaModule : importa

PrismaModule *-- PrismaService : provee

' Herencia: PrismaService extiende PrismaClient
PrismaClient <|-- PrismaService : extends

' Realización de interfaces NestJS
OnModuleInit <|.. PrismaService : implements
OnModuleDestroy <|.. PrismaService : implements

ReclamosController --> ReclamosService : usa
ReclamosService --> PrismaService : usa
ReclamosController ..> CreateReclamoDto : recibe
ReclamosService ..> CreateReclamoDto : procesa
ReclamosService ..> ReclamoResponseDto : produce
CreateReclamoDto *-- MensajeHistorialDto : contiene

' ─────────────────────────────────────────────────────────
' RELACIONES CROSS-SERVICIO (comunicación NATS)
' ─────────────────────────────────────────────────────────
InboundService ..> NATS : publica\nai.process-inbound-message
NATS ..> AiProcessController : entrega mensaje

AiProcessService ..> NATS : request\ngeo.geocode-address
NATS ..> GeoController : entrega mensaje

AiProcessService ..> NATS : request\nreclamos.create
NATS ..> ReclamosController : entrega mensaje

' ─────────────────────────────────────────────────────────
' RELACIONES CON INFRAESTRUCTURA
' ─────────────────────────────────────────────────────────
RedisService_GW ..> Redis : idempotencia\n+ debounce
RedisService_AI ..> Redis : conversation state
AiInterpreterService ..> OpenAI : GPT-4o-mini
GeoService ..> GoogleMaps : geocoding
PrismaService ..> Postgres : persistence

@enduml
```

---

## Descripción de Relaciones Clave

### Herencia
- `PrismaService` **extiende** `PrismaClient`: hereda todos los delegates de acceso a datos (`.reclamo`, `.mensajeHistorial`, `.$transaction`)

### Realización
- `PrismaService` **implementa** `OnModuleInit` y `OnModuleDestroy`: contrato del lifecycle de NestJS para conectar/desconectar el pool de DB

### Composición
- `AppModule_*` **contiene** sus módulos hijos: los módulos no tienen sentido fuera del contexto de su aplicación
- `ConversationState` **contiene** `MensajeEntry[]`: los mensajes de conversación son parte del estado
- `CreateReclamoDto` **contiene** `MensajeHistorialDto[]`: el historial es parte del payload de creación

### Agregación
- `AiProcessService` **gestiona** `ConversationState`: el estado es recuperado/guardado en Redis; existe independientemente del servicio

### Dependencia
- `InboundService` **→** `NATS` **→** `AiProcessController`: comunicación por mensajería, no por referencia directa
- `AiProcessService` **→** `NATS` **→** `GeoController` / `ReclamosController`: mismo patrón de request/reply

### Asociación directa
- `InboundController` **→** `InboundService`: inyección de dependencia NestJS
- `ReclamosService` **→** `PrismaService`: inyección de dependencia NestJS

skinparam classFontStyle bold
skinparam linetype ortho

package "gateway" {

  class AppModule {
    + imports: [ConfigModule, RedisModule,\n          NatsModule, InboundModule]
  }

  class InboundModule {
    + imports: [NatsModule, RedisModule]
    + controllers: [InboundController]
    + providers: [InboundService]
  }

  class InboundController {
    - inboundService: InboundService
    + handleInbound(dto: InboundMessageDto): Promise<void>
  }

  class InboundService {
    - natsClient: ClientProxy
    - redisService: RedisService
    - logger: Logger
    + handleInbound(dto: InboundMessageDto): Promise<void>
    - sanitizePayload(dto): SanitizedPayload
    - scheduleDebounce(contactKey, payload): void
    - consolidateAndDispatch(contactKey): Promise<void>
    - emitChannelResponse(contactKey, message): void
    - checkIdempotency(externalMessageId): Promise<boolean>
  }

  class RedisModule {
    + global: true
    + providers: [RedisService]
  }

  class RedisService {
    - client: Redis
    + get(key: string): Promise<string|null>
    + set(key, value, ttl?): Promise<void>
    + del(key: string): Promise<void>
  }

  class NatsModule {
    + global: true
    + exports: [ClientsModule]
  }

  class InboundMessageDto {
    + channel: string
    + channelIdentity: ChannelIdentityDto
    + externalMessageId: string
    + messageText: string
    + responseWindow: ResponseWindowDto
  }

}

' Relaciones estructurales
AppModule *-- InboundModule : contiene
AppModule *-- RedisModule : contiene
AppModule *-- NatsModule : contiene

InboundModule *-- InboundController : contiene
InboundModule *-- InboundService : contiene

InboundController --> InboundService : usa
InboundService ..> RedisService : depende de
InboundService ..> InboundMessageDto : recibe
InboundController ..> InboundMessageDto : recibe

@enduml
```

---

## PlantUML — ms-ai

```plantuml
@startuml clases-ms-ai

skinparam classAttributeIconSize 0
skinparam classFontStyle bold
skinparam linetype ortho

package "ms-ai" {

  class AppModule {
    + imports: [ConfigModule, RedisModule,\n          AiProcessModule]
  }

  class AiProcessModule {
    + imports: [RedisModule]
    + controllers: [AiProcessController]
    + providers: [AiProcessService, AiInterpreterService]
  }

  class AiProcessController {
    - aiProcessService: AiProcessService
    + processInboundMessage(payload): Promise<AiResponse>
  }

  class AiProcessService {
    - redisService: RedisService
    - natsClient: ClientProxy
    - aiInterpreter: AiInterpreterService
    - logger: Logger
    + processInboundMessage(payload): Promise<AiResponse>
    - getOrCreateState(contactKey): Promise<ConversationState>
    - saveState(contactKey, state): Promise<void>
    - isWithinServiceArea(geocode): boolean
    - makeMensaje(origen, texto): MensajeEntry
    - appendAsistente(state, texto): void
  }

  class AiInterpreterService {
    - openai: OpenAI
    - logger: Logger
    + interpret(mensajes, state): Promise<InterpretResult>
    - normalizeCategoria(raw): ClaimCategoria
    - normalizePrioridad(raw): ClaimPrioridad
  }

  class RedisService {
    - client: Redis
    + get(key): Promise<string|null>
    + set(key, value, ttl?): Promise<void>
    + del(key): Promise<void>
  }

  interface "ConversationState" as IConvState {
    contactKey: string
    phase: string
    greeted: boolean
    correo?: string
    dni?: string
    problema?: string
    direccion?: string
    categoria?: ClaimCategoria
    prioridad?: ClaimPrioridad
    mensajes?: MensajeEntry[]
    updatedAt: string
  }

  class MensajeEntry {
    + origen: 'usuario' | 'asistente'
    + texto: string
    + creadoEn: string
  }

  class InterpretResult {
    + phase: string
    + respuesta: string
    + correo?: string
    + dni?: string
    + problema?: string
    + direccion?: string
    + categoria?: ClaimCategoria
    + prioridad?: ClaimPrioridad
  }

}

AppModule *-- AiProcessModule : contiene

AiProcessModule *-- AiProcessController : contiene
AiProcessModule *-- AiProcessService : contiene
AiProcessModule *-- AiInterpreterService : contiene

AiProcessController --> AiProcessService : usa
AiProcessService --> AiInterpreterService : usa
AiProcessService ..> RedisService : depende de
AiProcessService ..> IConvState : gestiona
AiProcessService *-- MensajeEntry : crea y acumula
AiInterpreterService ..> InterpretResult : produce
IConvState *-- MensajeEntry : contiene

@enduml
```

---

## PlantUML — ms-geo

```plantuml
@startuml clases-ms-geo

skinparam classAttributeIconSize 0
skinparam classFontStyle bold
skinparam linetype ortho

package "ms-geo" {

  class AppModule {
    + imports: [ConfigModule, GeoModule]
  }

  class GeoModule {
    + controllers: [GeoController]
    + providers: [GeoService]
  }

  class GeoController {
    - geoService: GeoService
    + geocodeAddress(payload): Promise<GeocodeResult>
  }

  class GeoService {
    - httpService: HttpService
    - logger: Logger
    + geocodeAddress(address: string): Promise<GeocodeResult>
    - extractAddressComponents(components[]): AddressComponents
  }

  class GeocodeResult {
    + lat: number
    + lng: number
    + formattedAddress: string
    + addressComponents: AddressComponents
  }

  class AddressComponents {
    + country: string
    + adminArea: string
    + locality: string
  }

}

AppModule *-- GeoModule : contiene
GeoModule *-- GeoController : contiene
GeoModule *-- GeoService : contiene
GeoController --> GeoService : usa
GeoService ..> GeocodeResult : produce
GeocodeResult *-- AddressComponents : contiene

@enduml
```

---

## PlantUML — ms-reclamos

```plantuml
@startuml clases-ms-reclamos

skinparam classAttributeIconSize 0
skinparam classFontStyle bold
skinparam linetype ortho

package "ms-reclamos" {

  class AppModule {
    + imports: [ConfigModule, ReclamosModule]
  }

  class ReclamosModule {
    + imports: [PrismaModule]
    + controllers: [ReclamosController]
    + providers: [ReclamosService]
  }

  class ReclamosController {
    - reclamosService: ReclamosService
    + create(payload: CreateReclamoDto): Promise<ReclamoResponseDto>
  }

  class ReclamosService {
    - prisma: PrismaService
    - logger: Logger
    + create(payload: CreateReclamoDto): Promise<ReclamoResponseDto>
  }

  class PrismaModule {
    + providers: [PrismaService]
    + exports: [PrismaService]
  }

  class PrismaService {
    + $connect(): Promise<void>
    + $disconnect(): Promise<void>
    + $transaction(fn): Promise<T>
  }

  class PrismaClient {
    + reclamo: ReclamoDelegate
    + mensajeHistorial: MensajeHistorialDelegate
  }

  class OnModuleInit <<interface>> {
    + onModuleInit(): Promise<void>
  }

  class OnModuleDestroy <<interface>> {
    + onModuleDestroy(): Promise<void>
  }

  class CreateReclamoDto {
    + correlationId: string
    + contactKey: string
    + canal: ClaimCanal
    + correo?: string
    + dni?: string
    + problema: string
    + direccion: string
    + lat: number
    + lng: number
    + categoria: ClaimCategoria
    + prioridad: ClaimPrioridad
    + mensajes?: MensajeHistorialDto[]
  }

  class MensajeHistorialDto {
    + origen: 'usuario' | 'asistente'
    + texto: string
    + creadoEn?: string
    + metadata?: object
  }

  class ReclamoResponseDto {
    + id: string
    + correlationId: string
    + reclamoId: string
    + status: string
    + createdAt: string
    + data: object
  }

}

' Herencia: PrismaService extiende PrismaClient
PrismaClient <|-- PrismaService : extends

' Realizaciones de interfaces
OnModuleInit <|.. PrismaService : implements
OnModuleDestroy <|.. PrismaService : implements

' Estructura del módulo
AppModule *-- ReclamosModule : contiene
ReclamosModule *-- ReclamosController : contiene
ReclamosModule *-- ReclamosService : contiene
ReclamosModule *-- PrismaModule : importa

' Composición: ReclamosModule depende de PrismaModule
PrismaModule *-- PrismaService : provee

' Dependencias
ReclamosController --> ReclamosService : usa
ReclamosService --> PrismaService : usa
ReclamosController ..> CreateReclamoDto : recibe
ReclamosService ..> CreateReclamoDto : lee
ReclamosService ..> ReclamoResponseDto : produce
CreateReclamoDto *-- MensajeHistorialDto : contiene

@enduml
```

---

## Relaciones Cross-Servicio (Vista Global)

```plantuml
@startuml clases-global

skinparam classAttributeIconSize 0
skinparam linetype ortho

package "gateway" {
  class InboundService
}

package "ms-ai" {
  class AiProcessService
  class AiInterpreterService
}

package "ms-geo" {
  class GeoService
}

package "ms-reclamos" {
  class ReclamosService
  class PrismaService
}

database "Redis" as redis
database "PostgreSQL" as pg
cloud "OpenAI API" as openai
cloud "Google Geocoding API" as google

' Dependencias de infraestructura
InboundService ..> redis : idempotencia\n+ debounce
AiProcessService ..> redis : conversation state
AiInterpreterService ..> openai : GPT-4o-mini
GeoService ..> google : geocoding
ReclamosService --> PrismaService : persiste via
PrismaService ..> pg : conecta

' Comunicación NATS (dependencias de mensajería)
InboundService ..> AiProcessService : NATS:\nai.process-inbound-message
AiProcessService ..> GeoService : NATS:\ngeo.geocode-address
AiProcessService ..> ReclamosService : NATS:\nreclamos.create

@enduml
```
