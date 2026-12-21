# Comparativa: la metodología del trabajo frente a `claude-code-best-practice`, Boris Cherny y el tweet

Fecha: 21 dic 2026. Qué se revisa: la versión del portátil del trabajo, copiada en la rama
`trabajo/copilot-2026-12-17` (carpeta `trabajo-copilot/`). Es Copilot en VS Code con modelo
Claude, en Windows, sobre el repo `Perf_AI-Automations` en GitLab, con ClickUp encima.

Referencias:

- [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice);
- los consejos de Boris Cherny recogidos allí;
- el [tweet de @verynormaldev](https://x.com/verynormaldev/status/2134054182923489617) (18 dic 2026);
- la documentación actual de VS Code y GitHub Copilot sobre
  [hooks](https://code.visualstudio.com/docs/agent-customization/hooks),
  [plugins](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference) y su
  [referencia de hooks](https://docs.github.com/en/copilot/reference/hooks-reference).

La comparativa del repo personal (`metodologia-trabajo`, `analisis/2026-12-20-…`) sirve de
punto de partida. Aquí solo cuenta lo que cambia por tener **CI con tests** y **Copilot**.

## 1. Qué cambia respecto al personal

| | Personal | Trabajo |
|---|---|---|
| Herramienta | Claude Code (local y nube) | Copilot en VS Code con modelo Claude (harness Copilot y, en sesiones, Claude) |
| Repo | Proyectos propios en GitHub | Un repo de equipo, `Perf_AI-Automations`, en GitLab |
| CI | Solo la de docs; **no hay tests** | Cada MR pasa la suite completa (unitarios, componentes, e2e herméticos), `docs:check` y pyright. Integración y despliegue solo tras el merge |
| Quién verifica que funciona | La propia sesión: ejecución real y juez son la única red | **El pipeline**, más lo que el pipeline no ve: la ejecución real y si se hizo lo pedido |
| Riesgo de un fallo | Bajo: un proyecto mío | Alto en partes: cuentas de anuncios de clientes, contrato de API, despliegue |
| Seguimiento | `docs/tracking/` del proyecto | `docs/tracking/` del repo, más ClickUp para el alto nivel |

Por eso la versión del trabajo va en la dirección contraria al personal. En casa la sesión
verifica todo porque no hay nadie más. En el trabajo la sesión **no repite lo que hace el CI** y
**gradúa la ceremonia por riesgo** (L0–L3).

## 2. ¿Tiene sentido la arquitectura? Sí, con tres huecos

La cadena es: `spec-plan` (definir) → `encargo` (nivel, contrato, OK) → `delegar` (hace solo lo
que pide el nivel) → `juez` (solo L3) → MR en draft → CI → merge humano.

### 2.1 Contra el flujo de la referencia (Research → Plan → Execute → Review → Ship)

| Fase | Recomiendan | Trabajo | Valoración |
|---|---|---|---|
| Research | Investigar antes de planificar; subagentes para no ensuciar el contexto | L0 es justo eso: consulta sin worktree ni rama, con informe | 🟢 mejor que en casa |
| Plan | Plan mode, entrevista, specs detalladas antes de delegar | `spec-plan` + `encargo` (criterios proporcionales al nivel, OK explícito) | 🟢 |
| Execute | Worktrees en paralelo, auto mode, nube | Worktree solo si escribe en el repo; sesiones en paralelo con `create_session` | 🟢 |
| Review | "Prove to me this works"; contexto separado; `/code-review`; `/verify` | CI para la suite; juez solo en L3; **L2 sin segundo contexto y sin ejecución real obligatoria** | 🟡 hueco (2.4) |
| Ship | PRs pequeñas, squash, vigilar la PR (`/babysit`) | MR en draft; el pipeline se mira **una vez** | 🟡 hueco (2.3) |

### 2.2 Contra Boris Cherny

Lo que encaja (ya visto en la comparativa personal, §9.1):

- setup "vanilla" y mínimo;
- confiar en CI ("go fix the failing CI tests");
- un worktree aparte solo para análisis, que es el L0;
- el plan aprobado como contrato;
- cada error escrito para no repetirlo.

Lo que no encaja:

1. **Recorta en verificación.** Para Boris es el consejo número uno: que Claude pruebe su cambio
   de verdad. El CI cubre los tests, pero no la ejecución real. En L2 (`src/`) la tabla dice
   "ejecución real si el encargo lo pide".
2. **Todo en prosa.** Boris usa hooks para lo determinista. En el trabajo no hay ni uno, y ya
   existe una forma de tenerlos (§3).
3. **Datos duplicados.** El entorno (`uv`, `gcloud`, tests que fallan por el entorno) está a la
   vez en `CLAUDE.md` y en `delegar` §3.
4. **Micro-instrucciones que envejecen**: "ejecuta solo el fichero nuevo", "no investigues los
   tests que fallan". La tabla de niveles envejece bien (habla de riesgo); estas, no.

### 2.3 Hueco 1: "no repetir CI" no debe ser "no leer el CI"

Con CI, la suite la verifica el pipeline, y es correcto no lanzarla en local. Pero entonces **el
pipeline es la verificación**, y `delegar` lo consulta una sola vez y "no lo vigila". La MR
puede entregarse con el pipeline aún corriendo o en rojo, y quien lo descubre eres tú.

El tweet lo resuelve con `/babysit-pr` y Boris con `/loop … /babysit`. La sesión delegada está
desatendida, así que esperar al pipeline no te cuesta nada. Propuesta:

- tras el push, esperar a que termine (`glab ci status --live` o `glab ci view`);
- si falla por el cambio, corregir y volver a hacer push, como mucho 2 veces;
- entregar con el pipeline en verde, o en rojo explicando por qué (fallo ajeno, entorno,
  tercer intento).

### 2.4 Hueco 2: lo que el CI no ve, que es justo lo que hay que verificar en local

El CI responde a "¿rompe algo que tenga test?". No responde a dos preguntas:

1. **¿Funciona de verdad?** Los e2e del pipeline son herméticos (fakes). La ejecución real
   contra un entorno seguro (dry-run, sandbox, dev en lectura) es el "punto 4" del tweet, el que
   "más le cambió el juego".
2. **¿Es lo que se pidió, y solo eso?** Ningún test sabe cuáles eran los criterios ni el
   *fuera de alcance*. Esa es la pregunta del juez.

Sobre el juez: con CI tiene **menos** sentido, pero no ninguno. El CI sustituye la mitad de
"¿funciona?" (por eso el juez del trabajo ya no ejecuta tests). No sustituye la mitad de
"¿es lo pedido, solo eso, y no se han tocado los criterios?". Propuesta por nivel:

| | L0 | L1 | L2 | L3 |
|---|---|---|---|---|
| Suite, tipos, docs | — | CI | CI | CI |
| Esperar el pipeline y corregir (≤2) | — | Sí | Sí | Sí |
| Ejecución real en entorno seguro | Es la tarea | Si es ejecutable | **Sí, si hay forma segura; si no, dicho en la MR** | Sí, igual que L2 |
| Segundo contexto que busca bugs (`code-review` o el revisor de Copilot) | — | — | **Sí** | Sí |
| Juez (criterios, alcance, reglas duras; sin tests) | — | — | — | Sí, 1 ronda |
| Hooks de la guardia | Solo lectura | Sí | Sí | Sí |

L2 gana un revisor de bugs en contexto separado, que es lo que el CI no encuentra (lógica
equivocada con tests que pasan). No gana el juez: en L2 sus criterios ya los rellena `delegar`
con evidencia en la MR, y tú la lees antes de mergear.

Para que "ejecución real si hay forma segura" no dependa de la improvisación, el repo necesita
**una receta de ejecución**: cómo lanzar una automatización en local en modo dry-run. Puede ser
una skill del repo (`.github/skills/` o `.claude/skills/`) o una sección de `AGENTS.md`. Toca
el repo del equipo, así que es una propuesta para el equipo, no algo que se impone desde aquí.

### 2.5 Hueco 3: el nivel no se hace cumplir

El nivel decide qué puede tocar la sesión, pero solo lo dice la prosa. Un encargo L2 que
termina tocando `.gitlab-ci.yml` o un fichero de `writes`, o un L0 que hace un commit, no lo
detiene nadie. Es el mismo problema que el personal resolvió con la guardia, y ahora se puede
resolver igual (§3).

## 3. Lo nuevo de Copilot que lo hace posible

Comprobado en la documentación de VS Code y GitHub de diciembre de 2026:

- **VS Code lee plugins en formato Claude Code** (`.claude-plugin/plugin.json`, `hooks/hooks.json`,
  `${CLAUDE_PLUGIN_ROOT}`) y los instala desde un marketplace. El mismo repo puede servir el
  plugin a Copilot y a las sesiones Claude.
- **Los hooks de Copilot aceptan el formato de Claude Code.** Con el evento en PascalCase
  (`PreToolUse`), el payload es `tool_name` y `tool_input`. Los nombres de herramienta se
  traducen a los de Claude: `bash` y `powershell` pasan a `Bash`; `edit`, `str_replace_editor`
  y `apply_patch` a `Edit`; `create` a `Write`. Los matchers usan la semántica de Claude, y el
  `exit 2` deniega la herramienta.
- **Fallan cerrados.** En Copilot, un `preToolUse` de tipo comando que falla o sale con un código
  distinto de cero deniega la herramienta. Un timeout, en cambio, deja pasar.
- Los hooks de un plugin se suman a los del usuario y a los del repo, y se apagan si se apaga
  el plugin.

Lo que hay que comprobar en el portátil, porque la documentación avisa:

- **Políticas de empresa.** Con ajustes gestionados de Copilot, el harness Claude puede estar
  desactivado, y `allowManagedHooksOnly` haría que los hooks de un plugin solo corran si la
  empresa lo fuerza.
- **Nombres de campos.** `tool_input` lleva los argumentos de la herramienta de Copilot, que
  pueden llamarse `path` y no `file_path`. La guardia debe aceptar los dos.
- **Windows.** `python3` puede no existir: el hook debe llamar a `python` o a `py`. Además, los
  comandos llegan en PowerShell, no en bash.

Consecuencia: la guardia y el plugin del personal se pueden reutilizar en el trabajo, adaptados.
Así se cierra el hueco 2.5 y el `LEEME` deja de decir "no se instala desde aquí".

## 4. Contradicciones e inconsistencias dentro de la versión del trabajo

1. **Juez y tests.** `delegar` §4.2 dice que el juez lea el diff "sin ejecutar tests". El
   `juez.agent.md`, en el paso 3, dice "Ejecuta los tests relevantes; no te bastes con que
   existan", y en la salida exige "los tests nuevos pasan". Gana el agente, que es quien lee sus
   instrucciones.
2. **Issues de GitLab.** `CLAUDE.md` dice que no se usan issues (sino F-n, T-n, spec y
   ClickUp), y que manda sobre las skills. Pero `encargo` y `delegar` siguen pidiendo
   `Issue: #N`. Ahora que el repo es solo del trabajo, se corrige en las skills, no por
   precedencia.
3. **El repo no es la fuente.** El `LEEME` dice que es una "copia literal" que "no se instala
   desde aquí". Lo que corre en el portátil y lo que hay en el repo se separarán en cuanto
   cambies algo en uno de los dos. Además, el `main` de este repo sigue siendo la versión de
   casa anterior al 20 dic:
   - `delegar` con 3 rondas y tests base;
   - `proyecto-nuevo`;
   - los workflows y el entorno de la nube de GitHub.
4. **Rutas de la máquina.** `spec-plan` cita `C:\src\metodologia-trabajo\tracking\plantilla\`.
   Copilot sustituye `${CLAUDE_PLUGIN_ROOT}` en hooks y en MCP, pero la documentación no dice que
   lo haga en el texto de las skills. Lo más portable es que la plantilla vaya **dentro de la
   carpeta de la skill** y se cite en relativo, como ya se hace con `templates/`.
5. **Datos duplicados**, ya vistos en 2.2.3: el entorno está a la vez en `CLAUDE.md` y en
   `delegar` §3.
6. **Un síntoma tratado como normal.** "En los worktrees fallan cientos de tests por rutas
   largas: es el entorno, no tu cambio." Con ese ruido, el agente no distingue sus fallos de los
   del entorno, y el test recién escrito es justo lo que sí se ejecuta en local. Mejor
   arreglarlo con `git config --global core.longpaths true` y worktrees en una ruta corta (por
   ejemplo `C:\w\`) que documentarlo.

## 5. El tweet, leído desde el trabajo

| # | Su flujo | Trabajo | Lectura |
|---|---|---|---|
| 1–2 | Spec cerrada, partida en tickets; decisiones aprobadas antes | `spec-plan` + `encargo` con OK | 🟢 igual |
| 3 | Un ticket por worktree; un hook carga la skill según lo que se toca | Worktree en L1–L3 | El equivalente nativo de Copilot son las instrucciones con `applyTo` (`.github/instructions/*.instructions.md`): reglas que se cargan solo al tocar ciertas rutas. Es del repo del equipo |
| 4 | `/verify`: ejecución real, capturas de antes y después | "Si el encargo lo pide" | **Hueco 2.4**: receta de ejecución en dry-run |
| 5 | El CI falla si la PR no trae evidencia; `/babysit-pr` | Pipeline consultado una vez | **Hueco 2.3**. Un job que valide la descripción toca `.gitlab-ci.yml` del equipo: no por ahora |
| 6 | Mergea solo lo de riesgo bajo; un hook bloquea CI y migraciones | Merge siempre tuyo | 🟢 **Correcto que no cambie**: el merge despliega y es un repo compartido. Los hooks sí, para bloquear (§3) |
| 7 | `/retro`: un error repetido se convierte en un check | Sección de entorno en prosa | Que cada error repetido acabe en Gotcha, en un caso de la guardia o en una regla de `AGENTS.md` (esta última, vía equipo) |

## 6. Lo que no cambiaría

- **Los niveles L0–L3.** Es lo más original de la versión del trabajo y no está en ninguna de
  las metodologías de la referencia. El nivel decide la ceremonia, no la inteligencia: el
  modelo más capaz y esfuerzo alto en todos los niveles.
- **El merge siempre humano y no tocar entornos sin pedirlo.**
- **El juez en una ronda, sin tests y solo en L3.** Con CI, más rondas no aportan.
- **ClickUp arriba y el detalle en el repo.**
- **`encargo` como skill**, que además llegó antes que al personal.

## 7. Prioridades propuestas para este repo

1. **Que el repo sea la fuente.** `main` pasa a ser la versión del trabajo: plugin en formato
   Claude con `delegar`, `encargo`, `spec-plan` y `juez`. Se instala en el portátil desde aquí y
   sustituye a las copias y a las junctions. Se quita lo que es solo de casa (`proyecto-nuevo`,
   la nube, el borrado de ramas en GitHub) y se corrigen las inconsistencias de §4 (1–5).
2. **Test de cabeceras y CI de este repo** (lo mismo que el personal): las skills y el agente
   cargan y las rutas citadas existen.
3. **Guardia del trabajo**: la del personal, con el **nivel dentro de la marca**:
   - L0, solo lectura: nada de escrituras en el repo, commits ni push;
   - L1 y L2 no pueden tocar zonas de L3: `.gitlab-ci.yml`, `scripts/deploy/`,
     `cloudbuild.yaml`, `writes`/`mutate`, schemas del orquestador;
   - sin push a `develop`, `staging` ni `main`;
   - sin `glab mr merge`;
   - nada de `gcloud … deploy`.

   Probada con payloads de Copilot (`path`, `powershell`) y con `python` de Windows.
   **Requiere comprobar en el portátil** que la política de empresa deja correr hooks de plugin.
4. **Cerrar el bucle con el CI** (2.3): esperar al pipeline y corregir hasta 2 veces.
5. **L2 con segundo contexto y ejecución real cuando haya forma segura** (2.4). La receta de
   dry-run del repo, como propuesta al equipo.
6. **Gotchas y retro**: el entorno de Windows pasa a una sola sección de Gotchas, se arreglan las
   rutas largas, y cada error repetido acaba en un check.
7. Menor: instrucciones `applyTo` en el repo del equipo; frontmatter de las skills
   (`disable-model-invocation` en `delegar`).
