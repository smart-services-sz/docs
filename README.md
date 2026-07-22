# SmartService — Documentación del Sistema

Documentación técnica y de diseño del backend de SmartService, un sistema de gestión de reclamos ciudadanos orientado a microservicios.

---

## Índice

| Documento | Descripción |
|---|---|
| [Documentación Técnica](./tecnica/README.md) | Arquitectura, flujos, variables de entorno, instrucciones de ejecución |
| [Diagrama de Arquitectura](./diagramas/arquitectura-microservicios.md) | Vista por capas del stack tecnológico con CR-01 y CR-02 |
| [Diagrama de Caso de Uso](./diagramas/caso-de-uso.md) | Actores, casos de uso, relaciones `<<include>>` y `<<extend>>` |
| [Diagrama de Clases - CR-02](./diagramas/clases-asignar-rutas.md) | Diseño de clases técnico para generación de rutas optimizadas |
| [Diagrama de Dominio](./diagramas/dominio.md) | Entidades del mundo real y sus relaciones |
| [Diagrama de Robustez](./diagramas/robustez.md) | Flujo de comunicación entre componentes del sistema |
| [Diagrama de Clases](./diagramas/clases.md) | Módulos, clases y sus relaciones estructurales |
| [Patrones de Diseño](./diagramas/patrones.md) | Patrones aplicados en el sistema con justificación |

---

## Vista General

```
Cliente (WhatsApp / Web / Email)
        │  HTTP POST
        ▼
   [ Gateway ]  ← puerto 3000
        │  NATS: ai.process-inbound-message
        ▼
   [ ms-ai ]   ← OpenAI GPT-4o-mini + Redis
        │  NATS: geo.geocode-address
        ▼
   [ ms-geo ]  ← Google Geocoding API
        │  (respuesta addressComponents)
        ▼
   [ ms-ai ]   (valida zona geográfica)
        │  NATS: reclamos.create
        ▼
   [ ms-reclamos ] ← PostgreSQL (Prisma 7)
```

---

> Los diagramas están escritos en **PlantUML**. Podés renderizarlos en:
> - [https://www.plantuml.com/plantuml/uml/](https://www.plantuml.com/plantuml/uml/)
> - VS Code con la extensión **PlantUML** (jebbs.plantuml)
