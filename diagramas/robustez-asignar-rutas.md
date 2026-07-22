## Diagrama de Robustez - CR-02 Asignación de Rutas Optimizadas

### Descripción

El presente diagrama de robustez representa el flujo principal de asignación de rutas optimizadas en SmartService. El objetivo es vincular las vistas del prototipo con los controladores derivados de los casos de uso y con las entidades conceptuales definidas en el diagrama de dominio correspondiente al segundo requerimiento core.

El flujo inicia cuando el responsable de área selecciona reclamos geolocalizados para conformar un recorrido operativo. Luego, el sistema genera una ruta optimizada, la asigna a un agente operativo o cuadrilla, permite consultar la ruta asignada y registrar el resultado de la intervención en territorio. Finalmente, el agente puede adjuntar evidencia de resolución y el sistema conserva la trazabilidad en el historial del reclamo.

---

### PlantUML

```plantuml id="2n39mw"
@startuml robustez_asignacion_rutas

left to right direction
skinparam linetype ortho
skinparam nodesep 120
skinparam ranksep 130
skinparam padding 12

title Diagrama de Robustez - CR-02 Asignación de Rutas Optimizadas

' ======================================================
' ACTORES
' ======================================================

actor "ResponsableArea" as ActorResponsableArea
actor "AgenteOperativo" as ActorAgenteOperativo
actor "Cuadrilla" as ActorCuadrilla

' ======================================================
' FRONTERAS / BOUNDARIES
' ======================================================

package "Fronteras / Vistas" {
  boundary VistaSeleccionReclamos
  boundary VistaGeneracionRuta
  boundary VistaRutaAsignada
  boundary VistaActualizacionIntervencion
  boundary VistaEvidenciaResolucion
}

' ======================================================
' CONTROLADORES
' ======================================================

package "Controladores" {
  control SeleccionarReclamos
  control GenerarRutaOptimizada
  control AsignarRuta
  control ConsultarRutaAsignada
  control ActualizarReclamoDesdeRecorrido
  control RegistrarIntervencionOperativa
  control AdjuntarEvidenciaResolucion
  control RegistrarHistorialAccion
}

' ======================================================
' ENTIDADES DEL DOMINIO
' ======================================================

package "Entidades del dominio" {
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
}

' ======================================================
' GUÍAS DE DISTRIBUCIÓN (SIN SEMÁNTICA)
' ======================================================

ActorResponsableArea -[hidden]-> ActorAgenteOperativo
ActorAgenteOperativo -[hidden]-> ActorCuadrilla

VistaSeleccionReclamos -[hidden]-> VistaGeneracionRuta
VistaGeneracionRuta -[hidden]-> VistaRutaAsignada
VistaRutaAsignada -[hidden]-> VistaActualizacionIntervencion
VistaActualizacionIntervencion -[hidden]-> VistaEvidenciaResolucion

SeleccionarReclamos -[hidden]-> GenerarRutaOptimizada
GenerarRutaOptimizada -[hidden]-> AsignarRuta
AsignarRuta -[hidden]-> ConsultarRutaAsignada
ConsultarRutaAsignada -[hidden]-> ActualizarReclamoDesdeRecorrido
ActualizarReclamoDesdeRecorrido -[hidden]-> RegistrarIntervencionOperativa
RegistrarIntervencionOperativa -[hidden]-> AdjuntarEvidenciaResolucion
AdjuntarEvidenciaResolucion -[hidden]-> RegistrarHistorialAccion

Reclamo -[hidden]-> UbicacionGeografica
UbicacionGeografica -[hidden]-> AreaMunicipal
AreaMunicipal -[hidden]-> ZonaCobertura
ZonaCobertura -[hidden]-> ReglaAsignacionArea
ReglaAsignacionArea -[hidden]-> ResponsableArea
ResponsableArea -[hidden]-> JornadaOperativa
JornadaOperativa -[hidden]-> RecursoOperativo
RecursoOperativo -[hidden]-> AgenteOperativo
AgenteOperativo -[hidden]-> Cuadrilla
Cuadrilla -[hidden]-> RutaTrabajo
RutaTrabajo -[hidden]-> PuntoRuta
PuntoRuta -[hidden]-> IntervencionOperativa
IntervencionOperativa -[hidden]-> EvidenciaResolucion
EvidenciaResolucion -[hidden]-> HistorialAccion
HistorialAccion -[hidden]-> ServicioRutas

' ======================================================
' FLUJO PRINCIPAL: SELECCIÓN DE RECLAMOS
' ======================================================

ActorResponsableArea --> VistaSeleccionReclamos : selecciona reclamos para recorrido

VistaSeleccionReclamos --> SeleccionarReclamos : seleccionar reclamos
SeleccionarReclamos --> AreaMunicipal : filtrar por área responsable
SeleccionarReclamos --> Reclamo : obtener reclamos pendientes
SeleccionarReclamos --> UbicacionGeografica : verificar ubicación válida
SeleccionarReclamos --> ZonaCobertura : validar cobertura geográfica
SeleccionarReclamos --> ReglaAsignacionArea : validar cupos y prioridad por categoría
SeleccionarReclamos --> VistaGeneracionRuta : mostrar selección confirmada

' ======================================================
' FLUJO PRINCIPAL: GENERACIÓN DE RUTA
' ======================================================

VistaGeneracionRuta --> GenerarRutaOptimizada : generar ruta optimizada
GenerarRutaOptimizada --> JornadaOperativa : crear/actualizar jornada de planificación
GenerarRutaOptimizada --> Reclamo : tomar reclamos seleccionados
GenerarRutaOptimizada --> UbicacionGeografica : tomar coordenadas
GenerarRutaOptimizada --> ServicioRutas : calcular recorrido
GenerarRutaOptimizada --> RutaTrabajo : crear ruta de trabajo
GenerarRutaOptimizada --> PuntoRuta : crear puntos ordenados

VistaGeneracionRuta --> AsignarRuta : asignar ruta
AsignarRuta --> ResponsableArea : registrar responsable planificador
AsignarRuta --> AreaMunicipal : asociar área
AsignarRuta --> RecursoOperativo : asignar recurso
AsignarRuta --> AgenteOperativo : recurso posible
AsignarRuta --> Cuadrilla : recurso posible
AsignarRuta --> RutaTrabajo : actualizar estado asignada

AsignarRuta --> VistaRutaAsignada : mostrar ruta asignada

' ======================================================
' FLUJO PRINCIPAL: CONSULTA DE RUTA ASIGNADA
' ======================================================

ActorAgenteOperativo --> VistaRutaAsignada : consulta ruta asignada
ActorCuadrilla --> VistaRutaAsignada : consulta ruta asignada

VistaRutaAsignada --> ConsultarRutaAsignada : consultar ruta asignada
ConsultarRutaAsignada --> RutaTrabajo : obtener ruta
ConsultarRutaAsignada --> PuntoRuta : obtener puntos del recorrido
ConsultarRutaAsignada --> Reclamo : obtener detalle de reclamos
ConsultarRutaAsignada --> UbicacionGeografica : obtener ubicación de cada punto
ConsultarRutaAsignada --> VistaActualizacionIntervencion : seleccionar punto a intervenir

' ======================================================
' FLUJO PRINCIPAL: ACTUALIZACIÓN DE INTERVENCIÓN
' ======================================================

VistaActualizacionIntervencion --> ActualizarReclamoDesdeRecorrido : actualizar reclamo desde recorrido
ActualizarReclamoDesdeRecorrido --> PuntoRuta : identificar punto visitado
ActualizarReclamoDesdeRecorrido --> Reclamo : actualizar estado del reclamo
ActualizarReclamoDesdeRecorrido --> RegistrarIntervencionOperativa : registrar intervención

RegistrarIntervencionOperativa --> IntervencionOperativa : crear resultado de intervención
RegistrarIntervencionOperativa --> RecursoOperativo : asociar ejecutor
RegistrarIntervencionOperativa --> Reclamo : vincular reclamo intervenido

RegistrarIntervencionOperativa --> RegistrarHistorialAccion : registrar trazabilidad
RegistrarHistorialAccion --> HistorialAccion : crear evento de historial
RegistrarHistorialAccion --> Reclamo : asociar historial al reclamo

RegistrarIntervencionOperativa --> VistaEvidenciaResolucion : solicitar evidencia si corresponde

' ======================================================
' FLUJO PRINCIPAL: EVIDENCIA DE RESOLUCIÓN
' ======================================================

VistaEvidenciaResolucion --> AdjuntarEvidenciaResolucion : adjuntar evidencia de resolución
AdjuntarEvidenciaResolucion --> IntervencionOperativa : asociar evidencia a intervención
AdjuntarEvidenciaResolucion --> EvidenciaResolucion : guardar evidencia
AdjuntarEvidenciaResolucion --> RegistrarHistorialAccion : registrar carga de evidencia

RegistrarHistorialAccion --> HistorialAccion : crear evento de evidencia
RegistrarHistorialAccion --> Reclamo : actualizar historial

AdjuntarEvidenciaResolucion --> VistaRutaAsignada : volver a ruta asignada

@enduml
```

---

### Fronteras utilizadas

| Frontera                           | Origen             | Propósito                                                              |
| ---------------------------------- | ------------------ | ---------------------------------------------------------------------- |
| **VistaSeleccionReclamos**         | Prototipo de rutas | Permite seleccionar reclamos geolocalizados para conformar una ruta.   |
| **VistaGeneracionRuta**            | Prototipo de rutas | Permite generar el recorrido optimizado y confirmar la asignación.     |
| **VistaRutaAsignada**              | Prototipo de rutas | Permite que el agente operativo o cuadrilla consulte la ruta asignada. |
| **VistaActualizacionIntervencion** | Prototipo de rutas | Permite registrar el resultado de la intervención sobre un reclamo.    |
| **VistaEvidenciaResolucion**       | Prototipo de rutas | Permite adjuntar evidencia de la tarea realizada.                      |

---

### Controladores utilizados

| Controlador                         | Verbo de origen                    | Responsabilidad                                                       |
| ----------------------------------- | ---------------------------------- | --------------------------------------------------------------------- |
| **SeleccionarReclamos**             | seleccionar reclamos               | Obtiene reclamos pendientes y geolocalizados para un recorrido.       |
| **GenerarRutaOptimizada**           | generar ruta optimizada            | Calcula el recorrido sugerido y lo vincula a una jornada operativa.   |
| **AsignarRuta**                     | asignar ruta                       | Asocia la ruta a un agente operativo o cuadrilla.                     |
| **ConsultarRutaAsignada**           | consultar ruta asignada            | Recupera la ruta y sus puntos de intervención.                        |
| **ActualizarReclamoDesdeRecorrido** | actualizar reclamo desde recorrido | Modifica el estado del reclamo según la intervención realizada.       |
| **RegistrarIntervencionOperativa**  | registrar intervención operativa   | Registra el resultado operativo de la visita.                         |
| **AdjuntarEvidenciaResolucion**     | adjuntar evidencia de resolución   | Guarda archivos que respaldan la intervención.                        |
| **RegistrarHistorialAccion**        | registrar historial de acción      | Conserva trazabilidad sobre los cambios realizados.                   |

---

### Entidades utilizadas

| Entidad                   | Origen              | Participación en el flujo                                               |
| ------------------------- | ------------------- | ----------------------------------------------------------------------- |
| **Reclamo**               | Diagrama de dominio | Reclamo pendiente o en proceso que será incluido en una ruta.            |
| **UbicacionGeografica**   | Diagrama de dominio | Permite ubicar territorialmente el reclamo y calcular recorridos.       |
| **AreaMunicipal**         | Diagrama de dominio | Área responsable de los reclamos seleccionados.                         |
| **ZonaCobertura**         | Diagrama de dominio | Delimita el territorio donde la ruta puede operar.                      |
| **ReglaAsignacionArea**   | Diagrama de dominio | Aplica cupos y pesos por categoría para la selección diaria.            |
| **ResponsableArea**       | Diagrama de dominio | Usuario que planifica la ruta de trabajo.                               |
| **JornadaOperativa**      | Diagrama de dominio | Agrupa rutas generadas en una fecha de planificación.                   |
| **RecursoOperativo**      | Diagrama de dominio | Recurso ejecutor abstracto al que se asigna la ruta.                    |
| **AgenteOperativo**       | Diagrama de dominio | Usuario que ejecuta la ruta asignada.                                   |
| **Cuadrilla**             | Diagrama de dominio | Equipo operativo que puede recibir una ruta.                            |
| **RutaTrabajo**           | Diagrama de dominio | Recorrido generado para atender reclamos en territorio.                 |
| **PuntoRuta**             | Diagrama de dominio | Punto individual de la ruta asociado a un reclamo.                      |
| **IntervencionOperativa** | Diagrama de dominio | Resultado de la atención realizada sobre un reclamo.                    |
| **EvidenciaResolucion**   | Diagrama de dominio | Archivo que respalda la intervención realizada.                         |
| **HistorialAccion**       | Diagrama de dominio | Registro trazable de cambios y acciones sobre el reclamo.               |
| **ServicioRutas**         | Diagrama de dominio | Servicio externo que asiste el cálculo del recorrido optimizado.        |

---

### Lectura del diagrama

El **ResponsableArea** ingresa a la **VistaSeleccionReclamos** y selecciona reclamos pendientes o en proceso que cuentan con ubicación geográfica válida. El controlador **SeleccionarReclamos** consulta los reclamos disponibles, verifica su **AreaMunicipal**, valida **ZonaCobertura** y aplica **ReglaAsignacionArea** para respetar cupos y priorización.

Luego, desde la **VistaGeneracionRuta**, el controlador **GenerarRutaOptimizada** toma los reclamos seleccionados y sus coordenadas, consulta el **ServicioRutas**, crea/actualiza la **JornadaOperativa** y genera una **RutaTrabajo** compuesta por varios **PuntoRuta** ordenados.

Una vez generada la ruta, el controlador **AsignarRuta** la vincula con un **RecursoOperativo** (que puede ser **AgenteOperativo** o **Cuadrilla**), registra el área responsable y actualiza el estado de la ruta como asignada.

El **AgenteOperativo** o la **Cuadrilla** consulta la ruta mediante la **VistaRutaAsignada**. El controlador **ConsultarRutaAsignada** recupera la **RutaTrabajo**, los **PuntoRuta**, los **Reclamos** asociados y sus ubicaciones.

Durante el recorrido, el usuario accede a la **VistaActualizacionIntervencion**. Allí, el controlador **ActualizarReclamoDesdeRecorrido** identifica el punto visitado y actualiza el estado del **Reclamo**. Luego, **RegistrarIntervencionOperativa** crea una **IntervencionOperativa** asociada al **RecursoOperativo** que ejecutó la tarea.

Cada intervención genera un registro mediante **RegistrarHistorialAccion**, permitiendo conservar trazabilidad sobre los cambios realizados. Si corresponde, el usuario accede a la **VistaEvidenciaResolucion** y el controlador **AdjuntarEvidenciaResolucion** guarda una **EvidenciaResolucion** asociada a la intervención.

---

### Observación metodológica

Este diagrama mantiene las mismas reglas aplicadas al diagrama de robustez de creación de reclamo:

| Tipo         | Criterio aplicado                                            |
| ------------ | ------------------------------------------------------------ |
| **Boundary** | Son únicamente vistas o pantallas definidas en el prototipo. |
| **Control**  | Son verbos derivados de los casos de uso.                    |
| **Entity**   | Son conceptos pertenecientes al diagrama de dominio.         |

No se incluyen elementos técnicos como microservicios, APIs, DTOs, bases de datos, Prisma, Redis, NATS o controladores de framework. Esos componentes corresponden al diagrama de clases o a la arquitectura técnica.
