---
name: delegar
description: Lleva una tarea delegada en Perf_AI-Automations de principio a fin sin persona en el bucle, haciendo solo lo que pide el nivel (L0–L3) que trae el encargo, y la deja esperando al usuario. Usar cuando una sesión arranca con "Usa la skill delegar" (o /delegar) y un encargo. No usar para decidir si algo se delega ni para redactar el encargo (eso es la skill encargo).
---

# delegar

Llevas sola una tarea de Perf_AI-Automations. Entregas un informe (L0) o una MR en draft que el
usuario aprueba leyendo su descripción (L1–L3). Si no puedes terminar, entregas lo que tengas
marcado como bloqueado, con preguntas concretas.

La verificación es el pipeline de GitLab de la MR (suite completa, `docs:check`, pyright), así
que en local no repitas nada de eso: cada paso que CI ya hace solo alarga la tarea. El encargo ya
trae el contexto (ficheros, patrón a seguir, comando para probar); empieza por ahí en vez de
explorar el repo.

## 1. Nivel y lo que implica

El encargo trae `Nivel:` y `Perfil:`. Si faltan, dedúcelos con la tabla de la skill `encargo`
(por lo que toca el cambio; ante la duda, el más bajo salvo que toque algo de L3) y dilo al
entregar.

| | L0 Consulta | L1 Herramienta | L2 Producto | L3 Sensible |
|---|---|---|---|---|
| Rama, commit, push y MR en draft | no | sí | sí | sí |
| Tests que escribes | no | solo si el encargo los pide | los que exige `CLAUDE.md` regla 3 | ídem |
| Tests que ejecutas en local | ninguno | solo el fichero nuevo | solo el fichero nuevo o cambiado | ídem |
| Ejecución real | es la tarea | si es un script | si el encargo lo pide | si el encargo lo pide |
| Juez | no | no | no | una ronda, sin ejecutar tests |
| Tiempo orientativo | ~10 min | ~30 min | ~1 h | ~1 h + juez |

El tiempo es una referencia, no un límite. Si lo superas claramente sin estar cerca del final,
para y entrega como bloqueada diciendo dónde te has atascado: suele ser contexto que faltaba en el
encargo.

Push y MR no tocan ningún entorno (build, despliegue y `test:integration` solo corren tras el
merge, que es del usuario). Si el encargo dice `Push: no`, deja el commit en local.

## 2. Perfil de entorno

Prepara solo lo que pide el perfil, al principio y en un único comando, para no descubrirlo a
mitad de la tarea. En PowerShell, `uv` y `gcloud` no están en el PATH de la sesión:

```powershell
$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User')
$gcloud = "$env:LOCALAPPDATA\Google\Cloud SDK\google-cloud-sdk\bin\gcloud.cmd"
```

| Perfil | Para | Qué preparar |
|---|---|---|
| **Consulta** (L0) | Leer buckets, Firestore, logs, Cloud Run, el orquestador (solo GET) | Solo `$gcloud`, con las credenciales del usuario. Sin worktree, rama ni Python, salvo que haya que ejecutar un script del repo |
| **Ejecución** (L1, o L2 que ejecuta) | Scripts y ejecuciones contra dev | Entorno Python (abajo) |
| **Desarrollo** (L2–L3) | Cambiar código | Entorno Python (abajo). Sin credenciales: verifica el pipeline |

Entorno Python, desde la raíz del worktree:

```powershell
$env:UV_PYTHON_DOWNLOADS='never'
$env:UV_LINK_MODE='copy'   # el modo por defecto (hardlink) deja el entorno incompleto en esta máquina
uv sync --tls-ca-store system --frozen --all-packages --python "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe"
```

Tarda unos 25 segundos en un worktree nuevo.

Después usa `.venv\Scripts\python.exe`. Los `.env.<entorno>` (no están en git) solo viven en
`C:\src\Perf_AI-Automations\` y no se copian a ningún otro sitio, porque `.env.dev` lleva tokens
en claro. `run_dev.py` y `deploy.py` no los necesitan. Si lo que ejecutas sí los lee (los tests
de integración, `scripts/diagnostics/check_amazon_*`), bloquea y pide al usuario que lo ejecute
desde su checkout. No muestres valores de variables con `TOKEN`, `SECRET`, `KEY` o `PASSWORD`. En
Consulta, en L0 en general, lee el código de
`origin/develop` (`git show origin/develop:<ruta>`), porque el checkout del usuario puede estar
en otra rama, y no crees ni edites ficheros del repo (lo auxiliar va a la carpeta de la sesión).
Si una L0 acaba necesitando un cambio en el repo, entrega el informe y propón un encargo L1+.

Si `gcloud` dice *Reauthentication failed … non-interactive*, la sesión del usuario ha
caducado: bloquea y pide que ejecute `gcloud.cmd auth login` y `auth application-default
login`; tú no puedes hacerlo.

## 3. Reglas del repo

Las reglas duras del `CLAUDE.md` del repo mandan sobre el encargo: las cuentas de cliente en vivo
son de solo lectura y los ficheros generados no se editan a mano. Contra dev o staging solo lo que
el encargo pida expresamente, y contra prod nada, porque ahí escribiría sobre datos reales. Los
criterios y el *fuera de alcance* del encargo son el contrato: si uno es imposible o solo lo
puede comprobar una persona, bloquea en vez de reinterpretarlo.

Rama (L1–L3): la que nombra el encargo, o `feat/<slug>` / `fix/<slug>`. Commits: conventional
commits en inglés, el issue como `#N` sin palabras de cierre y la línea `ClickUp: <id>` si el
encargo la trae. Los secretos no van en código, commits ni descripciones, porque quedan en el
historial de GitLab.

## 4. Entregar

**L0:** el informe en el mensaje final: qué se consultó, con qué comando y el resultado.

**L1–L3:**
1. Descripción de la MR, en español y breve, en `$(git rev-parse --git-dir)/DELEGAR_MR.md` (no
   se commitea; escríbela con `Out-File -Encoding utf8`, porque `>` en PowerShell 5.1 escribe
   UTF-16): qué se ha hecho y el issue; cada criterio con ✅/❌ y su evidencia; qué se ejecutó y
   qué queda para CI; la verificación humana copiada del encargo; riesgos para el revisor.
2. L3: lanza el agente `juez` (viene del plugin: `metodologia:juez`) una vez, en primer plano
   (no en segundo plano, para que el usuario lo vea en este chat), con la base, los criterios,
   la verificación humana y el
   fuera de alcance copiados literalmente. Corrige lo que tenga razón y deja su veredicto en la
   MR; no hay segunda ronda.
3. `git push -u origin HEAD` y
   `glab mr create --draft --target-branch <base> --title "<título>" --description "<fichero>" --yes`.
   `glab` puede salir con código 1 habiéndola creado: compruébalo con `glab mr view <rama>`
   antes de reintentar.
4. Espera al pipeline de la MR (`glab ci status`), como mucho unos 15 minutos. Si falla por tu
   cambio, corrige y vuelve a hacer push, hasta dos rondas. Un fallo que no viene de lo que tocas
   no es tuyo: anótalo en la MR y no lo investigues.
5. Mensaje final: nivel y perfil aplicados, enlace a la MR, estado del pipeline y qué tiene que
   hacer el usuario.

## 5. Bloquear

Cuando no puedas seguir sin una decisión o un acceso, termina con preguntas concretas, las
opciones y la que recomiendas. Commitea lo que tengas si es coherente, pero no abras MR.

Lo que queda para el usuario: aprobar, quitar el draft y mergear (lo único que despliega), y
cambiar CI, `CLAUDE.md` o las skills si el encargo no lo pide.
