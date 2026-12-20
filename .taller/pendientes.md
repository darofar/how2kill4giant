# Pendientes (agenda larga)

No se lee al empezar la sesión. Se consulta al planificar, cuando se agota la agenda de `estado.md` o al empezar a trabajar en un área. Se gestiona con la skill `agenda`.

Cada entrada: **id**, qué es, dónde está el detalle y cuándo toca tratarla. Al cerrar una entrada, se borra (git conserva el rastro).

## Mecánicas

- **P01. Sistema de PE duplicado.** Está en `archivo/fase01-estructura-global.md` §1.4 y en `archivo/fase02-details.md` §2.3, con diferencias (la reserva de los PJ es "pendiente" en una y 6 PE en la otra). Al migrarlo, decidir un nombre que no choque con la experiencia. *Cuándo:* al migrar las mecánicas.
- **P02. Catálogo de acciones mal sumado.** `fase01` dice 10 PE para todas las acciones distintas. Con coste fijo y sin contar dos veces La Arboleda salen **32 PE** (los costes variables, Matagigantes y druida, excluidos). *Cuándo:* al migrar las mecánicas.
- **P03. Combinación de tres estrategias mal sumada.** `fase02` §2.3 da 28 PE para Luchar + Pagar + Huir; salen **32**. Las demás combinaciones cuadran (L+P 21, L+H 21, P+H 28). *Cuándo:* al migrar las mecánicas.
- **P04. Happy path sin cerrar.** En `fase02` §2.3, el Matagigantes aporta "1 PE por participante" con 4 participantes, pero el ejemplo da 5 PE. *Cuándo:* al migrar las mecánicas.
- **P05. Cómo se traducen las tiradas de los PJ en mejoras de los PE.** No está definido. *Cuándo:* al migrar las mecánicas.
- **P06. CD de las tiradas de Persuasión** (alegato general y conversación con un grupo). *Cuándo:* al diseñar la asamblea.
- **P07. Tabla de posición fácil y difícil de los 8 grupos.** Solo existe la posición inicial (`fase01` §1.3). *Cuándo:* al migrar los grupos o al diseñar la asamblea.
- **P08. Mecánicas del roadmap sin desarrollar:** moral del pueblo, recursos del pueblo, consejo y cuenta atrás. La cuenta atrás tiene una descripción general en `fase01` §1.4. *Cuándo:* al migrar las mecánicas; decidir si siguen haciendo falta.

## Mundo, personajes y trama

- **P09. Cantidad exacta del tributo y plazo de Yegor.** *Cuándo:* al diseñar la apertura o la cronología.
- **P10. Cronología hora a hora** desde que Yegor se marcha (`archivo/roadmap.md` 1.3). *Cuándo:* antes de diseñar los preparativos.
- **P11. Lista de PNJ con nombres** (`roadmap.md` 1.5). *Cuándo:* al migrar los personajes.
- **P12. Ritmo de la asamblea:** duración y número de escenas. *Cuándo:* al diseñar la asamblea.
- **P13. Nivel de los PJ y duración de la partida.** El grupo es de 4 PJ (ver `diseno/premisa.md`). *Cuándo:* antes de diseñar los encuentros.
- **P14. Nombres provisionales del diseño antiguo pendientes de revisión** (capítulos, escenas, objetos, PNJ; por ejemplo "El Ultimátum" y "Matagigantes"). *Cuándo:* al revisar el glosario.

## Estructura y proceso

- **P15. Numeración de fases incoherente.** `roadmap.md` define la Fase 2 como Trasfondo, pero `fase02-details.md` trata de situaciones y sistema de juego. *Cuándo:* al decidir el plan de fases del proyecto.
- **P16. Migrar el resto del diseño** desde `archivo/` a `diseno/`, pieza a pieza y con revisión. *Cuándo:* tras revisar la premisa y el glosario.
- **P17. Revisar con el usuario la premisa y el glosario** (versiones de arranque). *Cuándo:* antes de migrar el resto del diseño.
- **P18. Validar la arquitectura de publicación** (GitHub Pages/Jekyll, Pandoc + plantilla LaTeX), descrita en `archivo/arquitectura-repositorio-y-publicacion.md`. *Cuándo:* antes de la fase de publicación.
- **P19. Convención Markdown para elementos especiales** (bloques de estadísticas, pruebas, recuadros). *Cuándo:* antes de redactar el primer capítulo con estos elementos.

## Workspace de Claude

- **P20. Revisar lo creado sin revisión:** rules (`convenciones-markdown`, `notas-diseno`, `redaccion-aventura`, `reglas-5e`), skills (`iniciar-apartado`, `registrar-decision` y los esqueletos `disenar-escena`, `crear-pnj`, `revisar-coherencia`), agentes (`revisor-coherencia`, `dj-novato`) y `.claude/settings.json`. *Cuándo:* antes de usarlos por primera vez.
- **P21. Completar la skill `revisar-coherencia`.** *Cuándo:* antes de la primera revisión de coherencia.
- **P22. Verificaciones del workspace:** comprobar con `/memory` que se cargan `CLAUDE.md` y la premisa; que las rules con `paths:` solo se cargan al tocar sus ficheros; probar `/iniciar-apartado`; probar `revisor-coherencia` con los PE (debería detectar P02 y P03). *Cuándo:* al cerrar la configuración del workspace.
- **P23. Experto en reglas de 5.0.** Rol aparcado; probablemente un agente. *Cuándo:* al revisar los agentes (P20) o al diseñar los encuentros.
- **P24. ¿Recoger en `CLAUDE.md` el principio "lo del proyecto va en el repo, no en la memoria personal de Claude"?** Venía del plan inicial y no está en ningún sitio. *Cuándo:* junto con P25.
- **P25. Sacar "Cómo conversamos" y la skill `/foco` al nivel de usuario** (`~/.claude/CLAUDE.md` y `~/.claude/skills/`) para tenerlos en todos los proyectos. Pensar cómo tener copia en la nube de `~/.claude/`. *Cuándo:* cuando el usuario decida cómo configurar su entorno local.
- **P26. Extraer el método de "Cómo trabajamos" a una plantilla de proyecto de rol** (quizá con una skill que la monte). *Cuándo:* al empezar el segundo proyecto de rol, cuando se vea qué partes se repiten de verdad.
- **P27. Revisar y versionar el resto del scaffolding**, que sigue fuera del repo o sin revisar: `README.md` (modificado), `.taller/decisiones.md` (solo recoge 0001-0004), `aventura/`, `.taller/archivo/`, `.taller/diseno/cronologia.md` y los README de carpeta. *Cuándo:* junto con P20 o al tocar cada fichero.
