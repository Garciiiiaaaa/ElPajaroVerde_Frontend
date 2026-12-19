---
name: contrato-api
description: Cómo consultar el contrato de la API del backend (docs/api) antes de escribir código que la consuma. Endpoints, DTOs, autenticación, errores y paginación. Úsala siempre que el código llame a la API o use sus tipos.
---
 
## Fuentes
- `docs/api/contrato.md`: comportamiento (autenticación, errores, paginación, reglas de negocio, códigos de estado). Léelo entero.
- `docs/api/openapi.json`: formas exactas (parámetros, DTOs, enums, validaciones). No lo leas entero (es grande y repite esquemas). Consulta solo lo que necesites:
  - `jq '.paths["/api/v1/reservas"]' docs/api/openapi.json`
  - `jq '.components.schemas.ReservaRequest' docs/api/openapi.json`
  Si `jq` no está disponible, usa `grep -n` y lee solo el fragmento.
 
## Si hay discrepancia
Hasta que el backend lo corrija, el JSON es incompleto: figura todo con 200, no indica seguridad ni errores. Para códigos de estado, endpoints públicos/privados y errores manda `contrato.md`. Para campos, tipos y validaciones manda `openapi.json`. Si ves otra discrepancia, repórtala; no elijas por tu cuenta.
 
## Puntos que suelen causar errores
- PATCH de reserva, campo `usuario`: ausente = no tocar; `null` = desvincular; objeto = crear y asociar. `JSON.stringify` descarta `undefined` pero conserva `null`, así que para desvincular hay que enviar `null` explícito.
- Fechas: `YYYY-MM-DD` para fechas y `YYYY-MM-DDTHH:mm:ss` sin zona para fecha-hora.
- Listados: página de Spring con `page` desde 0 y `size` (por defecto 20, límite 1..100). Una página fuera de rango devuelve `content: []`, no error.
- Errores: siempre `message`; los de validación añaden `errors` por campo.
- Endpoints públicos: solo sesión (POST y DELETE), `GET /api/v1/disponibilidad` y `POST /api/v1/mensajes`. El resto exige `Authorization: Bearer`.
 
## Regla
Si algo que necesitas no figura en el contrato, detente y pregunta. No inventes endpoints, campos, códigos de estado ni mensajes de error.
 