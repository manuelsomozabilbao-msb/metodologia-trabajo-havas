# trabajo-copilot

Copia (al día a 21 dic 2026) de la metodología tal como funciona en el portátil del trabajo:
**Copilot en VS Code**, Windows, repo `Perf_AI-Automations` en **GitLab**. No se instala desde
aquí: sirve para llevar a la versión de casa (Claude Code + GitHub) lo que valga.

| Fichero | En la máquina del trabajo | Equivalente en casa |
|---|---|---|
| `claude/skills/encargo/` | `~/.claude/skills/encargo` | No existe: en casa es la regla "delega esto" de `~/.claude/CLAUDE.md` |
| `claude/skills/delegar/` | `~/.claude/skills/delegar` | [`delegar/SKILL.md`](../delegar/SKILL.md) |
| `claude/skills/spec-plan/` | `~/.claude/skills/spec-plan` | [`spec-plan/`](../spec-plan/SKILL.md) |
| `copilot/agents/juez.agent.md` | `~/.copilot/agents/juez.agent.md` | [`delegar/agents/juez.md`](../delegar/agents/juez.md) |
| `claude/CLAUDE.md` | `~/.claude/CLAUDE.md` (lo leen Claude Code y Copilot) | `~/.claude/CLAUDE.md` de casa |
| `copilot/copilot-instructions.md` | `~/.copilot/copilot-instructions.md` | — |

En `~/.copilot/skills/` hay enlaces (junction) a cada carpeta de `~/.claude/skills/`.

## Qué hay de nuevo respecto a casa

- **Niveles L0–L3** (`encargo` y `delegar`): el nivel lo fija lo que toca el cambio (consulta,
  herramienta, producto, sensible) y decide si hay worktree, rama, tests, MR y juez. L0 es solo
  lectura y entrega un informe, sin rama.
- **`encargo` como skill**: entiende qué se pide, asigna nivel, redacta el encargo, espera el OK y
  lanza la sesión delegada (`create_session`, `worktree` solo en L1–L3).
- **No repetir CI**: en local solo lo que CI no ve (ejecución real) o el test recién escrito;
  suite, tipos y `docs:check` los pasa el pipeline. El juez solo en L3, una ronda, sin ejecutar
  tests.
- **GitLab**: MR en draft con `glab`; seguimiento en issues de GitLab (skill `/issues`) y
  `docs/tracking/`, con ClickUp como vista de alto nivel.
- **Perfil de entorno** (Consulta, Ejecución, Desarrollo): lo que la sesión delegada prepara al
  empezar.
- **Chats anidados**: cada encargo se lanza como chat propio bajo la sesión del usuario, nunca
  con `task` en segundo plano.
- **Contrato mínimo** en `encargo` (resultado, para qué, límites, señal de hecho, decisiones
  tomadas) y **prueba de las preguntas** con un subagente limpio antes del OK (L1–L3), a prueba
  con una retro tras cada entrega.
- **spec-plan**: rutas de Windows, tracking propio del repo y ClickUp como nivel de arriba.

## Pendiente de llevar a casa

- Nada abierto: el YAML de la `spec-plan` de casa se arregló en la PR #4.
