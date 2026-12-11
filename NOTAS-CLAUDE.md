# Notas de Claude sobre Stoic (memoria compartida)

Este archivo es la memoria del proyecto que viaja con el repo.
Lo leen las sesiones de la PC y de la nube. **El repo es público: nada privado aquí.**

## Pendiente
- (nada por ahora)

## Notas
- 2026-12-09: probado que desde la nube se puede descargar, probar (modo invitado) y subir a `main`.
  Lo único que la nube no ve es la memoria local de la PC; por eso existe este archivo.

- 2026-12-09: se reescribió el historial una sola vez, con permiso de Juan, para quitar su correo de los commits viejos. El contenido de cada commit quedó idéntico. Si tienes una copia vieja del repo, vuelve a bajarla (`git fetch` + `git reset --hard origin/main`, solo si no tienes cambios tuyos sin subir). La regla de nunca forzar la subida sigue en pie.

### Cómo trabajar con Juan
- Aplica los cambios directo, sin pedir permiso, pero demuestra que no rompiste nada (prueba antes de subir).
- Haz commit y push sin preguntar, después de revisar qué entra.
- Nunca borres datos de Juan. En localStorage solo toca claves que empiezan con `st_`: en el mismo dominio viven otras apps (`tdg-`, `rose_`, `sb-`), y esas no se tocan.

### Textos de la app
- Todo texto debe entenderse a la primera lectura. Usa frases cortas y palabras de diario, y da el número directo. No expliques cómo se calcula.
- Cada texto vive dos veces en `index.html`: inglés primero (`T.en`), español después (`T.es`). Cambia los dos.
- Cada cambio que toque puntos, restas, pomodoro, balanza o dónde está un botón actualiza, en el mismo commit:
  - las reglas (`renderRules`, el pop-up de 🏛️ Stoic), en viñetas de una línea, ES y EN a la par;
  - el tutorial;
  - `TUTORIAL.md`.

### Editar `index.html` sin romperlo
- En Windows, nunca uses `Get-Content`/`Set-Content` ni `-replace` sobre el archivo: rompen todos los acentos. Usa un editor, o Node, con UTF-8. El archivo usa saltos de línea CRLF.
- Antes de `git add`, mira `git diff --stat` y `git diff`. Si hay líneas que no escribiste, son de otra sesión: no las subas a ciegas.
- Después de subir, revisa lo que quedó en el commit (`git show HEAD:index.html`), no tu copia: el push *es* la publicación.
- Mensaje de commit: sin BOM al inicio (si no, el título sale con un carácter invisible).

### Reglas de diseño que no se rompen
- **Racha vs. precio.** Un descuento (por pomodoros o por un día de buen color) solo cambia lo que *cuesta* un mal día. Nunca cambia si la racha avanza.
  - La racha avanza o no según `dayHasReward()`, con el piso fijo `FREE_MINS_BASE`.
  - El precio sale de `minsMult()` / `freeMinsFor(pomodoros)`.
  - Ya hubo un bug por mezclar las dos cosas.
- **Pomodoro.** Al iniciar el ⏱ de una tarea también arranca un pomodoro, y ese pomodoro sigue corriendo cuando la tarea se detiene. Es a propósito: Juan lo confirmó.
- **La semana va de lunes a domingo** (`periodBounds`).
- **Tags especiales** (desde 2026-12-11): 🏁🏆🏁 (meta del día), 🌞🌻 (mañana), 💼🧑‍💼 (trabajo) y 🚨1️⃣ 👑2️⃣ 🤖3️⃣ 🤏🏼4️⃣ (cuadrantes).
  - El tag es la marca. `flagged`, `morning` y `priority` se derivan del tag en un solo lugar: `syncSpecial`, que se llama desde `addReminder` y `updateReminder`.
  - `reconcileSpecialTags` corre en cada `render`, después del pull. Solo **agrega**: una marca sin su tag gana el tag, y un tag sin su marca prende la marca. Así nada se pierde, ni con aparatos que tengan la versión vieja.
  - Las subtareas no heredan los especiales, salvo 💼.
  - Si escribes código nuevo que cambie esas marcas, hazlo con `updateReminder`, nunca directo.

### Puntos: recompensas y comodín (2026-12-11)
- Las rachas de recompensa suben ×1…×7 hasta el día 7 y después con raíz, sin tope (`capPenStreak`).
- **Vacación 🏖️** (`vacBuy`, `vacPrice`, `vacUndo`; botón 🏖️ en Puntaje abre un pop-up; también en Editar historial): un día pagado no es rojo ni "sin registrar".
  - Las rachas buenas se pausan: se saltan ese día (no rompen ni suben). Las recompensas de ese día se cobran normal.
  - Precio del primer día = `max(día bueno, ahorro de 30 días ÷ 17.5)`; cada día seguido +50%. El precio base sale del ahorro de 30 días contando desde HOY. **Solo se compra si el total de días cerrados (`vacTotal`) ≥ precio** (como dinero; los últimos 30 días no sirven para pagar porque el costo se anota en un día viejo y nunca les resta). **Precio = base + `vacRescue(k)`**: lo que las rachas rescatadas devuelven al recalcular desde ese día (así rescatar una racha de 90 días ya no es negocio). Hoy y ayer casi no suben. El día sube un color (`CALC.status(pct,flag,vac)`, se guarda `vacFrom` para deshacer); en el color no se cobra bono.
  - En el pop-up: hoy y 3 días atrás. En Editar historial: cualquier día pasado. No se compra por adelantado (Juan lo decidió: el precio cambiaría con su disciplina). Se puede quitar (un día sin registrar vuelve a ser −1,000).
  - Guarda `vac` y `vacCost` en el día; el costo se queda como se pagó.
  - Toda racha nueva que se agregue debe saltarse los días con `vac` (ver `streakAtDay(..., skipVac)` y las funciones de `CALC.streaks`).

### Sincronización (desde el commit bceccfa)
- Ya no gana el último que guardó: se junta cosa por cosa, con merge de 3 vías.
- `st_sync_base` guarda huellas de lo que tenía la nube la última vez que los dos aparatos estuvieron de acuerdo.
  - Lo que cambió de un lado entra.
  - Lo que se borró de un lado y no se tocó del otro sigue borrado.
  - Lo que cambió en ambos lados: gana la edición más reciente.
- La escritura es un PATCH condicionado a `saved_at`.
- `st_sync_base` nunca va en `BACKUP_KEYS` y nunca se copia entre aparatos.
- Los arreglos necesitan `id` para juntarse elemento por elemento.
- Un día nuevo empieza con `_ts:0`.
- Para probar se usa un Supabase falso en Node, con dos pestañas (`localhost` y `127.0.0.1` = dos aparatos). Nunca contra la cuenta real.

### Tutorial
- El mapa completo (pasos, textos, cuándo sale cada tour) está en `TUTORIAL.md`. Actualízalo con cada cambio.
- **Parte 1 «Lo esencial».** Se lanza sola en una cuenta nueva o en modo invitado. Al terminarla se desbloquea todo.
- **Mini tours.** Lo demás se explica la primera vez que se toca cada lugar.
- Reglas de Juan:
  - Una sola cosa iluminada: siempre lo siguiente que hay que tocar.
  - Lo que el tutorial pide hacer avanza solo al hacerlo.
  - Lo que se enseña se debe poder tocar.
  - Claro, simple y conciso.
- Una tarea cuenta como hecha con la misma regla que el color del día (`plannerTodayStats`).
- Para probar como cuenta avanzada: `localStorage.st_dbg_stage='99'`.
- Para saltar el tutorial en pruebas: `tutStop()`.
- Cada miércoles en la noche una tarea programada hace una mejora enfocada al tutorial.

### Ver la app en celular
- En vertical, nada debe encimarse.
- Pruébala en 320, 360, 375, 390 y 430 de ancho:
  - las 4 pestañas;
  - las vistas ☰ ▦ ✜;
  - las ventanas.
- Las burbujas flotantes (cronómetro y pomodoro) dan espacio extra al final de la página.

### Trabajo automático (2026-12-11)
- Tag de arranque `💼🧑‍💼` (`WORK_STARTER`). `isWorkTask(rid)` (también por el padre) y `workAutoMin(día)` suman el `timeLog` de esas tareas.
- `STATE.today.work = {workDuration, ents:[{id,min,at}], auto}`; `syncPlannerToToday` deja `workDuration = suma(ents) + auto`. Lo viejo (un solo número) pasa a ser la primera entrada.
- La tarjeta de Trabajo AGREGA (antes sobrescribía) y cada entrada se quita con ✕. Editar Historial de días cerrados sigue usando un solo total.
- Limitación: si se edita el cronómetro de un día ya cerrado, su Trabajo no se recalcula.
