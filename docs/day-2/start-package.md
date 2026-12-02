# Si no terminaste el día 1: prepara PartyQuest para el día 2

Usa esta guía si no tienes una aplicación D1 funcional. Vas a abrir **una copia nueva con D1 resuelto**, comprobar que funciona y usarla para la primera ficha de D2. Tu proyecto anterior, tus notas y tus cambios se quedan donde están. Si ya terminaste D1, conserva tu propia solución y sigue el [roadmap del día 2](roadmap.md).

**Estado de la guía:** los comandos de Windows están pendientes de validación en el taller. En macOS se observaron instalación, pruebas, comprobación de tipos, compilación y arranque del paquete candidato; no se comprobó una conversación real con Groq. Linux no se ha validado.

## 1. Consigue el ZIP correcto

Pide al facilitador `partyquest-day-2-start.zip`. Si el taller ya publicó una release, usa el enlace y el archivo que indique el facilitador. **No uses el ZIP genérico del repositorio de D1:** contiene el ejercicio sin resolver. Tampoco uses una solución de D2: ya tendría implementado lo que vas a practicar. Para recibir el ZIP directamente no necesitas iniciar sesión en GitHub.

Crea una carpeta vacía **fuera de tu proyecto anterior**, coloca el ZIP allí y abre la terminal en esa carpeta. Si recibiste un SHA-256 junto con la versión oficial, compara los 64 caracteres del resultado con ese valor (mayúsculas y minúsculas son equivalentes):

| Sistema | Comando |
|---|---|
| Windows · PowerShell | `Get-FileHash .\partyquest-day-2-start.zip -Algorithm SHA256` |
| macOS · Terminal | `shasum -a 256 partyquest-day-2-start.zip` |
| Linux · Terminal | `sha256sum partyquest-day-2-start.zip` |

Si no coincide, **no extraigas el archivo**: confirma la versión y solicita otra copia. Si no se distribuyó un hash, no anotes que se verificó.

## 2. Extrae el paquete y localiza la raíz

Elige **solo** el bloque de tu sistema. Si ya existe `partyquest-day-2-start/`, usa otra carpeta vacía. No mezcles dos extracciones.

**Windows — PowerShell:**
```powershell
Expand-Archive .\partyquest-day-2-start.zip -DestinationPath .
Set-Location .\partyquest-day-2-start
Get-ChildItem -Force
```

**macOS/Linux/WSL — Bash o Zsh:**
```bash
unzip partyquest-day-2-start.zip
cd partyquest-day-2-start
ls -a
```

También puedes extraer con el explorador de archivos. **La raíz** es la carpeta donde ves juntos `package.json`, `package-lock.json`, `frontend/`, `api/` y `docs/`. Abre esa carpeta en tu editor. Todos los comandos siguientes parten de ahí. El ZIP de inicio ya trae los materiales de D2: no hagas la importación del roadmap sobre esta copia.

## 3. Comprueba las herramientas e instala las dependencias

Necesitas Node.js, npm y OpenCode. Git se recomienda para guardar puntos de control por ficha, pero es opcional. Si falta una herramienta, consulta [Preparación del equipo](../onboarding/README.md) y abre una terminal nueva después de instalarla. Ejecuta **una fila a la vez**; no continúes si falla.

| Paso | Windows (PowerShell) | macOS/Linux |
|---|---|---|
| Diagnosticar herramientas y estructura | `npm.cmd run check:env` | `npm run check:env` |
| Instalar las versiones del archivo de bloqueo | `npm.cmd ci` | `npm ci` |

`check:env` puede decir **D1**: está comprobando la aplicación que acabas de recibir. **No lee `.env` ni valida la clave de Groq.** `ci` necesita acceso al registro de paquetes; ejecútalo una sola vez en la raíz, no por separado en `api/` y `frontend/`. En PowerShell usamos `npm.cmd` para no tener que cambiar la política de ejecución.

## 4. Mide la base antes de cambiar código

Estas comprobaciones **no necesitan una clave real**. Hazlas incluso si todavía no tienes cuenta de Groq.

| Qué comprobar | Windows | macOS/Linux | Resultado esperado |
|---|---|---|---|
| Comportamiento de D1 | `npm.cmd test` | `npm test` | Pasan las suites de API y frontend. |
| Tipos | `npm.cmd run typecheck` | `npm run typecheck` | Termina sin errores de TypeScript. |
| Compilación | `npm.cmd run build` | `npm run build` | Se generan los archivos de distribución sin errores. |

Después de cada comando puedes consultar su código de salida: `$LASTEXITCODE` en PowerShell o `echo $?` en macOS/Linux. **`0` significa éxito.** El candidato probado en macOS pasó 57 pruebas de API y 52 de frontend. Son pruebas de referencia de D1, no ejercicios de D2 ya resueltos. Anota los resultados que **tú** observaste; no sustituyas tu medición por esas cifras. Si falla algún comando, conserva el primer error y no empieces B1 todavía.

## 5. Configura la API local sin exponer tu clave

Para preparar la configuración, crea `api/.env` desde la plantilla, **solo si no existe**:

**Windows — PowerShell:**
```powershell
# Windows
if (-not (Test-Path api\.env)) { Copy-Item api\.env.example api\.env }
```

**macOS/Linux/WSL — Bash o Zsh:**
```bash
# macOS/Linux
[ -e api/.env ] || cp api/.env.example api/.env
```

Si vas a probar un mensaje real, abre `api/.env` **en tu editor local** y sustituye el marcador de `GROQ_API_KEY` por tu clave. Guarda el archivo con el nombre exacto `.env`, no `.env.txt`. No edites `.env.example`, no pongas la clave en el frontend y no la pegues en el chat, comandos, capturas ni notas. Si no harás la prueba real, deja el marcador: no es una credencial válida. Las comprobaciones del paso 4 y la ruta de salud no acreditan acceso a Groq.

## 6. Arranca la aplicación y comprueba ambos lados

Abre **dos terminales en la raíz de la misma copia**. Deja cada proceso en ejecución; que una terminal no vuelva de inmediato al prompt es normal.

| Terminal | Windows | macOS/Linux |
|---|---|---|
| 1 · API | `npm.cmd run dev:api` | `npm run dev:api` |
| 2 · Frontend | `npm.cmd run dev:frontend` | `npm run dev:frontend` |

1. Abre `http://127.0.0.1:8787/api/health` en el navegador. Debes obtener `{"status":"ok"}`. Si usas una tercera terminal: `curl.exe -i http://127.0.0.1:8787/api/health` en Windows o `curl -i http://127.0.0.1:8787/api/health` en macOS/Linux. Espera HTTP `200`. **`/health` sin `/api` no es la ruta.**
2. Abre `http://127.0.0.1:5173` y comprueba que ves el chat de PartyQuest con su campo de mensaje. Revísalo en escritorio y en una ventana estrecha (aprox. 360 px). Si la terminal anuncia otro puerto, verifica que no esté abierta la aplicación de ayer antes de interpretar el resultado.
3. **Opcional, consume cuota:** solo si está autorizado usar tu clave, envía un mensaje sin datos personales. En las herramientas de desarrollo del navegador, pestaña *Red/Network*, busca `POST /api/chat`: en D1 el cuerpo de la solicitud contiene solo `message`. Al recargar la página los mensajes no deben reaparecer. Una respuesta de salud o una prueba con proveedor simulado no demuestra que Groq contestó. Si no envías nada, registra «Groq real: No evaluado».
4. Para detener la aplicación, presiona `Ctrl+C` en cada una de las dos terminales.

## 7. Guarda tu punto de partida y abre B1

Si no vas a usar Git, omite los dos párrafos de Git y anota «Commit omitido: sin Git» en tu registro. Si vas a usarlo, prepara el repositorio **antes** de iniciar la primera ficha.

Un ZIP no incluye el historial de Git. Dentro de la raíz extraída, ejecuta `git rev-parse --show-toplevel`. En una carpeta nueva fuera de otros repositorios es normal que diga que no es un repositorio: en ese caso ejecuta `git init` y vuelve a comprobar la raíz. **Si muestra una carpeta superior o tu proyecto anterior, detente** y extrae el ZIP fuera de ese repositorio.

Antes de preparar archivos para un commit, ejecuta `git check-ignore api/.env`. Debe imprimir `api/.env`. Si no imprime la ruta, **no hagas el commit**. Sigue [Punto de partida en el roadmap](roadmap.md#punto-de-partida) para revisar tu identidad y guardar el estado inicial. Antes de confirmar, revisa la lista con `git diff --cached --name-only`: no debe incluir `api/.env`, dependencias instaladas ni archivos de compilación. No necesitas crear un repositorio remoto ni hacer `push`.

Crea tu registro desde [la plantilla](progress-template.md) si aún no lo tienes. No edites la plantilla ni sobrescribas notas existentes:

**Windows — PowerShell:**
```powershell
New-Item -ItemType Directory -Force notes | Out-Null
if (-not (Test-Path notes\day-2-progress.md)) {
  Copy-Item docs\day-2\progress-template.md notes\day-2-progress.md
}
```

**macOS/Linux/WSL — Bash o Zsh:**
```bash
mkdir -p notes
if [ ! -e notes/day-2-progress.md ]; then
  cp docs/day-2/progress-template.md notes/day-2-progress.md
fi
```

En la fila **Entrada D1** indica «Paquete de inicio D2», versión o hash del ZIP si lo tienes, sistema operativo, commit local de partida y resultados reales de los pasos 3–6. Distingue lo aprobado, lo fallido y lo no evaluado. Si creaste un commit local, será distinto del commit de origen del paquete. Con la base comprobada, continúa con [B1.1, primera ficha del bloque 1](b1.md).

## Si algo no funciona

| Lo que ves | Qué hacer antes de reintentar |
|---|---|
| `package.json` no encontrado | Vuelve al paso 2. Suele faltar entrar en la carpeta creada al extraer el ZIP. |
| `npm` u `opencode` no reconocido | Revisa la preparación del equipo, abre una terminal nueva y repite el diagnóstico. |
| `npm ci` falla por red o por el lockfile | Comprueba la conexión y que estás en la raíz correcta con el `package-lock.json` original. No borres el lockfile para forzar una instalación. |
| Puerto ocupado o ves otra versión del chat | Detén con `Ctrl+C` la instancia que tú abriste antes. Si no identificas el proceso, pide ayuda; no cierres procesos ajenos. |
| Salud funciona pero enviar falla | La API local responde; eso no valida la clave, la cuota ni la red del proveedor. Revisa tu configuración en privado y reinicia la API si cambiaste `api/.env`. |
| Una prueba ya falla antes de B1.1 | Registra el comando, su código de salida y el primer error. No cambies una prueba de D1 para hacerla pasar. |

Si necesitas ayuda, comparte **sistema operativo, versión del paquete, paso, comando y error sin secretos**. Nunca adjuntes `.env` ni una captura donde se vea la clave.
