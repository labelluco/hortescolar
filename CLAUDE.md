@AGENTS.md

# ERA · Huerto escolar — Actividades para el profesorado

La web se llama **ERA** (Espacio de Recursos y Actividades), con «Huerto escolar» como subtítulo: así sale en la barra, en los títulos de las páginas (`… · ERA`), en el pie y en la cita de la ficha.

Web para que el profesorado del colegio (unas 6 personas) organice actividades del huerto escolar buscándolas en una tabla. Unas 100 actividades como mucho, cada una con hasta 10 imágenes.

## Normas del proyecto

- **Idioma:** código e interfaz en **castellano** (clases, métodos, variables, comentarios, textos).
- **Tecnología:** HTML + CSS + JavaScript puro (módulos ES). Sin frameworks, sin bundler, sin npm.
- **Estilo:** código sencillo y legible, hecho "a mano". Cada clase en su fichero, con comentario de cabecera.
- **Publicación:** GitHub Pages (https://era.labelluco.net/). **Solo se indexa el inicio** (`index.html`, con `sitemap.xml`); las demás páginas llevan `<meta name="robots" content="noindex, nofollow">`.
- **Memoria caché:** `sw.js` (service worker, registrado por `js/registrarServiceWorker.js` en cada página) hace que el navegador pregunte siempre si hay versión nueva de los ficheros de la web, para que tras publicar no mezcle ficheros nuevos y viejos. Además, devuelve los ficheros (salvo las páginas HTML) con `Cache-Control: no-cache`, porque al recargar con F5 Chrome reutilizaba los módulos de la memoria de la pestaña sin pasar por él. Cada página nueva lleva `<script src="js/registrarServiceWorker.js" defer></script>`.
- **Aspecto:** paleta de la web de L'Abelluco (variables al principio de `css/estilos.css`), barra clara con la abeja (`img/abella.svg`, también icono de la pestaña) y botones redondeados.
- **Pie de página** igual en todas las páginas (`<footer class="pie">`, copiar de otra): logo de L'Abelluco (`img/abelluco.svg`), licencias y enlace a la presentación del proyecto (`documentos/ERA-presentacion.pdf`, exportada de la presentación de Slides).
- **Licencias:** código AGPL-3.0 (`LICENSE`); actividades, textos y fotos CC BY-SA 4.0 (`LICENCIA-CONTENIDOS.md`). La ficha dice cómo citar la actividad; el formulario de edición avisa de la licencia. Los saberes básicos (textos normativos) quedan fuera.
- **Ejecutar en local:** servidor estático (`python -m http.server 8000`), ver `LEEME.md`.

## Datos

- `ALMACEN` en `js/datos/configuracion.js`: `'firebase'` (Firestore del proyecto `huerto-escolar-66b3d`, `europe-southwest1`, plan Spark) o `'local'` (lee `datos/*.json`, usuario `admin`/`admin`, cambios en `sessionStorage`).
- `BaseDatos` es la única puerta al almacenamiento: `leerColeccion`, `leerDocumento`, `aplicarCambios` (lote de guardar/borrar, todo o nada), `nuevoId`, `direccionImagen`.
- **Etapas:** `ETAPAS` en `js/modelo/Actividad.js` (Infantil y los tres ciclos de Primaria). Cada actividad tiene `etapas[]` con `{ etapa, saberes[], adaptacion }`. Los saberes básicos se copian **literalmente** del currículo de Aragón, precedidos del área y el bloque: «Ciencias de la Naturaleza (A.2): …». Infantil: Orden ECD/853/2022 (BOA 17/06/2022). Primaria: anexos de la Orden ECD/1112/2022 en educa.aragon.es (en Aragón, Conocimiento del Medio está dividido en Ciencias de la Naturaleza y Ciencias Sociales).
- **Categorías:** una principal por actividad (`categoria`, id de `js/modelo/categorias.js`); color en la variable `--cat-{id}` de `css/estilos.css` (paleta apta para daltonismo; el color va siempre con el nombre). Franja de color en la fila, etiqueta bajo el título y leyenda que filtra en la tabla. Se añaden categorías a medida que llegan actividades.
- **Época:** `estaciones[]` (Otoño, Invierno, Primavera, Verano, en orden de curso) en que se puede hacer (`js/modelo/estaciones.js`, `js/interfaz/estacionesHtml.js`). El momento exacto va en la nota `epoca` o en el desarrollo. Los documentos antiguos con `meses[]` se convierten al leerlos.
- **Tabla de actividades:** columna «Áreas / Saberes básicos» con solo las áreas (`js/modelo/saber.js` separa «Área (bloque): texto»); con búsqueda, debajo los saberes que coinciden, cada uno con su etapa o ciclo (en Aragón los saberes van por ciclo, no por curso). Columna y filtro de época.
- **Borradores de actividades** en `propuestas/*.json` (mismo formato que la colección, con `id`); se suben con `importar.html`. La última nota cita las principales fuentes consultadas («Fuentes: …», con enlaces si los hay; también las orales, como el profesorado o la gente mayor del pueblo). Una nota anterior dice con qué otras actividades se puede combinar, con su título entre comillas («…»), y al añadir una actividad se enlaza también desde las relacionadas.
- **Fases, no sesiones:** en las actividades nuevas, el desarrollo se ordena en fases o momentos numerados («1. En clase: preguntas e hipótesis. 2. Montaje. 3. Observaciones…»), con una orientación de cuántas sesiones suele ocupar, pero sin repartirlo por sesiones: cada docente las agrupa en las sesiones de su itinerario, y la nota de cada sesión dice brevemente qué se hace ese día («Fase 2: montaje; grupos de cuatro»). Las actividades ya revisadas se adaptan cuando se vuelvan a revisar.
- Colecciones: `actividades` (campos en `js/modelo/Actividad.js`) e `imagenes` (`{ actividadId, datos }`, imagen reducida a 1280 px como data URL, < 1 MB) y `recursos` (`{ actividadId, datos, subidaPor }`, mismas reglas que las imágenes). **Sin Firebase Storage**, para no necesitar el plan Blaze.
- **Recursos** de cada actividad (fichas, infografías…): `recursos[]` (`{ id, nombre, tamano, texto, partes }`), máx. 5; cada uno, 700 KB para el profesorado y 6 MB para los revisores (`js/modelo/recursos.js`). Un documento de Firestore no pasa de 1 MB, así que el texto base64 se parte en trozos de 900 000 caracteres en los documentos `{id}`, `{id}-1`, `{id}-2`… (`partes` dice cuántos; los de 700 KB caben en uno). Solo PDF, imágenes y documentos de oficina; el tipo sale siempre de la extensión (nunca HTML ni SVG, que podrían llevar código). Las imágenes más grandes se reducen a JPEG de 2400 px; los demás ficheros grandes se rechazan. En la ficha, el nombre abre PDF e imágenes en otra pestaña y «Descargar» los descarga (`js/interfaz/ficherosRecursos.js`). Al guardar, si los ficheros nuevos pasan de ~9 MB se pide guardar en dos veces (límite de 10 MB por escritura de Firestore).
- Seguridad (`firestore.rules`, se copian a mano a la consola): leer, cualquiera; escribir, con sesión. Cuentas del profesorado creadas en la consola; registro libre desactivado.
- `Sesion` (Firebase Authentication o usuario fijo en local); `Sesion.proteger()` en las páginas de edición.

## Revisión y autoría

- Dos roles: **revisores** (correos de la lista `revisores` del documento `config/roles` de Firestore, editable solo en la consola) y **resto del profesorado**. Sin sesión, solo se ven las publicadas.
- `estado` de cada actividad: `publicada` o `pendiente`. Lo que guarda o importa un revisor queda publicado; lo del resto, pendiente. El resto solo edita/borra sus propias pendientes; las publicadas, solo revisores.
- Autoría: `creada`, `modificada` y `revisada` (`{ por, el }`). Los correos solo se muestran con sesión.
- Las reglas de verdad están en `firestore.rules`; `js/modelo/permisos.js` dice lo mismo y solo decide qué botones se ven. Si cambia una, cambiar la otra.
- Sin sesión hay que leer las actividades con el filtro `estado == 'publicada'` (Firestore rechaza la consulta entera si podría devolver algo no permitido).
- Modo local: `admin`/`admin` (revisor) y `profe`/`profe` (normal).

## Páginas

1. `index.html`: inicio, con foto de cabecera (`img/cabecera.jpg`) y ayuda de uso. Redirige los enlaces antiguos con búsqueda a `actividades.html`.
2. `actividades.html`: tabla Recurso · Actividad · Áreas/Saberes · Etapa · Época, con atajos «Todas» y «Esta estación» (con cuántas hay), buscador, filtros (etapa, época, categoría y, con sesión, estado) y orden por columnas. La búsqueda queda en la dirección.
3. `actividad.html?id=…`: ficha con galería y recursos para descargar; con sesión, autoría, «Editar» (según permisos) y, si está pendiente, aviso y «Aprobar y publicar» para revisores.
4. `acceso.html`: acceso del profesorado (`?volver=` para regresar).
5. `editar.html` / `editar.html?id=…`: crear, modificar y borrar, con un bloque por etapa (saberes y adaptación), época, categoría, editor de imágenes (máx. 10, ordenar, pie de foto) y de recursos (máx. 5, ordenar, descripción).
6. `importar.html`: subir actividades desde ficheros JSON (sustituye por id, conserva las imágenes, los recursos y la autoría; el estado lo pone el rol de quien sube).
7. `itinerarios.html`: con sesión, mis itinerarios y los compartidos (fechas y sesiones con actividad) y «+ Nuevo itinerario».
8. `itinerario.html?id=…`: calendario por meses (cada sesión con el color de su categoría y «2/3» si la actividad ocupa varias), equilibrio (sesiones por categoría y por área, avisos de época y etapa) y lista de sesiones. Quien lo creó añade fechas (una o periódicas), elige la actividad de cada día (solo de la etapa) y lo edita; cualquiera que lo vea lo puede copiar.

## Itinerarios

- Programación del huerto de una etapa (`js/modelo/Itinerario.js`): `nombre`, `etapa`, `curso` («2026-27»), `descripcion`, `compartido`, `compartidoCon`, `propietario` y `sesiones[]` (`{ id, fecha: 'AAAA-MM-DD', actividadId, nota, comentario }`; `actividadId` vacío si aún no tiene; la nota puede ser larga, con párrafos: qué se hace ese día, por ejemplo para otro docente; el comentario, después: cómo ha ido). Puede ser de un mes, un trimestre o todo el curso. Fechas en `js/modelo/fechas.js`.
- Una actividad puede ocupar varias sesiones, seguidas o no: se numeran solas por orden de fecha (1/3, 2/3…).
- Un mismo día puede tener varias sesiones (dos grupos, mañana y tarde…): añadir una fecha que ya está crea otra sesión; con las periódicas, se pide confirmación si alguna fecha ya tenía.
- Privados por defecto; se comparten con todo el profesorado (`compartido`) o solo con algunas personas (`compartidoCon`, lista de correos en minúsculas, máx. 50; en el diálogo salen marcadas las que han creado, cambiado o revisado alguna actividad, y otras se escriben a mano). Solo los edita quien los creó (`puedeVerItinerario`, `puedeEditarItinerario` en `permisos.js`). Sin sesión no se ven, ni los compartidos (decidido: no pasan revisión y llevan horarios de grupos). Se leen con tres consultas (`propietario == yo`, `compartido == true` y `compartidoCon array-contains yo`), que es lo que pide Firestore.
- Copiar a otro curso mueve las fechas semanas enteras (mismo día de la semana); hay que revisar los festivos.
- **Comentarios de cómo ha ido** (`comentario` de cada sesión con actividad): si ha funcionado, problemas, qué tener en cuenta otra vez. Solo los escribe quien creó el itinerario (no cambian las reglas); los lee quien ve el itinerario y salen también en la ficha de la actividad, con sesión, en «Cómo ha ido en los itinerarios» (de los itinerarios que se pueden ver). **No se copian** con el itinerario: la copia empieza de cero. Cambiar la actividad de una sesión o quitar una fecha con comentario pide confirmación y lo borra. Al compartir se avisa de que se ven los comentarios (sin datos del alumnado).
- Reglas de `itinerarios` en `firestore.rules`: leer, con sesión y si es propio, compartido con todos o su correo está en `compartidoCon`; crear, a su nombre; editar y borrar, solo el propietario (sin poder cambiar de quién es). Para probar en local: `datos/itinerarios.json` (y `datos/actividades.json` lleva también una copia de las propuestas).
