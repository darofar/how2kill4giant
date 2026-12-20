# Estado

**Actualizado:** 2026-12-21

## Ahora

Workspace de Claude casi cerrado: rules, skills, agentes y `settings.json` revisados y commiteados (P20). Faltan las pruebas (P22b) y decidir si se versiona el resto del andamiaje (P27). Después, premisa y glosario (P17) en sesión aparte.

## Agenda

1. ✅ P22a. Verificar la carga del contexto (`/memory`, rules con `paths:`).
2. ✅ P20. Revisar rules, skills, agentes y `.claude/settings.json` creados sin revisión. Hecho en modo foco (20.1 a 20.12); cierra también P21 y P23.
3. P22b. Probar `/iniciar-apartado` (en seco), el agente `revisor-coherencia` sobre los PE del archivo (debe detectar P02 y P03) y que el `deny` de `settings.json` impide editar `.taller/archivo/` (con un fichero de prueba).
4. P17. Revisar con el usuario la premisa y el glosario. *En sesión aparte, tras commit y `/clear`.*

P27: pendiente de decidir si entra ahora. Claude propuso hacer primero P22b y después P27, para cerrar la sesión con todo versionado antes de P17; el usuario aún no lo ha confirmado.

## Siguiente paso

Confirmar el orden P22b → P27 y empezar por P22b. El modo foco se apagó al terminar la sesión; si el usuario lo quiere, lo vuelve a activar con `/foco`.

## Desvíos del plan

- El commit del scaffolding se deshizo y el historial se rehízo. Desde entonces solo se commitea lo que el usuario ha revisado.
- Se editaron tres ficheros de `.taller/archivo/` (de solo lectura) a petición expresa del usuario, para limpiar menciones.
- Se reescribió el historial de git para quitar la firma `Co-Authored-By` de Claude de todos los commits, y se hizo push forzado, a petición expresa del usuario. Desde entonces los commits no llevan firma (regla en `CLAUDE.md`).
