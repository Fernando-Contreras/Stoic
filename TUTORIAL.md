# Mapa del tutorial de Stoic

Para que Juan y Claude hablen de lo mismo: qué parte es, cuándo sale, qué dice y cómo avanza.
Los textos son los de español (los de inglés viven junto a ellos en `index.html`, `T.en` / `T.es`).
Tocar 🏛️ Stoic abre las reglas; ahí están modo claro/oscuro, idioma y 🎓. El 🎓 abre la lista de partes (✅ vista / ⚪ pendiente) y deja repetir cada una.

**Cómo avanza un paso:** `Siguiente` = botón Siguiente · `hacer` = lo avanza una acción real (se prende el resaltado) ·
`tocar` = hay que presionar justo lo resaltado · `formulario` = vive dentro del formulario de nueva tarea (Atrás recorre solo esos pasos).

**Reglas que conviene recordar**
- Un tour de una sola burbuja no trae Pausar, y la última burbuja de cualquier tour dice «Entendido».
- La bienvenida (`hi`) no trae Pausar (aún no empieza nada; Saltar sí se queda). La última burbuja de la parte 1 (`next1`) no trae Pausar ni Saltar: solo ← Atrás y ¡Listo!.
- Pestañas: Plan · Puntaje · Estadísticas · Diario. El calendario del mes, la nota de cada día y Editar Historial viven en Diario.
- Parte 1 se lanza sola con una cuenta nueva o invitado. Al terminar (o al saltarla) queda todo abierto y se prenden los tours.
- Los tours salen la primera vez que se toca cada lugar. Saltar un tour lo cuenta como visto. Se pueden apagar desde el 🎓 (dentro de 🏛️ Stoic).
- La primera tarea (💧💧💧 / nota «Tomar un vaso de agua») se repite **cada día**: al detener su ⏱ se marca hecha y vuelve mañana, así el día pasa a 🟡 de verdad. (Antes era cada 8 h y el día seguía en rojo aunque la burbuja dijera amarillo.) Por eso `colour` usa su texto alterno y `tick`/`half` se saltan.
- El tutorial cuenta una tarea como hecha con la misma regla que el color del día (`plannerTodayStats`): marcada hoy y sin otra vuelta pendiente hoy.
- Cada burbuja trae una barrita de avance debajo del título: se ve cuánto falta sin leer números.
- La parte 1 ya no enseña los botones de vista ni pide desmarcar la 🏁: lo primero es el tour «Tu lista»; para metas, el tour de Metas crea su propio paso 🏁 si no hay uno abierto (`tutHasStep`).
- En celular la barra de pestañas va pegada abajo: lo que el tutorial señala nunca se queda debajo de ella (si no, el dedo cae en otra pestaña). En `doIt`/`stopIt` la burbuja se pone arriba de la tarea para que se vea su nombre (`clear: tutTaskRow`).
- Las partes 2 y 3 largas siguen en el código (`TUT_STAGES[2]`, `[3]`) solo como fuente de los pasos de los tours.

## Parte 1 · Lo esencial (20 pasos; antes 27)

| Paso | Cómo avanza | Texto |
|---|---|---|
| `hi` | Siguiente | Te damos la bienvenida a Stoic 🏛️ ⏎ Tu día = una lista de tareas y un color. ⏎ Lo esencial toma 2 minutos. *(sale sobre Plan, arriba)* |
| `plus` | hacer | Hagamos tu lista. Toca ＋. |
| `type` | formulario | Te dejé un ejemplo: 💧💧💧 = tomar un vaso de agua. ⏎ Con emojis, tus tareas se leen de un vistazo. |
| `time` | formulario | Te sugerí una hora. Cámbiala si quieres. |
| `rep` | formulario | Se repite cada día: mañana vuelve sola. |
| `addIt` | formulario | Toca «Agregar». |
| `doIt` | hacer | Ahora hazla de verdad: toca ⏱, hazla y regresa. |
| `stopIt` | hacer | Toca ⏹. Tu tiempo se guarda y la tarea queda hecha ✅. |
| `plus2` | hacer | Ahora lo más importante de hoy. Toca ＋. |
| `flag` | formulario | Toca el tag 🏁🏆🏁: así esta es tu Meta del día. *(señala el chip del tag; ya no hay casilla)* |
| `type2` | formulario | Otro ejemplo: 🏃🏃🏃 (nota: «Salir a correr»). |
| `time2` | formulario | Te la puse más tarde. Cámbiala si quieres. |
| `addIt2` | formulario | Toca «Agregar». |
| `flagged` | Siguiente | Aquí salen tus metas grandes (semana, trimestre, año). ⏎ Tu 🏁 aún no tiene, por eso el ⚠️. La creas después. |
| `colour` | Siguiente | Este es tu día. Rojo = nada hecho. ⏎ La meta: salir del rojo. *(alt con 1 hecha: Mitad hecha: amarillo 🟡 y se prende la vela 🕯️. ⏎ Cada día sin rojo suma a tu racha.)* |
| `tick` | hacer | Marca esta tarea como hecha. *(se salta si el ⏱ ya la marcó)* |
| `half` | Siguiente | (mismo texto que el alt de `colour`; se salta si ya salió) |
| `tick2` | hacer | Ahora marca tu 🏁. |
| `end` | Siguiente | Todo hecho: 🟣 100% 🎉 ⏎ Tu color = cuánto terminas: ⏎ 🔴 menos de 50% · 🟡 50% · 🟢 85% · 🟣 100% ⏎ Mejor color, más puntos. El rojo resta un poco. |
| `prefs` | Siguiente | Toca 🏛️ Stoic para ver las reglas, modo claro, idioma y repetir este 🎓 tutorial. |
| `next1` | Siguiente | ¡Listo! Ya sabes lo esencial ✅ ⏎ Todo Stoic está abierto. Cuando toques algo nuevo, te lo explico en corto. |
## Tours

| Tour | Se dispara | Pasos (ids) |
|---|---|---|
| Puntaje `score` | Al abrir Puntaje | points, streak, sleep, work, rewards, rewards2, rewGear, rewIn |
| Pomodoro `pomo` | Al tocar algo dentro de la tarjeta del Pomodoro | pomoNote |
| Cronómetro `sw` | Al tocar algo dentro de la tarjeta del Cronómetro | swGo, swStop, swAdd, swPick |
| Vacación `vac` | Al tocar el botón 🏖️ del Puntaje (abre un pop-up) | vacNote: «Vacación: pagas puntos y el día sube un color (nunca rojo). Tus rachas se pausan… Una semana cuesta lo que ahorraste en 30 días.» (un solo paso) |
| Estadísticas `stats` | Al abrir Estadísticas | balance, stats, tlCard, tlRow, tlEntry, statsIn |
| Metas `goals` | Al abrir tus Metas (goalBack: «Toca un cuadrito para volver a tus metas.») | goalAdd, goalGo, stepPlus, stepType, stepGo, goalBack, goalLink, goalPick, goalDone, goalHow |
| Diario `diary` | Al abrir la pestaña Diario | month, diary, dTitle, dTpl, dSaved, dHist, dHistIn |
| Tu semana `week` | Al abrir 📊 Tu semana | weekIn |
| Tu lista `list` | Al tocar los botones de la lista (Este día/Todos, ☰▦✜, orden, horas) | listNote: «Estos botones solo cambian cómo ves tu lista… Tus puntos no cambian.» (un solo paso, botón Entendido) |
| Cuadrantes `quad` | Al elegir ✜ cuadrantes | quadIn, quadPlus, fQuad, quadAdd, quadEnd (crea una tarea nueva con cuadrante) |
| Formulario completo `form` | Al abrir ＋ después de la parte 1 | fNlp, fNlpGo, fTags (qué es 🏁🏆🏁, 🌞🌻 y 💼🧑‍💼), fQuad (qué es cada tag de cuadrante: hazla ya / agéndala / delégala / suéltala), fRep, fMorn (señala el tag 🌞🌻), fAdd |
| Calendario del día `cal` | Al abrir 📅 | dayIn, dayMove, dayOff, dayOrder, dayDone |
| Etiquetas `tags` | Al tocar una etiqueta | tagsNote |
| Elegir varias `select` | Al activar ☑ | selIn |

Los textos de cada paso salen de las claves `tut2-*`, `tut3-*`, `tour-*` en `index.html`.

## Tags especiales (desde 2026-12-11)
- 🏁🏆🏁 Meta del día · 🌞🌻 Rutina de la mañana · 💼🧑‍💼 Trabajo · 🚨1️⃣ 👑2️⃣ 🤖3️⃣ 🤏🏼4️⃣ cuadrantes.
- El tag es la marca: en los formularios ya no hay casillas 🏁 ni 🌅, ni cajita de cuadrante. Todo se elige con su tag, y solo cabe un cuadrante (el segundo reemplaza al primero).
- En compu, al pasar el mouse sobre un tag especial sale qué significa.
- Siempre salen primero, con 🔒: no se pueden renombrar ni borrar.
- Por dentro siguen `flagged`, `morning` y `priority`, que se calculan del tag (`syncSpecial`). Las tareas viejas recibieron su tag solas (`reconcileSpecialTags`), sin perder nada.
- Los tags se ven desde la etapa 1, porque la parte 1 enseña la meta del día con su tag.

## Reglas (pop-up de 🏛️ Stoic)
- El color paga con una racha por nivel (`colorTier`): 🟡 días sin rojo · 🟢 verde o más · 🟣 solo morado · 🔴 rojos seguidos. Base: 🟣 +100 · 🟢 +40 · 🟡 +10 · 🔴 −10, por la raíz de su racha.
- Las recompensas suben ×1…×7 en 7 días y después siguen con raíz (`capPenStreak`): 28 días ×14 · 100 días ×26.
- 🏖️ Vacación (`vacBuy`; botón 🏖️ en la tarjeta de Puntaje abre un pop-up con hoy y 3 días atrás; en Editar historial, cualquier día pasado): un día pagado no es rojo ni "sin registrar"; las rachas buenas se pausan (no rompen ni suben); las recompensas de ese día se cobran normal. Precio del primer día = lo que ahorraste en 30 días ÷ 17.5 (mínimo, un día bueno); cada día seguido +50%. Se compra con lo ahorrado en esos 30 días, no con el total. Solo se compra si tienes los puntos (total ≥ precio). Un día viejo suma lo que su racha te devolvería. Se puede quitar. No se compra por adelantado (decisión de Juan: el precio cambiaría con su disciplina).
- Viven en `renderRules` en `index.html`. Cada cambio de puntos, restas, pomodoro o balanza se actualiza ahí: corto, simple y para dummies.

## Pendiente / por revisar juntos
- Probar todo en celular (burbuja, ventanas, scroll).
- Quién decide qué tour sale primero si dos coinciden (hoy: el orden de la tabla).
- El tour de Cuadrantes siempre crea una tarea nueva; no pide editar una existente.
- Prueba desde la nube (sin la PC de Juan) hecha el 2026-12-09: la app cargó sin errores y este cambio se subió desde la nube.

- 💼 Trabajo automático: el tag de arranque `💼🧑‍💼` marca tareas de trabajo. El tiempo cronometrado en ellas (`timeLog`, `workAutoMin`) se suma solo al Trabajo del día; a mano se pueden agregar varias entradas (`work.ents`, cada una con ✕). `workDuration` = entradas + cronómetro. Solo el día de hoy se recalcula solo; los días cerrados quedan como se guardaron. Tutorial de Puntaje (`tut2-work`), reglas y hint del tag actualizados.
