# AGENTS.md

> BORRADOR. Lo marcado `[POR DEFINIR]` está pendiente de decisión y NO debe ser asumido por ningún agente.
> Este archivo regula el contexto operativo (comandos, entorno, convenciones mecánicas). Los principios no negociables viven en `docs/constitution.md` (Art. 18: ante solapamiento prevalece la constitución).

## Resumen del proyecto
Frontend web (Angular 22) de la casa rural El Pájaro Verde. Consume la API REST `/api/v1` del backend (Spring Boot 4 + Java 21 + MySQL, repositorio aparte).
Una única aplicación con dos zonas: pública (consulta de disponibilidad y envío de mensajes de contacto, sin autenticación) y privada (panel del administrador: reservas, usuarios, mensajes, auditoría y configuración, con JWT).

## Cómo construir y ejecutar
- Requiere: Node.js v26.15.0, npm 11.21.3 (fijado en `packageManager`)
- Instalar dependencias: `npm install`
- Levantar en local: `npm start` (equivale a `ng serve`, http://localhost:4200)
- Build: `npm run build`
- Tests: `npm test` (`ng test`, runner Vitest con jsdom). Ejecución no interactiva: `ng test --no-watch` `[POR DEFINIR: verificar que funciona en esta versión]`
- Formato: Prettier (`npx prettier --check .`) `[POR DEFINIR: confirmar que existe .prettierrc]`
- Lint: no configurado actualmente.
- El backend debe estar levantado en local (`http://localhost:8080`) para probar contra la API real.

## Entorno y API
- En desarrollo, Angular reenvía las peticiones a la API mediante un proxy (`proxy.conf.json`: `/api` → `http://localhost:8080`). El frontend usa rutas relativas `/api/v1/...`, por lo que no hay problemas de CORS en desarrollo.
- El proxy solo existe con `ng serve`. Configuración de producción (servidor y CORS): `[POR DEFINIR]`.
- Prefijo y URL base se definen en un único punto de configuración (Constitución Art. 4). Nunca hardcodeados en componentes ni servicios.

## Contrato de la API
- Ubicación: `docs/api/`
  - `openapi.json`: fuente de verdad de las FORMAS (endpoints, parámetros, DTOs, enums, validaciones). Lo genera el backend.
  - `contrato.md`: fuente de verdad del COMPORTAMIENTO (autenticación, errores, paginación, reglas de negocio, códigos de estado).
- Si ambos discrepan, o el contrato no cubre lo necesario: el agente se detiene y consulta. No inventa endpoints, campos, códigos de estado ni mensajes de error (Constitución Art. 5).

## Interfaz de usuario
- Librería de componentes: Angular Material. Todavía no está instalada; se añade con `ng add @angular/material` y requiere autorización explícita (modifica `package.json`, `angular.json` y estilos). Se hará en la tarea de fundación de la primera spec.
- No se usan otras librerías de componentes UI.

## Convenciones de código
- Textos de la interfaz: en español, escritos directamente en las plantillas (sin i18n).
- Idioma del código: español (variables, métodos, clases, comentarios), salvo lo que impone Angular o TypeScript (`ngOnInit`, decoradores, etc.). Los campos de la API ya vienen en español (`fechaEntrada`, `numeroHuespedes`...) y se mantienen tal cual.
- Estilo de nombrado: camelCase para variables y métodos, PascalCase para clases, UPPER_SNAKE_CASE para constantes.
- Nombres de archivo: sin sufijo de tipo, como genera `ng generate` en Angular 22 (`ng generate service prueba` crea `prueba.ts` y `prueba.spec.ts`, no `prueba.service.ts`). Se usa siempre `ng generate` para crear piezas nuevas.
- Nombres de clase en `src/app/api/`: los servicios llevan `Api` en el nombre (`ReservaApi`) para no confundirlos con los modelos (`ReservaResponse`). `[PROPUESTA: confirmar]`
- Estructura de carpetas:
  - `src/app/api/` — modelos (tipos TypeScript de peticiones y respuestas de la API) y los servicios que llaman a cada recurso del backend. Sin lógica de interfaz ni estado de pantalla.
  - `src/app/core/` — piezas transversales: sesión, interceptores, guards, configuración
  - `src/app/shared/` — componentes, pipes y utilidades reutilizables
  - `src/app/features/public/` — zona pública
  - `src/app/features/admin/` — zona privada (carga lazy)
- Los tipos generados desde el OpenAPI (si se adopta generación) no se editan a mano.

## Zonas prohibidas o sensibles
- No modificar `package.json`, `angular.json`, `tsconfig*.json`, `proxy.conf.json` ni archivos de entorno sin autorización explícita del usuario (sí se puede revisar y proponer cambios).
- No instalar dependencias nuevas sin autorización explícita.
- No leer, copiar ni imprimir archivos `.env` ni credenciales.

## Reglas
- Lee `/docs/constitution.md` y la spec activa en `/specs` antes de tocar código.
- No modifiques archivos dentro de `/specs` salvo petición explícita. Única excepción: el agente `orquestador` marca los checkboxes de `task.md` al completar tareas.
- Implementa únicamente la tarea asignada en `task.md`; no añadas funcionalidad que no esté en la spec.
- Una tarea solo se considera hecha si cumple su criterio "Hecho" y hay evidencia real (salida de `npm run build` / `ng test`), no una afirmación.
- Si algo es ambiguo o falta en la spec, el plan o el contrato: pregunta. No inventes.

## Flujo de trabajo (SDD)
- Cada feature vive en `/specs/NNN-nombre/` con `spec.md` → `plan.md` → `task.md`.
- Las specs y planes se redactan con los agentes `plan` y `build` de OpenCode.
- Las tareas se ejecutan con el equipo de agentes definido en `.opencode/agents/` (orquestador, implementador, tester, revisor). Las reglas específicas de cada rol viven en su propio archivo, no aquí.
- Las instrucciones reutilizables viven en `.opencode/skills/` (`sdd-specs`, `contrato-api`, `verificar-tarea`) y se cargan solo cuando la tarea las necesita.