## Diagrama de Robustez - CR-01 Crear Reclamo

### Descripción

El presente diagrama de robustez representa el flujo principal de creación de reclamo en SmartService. El objetivo es vincular las vistas del prototipo con los controladores derivados de los casos de uso y con las entidades conceptuales definidas en el diagrama de dominio.

El flujo inicia cuando el ciudadano envía un mensaje por un canal de atención, principalmente WhatsApp. El sistema recibe el mensaje, inicia o continúa una conversación, interpreta el contenido, solicita datos faltantes si corresponde, valida la ubicación informada y, cuando la información es suficiente, crea el reclamo y confirma al ciudadano el código de seguimiento.

---

### PlantUML

```plantuml
@startuml robustez_crear_reclamo

skinparam classAttributeIconSize 0
skinparam classFontStyle bold
skinparam linetype ortho
skinparam nodesep 70
skinparam ranksep 80
hide methods

title Diagrama de Robustez - CR-01 Crear Reclamo

' ======================================================
' ACTOR
' ======================================================

actor Ciudadano

' ======================================================
' FRONTERAS / BOUNDARIES
' ======================================================

package "Fronteras / Vistas" {
  class VistaInicioReclamo <<boundary>>
  class VistaConversacionReclamo <<boundary>>
  class VistaReintentoDireccion <<boundary>>
  class VistaConfirmacionReclamo <<boundary>>
}

' ======================================================
' CONTROLADORES
' ======================================================

package "Controladores" {
  class IniciarReclamo <<control>>
  class RecibirMensaje <<control>>
  class InterpretarMensaje <<control>>
  class SolicitarDatosFaltantes <<control>>
  class ConfirmarDatos <<control>>
  class ValidarUbicacion <<control>>
  class SolicitarNuevaDireccion <<control>>
  class ReintentarGeocodificacion <<control>>
  class CrearReclamo <<control>>
  class RegistrarHistorial <<control>>
  class ConfirmarReclamo <<control>>
}

' ======================================================
' ENTIDADES DEL DOMINIO
' ======================================================

package "Entidades del dominio" {
  class CanalAtencion <<entity>>
  class Conversacion <<entity>>
  class MensajeConversacion <<entity>>
  class InterpretacionIA <<entity>>
  class UbicacionGeografica <<entity>>
  class ZonaServicio <<entity>>
  class Reclamo <<entity>>
  class MensajeHistorial <<entity>>
}

' ======================================================
' FLUJO PRINCIPAL
' ======================================================

Ciudadano --> VistaInicioReclamo : inicia reclamo

VistaInicioReclamo --> IniciarReclamo : iniciar reclamo
IniciarReclamo --> CanalAtencion : identificar canal
IniciarReclamo --> RecibirMensaje : recibir mensaje inicial

RecibirMensaje --> Conversacion : crear o recuperar conversación
RecibirMensaje --> MensajeConversacion : registrar mensaje recibido
RecibirMensaje --> VistaConversacionReclamo : mostrar conversación

VistaConversacionReclamo --> InterpretarMensaje : interpretar mensaje
InterpretarMensaje --> Conversacion : leer datos actuales
InterpretarMensaje --> MensajeConversacion : analizar mensajes
InterpretarMensaje --> InterpretacionIA : generar interpretación

InterpretarMensaje --> SolicitarDatosFaltantes : evaluar datos mínimos
SolicitarDatosFaltantes --> Conversacion : actualizar fase
SolicitarDatosFaltantes --> VistaConversacionReclamo : solicitar problema o dirección

VistaConversacionReclamo --> ConfirmarDatos : confirmar datos interpretados
ConfirmarDatos --> Conversacion : marcar datos completos

ConfirmarDatos --> ValidarUbicacion : validar dirección informada
ValidarUbicacion --> UbicacionGeografica : obtener ubicación
ValidarUbicacion --> ZonaServicio : verificar zona habilitada

' ======================================================
' FLUJO ALTERNATIVO: DIRECCIÓN INVÁLIDA
' ======================================================

ValidarUbicacion --> VistaReintentoDireccion : ubicación inválida o ambigua
VistaReintentoDireccion --> SolicitarNuevaDireccion : solicitar corrección
SolicitarNuevaDireccion --> Conversacion : conservar datos previos
SolicitarNuevaDireccion --> ReintentarGeocodificacion : reintentar con nueva dirección
ReintentarGeocodificacion --> UbicacionGeografica : actualizar ubicación
ReintentarGeocodificacion --> ValidarUbicacion : validar nuevamente

' ======================================================
' FLUJO DE CREACIÓN EXITOSA
' ======================================================

ValidarUbicacion --> CrearReclamo : ubicación válida
CrearReclamo --> Conversacion : tomar datos confirmados
CrearReclamo --> InterpretacionIA : tomar categoría y prioridad
CrearReclamo --> UbicacionGeografica : asociar ubicación
CrearReclamo --> Reclamo : crear reclamo

CrearReclamo --> RegistrarHistorial : registrar mensajes del reclamo
RegistrarHistorial --> MensajeConversacion : obtener mensajes
RegistrarHistorial --> MensajeHistorial : preservar historial
RegistrarHistorial --> Reclamo : asociar historial

RegistrarHistorial --> ConfirmarReclamo : preparar confirmación
ConfirmarReclamo --> Reclamo : obtener código de seguimiento
ConfirmarReclamo --> VistaConfirmacionReclamo : mostrar confirmación final

VistaConfirmacionReclamo --> Ciudadano : informa código de seguimiento

@enduml
```

---

### Fronteras utilizadas

| Frontera                     | Origen                | Propósito                                                                 |
| ---------------------------- | --------------------- | ------------------------------------------------------------------------- |
| **VistaInicioReclamo**       | Prototipo de interfaz | Permite que el ciudadano inicie el reclamo desde un canal habilitado.     |
| **VistaConversacionReclamo** | Prototipo de interfaz | Permite recolectar datos, mostrar interpretación y confirmar información. |
| **VistaReintentoDireccion**  | Prototipo de interfaz | Permite corregir una dirección inválida, ambigua o fuera de zona.         |
| **VistaConfirmacionReclamo** | Prototipo de interfaz | Muestra la confirmación final y el código de seguimiento del reclamo.     |

---

### Controladores utilizados

| Controlador                   | Verbo de origen            | Responsabilidad                                                      |
| ----------------------------- | -------------------------- | -------------------------------------------------------------------- |
| **IniciarReclamo**            | iniciar reclamo            | Inicia el flujo de creación de reclamo.                              |
| **RecibirMensaje**            | recibir mensaje            | Registra el mensaje inicial y abre o recupera la conversación.       |
| **InterpretarMensaje**        | interpretar mensaje        | Analiza el contenido enviado por el ciudadano.                       |
| **SolicitarDatosFaltantes**   | solicitar datos faltantes  | Pide información adicional cuando el reclamo está incompleto.        |
| **ConfirmarDatos**            | confirmar datos            | Permite validar los datos interpretados antes de crear el reclamo.   |
| **ValidarUbicacion**          | validar ubicación          | Verifica si la dirección informada puede utilizarse para el reclamo. |
| **SolicitarNuevaDireccion**   | solicitar nueva dirección  | Pide corrección cuando la ubicación no es válida.                    |
| **ReintentarGeocodificacion** | reintentar geocodificación | Intenta obtener nuevamente una ubicación válida.                     |
| **CrearReclamo**              | crear reclamo              | Genera el reclamo formal a partir de los datos confirmados.          |
| **RegistrarHistorial**        | registrar historial        | Preserva los mensajes relevantes vinculados al reclamo.              |
| **ConfirmarReclamo**          | confirmar reclamo          | Devuelve al ciudadano el código de seguimiento.                      |

---

### Entidades utilizadas

| Entidad                 | Origen              | Participación en el flujo                                                           |
| ----------------------- | ------------------- | ----------------------------------------------------------------------------------- |
| **CanalAtencion**       | Diagrama de dominio | Representa el medio por el cual ingresa el reclamo.                                 |
| **Conversacion**        | Diagrama de dominio | Mantiene el estado de la interacción con el ciudadano.                              |
| **MensajeConversacion** | Diagrama de dominio | Registra los mensajes intercambiados durante la conversación.                       |
| **InterpretacionIA**    | Diagrama de dominio | Contiene la interpretación del problema, dirección, categoría y prioridad sugerida. |
| **UbicacionGeografica** | Diagrama de dominio | Representa la dirección y coordenadas del reclamo.                                  |
| **ZonaServicio**        | Diagrama de dominio | Permite validar si el reclamo pertenece al área habilitada.                         |
| **Reclamo**             | Diagrama de dominio | Entidad principal creada al finalizar el flujo.                                     |
| **MensajeHistorial**    | Diagrama de dominio | Conserva los mensajes relevantes asociados al reclamo creado.                       |

---

### Lectura del diagrama

El ciudadano inicia el reclamo desde la **VistaInicioReclamo**. El controlador **IniciarReclamo** identifica el canal utilizado y delega la recepción del mensaje a **RecibirMensaje**, que crea o recupera la **Conversacion** y registra el **MensajeConversacion**.

Luego, desde la **VistaConversacionReclamo**, el sistema interpreta el mensaje mediante el controlador **InterpretarMensaje**, que genera una **InterpretacionIA**. Si faltan datos, el controlador **SolicitarDatosFaltantes** actualiza la conversación y solicita nueva información al ciudadano.

Cuando los datos mínimos están completos, el controlador **ConfirmarDatos** permite avanzar hacia la validación de la ubicación. El controlador **ValidarUbicacion** utiliza la **UbicacionGeografica** y la **ZonaServicio** para determinar si la dirección es válida.

Si la ubicación es inválida, ambigua o se encuentra fuera del área habilitada, se muestra la **VistaReintentoDireccion**, desde donde el ciudadano puede corregir la dirección. Luego, el controlador **ReintentarGeocodificacion** actualiza la ubicación y vuelve a ejecutar la validación.

Cuando la ubicación es válida, el controlador **CrearReclamo** crea la entidad **Reclamo**. Posteriormente, **RegistrarHistorial** preserva los mensajes relevantes en **MensajeHistorial**, y **ConfirmarReclamo** muestra la **VistaConfirmacionReclamo** con el código de seguimiento.

---

### Observación metodológica

Este diagrama de robustez mantiene una separación clara entre responsabilidades:

| Tipo         | Criterio aplicado                                                               |
| ------------ | ------------------------------------------------------------------------------- |
| **Boundary** | Representa únicamente vistas o puntos de interacción definidos en el prototipo. |
| **Control**  | Representa acciones derivadas de los verbos de los casos de uso.                |
| **Entity**   | Representa conceptos persistentes o relevantes del dominio.                     |

No se incluyen clases técnicas como controladores de NestJS, servicios de aplicación, DTOs, Redis, Prisma, NATS o adaptadores, ya que esos elementos corresponden al diagrama de clases o a la arquitectura técnica.
