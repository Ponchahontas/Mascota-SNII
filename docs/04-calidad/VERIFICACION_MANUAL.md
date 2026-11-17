# Recorrido de verificación manual — Academic Pet

**Referencia:** MVP v0.12.0 · 17 de noviembre de 2026. Esta guía sirve para entregar el juego a revisores y registrar fallas reproducibles. No implica que los escenarios ya se hayan probado.

## Preparación

1. Clonar el repositorio, ejecutar `npm install`, `npm run typecheck`, `npm test`, `npm run build` y `npm run dev`. Abre el enlace local mostrado por el servidor.
2. Registrar commit, versión de `package.json`, sistema operativo, navegador, versión de navegador, idioma y tamaño de pantalla.
3. **Respaldar la partida existente** antes de cualquier prueba destructiva: Datos → Exportar JSON. Las partidas son locales por navegador.
4. Probar con una partida **nueva** y, por separado, con un respaldo antiguo importado. No publicar respaldos que contengan nombres o información personal sin depurarlos.
5. En caso de error, registrar el comportamiento esperado, resultado observado, pasos numerados, captura opcional y errores de consola relevantes.

## Pruebas funcionales por prioridad

| ID | Área | Procedimiento | Resultado esperado |
| --- | --- | --- | --- |
| P0-01 | Inicio | Crear mascota en cualquiera de las nueve áreas | Nombre, especie, etapa y dificultad se muestran correctamente |
| P0-02 | Sprites | Cambiar entre las nueve áreas, observando el avatar | Cada área muestra su especie, sin imágenes rotas ni cambio de recursos |
| P0-03 | Kínder | Elegir «Construir con bloques», responder y alternar con otra estación | Encabezado, icono, tema, pregunta y progreso corresponden a la estación pulsada |
| P0-04 | Secuencia | Resolver cinco descubrimientos de una actividad | Solo los aciertos se registran y 5/5 desbloquea la práctica |
| P0-05 | Reintento | Responder mal, cerrar el panel, reabrir y recargar | El error no consume PA; los aciertos confirmados permanecen |
| P0-06 | Recompensa | Completar la práctica, repetirla y observar recursos | La bonificación inicial no vuelve a cobrarse; el motor valida PA/CR |
| P0-07 | Guardado | Exportar JSON, reiniciar en un entorno de prueba e importar | Se conservan identificadores de área, etapa, progreso y recursos |
| P0-08 | Área histórica | Importar un respaldo generado antes de las nueve áreas | La mascota antigua conserva su ID y sus recursos; no cambia a otra especie |
| P0-09 | Rutas | Desde Universidad, seleccionar una especialización y resolver un caso | La misión corresponde al área y etapa; se muestra una explicación tras completarla |
| P0-10 | Premio de campo | Intentar reclamar de nuevo la misión o cambiar de área | No se duplica la recompensa de la etapa ni se conservan ramas incompatibles |
| P0-11 | Progresión | Cumplir los requisitos ficticios para cambiar de etapa | El motor no permite saltarse requisitos y muestra la nueva evolución |
| P0-12 | PWA | Instalar, cerrar, abrir offline y volver a estar en línea | Shell precargado accesible y datos locales intactos, sin caché desactualizada |

## Cobertura del recorrido completo

- **9 áreas × 14 etapas = 126 combinaciones de especie/ruta.** Los nueve sprites deben conservar sus 14 cuadros; no es obligatorio completar manualmente 126 partidas, pero conviene probar el recorrido completo de al menos dos áreas diferentes y utilizar tests automatizados para el catálogo.
- **6 estaciones × 14 etapas = 84 aventuras**, de cinco preguntas cada una. Revisar especialmente que seleccionar una estación no abra textos de otra.
- **126 misiones de campo:** cuatro niveles escolares por área y 90 casos aplicados desde Universidad hasta Emérito. La revisión académica debe comprobar plausibilidad, distractores, pista y retroalimentación.
- **18 desenlaces:** dos especializaciones por área, a verificar con partidas separadas en la etapa final.

## Accesibilidad y experiencia

Verificar pantalla de 320–375 px, zoom del navegador, teclado sin ratón, foco visible, navegación con Escape, etiquetas de controles, y `prefers-reduced-motion` además del interruptor de animación. Comprobar también modo claro/oscuro si el sistema lo fuerza y si el contenido se entiende sin depender solo del color.

## Plantilla de resultado

```text
Commit:
Versión del juego:
Plataforma/navegador/tamaño:
Caso (ID):
Pasos para reproducir:
Esperado:
Observado:
Captura o error de consola:
Resultado: APROBADO / FALLIDO / NO PROBADO
¿Se reproduce después de recargar?:
¿Afecta partidas anteriores?:
```

## Advertencias y límites

- La deserción, UPE, niveles y evidencias son **mecánicas ficticias**, no dictámenes oficiales del SNII.
- El requisito de **un mínimo obligatorio de un día real por etapa aún no está implementado**. No debe presentarse como verificado.
- Las seis aventuras base se comparten entre áreas; lo que se especializa son las misiones y casos de campo.
- Los minijuegos manipulativos, pruebas longitudinales y validación pedagógica externa siguen pendientes.
- Si falla una prueba, abrir una incidencia usando [la plantilla de errores](../../.github/ISSUE_TEMPLATE/bug_report.yml). No adjuntar claves privadas ni datos sensibles.
