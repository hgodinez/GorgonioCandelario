# Gorgonio Candelario Castro · Maestro Mascarero

Sitio web del maestro Gorgonio Candelario Castro, mascarero de Suchitlán, Comala, Colima.

Es un sitio estático: HTML, CSS y un poco de JavaScript, sin dependencias ni proceso de compilación. Se puede publicar tal cual en cualquier hosting; ver «Publicar».

## Estructura

| Carpeta / archivo | Contenido |
|---|---|
| `index.html` | La página principal: el maestro, la danza, la técnica, una muestra de la galería, reconocimientos, videos y el taller |
| `galeria.html` | La galería completa: 125 piezas en 11 salas, con el desfile de máscaras recortadas |
| `css/estilos.css` | Estilos (colores, tipografía y diseño adaptable a celular) |
| `css/galeria.css` | Estilos de la galería (salas oscuras de museo, mosaico y desfile) |
| `js/sitio.js` | Menú del celular, visor de fotos con sus vistas, desfile, navegación entre salas y videos que se cargan al tocarlos |
| `js/portadas.js` | Portadas de las salas de la galería: la foto de una máscara se acerca al hacer scroll y aparecen el número, el nombre y el subtítulo de la sala |
| `img/mascaras/` | Fotos de la página principal optimizadas para web (WebP y JPG en varios tamaños) |
| `img/maestro/` | Fotos de don Gorgonio y de su padre, don Herminio, optimizadas para web |
| `img/galeria/` | Fotos del álbum optimizadas para la galería; en `recortes/`, las máscaras sin fondo del desfile |
| `img/icono.svg`, `img/icono-32.png`, `img/icono-180.png` | Icono del sitio. Los PNG salen del SVG: el de 32 px es para navegadores que no leen SVG y el de 180 px para la pantalla de inicio del iPhone |
| `fuentes/` | Tipografías Fraunces y Source Sans 3 (licencia SIL OFL) |
| `fotos/originales/` | Fotos originales tal como llegaron (las de la danza, en `fotos/originales/danza/`) |
| `fotos/album/` | Las 172 fotos del álbum de Google Fotos, tal como llegaron |
| `fotos/limpias/` | Fotos listas para optimizar: sin letreros sobrepuestos, un solo panel de los collages y sin las esquinas de color de los marcos ovalados |
| `datos/mascaras.json` | Catálogo de las fotos: título, descripción, texto alternativo, pie y sección de cada máscara |
| `datos/danza.json` | Las nueve parejas de la Danza de los Morenos, la foto de cada una y la caja de la máscara para su tarjeta |
| `datos/respuestas-don-gorgonio.json` | Lo que contestó Don Gorgonio en la encuesta (última versión de cada respuesta). De ahí salen los nombres, las salas y los significados que `armar_galeria.py` marca como «Confirmada por Don Gorgonio» |
| `datos/encuesta/` | Copias completas de la tabla de respuestas de la encuesta, sin la columna de la clave. El nombre dice la hora (UTC) de la última respuesta que trae; cada copia nueva incluye todas las anteriores. No se publican en ninguno de los dos sitios |
| `datos/detalles.json` | Acercamientos de la sección de técnica (recorte, título y texto) |
| `datos/curaduria.json` | Recomendaciones de la curaduría: fotos que faltan y fotos que conviene repetir |
| `datos/album-catalogo.json` | Clasificación del álbum: qué pieza es cada foto, su certeza, fusiones, duplicados y salas |
| `datos/recortes-revision.json` | Revisión de los recortes sin fondo (cuáles se aprobaron para el desfile) |
| `datos/galeria.json` | Datos finales de la galería (salas, piezas, fotos, mosaico y desfile); lo escribe `armar_galeria.py` |
| `datos/album-indice.json`, `datos/album-tamanos.json` | Índice de las fotos del álbum y sus medidas web |
| `datos/preguntas-familia.md` | Preguntas pendientes para la familia, con los números de foto |
| `herramientas/` | Scripts para optimizar fotos y regenerar la galería |
| `investigacion/` | Investigación con fuentes sobre el maestro, su familia y la Danza de los Morenos |

## Ver el sitio en tu computadora

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Agregar o cambiar fotos

1. Copia la foto nueva a `fotos/originales/`.
2. Genera las versiones web (necesita Python con Pillow: `pip install pillow`):
   ```bash
   python3 herramientas/optimizar.py fotos/originales img/mascaras
   ```
   El script imprime el ancho, el alto y los tamaños de cada foto. Para las fotos de la danza, usa `fotos/limpias` como origen. Si una foto trae texto encima, se puede borrar con `herramientas/quitar_texto.py`.
3. Agrega la foto a `datos/mascaras.json`, dentro de `fotos` y de una de las `secciones`. Copia el formato de las demás.
4. Si cambiaste los acercamientos de `datos/detalles.json`, regenéralos con `python3 herramientas/detalles.py .`
5. Regenera la portada, la galería, las parejas de la danza y los acercamientos dentro de `index.html`:
   ```bash
   python3 herramientas/generar_galeria.py .
   ```
   El script solo reemplaza lo que está entre los comentarios `<!-- PORTADA -->`, `<!-- MÁSCARAS -->`, `<!-- IMAGEN-DANZA -->`, `<!-- PAREJAS -->` y `<!-- DETALLES -->`. El resto de la página se edita a mano.

   Para ponerle foto a una pareja de la danza, agrega el nombre del archivo y la caja de la máscara en `datos/danza.json`, corre `python3 herramientas/tarjetas_danza.py .` y vuelve a correr el script.

   Las tarjetas de las parejas muestran la máscara completa. Salen de `herramientas/tarjetas_danza.py` (necesita Pillow y numpy), que encuadra cada foto en proporción 3:4 a partir de la caja de la máscara (`caja` en `datos/danza.json`: izquierda, arriba, derecha y abajo, en pixeles de la foto). Si la foto no alcanza, prolonga la pared con el color de su orilla. Si cambias el archivo de una pareja sin volver a hacer su tarjeta, `generar_galeria.py` te lo avisa; si solo cambias la caja o reemplazas la foto con el mismo nombre, vuelve a correr `tarjetas_danza.py`. La caja se puede medir a mano en cualquier editor de fotos o con el modelo de `recortar_fondo.py`.

## Regenerar la galería

La galería (`galeria.html` y la muestra de `index.html`) sale de las fotos del álbum. Si cambian las fotos, la clasificación o los nombres, corre en este orden (necesita Python con Pillow):

```bash
python3 herramientas/limpiar_album.py .        # versiones limpias en fotos/limpias
python3 herramientas/optimizar_album.py .      # versiones web en img/galeria
python3 herramientas/armar_galeria.py          # escribe datos/galeria.json
python3 herramientas/generar_galeria_completa.py .
```

- Cada sala abre con una portada: la foto de una máscara que se acerca al hacer scroll, con el número, el nombre y el subtítulo de la sala. La máscara de cada portada y el punto hacia donde se acerca están en `PORTADAS`, en `armar_galeria.py`. Conviene una foto de 1200×1600: más chica se ve borrosa a pantalla completa.
- Para cambiar el nombre, la descripción o la sala de una pieza, edita las tablas al principio de `armar_galeria.py` (`NOMBRES`, `DESCRIPCIONES`, `SALAS`, `APARTADAS`, etc.) y vuelve a correr los dos últimos pasos.
- Cuando la familia conteste las preguntas de `datos/preguntas-familia.md`, marca las piezas confirmadas en `datos/album-catalogo.json` con `"certeza": "confirmada-familia"`; en la galería aparecen con la leyenda «Confirmada por la familia».
- Las máscaras del desfile van sin fondo. Para agregar una, quita el fondo con `recortar_fondo.py` (necesita onnxruntime, numpy y el modelo isnet-general-use; el enlace está en el script), revisa el recorte, pásalo a tamaños web con `recortes_web.py` y márcalo en `datos/recortes-revision.json` con `"usar_recorte": true`.

## La encuesta para don Gorgonio

`preguntas/index.html` es una página escondida del sitio: no está en el menú y los buscadores no la indexan. Le enseña sus máscaras una por una (qué es, en qué danza o fiesta se usa y qué significa), más unas preguntas sobre él y el taller. Habla en primera persona, de parte de Humberto.

- **Con Supabase** (lo normal): cada respuesta y cada audio que graba en la página se guardan solos por internet. El enlace que se le manda lleva una clave secreta: `…/preguntas/?clave=XXXX`. Sin la clave, la página no puede guardar nada en la base de datos.
- **Sin Supabase o sin la clave**: lo que conteste se guarda en su teléfono y lo manda por WhatsApp con el botón «Mandar lo que llevo».

Para preparar Supabase (una sola vez): en el proyecto, abre «SQL Editor», pega `herramientas/encuesta/supabase.sql`, cambia `CAMBIA-ESTA-CLAVE` (una sola vez, en el bloque `do $$`) por la clave y toca «Run». Cambia la clave solo en el SQL Editor, no en el archivo del repositorio. La clave lleva de 16 a 100 letras sin acento, números, `-` o `_`; para sacar una: `python3 -c "import secrets; print('gc-' + secrets.token_hex(12))"`. El script crea la tabla `respuestas` (la página solo puede agregar renglones, no leerlos), la vista `ultimas_respuestas` y el depósito privado `audios`. Se puede volver a correr sin perder respuestas.

- **Leer las respuestas**: cada cambio agrega un renglón nuevo con la respuesta completa de esa pregunta (la página solo puede agregar, nunca cambiar), así que la buena es siempre la más reciente. La vista `ultimas_respuestas` deja solo esa, una por pregunta y por teléfono. Para verlas en columnas (nombre, danza, macho o hembra, significado…), pega en SQL Editor las consultas de `herramientas/encuesta/leer-respuestas.sql`. Los renglones `audio` solo dicen qué archivo se grabó.
- **Oír los audios**: Storage → `audios` → la carpeta con la clave → toca el archivo (se oye ahí mismo o se descarga).
- **Antes de mandarle el enlace**: pruébalo tú y luego borra tus pruebas con `truncate public.respuestas;` y tus audios de prueba en Storage. Tu teléfono se acuerda de lo que contestaste; para que se olvide, abre el enlace con `&reiniciar=1` al final (`…/preguntas/?clave=XXXX&reiniciar=1`): pregunta antes de borrar y solo borra lo de ese teléfono.
- **El plan gratis pausa el proyecto tras una semana sin uso.** Antes de mandar el enlace, y cada pocos días mientras conteste, abre el panel de Supabase; si dice *Paused*, toca *Restore*. Mientras tanto la página no pierde nada: lo guarda en el teléfono y lo manda cuando vuelve a funcionar.
- **Al terminar la encuesta, o si el enlace se filtra**, cierra las escrituras con las dos líneas `drop policy …` del final de `supabase.sql`. Si se filtró, vuelve a correr el bloque `do $$` con una clave nueva y manda el enlace nuevo.

Para volver a armar la página (por ejemplo, si cambian las máscaras):

```bash
python3 herramientas/encuesta/generar_encuesta.py . /tmp/encuesta modo=sitio firma=Humberto nombre=Humberto \
  supabase_url=https://xbmlsctofrofspjoyxyw.supabase.co supabase_key=<clave pública sb_publishable_…> \
  enlace=https://humbertogodinez.com/GorgonioCandelario/preguntas/ destino=16466454572
```

La clave pública (`sb_publishable_…`) puede ir en la página; la secreta (`sb_secret_…` o `service_role`) nunca. El mismo script, sin `modo=sitio`, arma la versión para claude.ai.

## Publicar

El sitio sale en dos lugares, los dos desde la rama `ccr-0e01a9f0-ekq4s5`; cada push actualiza los dos:

- **Netlify** (https://gorgoniocandelario.com; también responde en https://gorgoniocandelario.netlify.app): el sitio público. El dominio se compró en Squarespace, que maneja el DNS: un registro A de `@` a `75.2.60.5` y un CNAME de `www` a `gorgoniocandelario.netlify.app`. La configuración está en `netlify.toml`.
- **GitHub Pages** (https://humbertogodinez.com/GorgonioCandelario/): se queda mientras Don Gorgonio termina la encuesta. Su enlace es de esta dirección, y lo que lleva contestado se guarda en el navegador de su teléfono para esta dirección; en otra vería la encuesta como si no hubiera empezado. Está en **Settings → Pages → Deploy from a branch**, carpeta `/ (root)`. Si se apaga y se vuelve a prender, no se publica hasta el siguiente push (o hasta volver a correr el último «pages build and deployment» en Actions).

`og:url`, `og:image` y `canonical` apuntan a `gorgoniocandelario.com` en `index.html` y `galeria.html`.

Para los buscadores: `robots.txt` deja leer todo el sitio y dice dónde está `sitemap.xml`, que lista las dos páginas públicas (la principal y la galería) con la misma dirección que su `canonical`. La encuesta no va en el sitemap. Al agregar una página pública, hay que ponerla en `sitemap.xml` y en la lista de `cp` de `netlify.toml`; cuando una página cambia mucho, se actualiza su `<lastmod>`.

## Pendiente antes de publicar

Hay que confirmarlo con don Gorgonio o con su familia.

- [ ] Permiso para usar los dos videos de YouTube.
- [ ] Quién es el danzante 19 que cuenta el INPI (en su escrito sobre la danza, Don Gorgonio cuenta dieciocho), si el bartolo sale con los Morenos y por dónde pasa el recorrido de la danza.
- [ ] La técnica propia de don Gorgonio. Lo que hay publicado es casi todo del taller de su hermano: la madera que usa, el corte y el secado, las herramientas, el angaro, la fibra del pelo, el acabado y cómo se sujeta la máscara. La pintura y las barbas ya las contestó en la encuesta.
- [ ] El nombre de los personajes de rostro humano: las tres máscaras negras, el hombre barbado, el rostro con alas y el rostro negro de cresta roja (¿diablo?). También si las otras máscaras de vida y muerte tienen nombre (a una Don Gorgonio la llama Dualidad vida y muerte).
- [ ] Una foto mejor del pelícano (antes «ave azul de pico amarillo»): la única que hay es el panel central de un collage, de 172 px de ancho.
- [ ] La encuesta en `preguntas/`: el 23 de octubre de 2026 Don Gorgonio contestó 37 de las 126 máscaras y 4 de las 12 preguntas sobre él y el taller (año de nacimiento, las nueve parejas, lo que simbolizan y la pintura); sus respuestas ya están en el sitio (ver `datos/respuestas-don-gorgonio.json` y la investigación). Faltan las demás máscaras y las otras 8 preguntas sobre él y el taller (la 2, la 3, la 4, la 5, la 9, la 10, la 11 y la 12). Las mismas preguntas, con los mismos números, están en `datos/preguntas-para-don-gorgonio.md`.
- [ ] Aclarar con Don Gorgonio con qué pareja sale el pavo real (máscara 84). Él dice que es de la Danza de los Morenos, pero no está entre las nueve parejas que confirmó. ¿Con las guacamayas? Él marcó como hembras tanto la guacamaya verde como el pavo real.
- [x] El dominio del sitio: gorgoniocandelario.com (comprado el 29 de octubre de 2026 en Squarespace).
- [ ] Las visitas al taller: el horario, si recibe sin cita y si da clases de talla.
- [ ] A qué edad empezó, si es la tercera o la cuarta generación, qué premio nacional recibió y qué significa "Mi Güelo Baci".
- [ ] Fotos que faltan: el taller, más del proceso de trabajo y la danza. La lista completa está en `datos/curaduria.json`. Ya hay tres fotos de don Gorgonio y una de su padre, don Herminio, en `fotos/originales/maestro/`.
- [ ] Quién tomó las fotos de don Gorgonio y de don Herminio, si se pueden usar y cómo quiere cada quien que se le dé crédito. El retrato frente a la pared azul parece de un fotógrafo profesional, y la foto en la que pinta es un cuadro de un video.
- [ ] De dónde viene la transcripción del testimonio de don Gorgonio, para dar el crédito de sus citas (ver `investigacion/testimonio-don-gorgonio.md`).
- [ ] Mejores versiones de las fotos. Las actuales llegaron por WhatsApp y están comprimidas; conviene pedir los originales del teléfono.

## El acercamiento al hacer scroll

Las portadas de las salas de la galería usan este efecto (`js/portadas.js` y el final de `css/galeria.css`). `pruebas/zoom.html` es el prototipo con el que se probó, sobre fondo crema: la máscara de El Tiempo crece y después aparece lo que dice Don Gorgonio de ella. No está enlazado desde el sitio, tiene `noindex` y Netlify no lo publica.

Lo inspiró la sección «So bright and so soft» de [elgato.com/us/en/p/key-light](https://www.elgato.com/us/en/p/key-light). Allí no es un zoom: es una secuencia de 243 cuadros renderizados (1920×1080; en el teléfono, 235 verticales). Se dibujan en un `<canvas>` fijo (`position: sticky`) dentro de una sección de 1300vh, y GSAP ScrollTrigger (`scrub`) elige el cuadro según el scroll. Algunos cuadros se repiten 20 veces para que la imagen se detenga mientras aparece cada texto. Para hacer eso aquí haría falta un video de una máscara girando, cortado en cuadros.

Las dos revisiones del 26 de octubre de 2026 encontraron estos errores. Ya están arreglados y comprobados en el navegador:
- [x] La pista «Desliza» y el texto que todavía no aparece ya no reciben toques (`pointer-events`): el enlace «Ver en la galería» se puede tocar.
- [x] Ya no queda una franja crema en el teléfono cuando se esconde la barra del navegador: la sección se oscurece con la escena.
- [x] La máscara empieza a crecer en cuanto se fija la escena, con una curva que arranca rápido.
- [x] Sin gris lodoso: el fondo oscuro sube como una cortina desde abajo, y la sombra bajo el texto aparece con el texto.
- [x] En vertical, la caja deja lugar al texto (en teléfonos chicos lo pisa poco y con sombra). De 3:2 en adelante, la máscara ocupa toda la altura.
- [x] Al girar el teléfono se conserva el punto de la animación. Un ancla dentro de la sección o el foco del teclado llevan al final, con el texto visible.
- [x] El encabezado fijo del sitio se esconde mientras la escena está fija y vuelve al salir. La prueba usa el mismo encabezado que el sitio.

Una segunda ronda de revisiones encontró 13 problemas más. También están arreglados y comprobados (los mismos arreglos se probaron en una copia de la galería que no se publicó, con el acercamiento al abrir la Sala 2):
- [x] Un enlace a un ancla de la sección cae exactamente al final en todas las cargas. Antes variaba hasta 300 px por el scroll suave del sitio.
- [x] Al fijarse, la tarjeta ya no da un tirón hacia abajo: empieza a crecer a la misma velocidad con que venía.
- [x] En horizontal, la columna de texto invisible ya no se queda con la rueda del ratón, y el anillo de foco se ve completo.
- [x] Un clic con ratón ya no deja el encabezado fijo sobre la escena (solo el foco del teclado lo retiene). Tampoco parpadea si el scroll se detiene justo en el borde, y Shift+Tab hacia él no hace retroceder la animación.
- [x] Girar el teléfono justo al final, o cambiar solo el alto de la ventana, conserva el punto de la animación.
- [x] En teléfonos chicos la foto llega a los dos bordes, y la sombra del texto termina en tinta sólida.
- [x] La cortina oscura sube desde el borde real de la pantalla aunque el teléfono esconda la barra del navegador.
- [x] La sombra de la tarjeta conserva su tamaño y ya no se vuelve a pintar en cada cuadro.

Queda pendiente:
- [ ] Las fotos son de 1200×1600 (de WhatsApp): en pantallas retina grandes y en el iPad Pro se ven un poco suaves. Hace falta el original de la foto.
