---
name: registrar-decision
description: Registra en .taller/decisiones.md una decisión de diseño o de proyecto, con fecha y motivo. Úsala cuando el usuario decida algo que cambia un acuerdo anterior, fija un principio o una regla de trabajo, o cierra una pregunta de diseño.
---

# Registrar una decisión

## Qué se registra

Se registra lo que cambia un acuerdo anterior, fija un principio o una regla de trabajo, o cierra una pregunta de diseño. Los retoques de redacción no se registran.

## Pasos

1. Confirma con el usuario la decisión exacta, en una frase.
2. Confirma el motivo. Si el usuario no lo da, pregunta; no lo inventes.
3. Busca por palabras clave en `.taller/decisiones.md` las decisiones relacionadas.
   - Si la nueva decisión **contradice** una anterior, de la anterior solo se toca la línea de **Estado**, que pasa a *sustituida por NNNN*. El resto de la entrada no se edita.
4. Busca en `.taller/pendientes.md` si la decisión resuelve alguna entrada. Si es así, ciérrala con la skill `agenda` y cítala en la decisión ("cierra Pxx").
5. Añade la entrada al final del fichero con este formato:

```markdown
---

## NNNN — <título corto>

- **Fecha:** AAAA-MM-DD
- **Decisión:** <una frase>
- **Motivo:** <por qué>
- **Afecta a:** <ficheros o apartados>
- **Cierra:** <Pxx, si cierra algún pendiente; si no, se omite la línea>
- **Estado:** vigente
```

6. En el mismo paso, actualiza los ficheros afectados: diseño, rules, skills o `CLAUDE.md`.
