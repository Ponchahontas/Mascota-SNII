# Instrucciones de continuidad para Codex / ChatGPT Work — Academic Pet v0.12.0

No empezar de cero. El repositorio de GitHub conserva el nombre técnico `Mascota-SNII`, pero el videojuego y la PWA se presentan como **Academic Pet**. El repositorio tiene nueve mascotas, 14 etapas, 84 actividades con cinco retos, 36 misiones de campo escolares y 90 casos aplicados desde Universidad hasta Emérito, con dos especializaciones por cada una de las nueve áreas.

1. Leer [README.md](README.md), [docs/README.md](docs/README.md), [Estado actual](docs/01-proyecto/ESTADO_ACTUAL.md), [Rutas](docs/02-juego/AREAS_Y_RUTAS.md), [Arquitectura](docs/03-tecnica/ARQUITECTURA.md) y [CONTRIBUTING.md](CONTRIBUTING.md).
2. Leer también [Identidad y compatibilidad](docs/01-proyecto/IDENTIDAD_Y_COMPATIBILIDAD.md) antes de renombrar archivos o identificadores persistentes. Ejecutar `npm install`, `npm run typecheck`, `npm test`, `npm run build` y consultar GitHub Actions del commit actual.
3. Mantener `schemaVersion: 2`, conservar los siete IDs previos de área y los nuevos `conducta`, `interdisciplinaria`. No alterar IDs de ramas/actividades/pasos sin migraciones.
4. Tratar las áreas oficiales como categorías de referencia, no los puntos/rutas ficticios como criterios legales del SNII. Para editar los 90 casos, revisar `src/data/research-cases.ts`, `src/data/area-routes.ts`, `docs/02-juego/CASOS_DE_INVESTIGACION.md` y sus pruebas; el guardado registra el hito por etapa, no la respuesta textual.
5. Trabajar en cambios acotados, **bien comentados en español**, con pruebas de regresión y documentación del propósito y consecuencias de cada cambio. Leer [Contratos y comentarios](docs/03-tecnica/CONTRATOS_Y_COMENTARIOS.md); comentar las decisiones peligrosas, no cada asignación.
6. Priorizar experiencia visual en navegador, accesibilidad, balance de dificultad, revisión pedagógica y minijuegos táctiles. Revisar la [Hoja de ruta](docs/01-proyecto/HOJA_DE_RUTA.md).
7. Para publicar en Netlify, usar rama `main`, `npm run build`, `dist`. Verificar de verdad la URL pública, la caché y los SVG nuevos; no asumir éxito por compilar.

**Estado de salida:** edición de nueve áreas con historias educativas, 18 cierres narrativos, progreso compatible. Los seis juegos de preguntas por etapa son comunes a las áreas y pueden especializarse después sin romper el guardado.
