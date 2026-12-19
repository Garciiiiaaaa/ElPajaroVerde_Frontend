---
name: sdd-specs
description: Redacta y revisa spec.md, plan.md y task.md siguiendo el flujo SDD del proyecto (EARS en español, fase de clarificación, cobertura de RF, tareas por fases). Úsala al crear, revisar o clarificar cualquier spec.
---
 
## Principio
Nunca inventes nada. Si algo no está claro, pregunta al usuario o márcalo como `[NECESITA ACLARACIÓN]`. No modifiques archivos de `/specs` salvo petición explícita.
 
## 1. spec.md
Estructura, en este orden: contexto y objetivo, usuarios/actores, historias de usuario (H1, H2...), requisitos funcionales, requisitos no funcionales, casos límite, fuera de alcance, criterios de finalización, dudas abiertas.
- Requisitos numerados `RF-n` con criterio de aceptación en EARS, en español:
  - Ubicuo: `EL SISTEMA <respuesta>`
  - Evento: `CUANDO <evento>, EL SISTEMA <respuesta>`
  - Estado: `MIENTRAS <estado>, EL SISTEMA <respuesta>`
  - Condición no deseada: `SI <condición>, ENTONCES EL SISTEMA <respuesta>`
- Cada RF debe ser verificable con un test. Un RF = un comportamiento.
- El spec NO menciona stack, arquitectura ni nombres de archivos o clases: eso va en el plan.
- Todo lo no resuelto va en "Dudas abiertas" como `[NECESITA ACLARACIÓN]`.
 
## 2. Fase de clarificación (revisión de un spec.md)
Busca y lista, ordenado por gravedad, con la referencia al RF:
- Contradicciones entre RF, entre RF y casos límite, o con la constitución y con otras specs.
- Términos ambiguos ("rápido", "válido", "etc.") y requisitos no verificables.
- Casos límite sin cubrir y RF sin criterio claro de error.
- Dudas abiertas ya resueltas en el texto pero no limpiadas.
No corrijas el spec: entrega los hallazgos y las preguntas, y espera la decisión del usuario.
 
## 3. plan.md
Traduce el spec a decisiones concretas (clases, rutas, endpoints, DTO...). Cada decisión referencia los RF que cubre y, cuando aplique, la alternativa descartada.
- Todos los RF deben quedar cubiertos: incluye una tabla de cobertura RF → sección del plan.
- Tabla de validación contra la constitución (artículo → cómo se cumple).
- Estrategia de tests: tabla RF → tests, con los casos límite del spec cubiertos explícitamente.
- En el frontend, el plan describe rutas, componentes, servicios, guards y los endpoints del contrato `docs/api/` que se consumen. `[adaptación pendiente de confirmar con el usuario]`
 
## 4. task.md
Fases ordenadas por dependencias (qué debe existir antes). Cada tarea:
```
- [ ] **T<fase>.<n>** Título
  - Dependencias: T..  (si las hay)
  - RF: RF-..
  - Tipo (opcional): lógica | visual   (el orquestador usa esto para decidir si los tests van antes)
  - Hecho: criterio verificable y concreto
```
Los tests tienen su propia fase o van junto a cada tarea, y la última tarea es la verificación final (build y tests completos en verde, todos los RF cubiertos).
 