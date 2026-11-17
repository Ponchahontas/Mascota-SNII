# Contratos y comentarios para revisar Academic Pet

**Referencia:** v0.12.0 · Revisión documental del 17 de noviembre de 2026. Este documento explica **por qué** se organizaron así las partes delicadas del programa. No sustituye al código ni representa una certificación de que cada módulo haya sido probado visualmente.

## Punto de partida para un revisor

El mapa de funciones distingue **tres pasos diferentes**: la UI muestra una opción, el motor calcula un cambio en una copia y la transacción guarda el resultado. Una interacción que parece completada visualmente no debe ganar recompensas hasta que el guardado se confirme. Para comprobarlo en una partida real, sigue el [protocolo de verificación manual](../04-calidad/VERIFICACION_MANUAL.md).


1. Ejecutar `npm install`, `npm run typecheck`, `npm test` y `npm run build`.
2. Leer [Arquitectura](ARQUITECTURA.md) y [Guía de lectura](GUIA_DE_LECTURA_CODIGO.md), luego seguir una acción desde `src/ui/app.ts` hasta `src/core/game-coordinator.ts` y `src/core/persistence.ts`.
3. Comparar la [matriz de requisitos](../01-proyecto/AUDITORIA_CUMPLIMIENTO_2026_11_06.md) con el [estado actual](../01-proyecto/ESTADO_ACTUAL.md). La matriz de noviembre 6 es un corte histórico: los 90 casos avanzados llegaron en v0.12.0.
4. Distinguir funciones implementadas de validaciones pendientes en [Pruebas](../04-calidad/PRUEBAS_Y_ACEPTACION.md). **Los tests de Node no reemplazan pruebas en navegador, teclado, móvil ni asesoría pedagógica.**

## Responsabilidades e invariantes que deben explicarse en comentarios

| Dónde | Qué hace | Qué debe permanecer estable |
| --- | --- | --- |
| `src/core/state.ts` | Modelo persistente de la partida | `schemaVersion: 2` y campos opcionales de partidas anteriores |
| `src/core/engine-game.ts` | Reglas, cuidado, UPE, transición, especializaciones, premios | El motor trabaja con una copia; una recompensa de campo por etapa, no por cambio de área |
| `src/core/game-coordinator.ts` | Emite comandos con revisión esperada e ID único | Reintentos no deben duplicar acciones |
| `src/core/persistence.ts` | IndexedDB, transacciones, exportación e importación JSON | No cambiar el nombre de la base ni perder compatibilidad con respaldos previos |
| `src/data/catalog.ts` y `stage-activities.ts` | Áreas, etapas, actividades | 9 IDs de área y 84 IDs de actividad estables |
| `src/data/learning-sequences.ts` y `activity-extras.ts` | Cinco preguntas por aventura | Índices de pasos `0..4`; mantener retroalimentación y un solo acierto válido |
| `src/data/scene-world.ts` | Seis estaciones de cada etapa | Unir por `activity.id`, nunca por texto visible o posición CSS |
| `src/data/area-routes.ts` | Selección de especialización y misión de área/etapa | `branch.id` persistente; orden estable de 14 temas; opciones rotadas de forma determinista |
| `src/data/research-cases.ts` | 90 casos desde Universidad hasta Emérito | Diez casos por área y orden global de etapas 4–13; las 7 posiciones de cada tupla son significativas |
| `src/ui/app.ts` | Visualización, estaciones, preguntas y botones | No modificar recursos desde el DOM; leer progreso confirmado; no duplicar texto ni premios |
| `src/ui/pet-animation.ts`, `src/styles.css` | Movimiento y estados emocionales | Accesibilidad y reducción de movimiento; animaciones no alteran el estado persistente |
| `public/sw.js` | Precarga pública y caché offline | Cache Storage no contiene partidas; versionar assets y no eliminar cachés de otros sitios |

## Cómo deben redactarse los comentarios

- **Explicar decisiones y límites.** Ejemplo: por qué el hito se guarda por número de etapa en lugar de por área, o por qué las opciones se rotan sin azar.
- **Describir contratos.** Parámetros de etapa, IDs de actividad, índices de pasos, claves de persistencia y resultado esperado de un comando.
- **Registrar compatibilidad.** Un campo aparentemente redundante puede permitir importar guardados antiguos: antes de eliminarlo, buscar consumidores, archivos y pruebas.
- **No comentar obviedades.** `contador++ // aumenta contador` no ayuda. Es más útil indicar cuándo se reinicia el contador y qué premio evita duplicar.
- **Actualizar comentarios en el mismo commit** que cambie una regla. No usar comentarios para afirmar que algo está terminado si falta validación manual.
- **Separar lo ficticio de lo normativo.** El SNII sirve de inspiración temática; puntos, transiciones y logros no corresponden a dictámenes reales.

## Cómo agregar o cambiar un caso avanzado

1. Localizar el ID del área en `AREA_ROUTES`; la mascota debe existir también en `PET_KINDS`.
2. En `src/data/research-cases.ts`, el primer registro de cada área corresponde a Universidad (índice global 4). El décimo corresponde a Emérito (13).
3. Mantener el orden de la tupla: **situación, pregunta, mejor decisión, distractor A, distractor B, explicación, pista**.
4. Comprobar una respuesta mejor defendible, distractores plausibles y una explicación que no copie la opción correcta.
5. No cambiar identificadores, marcar recompensas ni guardar respuestas textuales desde esta tabla.
6. Ejecutar `npm test` y revisar `tests/research-cases.test.mjs`, `tests/area-routes.test.mjs` y `tests/documentation.test.mjs`.
7. Pedir revisión a especialistas antes de presentar estos escenarios como material didáctico validado.

## Pendientes conocidos

El MVP todavía necesita pruebas manuales en móviles y lectores de pantalla, evaluación educativa de todos los retos, minijuegos manipulativos y rutas plenamente diferenciadas por área para las seis aventuras comunes. La duración mínima de un día por etapa sigue **pendiente de implementación**, no debe describirse como una regla vigente.

En caso de discrepancia, comprobar el **commit actual** y sus pruebas; este documento describe la arquitectura revisada, no reemplaza esa evidencia.

Volver al [índice](../README.md).
