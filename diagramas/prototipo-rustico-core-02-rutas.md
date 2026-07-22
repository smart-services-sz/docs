# Prototipo Rustico (Lamina de Boceto) - CR-02 Generacion de Rutas

## Objetivo
Representar el flujo operativo real del core 02: seleccion de reclamos, generacion de ruta optimizada, asignacion a recurso operativo, ejecucion en campo y adjunto de evidencia.

## Criterio de Prototipo
- Es un prototipo rustico documental para tesis (no UI final de producto).
- Las fronteras del futuro diagrama de robustez salen de las vistas de este prototipo.
- Los controladores salen de verbos del requerimiento.
- Las entidades salen del diagrama de dominio actualizado.

## Vistas (Fronteras de robustez)
- VistaSeleccionReclamos
- VistaGeneracionRuta
- VistaRutaAsignada
- VistaActualizacionIntervencion
- VistaEvidenciaResolucion

## Laminas SVG (entregable visual)

### 1) VistaSeleccionReclamos
![VistaSeleccionReclamos](./cr02-01-vista-seleccion-reclamos.svg)

### 2) VistaGeneracionRuta
![VistaGeneracionRuta](./cr02-02-vista-generacion-ruta.svg)

### 3) VistaRutaAsignada
![VistaRutaAsignada](./cr02-03-vista-ruta-asignada.svg)

### 4) VistaActualizacionIntervencion
![VistaActualizacionIntervencion](./cr02-04-vista-actualizacion-intervencion.svg)

### 5) VistaEvidenciaResolucion
![VistaEvidenciaResolucion](./cr02-05-vista-evidencia-resolucion.svg)

## Flujo CR-02 (resumen)
1. Responsable de area abre VistaSeleccionReclamos.
2. Selecciona reclamos elegibles por area, categoria y ubicacion.
3. Avanza a VistaGeneracionRuta y ejecuta generar ruta optimizada.
4. Asigna la ruta a un recurso operativo (agente o cuadrilla).
5. Recurso operativo consulta la ruta en VistaRutaAsignada.
6. Registra resultados en VistaActualizacionIntervencion.
7. Adjunta evidencia en VistaEvidenciaResolucion.
8. Se registra trazabilidad sobre el reclamo.

## Trazabilidad Prototipo -> Robustez

| Vista del prototipo | Boundary en robustez | Verbos/Controladores esperados |
|---|---|---|
| VistaSeleccionReclamos | VistaSeleccionReclamos | seleccionar reclamos |
| VistaGeneracionRuta | VistaGeneracionRuta | generar ruta optimizada, asignar ruta |
| VistaRutaAsignada | VistaRutaAsignada | consultar ruta asignada |
| VistaActualizacionIntervencion | VistaActualizacionIntervencion | actualizar reclamo desde recorrido, registrar intervencion operativa, registrar historial de accion |
| VistaEvidenciaResolucion | VistaEvidenciaResolucion | adjuntar evidencia de resolucion |

## Trazabilidad Prototipo -> Entidades de Dominio

| Vista del prototipo | Entidades del dominio involucradas |
|---|---|
| VistaSeleccionReclamos | Reclamo, UbicacionGeografica, AreaMunicipal, ZonaCobertura, ReglaAsignacionArea, ResponsableArea |
| VistaGeneracionRuta | JornadaOperativa, RutaTrabajo, PuntoRuta, ServicioRutas, RecursoOperativo |
| VistaRutaAsignada | RutaTrabajo, PuntoRuta, RecursoOperativo, Reclamo |
| VistaActualizacionIntervencion | IntervencionOperativa, HistorialAccion, Reclamo, PuntoRuta |
| VistaEvidenciaResolucion | EvidenciaResolucion, IntervencionOperativa, HistorialAccion |

## Maqueta navegable
- Archivo HTML del prototipo: public-site/prototipo-rutas-core-02.html

## Nota para defensa oral
Este prototipo no intenta definir visual final. Su funcion es metodologica: fijar fronteras (vistas), verbos de control y entidades para construir el diagrama de robustez CR-02 con trazabilidad completa.
