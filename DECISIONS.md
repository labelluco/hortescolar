# Decisiones técnicas

Una línea por decisión, la más reciente arriba: fecha — decisión — por qué.

- 2026-12-17 — Comentarios de cómo ha ido cada sesión de un itinerario (campo `comentario` de la sesión), visibles para quien ve el itinerario y en la ficha de la actividad (con sesión), y que no se copian con el itinerario — quien usa un itinerario compartido aprovecha la experiencia original; quien lo copia la adapta y escribe la suya. Se guardan en el itinerario y no en una colección aparte para no tocar las reglas ni dar más visibilidad de la que ya tiene el itinerario. Diseño auditado por Codex (sin cambios en permisos).

- 2026-11-22 — Se indexa solo el inicio (sin `noindex`, con canónica, descripción y `sitemap.xml`; `robots.txt` deja rastrear para que Google vea el `noindex` de las demás páginas) — que ERA se pueda encontrar sin abrir todavía las fichas, que se cargan con JavaScript desde Firestore y comparten URL con parámetro. Más adelante, quizá páginas estáticas de las actividades publicadas
- 2026-11-22 — Dominio propio era.labelluco.net (fichero `CNAME`; registro CNAME `era` → `labelluco.github.io` en Hostinger); GitHub redirige la dirección antigua. Firebase no necesita cambios: el acceso es con correo y contraseña (los dominios autorizados solo afectan a OAuth) y la clave de API no está restringida por dominio. Sigue sin indexar — la web cuelga de la marca de L'Abelluco y se enlaza desde su caso en labelluco.net; la indexación se decidirá aparte
- 2026-11-21 — Las actividades describen fases o momentos (con una orientación de sesiones), no sesiones; el reparto por días va en las notas del itinerario — las actividades son abiertas y sirven para edades, horarios y grupos distintos; cada docente decide cuántas sesiones y qué hace o deja fuera. Se aplica a las nuevas; las revisadas, cuando se revisen de nuevo.

- 2026-11-21 — Itinerarios: se comparten con todos o solo con algunas personas (lista de correos `compartidoCon`), y la nota de cada sesión admite párrafos — quien programa para otro docente le explica qué se hace cada día y lo comparte solo con él. Las personas se eligen de entre quien ha tocado alguna actividad o escribiendo su correo, porque no hay lista del profesorado en Firestore (las cuentas se crean en la consola).

- 2026-11-21 — Los revisores pueden subir recursos de hasta 6 MB (el resto, 700 KB), partidos en varios documentos de Firestore — los revisores necesitan subir PDF grandes; 6 MB porque Firestore no deja guardar más de 10 MB de una vez y el base64 ocupa un tercio más. Las reglas no miran el tamaño: el límite del profesorado lo pone la web.

- 2026-11-20 — Recursos para descargar en cada actividad (máx. 5, 700 KB cada uno), guardados como las imágenes en Firestore (colección `recursos`, un documento por fichero) — seguir en el plan Spark sin Storage; 700 KB es lo que cabe en un documento de 1 MB en base64. Si se queda corto, se puede partir cada fichero en varios documentos. Solo PDF, imágenes y documentos de oficina, con el tipo según la extensión — un HTML o SVG abierto desde la web podría ejecutar código con la sesión del profesorado.

- 2026-11-19 — Los itinerarios compartidos solo los ve el profesorado con sesión, nunca la web pública — no pasan revisión, llevan días y horarios de grupos concretos y pueden incluir actividades pendientes. Si algún día se quieren difundir, sería con un estado «publicado» aprobado por un revisor y sin fechas exactas.

- 2026-11-19 — Itinerarios (en pruebas, modo local): una etapa, un curso y una lista de sesiones con fecha y actividad; privados por defecto, compartibles (solo los edita quien los creó) y copiables a otro curso; sin revisión — cada docente programa lo suyo y puede aprovechar lo de los demás; solo combinan actividades ya revisadas.
- 2026-11-19 — Una actividad de varias sesiones se repite en el itinerario y se numera sola (1/3, 2/3…) — las sesiones no tienen por qué ser seguidas (el biodigestor necesita tiempo entre una y otra).

- 2026-11-14 — La web se llama ERA (Espacio de Recursos y Actividades), con «Huerto escolar» de subtítulo — un nombre corto y del campo (la era de trillar) que se pueda difundir; el subtítulo dice de qué va.
- 2026-11-14 — Cada actividad nueva cita sus principales fuentes en la última nota («Fuentes: …») — que se pueda comprobar y ampliar lo que dice.
- 2026-11-14 — Aspecto de la web de L'Abelluco: paleta de su `nucli.css` (verde pino, fondo de piedra caliza, ocre en los enlaces), barra clara con la abeja, títulos en negrita y botones redondeados — que se reconozca como un proyecto de L'Abelluco. Los colores de las categorías no cambian (son aptos para daltonismo).
- 2026-11-14 — Código AGPL-3.0 y actividades CC BY-SA 4.0; pie con el logo de L'Abelluco y forma de citar en la ficha — libre, pero que las versiones modificadas sigan siendo libres y citen el origen (difusión de L'Abelluco).
- 2026-11-14 — `sw.js` devuelve los ficheros con `Cache-Control: no-cache` — con F5 Chrome reutilizaba módulos viejos de la memoria de la pestaña sin pasar por el service worker (con Ctrl+Mayús+R sí salían los nuevos).
- 2026-11-14 — Nueva categoría «Lengua y tradición» (`lengua`, marrón) — para actividades de lengua y saberes populares, como el refranero del huerto.
- 2026-11-13 — Service worker (`sw.js`) que hace revalidar siempre los ficheros de la web — GitHub Pages deja 10 min de caché y el navegador mezclaba versiones después de publicar (la ficha se quedaba en «Cargando…»).
- 2026-11-13 — Las direcciones web de los textos de la ficha se muestran como enlaces (`textoConEnlaces`) — para poder enlazar guías de referencia.
- 2026-11-13 — No se reproducen fotos de guías de terceros; se enlazan y se ponen fotos propias — no tienen licencia que lo permita.
- 2026-11-13 — Revisión por roles: revisores en `config/roles` (Firestore); el resto deja las actividades pendientes; correos solo con sesión — control de calidad y privacidad; lo imponen las reglas de Firestore.
- 2026-11-13 — Inicio con ayuda en `index.html` y tabla en `actividades.html` — explicar el uso sin saturar la tabla.
- 2026-11-12 — Una categoría principal por actividad, con color (paleta apta para daltonismo) — el color identifica la fila; con varias se mezclarían.
- 2026-11-12 — Época por estaciones, no por meses; el momento exacto va en la nota — más fácil de rellenar.
- 2026-11-10 — Saberes básicos literales del currículo de Aragón, por etapa/ciclo, con área y bloque delante — fidelidad al currículo y búsqueda por área.
- 2026-11-10 — Imágenes reducidas en el navegador y guardadas en Firestore (sin Storage) — mantener el plan gratuito Spark sin tarjeta.
