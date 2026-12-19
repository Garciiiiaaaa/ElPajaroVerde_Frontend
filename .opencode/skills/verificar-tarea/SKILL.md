---
name: verificar-tarea
description: Comandos y formato de evidencia para verificar una tarea (build, tests, formato). Úsala al terminar una implementación, al escribir tests o al revisar.
---

## Comandos (desde la raíz del proyecto)
1. Build: `npm run build`
2. Tests, sin modo watch: `ng test --no-watch`
   Si Angular rechaza la opción, no improvises: informa del error exacto al usuario.
3. Formato: `npx prettier --check <archivos tocados>`

## Evidencia
Una tarea solo está verificada con la salida real de estos comandos. Nunca digas que algo compila o pasa sin haberlo ejecutado.
En el informe incluye, por cada comando: el comando, si terminó bien o mal y las últimas 15 líneas de salida.

## Criterio
- Build sin errores.
- Todos los tests en verde, sin `skip`, `only`, `xit` ni `fit`.
- Formato correcto en los archivos tocados.
- Se cumple el criterio "Hecho" de la tarea.
Si algo falla, informa de qué falla y la causa probable; no lo arregles si no es tu rol.