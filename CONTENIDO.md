# CONTENIDO — Jaime393/miu-colmena

Qué dice cada archivo, leído entero (13 archivos, 2.435 bytes, 37 líneas). Solo SÉ, con fuente.

Fuente: `~/workspace/mineria/miu-colmena/MINERIA.md` §1.4 (lectura de texto con `get_file_contents`).

- **README.md** (110 bytes, 2 líneas): "# miu-colmena" y "MIU Ecosistema - miu-colmena - DOI 10.5281/zenodo.20547558 - Φ_Red $107M - cada nodo es un ojo".
- **AUTO.md** (12 bytes, 1 línea): "# MIU 16/16".
- **BIBLIA_DEVORADOR.md** (47 bytes, 1 línea): "# Biblia DEVORADOR 66 libros - MIU 16/16 nodos".
- **FUNDING.yml** (107 bytes, 4 líneas): `github: [Jaime393]`, `open_collective: miu-ecosistema`, `custom: https://www.buymeacoffee.com/miu`, y el comentario "# $1M -> $107M".
- **_config.yml** (45 bytes, 2 líneas): `theme: jekyll-theme-minimal` y `title: MIU 16/16`.
- **index.html** (591 bytes, 1 línea): se titula "MIU Ecosistema 16/16 - DOI 10.5281/zenodo.20547558", enlaza `manifest.json` y `assets/css/micelio.css`, muestra "🌱 MIU 16/16 nodos vivos - Φ_Red $107M", "16 repos global mind 16/16 - 5 repos 201 CREATE fix 404 - autorización TOTAL x10000", "DOI 10.5281/zenodo.20547558 - Cerro Colorado Arequipa 2335m" y una tarjeta "Global Mind 16/16 / Cada nodo es un ojo", y carga `assets/js/core.js`.
- **manifest.json** (133 bytes, 1 línea): declara `name` "MIU 16/16", `short_name` "MIU16", `start_url` "/", `display` "standalone", `background_color` "#0a0a0b" y `theme_color` "#a3ff12".
- **sw.js** (156 bytes, 1 línea): un service worker que en `install` llama `skipWaiting` y en `fetch` responde con `fetch(e.request)` o, si falla, con `caches.match(e.request)`. No declara lista de caché ni versión de caché.
- **worker.js** (409 bytes, 1 línea): un `export default { async fetch(req){ ... } }` que en la ruta `/miu/global` responde un JSON con los campos `global_mind: true`, `repo: 'miu-colmena'`, `fix_404: true`, `autorizacion: 'TOTAL x10000 v29 fix 404'`, `phi: '$107M'` y un campo `drive` con un identificador (valor no reproducido), y en cualquier otra ruta responde el texto `global mind miu-colmena - MIU v29 fix 404 - 11->16 repos`. Los valores de ese JSON son texto literal del archivo, no métricas verificadas.
- **.nojekyll** (0 bytes, 0 líneas): archivo vacío.
- **.github/workflows/miu-auto-deploy.yml** (506 bytes, 21 líneas): ver `WORKFLOW.md`.
- **assets/css/micelio.css** (172 bytes, 1 línea): declara `:root` con `--bg: #0a0a0b` y `--lime: #a3ff12`, `body` con fondo `var(--bg)` y color blanco, y `.glass` con `backdrop-filter: blur(12px)`, fondo `rgba(255,255,255,0.05)`, `border-radius: 16px` y `padding: 16px`.
- **assets/js/core.js** (147 bytes, 1 línea): define `class MIU_Micelio extends EventTarget` con `sembrarNodo({rho})` que devuelve `{rho: Math.max(rho, 0.001)}` y `renderMicelioCanvas(c)` con el cuerpo vacío, y asigna la clase a `window.MIU_Micelio`.

El identificador del campo `drive` en `worker.js` es el mismo texto que aparece en el `worker.js` de `campo-de-frecuencias`, `latido-sonoro` y `miu-portable` (verificado por comparación de huellas SHA256 del valor extraído, sin reproducir el valor; huella `b3a56d7a…` en los 4).
