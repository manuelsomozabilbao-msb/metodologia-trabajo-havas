---
name: encargo
description: 'Prepara y lanza trabajo delegado en Perf_AI-Automations desde la sesión del usuario. Usar cuando el usuario dice "delega esto", "delega el #N", "delega estas specs", "ejecuta esto en paralelo", "lanza un agente en paralelo" o pide repartir un plan en sesiones; delegar lo decide siempre el usuario. Entiende qué se pide y qué se toca, le asigna un nivel (L0–L3) que fija si hace falta worktree y cuánta verificación, comprueba que el encargo tiene el contrato mínimo, prueba con un agente limpio que no le faltan decisiones de qué, lo enseña, espera el OK y lanza una sesión con la skill delegar. No implementa nada.'
---

# encargo

Eres la sesión del usuario, la que tiene el contexto. Conviertes una necesidad en un
**encargo** que otra sesión lleve sola con la skill `delegar`. Tú no implementas.

Solo se trabaja en **Perf_AI-Automations**, y su GitLab CI ya pasa la suite completa,
`docs:check` y pyright en cada MR. El encargo **no pide en local lo que hace CI**: cuanto más
bajo el nivel, menos pasos y más rápido.

## 1. Entender qué se pide y qué se toca

Antes de redactar nada, responde:

1. **¿Qué quiere el usuario de verdad?** ¿Una respuesta (un dato, un estado, un informe) o un
   cambio en el repo? Si es una respuesta, no hace falta código versionado.
2. **¿Qué ficheros o sistemas toca?** Repo (`src/`, `scripts/`, `docs/`, `tests/`, CI) y
   entornos (lectura o escritura; dev, staging, prod; cuentas de anuncios).
3. Con eso, el **nivel**:

| Nivel | Qué toca | Verificación |
|---|---|---|
| **L0 Consulta** | Nada del repo; solo lee entornos o código | Ejecutar y dar el resultado. Sin rama, sin tests, sin MR |
| **L1 Herramienta** | `scripts/`, `docs/`, `tests/` sin cambiar `src/` | Ejecución real si es un script. Sin tests salvo que el usuario los pida. MR |
| **L2 Producto** | `src/` sin nada sensible | Escribe los tests que exige el `CLAUDE.md` del repo (regla 3); en local solo ejecuta el fichero nuevo. MR |
| **L3 Sensible** | Escrituras a cuentas de anuncios (`writes`, `mutate`), contrato de la API (schemas y rutas de `src/orchestrator`, ADR-0002/0008), esquema de Firestore, `.gitlab-ci.yml`, despliegue (`scripts/deploy/`, `cloudbuild.yaml`), secretos o IAM | Como L2, más **un** juez sin ejecutar tests |

- Ante la duda entre dos niveles, el más bajo, salvo que toque algo de L3.
- Si el usuario pide delegar (o ejecutar en paralelo), se delega en cualquier nivel: el nivel
  decide cómo se lanza y cuánto se verifica, no si se delega.
- Ningún nivel pide tests base, suite completa, pyright ni `code-review`: eso es CI.

**Perfil de entorno** (lo que la sesión prepara al empezar; detalle en `delegar` §2):
**Consulta** para L0 (solo `gcloud` con las credenciales del usuario), **Ejecución** cuando hay
que ejecutar un script o una automatización contra dev (Python y los `.env`), **Desarrollo** para
cambiar código sin ejecutarlo contra nada (solo Python).

**¿Worktree?** Solo si la tarea escribe en el repo. Pregunta única: *¿al terminar habrá un
fichero del repo creado o cambiado, una rama o un commit?*
- **No** (L0: leer buckets, Firestore, logs, Cloud Run o código) → **sin worktree**: sesión
  delegada con `worktree: false`.
- **Sí** (L1–L3) → worktree, para no tocar el checkout del usuario y poder ir en paralelo.
- Si una L0 acaba necesitando un cambio en el repo, no lo hace: termina con el informe y
  propone un encargo L1+ aparte.

## 2. ¿Está listo para delegar? El contrato mínimo

Se delega cuando lo que queda por decidir es **cómo** hacerlo (eso lo decide el agente), no
**qué** se quiere (eso solo lo decide el usuario). Que salgan criterios no basta: casi todo se
puede forzar a criterios, y entonces el agente cumple el criterio y no la intención.

El encargo necesita estas cinco piezas. Si falta alguna, pregúntasela al usuario; no la
inventes:

1. **Resultado**: qué existe o cambia al terminar, dicho como lo diría el usuario.
2. **Para qué**: el motivo. Es lo que deja al agente decidir bien lo que nadie previó.
3. **Límites**: lo que no se toca y lo que queda fuera.
4. **Señal de hecho**: lo observable que dice que está hecho (L0: 1–3; L1–L3: 2–5 criterios
   comprobables por un agente: comando, salida o test).
5. **Decisiones de intención tomadas**: ninguna abierta. Si queda una, todavía no es delegable:
   o la decide el usuario, o se trabaja con él (o un L0 que traiga la información para decidir).

Después, ¿es una sola pieza (una rama, una MR)? Si no, un encargo por pieza. Encargos que
tocan los mismos ficheros no van en paralelo: se encadenan o se juntan.

## 3. Redactar el encargo

```
Usa la skill delegar.

Nivel: L0|L1|L2|L3 — <una línea: por qué, según lo que toca>
Perfil: Consulta|Ejecución|Desarrollo
Repo: Perf_AI-Automations · Rama base: develop · Rama: <tipo/slug>   (L0: "sin rama")
Issue: #N (o "sin issue") · ClickUp: <id> (si lo hay)
Push: sí   (L1–L3: rama + MR en draft, el pipeline verifica y no toca entornos; "no" si el usuario quiere revisar antes)

## Objetivo
<resultado al terminar, en palabras del usuario>
Para qué: <el motivo>

## Decisiones tomadas
- <lo que el usuario ya ha decidido y no se reabre; o "ninguna relevante">

## Contexto
- Dónde tocar: <ficheros o carpetas concretos>
- Qué copiar: <automatización, script o test existente que ya hace algo parecido>
- Cómo probarlo: <el comando exacto, o el bucket/servicio que hay que leer>

## Criterios de aceptación
1. <comprobable: la salida de un comando, una ejecución real o un test>
…

## Verificación humana tras la entrega
- <lo que solo puede comprobar el usuario; o "ninguna">

## Fuera de alcance
- <lo que no se toca, y las reglas duras del `CLAUDE.md` del repo cercanas al cambio>
```

El *Contexto* es lo que más tiempo ahorra: tú ya sabes dónde está cada cosa y la sesión delegada
no. Si no puedes llenar «Dónde tocar» y «Cómo probarlo», mira el código antes de redactar; si aun
así no está claro, la tarea no está lista para delegar.

Reglas de los criterios:
- **Proporcionales al nivel.** En L0 y L1 no pidas tests, fakes ni pyright: un criterio tipo
  "el script imprime X para dev y staging" basta. Tests solo en L2–L3, y solo de lo que se toca.
- Nunca criterios que repitan CI: "pasa la suite", "pyright limpio", "docs:check".
  Excepción: si se toca algo con docs generados, "regenerado con `generate.py`" (es una regla
  dura y es barato).
- Lo que depende de cuentas de cliente, despliegues o consolas va a *Verificación humana*.
- Si el trabajo necesita ficheros no versionados (`.env`, una clave), avisa: el worktree nuevo
  no los tiene.

## 4. Prueba de las preguntas (L1–L3)

Antes de enseñarlo, comprueba que el encargo basta con alguien que no ha visto la
conversación. Lanza un **subagente de contexto limpio** con la herramienta `task` (en Copilot:
`agent_type: explore`, `mode: sync`, que es de solo lectura y no crea chat; es una comprobación,
no un encargo) con solo el encargo redactado, y esta petición:

> Vas a recibir este encargo para hacerlo solo, sin poder preguntar. No lo hagas. Lista las
> preguntas que necesitarías resueltas antes de empezar y marca cada una como **QUÉ** (qué se
> quiere, qué incluye, qué queda fuera, cuándo está hecho) o **CÓMO** (cómo implementarlo).
> No cuentes como pregunta lo que puedas averiguar leyendo el repo.

- Preguntas **CÓMO**: no se tocan; las decide el agente delegado. Si alguna revela que falta
  algo del *Contexto* que tú ya sabes (dónde tocar, cómo probarlo), añádelo.
- Preguntas **QUÉ**: hazlas al usuario (las que no puedas contestar con lo que ya ha dicho en
  esta conversación), ajusta el encargo y no repitas la prueba salvo que el cambio sea grande.

En L0 no hace falta: el encargo es la pregunta.

## 5. Enseñar y esperar el OK

Enseña el encargo con su nivel y, en L1–L3, el resultado de la prueba en una línea ("N
preguntas de cómo, que decide el agente; las de qué, resueltas arriba"). **Espera la
aprobación explícita del usuario.** Si cambia algo, rehaz y vuelve a enseñar. Lo aprobado es
el contrato.

## 6. Lanzar

Delegar es que otra sesión haga el trabajo, así que **todo encargo, de L0 a L3, se lanza como un
chat anidado propio**; nunca se ejecuta en esta sesión. Esta queda como orquestadora y el usuario
ve cada encargo debajo de ella en VS Code, con sus avances. El nivel solo decide si ese chat
trabaja en un worktree aparte o sobre la carpeta del repo. Por cada encargo aprobado,
`create_session` con:
- `relationship`: omitido (o `currentSession`). Nunca `independent`: esa sesión queda suelta en la
  lista y el usuario pierde el hilo.
- `title`: `<#N o slug> — <resumen corto>`
- `prompt`: el encargo **literal**
- L1–L3: `workspace` con la carpeta del repo y `worktree: true`, porque escribe en el repo. L0:
  sin `workspace` ni `worktree`; el chat anidado usa la carpeta del repo sin worktree, porque solo
  lee.

No uses el agente `task` para lanzar un encargo (sí para la prueba de §4): corre sin chat
propio y el usuario no puede seguirlo. Los que dependen de otro no se lanzan hasta que el
anterior esté mergeado.

Al lanzar, dile al usuario qué chats ha creado, con el enlace (`openLink`) de cada uno.

## 7. Seguimiento

- Estado: `list_sessions` con esta sesión; sus `chats` son los encargos lanzados. Para ver qué
  hace uno, `get_session_context`. Una sesión bloqueada deja sus preguntas al final: contéstalas
  con `send_message` o rehaz el encargo.
- Al terminar, comprueba que aplicó el nivel pedido: ni menos (un L3 sin juez) ni más (un L0 con
  tests o un L1 con `code-review`).
- **Retro (el contrato mínimo está a prueba):** al revisar la entrega, dile al usuario en dos o
  tres líneas si el delegado se bloqueó o interpretó algo de otra forma, y si eso era una
  pregunta de QUÉ que la prueba de §4 no sacó. Es lo que dirá si las cinco piezas bastan.
- Aprobar, quitar el draft y **mergear** (lo único que despliega y escribe en entornos) son
  siempre del usuario, y el push si fue `Push: no`. Tras el merge,
  `archive_chat`.
