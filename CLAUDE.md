# Stoic — instrucciones para Claude

Juan no es programador. Háblale en español sencillo, frases cortas.
Este archivo lo lee cualquier sesión de Claude: en su PC o en la nube.

## Qué es
- Stoic es un rastreador de hábitos en un solo archivo: `index.html`.
- Se publica con GitHub Pages desde la rama `main` de este repo.
- **El repo es público.** Nunca subas datos personales, diario, tokens, contraseñas ni respaldos (ver `.gitignore`).

## Memoria compartida
- Lee `NOTAS-CLAUDE.md` al empezar, si existe. Es la memoria del proyecto que viaja con el repo,
  para que las sesiones en la nube sepan lo mismo que las de la PC.
- Cuando aprendas algo que valga la pena recordar sobre Stoic, anótalo también en `NOTAS-CLAUDE.md`
  (no solo en la memoria local de la PC). Nada privado: el repo es público.
- Plan y estado del tutorial: `TUTORIAL.md`.

## Varias sesiones editan `index.html` a la vez
Antes de empezar y antes de subir:
1. `git fetch origin main` y ponte encima: `git rebase origin/main` (o `git pull --rebase origin main`).
2. Si hay conflicto, resuélvelo conservando el trabajo de las dos partes. Si no estás seguro, pregunta.
3. Sube con `git push origin main`. Si te rechaza porque alguien subió antes: repite el paso 1 y vuelve a subir.
- **Nunca** `git push --force`. Nunca borres ramas ni archivos ajenos a tu cambio.
- Haz cambios pequeños y súbelos pronto: menos choques con otras sesiones.
- Autor de cada commit: `Fernando-Contreras <114432251+Fernando-Contreras@users.noreply.github.com>` (el correo anónimo de GitHub).
  Nunca un correo real de Juan, ni el personal ni el del trabajo: los commits de un repo público se ven.
  Si hace falta: `git config user.name Fernando-Contreras` y `git config user.email 114432251+Fernando-Contreras@users.noreply.github.com`.
- Nunca escribas un correo en el código. Para reconocer la cuenta de Juan (panel de debug), `index.html` guarda una huella
  (`DEBUG_EMAIL_HASHES`, `emailHash`), no el correo.
- Si en la nube no te dejan subir a `main`, sube una rama y dile a Juan.

## Probar antes de subir (obligatorio si tocaste `index.html`)
1. Revisión de sintaxis:
   ```
   node -e "const s=require('fs').readFileSync('index.html','utf8');const re=/<script>([\s\S]*?)<\/script>/g;let m;while(m=re.exec(s)){new (require('vm').Script)(m[1]);}console.log('syntax ok')"
   ```
2. Sírvelo: `python3 -m http.server 8765` y ábrelo en un navegador (en la nube hay Playwright + Chromium).
3. Usa modo invitado: localStorage `st_guest=1` y `st_lang=es`. **Nunca** inicies sesión en cuentas reales ni escribas credenciales.
4. Debe cargar sin errores en la consola. Si algo falla, no subas.
