# Contrato de API — El Pájaro Verde (v1)

Documento de referencia de los endpoints expuestos por el backend.
Generado a partir del código fuente del proyecto (API versión `v1`).

## General

- **Base URL:** `http://localhost:8080`
- **Prefijo:** `/api/v1`
- **Formato:** JSON (`Content-Type: application/json`)
- **Fechas:** `YYYY-MM-DD` (LocalDate). Fechas-hora: ISO-8601 `YYYY-MM-DDTHH:mm:ss` (LocalDateTime), sin zona.
- **Autenticación (endpoints privados):** cabecera `Authorization: Bearer <token>`.
- **Sesión:** el token se obtiene en el login. El logout invalida todas las sesiones activas (los tokens emitidos antes dejan de valer).

## Autenticación por endpoint

| Endpoint | Acceso |
|---|---|
| `POST /api/v1/sesion` | Público |
| `DELETE /api/v1/sesion` | Público (acepta sin token / token expirado y responde OK) |
| `GET /api/v1/disponibilidad` | Público |
| `POST /api/v1/mensajes` | Público |
| El resto (`/configuracion`, `/usuarios`, `/reservas`, `/mensajes` GET, `/auditoria`) | Privado (requiere JWT válido) |

## Errores (formato común)

Todas las respuestas de error incluyen `message`.

Error genérico:
```json
{ "message": "Texto descriptivo" }
```

Error de validación (400, Bean Validation):
```json
{
  "message": "Error de validación",
  "errors": { "campo": "detalle" }
}
```

| Situación | Código | `message` típico |
|---|---:|---|
| Sin token en endpoint privado | 401 | `Token no proporcionado` |
| Credenciales incorrectas / cuenta bloqueada | 401 | `Credenciales incorrectas` |
| Token inválido/expirado | 401 | (mensaje del error de token) |
| Recurso no encontrado | 404 | `Reserva no encontrada` / `Usuario no encontrado` / `Configuración no encontrada` |
| Solapamiento de reserva | 409 | `Las fechas solicitadas solapan con otra reserva` |
| Correo de usuario duplicado | 409 | `Ya existe un usuario con ese correo` |
| Regla de negocio inválida | 400 | según regla (fechas, duración, huéspedes, ocultación, configuración, etc.) |
| Validación de campos | 400 | `Error de validación` + `errors` |
| Método no permitido | 405 | (según framework) |
| Ruta inexistente | 404 | (según framework) |

## Paginación (listados)

Los listados devuelven una página de Spring (`Page`). Parámetros de query comunes:

- `page`: número de página (0-based). Por defecto `0`. Valores negativos se normalizan a `0`.
- `size`: tamaño de página. Por defecto `20`. Se acota a `1..100`.

Respuesta paginada (campos relevantes):
```json
{
  "content": [ /* elementos */ ],
  "totalElements": 0,
  "totalPages": 0,
  "size": 20,
  "number": 0,
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "empty": true
}
```
Una página fuera de rango devuelve `200` con `content: []` y el `totalElements` real.

---

## 1. Sesión (autenticación)

### POST `/api/v1/sesion` — Iniciar sesión
- **Auth:** no.
- **Body:**
```json
{
  "nombreUsuario": "admin",
  "contrasena": "mi_clave"
}
```
Validaciones: `nombreUsuario` y `contrasena` obligatorios (no vacíos).

- **200 OK:**
```json
{ "token": "<jwt>" }
```
- **400** validación. **401** credenciales incorrectas / cuenta bloqueada (mensaje genérico `Credenciales incorrectas`).

Notas: tras 5 intentos fallidos consecutivos la cuenta se bloquea temporalmente. El login correcto reinicia el contador. Se permiten varias sesiones activas.

### DELETE `/api/v1/sesion` — Cerrar sesión
- **Auth:** no requerida (tolera sin token / token inválido o expirado).
- **Cabecera opcional:** `Authorization: Bearer <token>`
- **200 OK:**
```json
{ "message": "Sesión cerrada" }
```
Efecto: rota la clave de firma, por lo que **todas** las sesiones activas quedan invalidadas.

---

## 2. Disponibilidad (público)

### GET `/api/v1/disponibilidad` — Consultar fechas ocupadas
- **Auth:** no.
- **200 OK:**
```json
{
  "ocupadas": [
    { "fechaEntrada": "2026-08-10", "fechaSalida": "2026-08-15" }
  ]
}
```
Solo incluye reservas `PENDIENTE` o `CONFIRMADA` con `fechaSalida >= hoy`. No expone datos personales ni económicos. Las canceladas no aparecen.

---

## 3. Mensajes de contacto

### POST `/api/v1/mensajes` — Enviar mensaje (público)
- **Auth:** no.
- **Body:**
```json
{
  "correo": "cliente@email.com",
  "mensaje": "Texto del mensaje",
  "nombre": "Ana",
  "apellido": "López",
  "telefono": "600000000",
  "asunto": "Consulta"
}
```
Campos obligatorios: `correo` (email válido), `mensaje` (no vacío). Opcionales: `nombre`, `apellido`, `telefono`, `asunto` (por defecto `Consulta`; nombre/apellido ausentes se guardan como `Sin nombre`/`Sin apellido`).

- **201 Created:** `MensajeResponse`
```json
{
  "id": 1,
  "fechaMensaje": "2026-09-22T10:30:00",
  "asunto": "Consulta",
  "mensaje": "Texto del mensaje",
  "remitente": "USUARIO",
  "usuario": {
    "id": 1,
    "nombre": "Ana",
    "apellido": "López",
    "correo": "cliente@email.com",
    "telefono": "600000000",
    "visible": true
  }
}
```
Si el correo ya existe, se reutiliza el usuario (sin modificar sus datos). Los mensajes no se pueden modificar ni borrar (no existen endpoints de edición/borrado).

- **400** validación.

### GET `/api/v1/mensajes` — Listar mensajes (privado)
- **Auth:** sí.
- **Query params (opcionales):** `usuarioId` (Long), `fechaDesde` (ISO date-time), `fechaHasta` (ISO date-time), `page`, `size`.
- **200 OK:** página de `MensajeResponse`.

---

## 4. Usuarios (privado)

Objeto `UsuarioResponse`:
```json
{
  "id": 1,
  "nombre": "Ana",
  "apellido": "López",
  "correo": "ana@email.com",
  "telefono": "600000000",
  "visible": true
}
```

### POST `/api/v1/usuarios` — Crear usuario
- **Body:**
```json
{ "nombre": "Ana", "apellido": "López", "correo": "ana@email.com", "telefono": "600000000" }
```
Obligatorios: `nombre`, `apellido`, `correo` (email válido). Opcional: `telefono`.
- **201 Created:** `UsuarioResponse`. **400** validación. **409** correo duplicado (case-insensitive).

### PATCH `/api/v1/usuarios/{id}` — Modificar usuario (parcial)
- **Body (todos opcionales):**
```json
{ "nombre": "...", "apellido": "...", "correo": "...", "telefono": "..." }
```
`correo`, si se envía, debe ser email válido y no pertenecer a otro usuario.
- **200 OK:** `UsuarioResponse`. **404** no encontrado. **409** correo duplicado.

### PATCH `/api/v1/usuarios/{id}/visible` — Ocultar/mostrar usuario
- **Body:**
```json
{ "visible": false }
```
`visible` obligatorio (boolean). No modifica la visibilidad de sus reservas ni mensajes.
- **200 OK:** `UsuarioResponse`. **404** no encontrado. **400** validación.

### GET `/api/v1/usuarios` — Listar usuarios
- **Query params (opcionales):** `nombre`, `apellido`, `correo` (filtros por texto), `visible` (boolean; por defecto `true`), `page`, `size`.
- **200 OK:** página de `UsuarioResponse`. Orden por defecto: `id` ascendente.

---

## 5. Reservas (privado)

Enums:
- `estado`: `PENDIENTE` | `CONFIRMADA` | `CANCELADA`

Objeto `ReservaResponse`:
```json
{
  "id": 1,
  "fechaReserva": "2026-09-22",
  "fechaEntrada": "2026-10-10",
  "fechaSalida": "2026-10-12",
  "numeroHuespedes": 2,
  "precio": 100.00,
  "estado": "CONFIRMADA",
  "visible": true,
  "usuario": { /* UsuarioResponse o null */ }
}
```
`precio` = noches × precio por noche vigente en el momento del cálculo. `numeroHuespedes` admitido: 1..10.

### POST `/api/v1/reservas` — Crear reserva
- **Body:**
```json
{
  "fechaEntrada": "2026-10-10",
  "fechaSalida": "2026-10-12",
  "numeroHuespedes": 2,
  "estado": "CONFIRMADA",
  "usuarioId": 5,
  "usuario": { "nombre": "Ana", "apellido": "López", "correo": "ana@email.com", "telefono": "600000000" }
}
```
- Obligatorios: `fechaEntrada`, `fechaSalida`, `numeroHuespedes`.
- `estado` opcional (por defecto `CONFIRMADA`; se admite `PENDIENTE`/`CONFIRMADA`/`CANCELADA`).
- Usuario: indicar `usuarioId` (usuario existente) **o** `usuario` (objeto inline con `nombre`, `apellido`, `correo` obligatorios; `telefono` opcional) **o** ninguno (reserva sin usuario). Si se crea inline y el correo ya existe, se rechaza (409).
- Reglas: `fechaEntrada < fechaSalida`; duración dentro del mínimo/máximo configurado; no solapa con otra reserva PENDIENTE/CONFIRMADA; admite fechas pasadas (reserva correctiva).
- **201 Created:** `ReservaResponse`. **400** regla/validación. **404** usuario/configuración no encontrada. **409** solapamiento.

### PATCH `/api/v1/reservas/{id}` — Modificar reserva (parcial)
- **Body (todos opcionales):**
```json
{
  "fechaEntrada": "2026-10-10",
  "fechaSalida": "2026-10-13",
  "numeroHuespedes": 3,
  "usuarioId": 5,
  "usuario": null
}
```
- Solo se modifican los campos presentes. `estado` y `visible` NO se cambian aquí (tienen endpoints dedicados).
- Usuario: `usuarioId` para asociar uno existente; `usuario` con objeto para crear/asociar inline; `usuario: null` para **desvincular** el usuario (la clave `usuario` debe estar presente con valor `null`).
- Si cambian las fechas se recalcula el precio con el precio/noche vigente y se revalida solapamiento (excluyéndose a sí misma). La duración solo se revalida si el número de noches cambia.
- **200 OK:** `ReservaResponse`. **400/404/409** según regla.

### PATCH `/api/v1/reservas/{id}/estado` — Cambiar estado
- **Body:**
```json
{ "estado": "CANCELADA" }
```
`estado` obligatorio (`PENDIENTE`|`CONFIRMADA`|`CANCELADA`). Permite cualquier transición. Al reactivar una CANCELADA (a PENDIENTE/CONFIRMADA) se comprueba solapamiento y se rechaza si choca con otra activa. No recalcula precio.
- **200 OK:** `ReservaResponse`. **400/404/409**.

### PATCH `/api/v1/reservas/{id}/visible` — Ocultar/mostrar reserva
- **Body:**
```json
{ "visible": false }
```
`visible` obligatorio. Solo se puede ocultar (`false`) si la reserva está `CANCELADA` o su `fechaSalida` ya pasó; en otro caso 400. Volver a mostrar (`true`) no tiene restricción.
- **200 OK:** `ReservaResponse`. **400/404**.

### GET `/api/v1/reservas` — Listar reservas
- **Query params (opcionales):** `estado`, `visible` (boolean; por defecto `true`), `usuarioId`, `fechaDesde` (YYYY-MM-DD, sobre `fechaEntrada`), `fechaHasta` (YYYY-MM-DD, sobre `fechaEntrada`), `page`, `size`.
- **200 OK:** página de `ReservaResponse`. Orden por defecto: `fechaEntrada` ascendente.

---

## 6. Configuración (privado)

Objeto `ConfiguracionResponse`:
```json
{
  "id": 1,
  "precioNoche": 50.00,
  "estanciaMinima": 2,
  "estanciaMaxima": 30
}
```

### GET `/api/v1/configuracion` — Obtener configuración
- **200 OK:** `ConfiguracionResponse`. **404** si no existe la configuración.

### PATCH `/api/v1/configuracion` — Modificar configuración (parcial)
- **Body (todos opcionales):**
```json
{ "precioNoche": 60.00, "estanciaMinima": 2, "estanciaMaxima": 15 }
```
Validaciones: `precioNoche > 0`, `estanciaMinima >= 1`, `estanciaMaxima >= 1`, y `estanciaMinima <= estanciaMaxima`. No recalcula reservas ya existentes.
- **200 OK:** `ConfiguracionResponse`. **400** validación/regla.

> Nota: la configuración es un registro único (singleton). Debe existir la fila inicial (id=1) para que la creación de reservas pueda calcular el precio.

---

## 7. Auditoría (privado, solo lectura)

Objeto `AuditoriaResponse`:
```json
{
  "id": 1,
  "fecha": "2026-09-22T10:30:00",
  "admin": "admin",
  "entidadAfectada": "Reserva",
  "entidadId": 1,
  "tipoAccion": "CREAR",
  "descripcion": "Creación de Reserva (id=1)"
}
```
`tipoAccion`: `CREAR` | `MODIFICAR` | `ELIMINAR_OCULTAR` | `CAMBIAR_ESTADO`. `admin` puede ser `null` (p. ej. usuario creado automáticamente por un mensaje público).

### GET `/api/v1/auditoria` — Listar auditoría
- **Auth:** sí.
- **Query params (opcionales):** `entidadAfectada` (String), `entidadId` (Long), `tipoAccion`, `fechaDesde` (ISO date-time), `fechaHasta` (ISO date-time), `page`, `size`.
- **200 OK:** página de `AuditoriaResponse`. Orden por defecto: `fecha` descendente.

No existen endpoints para crear/modificar/eliminar auditoría (es de solo lectura).

---

## Notas

- No existen endpoints de borrado físico; las entidades se ocultan con `visible=false` donde aplica.
- `POST/DELETE /api/v1/sesion` y `POST /api/v1/mensajes` y `GET /api/v1/disponibilidad` son los únicos públicos.
- La API es stateless (JWT). CORS/HTTPS y el despliegue dependen del entorno.
