# Laboratorio 3 — Consistencia multiagente

**Objetivo:** reproducir un lost update potencial y bloquearlo mediante control de concurrencia optimista.

1. Abre `demo.py`, revisa las funciones `advance`, `race`, `next_step`. Observa `UPDATE ... WHERE id=? AND version=? AND step=?`. SQLite decide la aceptación, no el modelo.

2. Ejecuta `python demo.py --ai race --id RACE-1`. Dos conexiones leen versión 0. Dos invocaciones independientes de Copilot generan propuestas con roles analista-A y revisor-B. La primera se acepta, la segunda se rechaza por versión obsoleta. B vuelve a leer el estado y genera una nueva propuesta para el plan (handoff).

3. Ejecuta `python demo.py status --id RACE-1`. Debes ver versión 2, step 2 y dos evidencias aceptadas. Si abres la base de datos `lab.sqlite`, la tabla `events` representa el log de eventos. Al final debe mostrar `accepted`, `conflict`, `accepted`, con versiones esperadas/actuales 0/1, 0/1 y 1/2.

4. Discute por qué no basta con reintentar la escritura anterior: hay que recalcular la propuesta tras leer el nuevo estado. Completa la revisión con `python demo.py --ai next --id RACE-1`.

La carrera es reproducible porque intercalamos las lecturas y escrituras de dos conexiones. No ejecutamos los modelos simultáneamente. El conflicto es real en SQLite. El modelo no obtiene permiso directo sobre la base. En producción podrían utilizarse una base de datos remota con ETags, una cola, un coordinador o particiones de propiedad. No compartas SQLite por una unidad de red entre runners.

**Alternativa:** `python demo.py race --id RACE-manual` permite introducir tres observaciones humanas. Es una prueba del mecanismo de concurrencia.

**Revisa:** registro de tres eventos y estado final sin pérdida de la primera evidencia. Para repetir usa un ID nuevo.
