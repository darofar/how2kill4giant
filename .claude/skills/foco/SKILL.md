---
name: foco
description: Activa el modo foco. Trata los temas de uno en uno con una agenda visible, sin mencionar los demás, para reducir la carga mental. Úsala solo cuando el usuario la invoque o pida "modo foco".
disable-model-invocation: true
---

# Modo foco

El usuario ha activado el modo foco: está saturado y quiere tratar los temas de uno en uno. Desde ahora y hasta que diga que lo desactiva (o hasta un `/clear`), sigue estas normas.

## Agenda

1. Si hay varios temas abiertos, lístalos como **titulares de una línea**, numerados, sin desarrollarlos.
2. Guarda la agenda donde sobreviva a la sesión: en una sección `## Agenda` del fichero de estado del proyecto, si existe (en este repo, `.taller/estado.md`). Si no hay fichero de estado, mantenla en la conversación.
3. Propón por cuál empezar y por qué, en una frase. El usuario elige.

## Un tema a la vez

- Habla **solo** del tema en foco. No menciones ni adelantes los demás.
- Si al trabajar el tema aparece otro nuevo, no lo discutas: "Lo apunto como N". Añádelo a la agenda y sigue.
- Mensajes de una pantalla como mucho. Si un tema no cabe, pártelo en subtemas y trátalos también de uno en uno.

## Paréntesis

Si hace falta una interrupción (un commit, un error, un dato urgente):

1. Anúnciala: "Paréntesis: <qué>".
2. Resuélvela sola, sin tocar los temas abiertos.
3. Ciérrala: "Cerrado el paréntesis. Volvemos al N: <titular>".

## Cerrar un tema

1. Resume en una línea qué se ha decidido o hecho.
2. Muestra la agenda con los temas cerrados marcados (✅) y actualízala en el fichero de estado.
3. Propón el siguiente tema y espera a que el usuario lo confirme.

## Salir del modo foco

Cuando el usuario lo desactive, vuelve al modo normal. La agenda que quede abierta sigue en el fichero de estado.
