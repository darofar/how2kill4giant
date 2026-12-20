---
name: agenda
description: Hila la agenda corta (.taller/estado.md) con la larga (.taller/pendientes.md). Úsala cuando surja un tema nuevo (antes de discutirlo, para ver si ya está decidido o pendiente), cuando se agote la agenda corta o toque planificar, y cuando se cierre un tema.
---

# Agenda

Hay dos agendas:

- **Corta:** `.taller/estado.md`. Lo que tratamos ahora. Se lee al empezar cada sesión.
- **Larga:** `.taller/pendientes.md`. Incoherencias, huecos y temas aparcados, con un identificador (P01, P02…). No se lee al empezar; solo con esta skill o cuando una rule lo indique.

## 1. Surge un tema nuevo

Antes de discutirlo:

1. Busca palabras clave del tema en `.taller/pendientes.md`, `.taller/decisiones.md` y `.taller/diseno/`.
2. Dile al usuario, en una línea, cuál de estos casos es:
   - **Ya decidido:** "Esto ya está decidido (decisión NNNN): …". No se rediscute salvo problema de coherencia.
   - **Ya pendiente:** "Esto ya lo tenemos como Pxx: …". Propón si se trata ahora o sigue esperando.
   - **Nuevo de verdad:** propón si va a la agenda corta (se trata ahora) o a la larga (se apunta en `pendientes.md` con id, detalle y cuándo toca).
3. Espera a que el usuario decida.

## 2. Se agota la agenda corta, o toca planificar

1. Lee `.taller/pendientes.md`.
2. Propón 2-3 entradas candidatas para la agenda corta, cada una con su porqué en una frase (qué desbloquea, qué urge). Deja abierta la puerta a otra elección.
3. Cuando el usuario elija, pásalas a la agenda de `.taller/estado.md` citando su id.

## 3. Se cierra un tema

1. Márcalo con ✅ en la agenda de `.taller/estado.md` y actualiza "Ahora" y "Siguiente paso".
2. Si venía de `pendientes.md`, borra la entrada (git conserva el rastro).
3. Si al cerrarlo han surgido temas que no tocan ahora, apúntalos en `pendientes.md`.
