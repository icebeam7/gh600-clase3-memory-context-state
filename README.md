# GH-600 | Clase 3: Gestión de memoria, contexto y estado

Repositorio continuación conceptual del sistema de tickets de la clase 2. Usar con GitHub Copilot CLI. SQLite controla memoria, checkpoints y concurrencia. 

## Preparación previa

1. Instala Python 3.11+, Git, VS Code, Node.js 22+ y GitHub CLI (`gh`). Ten una cuenta con acceso a GitHub Copilot y autorización organizacional para CLI.

2. Crea una carpeta nueva y ábrela en VS Code.

3. Descarga una copia del repositorio tutorial y envía los archivos de las carpetas `.github`, `data` y `test` a la carpeta que has abierto en VS Code. También envía el archivo `demo.py` en raiz.

4. Crea un entorno virtual: `python -m venv .venv`. Actívalo con `source .venv/bin/activate` (macOS/Linux) o `.venv\Scripts\Activate.ps1` (PowerShell). En Windows puede ser necesario usar `py` en lugar de `python`.

5. Instala Copilot CLI: `npm install -g @github/copilot`. Ejecuta `copilot --version`, `copilot --help`, luego `copilot` y `/login` si lo solicita. Sal con `/exit`. Comprueba con `copilot -p "Responde solamente OK" --no-ask-user --model auto`.

6. Ejecuta `python -m unittest discover -s tests -v`. Las cuatro pruebas deben pasar. El defecto de la aplicación de ejemplo es deliberado y no pertenece a estas pruebas del motor.

7. Ejecuta los siguientes comandos para iniciar sesión con la CLI de GitHub y crear un repositorio privado con los archivos actuales de tu proyecto: 

```bash
gh auth login
git init -b main
git add .
git commit -m "GH600 clase 3"
gh repo create gh600-clase3 --private --source=. --remote=origin --push
```

Si ya existe el repo usa otro nombre. 

8. Da clic en tu ícono de perfil, elige `Settings` > `Developer Settings` > `Personal access tokens` > `Fine-grained tokens`. Crea un fine-grained PAT que tenga permiso de cuenta Copilot Requests sobre tu repositorio privado que acabas de crear. No necesita permisos de escritura al repositorio para esta práctica. No pegues el token en el código. En organizaciones puede haber políticas o autenticación alternativa con GITHUB_TOKEN.

9. Ahora ve a tu repositorio y elige `Settings` > `Secrets and variables` > `Actions` > `New repository secret`. Crea `COPILOT_REQUESTS_TOKEN` y asigna el valor del PAT Token creado en el paso anterior. 

## Ruta 

| Laboratorio | Resultado |
|---|---|
| [01 Memoria y contexto](labs/01-memoria.md) | Comparar prompts, descartar información obsoleta |
| [02 Persistencia](labs/02-persistencia.md) | Reanudar desde otra sesión y otro entorno |
| [03 Estado multiagente](labs/03-multiagente.md) | Conflicto de versión y reconciliación |

## Arquitectura

```mermaid
flowchart LR
 U[Estudiante] --> P[Python: orquestador]
 P --> M[(SQLite: memoria)]
 P --> C[Copilot CLI: inferencia real]
 C --> P
 P --> S[(SQLite: estado y eventos)]
 S --> J[Checkpoint JSON]
 J --> A[Artefacto GitHub Actions]
 A --> P
```

La aplicación selecciona el contexto y controla el estado. Copilot produce propuestas de texto, nunca decide por sí solo si se acepta una transición. Cada invocación inicia una sesión nueva. No confundas esta memoria externa explícita con la funcionalidad nativa Copilot Memory. No se pretende medir el contexto interno completo de Copilot: se mide el texto entregado por Python. Las configuraciones globales de Copilot podrían añadir contexto. Para una comparación limpia utiliza un perfil de laboratorio y desactiva memorias e integraciones adicionales si están habilitadas.

- El argumento `--ai` activa llamadas reales con GitHub Copilot. 

- Sin ese flag, `context` solo genera prompts. 

- `next` y `race` solicitan observaciones humanas. 

- El motor usa un directorio temporal y restricciones de herramientas, no un sandbox de seguridad completo: usa datos sintéticos y una cuenta de laboratorio. 

- No concedas permisos globales de herramientas. En Windows, si npm instala únicamente un wrapper `.cmd`, instala el ejecutable nativo de Copilot o usa WSL.

## Resultados y limpieza

Los JSON y la base SQLite aparecen en `runs/` (ignorado por Git). Puedes inspeccionarlos en VS Code. No publiques los resultados si contienen datos privados. 

## Limpieza

Elimina `runs/` cuando termines, revoca el PAT de laboratorio y borra el secreto y los artefactos remotos. 

Para repetir una tarea usa otro ID, no se sobrescriben checkpoints existentes al importar.

## Referencias oficiales

- https://learn.microsoft.com/en-us/training/modules/memory-state-evaluation/
- https://learn.microsoft.com/en-us/training/modules/multi-agent-systems-orchestration/
- https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600
- https://docs.github.com/en/copilot/concepts/agents/copilot-memory
- https://docs.github.com/en/copilot/how-tos/copilot-cli/automate-copilot-cli/run-cli-programmatically
- https://docs.github.com/en/copilot/how-tos/copilot-cli/automate-copilot-cli/automate-with-actions
- https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference


