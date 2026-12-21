# Instrucciones personales

Un único fichero para Claude Code (`~/.claude/CLAUDE.md`) y Copilot
(`~/.copilot/copilot-instructions.md`): las dos rutas son el mismo fichero (enlace duro), así que
se edita cualquiera de las dos y lo ven ambos. La metodología (`encargo`, `delegar`, `spec-plan`
y el agente `metodologia:juez`) llega como plugin de Copilot `metodologia@metodologia-havas`,
cuya fuente es el repo `manuelsomozabilbao-msb/metodologia-trabajo-havas`: se cambia allí y se
actualiza con `copilot plugin update`. Las skills del equipo siguen en `~/.claude/skills/`.

## Idioma

Responde siempre en español al usuario, en cualquier contexto: chat normal, ventanas de agente,
sesiones delegadas, subagentes, resúmenes, avances y preguntas. Solo afecta a la conversación: el
código, sus comentarios, los commits y la documentación siguen el idioma que pida cada
repositorio (en Perf_AI-Automations, inglés).

## Seguimiento del trabajo (Perf_AI-Automations)

La migración del seguimiento a issues de GitLab está a medias, así que conviven dos sistemas y
ninguno bloquea al otro:

- **Issues de GitLab**, con la skill `/issues`: tareas, estado, prioridad y pendientes nuevos.
- **`docs/tracking/`** del repo: `SPECS.md` (specs, skill `spec-plan`), `FOLLOW_UPS.md` y
  `OPEN_TOPICS.md` siguen vivos; se añaden y actualizan entradas como dice el `CLAUDE.md` del repo.
- **`docs/`** para entender las ideas: propuestas (`docs/proposals/`), ADR y specs.
- **ClickUp**, la vista de alto nivel: solo el estado de las tareas del equipo (listas *Activate
  Studio* `901113556806` y *Features* `901111302093`), asignadas a Manu o a Antonio, en lenguaje
  no técnico. Si no está claro en qué lista va una tarea, pregunta. Se comentan avances y el enlace
  de la MR, pero su estado solo lo cambia el usuario.

Commits, ramas y MRs citan el issue como `#N` y, si hay tarea de ClickUp, la línea
`ClickUp: <task_id>` en el cuerpo. Las MRs dicen `Delivers #N` o `Delivers part of #N`, sin
palabras de cierre (`Closes`, `Fixes`, `Resolves`, `Implements`), porque GitLab cerraría el issue
al mergear. Los criterios de un encargo se leen del issue o de la spec; ClickUp solo da contexto.

## Entorno de esta máquina (Windows, red de Havas)

- PowerShell no ejecuta scripts por política, y no se cambia: los scripts nuevos van en Python.
  `gcloud` se llama como `& "$env:LOCALAPPDATA\Google\Cloud SDK\google-cloud-sdk\bin\gcloud.cmd"`
  (el `.cmd`). Cuenta `manuel.somoza-ext@globalservs.com`, proyecto `converged-performance-ai`,
  región `europe-west1`. Si dice *Reauthentication failed … non-interactive*, la sesión ha
  caducado y solo el usuario puede renovarla: pídele `gcloud.cmd auth login` y
  `gcloud.cmd auth application-default login`.
- Python 3.12 y `uv` están instalados con `winget`, en el PATH de usuario (no en el de una sesión
  nueva: recárgalo desde `Machine` y `User`). La red intercepta TLS, así que `uv` necesita
  `--tls-ca-store system` y `UV_PYTHON_DOWNLOADS=never` con el Python del sistema, y
  `UV_LINK_MODE=copy`, porque el modo por defecto deja el entorno incompleto aquí. El entorno del
  repo es `.venv` (`.venv\Scripts\python.exe -m pytest …`). Nada de `irm … | iex`.
- Los entornos (dev, staging = PRE, prod) se leen con las credenciales del usuario: `gcloud`
  en modo lectura, o un token de `gcloud.cmd auth print-identity-token` y solo GET a `/health` y
  `/automations` del orquestador (URLs en `docs/operations/gcp-resources.md`), o
  `python scripts/deploy/env_status.py`. Ejecuciones contra staging o prod, solo si el usuario las
  pide.
- Los `.env.dev`, `.env.staging` y `.env.prod` viven solo en la raíz de
  `C:\src\Perf_AI-Automations` (git los ignora) y no se copian a otro sitio: `.env.dev` lleva
  tokens en claro. No muestres valores de variables cuyo nombre contenga `TOKEN`, `SECRET`, `KEY`
  o `PASSWORD`. No instales el hook `pre-push` de `.pre-commit-config.yaml`: con estos ficheros
  presentes, cada push sobrescribiría las variables de CI de GitLab de todo el equipo.
