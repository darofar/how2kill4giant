---
name: disenar-escena
description: Planifica una escena de la aventura como situación (qué pasa, quién quiere qué, qué ocurre si los PJ no intervienen, qué se puede descubrir, salidas). Úsala para planificar las escenas de un apartado antes de redactarlas.
---

# Diseñar una escena

Una escena se plantea como una situación, no como un guion: no se fija cómo termina. Esta skill planifica la escena; no redacta el texto del manuscrito.

## Dónde va

La ficha de cada escena va en la sección **Escenas** de la ficha de su apartado (`.taller/apartados/<slug>.md`), no en un fichero aparte. Si el apartado no tiene ficha, créala antes con la skill `iniciar-apartado`.

## Pasos

1. Lee la ficha del apartado: objetivo, criterios y "Depende de".
2. Propón una primera versión de la ficha de la escena con la plantilla de abajo. No la cierres sin la confirmación del usuario.
3. Comprueba que todos los nombres estén en `.taller/diseno/glosario.md`. Un nombre nuevo se propone al usuario y, si lo acepta, entra en el glosario como *provisional* antes de usarse.
4. Añade la ficha a la sección **Escenas** de la ficha del apartado.

## Plantilla

```markdown
### <Nombre de la escena>

- **Situación:** qué está pasando cuando llegan los PJ.
- **Quién quiere qué:** cada PNJ o grupo implicado y lo que busca.
- **Si los PJ no intervienen:** qué pasa.
- **Qué se puede descubrir:** información, pistas, secretos.
- **Salidas:** hacia qué escenas o decisiones puede llevar, y qué consecuencias deja en la comunidad.
- **Retos y mecánicas:** pruebas, CD, combates, puntos de esfuerzo o reloj implicados, con su adaptación a grupos de menos y de más de 4 PJ.
```
