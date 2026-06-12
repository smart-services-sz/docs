# Prototipo Rustico (Lamina de Boceto) — CR-01 Crear Reclamo

## Version SVG (entregable visual)

![Prototipo rustico CR-01 por capas](./prototipo-rustico.svg)

## Objetivo
Representar en un solo boceto el flujo real de creacion de reclamo, considerando canal de entrada generico, con WhatsApp como canal principal, y el recorrido completo por gateway, ms-ai, ms-geo y ms-reclamos.

## Criterio de Prototipo
- Es un dibujo documental (no aplicacion ejecutable).
- Modela el flujo operativo real del sistema.
- El concepto de canal es general: `canal` puede ser WhatsApp, web u otro.
- WhatsApp se explicita como canal principal del proyecto.

## Definicion de Canal
- Canal principal: WhatsApp.
- Canales secundarios posibles: web, app, otros conectores.
- Todos ingresan al mismo punto de entrada (`/api/inbound/messages`) con metadatos de canal.

## Flujo Core CR-01 (resumen)
1. Ciudadano envia mensaje por canal (principalmente WhatsApp).
2. Gateway recibe, sanitiza, aplica idempotencia + debounce y publica evento.
3. ms-ai interpreta con IA, recolecta datos y mantiene estado conversacional en Redis.
4. Si faltan datos, responde por el mismo canal y continua el ciclo.
5. Con datos completos, ms-ai solicita geocodificacion a ms-geo.
6. ms-geo consulta proveedor geografico y devuelve componentes de direccion.
7. ms-ai valida zona de servicio.
8. Si la zona es invalida, solicita nueva direccion y reintenta.
9. Si la zona es valida, ms-ai solicita creacion en ms-reclamos.
10. ms-reclamos persiste reclamo + historial (Prisma/PostgreSQL) y devuelve `reclamoId`.
11. Se envia confirmacion final por el mismo canal de origen.

## Trazabilidad Prototipo -> Robustez

| Elemento del prototipo | Boundary/Control en robustez |
|---|---|
| Canal de entrada (WhatsApp principal) | CanalEntradaUI |
| Solicitud de mas datos por chat | CanalEntradaUI + AiProcessService |
| Pedido de nueva direccion | VistaReintentoDireccionUI |
| Confirmacion final con ID | VistaConfirmacionUI |
| Orquestacion de negocio | InboundService, AiProcessService, GeoService, ReclamosService |

## Nota para Defensa Oral
El prototipo esta centrado en la logica real de creacion de reclamo por canal conversacional. No busca definir interfaz visual final, sino demostrar el recorrido funcional completo del caso core CR-01.
