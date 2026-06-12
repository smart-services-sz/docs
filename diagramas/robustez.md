# Diagrama de Robustez (ICONIX) — CR-01 Crear Reclamo

## Objetivo
Este documento define el diagrama de robustez de ICONIX para el caso de uso core CR-01 (Crear Reclamo).

El objetivo del diagrama de robustez es conectar:
- El analisis funcional (que necesita el usuario).
- El diseno tecnico (como lo resuelve la arquitectura).

No representa tiempo ni orden detallado de mensajes como un diagrama de secuencia.

---

## Caso de uso cubierto
**CR-01 — Crear Reclamo**: un ciudadano inicia un reclamo por canal (WhatsApp principal, canal generico en el modelo), el sistema recolecta datos, valida zona geografica y persiste el reclamo con su historial.

---

## Estereotipos ICONIX

| Estereotipo | Significado | En este sistema |
|---|---|---|
| `<<boundary>>` | Punto de contacto con actores o sistemas externos | CanalEntradaUI, InboundController, NATS, GeoController, ReclamosController, Google API |
| `<<control>>` | Orquesta reglas de negocio y flujo de casos de uso | InboundService, AiProcessService, AiInterpreterService, GeoService, ReclamosService |
| `<<entity>>` | Estado o datos persistentes | RedisGatewayState, ConversationState, Reclamo, MensajeHistorial, UbicacionGeografica |

---

## Diagrama de Robustez (PlantUML)

```plantuml
@startuml robustez-iconix-cr01
left to right direction
skinparam linetype ortho
skinparam shadowing false
skinparam nodesep 80
skinparam ranksep 70
skinparam defaultTextAlignment center

skinparam BoundaryBackgroundColor #e0f2fe
skinparam BoundaryBorderColor #0369a1
skinparam ControlBackgroundColor #dcfce7
skinparam ControlBorderColor #166534
skinparam EntityBackgroundColor #fef3c7
skinparam EntityBorderColor #92400e

actor "Ciudadano" as Ciudadano

' Boundary (ICONIX symbol)
boundary "CanalEntradaUI\n(WhatsApp principal / otros)" as CanalEntradaUI
boundary "InboundController" as InboundController
boundary "NATSBus" as NATSBus
boundary "GeoController" as GeoController
boundary "ReclamosController" as ReclamosController
boundary "GoogleGeocodingAPI" as GoogleGeocodingAPI

' Control (ICONIX symbol)
control "InboundService" as InboundService
control "AiProcessService" as AiProcessService
control "AiInterpreterService" as AiInterpreterService
control "GeoService" as GeoService
control "ReclamosService" as ReclamosService

' Entity (ICONIX symbol)
entity "RedisGatewayState" as RedisGatewayState
entity "ConversationState" as ConversationState
entity "UbicacionGeografica" as UbicacionGeografica
entity "Reclamo" as Reclamo
entity "MensajeHistorial" as MensajeHistorial

' Layout helpers
CanalEntradaUI -[hidden]down- InboundController
InboundController -[hidden]down- NATSBus
NATSBus -[hidden]down- GeoController
GeoController -[hidden]down- ReclamosController
ReclamosController -[hidden]down- GoogleGeocodingAPI

InboundService -[hidden]down- AiProcessService
AiProcessService -[hidden]down- AiInterpreterService
AiInterpreterService -[hidden]down- GeoService
GeoService -[hidden]down- ReclamosService

RedisGatewayState -[hidden]down- ConversationState
ConversationState -[hidden]down- UbicacionGeografica
UbicacionGeografica -[hidden]down- Reclamo
Reclamo -[hidden]down- MensajeHistorial

' Relaciones ICONIX (sin secuencia temporal)
Ciudadano --> CanalEntradaUI : inicia reclamo
CanalEntradaUI --> InboundController
InboundController --> InboundService

InboundService --> RedisGatewayState : idempotencia/debounce
InboundService --> NATSBus

NATSBus --> AiProcessService
AiProcessService --> ConversationState : leer/guardar
AiProcessService --> AiInterpreterService : interpretar

AiProcessService --> GeoController
GeoController --> GeoService
GeoService --> GoogleGeocodingAPI
GeoService --> UbicacionGeografica

AiProcessService --> ReclamosController
ReclamosController --> ReclamosService
ReclamosService --> Reclamo
ReclamosService --> MensajeHistorial

ReclamosService --> InboundController : confirmacion
InboundController --> CanalEntradaUI
CanalEntradaUI --> Ciudadano : reclamoId

legend right
ICONIX:
- boundary = interfaz / integracion
- control  = logica del caso de uso
- entity   = estado persistente
endlegend

@enduml
```

---

## Reglas ICONIX aplicadas

1. El actor solo interactua con Boundary.
2. Los Boundary no persisten datos de negocio.
3. La logica del caso de uso vive en Control.
4. Las Entity no orquestan flujo; solo modelan estado/persistencia.
5. Las decisiones del caso de uso (faltan datos, zona invalida, crear reclamo) estan centralizadas en `AiProcessService`.

---

## Interacciones del caso de uso (sin eje temporal)

1. El actor ingresa por `CanalEntradaUI`.
2. `InboundService` aplica reglas tecnicas de entrada (idempotencia/debounce).
3. `AiProcessService` consolida estado conversacional e interpreta datos.
4. `GeoService` devuelve componentes geograficos para validacion.
5. `AiProcessService` decide si continua recoleccion o habilita creacion.
6. `ReclamosService` persiste `Reclamo` y `MensajeHistorial`.
7. La confirmacion vuelve por el mismo Boundary de canal.

---

## Trazabilidad con el prototipo

Prototipo base: [docs/diagramas/prototipo-rustico.md](docs/diagramas/prototipo-rustico.md)

| Elemento del prototipo | Elemento ICONIX |
|---|---|
| Canal de entrada (WhatsApp principal / otros) | `CanalEntradaUI <<boundary>>` |
| Solicitud de mas datos | `AiProcessService <<control>>` + `ConversationState <<entity>>` |
| Reintento de direccion | `AiProcessService <<control>>` + `UbicacionGeografica <<entity>>` |
| Confirmacion con ID | `InboundController <<boundary>>` + `CanalEntradaUI <<boundary>>` |

---

## Nota
Si se necesita mostrar orden cronologico paso a paso, debe hacerse en un diagrama de secuencia separado.
Este archivo se mantiene estrictamente como robustez ICONIX.
