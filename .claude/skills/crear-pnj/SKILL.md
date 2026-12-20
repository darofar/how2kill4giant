---
name: crear-pnj
description: Crea la ficha de un personaje no jugador (PNJ) coherente con el glosario y el diseño, en .taller/diseno/personajes/. Úsala al introducir un PNJ nuevo en el diseño o en la aventura, o al completar uno que ya está en el glosario.
---

# Crear un PNJ

Esta skill cubre a los PNJ individuales: Yegor, los portavoces de cada grupo, los vecinos con peso en la historia. Los grupos de Lunarejo no entran aquí: si necesitan ficha propia, se decide al migrarlos.

## Dónde va

Un fichero por PNJ: `.taller/diseno/personajes/<slug>.md`. Esa ficha es el fichero de origen del personaje: si la aventura repite algún dato suyo, lo toma de aquí.

## Pasos

1. Busca el nombre en `.taller/diseno/glosario.md`.
   - Si ya está, se usa ese nombre y se completa su ficha.
   - Si es nuevo, propón el nombre al usuario. Si lo acepta, entra en el glosario como *provisional* antes de crear la ficha.
2. Revisa si ya hay una ficha en `.taller/diseno/personajes/` y busca en `.taller/pendientes.md` las entradas que afecten al personaje.
3. Propón una primera versión de la ficha con la plantilla de abajo. No la cierres sin la confirmación del usuario.
4. Crea o actualiza el fichero.

## Plantilla

```markdown
# <Nombre>

**Estado:** provisional

## Quién es
<papel en Lunarejo: oficio, familia, posición>

## Qué quiere y qué teme
<ante la amenaza de Yegor>

## Postura
*Provisional: depende de cómo se definan las posturas de los grupos.*
<luchar, huir o pagar, y por qué>

## Vínculos con los PJ
<cómo los conoce, qué le une o le separa de ellos>

## Qué le haría cambiar de postura
*Provisional: depende de las mecánicas de persuasión.*
<argumentos, hechos o personas que le moverían>

## Cómo interpretarlo
<una o dos pinceladas de voz, gesto o actitud>

## Estadísticas
<solo si va a combatir o hay que tirar contra él; si no, se omite la sección>
```
