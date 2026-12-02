# Evidencia de lugares para D2·B2.4

Usa este archivo para reunir la evidencia de tus aportes **antes** del prompt 1 de [D2·B2.4](b2.md#d2b24--aportes-personales). Tú buscas y anotas; el agente lee tu archivo y prepara los borradores formales (`catalog-drafts/<id>/`) siguiendo la skill `partyquest-place-contribution`. El agente no navega por internet ni completa datos por ti.

## Cómo usarlo

1. Copia este archivo a `catalog-drafts/evidence.md` en la raíz de tu proyecto (crea la carpeta si no existe). No edites el original de `docs/day-2/`.

   **Windows — PowerShell:**
   ```powershell
   New-Item -ItemType Directory -Force catalog-drafts | Out-Null
   Copy-Item docs/day-2/place-evidence.md catalog-drafts/evidence.md
   ```

   **macOS/Linux/WSL — Bash o Zsh:**
   ```bash
   mkdir -p catalog-drafts
   cp docs/day-2/place-evidence.md catalog-drafts/evidence.md
   ```

2. Elige de **3 a 5 lugares públicos de Valladolid**. Antes de anotarlos, busca su nombre en `api/data/places.json`: si ya está, elige otro. El agente también revisará duplicados.
3. Para cada lugar, abre su **ficha de Google Maps** o su **página oficial** y copia una ficha vacía de la sección «Fichas para completar».
4. Anota **solo lo que muestra la fuente**. Si un dato no aparece, escribe `no aparece`. No lo estimes, no lo recuerdes y no lo tomes de otra página distinta de la que anotaste.
5. Guarda el archivo. En el prompt 1 de D2·B2.4 el agente lo leerá.

## Qué significa cada campo

| Campo | Qué anotar | Si no aparece |
| --- | --- | --- |
| Nombre | El nombre exacto como aparece en la fuente. | Obligatorio: sin nombre, no uses ese lugar. |
| Fuente | El enlace de la ficha de Google Maps o de la página oficial. | Obligatorio. |
| Fecha de consulta | El día en que la revisaste, en formato `AAAA-MM-DD`. | Obligatorio. |
| Dirección | Copiada literalmente de la fuente. | `no aparece` |
| Coordenadas | En Google Maps, haz clic derecho sobre el marcador del lugar y copia los dos números que aparecen arriba del menú (latitud, longitud). No uses el centro de la colonia ni de la zona. | `no aparece` |
| Zona | Una de: Centro histórico, Calzada de los Frailes y Sisal, Barrios del norte, Alrededores de Valladolid. Si no estás seguro, escribe `no sé` y el agente te preguntará. | `no sé` |
| Tipo de lugar | Una palabra o dos: cafetería, restaurante, parque, museo, cenote… | `no aparece` |
| ¿Sirve comida? | `sí`, `no` o `no aparece`. Un parque o una iglesia normalmente es `no`. | `no aparece` |
| Tipos de comida | Lo que muestra la fuente: mexicana, yucateca, café, postres… | `no aparece` |
| Gasto por persona | El rango que muestra la fuente, por ejemplo `$200–300 por persona`. Si muestra un solo valor, anótalo igual. | `no aparece` |
| Costo de entrada | Solo la tarifa por entrar (museo, cenote): `gratis`, el monto o `no aparece`. Lo que se consume en un restaurante **no** es costo de entrada. | `no aparece` |
| Horario | Los siete días, de lunes a domingo, como aparecen. Escribe `cerrado` para los días cerrados. Si falta algún día, el horario completo queda como `no aparece`. | `no aparece` |
| Teléfono, sitio web, correo | Copiados de la fuente. | `no aparece` |
| Descripción | Dos o tres frases con lo que muestra la fuente: ambiente, para qué se usa, qué ofrece. Sin opiniones propias. | `no aparece` |

## Ejemplo completo (FICTICIO)

> **Este ejemplo es inventado para mostrar el formato. El lugar, el enlace, las coordenadas y los datos no existen. No lo copies a tu evidencia.**

```text
### Lugar 1

Nombre: Café Ejemplo de Sisal
Fuente: https://example.com/cafe-ejemplo-sisal
Fecha de consulta: 2026-12-01
Dirección: Calle Ficticia 123, Sisal, Valladolid, Yuc.
Coordenadas: 20.6870000, -88.2080000
Zona: Calzada de los Frailes y Sisal
Tipo de lugar: cafetería
¿Sirve comida?: sí
Tipos de comida: café, postres
Gasto por persona: $100–200 por persona
Costo de entrada: no aparece
Horario: lunes a viernes 08:00–20:00; sábado 09:00–14:00; domingo cerrado
Teléfono: no aparece
Sitio web: https://example.com/cafe-ejemplo-sisal
Correo: no aparece
Descripción: Cafetería pequeña con mesas en el patio. La fuente menciona café de especialidad y postres caseros.
```

Fíjate en tres cosas del ejemplo:

- El teléfono y el correo dicen `no aparece`: no se buscaron en otra página ni se inventaron.
- El costo de entrada es `no aparece` porque una cafetería no cobra entrada; el gasto en comida va en «Gasto por persona».
- El horario incluye los siete días; «domingo cerrado» también es un dato.

## Fichas para completar

Copia una ficha por lugar (de 3 a 5). Borra las que no uses.

```text
### Lugar 1

Nombre:
Fuente:
Fecha de consulta:
Dirección:
Coordenadas:
Zona:
Tipo de lugar:
¿Sirve comida?:
Tipos de comida:
Gasto por persona:
Costo de entrada:
Horario:
Teléfono:
Sitio web:
Correo:
Descripción:
```

```text
### Lugar 2

Nombre:
Fuente:
Fecha de consulta:
Dirección:
Coordenadas:
Zona:
Tipo de lugar:
¿Sirve comida?:
Tipos de comida:
Gasto por persona:
Costo de entrada:
Horario:
Teléfono:
Sitio web:
Correo:
Descripción:
```

```text
### Lugar 3

Nombre:
Fuente:
Fecha de consulta:
Dirección:
Coordenadas:
Zona:
Tipo de lugar:
¿Sirve comida?:
Tipos de comida:
Gasto por persona:
Costo de entrada:
Horario:
Teléfono:
Sitio web:
Correo:
Descripción:
```

## Antes de enviar el prompt 1

- [ ] Tengo de 3 a 5 lugares, y ninguno está ya en `api/data/places.json`.
- [ ] Cada lugar tiene nombre, fuente y fecha de consulta.
- [ ] Todo lo que no vi en la fuente dice `no aparece` (o `no sé` en la zona).
- [ ] Borré el ejemplo ficticio y las fichas vacías que no usé.
- [ ] Guardé el archivo en `catalog-drafts/evidence.md`.

Recuerda: que el validador acepte un borrador no prueba que el dato sea verdadero ni que siga vigente. Solo comprueba la estructura.
