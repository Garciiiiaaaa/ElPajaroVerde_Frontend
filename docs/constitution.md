# Constitution - Frontend ElPajaroVerde

Principios innegociables. Toda spec, plan y task deben cumplirlos.

> BORRADOR. Cada artículo es una PROPUESTA hasta que el usuario lo apruebe (Art. 16). Los artículos o fragmentos marcados `[POR DEFINIR]` no son vinculantes hasta que se resuelvan.

## Arquitectura

Art. 1 - La cadena de dependencia obligatoria es Componente → Servicio de acceso a datos → `HttpClient`. Los componentes y páginas nunca inyectan `HttpClient` ni construyen URLs de la API; solo lo hacen los servicios de acceso a la API. Interceptores, guards y resolvers actúan en su punto del ciclo de navegación/petición y, si necesitan datos de negocio, los solicitan a un servicio.
*Justificación: aísla la interfaz del transporte HTTP, facilita los mocks en tests y refleja la cadena Controller → Service → Repository del backend.*

Art. 2 - Los tipos de petición y respuesta de la API se obtienen de una única fuente: el OpenAPI del backend (`docs/api/openapi.json`). No se duplican a mano ni se editan los tipos generados. `[POR DEFINIR: herramienta de generación]`
*Justificación: evita que el frontend y el backend diverjan silenciosamente.*

Art. 3 - La zona pública y la zona de administración están separadas en rutas y módulos de carga independiente (lazy). Las rutas de administración se protegen con un guard de autenticación. El guard solo mejora la experiencia de usuario; la seguridad real la impone la API.
*Justificación: el código del panel no se descarga en la zona pública y nadie debe confiar en una comprobación del lado cliente.*

Art. 4 - La URL base de la API y el prefijo `/api/v1` se definen en un único punto de configuración de entorno. Ninguna URL se escribe directamente en componentes ni servicios.
*Justificación: permite cambiar de entorno sin tocar código de negocio.*

Art. 5 - El contrato de la API (`docs/api/`) es la única fuente de endpoints, campos, códigos de estado y mensajes de error. El frontend no usa nada que no figure en él. Si falta o es ambiguo, la implementación se detiene y se consulta al usuario.
*Justificación: impide que los agentes inventen comportamiento de la API.*

## Calidad

Art. 6 - Toda lógica nueva (servicios, interceptores, guards, validadores, pipes y lógica de componentes) debe incluir al menos un test. Los tests nunca llaman a la API real: las peticiones HTTP se simulan.
*Justificación: evita regresiones no detectadas y hace los tests deterministas.*

Art. 7 - TypeScript en modo estricto. Sin `any` implícito ni explícito, salvo excepción justificada en un comentario.
*Justificación: el tipado es la primera barrera contra errores de contrato.*

Art. 8 - Todo formulario valida en cliente reflejando las reglas del contrato (obligatorios, formato de correo, rangos) y muestra además el `message` y los errores por campo (`errors`) que devuelva la API. La validación en cliente mejora la experiencia; la API sigue siendo la autoridad.
*Justificación: respuesta inmediata al usuario sin sustituir las reglas reales del backend.*

Art. 9 - El tratamiento de errores HTTP está centralizado en un interceptor. Un 401 en un endpoint privado descarta la sesión local y redirige al login; un 401 en el propio login (credenciales incorrectas) no redirige y muestra el `message`. Nunca se muestra al usuario un error técnico crudo.
*Justificación: comportamiento uniforme y sin duplicar lógica por pantalla.*

Art. 10 - Los textos de la interfaz están en español y se escriben directamente en las plantillas, sin mecanismo de i18n.
*Justificación: coherencia con los mensajes de error de la API, que se devuelven en español.*

## Seguridad

Art. 11 - El token JWT se almacena en `localStorage`, bajo una única clave y gestionado por un único servicio de sesión; ningún otro código lee ni escribe el token. Se envía únicamente en la cabecera `Authorization: Bearer`, solo a la API y mediante un único interceptor. Nunca se envía a otros orígenes.
*Justificación: `localStorage` mantiene la sesión tras recargar la página, pero un script inyectado podría leerlo; por eso el Art. 14 es crítico. La API no ofrece refresh token y la expiración es configurable en el backend (8 horas por defecto).*

Art. 12 - Nunca se registra en consola ni se persiste: contraseñas, ningún fragmento del token JWT, ni datos personales de usuarios (nombre completo, correo, teléfono). La contraseña no se almacena en ningún sitio.
*Justificación: equivalente al Art. 11 del backend; evita filtrar datos sensibles en herramientas del navegador.*

Art. 13 - El cierre de sesión siempre llama a `DELETE /api/v1/sesion` y descarta el estado local de sesión aunque la llamada falle. El cierre de sesión invalida todas las sesiones activas del administrador (comportamiento de la API); la interfaz debe reflejarlo.
*Justificación: garantiza que no queda estado de sesión local y que el usuario conoce el alcance real de la acción.*

Art. 14 - Los datos procedentes de la API se muestran siempre como texto (interpolación de Angular). Está prohibido usar `innerHTML` (en plantillas o mediante `nativeElement`) o `bypassSecurityTrust*` con esos datos. Los mensajes de los visitantes son entrada no confiable que se muestra en el panel de administración.
*Justificación: previene XSS almacenado. Un visitante anónimo puede escribir contenido que verá el administrador y, con el token en `localStorage` (Art. 11), un script ejecutado en su navegador podría robarle la sesión.*

Art. 15 - La zona pública solo usa los endpoints públicos del contrato (disponibilidad, envío de mensaje, y los de sesión). Nunca muestra datos privados de reservas ni de usuarios.
*Justificación: la privacidad de la respuesta pública de disponibilidad debe mantenerse también en la interfaz.*

## Enmiendas

Art. 16 - Esta constitución solo se modifica mediante propuesta del agente y aprobación explícita del usuario.
*Justificación: mantiene el control humano sobre las reglas fundamentales del proyecto.*

Art. 17 - Los artículos nuevos se incorporan en su sección temática correspondiente. El número de un artículo es fijo y nunca se reutiliza; la numeración dentro de una sección puede no ser consecutiva. Un artículo derogado se marca explícitamente como "Derogado" conservando su número.
*Justificación: permite mantener la organización temática sin invalidar referencias existentes.*

Art. 18 - `AGENTS.md` regula el contexto operativo (comandos, entorno, convenciones mecánicas); esta constitución regula los principios de arquitectura, calidad y seguridad no negociables. Ambos ámbitos no deben solaparse; si ocurriera un solapamiento no previsto, prevalece esta constitución.
*Justificación: la constitución es el documento contra el que se valida todo lo demás.*