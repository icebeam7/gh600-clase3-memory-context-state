## Recomendaciones
- Comprueba CLI y autenticación con la cuenta de demostración. Ejecuta cada lab con IA. Prepara la ejecución de GitHub Actions y conserva su ID. La latencia de inferencia puede variar. 
- Usa un repositorio privado de prueba y datos sintéticos. Revisa permisos globales de Copilot. no uses `allow-all`.
- Abre README, `data/memory.json`, `demo.py`, `runs/` y la pestaña Actions.

## Demostración
Lab 1. La memoria contiene más información de la que necesitamos. Voy a seleccionar solamente hechos vigentes y relevantes. El tamaño baja, pero eso no demuestra automáticamente que la respuesta sea mejor.

Lab 2. Cada ejecución comienza una sesión nueva. La continuidad viene del estado explícito guardado, no de que el modelo recuerde la conversación. Ahora recuperaré el progreso en otra base y desde CI.

Lab 3. Ambos agentes han leído la misma versión. La segunda escritura se rechaza porque su información ya es obsoleta. El agente debe volver a leer y adaptar su decisión.

## Aprendizaje 
- Diferencia memoria, contexto y estado. Identifica los registros vigentes y compara prompts.
- Reanuda una tarea en otra sesión/base sin repetir etapas aceptadas. Explica límites de idempotencia.
- Demuestra el conflicto y la reconciliación mediante versión y eventos.
- Explica privacidad, expiración y permisos.

## Solución de problemas
- `copilot` no encontrado: comprueba PATH, instalación y versión. En Windows usa ejecutable nativo o WSL.
- Error de autenticación: ejecuta `copilot` y completa `/login`. Revisa acceso y políticas. En CI revisa el secreto y permiso Copilot Requests. No imprimas el token.
- Timeout o cuota: reduce llamadas, enseña los prompts generados o usa observaciones manuales identificadas como tales.
- ID duplicado al importar: usa una base destino nueva. No sobrescribas estado.
- Conflicto inesperado: usa `status`. No repitas una propuesta basada en estado obsoleto.
- Si el workflow tarda, utiliza el checkpoint preparado antes de clase o la transferencia local entre bases.

## Preguntas GH-600
- ¿Cuándo recuperar memoria externa en vez de enviar todo el historial?
- ¿Por qué una memoria obsoleta puede producir drift?
- ¿Qué diferencia existe entre checkpoint de aplicación y sesión de chat?
- ¿Por qué el control de concurrencia debe ser independiente del modelo?
