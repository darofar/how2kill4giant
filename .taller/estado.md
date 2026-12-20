# Estado

**Actualizado:** 2026-12-20

## Ahora

Cerrando la configuración del workspace de Claude: verificarlo y revisar lo creado sin revisión. Después, revisar la premisa y el glosario antes de migrar el diseño.

## Agenda

1. ✅ P22a. Verificar la carga del contexto (`/memory`, rules con `paths:`).
2. P20. Revisar rules, skills (incluida `foco`), agentes y `.claude/settings.json` creados sin revisión. *En modo foco.*
   - ✅ 20.1 `convenciones-markdown`
   - ✅ 20.2 `notas-diseno`
   - ✅ 20.3 `redaccion-aventura` (antes `redaccion-mesa`)
   - ✅ 20.4 `reglas-5e`
   - ✅ 20.5 `settings.json`
   - ✅ 20.6 skill `iniciar-apartado`
   - ✅ 20.7 skill `registrar-decision`
   - ✅ 20.8 skills `disenar-escena` y `crear-pnj`
   - ✅ 20.9 agentes `revisor-coherencia` y `dj-novato`
   - 20.10 skill `foco` ← siguiente
   - ✅ 20.11 skill `revisar-coherencia` (cierra P21)
   - ✅ 20.12 agente `consultor-reglas` (cierra P23)
3. P22b. Probar `/iniciar-apartado` y el agente `revisor-coherencia` (ya con la skill `revisar-coherencia` completa).
4. P17. Revisar con el usuario la premisa y el glosario. *En sesión aparte, tras commit y `/clear`.*

P27 no entra por ahora: se valora al terminar P20.

## Siguiente paso

P20: revisar la skill `foco` (20.10).

## Desvíos del plan

- El commit del scaffolding se deshizo y el historial se rehízo. Desde entonces solo se commitea lo que el usuario ha revisado.
- Se editaron tres ficheros de `.taller/archivo/` (de solo lectura) a petición expresa del usuario, para limpiar menciones.
