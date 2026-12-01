# Reglas del proyecto estudiante PartyQuest

Trabaja únicamente en la ficha que la persona estudiante autorice explícitamente. La autorización de una ficha no incluye las siguientes. Consulta el roadmap del día activo ([D1](docs/day-1/roadmap.md) o [D2](docs/day-2/roadmap.md)) y los contratos que enlaza la ficha. El [contrato API de D1](docs/api-contract.md) describe D1; no sustituye los contratos de D2.

## Antes y durante cada cambio

- Lee la fila completa del incremento activo, sus prerrequisitos y los contratos públicos vinculados.
- Antes de editar, explica resultado observable, criterios, rutas candidatas y plan de verificación; espera autorización explícita para ese ID.
- Implementa solo ese incremento. Si falta una decisión, detente y pregunta; no inventes el comportamiento ni cambies el contrato.
- Conserva cambios ajenos. No marques el roadmap por la persona estudiante ni empieces el siguiente ID. No edites `notes/`: es su registro personal de avance.
- Para cambios de comportamiento con pruebas deterministas, observa RED antes de GREEN. Prueba interfaces públicas y usa proveedores falsos; no uses claves reales.

## Arquitectura, UI y secretos

- Mantén frontend y API separados; solo el servidor comunica con Groq. La lógica central no depende de React, Hono ni SDK de proveedor.
- Antes de tocar UI, lee la referencia de interfaz del día. Reutiliza componentes, tokens e iconos; respeta `aria-label`, layout estable y movimiento reducido definidos por el contrato.
- La persona estudiante hace la revisión en navegador a unos 360 px y en escritorio, y realiza las llamadas reales a Groq que indique la ficha. El agente no las ejecuta ni pide permiso para hacerlas: las informa como pendientes cuando correspondan. Las pruebas simuladas no sustituyen esa evidencia.
- Las credenciales se leen solo en el servidor. Nunca las pongas en código, frontend, peticiones del navegador, fixtures, logs, capturas, respuestas ni documentación. `.env` local no es cifrado y debe estar ignorado; `.env.example` usa únicamente valores falsos.
- No agregues comportamiento futuro D2/D3 a D1. No instales software, accedas a cuentas, llames proveedores o despliegues sin autorización explícita.

## Punto de control local (D2)

- La autorización para implementar o verificar una ficha no incluye hacer commit ni push. Detente al entregar el informe de la ficha.
- Tras el cierre y la revisión, puedes crear un commit local únicamente con una autorización nueva, en un mensaje aparte, que indique ficha, rama, mensaje y rutas exactas. Sigue [Guardar un punto de control](docs/day-2/roadmap.md#guardar-un-punto-de-control). Si el alcance no está claro o hay cambios preparados ajenos, no modifiques el índice ni hagas el commit.
- Esa autorización no permite iniciar otra ficha, cambiar de rama, hacer push ni acceder a cuentas o credenciales remotas.

## Informe de cierre

Indica archivos, comandos exactos, códigos de salida, resultados y fallos; separa pruebas simuladas de conectividad real. Enumera pruebas no ejecutadas y evidencia aún pendiente. La persona estudiante decide el estado del roadmap tras revisar la evidencia. Detente antes del siguiente incremento.
