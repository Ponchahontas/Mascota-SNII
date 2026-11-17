# Pruebas y próximos controles — Academic Pet v0.12.0

El proyecto cuenta con pruebas automatizadas de motor, necesidades, persistencia, rutas por área, 90 casos aplicados, secuencias de aprendizaje, identidad, documentación y correspondencia de estaciones.

## Ejecución local y continua

```bash
npm install
npm run typecheck
npm test
npm run build
```

- `npm test` ejecuta el build y la suite de `tests/*.test.mjs`.
- El workflow `.github/workflows/check.yml` valida automáticamente cada push y pull request.
- La cifra de pruebas cambia al añadir nuevas comprobaciones; consultar GitHub Actions del commit actual en lugar de citar conteos históricos.

## Verificación manual aún necesaria

En [VERIFICACION_MANUAL.md](../docs/04-calidad/VERIFICACION_MANUAL.md) se documentan escenarios verificables para las nueve mascotas, las catorce etapas, sus seis estaciones, los cinco retos, las rutas por área, PWA, importación/exportación y accesibilidad.

**No confundir:** haber pasado tests de Node no certifica interacciones de navegador, instalación PWA, usabilidad para niñas y niños, calidad pedagógica o equilibrio de largo plazo.
