# Diagrama de Dominio - Core 02: Asignación de Rutas Optimizadas

## Descripción

El presente diagrama de dominio representa los conceptos principales vinculados con el segundo requerimiento core de SmartService: la asignación de rutas optimizadas para la atención operativa de reclamos geolocalizados.

Este modelo no reemplaza al diagrama de dominio correspondiente a la creación de reclamos por canales, sino que lo extiende. En este segundo núcleo funcional, el reclamo ya existe, posee una ubicación geográfica válida y se encuentra disponible para ser seleccionado por un responsable municipal con el objetivo de conformar un recorrido de trabajo.

El dominio se centra en la planificación operativa de reclamos, la generación de una ruta de trabajo, la asignación a una cuadrilla o agente operativo, la consulta del recorrido, la actualización del resultado de la intervención y la carga de evidencia de resolución.

No se incluyen controladores, servicios técnicos, APIs, DTOs, bases de datos ni elementos propios de infraestructura. El único servicio externo representado es el **Servicio de Rutas**, ya que conceptualmente participa en el cálculo del recorrido optimizado.

---

## PlantUML

```plantuml id="lm7gst"
@startuml dominio_rutas_smartservice

skinparam classAttributeIconSize 0
skinparam classFontStyle bold
skinparam linetype ortho
skinparam nodesep 70
skinparam ranksep 80
hide methods

title Diagrama de Dominio - Core 02: Asignación de Rutas Optimizadas

' ======================================================
' ENTIDADES BASE DEL DOMINIO
' ======================================================

class Reclamo {
  codigoSeguimiento : String
  problema : String
  categoria : CategoriaReclamo
  prioridad : PrioridadReclamo
  estado : EstadoReclamo
  creadoEn : DateTime
  actualizadoEn : DateTime
}

class UbicacionGeografica {
  direccionTexto : String
  latitud : Float
  longitud : Float
  localidad : String
  provincia : String
  validada : Boolean
}

class AreaMunicipal {
  nombre : String
  descripcion : String
  activa : Boolean
}

class ZonaCobertura {
  nombre : String
  minLat : Float
  maxLat : Float
  minLng : Float
  maxLng : Float
}

class ReglaAsignacionArea {
  categoria : CategoriaReclamo
  cupoDiario : Integer
  pesoPrioridad : Integer
}

' ======================================================
' ACTORES OPERATIVOS COMO CONCEPTOS DEL DOMINIO
' ======================================================

class ResponsableArea {
  nombre : String
  apellido : String
  correo : String
  activo : Boolean
}

class AgenteOperativo {
  nombre : String
  apellido : String
  telefono : String
  activo : Boolean
}

class Cuadrilla {
  nombre : String
  descripcion : String
  activa : Boolean
}

abstract class RecursoOperativo {
  identificador : String
  activo : Boolean
}

class JornadaOperativa {
  fechaPlanificacion : Date
  estado : EstadoJornada
}

' ======================================================
' RUTAS OPERATIVAS
' ======================================================

class RutaTrabajo {
  codigoRuta : String
  fechaCreacion : DateTime
  fechaProgramada : DateTime
  estado : EstadoRuta
  criterioOptimizacion : CriterioOptimizacion
  distanciaTotalEstimadaKm : Float
  duracionTotalEstimadaMin : Integer
  observacion : String
}

class PuntoRuta {
  orden : Integer
  distanciaEstimadaKm : Float
  tiempoEstimadoMin : Integer
  estado : EstadoPuntoRuta
}

class IntervencionOperativa {
  resultado : ResultadoIntervencion
  observacion : String
  fechaIntervencion : DateTime
}

class EvidenciaResolucion {
  tipo : TipoEvidencia
  nombreArchivo : String
  urlArchivo : String
  descripcion : String
  creadaEn : DateTime
}

class HistorialAccion {
  accion : String
  descripcion : String
  fechaHora : DateTime
}

class ServicioRutas <<servicio externo>> {
  proveedor : String
  criterioCalculo : String
}

' ======================================================
' ENUMERACIONES COMO NOTAS
' ======================================================

note right of Reclamo
  EstadoReclamo:
  pendiente
  en_proceso
  resuelto
  rechazado
  cerrado

  CategoriaReclamo:
  agua_y_cloacas
  alumbrado
  baches_y_pavimento
  arbolado
  residuos
  electricidad
  gas
  transporte
  infraestructura
  otros

  PrioridadReclamo:
  alta
  media
  baja
end note

note bottom of JornadaOperativa
  EstadoJornada:
  propuesta
  confirmada
  cancelada
end note

note bottom of RutaTrabajo
  EstadoRuta:
  asignada
  en_recorrido
  completada
  cancelada

  CriterioOptimizacion:
  cercania
  prioridad
  menor_distancia
  menor_tiempo
  mixto
end note

note bottom of PuntoRuta
  EstadoPuntoRuta:
  pendiente
  visitado
  omitido
  reprogramado
end note

note bottom of IntervencionOperativa
  ResultadoIntervencion:
  resuelto
  no_resuelto
  requiere_nueva_visita
  no_corresponde
end note

note bottom of EvidenciaResolucion
  TipoEvidencia:
  imagen
  video
  documento
end note

' ======================================================
' RELACIONES PRINCIPALES
' ======================================================

Reclamo "1" *-- "1" UbicacionGeografica : posee ubicación
Reclamo "0..*" --> "1" AreaMunicipal : corresponde a
AreaMunicipal "1" *-- "1..*" ZonaCobertura : define cobertura
AreaMunicipal "1" o-- "0..*" ReglaAsignacionArea : aplica reglas

RecursoOperativo <|-- AgenteOperativo
RecursoOperativo <|-- Cuadrilla

AreaMunicipal "1" --> "1..*" ResponsableArea : tiene responsables
AreaMunicipal "1" --> "1..*" RecursoOperativo : coordina recursos
Cuadrilla "1" o-- "1..*" AgenteOperativo : integra

ResponsableArea "1" --> "0..*" JornadaOperativa : planifica
JornadaOperativa "1" *-- "0..*" RutaTrabajo : agrupa
RutaTrabajo "0..*" --> "1" AreaMunicipal : pertenece a
RutaTrabajo "0..*" --> "0..1" RecursoOperativo : asignada a

RutaTrabajo "1" *-- "1..*" PuntoRuta : contiene
PuntoRuta "1" --> "1" Reclamo : atiende reclamo

ServicioRutas "1" ..> "0..*" RutaTrabajo : optimiza recorrido
ServicioRutas "1" ..> "1..*" PuntoRuta : ordena puntos

PuntoRuta "0..1" --> "0..1" IntervencionOperativa : registra intervención
IntervencionOperativa "1" --> "1" Reclamo : actualiza
IntervencionOperativa "0..*" --> "1" RecursoOperativo : realizada por

IntervencionOperativa "1" *-- "0..*" EvidenciaResolucion : adjunta
Reclamo "1" *-- "0..*" HistorialAccion : registra historial
IntervencionOperativa "1" --> "1..*" HistorialAccion : genera

@enduml
```

---

## Entidades del dominio

| Entidad                   | Descripción                                                                                                                                               |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Reclamo**               | Incidencia ya registrada en SmartService. Para formar parte de una ruta debe encontrarse pendiente, asignada o en proceso, y contar con ubicación válida. |
| **UbicacionGeografica**   | Dirección y coordenadas asociadas al reclamo. Es necesaria para poder incluir el reclamo en una ruta optimizada.                                          |
| **AreaMunicipal**         | Área responsable de atender los reclamos de determinada categoría o competencia operativa.                                                                |
| **ZonaCobertura**         | Polígono o caja geográfica de cobertura operativa del área municipal.                                                                                    |
| **ReglaAsignacionArea**   | Regla operativa del área para distribuir cupos diarios y pesos de prioridad por categoría.                                                               |
| **ResponsableArea**       | Usuario o responsable municipal que planifica recorridos y selecciona reclamos para una ruta de trabajo.                                                  |
| **JornadaOperativa**      | Jornada de planificación (por fecha) que agrupa una o más rutas de trabajo.                                                                              |
| **RecursoOperativo**      | Recurso ejecutor abstracto al que se asigna una ruta: agente individual o cuadrilla.                                                                     |
| **AgenteOperativo**       | Persona encargada de ejecutar tareas en territorio y actualizar el resultado de la intervención.                                                          |
| **Cuadrilla**             | Grupo operativo que puede recibir una ruta asignada para resolver reclamos en campo.                                                                      |
| **RutaTrabajo**           | Recorrido planificado que agrupa reclamos geolocalizados y define una secuencia de atención.                                                              |
| **PuntoRuta**             | Punto individual dentro de una ruta. Cada punto se vincula con un reclamo y posee un orden de visita.                                                     |
| **IntervencionOperativa** | Resultado de la acción realizada por el agente o cuadrilla sobre un reclamo incluido en la ruta.                                                          |
| **EvidenciaResolucion**   | Archivo adjunto que respalda la intervención realizada, como imagen, video o documento.                                                                   |
| **HistorialAccion**       | Registro trazable de acciones realizadas sobre el reclamo, incluyendo cambios derivados de la intervención operativa.                                     |
| **ServicioRutas**         | Servicio externo utilizado para calcular u ordenar los puntos de una ruta optimizada.                                                                     |

---

## Relaciones principales

| Relación                                        | Descripción                                                                                 |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Reclamo - UbicacionGeografica**               | Cada reclamo debe poseer una ubicación válida para poder participar en una ruta optimizada. |
| **Reclamo - AreaMunicipal**                     | El reclamo corresponde a un área responsable según su categoría o asignación interna.       |
| **AreaMunicipal - ZonaCobertura**               | El área define su cobertura territorial para determinar elegibilidad de reclamos.            |
| **AreaMunicipal - ReglaAsignacionArea**         | El área define reglas de cupos y priorización por categoría para la asignación diaria.       |
| **AreaMunicipal - ResponsableArea**             | Cada área puede tener responsables encargados de planificar recorridos.                     |
| **AreaMunicipal - RecursoOperativo**            | El área cuenta con recursos operativos (agentes y cuadrillas) para ejecución en campo.      |
| **ResponsableArea - JornadaOperativa**          | El responsable planifica jornadas, y en cada jornada organiza rutas de trabajo.              |
| **RutaTrabajo - PuntoRuta**                     | Una ruta se compone de uno o más puntos de atención.                                        |
| **PuntoRuta - Reclamo**                         | Cada punto de la ruta corresponde a un reclamo concreto.                                    |
| **RutaTrabajo - RecursoOperativo**              | La ruta se asigna a un recurso operativo, que puede ser agente individual o cuadrilla.       |
| **ServicioRutas - RutaTrabajo**                 | El servicio externo asiste en la optimización del recorrido.                                |
| **PuntoRuta - IntervencionOperativa**           | Cada punto puede registrar una intervención realizada en territorio.                        |
| **IntervencionOperativa - Reclamo**             | La intervención actualiza el reclamo asociado.                                              |
| **IntervencionOperativa - EvidenciaResolucion** | La intervención puede adjuntar evidencia de resolución.                                     |
| **Reclamo - HistorialAccion**                   | El reclamo conserva trazabilidad de los cambios realizados.                                 |

---

## Lectura conceptual del dominio

El proceso comienza con un conjunto de **Reclamos** previamente registrados. Para poder ser incluidos en una ruta de trabajo, estos reclamos deben contar con una **UbicacionGeografica** válida, pertenecer a un **AreaMunicipal** y caer dentro de una **ZonaCobertura** vigente.

Cada **AreaMunicipal** opera con **ReglaAsignacionArea** (cupos por categoría y prioridad) que condiciona la selección diaria. El **ResponsableArea** planifica una **JornadaOperativa** y dentro de ella genera una o más **RutaTrabajo**.

Cada ruta se compone de varios **PuntoRuta**, donde cada punto representa un reclamo concreto que debe ser atendido en territorio.

El **ServicioRutas** participa como servicio externo encargado de asistir el ordenamiento del recorrido. A partir de las ubicaciones de los reclamos, el sistema puede sugerir un orden de atención según criterios como cercanía, menor distancia, menor tiempo o prioridad.

Una vez generada, la ruta se asigna a un **RecursoOperativo** (un **AgenteOperativo** o una **Cuadrilla**). Durante el recorrido, cada reclamo puede recibir una **IntervencionOperativa**, donde se registra si fue resuelto, si requiere nueva visita, si no corresponde o si no pudo resolverse.

Cuando el agente o cuadrilla realiza una intervención, puede adjuntar **EvidenciaResolucion**, como una fotografía o documento que respalde la tarea realizada. Además, cada intervención genera registros en el **HistorialAccion** del reclamo, manteniendo la trazabilidad del proceso.

De esta manera, el dominio representa el ciclo completo de planificación y ejecución operativa: selección de reclamos geolocalizados, generación de ruta, asignación a personal operativo, intervención en territorio, actualización del reclamo y carga de evidencia.

---

## Alineación con casos de uso

| Caso de uso                                                  | Entidades principales involucradas                                                    |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| **CU-005-001 Seleccionar reclamos para recorrido**           | `Reclamo`, `UbicacionGeografica`, `AreaMunicipal`, `ZonaCobertura`, `ReglaAsignacionArea`, `ResponsableArea` |
| **CU-005-002 Generar ruta optimizada de trabajo**            | `JornadaOperativa`, `RutaTrabajo`, `PuntoRuta`, `Reclamo`, `ServicioRutas`, `UbicacionGeografica`             |
| **CU-005-003 Consultar ruta asignada**                       | `RutaTrabajo`, `PuntoRuta`, `RecursoOperativo`, `AgenteOperativo`, `Cuadrilla`, `Reclamo`                      |
| **CU-005-004 Actualizar reclamos desde recorrido operativo** | `IntervencionOperativa`, `RecursoOperativo`, `Reclamo`, `PuntoRuta`, `HistorialAccion`                         |
| **CU-005-005 Adjuntar evidencia de resolución**              | `IntervencionOperativa`, `EvidenciaResolucion`, `Reclamo`, `HistorialAccion`                                    |

---

## Fronteras sugeridas para el futuro diagrama de robustez

A partir de este dominio y del prototipo de interfaz, las fronteras para el diagrama de robustez del requerimiento de rutas podrían ser:

| Vista / Frontera                   | Propósito                                                                      |
| ---------------------------------- | ------------------------------------------------------------------------------ |
| **VistaSeleccionReclamos**         | Permite seleccionar reclamos geolocalizados para conformar una ruta.           |
| **VistaGeneracionRuta**            | Permite visualizar los puntos seleccionados y generar el recorrido optimizado. |
| **VistaRutaAsignada**              | Permite que el agente operativo o cuadrilla consulte la ruta asignada.         |
| **VistaActualizacionIntervencion** | Permite registrar el resultado de la intervención sobre un reclamo.            |
| **VistaEvidenciaResolucion**       | Permite adjuntar evidencia de la tarea realizada.                              |

---

## Controladores sugeridos para robustez

Los controladores deben derivarse de los verbos utilizados en los casos de uso:

| Controlador conceptual                 | Casos de uso relacionados |
| -------------------------------------- | ------------------------- |
| **seleccionar reclamos**               | CU-005-001                |
| **generar ruta optimizada**            | CU-005-002                |
| **asignar ruta**                       | CU-005-002 / CU-005-003   |
| **consultar ruta asignada**            | CU-005-003                |
| **actualizar reclamo desde recorrido** | CU-005-004                |
| **registrar intervención operativa**   | CU-005-004                |
| **adjuntar evidencia de resolución**   | CU-005-005                |
| **registrar historial de acción**      | CU-005-004 / CU-005-005   |

---

## Criterio de alcance

Este diagrama debe entenderse como una extensión del dominio principal de SmartService. El primer dominio cubre la creación del reclamo por canales ciudadanos. Este segundo dominio cubre la gestión operativa posterior, cuando los reclamos ya existen y deben ser organizados territorialmente para su resolución.

Por lo tanto, el concepto **Reclamo** funciona como punto de unión entre ambos dominios:

```text
Creación de reclamo por canales
        ↓
      Reclamo
        ↓
Asignación de rutas optimizadas
```

Esta separación permite mantener el modelo simple, evitar un diagrama de dominio excesivamente grande y facilitar la construcción posterior de diagramas de robustez independientes para cada requerimiento core.
