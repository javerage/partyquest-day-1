# Entrada al Día 2: continúa con tu PartyQuest

Trabaja en la aplicación con la que cerraste D1. No clones el starter encima de ella: perderías la distinción entre tu solución y el ejercicio inicial. Si te falta alguna parte, puedes volver al [cierre de D1](../day-1/roadmap.md). Si prefieres continuar con una copia funcional, sigue [Si no terminaste el día 1: prepara PartyQuest para el día 2](start-package.md) en lugar de importar archivos sobre tu proyecto. No uses una solución D2 para empezar.

**Si tu proyecto viene de una copia anterior de D1:** compara la regla de alcance de tu `AGENTS.md` con la del paquete actualizado. Si solo permite D1, pide al docente que revise esa regla antes de usar el primer prompt de D2. No reemplaces el archivo completo: podría contener instrucciones propias.

## Elige los comandos de tu terminal

Los bloques de esta guía identifican el sistema operativo y la terminal antes del código. Usa solo el bloque correspondiente: **Windows — PowerShell**, **Windows — CMD** o **macOS/Linux/WSL — Bash o Zsh**. Windows Terminal puede abrir PowerShell o CMD; fíjate en cuál estás usando. WSL usa el bloque Bash/Zsh. Los pasos con sintaxis PowerShell (`$env:`, `Join-Path`, `$LASTEXITCODE`) requieren PowerShell; no los pegues en CMD. Los comandos que solo invocan npm pueden ejecutarse en ambos shells de Windows con `npm.cmd`. Si no hay bloque para tu terminal, pide ayuda al docente en lugar de traducirlo.

Cada comando de comprobación termina con su código de salida: Bash/Zsh lo imprime con `echo $?` y PowerShell con `$LASTEXITCODE`, que debes ejecutar inmediatamente después del comando, pues otro comando intermedio reemplaza ese valor. `0` significa que terminó bien; cualquier otro número indica un fallo. Las fichas ya incluyen la línea para imprimirlo después de cada comando.

## Trae los archivos del Día 2 a tu proyecto

Descarga el repositorio público como ZIP desde https://github.com/javerage/partyquest-day-1 y descomprímelo en una carpeta separada, o clónalo allí. **Nunca** lo clones dentro de tu proyecto D1 ni sobre él. Por ejemplo, desde la carpeta que contiene tu proyecto:

```text
git clone https://github.com/javerage/partyquest-day-1.git partyquest-day-1-descarga
```

Con ZIP, usa el nombre de la carpeta que creó la extracción. En los comandos siguientes, `fuente` es esa carpeta separada y `proyecto` es la raíz de tu proyecto D1. Solo llevarás al proyecto `docs/day-2/`, `api/data/` y `.agents/skills/partyquest-place-contribution/`; **notes/ nunca se toca**.

**Antes de copiar, lista los conflictos** (archivos que ya existen en ambos lados). PowerShell, ajusta las dos rutas:

**Windows — PowerShell:**
```powershell
$fuente = "..\partyquest-day-1-descarga"
$proyecto = "."
$rutas = @(
  "docs/day-2",
  "api/data",
  ".agents/skills/partyquest-place-contribution"
)
foreach ($ruta in $rutas) {
  Get-ChildItem (Join-Path $fuente $ruta) -File -Recurse | ForEach-Object {
    $relativa = $_.FullName.Substring((Resolve-Path $fuente).Path.Length + 1)
    $destino = Join-Path $proyecto $relativa
    if (Test-Path $destino -PathType Leaf) { $relativa }
  }
}
```

macOS/Linux (ajusta `fuente` y `proyecto`):

**macOS/Linux/WSL — Bash o Zsh:**
```bash
fuente="../partyquest-day-1-descarga"
proyecto="."
for ruta in docs/day-2 api/data .agents/skills/partyquest-place-contribution; do
  find "$fuente/$ruta" -type f -print0 | while IFS= read -r -d '' archivo; do
    relativa="${archivo#"$fuente/"}"
    [ ! -e "$proyecto/$relativa" ] || printf '%s\n' "$relativa"
  done
done
```

Si aparece cualquier archivo, **detente**: compara las dos versiones y conserva tu versión. No reemplaces ni borres archivos para continuar; consulta al instructor si no sabes cómo integrar una diferencia. Si no hay conflictos, copia solo los archivos inexistentes. Usa la misma ventana de PowerShell, porque este bloque reutiliza `$fuente`, `$proyecto` y `$rutas`; comprueba `Test-Path` antes de copiar cada archivo:

**Windows — PowerShell:**
```powershell
foreach ($ruta in $rutas) {
  Get-ChildItem (Join-Path $fuente $ruta) -File -Recurse | ForEach-Object {
    $relativa = $_.FullName.Substring((Resolve-Path $fuente).Path.Length + 1)
    $destino = Join-Path $proyecto $relativa
    if (-not (Test-Path $destino)) {
      New-Item -ItemType Directory -Force (Split-Path $destino) | Out-Null
      Copy-Item $_.FullName $destino
    } else {
      Write-Error "Ya existe; detén la copia y compara: $relativa"
    }
  }
}
```

macOS/Linux: primero revisa la lista de conflictos como arriba; `-n` evita sobrescribir incluso si aparece uno entre la revisión y la copia.

**macOS/Linux/WSL — Bash o Zsh:**
```bash
for ruta in docs/day-2 api/data .agents/skills/partyquest-place-contribution; do
  mkdir -p "$proyecto/$ruta"
  cp -Rn "$fuente/$ruta/." "$proyecto/$ruta/"
done
```

Comprueba el resultado listando `docs/day-2` en el proyecto (`Get-ChildItem docs/day-2` en PowerShell; `ls docs/day-2` en macOS/Linux). Debes ver `roadmap.md`, `b1.md` y los demás archivos del Día 2. Si detectas un archivo que ya existía o una diferencia, detente, compara y conserva tu versión; no copies encima. No copies ni modifiques `notes/`.

## Antes de B1

1. Si usas Git, identifica tu punto de regreso: rama y commit de D1 (`git status --short`, `git rev-parse --short HEAD`). Un hash no guarda cambios sin commit: conserva esos cambios antes de avanzar. No compartas configuración privada ni sobrescribas tu registro D1.
2. Comprueba la base con `npm test`, `npm run typecheck` y `npm run build` desde la raíz (en PowerShell, `npm.cmd`). No necesitas una clave real para esas pruebas. Si fallan, registra el comando y el error y revisa D1, no adaptes B1 al fallo.
3. Contrasta dos señales en D1: el cuerpo de `POST /api/chat` contiene solo `message`, y al recargar no reaparecen los mensajes. Si ya persisten, detente: puede que hayas abierto una copia más avanzada.
4. Confirma que tienes `api/data/places.json`, `api/data/corpus/lugares-valladolid.md` y `.agents/skills/partyquest-place-contribution/`. El índice **no** forma parte de la entrada: lo construirás en B3.
5. Crea tu registro personal una sola vez: copia [la plantilla de evidencia](progress-template.md) a `notes/day-2-progress.md`. En PowerShell: `New-Item -ItemType Directory -Force notes | Out-Null; Copy-Item docs\day-2\progress-template.md notes\day-2-progress.md`. En macOS/Linux: `mkdir -p notes && cp docs/day-2/progress-template.md notes/day-2-progress.md`. Si ya existe `notes/day-2-progress.md`, no lo sobrescribas: continúa usando tu copia. `notes/` nunca forma parte de la copia de archivos del Día 2.

## Punto de partida

Git se recomienda, pero no es requisito. Si trabajas desde un ZIP sin Git o tu carpeta no tiene un repositorio que funcione, registra «Commit omitido: sin Git» y continúa sin los pasos de Git. Sin Git no tendrás un diff ni un punto de regreso; no inicialices ni repares un repositorio durante una ficha.

Antes de empezar la primera ficha del Día 2, confirma tu identidad local de Git. Revisa `git config user.name` y `git config user.email`; si alguno está vacío, configúralo con tu nombre y correo elegidos (`git config user.name "Tu nombre"` y `git config user.email "tu-correo@example.com"`). Después comprueba que `.env` está ignorado: `git check-ignore .env` debe imprimir `.env`. Si no lo imprime, detente y pide ayuda; no hagas el commit.

Sigue el checklist de abajo y guarda el estado de D1 con `git commit -m "D1 completo"` si hay cambios de D1 sin registrar. Si el estado ya está en un commit, anota su identificador. Si ya avanzaste en D2 sin commits, guarda el estado actual con un mensaje que describa lo que incluye; no lo etiquetes como D1 ni lo uses como base de fichas ya implementadas.

Si vas a delegar commits, comprueba tu rama con `git branch --show-current` antes de B1. Si ya estás en una rama de trabajo, consérvala. Si estás en la rama principal (por ejemplo, `main`), crea tú una rama una sola vez con `git switch -c day-2` (elige otro nombre si ya existe). Si no aparece un nombre de rama, aclara el estado antes de delegar.

### Guardar un punto de control

Después de cerrar y revisar la ficha, puedes hacer el commit tú (recomendado) o delegarlo con el prompt de abajo. Si trabajas sin Git, omite este punto de control.

**Commit manual.** Los comandos son los mismos en PowerShell y macOS/Linux; ejecútalos desde la raíz:

1. Ejecuta `git status --short`. No prepares archivos `.env` reales, credenciales, notas privadas, índices generados ni cambios ajenos a la ficha. Si ves un secreto ya preparado o versionado, detente y pide ayuda.
2. Usa `git add --` seguido de las rutas exactas que revisaste. Comprueba los archivos preparados con `git diff --cached --name-only` y revisa su contenido localmente antes de confirmar. No pegues el diff en el chat.
3. Si solo están preparados los cambios esperados, ejecuta el `git commit -m` que indica la ficha y anota el resultado de `git rev-parse --short HEAD` en tu registro. Si la ficha fue solo una comprobación y no hay cambios que guardar, registra el commit actual; no crees un commit vacío.

**Commit delegado (opcional).** El prompt 2 no autoriza commits. Después de revisar el informe y los cambios, reemplaza los campos entre `< >` y pega este prompt en un mensaje aparte:

```text
Ya cerré y revisé la ficha <ID>. Autorizo un commit local en la rama <rama>,
con el mensaje «<mensaje de la ficha>» y solo los cambios revisados en <rutas exactas>.
Antes de preparar archivos, comprueba la rama, el estado y qué cambios
quedarían incluidos. Si la rama no coincide, estás en la rama principal,
hay cambios preparados ajenos a la ficha o una ruta mezcla cambios que no
puedes atribuir con certeza a esta ficha, detente sin modificar el índice.
No incluyas .env reales, credenciales, notas privadas ni índices generados.
No hagas un commit vacío. Si haces el commit, informa su identificador.
No cambies de rama, no hagas push ni inicies la ficha siguiente.
```

El commit queda en tu computadora. No requiere un remoto, una cuenta ni credenciales remotas. Hacer push no forma parte de la ficha ni de este punto de control.

## Una ficha a la vez

| Ficha | Señal que buscarás |
|---|---|
| [D2·B1.1 · Documento y validación](b1.md#d2b11--documento-y-validación) | Documento versionado y validación estricta. |
| [D2·B1.2 · Persistencia y fallos](b1.md#d2b12--persistencia-y-fallos) | Restauración y manejo de fallos de guardado. |
| [D2·B1.3 · Historial y compacto en la API](b1.md#d2b13--historial-y-compacto-en-la-api) | La API acepta historial, devuelve el compacto y cuenta el límite en UTF-16. |
| [D2·B1.4 · Contexto y Nuevo plan](b1.md#d2b14--contexto-y-nuevo-plan) | Contexto acotado y reinicio controlado. |
| [D2·B1.5 · Envío interrumpido e integración](b1.md#d2b15--envío-interrumpido-e-integración) | Recuperación de un envío interrumpido. |
| [B2 · Preferencias](b2.md) | Una preferencia clara se aplica; una ambigua genera una pregunta. Preparas aportes con fuentes. |
| [B3 · Índice](b3.md) | Puedes recuperar el aporte desde el índice reconstruido y explicar su procedencia. |
| [B4 · Respuesta con fuentes](b4.md) | Pachi cita evidencia recuperada o reconoce que falta el dato. |
| [B4a · Seguimientos](b4a.md) | Tras la demostración, integras la continuidad en tu proyecto sin reemplazarlo. |
| [B5 · Streaming](b5.md) | Un corte no se guarda como respuesta completa. |
| [B6 · Preparación](b6.md) | Explicas cómo llegarán frontend, API y datos a Vercel; no despliegas hoy. |
| [Demostración final](demo.md) | Distingues lo que probaste localmente de lo observado con proveedores reales. |

**Cuatro reglas para cada ficha:**

1. **Anota el estado base** antes de pegar el prompt 2: cuántas pruebas pasan y si el typecheck da `0`. Al terminar, el total debe ser el de antes más las pruebas nuevas; mide con el mismo comando y alcance al principio y al final.
2. **Una autorización por mensaje.** Pega solo el prompt 2 de la ficha cuyo prompt 1 acabas de revisar, y antes compara el identificador, el título y el resultado observable de la ficha con los de la propuesta del agente: si no coinciden, no lo pegues. Si mezclas dos fichas, el agente debe negarse.
3. **RED por comportamiento.** Si la ficha crea un módulo nuevo, «no existe el archivo» no basta como RED: las pruebas de cada regla deben comprobar un resultado. Una prueba que ya pasaba antes de la implementación estricta, o que se escribió después («RED no observado»), se informa como tal; no se fabrica un fallo.
4. **Si el typecheck falla por los datos de las pruebas**, se corrige en las pruebas, no en el código que implementa la regla.

**En OpenCode:** copia los prompts de cada ficha tal como están; ya llevan el ID y los archivos que el agente debe leer. Trabaja una ficha cada vez: el prompt 1 pide alcance, archivos, resultado esperado y comprobaciones **sin editar**. Revisa la respuesta; si coincide con la ficha y no amplía su alcance, usa el prompt 2 para autorizar únicamente ese incremento. Si el agente propone otra ficha, copiar una solución o usar servicios, deténlo. Si hay pruebas aplicables, verifica en su informe que se probaron antes de implementar (RED) y que pasan después (GREEN). Comprueba tú los resultados y registra evidencia; preparar una prueba no equivale a ejecutarla. Ante una comprobación fallida, guarda esperado y obtenido antes de decidir una corrección. Una llamada real requiere autorización aparte; si no se hace, registra «No evaluado». Tú llevas el registro personal.

## Si se interrumpe una ficha

No repitas el prompt 2 a ciegas. Pide primero un diagnóstico sin ediciones: confirmar carpeta y rama, contrastar el último resultado observado con el resumen del agente y revisar cambios preparados, no preparados y archivos nuevos. Si se mezclan cambios de dos fichas, señala qué no se puede atribuir; no uses `stash`, `reset` ni `restore` para separarlos.

En el [registro de avance](progress-template.md), separa la base, la corrida posterior al corte y las comprobaciones finales. Un fallo observado después de editar producción no demuestra RED previo. Si falta esa evidencia, anótalo; no intentes recrearla deshaciendo trabajo. Antes de reanudar, confirma el alcance pendiente con la persona estudiante.
