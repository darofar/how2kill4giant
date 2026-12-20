---
name: revisar-coherencia
description: Revisa la coherencia de un apartado, del diseño o de lo afectado por un cambio, lanzando al agente revisor-coherencia y filtrando su informe con el usuario. Úsala antes de dar un apartado por terminado, tras cambios grandes en el diseño o cuando cambie un dato que se repite en varios ficheros.
---

# Revisar coherencia

La revisión la hace el agente `revisor-coherencia`, con contexto limpio y en solo lectura: no ha escrito el texto y no arrastra nuestra conversación. Esta skill es el procedimiento de antes y de después.

## Antes: el encargo

1. Fija con el usuario el alcance:
   - **Un apartado:** su fichero de `aventura/`, su ficha de `.taller/apartados/` y los ficheros de su "Depende de".
   - **El diseño:** todo `.taller/diseno/`.
   - **Un cambio:** el fichero de origen que ha cambiado y los que repiten ese dato. Para encontrarlos, busca el dato y revisa el "Depende de" de las fichas de apartado.
2. Lanza el agente con un encargo concreto: qué ficheros revisa, contra qué los compara y, si hace falta, en qué debe fijarse especialmente.

## Después: el filtro

3. Filtra el informe antes de enseñarlo. Descarta los falsos positivos: lo que ya cubre una decisión vigente, lo marcado como *provisional* y las repeticiones que coinciden con su origen. Lo que el agente marca como "ya registrado como Pxx" se menciona, pero no se rediscute.
4. Presenta al usuario los hallazgos que quedan, numerados y en prosa, con lo que propones para cada uno. Si has descartado algo, dilo en una línea.
5. El usuario decide cada hallazgo:
   - **Se corrige ahora:** se corrige en el mismo paso. Si la corrección cambia el diseño, se registra con `registrar-decision`.
   - **Se aparca:** va a `.taller/pendientes.md` con la skill `agenda`.
   - **Se descarta:** no se hace nada.
6. Si la revisión era de un apartado y no quedan hallazgos sin decidir, marca en su ficha el criterio "Revisión de coherencia hecha y hallazgos resueltos".
