# Diagrama de Clases - CR-02 Asignacion de Rutas Optimizadas

## Descripcion

Este diagrama corrige y amplifica el modelo tecnico del core 02 para reflejar dos patrones de diseno explicitamente:

- **Strategy** para la optimizacion de rutas (local / Google Maps / fallback).
- **State** para el ciclo de vida operativo de cada ruta.

Tambien mejora multiplicidades, tipo de relaciones UML (composicion, agregacion, herencia, realizacion y dependencia) y separa responsabilidades por capas.

---

## PlantUML

```plantuml
@startuml clases-core-02-rutas-v2

allowmixing

skinparam classAttributeIconSize 0
skinparam classFontStyle bold
skinparam linetype ortho
skinparam packageStyle rectangle
skinparam nodesep 65
skinparam ranksep 80

' ======================================================
' CAPA GATEWAY (API REST)
' ======================================================
package "Capa Gateway" {
  class RoutingController_GW {
    + simulate(payload: SimulateRoutingDto)
    + generate(payload: SimulateRoutingDto)
    + listPlans()
    + getPlan(id: UUID)
    + getAssignedRoute(payload: GetAssignedRouteDto)
    + updateRouteStatus(payload: UpdateRouteStatusDto)
    + registerIntervention(payload: RegisterInterventionDto)
    + attachInterventionEvidence(payload: AttachInterventionEvidenceDto)
  }

  class RoutingService_GW {
    - natsClient: ClientProxy
    + simulate(payload: SimulateRoutingDto)
    + generate(payload: SimulateRoutingDto)
    + listPlans()
    + getPlan(id: UUID)
    + getAssignedRoute(payload: GetAssignedRouteDto)
    + updateRouteStatus(payload: UpdateRouteStatusDto)
    + registerIntervention(payload: RegisterInterventionDto)
    + attachInterventionEvidence(payload: AttachInterventionEvidenceDto)
    - request(pattern: string, payload: object)
  }
}

' ======================================================
' CAPA APLICACION (ms-routing)
' ======================================================
package "Capa Aplicacion ms-routing" {
  class RoutingController_MS {
    + simulate(payload: SimulateRoutingDto)
    + generate(payload: SimulateRoutingDto)
    + getRules()
    + upsertRules(payload: UpsertRoutingRulesDto)
    + listPlans()
    + getPlan(payload: RoutingPlanIdDto)
    + getAssignedRoute(payload: GetAssignedRouteDto)
    + updateRouteStatus(payload: UpdateRouteStatusDto)
    + registerIntervention(payload: RegisterInterventionDto)
    + attachInterventionEvidence(payload: AttachInterventionEvidenceDto)
  }

  class RoutingService_MS {
    - prisma: PrismaService_RT
    - natsClient: ClientProxy
    - routingPlannerContext: RoutingPlannerContext
    - routeLifecycleContext: RouteLifecycleContext
    + simulate(payload: SimulateRoutingDto)
    + generate(payload: SimulateRoutingDto)
    + getRules()
    + upsertRules(payload: UpsertRoutingRulesDto)
    + listPlans()
    + getPlan(id: UUID)
    + getAssignedRoute(payload: GetAssignedRouteDto)
    + updateRouteStatus(payload: UpdateRouteStatusDto)
    + registerIntervention(payload: RegisterInterventionDto)
    + attachInterventionEvidence(payload: AttachInterventionEvidenceDto)
  }

  class RoutingPlannerContext {
    - localStrategy: LocalOptimizationStrategy
    - googleStrategy: GoogleMapsOptimizationStrategy
    - googleWithFallback: FallbackOptimizationStrategy
    + optimize(routes: RouteDraft[], options: RouteOptimizationOptions): RouteOptimizationResult
  }
}

' ======================================================
' DOMINIO (AGREGADOS Y ENTIDADES)
' ======================================================
package "Dominio Routing" {
  class RoutingPlan <<AggregateRoot>> {
    + id: UUID
    + planningDate: DateTime
    + status: RoutingPlanStatus
    + summary: SimulationSummary
    + confirm(): void
    + cancel(): void
  }

  class RoutingRoute {
    + id: UUID
    + status: RoutingRouteStatus
    + assignedClaims: int
    + totalDistanceKm: float
    + totalDurationMin: int
    + start(): void
    + complete(): void
    + cancel(): void
  }

  class RoutingStop {
    + id: UUID
    + sequence: int
    + status: RoutingStopStatus
    + reclamoId: UUID
    + lat: float
    + lng: float
    + direccion: string
  }

  class RoutingIntervention {
    + id: UUID
    + result: InterventionResult
    + observation?: string
    + performedAt: DateTime
  }

  class RoutingInterventionEvidence {
    + id: UUID
    + tipo: EvidenceType
    + nombreArchivo: string
    + urlArchivo: string
  }

  class RoutingUnassigned {
    + id: UUID
    + reclamoId: UUID
    + reason: string
  }

  class RoutingRulesSnapshot {
    + categoryRules: RoutingCategoryRule[]
    + crewRules: RoutingCrewRule[]
    + zoneRules: RoutingZoneRule[]
  }

  class RoutingCategoryRule {
    + categoria: ClaimCategoria
    + cupoDiario: int
    + pesoPrioridad: int
  }

  class RoutingCrewRule {
    + crewId: string
    + maxReclamosDiarios: int
    + allowedCategorias: ClaimCategoria[]
    + allowedZoneIds: string[]
    + startLat?: float
    + startLng?: float
  }

  class RoutingZoneRule {
    + id: string
    + nombre?: string
    + minLat: float
    + maxLat: float
    + minLng: float
    + maxLng: float
  }

  abstract class Assignee {
    + id: string
    + nombre: string
  }

  class AgentAssignee {
    + userId: string
  }

  class CrewAssignee {
    + crewId: string
  }
}

' ======================================================
' PATRON STRATEGY
' ======================================================
package "Patron Strategy (Optimizacion)" {
  interface IRouteOptimizationStrategy {
    + optimize(routes: RouteDraft[], options?: RouteOptimizationOptions): RouteOptimizationResult
  }

  class LocalOptimizationStrategy {
    + optimize(routes: RouteDraft[], options?: RouteOptimizationOptions): RouteOptimizationResult
  }

  class GoogleMapsOptimizationStrategy {
    - googleMapsApiKey: string
    + optimize(routes: RouteDraft[], options?: RouteOptimizationOptions): RouteOptimizationResult
    - optimizeSingleRoute(route: RouteDraft, originLat?: number, originLng?: number): RouteDraft
  }

  class FallbackOptimizationStrategy {
    - primary: IRouteOptimizationStrategy
    - fallback: IRouteOptimizationStrategy
    + optimize(routes: RouteDraft[], options?: RouteOptimizationOptions): RouteOptimizationResult
  }
}

' ======================================================
' PATRON STATE
' ======================================================
package "Patron State (Ciclo de vida de ruta)" {
  interface IRouteLifecycleState {
    + code: RoutingRouteStatus
    + transitionTo(target: RoutingRouteStatus, context: RouteStatusTransitionContext): RouteStatusUpdate
  }

  class AssignedState
  class InProgressState
  class CompletedState
  class CancelledState

  class RouteStatusTransitionContext {
    + now: DateTime
    + startedAt: DateTime?
  }

  class RouteStatusUpdate {
    + status: RoutingRouteStatus
    + startedAt?: DateTime
    + completedAt?: DateTime
  }

  class RouteLifecycleContext {
    - stateFactory: RouteStateFactory
    + transition(params): RouteStatusUpdate
  }

  class RouteStateFactory {
    + fromStatus(status: RoutingRouteStatus): IRouteLifecycleState
  }
}

' ======================================================
' INFRAESTRUCTURA (ADAPTADORES REALES)
' ======================================================
package "Infraestructura" {
  class PrismaService_RT <<Singleton>> {
    + $transaction(fn): Promise<T>
    + routingPlan: Delegate
    + routingRoute: Delegate
    + routingStop: Delegate
    + routingIntervention: Delegate
    + routingInterventionEvidence: Delegate
    + routingCategoryRule: Delegate
    + routingCrewRule: Delegate
    + routingZoneRule: Delegate
    + routingClaimAllocation: Delegate
    + routingGenerationRequest: Delegate
  }

  queue "NATS" as NATS
  database "PostgreSQL Routing" as PG_Routing
  database "PostgreSQL Reclamos" as PG_Reclamos
  cloud "Google Maps Directions API" as GoogleDirections
}

' ======================================================
' DTOS Y TIPOS
' ======================================================
package "DTO y Tipos" {
  class SimulateRoutingDto
  class UpsertRoutingRulesDto
  class RoutingPlanIdDto
  class GetAssignedRouteDto
  class UpdateRouteStatusDto
  class RegisterInterventionDto
  class AttachInterventionEvidenceDto

  class ReclamoItem
  class SimulationSummary
  class RouteDraft
  class RouteOptimizationOptions
  class RouteOptimizationResult
}

' ======================================================
' RELACIONES CAPAS
' ======================================================
RoutingController_GW --> "1" RoutingService_GW : delega
RoutingService_GW ..> NATS : request/reply routing.*
NATS ..> RoutingController_MS : entrega mensajes
RoutingController_MS --> "1" RoutingService_MS : delega

RoutingController_GW ..> SimulateRoutingDto : recibe
RoutingController_GW ..> GetAssignedRouteDto : recibe
RoutingController_GW ..> UpdateRouteStatusDto : recibe
RoutingController_GW ..> RegisterInterventionDto : recibe
RoutingController_GW ..> AttachInterventionEvidenceDto : recibe
RoutingController_MS ..> UpsertRoutingRulesDto : recibe

' ======================================================
' RELACIONES STRATEGY
' ======================================================
IRouteOptimizationStrategy <|.. LocalOptimizationStrategy : realiza
IRouteOptimizationStrategy <|.. GoogleMapsOptimizationStrategy : realiza
IRouteOptimizationStrategy <|.. FallbackOptimizationStrategy : realiza

RoutingPlannerContext --> "1" IRouteOptimizationStrategy : usa estrategia activa
FallbackOptimizationStrategy o-- "1" IRouteOptimizationStrategy : primary
FallbackOptimizationStrategy o-- "1" IRouteOptimizationStrategy : fallback
GoogleMapsOptimizationStrategy ..> GoogleDirections : consume API HTTP

' ======================================================
' RELACIONES STATE
' ======================================================
IRouteLifecycleState <|.. AssignedState : realiza
IRouteLifecycleState <|.. InProgressState : realiza
IRouteLifecycleState <|.. CompletedState : realiza
IRouteLifecycleState <|.. CancelledState : realiza

RouteLifecycleContext --> "1" IRouteLifecycleState : estado actual
RouteStateFactory --> "1" IRouteLifecycleState : instancia segun status
RoutingService_MS --> "1" RouteLifecycleContext : delega transicion

' ======================================================
' RELACIONES DOMINIO (MULTIPLICIDAD)
' ======================================================
RoutingPlan "1" *-- "1..*" RoutingRoute : contiene
RoutingPlan "1" *-- "0..*" RoutingUnassigned : contiene
RoutingPlan "1" o-- "1" RoutingRulesSnapshot : snapshot usado

RoutingRoute "1" *-- "1..*" RoutingStop : contiene
RoutingRoute "1" *-- "0..*" RoutingIntervention : registra
RoutingRoute "0..*" o-- "0..1" Assignee : asignada a

Assignee <|-- AgentAssignee : hereda
Assignee <|-- CrewAssignee : hereda

RoutingStop "1" --> "1" ReclamoItem : referencia reclamo
RoutingStop "1" o-- "0..1" RoutingIntervention : puede generar
RoutingIntervention "1" *-- "0..*" RoutingInterventionEvidence : adjunta

RoutingRulesSnapshot "1" *-- "1..*" RoutingCategoryRule : incluye
RoutingRulesSnapshot "1" *-- "1..*" RoutingCrewRule : incluye
RoutingRulesSnapshot "1" *-- "0..*" RoutingZoneRule : incluye

' ======================================================
' RELACIONES APLICACION - INFRAESTRUCTURA
' ======================================================
RoutingService_MS --> "1" RoutingPlannerContext : planifica
RoutingService_MS --> "1" PrismaService_RT : persiste/consulta
RoutingService_MS ..> NATS : reclamos.find-all / reclamos.update
PrismaService_RT ..> PG_Routing : persiste
NATS ..> PG_Reclamos : sincroniza estado de reclamos

note right of RoutingService_MS
Core 02 (CR-02) cubierto con dos patrones:
- Strategy para calcular rutas por algoritmo
- State para transiciones validas de estado
Tambien integra sincronizacion con reclamos por NATS.
end note

@enduml
```

---

## Cobertura CR-02

- **CU-005-001 seleccionar reclamos**: `RoutingService_MS.fetchClaims` via NATS + filtros por `RoutingRulesSnapshot`, `RoutingCategoryRule` y `RoutingZoneRule`.
- **CU-005-002 generar ruta optimizada**: `RoutingPlannerContext` + `IRouteOptimizationStrategy` (`LocalOptimizationStrategy`, `GoogleMapsOptimizationStrategy`, `FallbackOptimizationStrategy`).
- **CU-005-003 consultar ruta asignada**: `RoutingService_MS.getAssignedRoute` y agregado `RoutingPlan`/`RoutingRoute`/`RoutingStop` persistido en Prisma.
- **CU-005-004 actualizar reclamos en recorrido**: `RouteLifecycleContext`, `IRouteLifecycleState`, `RoutingIntervention` y sincronizacion con `reclamos.update` por NATS.
- **CU-005-005 adjuntar evidencia**: `RoutingInterventionEvidence` en composicion con `RoutingIntervention` y sincronizacion de observaciones por NATS.
