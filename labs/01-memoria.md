# Laboratorio 1 — Memoria, contexto y Context Drift 

**Objetivo:** Distinguir memoria recuperable y contexto actual, y observar el efecto de eliminar datos obsoletos. No se necesita modificar código.

1. Abre `data/memory.json`. M01 es una regla retirada, M02 la reemplaza, M03 documenta la prueba. M04–M23 pertenecen a otro proyecto. 

2. Abre `data/tickets.py`, el cual contiene el defecto deliberado. La prueba de regresión puede comprobarse con `python -c "from data.test_tickets import regression; regression()"` (debe fallar inicialmente).

3. Ejecuta `python demo.py context`. Abre `runs/context/historial.json` y `seleccion.json`. Compara sus IDs y el campo `caracteres_prompt`. La selección usa coincidencia de palabras, vigencia y presupuesto de 1800 caracteres para los registros serializados. No es el límite real del modelo.

4. Ejecuta `python demo.py --ai context`. Copilot recibe dos prompts en sesiones independientes. Lee `respuesta_real` en ambos archivos. ¿Qué regla identifica? ¿Cita M02 y M03? ¿Confunde la regla retirada con la vigente? El modelo puede acertar en ambos casos. No afirmes que el drift está garantizado.

4. Verifica que M01 no aparece en los IDs seleccionados. Compara los caracteres (11967 frente a 659 con los datos iniciales, reducción aproximada 94,5%). No equivale a tokens ni a ahorro monetario.

5. Discute: 

<details>
<summary>¿Qué pasaría si una regla vigente se vuelve obsoleta?</summary>

Se registra una nueva versión, se desactiva (`active = 0`) la anterior y se conserva como historial. 

En producción actualiza la fuente, fecha de expiración y versión. El filtro `active` representa esa política. 
</details>

<details>
<summary>¿Cómo evitar que un resumen sustituya el objetivo?</summary>

Mantén el objetivo separado del historial.

El objetivo define el propósito inmutable, como “diagnosticar el ticket sin modificar código”, mientras que el historial o resumen es evidencia evolutiva y puede ayudar a decidir cómo avanzar, pero no cambiar qué se intenta lograr. 

Por eso `demo.py` mantiene `GOAL` en la tarea y añade los resúmenes dentro de `evidence`.

</details>

**Opcional:** habilita Copilot Memory según la política de tu cuenta y revisa su documentación. No es requisito para esta práctica ni se escribe en la memoria nativa. El almacenamiento externo de este laboratorio es SQLite.

**Resultados:** Dos JSON y una comparación de exactitud, referencias y tamaño. Si no hay acceso a Copilot, puedes comparar los prompts manualmente, pero no evaluar respuestas reales.
