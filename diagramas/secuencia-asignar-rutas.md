## Diagrama de Secuencia - CR-02 Asignacion de Rutas Optimizadas

### Descripcion

Este diagrama de secuencia modela el flujo principal del Core 2 desde la seleccion de reclamos, la generacion de la ruta optimizada y su asignacion, hasta la actualizacion de intervenciones en territorio y el registro de evidencia de resolucion.

---

### PlantUML

```plantuml
@startuml secuencia_asignar_rutas

autonumber
hide footbox

skinparam linetype ortho
skinparam ParticipantPadding 40
skinparam BoxPadding 22
skinparam SequenceMessageAlign center
skinparam ResponseMessageBelowArrow true
skinparam ArrowThickness 1
skinparam maxMessageSize 75

title Diagrama de Secuencia - CR-02 Asignacion de Rutas Optimizadas

actor "ResponsableArea" as ActorResponsableArea
actor "AgenteOperativo" as ActorAgenteOperativo
actor "Cuadrilla" as ActorCuadrilla

box "Fronteras / Vistas"
boundary VistaSeleccionReclamos
boundary VistaGeneracionRuta
boundary VistaRutaAsignada
boundary VistaActualizacionIntervencion
boundary VistaEvidenciaResolucion
end box

box "Controladores"
control SeleccionarReclamos
control GenerarRutaOptimizada
control AsignarRuta
control ConsultarRutaAsignada
control ActualizarReclamoDesdeRecorrido
control RegistrarIntervencionOperativa
control AdjuntarEvidenciaResolucion
control RegistrarHistorialAccion
end box

box "Entidades del dominio"
entity Reclamo
entity UbicacionGeografica
entity AreaMunicipal
entity ZonaCobertura
entity ReglaAsignacionArea
entity ResponsableArea
entity JornadaOperativa
entity RecursoOperativo
entity AgenteOperativo
entity Cuadrilla
entity RutaTrabajo
entity PuntoRuta
entity IntervencionOperativa
entity EvidenciaResolucion
entity HistorialAccion
entity ServicioRutas
end box

== Seleccion de reclamos ==

ActorResponsableArea -> VistaSeleccionReclamos : seleccionar reclamos
VistaSeleccionReclamos -> SeleccionarReclamos : seleccionar reclamos
SeleccionarReclamos -> AreaMunicipal : filtrar area responsable
SeleccionarReclamos -> Reclamo : obtener pendientes
SeleccionarReclamos -> UbicacionGeografica : validar ubicacion
SeleccionarReclamos -> ZonaCobertura : validar cobertura
SeleccionarReclamos -> ReglaAsignacionArea : aplicar cupos y prioridad
SeleccionarReclamos --> VistaGeneracionRuta : seleccion confirmada

== Generacion y asignacion de ruta ==

VistaGeneracionRuta -> GenerarRutaOptimizada : generar ruta optimizada
GenerarRutaOptimizada -> JornadaOperativa : crear o actualizar jornada
GenerarRutaOptimizada -> Reclamo : tomar reclamos seleccionados
GenerarRutaOptimizada -> UbicacionGeografica : tomar coordenadas
GenerarRutaOptimizada -> ServicioRutas : calcular recorrido
ServicioRutas --> GenerarRutaOptimizada : orden sugerido
GenerarRutaOptimizada -> RutaTrabajo : crear ruta
GenerarRutaOptimizada -> PuntoRuta : crear secuencia de puntos

VistaGeneracionRuta -> AsignarRuta : asignar ruta
AsignarRuta -> ResponsableArea : registrar planificador
AsignarRuta -> AreaMunicipal : asociar area
AsignarRuta -> RecursoOperativo : asignar recurso

alt recurso individual
  AsignarRuta -> AgenteOperativo : asignar agente
else recurso grupal
  AsignarRuta -> Cuadrilla : asignar cuadrilla
end

AsignarRuta -> RutaTrabajo : actualizar estado asignada
AsignarRuta --> VistaRutaAsignada : mostrar ruta asignada

== Consulta de ruta asignada ==

ActorAgenteOperativo -> VistaRutaAsignada : consultar ruta
ActorCuadrilla -> VistaRutaAsignada : consultar ruta

VistaRutaAsignada -> ConsultarRutaAsignada : consultar ruta asignada
ConsultarRutaAsignada -> RutaTrabajo : obtener ruta
ConsultarRutaAsignada -> PuntoRuta : obtener puntos
ConsultarRutaAsignada -> Reclamo : obtener detalle
ConsultarRutaAsignada -> UbicacionGeografica : obtener ubicaciones
ConsultarRutaAsignada --> VistaActualizacionIntervencion : seleccionar punto

== Actualizacion de intervencion ==

VistaActualizacionIntervencion -> ActualizarReclamoDesdeRecorrido : actualizar reclamo
ActualizarReclamoDesdeRecorrido -> PuntoRuta : identificar punto visitado
ActualizarReclamoDesdeRecorrido -> Reclamo : actualizar estado
ActualizarReclamoDesdeRecorrido -> RegistrarIntervencionOperativa : registrar intervencion

RegistrarIntervencionOperativa -> IntervencionOperativa : crear resultado
RegistrarIntervencionOperativa -> RecursoOperativo : asociar ejecutor
RegistrarIntervencionOperativa -> Reclamo : vincular reclamo
RegistrarIntervencionOperativa -> RegistrarHistorialAccion : registrar trazabilidad
RegistrarHistorialAccion -> HistorialAccion : crear evento
RegistrarHistorialAccion -> Reclamo : asociar historial

opt requiere evidencia
  RegistrarIntervencionOperativa --> VistaEvidenciaResolucion : solicitar evidencia
  VistaEvidenciaResolucion -> AdjuntarEvidenciaResolucion : adjuntar evidencia
  AdjuntarEvidenciaResolucion -> IntervencionOperativa : asociar evidencia
  AdjuntarEvidenciaResolucion -> EvidenciaResolucion : guardar evidencia
  AdjuntarEvidenciaResolucion -> RegistrarHistorialAccion : registrar carga
  RegistrarHistorialAccion -> HistorialAccion : crear evento evidencia
  RegistrarHistorialAccion -> Reclamo : actualizar historial
  AdjuntarEvidenciaResolucion --> VistaRutaAsignada : volver a ruta asignada
else sin evidencia
  RegistrarIntervencionOperativa --> VistaRutaAsignada : volver a ruta asignada
end

@enduml
```

---

### Observacion de legibilidad

Se utilizaron separadores de bloque (`== ... ==`), `ParticipantPadding`, `BoxPadding` y `maxMessageSize` para evitar solapamiento de texto y mantener lectura horizontal clara en renderizados PlantUML locales.
