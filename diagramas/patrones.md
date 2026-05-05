# Patrones de Diseño Aplicados

## Resumen

| # | Patrón | Categoría | Dónde se aplica |
|---|---|---|---|
| 1 | **Facade** | Estructural | `InboundService` (Gateway) |
| 2 | **State** | Comportamiento | `AiProcessService` (ms-ai) — máquina de estados de conversación |
| 3 | **Strategy** | Comportamiento | `AiInterpreterService` — estrategia de interpretación intercambiable |
| 4 | **Repository** | Arquitectural | `PrismaService` + `ReclamosService` (ms-reclamos) |
| 5 | **Chain of Responsibility** | Comportamiento | Pipeline de validación: sanitizar → idempotencia → debounce → despachar |
| 6 | **Singleton** | Creacional | Servicios NestJS (`@Injectable()`) — instancia única por módulo |
| 7 | **DTO (Data Transfer Object)** | Arquitectural | Todos los servicios — separación entre capa de transporte y dominio |
| 8 | **Module Pattern** | Estructural | Arquitectura de módulos NestJS (`@Module`) |

---

## 1. Facade — `InboundService`

### Problema
El cliente HTTP no debería conocer los detalles de idempotencia, debounce, acumulación de mensajes y comunicación con NATS.

### Solución
`InboundService` actúa como fachada que oculta la complejidad detrás de un único método público `handleInbound()`.

```plantuml
@startuml patron-facade

skinparam classAttributeIconSize 0

class InboundController {
  + handleInbound(dto)
}

class InboundService <<Facade>> {
  + handleInbound(dto)
  - sanitizePayload()
  - checkIdempotency()
  - scheduleDebounce()
  - consolidateAndDispatch()
  - emitChannelResponse()
}

class RedisService {
  + get(), set(), del()
}

class NatsClient {
  + emit(), send()
}

InboundController --> InboundService : llama a un\nsolo método
InboundService --> RedisService : usa internamente
InboundService --> NatsClient : usa internamente

note right of InboundService
  El controlador no sabe nada
  sobre Redis, debounce o NATS.
  Solo llama a handleInbound().
end note

@enduml
```

**Justificación:** El controlador solo llama `handleInbound(dto)`. Toda la lógica de orquestación, idempotencia, debounce y despacho a NATS está encapsulada en el servicio.

---

## 2. State — `AiProcessService`

### Problema
La conversación con el ciudadano tiene múltiples etapas (saludo, recolección de datos, confirmación, creación). El comportamiento del sistema cambia según la fase actual.

### Solución
`ConversationState` actúa como el contexto del patrón State. Las fases (`greeting`, `collecting_data`, `confirming`, `ready_for_claim_creation`, `done`) determinan qué acción tomar.

```plantuml
@startuml patron-state

skinparam classAttributeIconSize 0

class AiProcessService <<Context>> {
  - state: ConversationState
  + processInboundMessage()
  - getOrCreateState()
  - saveState()
}

interface ConversationState <<State>> {
  + phase: string
  + greeted: boolean
  + correo?: string
  + dni?: string
  + problema?: string
  + direccion?: string
  + categoria?: string
  + prioridad?: string
}

class GreetingPhase <<ConcreteState>> {
  phase = "greeting"
}

class CollectingDataPhase <<ConcreteState>> {
  phase = "collecting_data"
}

class ReadyForCreationPhase <<ConcreteState>> {
  phase = "ready_for_claim_creation"
}

class DonePhase <<ConcreteState>> {
  phase = "done"
}

AiProcessService --> ConversationState : gestiona
ConversationState <|-- GreetingPhase
ConversationState <|-- CollectingDataPhase
ConversationState <|-- ReadyForCreationPhase
ConversationState <|-- DonePhase

note right of AiProcessService
  Dependiendo de state.phase,
  el servicio toma decisiones:
  - greeting → responder saludo
  - collecting_data → pedir más datos
  - ready_for_claim_creation → geocodificar + crear
  - done → confirmar al usuario
end note

@enduml
```

**Justificación:** El comportamiento del servicio cambia radicalmente según la fase. Persistir el estado en Redis permite que la conversación sobreviva entre múltiples mensajes.

---

## 3. Strategy — `AiInterpreterService`

### Problema
La lógica de interpretación del lenguaje natural (modelo de IA, prompt, parsing de respuesta) puede cambiar sin afectar al orquestador de conversación.

### Solución
`AiInterpreterService` implementa una estrategia de interpretación. `AiProcessService` depende de la interfaz, no de la implementación concreta.

```plantuml
@startuml patron-strategy

skinparam classAttributeIconSize 0

interface IInterpreterStrategy <<Strategy>> {
  + interpret(mensajes, state): InterpretResult
}

class AiInterpreterService <<ConcreteStrategy>> {
  - openai: OpenAI
  + interpret(mensajes, state): InterpretResult
  - normalizeCategoria(raw)
  - normalizePrioridad(raw)
}

class AiProcessService <<Context>> {
  - interpreter: IInterpreterStrategy
  + processInboundMessage()
}

IInterpreterStrategy <|.. AiInterpreterService : implements
AiProcessService --> IInterpreterStrategy : usa

note bottom of AiInterpreterService
  Hoy usa OpenAI GPT-4o-mini.
  Mañana podría cambiarse por
  otro LLM sin tocar AiProcessService.
end note

@enduml
```

**Justificación:** El modelo de IA (OpenAI, Anthropic, local) y el prompt son detalles de implementación. El orquestador solo necesita recibir un `InterpretResult` normalizado.

---

## 4. Repository — `ReclamosService` + `PrismaService`

### Problema
La lógica de negocio no debería conocer los detalles de cómo se accede a la base de datos (SQL, Prisma, TypeORM, etc.).

### Solución
`ReclamosService` actúa como repositorio que abstrae las operaciones de persistencia. `PrismaService` es la implementación concreta del acceso a datos.

```plantuml
@startuml patron-repository

skinparam classAttributeIconSize 0

interface IReclamosRepository <<Repository>> {
  + create(dto: CreateReclamoDto): Promise<ReclamoResponseDto>
}

class ReclamosService <<ConcreteRepository>> {
  - prisma: PrismaService
  + create(dto): Promise<ReclamoResponseDto>
}

class PrismaService <<DataAccessLayer>> {
  + $transaction(fn)
  + reclamo.create(data)
  + mensajeHistorial.create(data)
}

class ReclamosController {
  + create(payload)
}

IReclamosRepository <|.. ReclamosService : implements
ReclamosController --> IReclamosRepository : usa
ReclamosService --> PrismaService : delega en

note right of ReclamosService
  Toda la lógica de persistencia
  (transacción, mapeo de tipos Prisma,
  manejo de mensajes historial) está
  encapsulada aquí.
end note

@enduml
```

**Justificación:** Si se quisiera cambiar de PostgreSQL a MongoDB, solo cambiaría `PrismaService` (o su sustituto). `ReclamosService` y `ReclamosController` no se tocarían.

---

## 5. Chain of Responsibility — Pipeline del Gateway

### Problema
El procesamiento de un mensaje entrante requiere múltiples pasos de validación y transformación en secuencia, donde cada paso puede detener el flujo.

### Solución
`InboundService` implementa implícitamente una cadena de responsabilidad: cada paso puede rechazar el mensaje antes de pasarlo al siguiente.

```plantuml
@startuml patron-chain

skinparam classAttributeIconSize 0
skinparam roundcorner 8

rectangle "Mensaje Entrante" as entrada

rectangle "1. Sanitizar\n(sanitizePayload)" as s1
rectangle "2. Validar Idempotencia\n(checkIdempotency)" as s2
rectangle "3. Debounce / Acumular\n(scheduleDebounce)" as s3
rectangle "4. Consolidar y Despachar\n(consolidateAndDispatch)" as s4
rectangle "5. Emitir Respuesta\n(emitChannelResponse)" as s5

rectangle "Rechazar:\ndatos inválidos" as r1 #FFcccc
rectangle "Rechazar:\nmensaje duplicado" as r2 #FFcccc
rectangle "Esperar:\nmás mensajes" as r3 #FFF3cc

entrada --> s1
s1 --> s2 : válido
s1 --> r1 : inválido
s2 --> s3 : no duplicado
s2 --> r2 : duplicado
s3 --> s4 : tiempo expirado
s3 --> r3 : acumulando
s4 --> s5
s5 --> [*] : respuesta al canal

@enduml
```

**Justificación:** Cada etapa del pipeline es independiente y puede interrumpir el flujo. Facilita agregar nuevas validaciones sin modificar las existentes.

---

## 6. Singleton — Servicios NestJS

### Problema
Servicios como `RedisService` o `PrismaService` manejan conexiones a infraestructura costosa. Crear múltiples instancias desperdiciaría recursos.

### Solución
El decorador `@Injectable()` de NestJS garantiza que los servicios sean singletons dentro de su módulo. Para módulos globales (`isGlobal: true`) son singletons de aplicación.

```typescript
// RedisModule — singleton global
@Global()
@Module({
  providers: [RedisService],
  exports: [RedisService],
})
export class RedisModule {}

// PrismaService — singleton por módulo
@Injectable()
export class PrismaService extends PrismaClient {
  // Una sola instancia, una sola conexión al pool de DB
}
```

**Justificación:** La conexión a Redis y el pool de conexiones de Prisma son recursos compartidos. El patrón Singleton garantiza que se inicialicen una sola vez.

---

## 7. DTO (Data Transfer Object)

### Problema
Los datos que viajan entre capas (HTTP → Servicio → Base de datos) tienen formatos distintos y necesidades de validación diferentes.

### Solución
DTOs dedicados para cada capa con decoradores `class-validator`:

```
InboundMessageDto   → validación HTTP de entrada (Gateway)
CreateReclamoDto    → validación del mensaje NATS a ms-reclamos
ReclamoResponseDto  → forma de la respuesta hacia ms-ai
MensajeHistorialDto → forma de cada mensaje en el historial
```

**Justificación:** Evita acoplar la estructura interna de la DB con la interfaz HTTP o los mensajes NATS. Cada capa puede cambiar independientemente.

---

## 8. Module Pattern — Arquitectura NestJS

### Problema
En una aplicación grande, los componentes necesitan estar organizados con límites claros de responsabilidad y dependencias explícitas.

### Solución
NestJS usa módulos (`@Module`) como unidad de encapsulación. Cada módulo declara qué provee y qué necesita importar.

```
AppModule
├── ConfigModule (global)
├── RedisModule (global, exporta RedisService)
├── NatsModule (global, exporta ClientProxy)
└── InboundModule
    ├── imports: [NatsModule, RedisModule]
    ├── controllers: [InboundController]
    └── providers: [InboundService]
```

**Justificación:** Los módulos son la unidad de despliegue y testing. `InboundModule` puede probarse de forma aislada mockeando `NatsModule` y `RedisModule`.
