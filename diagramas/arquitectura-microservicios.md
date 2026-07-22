## Diagrama de Arquitectura - SmartService (CR-01 + CR-02)

### Descripcion

Este diagrama integra la arquitectura actual de SmartService y agrega el flujo del segundo requerimiento core: **generacion de rutas optimizadas**. Se mantiene el enfoque por capas (canales, API de borde, mensajeria, microservicios, persistencia y servicios externos) y se explicita la interaccion entre gateway, ms-routing, ms-reclamos, ms-geo y Google Maps.

La maqueta PlantUML fue ajustada para conservar una estetica similar a la lamina actual de tesis (bloques por capa, conexiones ortogonales y cuadro de metadatos).

---

### PlantUML

```plantuml
@startuml arquitectura_smartservice_2026_cr01_cr02

title SmartService 2026 - Arquitectura de Microservicios (Stack Tecnologico)

skinparam linetype ortho
skinparam shadowing false
skinparam packageStyle rectangle
skinparam componentStyle rectangle
skinparam nodesep 120
skinparam ranksep 155
skinparam defaultFontName Arial
skinparam ArrowFontSize 11
skinparam ArrowThickness 1
skinparam dpi 160

top to bottom direction

package "Capa 1: Canales y Clientes" {
  actor Ciudadano
  actor "Sistema SmartService\n(Orquestador Interno)" as SistemaCore
  component "Admin Dashboard\n(Next.js + React)" as AdminUI
  component "Public Site\n(Static Web)" as PublicSite
  component "Meta WhatsApp API\n(Webhook + Graph API)" as MetaWA

  MetaWA -[hidden]right-> AdminUI
  AdminUI -[hidden]right-> PublicSite
  PublicSite -[hidden]right-> SistemaCore
}

package "Capa 2: API de Borde" {
  component "Gateway\n(NestJS)\n- Webhooks\n- Inbound handlers\n- JWT guard\n- Outbound WhatsApp\n- Endpoints /routing/*" as Gateway
}

package "Capa 4: Microservicios de Dominio" {
  component "ms-ai\n(NestJS)\n- NLP/IA\n- Orquestacion del reclamo\n- Maquina de estados" as MSAI
  component "ms-reclamos\n(NestJS)\n- Creacion y gestion\n- Historial y tracking" as MSReclamos
  component "ms-geo\n(NestJS)\n- Geocoding\n- Validacion territorial" as MSGEO
  component "ms-auth\n(NestJS)\n- JWT issue/validation\n- Roles/permisos" as MSAuth
  component "ms-routing\n(NestJS)\n- Simulacion y generacion\n- Asignacion de rutas\n- Registro de intervenciones" as MSRouting

  MSAuth -[hidden]right-> MSAI
  MSAI -[hidden]right-> MSReclamos
  MSReclamos -[hidden]right-> MSGEO
  MSGEO -[hidden]right-> MSRouting
}

package "Capa 3: Mensajeria y Estado" {
  queue "NATS Broker\n(pub/sub + request/reply)" as NATS
  database "Redis\n(debounce, idempotencia,\nestado conversacional)" as Redis
}

package "Capa 5: Persistencia" {
  database "PostgreSQL Reclamos\n(reclamos, estado, historial)" as PGReclamos
  database "PostgreSQL Auth\n(users, roles, permissions)" as PGAuth
  database "PostgreSQL Routing\n(plans, routes, stops, evidencias)" as PGRouting

  PGAuth -[hidden]right-> PGReclamos
  PGReclamos -[hidden]right-> PGRouting
}

package "Capa 6: Servicios Externos" {
  cloud "OpenAI API\n(NLP / clasificacion)" as OpenAI
  cloud "Google Maps API\n(geocoding + directions)" as GoogleMaps

  OpenAI -[hidden]right-> GoogleMaps
}

Ciudadano --> MetaWA : envia mensajes
Ciudadano --> PublicSite : acceso web
AdminUI --> Gateway : REST + JWT
PublicSite --> Gateway : REST
MetaWA --> Gateway : POST webhook
Gateway --> MetaWA : envio outbound
SistemaCore --> Gateway : trigger automatico /api/routing/generate

Gateway --> Redis : debounce/idempotencia/contexto
Gateway --> NATS : publish ai.process-inbound-message
MSAI <--> NATS : eventos AI\n(inbound/geo/reclamos)
MSGEO <--> NATS : geo.geocode-address\n(request/reply)
MSAI --> OpenAI : parseClaimText
MSGEO --> GoogleMaps : geocodeAddress
MSReclamos --> PGReclamos : SQL

Gateway <--> NATS : auth.validate-token\n(request/reply)
MSAuth <--> NATS : auth.validate-token
MSAuth --> PGAuth : SQL

AdminUI --> Gateway : /api/routing/*
Gateway <--> NATS : routing.simulate\nrouting.generate
MSRouting <--> NATS : routing.*\nreclamos.find-all/update
MSRouting --> PGRouting : SQL
MSReclamos <--> NATS : reclamos.create\nreclamos.find-all/update
MSRouting --> GoogleMaps : optimize route (Directions)

MSAI --> Redis : estado conversacional (TTL)

Gateway -[hidden]down-> NATS
MSAI -[hidden]down-> NATS
MSRouting -[hidden]down-> NATS
NATS -[hidden]right-> Redis
NATS -[hidden]left-> PGReclamos
NATS -[hidden]right-> OpenAI
MSAuth -[hidden]down-> PGAuth
MSReclamos -[hidden]down-> PGReclamos
MSRouting -[hidden]down-> PGRouting
MSGEO -[hidden]down-> GoogleMaps
MSAI -[hidden]down-> OpenAI

rectangle "Proyecto: SmartService\nMetodologia: ICONIX\nArquitectura: Microservicios con API Gateway\nBackbone: NATS + Redis\nCore CR-02: gateway, ms-routing, ms-reclamos, ms-geo, ms-auth" as MetaInfo
MetaInfo -[hidden]up-> GoogleMaps

note bottom
CR-02 agregado: ms-routing con simulacion/generacion de rutas,
consumo de reclamos existentes y sincronizacion de estados de intervencion.
end note

@enduml
```

---

### Cambios incorporados para CR-02

- Se agrega **ms-routing** como microservicio de dominio.
- Se agrega **PostgreSQL Routing** para planes, rutas, paradas e intervenciones.
- Se agrega en Gateway el grupo de endpoints **/routing/** para la operacion del panel admin.
- Se agrega el flujo NATS de **routing.simulate** y **routing.generate**.
- Se agrega la consulta de reclamos existentes desde ms-routing a ms-reclamos (**reclamos.find-all**) y sincronizacion de estado/evidencia (**reclamos.update**).
- Se agrega uso de **Google Maps Directions API** para optimizacion del orden de paradas.
- Se incorpora flujo outbound hacia Meta WhatsApp para mantener consistencia visual con la lamina de arquitectura actual.
