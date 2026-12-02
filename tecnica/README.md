# SmartService — Documentación Técnica

## Descripción General

SmartService es un sistema backend de microservicios para la gestión de reclamos ciudadanos municipales. Permite a los ciudadanos reportar problemas (baches, fallas de agua, alumbrado, etc.) a través de múltiples canales de comunicación (WhatsApp, Web, Email), usando un asistente conversacional de inteligencia artificial que guía el proceso, valida la ubicación geográfica y persiste el reclamo en una base de datos relacional.

---

## Arquitectura del Sistema

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENTES EXTERNOS                    │
│         WhatsApp · Web · Email · Instagram              │
└──────────────────────┬──────────────────────────────────┘
                       │ HTTP POST
                       ▼
┌─────────────────────────────────────────────────────────┐
│                   GATEWAY  :3000                        │
│  • InboundController   (recibe mensajes HTTP)          │
│  • InboundService      (sanitiza, idempotencia,        │
│                          debounce, despacha a NATS)     │
│  • Redis               (idempotencia + debounce)        │
│  • Swagger UI          /api/docs                       │
└──────────────────────┬──────────────────────────────────┘
                       │ NATS: ai.process-inbound-message
                       ▼
┌─────────────────────────────────────────────────────────┐
│                    MS-AI                                │
│  • AiProcessController  (suscriptor NATS)              │
│  • AiProcessService     (máquina de estados)           │
│  • AiInterpreterService (OpenAI GPT-4o-mini)           │
│  • Redis                (ConversationState TTL 24h)     │
└────────┬────────────────────────────┬───────────────────┘
         │ NATS: geo.geocode-address  │ NATS: reclamos.create
         ▼                            ▼
┌─────────────────┐      ┌────────────────────────────────┐
│    MS-GEO       │      │          MS-RECLAMOS           │
│  • GeoService   │      │  • ReclamosController          │
│  • Google Maps  │      │  • ReclamosService             │
│    Geocoding    │      │  • PrismaService               │
│    API          │      │  • PostgreSQL (Prisma 7)       │
└─────────────────┘      └────────────────────────────────┘
```

---

## Microservicios

### Gateway

| Aspecto | Detalle |
|---|---|
| **Puerto** | 3000 |
| **Protocolo de entrada** | HTTP REST |
| **Protocolo de salida** | NATS (pub/sub + request/reply) |
| **Responsabilidad** | Recibir mensajes externos, sanitizar, deduplicar (idempotencia), acumular (debounce) y despachar a ms-ai |
| **Infraestructura** | Redis (idempotencia + debounce) |

**Endpoint principal:**
```
POST /api/inbound/messages
```

Este endpoint acepta canales como web o email. Los mensajes de WhatsApp ingresan exclusivamente por `POST /api/webhooks/meta/whatsapp` con una firma válida de Meta.

**Cuerpo del request:**
```json
{
  "channel": "web",
  "channelIdentity": {
    "type": "phone",
    "value": "+5493415551234"
  },
  "externalMessageId": "web-message-001",
  "messageText": "Hola quiero hacer un reclamo",
  "responseWindow": {
    "debounceMs": 2000,
    "delayMs": 0,
    "maxAccumulationMs": 8000
  }
}
```

**Variables de entorno:**
```env
NODE_ENV=development
PORT=3000
NATS_SERVERS=nats://localhost:4222
REDIS_URL=redis://localhost:6379
INBOUND_IDEMPOTENCY_TTL_SECONDS=86400
INBOUND_CONTEXT_TTL_SECONDS=86400
INBOUND_MESSAGE_HISTORY_LIMIT=20
INBOUND_MIN_DEBOUNCE_MS=800
INBOUND_MIN_DEBOUNCE_WHATSAPP_MS=2000
JWT_ACCESS_SECRET=<secret>
```

---

### ms-ai

| Aspecto | Detalle |
|---|---|
| **Protocolo** | NATS microservicio |
| **Tópico de entrada** | `ai.process-inbound-message` |
| **Tópicos que emite** | `geo.geocode-address`, `reclamos.create` |
| **Responsabilidad** | Gestionar la conversación con el ciudadano usando OpenAI, extraer datos del reclamo, clasificar categoría/prioridad, validar zona geográfica |
| **Infraestructura** | Redis (ConversationState), OpenAI API |

**Flujo de fases de conversación:**

```
greeting
  └─► collecting_data
        └─► ready_for_claim_creation
              ├─► [zona válida] → done
              └─► [zona inválida] → collecting_data (pide nueva dirección)
```

**Categorías de reclamo:**

| Valor | Descripción |
|---|---|
| `agua_y_cloacas` | Pérdidas de agua, cloacas obstruidas |
| `alumbrado` | Farolas rotas, zonas sin luz |
| `baches_y_pavimento` | Baches en calles o veredas |
| `arbolado` | Árboles caídos o peligrosos |
| `residuos` | Basura acumulada, no recolección |
| `electricidad` | Cortes eléctricos, cables caídos |
| `gas` | Pérdidas de gas (prioridad siempre ALTA) |
| `transporte` | Problemas con transporte público |
| `infraestructura` | Obras, puentes, semáforos |
| `otros` | Sin categoría específica |

**Variables de entorno:**
```env
NODE_ENV=development
NATS_SERVERS=nats://localhost:4222
REDIS_URL=redis://localhost:6379
AI_CONVERSATION_TTL_SECONDS=86400
OPENAI_API_KEY=<tu-api-key>
OPENAI_MODEL=gpt-4o-mini
GEO_ALLOWED_COUNTRIES=Argentina
GEO_ALLOWED_ADMIN_AREAS=Funes,Santa Fe
```

---

### ms-geo

| Aspecto | Detalle |
|---|---|
| **Protocolo** | NATS microservicio |
| **Tópico de entrada** | `geo.geocode-address` |
| **Responsabilidad** | Convertir una dirección textual en coordenadas y componentes geográficos usando Google Geocoding API |
| **Infraestructura** | Google Maps Geocoding API |

**Respuesta:**
```json
{
  "lat": -32.8833,
  "lng": -60.9218,
  "formattedAddress": "Av. Los Lapachos 200, Funes, Santa Fe, Argentina",
  "addressComponents": {
    "country": "Argentina",
    "adminArea": "Santa Fe",
    "locality": "Funes"
  }
}
```

**Variables de entorno:**
```env
NODE_ENV=development
NATS_SERVERS=nats://localhost:4222
GOOGLE_MAPS_API_KEY=<tu-api-key>
GOOGLE_GEOCODING_URL=https://maps.googleapis.com/maps/api/geocode/json
```

---

### ms-reclamos

| Aspecto | Detalle |
|---|---|
| **Protocolo** | NATS microservicio |
| **Tópico de entrada** | `reclamos.create` |
| **Responsabilidad** | Persistir el reclamo y su historial de mensajes en PostgreSQL usando Prisma 7 |
| **Infraestructura** | PostgreSQL 16, Prisma 7 con driver adapter (`@prisma/adapter-pg`) |

**Payload recibido (`reclamos.create`):**
```json
{
  "correlationId": "uuid-v4",
  "contactKey": "+5493415551234",
  "canal": "whatsapp",
  "correo": "vecino@gmail.com",
  "dni": "31456789",
  "problema": "hay un bache en la esquina",
  "direccion": "Av. Los Lapachos 200, Funes, Santa Fe",
  "lat": -32.8833,
  "lng": -60.9218,
  "categoria": "baches_y_pavimento",
  "prioridad": "media",
  "mensajes": [
    { "origen": "usuario", "texto": "Hola quiero hacer un reclamo", "creadoEn": "2026-05-05T14:30:00Z" },
    { "origen": "asistente", "texto": "¡Hola! ¿Cuál es tu correo?", "creadoEn": "2026-05-05T14:30:01Z" }
  ]
}
```

**Variables de entorno:**
```env
NODE_ENV=development
NATS_SERVERS=nats://localhost:4222
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/smartservice_reclamos?schema=public"
```

---

## Infraestructura

### Docker Compose

El archivo `docker-compose.yml` en la raíz del workspace levanta los servicios de infraestructura:

```bash
# Levantar infraestructura
docker compose up -d

# Verificar estado
docker compose ps
```

| Servicio | Imagen | Puerto | Descripción |
|---|---|---|---|
| `postgres` | postgres:16-alpine | 5432 | Base de datos PostgreSQL |
| `nats` | nats:latest | 4222, 8222 | Message broker |
| `redis` | redis:alpine | 6379 | Cache y estado |

### Base de Datos — Esquema

**Tabla `reclamos`:**

| Columna | Tipo | Descripción |
|---|---|---|
| `id` | UUID PK | Identificador único del reclamo |
| `correlation_id` | String UNIQUE | ID de correlación del flujo completo |
| `contact_key` | String | Identificador del contacto (teléfono, email, etc.) |
| `canal` | Enum | Canal de origen (whatsapp, web, email, etc.) |
| `correo` | String? | Correo electrónico del ciudadano |
| `dni` | String? | DNI del ciudadano |
| `problema` | String | Descripción del problema reportado |
| `direccion` | String | Dirección textual validada geográficamente |
| `lat` | Float | Latitud de la dirección |
| `lng` | Float | Longitud de la dirección |
| `categoria` | Enum | Categoría del reclamo |
| `prioridad` | Enum | Prioridad: alta, media, baja |
| `estado` | Enum | Estado: pendiente, en_proceso, resuelto, rechazado, cerrado |
| `observaciones` | String? | Notas adicionales |
| `metadata` | JSON? | Datos extra no estructurados |
| `creado_en` | DateTime | Fecha de creación |
| `actualizado_en` | DateTime | Última actualización |
| `resolved_at` | DateTime? | Fecha de resolución |

**Tabla `mensajes_historial`:**

| Columna | Tipo | Descripción |
|---|---|---|
| `id` | UUID PK | Identificador del mensaje |
| `reclamo_id` | UUID FK | Referencia al reclamo (CASCADE DELETE) |
| `origen` | Enum | `usuario` o `asistente` |
| `texto` | String | Contenido del mensaje |
| `creado_en` | DateTime | Fecha del mensaje |
| `metadata` | JSON? | Datos extra |

---

## Flujo Completo Paso a Paso

### 1. El ciudadano envía un mensaje

```
POST /api/webhooks/meta/whatsapp
X-Hub-Signature-256: sha256=...
Body: evento de Meta con el texto "Hola quiero hacer un reclamo"
```

### 2. Gateway procesa el mensaje
- Verifica la firma de Meta y normaliza el mensaje
- Verifica idempotencia en Redis (clave: `gateway:inbound:{externalMessageId}`)
- Programa debounce de 2000ms para WhatsApp
- Al expirar el debounce, despacha a NATS: `ai.process-inbound-message`

### 3. ms-ai recibe el mensaje
- Recupera o crea `ConversationState` en Redis
- Agrega el mensaje al historial de mensajes (`mensajes[]`)
- Llama a OpenAI con el historial y el estado actual
- OpenAI devuelve JSON estructurado con fase, respuesta y datos extraídos

### 4. Si faltan datos
- ms-ai responde con la siguiente pregunta
- El mensaje de respuesta viaja de vuelta por NATS → Gateway → canal del ciudadano

### 5. Cuando todos los datos están completos
- ms-ai emite `geo.geocode-address` con la dirección
- ms-geo llama a Google Maps API y devuelve coordenadas + componentes
- ms-ai valida si `country` ∈ `GEO_ALLOWED_COUNTRIES` y `adminArea` ∈ `GEO_ALLOWED_ADMIN_AREAS`

### 6. Si la dirección está fuera del área
- ms-ai limpia `direccion` del estado y responde con un mensaje de error
- El ciudadano debe proveer una nueva dirección

### 7. Si la dirección es válida
- ms-ai emite `reclamos.create` con todos los datos + historial de mensajes
- ms-reclamos persiste el reclamo y mensajes en una transacción de PostgreSQL
- Devuelve `{ reclamoId, status: "created", ... }`
- ms-ai responde al ciudadano con el ID del reclamo

---

## Comandos de Ejecución

### Levantar infraestructura
```bash
docker compose up -d
```

### Iniciar cada microservicio (en terminales separadas)
```bash
# Gateway
cd gateway && npm run start:dev

# ms-ai
cd ms-ai && npm run start:dev

# ms-geo
cd ms-geo && npm run start:dev

# ms-reclamos
cd ms-reclamos && npm run start:dev
```

### Migraciones Prisma
```bash
cd ms-reclamos

# Crear nueva migración
npx prisma migrate dev --name nombre_migracion

# Aplicar migraciones existentes
npx prisma migrate deploy

# Regenerar cliente Prisma
npx prisma generate

# Abrir Prisma Studio (explorador visual)
npx prisma studio
```

### Verificar datos en PostgreSQL
```bash
# Conectar al contenedor
docker exec -it smartservice-postgres psql -U postgres -d smartservice_reclamos

# Ver reclamos
SELECT id, correlation_id, contactkey, categoria, prioridad, estado, creado_en
FROM reclamos ORDER BY creado_en DESC LIMIT 10;

# Ver historial de mensajes de un reclamo
SELECT r.id, m.origen, m.texto, m.creado_en
FROM reclamos r
JOIN mensajes_historial m ON m.reclamo_id = r.id
ORDER BY r.creado_en DESC, m.creado_en ASC;
```

---

## Decisiones de Diseño

| Decisión | Alternativa considerada | Justificación |
|---|---|---|
| **NATS** como bus de mensajes | RabbitMQ, Kafka | NATS es liviano, soporta request/reply nativo, fácil de dockerizar |
| **Redis** para estado de conversación | Base de datos, memoria | TTL automático, acceso rápido, sin necesidad de limpiar manualmente |
| **Debounce en Gateway** | Debounce en ms-ai | El Gateway es el punto de entrada; centraliza la acumulación antes de invocar IA (costosa) |
| **Idempotencia por `externalMessageId`** | Por hash del contenido | El ID externo (ej: `wamid` de WhatsApp) garantiza unicidad sin ambigüedad |
| **Prisma 7 con driver adapter** | Prisma 6, TypeORM | Prisma 7 requiere adapter explícito (`@prisma/adapter-pg`); necesario para pasar `DATABASE_URL` correctamente |
| **GPT-4o-mini** | GPT-4o, Claude, local | Balance costo/capacidad para extracción de datos estructurados en lenguaje natural |
| **Transacción en ms-reclamos** | Dos inserts separados | Atomicidad: el reclamo y su historial de mensajes deben crearse juntos o no crearse |

---

## Estructura de Directorios

```
smartservice-backend/
├── docker-compose.yml          ← Infraestructura: postgres, nats, redis
├── docs/                       ← Documentación del sistema
│   ├── README.md
│   ├── tecnica/
│   │   └── README.md           ← Este archivo
│   └── diagramas/
│       ├── caso-de-uso.md      ← Diagrama de caso de uso (PlantUML)
│       ├── dominio.md          ← Diagrama de dominio (PlantUML)
│       ├── robustez.md         ← Diagrama de robustez (PlantUML)
│       ├── clases.md           ← Diagrama de clases (PlantUML)
│       └── patrones.md         ← Patrones de diseño aplicados
│
├── gateway/                    ← API Gateway HTTP (puerto 3000)
│   └── src/
│       ├── inbound/            ← Controller + Service de mensajes entrantes
│       ├── nats/               ← Módulo de cliente NATS
│       └── redis/              ← Módulo de cliente Redis
│
├── ms-ai/                      ← Microservicio IA (NATS)
│   └── src/
│       ├── ai-process/         ← Controller + Services de conversación e interpretación
│       └── redis/              ← Módulo Redis
│
├── ms-geo/                     ← Microservicio Geocodificación (NATS)
│   └── src/
│       └── geo/                ← Controller + Service Google Geocoding
│
└── ms-reclamos/                ← Microservicio Reclamos (NATS + PostgreSQL)
    ├── prisma/
    │   ├── schema.prisma       ← Esquema de base de datos
    │   ├── prisma.config.ts    ← Configuración Prisma 7
    │   └── migrations/         ← Migraciones SQL
    └── src/
        ├── prisma/             ← PrismaService (singleton)
        └── reclamos/           ← Controller + Service + DTOs
```
