# Metodología de trabajo (Havas, Copilot)

Cómo trabajo en `Perf_AI-Automations` (GitLab) con **GitHub Copilot en VS Code**. El repo es la
**fuente única** y se instala como **plugin de Copilot**: nada se copia a mano a `~/.claude` ni a
`~/.copilot`. La versión de casa (Claude Code + GitHub) vive en otro repo,
`metodologia-trabajo`.

## Qué trae el plugin `metodologia`

| Pieza | Qué es | Qué hace |
|---|---|---|
| [`skills/encargo`](skills/encargo/SKILL.md) | Skill | Convierte "delega esto" en un encargo: nivel L0–L3, perfil de entorno, contrato mínimo, prueba de preguntas con un agente limpio, OK del usuario y lanzamiento como chat anidado |
| [`skills/delegar`](skills/delegar/SKILL.md) | Skill | La sesión delegada: hace solo lo que pide el nivel y entrega un informe (L0) o una MR en draft (L1–L3) |
| [`skills/spec-plan`](skills/spec-plan/SKILL.md) | Skill | Baja una necesidad a plan `P-n` y specs `S-n` con criterios comprobables en `docs/tracking/SPECS.md` |
| [`com.github.copilot/agents/juez.agent.md`](com.github.copilot/agents/juez.agent.md) | Agente de Copilot (`metodologia:juez`) | Revisor de solo lectura: criterios y alcance de una rama, `APROBADO` o `CAMBIOS` (solo L3) |

Formato: [Agent Plugins 1.0](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference)
(`plugin.json` en la raíz, skills en `skills/`, lo propio de Copilot en `com.github.copilot/`).
El marketplace es este mismo repo (`.github/plugin/marketplace.json`, copia en
`.claude-plugin/`): marketplace `metodologia-havas`, plugin `metodologia@metodologia-havas`.

## Instalar y actualizar

```powershell
copilot plugin marketplace add manuelsomozabilbao-msb/metodologia-trabajo-havas
copilot plugin install metodologia@metodologia-havas
# tras un merge en main:
copilot plugin marketplace update metodologia-havas
copilot plugin update metodologia@metodologia-havas
```

O desde un chat de Copilot con `/plugin …`. Las sesiones nuevas cargan la versión instalada.
Al publicar un cambio, sube `version` en `plugin.json` y en los dos `marketplace.json`.

## Instrucciones personales

[`instrucciones/personales.md`](instrucciones/personales.md) es la copia de referencia de
`~/.claude/CLAUDE.md`, que en el portátil es el mismo fichero que
`~/.copilot/copilot-instructions.md` (enlace duro). **No va en el plugin**: Copilot admite
`com.github.copilot/rules/`, pero su formato y su carga en VS Code no están documentados, y
duplicaría las instrucciones que ya se cargan. Si cambian en el portátil, se actualiza esta copia.

## Dependencias fuera del plugin

- `spec-plan` ofrece montar la plantilla de tracking desde `C:\src\metodologia-trabajo\tracking\plantilla\`
  (clon local del repo de casa).
- Skills del equipo (`issues`, `timesheet`, `team-skills`): vienen del repo `team` de GitLab, no
  de aquí.

## Historial

- `analisis/`: comparativas del 20 y 21 dic (frente a `claude-code-best-practice`, Boris Cherny
  y el tweet); citan rutas anteriores a la reorganización.
- Hasta el 21 dic, el `main` de este repo era un duplicado de la versión de casa con la del
  trabajo en `trabajo-copilot/`; está en el historial de git.
