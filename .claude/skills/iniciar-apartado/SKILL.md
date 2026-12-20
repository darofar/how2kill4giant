---
name: iniciar-apartado
description: Fija el objetivo y los criterios de finalización de un apartado de la aventura antes de escribirlo, y crea su ficha en .taller/apartados/. Un apartado es un fichero de aventura/ (un capítulo o un apéndice). Úsala cuando el usuario vaya a empezar uno.
---

# Iniciar un apartado

Un apartado es **un fichero de `aventura/`**: un capítulo o un apéndice. Sus escenas se planifican dentro del apartado, con la skill `disenar-escena`.

Antes de escribir un apartado, fija con el usuario:

1. **Objetivo:** qué debe conseguir el apartado y qué función cumple en la aventura.
2. **Criterios de finalización:** condiciones concretas que deben cumplirse para darlo por terminado.
3. **Primer borrador:** quién lo escribe, Claude o el usuario. Pregúntalo siempre; puede cambiar de un apartado a otro.

## Pasos

1. Lee `.taller/estado.md`. En `.taller/decisiones.md`, busca por palabras clave solo las decisiones relacionadas con el apartado.
2. Busca en `.taller/pendientes.md` las entradas cuyo "*Cuándo*" encaje con el apartado. Llévalas a la ficha: a "Depende de" si hay que resolverlas antes, o a "Notas" si se pueden resolver durante.
3. Propón una primera versión del objetivo y de los criterios propios del apartado, y pregunta quién escribe el primer borrador. No cierres nada sin la confirmación del usuario.
4. Crea `.taller/apartados/<slug>.md` con esta plantilla:

```markdown
# <Nombre del apartado>

**Estado:** en curso
**Fichero previsto:** aventura/<NN-slug>.md
**Primer borrador:** <Claude | el usuario>

## Objetivo
<qué consigue y qué función cumple en la aventura>

## Criterios de finalización

Comunes a todos los apartados:
- [ ] Cada escena está planteada como una situación (qué pasa, quién quiere qué, qué ocurre si los PJ no intervienen, qué se puede descubrir, salidas).
- [ ] Cada reto indica cómo adaptarlo a grupos de menos y de más de 4 PJ.
- [ ] Todos los nombres están en el glosario.
- [ ] El texto no menciona el taller (ids de pendientes, notas de trabajo, enlaces a `.taller/`).
- [ ] Revisión de coherencia hecha y hallazgos resueltos.

Propios de este apartado:
- [ ] <condición comprobable>

## Depende de
- <decisiones, pendientes o apartados previos>
- <ficheros de `.taller/diseno/` de los que sale el material: si cambian, este apartado se revisa>

## Escenas
<fichas de escena, creadas con la skill `disenar-escena`>

## Notas
<dudas abiertas, huecos detectados, pendientes que se resuelven durante>
```

5. Actualiza `.taller/estado.md` para que el apartado aparezca como en curso.

No escribas el contenido del apartado en esta skill. Esta skill solo fija el encargo.

## Cerrar la ficha

Una ficha se cierra solo cuando el usuario lo dice. Cuando creas que se cumplen todos los criterios, pregúntale si se cierra. Con su OK, la ficha pasa a **Estado:** terminado y se actualiza `.taller/estado.md`.
