# Certificacion de Patrones Implementados

Documento breve para anexar en el apartado 10.5.10 Patrones de Diseno de la tesis.

---

### [10.5.10 Patrones de Diseno]()

**Pattern OptimizacionRutasEstrategia**

**based on** *Strategy*

**because**

**Cambios previstos:**

La optimizacion de rutas puede cambiar por disponibilidad de proveedores, costos, latencia o precision. Se requiere poder alternar entre una estrategia local, una estrategia externa de mapas y un fallback sin modificar la orquestacion principal.

**Necesidades funcionales:**

Durante la simulacion/generacion de rutas, el sistema debe elegir dinamicamente como optimizar el orden de atencion y conservar una salida uniforme para el resto del flujo.

**Restricciones de diseno:**

La logica de seleccion de algoritmo no debe mezclarse con la logica de negocio de asignacion de reclamos. Cada algoritmo debe ser intercambiable y cumplir el mismo contrato.

**where**

Strategy is RouteOptimizationStrategy
ConcreteStrategy is LocalOptimizationStrategy
ConcreteStrategy is GoogleMapsOptimizationStrategy
ConcreteStrategy is FallbackOptimizationStrategy
Context is RoutingPlannerContext
ContextOperation() is optimize(routes, options)
Client is RoutingService
Request is routes: RouteDraft[]
Parameters is RouteOptimizationOptions
Result is RouteOptimizationResult

**comments**

RoutingPlannerContext selecciona la estrategia segun useGoogleOptimization. Si esta deshabilitado, aplica LocalOptimizationStrategy. Si esta habilitado, usa FallbackOptimizationStrategy con GoogleMapsOptimizationStrategy como primaria y LocalOptimizationStrategy como respaldo.

RoutingService permanece desacoplado del detalle de cada algoritmo y solo consume optimize(routes, options) desde el contexto.

Este patron permite evolucionar la optimizacion de rutas sin impactar la capa de aplicacion ni el flujo operativo.

---

**Pattern CicloVidaRutaPorEstado**

**based on** *State*

**because**

**Cambios previstos:**

El ciclo de vida de una ruta puede incorporar nuevos estados o reglas de transicion (por ejemplo, pausada, replanificada o bloqueada). Se necesita evolucionar transiciones sin introducir condicionales dispersos en el servicio de aplicacion.

**Necesidades funcionales:**

Cada cambio de estado de ruta debe aplicar reglas consistentes para status, startedAt y completedAt, incluyendo transiciones por inicio de ejecucion y cierre automatico al completar puntos.

**Restricciones de diseno:**

Las reglas de transicion deben concentrarse en objetos de estado y no en if/else repetidos dentro del servicio cliente. El cliente debe delegar la transicion al contexto de estado.

**where**

State is RouteLifecycleState
ConcreteState is AssignedState
ConcreteState is InProgressState
ConcreteState is CompletedState
ConcreteState is CancelledState
Context is RouteLifecycleContext
StateFactory is RouteStateFactory
ContextOperation() is transition(params)
StateOperation() is transitionTo(target, context)
Client is RoutingService
Request is currentStatus + targetStatus + startedAt + now
Result is RouteStatusUpdate

**comments**

RoutingService delega cambios de estado en RouteLifecycleContext, tanto en updateRouteStatus como durante registerIntervention cuando inicia o completa rutas.

RouteStateFactory resuelve el estado concreto desde el estado actual y cada ConcreteState aplica su logica de transicion de forma encapsulada.

Este patron reduce acoplamiento, mejora trazabilidad de reglas de negocio y facilita extender el ciclo de vida de rutas con cambios localizados.

---

## Evidencia de certificacion en codigo

ms-routing/src/routing/patterns/strategy/route-optimization-strategy.interface.ts
ms-routing/src/routing/patterns/strategy/local-optimization.strategy.ts
ms-routing/src/routing/patterns/strategy/google-maps-optimization.strategy.ts
ms-routing/src/routing/patterns/strategy/fallback-optimization.strategy.ts
ms-routing/src/routing/patterns/strategy/routing-planner.context.ts
ms-routing/src/routing/patterns/state/route-lifecycle-state.interface.ts
ms-routing/src/routing/patterns/state/route-lifecycle.states.ts
ms-routing/src/routing/patterns/state/route-state.factory.ts
ms-routing/src/routing/patterns/state/route-lifecycle.context.ts
ms-routing/src/routing/routing.service.ts
