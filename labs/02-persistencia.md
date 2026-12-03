# Laboratorio 2 — Persistencia y reanudación 

**Objetivo:** Comprobar que una tarea conserva su progreso cuando termina un proceso o cambia de entorno. El agente no ejecuta cambios externos. Guarda recomendaciones y evidencia.

## Local

Ejecuta los siguientes comandos:

1. Inicializa una nueva tarea en la bd

```bash
python demo.py start --id T42-local
```

2. Ejecuta análisis real

```bash
python demo.py --ai next --id T42-local
```

3. Versión 1, step 1 y evidencia de análisis.

```bash
python demo.py status --id T42-local
``` 

4. Cierra la terminal, abre otra, vuelve a la carpeta y activa el entorno virtual. 

```bash
python demo.py status --id T42-local
```

5. Ahora ejecuta plan, no análisis

```bash
python demo.py --ai next --id T42-local
```


6. Exporta el estado actual de la tarea a un archivo JSON

```bash
python demo.py export --id T42-local --file runs/checkpoint.json
```


7. Importa el estado de la tarea desde un archivo JSON y guardalo en otra bd.

```bash
python demo.py --db runs/otro.sqlite import --file runs/checkpoint.json
```

8. Ejecuta revisión en la otra bd

```bash
python demo.py --db runs/otro.sqlite --ai next --id T42-local
```

9. Muestra el estado actual en la otra bd (versión 3, step 3 y tres evidencias)

```bash
python demo.py --db runs/otro.sqlite status --id T42-local
```

Una llamada adicional a `next` no ejecuta IA ni repite trabajo.

## Transferencia desde GitHub Actions 

1. Accede a tu repositorio en GitHub y abre `Actions`. Elige el workflow `GH600 - Checkpoint remoto` y da clic en `Run workflow`. (También puedes ejecutar `gh workflow run checkpoint.yml` desde la terminal).

2. Espera a que aparezca una ejecución exitosa (o ejecuta `gh run list --workflow checkpoint.yml`). Copia su ID y descarga `gh run download RUN_ID -n checkpoint -D runs/from-ci` (sustituye RUN_ID).

3. Ejecuta `python demo.py --db runs/ci.sqlite import --file runs/from-ci/checkpoint.json` para importar el checkpoint producido por la ejecución del workflow e insertarlo en otra bd.

4. Verifica que el análisis ya está persistido con `python demo.py --db runs/ci.sqlite status --id CI-T42`.

5. Ejecuta el comando `python demo.py --db runs/ci.sqlite --ai next --id CI-T42` para verificar que el agente local continúa con el plan.

**Resultado:** se conserva el objetivo, el paso, la versión y las evidencias. No se transporta una conversación interna de Copilot. El checkpoint es un contrato de aplicación portable. Importa únicamente artefactos de ejecuciones confiables: la validación del esquema no autentica el origen.

**Discusión:** la actualización SQLite es atómica. La llamada al modelo y la actualización no forman una sola transacción. Si se interrumpe entre ambas, podría repetirse la inferencia. Para efectos externos utiliza claves de idempotencia, reconciliación y registro de operaciones. No hay garantía de exactamente una vez.

**Alternativa sin IA:** elimina `--ai` y escribe tu observación manual cuando se solicite. Sirve para demostrar la persistencia, no la inferencia.
