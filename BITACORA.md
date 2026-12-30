# Bitácora — Da+ Lab

Tienda en línea de ropa (mujer y hombre) y cosas para la casa, hecha en un solo archivo:
`Da+ Lab.html` (HTML + CSS + JS, sin frameworks). Para verla basta con abrir ese archivo en el navegador.

- **Marca:** Da+ Lab · Medellín, Colombia
- **Colores:** tinta `#0B1F2A`, cian `#00BCD8`, magenta `#D9007E`, hielo `#CDEFF5`, plano (azul) `#1C4F8C`
- **Letras:** Archivo (títulos, ancho variable) e IBM Plex Mono (etiquetas)
- **Fechas:** horas de Bogotá (UTC−5)

---

## Estructura del proyecto

| Archivo / carpeta | Qué es |
|---|---|
| `Da+ Lab.html` | **La página actual.** Todo el sitio. |
| `Da+ Lab.original.html` | El archivo original, antes de cualquier cambio. |
| `Da+ Lab.v1.html` | Copia después de la primera mejora (fotos, animaciones). |
| `Da+ Lab.v2.html` | Copia después del rediseño, antes del Laboratorio. |
| `Da+ Lab.v3.html` | Copia antes de la tiza, el cambio de lienzos y el logo oficial. |
| `img/ai/` | Fotos de ejemplo hechas con Google Flow (IA): 15 productos con 2 fotos cada uno, portada y categorías. |
| `img/ai/hero-trazo.webp`, `hero-duo.webp`, `hero-boxer.webp` | Las tres fotos del carrusel de la portada, cuadradas y encuadradas para la cruz. |
| `img/ai/hero-blanco.webp` | Antes, foto 1 del carrusel (sin uso mientras el Vestido Lino no esté a la venta): el vestido de `hero-magenta.webp` recoloreado a lino blanco. |
| `img/sticker-da.svg` | Sticker "De ti, da todo" (diseño del cliente), que gira junto a la cruz de la portada. |
| `img/ai/logo-opcion-1..4.png` | Las 4 propuestas de logo que salieron de Flow. |
| `img/logo-da.png`, `img/logo-da-blanco.png` | Logo oficial "Da+" (opción 2) recortado, versión oscura y blanca. |
| `img/favicon.png` | Ícono de la pestaña. |
| `img/custom/camiseta-trazo/` | Capas de la Camiseta Trazo para pintarla en vivo (silueta, costura y mapa de luz; frente, espalda y la foto con modelo), sacadas de las fotos del cliente. `frente-azul.webp` y `espalda-azul.webp` son las fotos reales del estándar azul rey con costuras blancas, sin fondo. |
| `img/custom/camiseta-duo/` | Capas de la Camiseta Dúo (frente y espalda), en dos juegos: `<vista>-<capa>`, sacado de las fotos en negro, cian y blanco, y `<vista>-claro-<capa>`, de las fotos en blanco, rojo y negro. `silueta`, `costura` (aquí, las mangas) y `vivo` (el hilo de la costura recubridora; entre puntada y puntada se ve la tela) son las máscaras para pintarla; `cuerpo` y `mangas`, las que usa el respaldo en SVG; `luz`, el mapa de luz. `negro-cian`, `blanco-rojo` y `rojo-negro` son las fotos reales sin fondo de los tres estándares. |
| `img/custom/boxer-trazo/` | Capas del Bóxer Trazo, frente y espalda (silueta, costura, `pretina` para el elástico, mapa de luz y `fijo`, las marquillas negras que no cambian de color), sacadas de las fotos del cliente. |
| `img/*.webp` | Fotos de Pexels de la primera versión. Hoy solo se usa `medellin-noche.webp`; el resto lo usan las copias v1 y v2. |

---

## 3 de diciembre de 2026

### 21:17 — Primera mejora: "más cool, más brutal"
> "quiero que te contextualices del archivo que tengo aqui, la idea es hacerlo mas cool mas brutal buscar imagenes en internet de los productos de ejemplo por ahora, mejora animaciones transiciones y demas"

- Copia del archivo original en `Da+ Lab.original.html`.
- Fotos de ejemplo de Pexels para los 15 productos (2 por producto), las categorías y el lookbook, guardadas en `img/` como WebP.
- Desplazamiento suave (Lenis), pantalla de carga, cursor propio, transiciones entre páginas (View Transitions), apariciones al bajar, cinta de texto en movimiento, carrusel que se arrastra.
- Página de producto con galería, colores, tallas y cantidad; carrito lateral con barra de "envío gratis".
- Resultado guardado en `Da+ Lab.v1.html`.

### 21:58 — Rediseño: fácil e intuitivo
> "mejoremos el diseno inicial, quiero que sea facil e intuitivo para los humanos, redisena y hazlo mas cool, mas corto la historia, al final quiero ver el ecommerce"

- Inicio más corto: portada, categorías, una historia breve y, al final, la tienda completa en la misma página.
- Se quitó el recorrido largo de la portada y el desplazamiento horizontal.

### 22:17 — Ropa en general, no deportiva
> "quita el concepto de ropa deportiva va ser en general"

- Catálogo nuevo: vestido, blusa, pantalón ancho, falda y buzo (mujer); camisa, camiseta, chino, bermuda, buzo y bóxer (hombre); manta, cojín, taza y toalla (hogar).
- Textos y categorías reescritos: "Diario · Oficina · Fin de semana", "Sala · Cocina · Baño".

### 22:30 — Logo y color
> "quiero que el "Lab" sea en negro como el Da y el + debe ir mas pegado al Da, quita el color naranja si necesitas otro usa el magenta"

- "Lab" en negro como "Da", el "+" pegado a "Da".
- El naranja (coral) se cambió por magenta en toda la página.
- Portada con el "Da+ Lab" gigante y el resto del texto más pequeño debajo.
- Revisión para celulares.
- Resultado guardado en `Da+ Lab.v2.html`.

### 22:47 — El Laboratorio de verdad
> "cre lo del laboratorio una forma de que el usuario haga todo lo que promete"

Página nueva `#laboratorio` donde el cliente arma un conjunto:
- Elige mujer u hombre, una prenda de arriba y una de abajo, y el color de cada una.
- Las ve **puestas en un maniquí**, con el color elegido, o en foto.
- **Lectura del laboratorio:** dice qué tipo de combinación es (tono sobre tono, neutro con acento, contraste Da+…) y mide el contraste.
- Talla para cada prenda, con guía de tallas.
- **Sorpréndeme** (combinación al azar), **Guardar** (queda en "Tus conjuntos") y **Compartir** (enlace que abre el mismo conjunto).
- **Agregar conjunto:** mete las dos prendas al carrito con un solo clic.
- Desde cada producto hay un acceso: "Combínalo en el Laboratorio".

### 22:48 — Portada de plano de arquitecto
> "la pagina de inicio es una cuadricula blanca con azul, quiero que sea del color azul que se usa en los planos de arquitectos con sus cuadriculas, lineas en blanco"

- Portada en azul de plano con cuadrícula blanca (luego cambiada, ver 23:17).

### 22:55 — Fotos y logo oficial con Google Flow
> "en flow genera imagenes de ejemplo de ropa etc, y genera el logo oficial "Da+" ya sabes los colores, un logo nivel profesional"

- Con el navegador se generaron en Google Flow (modelo Nano Banana) las fotos de los 15 productos (2 cada uno), la portada y las 3 categorías. Están en `img/ai/`.
- 4 propuestas de logo (`img/ai/logo-opcion-1..4.png`).
- La tienda ahora usa las fotos de Flow. Al pie: "Fotos de ejemplo: Google Flow (IA) y Pexels".

### 22:57 — Páginas por categoría
> "al dar en una de las categorias muestra full ecommerce con cards de la categoria seleccionada algo bien cool"

- Mujer, Hombre y Hogar tienen su propia página: portada con foto y cifras, pestañas para cambiar de categoría y migas de pan.
- Filtros por tipo de prenda y por color, orden (destacados, precio, nombre) y tarjetas grandes o compactas.
- Al final, las otras dos categorías y una tarjeta para ir al Laboratorio.

### 23:08 — Cuadrícula de tiza y herramientas textiles
> "quiero que la cuadricula sea mas gris y estilo trazado de tiza, como si fuera un lienzo y se le traza una tiza gris en las cuadriculas, y en las laterales de la pagina de inicio pon SVG profesionales de herramientas textiles"

- La cuadrícula de la portada ahora parece tiza gris sobre lienzo: líneas irregulares con grano y textura de tela.
- A los lados, herramientas de costura dibujadas en tiza como plano técnico con medidas: tijera de sastre, cinta métrica, hilo y aguja, escuadra, maniquí (busto y cintura), botón, tiza y alfileres.
- Se dibujan solas al cargar la página. En celulares se ocultan para no tapar el texto.

### 23:14 — Sin botones transparentes
> "no quiero botones con fondos transparentes en mi pagina"

- Todos los botones tienen fondo sólido.
- "Arma tu conjunto" de la portada ahora es magenta.
- También: buscar, carrito, pestañas, tamaño de tarjetas, cantidades, "Quitar", "Volver al carrito" y "Quitar filtros".

### 23:17 — Cambio de lienzos entre Inicio y Hogar
> "intercambia el color de lienzo de la cuadricula, del inicio con el de hogar"

- **Inicio:** lienzo hielo (azul claro) con la cuadrícula de tiza gris. "tu casa." pasó a magenta, porque el cian casi no se leía.
- **Hogar:** azul de plano con cuadrícula blanca, en su página, en su tarjeta del inicio y en su encabezado de la tienda.

### 23:57 — Logo oficial en la página
- Se eligió la **opción 2** de Flow: la más limpia, con el "+" que no toca la "a".
- Se recortó el fondo y se dejó en versión oscura y blanca.
- Está en el menú (versión blanca en modo oscuro), el pie de página y el ícono de la pestaña.
- El "Da+ Lab" gigante de la portada sigue siendo texto con la tipografía de la página.

---

## 4 de diciembre de 2026

### 06:39 — Primer commit y esta bitácora
> "guarda todo has commit, y genera la bitacora"

- Se creó el repositorio git y se guardó todo el proyecto en el primer commit, incluidas las copias v1–v3 y todas las imágenes.
- Se escribió esta bitácora.

### 06:45 — Herramientas textiles a color
> "que los svg de textil tengan color forma. algo bien bonito"

Las herramientas de los lados de la portada dejaron de ser trazos de tiza: ahora son ilustraciones a color, con volumen (degradados y brillos), sombra suave y una flotación lenta.
- **Tijera de sastre:** hojas de acero con brillo, mangos azul tinta y tornillo de bronce.
- **Cinta métrica:** amarilla y ondulada, con marcas de cada centímetro, números magenta cada 10 cm y punta de bronce.
- **Carrete de hilo:** madera, hilo magenta enrollado y aguja plateada con el hilo pasado.
- **Maniquí:** torso cian con costuras, cinta métrica al cuello, alfileres de colores, líneas de busto y cintura marcadas en tiza blanca, y base de bronce.
- **Botón:** magenta con cuatro agujeros cosidos en cruz. Además, tiza de sastre cian y alfileres de cabeza azul y amarilla.
- **Escuadra:** magenta, con marcas blancas.
- Las medidas y nombres (TIJERA SASTRE · 24 CM, HILO 40/2…) siguen escritos en tiza gris, como anotaciones del plano.
- Entran una por una al cargar la página. Con "reducir movimiento" aparecen quietas.
- Dónde se ven:
  - Más de 1400 px: las seis herramientas.
  - De 1181 a 1400 px: se ocultan el maniquí y la escuadra, para que no tapen el carrusel.
  - De 761 a 1180 px: se oculta también la cinta.
  - Celulares: ninguna.


### 06:55 — Portada nueva: logo oficial a la derecha, carrusel grande y blanco en vez de magenta
> "de la pagina de inicio lo que esta en magenta ponlo blanco, y el Da+ Lab principal, que no ocupe todo el espacio lateral solo la mitad en la derecha, y pon el logo original Da+ el carrusel en cruz hazlo mas grande quiero que este llame mas la atencion"

**Distribución de la portada**
- El "Da+ Lab" grande ya no ocupa todo el ancho: queda en la **mitad derecha**. El "Da+" es ahora la **imagen del logo oficial**, y "Lab" va al lado en la tipografía de la página, a la misma altura que la D. El texto, los botones y los beneficios van debajo, en la misma columna.
- El **carrusel en cruz** pasa a la izquierda y es mucho más grande: unos 610 px en vez de 500 en una pantalla de 1440 px. Tiene marco blanco, sombra suave y una cruz cian desplazada detrás, como sombra de impresión. El contador "01 / 04" es más grande.
- En celular todo va en una columna: logo alineado a la derecha, texto, botones y luego el carrusel.

**Magenta → blanco en el inicio**
- "tu casa.": letras blancas sobre una etiqueta tinta un poco girada. Sin ese fondo, el blanco no se leería sobre el lienzo hielo.
- "Arma tu conjunto": botón blanco sólido con letras tinta.
- "Tanda 03 disponible": etiqueta tinta con el punto que late en blanco.
- Herramientas: el hilo y la aguja, la escuadra, el botón y un alfiler pasaron a blanco. Los números de la cinta métrica quedaron en tinta, porque en blanco no se leen sobre el amarillo.
- Foto 1 del carrusel: el vestido magenta se pasó a **lino blanco** con un recoloreo por tono (Python, PIL y numpy), cuidando el cabello y las sombras. Nueva foto: `img/ai/hero-blanco.webp`. La original `hero-magenta.webp` se conserva.
- Íconos de las tarjetas de categoría (Mujer y Hogar) y dibujo de la tarjeta del Laboratorio en la tienda: de magenta a blanco.
- No se tocaron, porque son parte del catálogo y no de la decoración: el color "Magenta" que se puede elegir en los productos, las fotos de producto en ese color y la página de la categoría Mujer, que conserva su color.

**Herramientas según el ancho**
- Más de 1400 px: las seis.
- De 1101 a 1400 px: solo la tijera y el carrete, más pequeños, porque el margen lateral es angosto.
- Hasta 1100 px: ninguna.

### 07:15 — Nada tapa la cruz del carrusel, y el sticker "De ti, da todo"
> "la mini card que muestra el precio de la prenda está tapando parte de la cruz del carrusel, asegúrate que la cruz del carrusel sea visible y nada la tape"
> "el círculo que gira en la parte posterior de la cruz del carrusel en el inicio, reemplázalo por este SVG y que gire también"

- La cruz (foto, marco blanco y sombra cian) queda libre. Todo lo demás va en sus **cuatro esquinas vacías**:
  - arriba a la izquierda, el sticker;
  - arriba a la derecha, el contador "01 / 04";
  - abajo a la izquierda, la tarjeta de la prenda;
  - abajo a la derecha, los botones del carrusel.
- La **tarjeta de precio** ahora es compacta y vertical: referencia, nombre, precio y botón +. Su tamaño sigue al del carrusel para caber siempre en su esquina.
- Al **cambiar de foto**, la cruz dejó de girar y latía suave. Se revirtió en la entrada siguiente.
- El **mouse** mueve la cruz menos. Bajo 1000 px de ancho no la mueve.
- Al **bajar** con el scroll la cruz gira y se aleja. Lo de las esquinas se desvanece antes de que ella llegue.
- Se verificó **midiendo** la distancia entre cada pieza y la cruz en 1920, 1440, 1366, 1280, 1024 y 920 px: siempre hay espacio libre, de 8 a 51 px.
- En **celular**, la tarjeta y los botones van debajo de la cruz.
- El sello que giraba se reemplazó por el **sticker "De ti, da todo"** del cliente (`img/sticker-da.svg`). Va dentro de la página para que use su tipografía, Montserrat, que se carga desde Google Fonts igual que las otras. Gira despacio, una vuelta cada 24 s; la sombra queda quieta. Con "reducir movimiento" no gira.

### 07:25 — Vuelve el giro de la cruz y llega la máquina plana
> "me gusta la transición que tenía antes el carrusel que giraba la cruz cuando cambiaba"
> "no quiero la transición donde disminuye su tamaño y luego vuelve al tamaño original, solo el giro está bien"
> "el SVG último, inferior a la derecha, que son las agujas, quiero que lo cambies por un SVG de una máquina plana de coser"

- **Giro al cambiar de foto:** la cruz vuelve a girar 90°, como antes, pero sin achicarse.
  - Ahora gira completa: foto, marco blanco y sombra cian. La foto se contragira para quedar derecha.
  - Mientras gira, la cruz pasa **por delante** de lo que está en las esquinas (sticker, tarjeta, contador y botones). Así nada la tapa en ningún momento.
  - Durante el giro, la cruz deja pasar los clics a los botones que quedan debajo.
  - Al terminar, todo vuelve a quedar libre en sus esquinas.
  - Se verificó deteniendo el giro a la mitad (45°).
- **Máquina plana de coser:** reemplaza el botón, la tiza y los alfileres de la esquina inferior derecha. Es una máquina industrial recta de una aguja, sobre mesa de madera. Tiene:
  - cuerpo blanco perla con franja cian y el "Da+" en el brazo;
  - volante oscuro y regulador de puntada;
  - cono de hilo cian con el hilo blanco pasando por el tensor hasta la aguja;
  - prensatela y una tela cian con pespunte blanco;
  - la anotación en tiza "MÁQUINA PLANA · 1 AGUJA".

### 07:29 — Ojo para ver la prenda en la tarjeta del carrusel
> "en la minicard que muestra el precio en el inicio, en vez del + que agrega al carrito, pon un ícono de ojo, que significa ver el producto, que redirija a la página en el detalle de ese producto"

- El botón **+** de la tarjeta del carrusel (agregar al carrito) se cambió por un **ojo**. Es un enlace al detalle de la prenda que se está mostrando: por ejemplo, `#producto-vestido-lino`.
- Al pasar el mouse, el ojo crece un poco en vez de girar como el +.
- Se probó haciendo clic: abre la página de detalle de "Vestido Lino". También se revisó en celular.

### 07:30 — Cinta métrica blanca con marcas rojo pastel
> "el SVG de 'metro' está en amarillo, me gustaría blanco y las líneas de medidas un rojo pastel cálido"

- **Cinta métrica lateral:** de amarillo a **blanco**, con un borde gris claro para que se vea sobre el lienzo.
  - Las marcas de centímetros y de cada 5 cm son **rojo pastel cálido** (`#EE8B7E`).
  - Los números quedan en un rojo un poco más intenso (`#D9685C`), para que se lean.
- **Cinta del cuello del maniquí:** se cambió igual, para que las dos combinen.

### 07:32 — Ojo de la tarjeta: solo trazo cian
> "el ojo de la mini card, que sea solo líneas, sin relleno y del color cian sombra de la cruz de carrusel"

- El ojo ya no va dentro de un círculo oscuro: es **solo el trazo**, en el cian de la sombra de la cruz (`#00BCD8`) y un poco más grande.
- Al pasar el mouse crece. Es la única excepción pedida a la regla "sin botones transparentes", porque queda sobre la tarjeta blanca.
- Se revisó en escritorio, en modo oscuro y en celular.

### 07:35 — "Ver" bajo el ojo y fuera la línea de Medellín
> "y que el ojo abajo diga ver. Por otra parte, arriba del logo principal, quita esta sección 'Medellín, Colombia — Ed. 01', no es necesario"

- Bajo el ojo de la tarjeta del carrusel ahora dice **"Ver"**, en el mismo cian. En pantallas chicas, el ojo y la palabra se achican un poco para que la tarjeta siga sin tocar la cruz. Se midió de nuevo: de 9 a 20 px de espacio, entre 920 y 1440 px de ancho.
- Se quitó la línea **"Medellín, Colombia — Ed. 01"** que estaba sobre el logo de la portada, con sus estilos. Arriba de la portada queda solo la etiqueta "Tanda 03 disponible".

### 07:37 — Cuadrícula blanca y etiqueta "Tanda 03" en cian
> "las líneas grises de las cuadrículas del lienzo en la página de inicio, quiero que sean un poco más blancas y transparentes"
> "el indicativo del carrusel de la cruz, superior izquierda, que sea del color cian oscuro de la sombra de la cruz"

- **Cuadrícula del lienzo:** pasa de gris a **blanco**.
  - En claro es blanco casi puro: se ve suave sobre el celeste, sin perderse.
  - En oscuro es un blanco azulado con 30 % de opacidad, más transparente que antes.
  - Tiene su propio color (`--grid`). Las anotaciones en tiza de las herramientas y el marco del lienzo siguen en gris para que se lean.
  - La transparencia del modo oscuro va dentro del color, así también respeta el botón de tema claro/oscuro.
- **Etiqueta "Tanda 03 disponible · pocas unidades":** *(malentendido, se revirtió en la entrada siguiente)* se pasó al **cian oscuro de la sombra de la cruz** (`#059AB2`, medido sobre la sombra tal como se ve). El texto y el punto que late siguen en blanco, con el texto un poco más grueso. Es igual en claro y en oscuro.

### 07:39 — El cian va en el contador del carrusel
> "perdón, quise decir superior derecha, el '01/04' etc., este es el indicativo del carrusel; lo otro déjalo como estaba"

- La etiqueta "Tanda 03 disponible" volvió a su color de antes: azul tinta en claro y verde azulado oscuro en oscuro.
- El **contador "01 / 04"** de la esquina superior derecha de la cruz ahora va en el **cian oscuro de la sombra de la cruz** (`#059AB2`).
  - La barrita que avanza también es de ese cian.
  - El fondo de la barrita es el mismo cian, transparente.
  - Es igual en claro y en oscuro.

### 07:40 — La etiqueta "Tanda 03" vuelve al cian
> "sabes, pensándolo bien, queda mejor la etiqueta con ese color cian oscuro 'Tanda 03 disponible'"

- La etiqueta "Tanda 03 disponible · pocas unidades" vuelve al **cian oscuro de la sombra de la cruz** (`#059AB2`), con texto blanco un poco más grueso. Es igual en claro y en oscuro.
- El contador "01 / 04" también sigue en ese cian. Ahora los dos indicadores del carrusel combinan.

### 08:02 — Revisión completa antes de publicar (GitHub + Vercel)
> "vamos a guardar, hacer commit, hacer un repositorio en GitHub y quiero esta página gratis en la web, usa Vercel"
> "pero asegúrate de todo, que no haya bugs, responsive, que se vea bien en dispositivos móviles y demás"

**Revisión.** La página se sirvió por HTTP, como en la web, y se probó en 360, 390, 768, 1024, 1366 y 1920 px. Se revisaron portada, categorías, detalle de producto, laboratorio, Hogar y pie de página, en claro, oscuro y con movimiento reducido.
- Sin errores de JavaScript, sin imágenes rotas (404) y sin scroll horizontal en ningún tamaño.
- Flujos probados con clics reales:
  - carrusel (siguiente y pausa);
  - agregar desde la tienda y desde el detalle (guarda la talla y el color elegidos);
  - carrito (total, quitar y guardado entre visitas);
  - buscador (con y sin resultados);
  - ojo → detalle;
  - laboratorio (Sorpréndeme, guardar, agregar conjunto y vista de fotos);
  - filtros por tipo y color, y limpiar filtros.

**Bug encontrado y corregido: barra de filtros de las categorías.**
- La barra intentaba ir en una sola línea, pero no cabía: Ropa mujer necesita ~1.295 px y Ropa hombre ~1.490 px, y el contenedor mide ~1.180 px.
- Por eso, en cualquier computador quedaban **filtros escondidos** (en Ropa mujer no se veía "Buzos"; en Ropa hombre, "Bermudas", "Buzos" y "Ropa interior"). Con mouse no había forma cómoda de deslizar esa fila.
- Ahora, desde 821 px, la barra tiene dos filas fijas:
  - arriba, todos los tipos (si no caben, pasan a otra línea);
  - abajo, el color a la izquierda y cantidad, orden y tamaño de tarjetas a la derecha.
- En celular sigue siendo una fila que se desliza con el dedo.

**Para publicar.**
- `<head>`: descripción y etiquetas para compartir (título y descripción al pegar el enlace en WhatsApp o redes) y color de barra del navegador en claro y oscuro.
- `vercel.json`: la dirección raíz `/` abre `Da+ Lab.html` sin cambiarle el nombre al archivo. Las imágenes quedan en caché una semana.
- `.vercelignore`: a la web solo sube la página y sus imágenes. Las versiones anteriores (`original`, `v1`–`v3`) y esta bitácora quedan solo en el repositorio.

### 12:08 — Cabecera de categoría a la mitad de alto
> "cuando se selecciona una categoría, la primera sección, la que contiene el título, me parece que ocupa mucho espacio en vertical; rediseña y que su largo disminuya un 50 %"

| Ancho | Antes | Ahora |
|---|---|---|
| Computador (1024–1920 px) | ~703 px | 330–372 px |
| Tablet (768 px) | ~975 px | ~378 px |
| Celular (360–390 px) | ~833 px | 431–452 px |

**Computador**
- Miga ("Inicio / Tienda / Ropa mujer") y código de la línea ("M-01 — Diario · Oficina · Fin de semana") van **en una sola fila**.
- Título en **una línea**, más contenido: hasta 74 px, antes 168 px.
- Descripción con la nota "Productos y precios de ejemplo" justo debajo.
- Ficha compacta en una fila: etiqueta pequeña y valor al lado (PRODUCTOS **5** · DESDE **$129.000** …).
- Pestañas de categorías un poco más bajas.
- La foto queda a la derecha **con la misma altura que el texto**, pegada abajo. Sticker y dibujo plano más chicos.

**Tablet (561–900 px):** la foto acompaña al título, la descripción y la ficha, así no queda un hueco entre la descripción y la ficha.

**Celular**
- La foto pasa a ser una **miniatura al lado del título**, sin el sticker.
- Se ocultan el código de línea y la nota de ejemplo, que ya está en el pie de página.
- Las pestañas siguen deslizándose con el dedo.

Revisado en las tres categorías, en claro y oscuro, de 360 a 1920 px: sin desbordes ni errores.

### 12:24 — Rosa pastel, foto enmarcada y riel lateral de subcategorías
> "quiero que acomodes mejor la imagen de esa sección, y el color que sea más rosa pastel, algo cálido y no tan vivo. Además, cuando esté en estas categorías, que aparezca en una lateral las subcategorías (todo, camisa, pantalón, etc.) con un estilo bien original y usa SVG, una transición de aparición bien brutal, que sea flotante, que pueda hacer scroll y ésta va a seguir ahí; solo desaparece cuando vaya al inicio"

**Color de Ropa mujer**
- Pasa de magenta a un **rosa pastel cálido** (`#F6C7C0`) con texto azul tinta. La cuadrícula es blanca y suave.
- En modo oscuro es un rosa apagado (`#4A2B2D`).
- El cambio también aplica al relleno de la tarjeta "Ropa mujer" en la portada. El magenta sigue en el resto de la marca.

**Foto de la cabecera**
- Ya no queda pegada al borde: es una **tarjeta enmarcada** con borde blanco, esquinas redondeadas, un leve giro y una **sombra desplazada** en un tono más oscuro de la categoría, igual que la cruz de la portada. Las sombras son rosa en mujer, cian en hombre y azul en hogar.
- El sticker queda pegado sobre la esquina superior y el dibujo plano sobre la esquina inferior.
- Al pasar el mouse se endereza.
- En celular es una miniatura con el mismo marco.
- El título se ajusta al ancho de su columna para ir siempre en una línea en computador. Por eso el código de línea se oculta bajo 1.180 px.

**Riel lateral de subcategorías (nuevo)**
- Es una **cinta métrica retráctil**, toda en SVG:
  - arriba, la carcasa cian con el "+" de Da+, que gira como si enrollara la cinta;
  - de ella cuelga la cinta blanca con marcas y números en rojo pastel (10, 20, 30…);
  - cada subcategoría es una ficha blanca **prendida con un alfiler** dorado, con el dibujo de la prenda en el color de su producto (para "Todo", un gancho con el "+") y un contador.
- La subcategoría activa tiene borde cian y una **muesca** roja en la cinta que salta hasta ella.
- Al pasar el mouse sale una **etiqueta colgante** cian con el nombre. Al tocar la carcasa se muestran todas las etiquetas.
- **Entrada brutal:**
  - el riel entra volando desde la izquierda, girado y desenfocado, se pasa y rebota;
  - la carcasa gira varias vueltas, la cinta se desenrolla hacia abajo y cada ficha llega girando con rebote, una tras otra;
  - al final todo se sacude y sale una onda expansiva cian.
- Al cambiar de categoría las fichas vuelven a entrar. Al elegir una, la ficha hace un "sello" y la carcasa da una vuelta.
- **Flotante y fijo:** sigue ahí al hacer scroll, también en el detalle de un producto al que llegaste desde la categoría. Al tocar una ficha desde el detalle vuelves a la categoría ya filtrada.
- **Se va al volver al inicio**, con una salida rápida hacia la izquierda. Tampoco aparece en el Laboratorio, que es otra herramienta.
- Reemplaza los botones de tipo de la barra de filtros, que se ocultan para no repetirlos. Color, orden y tamaño de tarjetas siguen ahí.
- **En celular y tablet** (menos de 1.000 px) es un botón con la carcasa abajo a la izquierda. Al tocarlo, la cinta sube con todas las fichas y sus nombres, sobre un fondo oscurecido. Al elegir una se cierra; también se cierra con Esc o tocando afuera.
- En computador se deja un margen lateral para que la cinta no tape productos ni el pie de página.

| Ancho | Altura de la cabecera |
|---|---|
| 1.232–1.920 px | 347–366 px |
| 1.024 px | 374 px |
| Celular | 431–452 px |

Revisado sin errores ni desbordes en celular, tablet y computador, en claro y oscuro.

### 12:29 — Publicada en GitHub Pages
> "guarda y demás y publícala por ahora en Pages"

- Vercel tenía fallas técnicas; por ahora la página se publica en **GitHub Pages**: https://dufainder.github.io/da-lab/
- En el plan gratis, Pages solo funciona con repositorios públicos, así que `Dufainder/da-lab` pasó de privado a **público**. El código, la bitácora y el correo de los commits quedan visibles.
- `.github/workflows/pages.yml` publica solo en cada commit a `main`:
  - copia `Da+ Lab.html` como `index.html`, sin cambiarle el nombre al archivo del proyecto;
  - sube solo la página y sus imágenes, sin la bitácora ni las versiones viejas.
- `vercel.json` y `.vercelignore` se mantienen por si más adelante se vuelve a Vercel.


## 7 de diciembre de 2026

### 07:59 — Riel de tipos rediseñado: panel limpio con nombres
> "el submenú quedó horrendo y muy pegado al contenido. Rediseña, haz algo más profesional, no exageres con los SVG y acompáñalos con el nombre de cada prenda"

Se quitó la cinta métrica con fichas, chinches, etiquetas colgantes y la carcasa. En su lugar:
- **En computador** (desde 1.180 px) es un panel blanco flotante, con esquinas redondeadas y sombra suave. Arriba dice "Filtra por tipo" y el nombre de la categoría.
- **Cada fila** tiene un icono de línea fino (un solo trazo, del color del texto), el nombre de la prenda y la cantidad. Todo, Vestidos, Blusas, Pantalones, Faldas, Buzos, Camisas, Camisetas, Bermudas, Ropa interior, Mantas, Cojines, Tazas y Toallas tienen su propio icono.
- **La elegida** queda sobre una píldora tinta, como el menú de arriba, con el icono en cian. La píldora se desliza de una fila a otra al cambiar.
- **Más aire con el contenido:** hay 44 px entre el panel y los productos. El contenido se corre lo justo para que nada quede debajo; en pantallas anchas el panel usa el margen que ya sobraba y los productos no se mueven.
- **Entrada más sobria:** el panel entra deslizándose desde la izquierda, las filas aparecen en cascada y la píldora se abre en la elegida. Sin giros ni sacudidas.
- **En celular y tablet** es un botón abajo a la izquierda que dice qué tipo estás viendo (por ejemplo "Tipo · Pantalones", con su icono). Al tocarlo se abre la misma lista encima, se cierra al elegir, con Esc o tocando afuera.
- En celular, el pie de página y los avisos suben un poco para que el botón no los tape.
- Sigue apareciendo en las categorías y en el detalle de un producto, y se va al volver al inicio.

Revisado en 390, 1.024, 1.180, 1.366 y 1.920 px, en claro y oscuro, con "reducir movimiento" y en el detalle de producto. Sin errores ni desbordes.


## 8 de diciembre de 2026

### 17:50 — Subcategoría de ropa interior para mujer y hombre
> "agrega la subcategoría interior (íntima) para hombre y mujer"

- **Hombre** ya tenía la subcategoría "Ropa interior" con el Bóxer Da+ x3; se deja igual.
- **Mujer** estrena "Ropa interior" con un producto nuevo, el **Conjunto Brisa**: bralette sin varillas y panty de tiro medio.
  - Cuesta $99.000, viene en arena, magenta y tinta, en tallas XS a XL, y lleva la etiqueta "Nuevo".
  - Tiene su dibujo de ficha técnica (bralette arriba, panty abajo, con el Da+ en el elástico) y su icono de línea en el riel.
- Va al final de la lista de productos para no cambiar las referencias de los demás. Su referencia es M-01-16.
- Las descripciones de ambas categorías ahora mencionan la ropa interior. Mujer pasa a 6 productos, "desde $99.000", y la tienda a 16.
- **Fotos provisionales:** `img/ai/conjunto-brisa.webp` y `-2.webp` son ilustraciones planas sobre fondo de estudio, hechas aquí mismo. Hay que cambiarlas por fotos reales o de Flow, con el mismo nombre de archivo.

Revisado en computador y celular: el riel, el filtro, la tarjeta y el detalle muestran el producto nuevo.


### Sombra cian quieta en el giro de la cruz
> "con respecto a la animación de la cruz de la página de inicio, quiero que la sombra cian de la cruz no gire, solo gira la blanca que es donde se muestran las imágenes del carrusel"

- Al cambiar de foto, solo gira la cruz blanca con la imagen; la sombra cian se queda quieta detrás.
- La sombra ya no sube por delante de las herramientas de las esquinas durante el giro: siempre está en la misma capa.
- Al terminar el giro todo queda igual que antes, porque la cruz es la misma cada 90°.

Revisado con capturas a mitad del giro.


### Riel de tipos más grande, más separado y que se esconde en el pie de página
> "en el menú de las subcategorías, hazlo más grande, un poquito más alejado del contenido y que sea dinámico: cuando se llegue al final de la página desaparezca; si se vuelve a hacer scroll hacia arriba, al contenido, vuelve a aparecer"

- **Más grande en computador:**
  - el panel pasa de 188 a 216 px de ancho;
  - las filas pasan de 38 a 46 px de alto;
  - texto de 15,5 px e iconos de 24 px;
  - el título de la categoría pasa a 19 px.
- **Más separado:** 64 px entre el panel y los productos, antes 44.
- **En celular:**
  - el botón crece a 58 px de alto;
  - las filas de la lista pasan a 48 px;
  - el texto pasa a 16 px.
- **Se esconde al llegar al pie de página:**
  - cuando el pie asoma 120 px, el panel se va hacia la izquierda (en celular, el botón baja);
  - al volver a subir regresa con un pequeño rebote;
  - si la lista estaba abierta en el celular, se cierra;
  - mientras está escondido no recibe el foco del teclado.
- Como el riel ya no tapa el pie de página, el pie vuelve a su alineación normal, sin el margen extra que tenía.

Revisado en 360, 390, 768, 1.024, 1.180, 1.366 y 1.920 px, en claro y oscuro: sin desbordes ni imágenes rotas. En una página corta (un solo producto filtrado en 1.920 px) el riel no se esconde antes de tiempo.


### El sticker "De ti, da todo" en la foto de cada categoría
> "en las categorías, en la imagen de la primera sección, cambia la cruz que gira en la esquina superior derecha de esas imágenes por el SVG y que este gire"

- El sello redondo con la cruz que giraba arriba a la derecha de la foto se reemplazó por el **sticker "De ti, da todo"** del cliente (`img/sticker-da.svg`), el mismo de la portada.
- Gira despacio, una vuelta cada 24 segundos como en la portada. La sombra no gira; solo el sticker.
- Al entrar a la categoría aparece con un giro corto y un pequeño rebote.
- Se ve en computador (84–118 px) y ahora también en celular y tablet (48–72 px); el sello anterior se ocultaba en pantallas pequeñas.
- Es una copia del sticker de la portada con sus propios ids, así los degradados de los dos no se mezclan.
- Con "reducir movimiento" el sticker queda quieto.


## 10 de diciembre de 2026

### Categorías: tallas XS a L en las tarjetas, cabecera sin pastillas y selector de categoría en el riel
> "en las visuales de categorías vamos a mejorar la sección principal: por ahora cada prenda va a tener 3 colores distintos, tallas de XS a M"
> "pero la talla va hasta la L"
> "además quita las subcategorías al final de la sección inicial, no es necesario, y en el menú lateral que se pueda seleccionar la categoría en el título; haz algo novedoso"

**Tallas XS, S, M y L**
- Toda la ropa va ahora de XS a L, antes XS a XL. Esto aplica al detalle del producto, al Laboratorio, a la guía de tallas (se quitó la columna XL) y a la cabecera ("Tallas XS–L"). Hogar sigue con talla única.
- Cada prenda tiene sus 3 colores; ya los tenían y no se cambiaron.
- **En cada tarjeta** hay una fila con los 3 colores a la izquierda y las tallas XS · S · M · L a la derecha, como pastillas pequeñas. En celular las tallas bajan a una segunda línea. En Hogar dice "Talla única".
- El **+** de la tarjeta agrega la talla y el color elegidos; antes siempre agregaba M.
- La talla se recuerda entre la tarjeta y el detalle, en los dos sentidos.
- Los conjuntos guardados del Laboratorio con una talla que ya no existe pasan a M.

**Cabecera de categoría sin las pastillas**
- Se quitaron las pastillas "Ropa mujer · Ropa hombre · Hogar · Toda la tienda" del final de la cabecera, que queda más baja. Para cambiar de categoría están el menú de arriba y el nuevo selector del riel.

**Selector de categoría en el título del riel**
- El título del panel ("Ropa mujer") ahora es un botón. Lleva una crucecita del color de la categoría: rosa, tinta o azul.
- **Al tocarlo,** la lista de tipos se desenfoca y las tres categorías salen **como fichas que se reparten**: caen girando una tras otra y quedan un poco torcidas. Cada ficha tiene los colores de la cabecera de su categoría y su sombra desplazada, como la foto enmarcada. Al pasar el mouse se enderezan. La categoría actual va con borde cian.
- **Al elegir otra,** la página va a esa categoría, el nombre del título sube como un rodillo y la crucecita gira 90°, como la cruz de la portada.
- Se cierra con Esc, tocando afuera o eligiendo la misma categoría. En celular funciona igual dentro de la lista que se abre con el botón.
- El panel pasa a 228 px de ancho para que "Ropa hombre" quepa completo.

Revisado en 360, 390, 768, 1.024, 1.180, 1.366 y 1.920 px, en claro y oscuro: sin desbordes ni imágenes rotas. El + agrega la talla y el color elegidos, y la talla queda igual en la tarjeta y el detalle.


### Tres colores por categoría, no seis
> "dije 3 colores, ¿por qué aparecen 6?"

Cada prenda tenía 3 colores, pero no los mismos en todas, así que la categoría juntaba 6 en el filtro y en "Colores 6". Ahora cada categoría tiene **una sola paleta de 3 colores** y todas sus prendas vienen en esos 3:

| Categoría | Colores | Por qué |
|---|---|---|
| Ropa mujer | Arena, Hielo, Tinta | son los colores de todas sus fotos |
| Ropa hombre | Arena, Hielo, Gris | coinciden con las fotos (el buzo es gris) |
| Hogar | Arena, Hielo, Magenta | coinciden con las fotos (la toalla es magenta) |

- El primer color de cada prenda es el de su foto, así la tarjeta muestra la foto con el nombre de color correcto.
- El sticker de la camisa en la cabecera de hombre pasa de cian a arena.
- La segunda imagen provisional del Conjunto Brisa ahora muestra arena, hielo y tinta; antes mostraba magenta.
- Lo guardado en el carrito con un color que ya no existe pasa al primer color de la prenda; con una talla que ya no existe (XL) pasa a M.
- El Laboratorio arranca con la Blusa Aire en hielo y la Falda Ola en tinta.


### Tallas de S a L
> "las tallas son de S a L"

- La ropa va ahora en **S, M y L**: se quitó XS. Esto aplica a las tarjetas, al detalle, al Laboratorio y a la cabecera ("Tallas S–L").
- La guía de tallas quedó con las columnas S, M y L.
- Lo guardado en el carrito o en "Tus conjuntos" con talla XS pasa a M.


### Cabecera de categoría: sin "Colores" y "Desde $35.000" en todas
> "ahora quita la parte que dice colores en la sección inicial de la visual de cada categoría. Solo quedan productos, desde 35 mil para todo, y tallas"

- La cabecera de cada categoría muestra solo **Productos**, **Desde** y **Tallas**; se quitó "Colores". En celular los tres datos caben ahora en una sola línea.
- "Desde" dice **$35.000** en las tres categorías. Es un valor fijo (`DESDE` en el código), ya no se calcula del producto más barato.
- Ojo: hoy ningún producto cuesta $35.000. Los más baratos son $99.000 en mujer, $79.000 en hombre y $49.000 en hogar.
- El filtro de color de la barra de abajo sigue igual, con sus 3 colores.


### Tallas de S a XL
> "pon la talla hasta XL"

- La ropa va ahora en **S, M, L y XL**. Esto aplica a las tarjetas, al detalle, al Laboratorio y a la cabecera ("Tallas S–XL").
- La guía de tallas recupera la columna XL.
- Las cuatro tallas caben junto a los colores en las tarjetas de computador; en celular van en la segunda línea.


## 13 de diciembre de 2026

### Pedidos por WhatsApp
> "deja también links a mensajes al whatsapp" (en la tienda web)

Los botones abren el chat del WhatsApp Business de Da+ (**300 118 3534**) con el mensaje ya escrito; el cliente solo toca enviar.

- **Detalle del producto:** botón verde **Pedir por WhatsApp**, debajo de "Agregar al carrito". El mensaje lleva la prenda, el color, la talla, la cantidad, el precio, la referencia y el enlace al producto. Si el cliente cambia el color, la talla o la cantidad, el mensaje se actualiza.
- **Carrito → Finalizar compra:** botón **Enviar pedido por WhatsApp** con la lista completa, el subtotal, el envío y el total. El aviso cambia a "El pago en línea todavía no está conectado: envíanos el pedido por WhatsApp y te confirmamos el pago y el envío". Tocar el botón no cierra el carrito.
- **Pie de página:** en "Ayuda" aparece **WhatsApp 300 118 3534**, que abre el chat con "Hola Da+, quiero información".
- El número y la dirección de la tienda están arriba en el código (`WA` y `SHOP`). El enlace al producto usa la dirección desde donde se abre la tienda; si se abre como archivo local, usa la de GitHub Pages.

## 20 de diciembre de 2026

### Camiseta Trazo: el cliente elige el color de la tela y de las costuras
> "quiero que mapees el color y las costuras, para que en la página para esta prenda en hombre en específico el usuario tenga una paleta de colores distintos, para las costuras y para el color [de la tela] que él pueda jugar con él y tener todas las opciones de colores"

La **Camiseta Ritmo** se reemplazó por la **Camiseta Trazo**: camiseta deportiva negra con costuras cian, **$89.000**. Las fotos son las del cliente, frente y espalda.

- **Mapeo de la prenda.** Un script (Python con PIL y numpy) separa cada foto en cuatro capas. No hubo que dibujar máscaras a mano:
  - silueta de la prenda;
  - costuras (el cian);
  - sombra de las arrugas;
  - brillo de la tela.

  Hubo tres ajustes:
  - se suavizó el grano del negro para que las telas claras no salieran manchadas;
  - las puntadas del centro de la costura se rellenaron;
  - se quitó el reflejo cian que la foto tenía junto a las costuras.
- **Pintar en vivo con SVG.** La tela y la costura son rellenos de color recortados por máscaras SVG. Encima van la sombra (multiplicar) y el brillo (trama). El cambio de color se anima. En telas claras la sombra se suaviza para que no parezcan plateadas. Se usan máscaras SVG y no CSS porque Chrome bloquea las máscaras CSS cuando la página se abre como archivo local; así funciona igual con doble clic y en GitHub Pages.
- **"Hazla tuya", en la página de la prenda.** Tiene:
  - una fila **Tela** y una fila **Costuras**, cada una con 17 colores: los de la casa, más negro, blanco, rojo, naranja, amarillo, verde, verde lima, azul rey, azul marino, morado y rosado;
  - un botón **+** para cualquier otro color ("Color libre #3A7BD5");
  - **Sorpréndeme** (siempre con contraste entre tela y costura), **Volver al original** y **Compartir diseño**.

  Las miniaturas **Frente** y **Espalda** también cambian de color. Con el mouse encima se puede hacer zoom.
- **Enlace con la combinación:** `#producto-camiseta-trazo?tela=d7263d&costura=ffd23f`. Quien lo abre ve esa misma camiseta.
- **Carrito y WhatsApp.** Cada combinación va en su propia línea, con dos puntos de color y una miniatura de la camiseta pintada. El mensaje dice, por ejemplo, "tela Rojo (#D7263D), costuras Amarillo (#FFD23F)". Desde la tarjeta o desde el Laboratorio se agrega con la tela elegida y costuras cian.
- **Nombre viejo.** Los enlaces, carritos y conjuntos guardados con `camiseta-ritmo` pasan solos a la Camiseta Trazo. En la tienda y en el Laboratorio aparece con 3 colores destacados (Negro, Gris y Hielo). "Negro" se agregó a los colores de la tienda.
- **Fotos de la tarjeta:** `img/ai/camiseta-trazo.webp` y `-2.webp`. Son la camiseta original sin fondo. Las fotos de la Camiseta Ritmo siguen en `img/ai/` por las copias viejas.

### Camiseta Trazo: sombras con el color, 3 colores estándar y foto para WhatsApp
> "podemos hacer un mejor tratamiento, que las sombras se vean más natural al color seleccionado. … para cada prenda se manejan 3 colores estándar. En la web el usuario debe escoger personalizar, para escoger colores. La camisa vale 60 mil color estándar y 80 mil personalizada, que al escribir al WhatsApp es posible que en el mensaje se incluya imagen del producto?"

- **Sombras con el color.** Antes la sombra era un gris que se multiplicaba sobre el color, así que el amarillo y el verde lima se veían sucios (oliva) en los pliegues. Ahora:
  - **Mapa de luz.** Las capas de sombra y brillo se cambiaron por un **mapa de luz** por vista (`*-luz.webp`, sin pérdida). Guarda cuánta luz recibe cada punto, en escala logarítmica, y está más suavizado para quitar el grano del negro de la foto.
  - **Rampa por color.** Cada color elegido se vuelve una rampa, calculada en OKLab:
    - en la sombra, el mismo color más profundo, que pierde poco croma;
    - con un leve giro de tono lejos del amarillo: amarillo → ámbar, lima → verde, cian → azul, rojo → carmesí;
    - en telas casi neutras, la sombra se enfría un poco;
    - en la luz, un poco más claro.
  - **Contraste igual.** Se conserva el contraste de la versión anterior.
  - **En la página.** La rampa se aplica con un filtro SVG (`feComponentTransfer`), así sigue funcionando al abrir el archivo local. Al cambiar de color, la rampa se anima.
  - **Verificación.** La misma cuenta está en el script de Python con el que se ajustó: las rampas de la página y las de Python dan exactamente lo mismo.
- **3 colores estándar, $60.000:**
  - Negro con costuras cian
  - Tinta con costuras magenta
  - Hielo con costuras tinta

  Son las muestras de la tarjeta y de la página, con un anillo del color de la costura. En el producto: `c` es la tela, `cos` la costura, `p` el precio estándar y `pp` el personalizado.
- **Personalizar, $80.000.** El botón **Personalizar** abre "Hazla tuya" (la paleta, el color libre, Sorpréndeme y Compartir diseño). **Volver a los estándar** lo cierra.
  - El precio cambia en vivo y dice "Color estándar" o "Personalizada".
  - Si la combinación personalizada es igual a una estándar, vale $60.000.
  - Un enlace con colores que no son estándar abre la página con Personalizar abierto.
- **Carrito y pedido.** Cada línea cobra su precio:
  - el estándar dice "color estándar, Negro con costuras cian";
  - la personalizada dice "personalizada, tela Rojo (#D7263D), costuras Blanco (#FFFFFF)".

  Lo guardado de antes pasa solo al esquema nuevo. La Camiseta Ritmo toma el color estándar de su tela.
- **Foto del diseño para WhatsApp.** Un enlace `wa.me` solo lleva texto. Por eso, en el celular (donde el navegador deja compartir archivos) aparece **Enviar con foto del diseño**:
  - La página arma una imagen de 1080 × 1080 con frente y espalda, el nombre, la tela, las costuras, la talla y el precio. Usa las mismas rampas, en un canvas.
  - Abre el menú de compartir del sistema con esa foto y el pedido escrito. El cliente elige WhatsApp y el chat de Da+.
  - El texto también queda copiado, por si WhatsApp no lo pega.
  - En el carrito, al revisar el pedido, **Enviar con fotos del diseño** manda una foto por cada camiseta.
  - La foto se prepara antes del clic, porque el navegador solo deja abrir el menú justo después de tocar.
  - En computador y al abrir el archivo local el botón no aparece. Ahí queda **Pedir por WhatsApp**, con el enlace al diseño exacto.

### Camiseta Trazo: foto con modelo en la galería, también de colores
> "podemos incluir esta imagen en la galería de camisa trazo, debe hacérsele nuevo mapeo y que también cambien de color, incluido la pantaloneta que medio se ve en el modelo"

- **Galería.** Ahora tiene cuatro vistas: Frente, Espalda, **En el modelo** y Ficha técnica. La foto con modelo muestra frente y espalda.
- **Qué se pinta.** La camiseta, las costuras y la **pantaloneta**. La pantaloneta toma el color de la tela para que se vea como conjunto. Piel, pelo, barba, reloj y fondo quedan como en la foto.
- **Mapeo** (Python, sin máscaras a mano). La ropa es lo oscuro y sin color: la piel tiene color aunque esté en sombra.
  - Se hace crecer desde puntos dentro de la camiseta y la pantaloneta, así lo que no está conectado (pelo, barba, reloj) queda fuera. La cabeza y el reloj además se excluyen por zona.
  - Se rellenan los brillos grises de la tela que tocan el borde de la manga.
  - El borde es suave: se calcula cuánto del píxel es tela frente al lado claro vecino.
  - El mapa de luz se rellena junto al borde y junto a las costuras, para que la piel o el fondo no aclaren la tela.
- **Capas:**
  - `modelo-foto.webp`: la foto base;
  - `modelo-ropa.webp`: la máscara de la ropa;
  - `modelo-costura.webp`;
  - `modelo-luz.webp`.
- **Cómo se pinta.** Igual que las otras vistas: un SVG con la foto debajo y, encima, la ropa pintada con las mismas rampas. Funciona también como archivo local.
- **Telas claras.** En blanco y hielo la sombra se suavizó un poco más (en todas las vistas) para que no se vean satinadas ni metálicas.

### Camiseta Trazo: las puntadas de la ficha técnica toman el color de la costura
> "quiero que la última, la ficha técnica, además del color de la camisa, en las puntadas el color que se escoge en la costura"

- **Ficha técnica** (la última vista de la galería y su miniatura). Las puntadas del dibujo plano usan el color de costura elegido, sea estándar o personalizado. Al cambiar de color se actualizan junto con la tela.
  - Antes iban en un gris neutro, claro u oscuro según la tela.
  - Ahora son un poco más gruesas (1,6 en vez de 1,2) para que se lea el color.
- **Tarjeta de la tienda.** El dibujo de la Camiseta Trazo también pinta las puntadas con la costura del color estándar (`p.cos`).
- **Cómo.** `art()` recibe un quinto parámetro, `cos`, el color de costura (nombre de `COL` o hex). Sin él todo queda como antes, así que los demás productos no cambian.
- **Probado** en Chrome con la página servida en local:
  - Negro con puntadas cian, Hielo con puntadas tinta y Tinta con puntadas magenta;
  - los demás productos siguen con la puntada neutra (1,2);
  - sin errores en la consola.
- Guardado en el commit de los nuevos colores estándar.

### Camiseta Trazo: la foto del modelo se ve entera
> "la imagen del modelo quita zoom inicial que se ve más completo el modelo"

- **Antes.** En la vista "En el modelo", la foto (1000 × 1094) se recortaba para llenar el marco 4:5 (`preserveAspectRatio="xMidYMid slice"`). Se perdían los costados: el brazo izquierdo del modelo de frente y el derecho del de espalda.
- **Ahora.** La vista grande usa `meet`: se ve la foto completa. Lo que sobra del marco arriba y abajo toma el blanco del fondo de la foto (`.pm-foto{background:#FEFEFE}`), así no se nota la franja.
  - `teeStack()` recibe un tercer parámetro, `entera`, que solo usa la vista grande.
  - La miniatura sigue recortada para que llene su cuadro.
  - El zoom al pasar el mouse (×1,8) no cambia.
- **Probado** en Chrome con la página servida en local:
  - Negro con costuras cian y Hielo con costuras tinta;
  - la ropa sigue pintada sobre la foto completa, sin corrimientos;
  - sin errores en la consola.
- Guardado en el commit de los nuevos colores estándar.

### Camiseta Trazo: el estándar Tinta/Magenta pasa a Negro con costuras verde salvia
> "cambia el estándar tinta magenta por este …#producto-camiseta-trazo?tela=141414&costura=4d8f6d"

- **Estándares ($60.000):**
  - Negro con costuras cian
  - **Negro con costuras verde salvia** (`#4D8F6D`)
  - Hielo con costuras tinta
- **Verde salvia** es un color de la casa nuevo, en `COL` y en la paleta de Personalizar (18 colores).
- **Nombres en la tarjeta y el Laboratorio.** Como dos estándar comparten la tela negra, muestran tela y costura, por ejemplo "Negro/verde salvia" (`colName()`), y la muestra lleva el anillo de la costura (`colBg()`). Los demás productos siguen igual.
- **Filtro de Ropa hombre.** El filtro de color vuelve a Arena, Hielo, Gris y Negro, porque ya no hay tela Tinta.
- **Carritos guardados.** Lo que estaba guardado como Tinta con magenta ahora cuenta como personalizada.
- **Probado:**
  - página, precio, carrito y pedido por WhatsApp;
  - tarjeta y Laboratorio;
  - sin errores en la consola.

### Camiseta Trazo: el estándar claro pasa a Blanco con costuras azul rey
> "y este el estándar para el color blanco …#producto-camiseta-trazo?tela=ffffff&costura=2747b8"

- **Estándares ($60.000):**
  - Negro con costuras cian
  - Negro con costuras verde salvia
  - **Blanco con costuras azul rey** (`#FFFFFF` / `#2747B8`)

  Reemplaza a Hielo con costuras tinta.
- **Colores de la casa nuevos.** "Blanco" y "Azul rey" entran en `COL`. Los dos ya estaban en la paleta de Personalizar.
- **Filtro de Ropa hombre.** El filtro de color suma Blanco: Arena, Hielo, Gris, Negro y Blanco.
- **Probado:**
  - página y precio;
  - vista en el modelo;
  - tarjeta;
  - sin errores en la consola.

## 22 de diciembre de 2026

### Bóxer Trazo: tela y costuras a gusto, como la camiseta
> "Ahora quiero incluir estos boxers, misma temática y todo que la camisa. Que se pueda escoger colores y costura"

- **Reemplaza al Bóxer Da+ x3.** Los enlaces, carritos y conjuntos guardados con `boxer-da` pasan a `boxer-trazo`. Lo viejo del carrito queda en el primer color estándar.
- **Precio:** $35.000 en color estándar y $45.000 personalizado.
- **Estándares** (los pidió el cliente):
  - Negro con costuras vino tinto, que es el de la foto;
  - Vino tinto con costuras negras;
  - Azul oscuro con costuras blancas.
- **Colores nuevos:**
  - "Vino tinto" (`#9A132B`) sale del color de las costuras de la foto. Entra en `COL` y en la paleta.
  - "Azul marino" (`#1F2A56`) de la paleta pasa a llamarse "Azul oscuro", como lo dijo el cliente.
- **La pretina no se pinta** (cambió después: ver la entrada siguiente). El cliente aclaró que "GOOD DEVIL" es el elástico comercial que usan, no otra marca. Por eso el elástico va en una capa aparte (`frente-fijo.webp`), debajo de la prenda pintada, y queda tal cual en todos los colores. La franja de puntadas justo debajo del elástico sí toma el color de las costuras.
- **Mapeo** (script `boxer.py` en el scratchpad). Es igual que la camiseta, con tres diferencias:
  - la costura se detecta por el rojo;
  - el borde del elástico se encuentra columna por columna: es la última franja roja densa y horizontal;
  - las letras blancas de la etiqueta se rellenan como prenda.
- **Varias prendas personalizables.** El código pasó de una sola camiseta a una tabla `CUSTOM`. Cada prenda tiene:
  - alto de sus capas;
  - vistas, cada una con su máscara;
  - foto de fondo, que usa el modelo de la camiseta;
  - parte fija, que usa el elástico del bóxer;
  - género del texto: "Hazla tuya / Personalizada" en la camiseta y "Hazlo tuyo / Personalizado" en el bóxer.

  `teeStack`, la foto para WhatsApp, el carrito y la galería leen de esa tabla. Al pasar de una prenda a otra, la combinación arranca en el color estándar elegido.
- **Galería del bóxer:** Frente y Ficha técnica. Solo hay una foto.
- **Foto para WhatsApp:** con una sola vista, va el frente grande y centrado.
- **Gramática.** Los estándares dicen "costuras negras" y "costuras blancas", no "costuras negro".
- **Fotos de la tarjeta:** `img/ai/boxer-trazo.webp` es el bóxer sin fondo; `-2` es un detalle del centro (cambiaron después: ver la entrada siguiente). Las de `boxer-da` se quedan por las copias viejas.
- **Probado:**
  - los 3 estándares, Personalizar ($45.000) y el mensaje de WhatsApp;
  - carrito con dos combinaciones: subtotal $80.000 + envío $12.000 = $92.000;
  - el enlace viejo `#producto-boxer-da`;
  - la tarjeta y el filtro de Ropa hombre;
  - la foto para WhatsApp;
  - celular en modo oscuro;
  - la camiseta sigue igual: 4 vistas, foto con frente y espalda;
  - sin errores en la consola.

### Bóxer Trazo: elástico liso, negro o blanco
> "hazlo neutro de un solo color, negro y blanco, agrega esa opción de color solo en el elástico"

- **El elástico queda liso, sin letras ni la cara roja de adentro.** Se pinta de un solo color y se hizo con el mapeo de color, no con Flow, para que la foto no cambie de forma y las máscaras sigan calzando.
  - Capa nueva `frente-pretina.webp`, que se pinta con la rampa de la tela.
  - `frente-fijo.webp` ahora es solo la etiqueta (talla y composición) y va encima de todo.
- **Luz del elástico** (`boxer.py`):
  - Se quitaron las letras y las puntadas de adentro, rellenando con los vecinos.
  - La cara de adentro y la de afuera se promedian por separado, con un radio amplio. Así el elástico blanco no se ve manchado por el tejido.
  - El borde de arriba de la cara de afuera va unos 80 px sobre la franja de puntadas. Ahí se marca con un brillo leve, y adentro, justo encima, con una sombra.
- **Opción "Elástico"** en la página del bóxer: Negro o Blanco, debajo de Color. No cambia el precio.
  - El elástico va en el enlace (`&elastico=ffffff`), en el carrito (un tercer punto de color), en el pedido por WhatsApp (", elástico blanco") y en la foto del diseño.
  - Un mismo bóxer con distinto elástico queda en líneas aparte del carrito.
  - Los colores estándar, Personalizar y Sorpréndeme no tocan el elástico.
- **Ficha técnica:** la pretina del dibujo va lisa, del color del elástico.
- **Fotos de la tarjeta, salidas del mismo render:**
  - `boxer-trazo.webp`: negro con costuras vino tinto y elástico negro;
  - `-2`: azul oscuro con costuras blancas y elástico blanco.
- **Probado:**
  - elástico negro y blanco con los tres estándares y con uno personalizado;
  - el enlace con `elastico=`;
  - el carrito con dos elásticos: subtotal $70.000 + envío $12.000 = $82.000;
  - la foto para WhatsApp;
  - la camiseta, que no tiene elástico, sigue igual;
  - sin errores en la consola.

## 28 de diciembre de 2026

### 22:08 — Sin carrito por ahora: se pide solo por WhatsApp
> "por ahora quiero que quites la opción de agregar al carrito. y deja pedir por whatsapp"

- **Interruptor `CART_ON`** (arriba en el código, junto a `waUrl`). Está en `false`. Con `true` vuelve todo como antes: el carrito y los botones de agregar. El código del carrito no se borró.
- **Cabecera:** ya no se ve el botón del carrito. Lo que alguien tuviera guardado en el carrito sigue en su navegador, sin mostrarse.
- **Tarjetas:** el "+" pasó a ser un botón verde de WhatsApp. El mensaje lleva el color y la talla que tenga la tarjeta en el momento del toque. En la camiseta y el bóxer va el color estándar elegido y, en el bóxer, el elástico negro.
- **Página del producto:** se quitó "Agregar al carrito". Quedan la cantidad y "Pedir por WhatsApp", en la misma fila en computador y una debajo de otra en el celular.
- **Laboratorio:** "Agregar conjunto" pasó a ser "Pedir por WhatsApp". El mensaje lleva las dos prendas con su color y talla, el total, las referencias y el enlace al conjunto. El paso 4, "Llévatelo", se marca al tocarlo.
- **Tus conjuntos:** "Agregar" pasó a ser "Pedir", con el mismo mensaje del conjunto guardado.
- **Mensajes:** el de la página del producto quedó igual. Ahora lo arma `oneMsg`, que también usa la tarjeta; el del conjunto lo arma `lookMsg`.
- **Probado:**
  - los mensajes de las 16 tarjetas;
  - una tarjeta después de cambiarle el color y la talla (bóxer azul oscuro talla L, buzo arena talla XL);
  - la página del bóxer y de la camiseta;
  - el Laboratorio con la camiseta y un pantalón XL: total $239.000;
  - un conjunto guardado;
  - celular a 360 px;
  - sin errores en la consola.

### 22:16 — Laboratorio escondido hasta que haya más prendas
> "por ahora oculta la función de laboratorio, lo implementaremos cuando se tenga gran variedad de productos"

- **Interruptor `LAB_ON`**, junto a `CART_ON`. Está en `false`. Con `true` vuelve todo; el Laboratorio no se borró.
- **Lo que se esconde:**
  - "Laboratorio" en el menú de arriba;
  - "Arma tu conjunto" en la portada, donde queda solo "Comprar ahora";
  - la tarjeta "Arma tu conjunto" dentro de la tienda y de cada categoría;
  - la tarjeta "Laboratorio" en "Más de Da+", donde quedan las otras dos categorías en dos columnas;
  - "Combínalo en el Laboratorio" en la página del producto;
  - el enlace del pie de página.
  Los elementos fijos llevan `data-lab-only` y se esconden al arrancar.
- **Enlaces viejos** a `#laboratorio`: abren el inicio y la dirección queda limpia.
- **Descripción de la página** (`<meta name="description">`): dice "Pide por WhatsApp." en lugar de "Arma tu conjunto en el laboratorio.". Al volver a activar el Laboratorio hay que cambiarla a mano.
- **Error que venía de antes, corregido:** el menú lateral de categorías fallaba al entrar desde una categoría a la camiseta o al bóxer con los colores en el enlace (`#producto-camiseta-trazo?tela=…`). Buscaba el producto con todo y los colores, y el error cortaba el resto de la carga.
- **Probado:**
  - inicio, tienda, las tres categorías y la página de producto: no queda ningún enlace al Laboratorio;
  - `#laboratorio` y un conjunto compartido, al cargar y desde otra página;
  - el paso de categoría a camiseta y bóxer personalizados;
  - sin errores en la consola.

### 22:28 — Camiseta Trazo: el estándar claro pasa a Azul rey con costuras blancas, con fotos reales
> "usa estas imágenes para nuestra camisa estándar, ya va a ser azul rey con costuras blancas, reemplaza el otro que es inverso a este"

- **Estándares ($60.000):**
  - Negro con costuras cian
  - Negro con costuras verde salvia
  - **Azul rey con costuras blancas** (`#2747B8` / `#FFFFFF`)

  Reemplaza a Blanco con costuras azul rey. Lo que estaba guardado en blanco con azul rey ahora cuenta como personalizada.
- **Fotos del cliente** (frente y espalda, 1199 × 1312). Tienen la misma forma que las capas de pintar: coinciden en un 97,7 %, sin corrimiento. La tela de la foto es `#1F3FB7`, casi el azul rey de la casa.
  - **Recorte** (script `recorte.py` en el scratchpad, con PIL y numpy). Se quita el fondo blanco que toca el borde de la foto y se deja suave el borde de la prenda. Las puntadas blancas de adentro no se tocan. A los píxeles del borde se les quita el blanco del fondo. Quedan a 1000 × 1094, del tamaño de las capas.
  - **Archivos:** `img/custom/camiseta-trazo/frente-azul.webp` y `espalda-azul.webp`.
- **Dónde se ven las fotos reales:**
  - en la galería, Frente y Espalda y sus miniaturas. Al elegir esa combinación la foto aparece encima de lo pintado y al cambiar de color se va (`.tee-real`). También sale si alguien arma el mismo azul con blanco en Personalizar;
  - en la foto del diseño para WhatsApp (`teeView`).

  La vista "En el modelo" y la ficha técnica se siguen pintando con el color.
- **Cómo se configura:** `CUSTOM[...].real` asocia una combinación (`'#tela|#costura'`) con el sufijo del archivo. Las vistas que tienen foto llevan `real: true`. Sirve para sumar fotos de otras combinaciones más adelante.
- **Foto de la tarjeta al pasar el mouse** (`img/ai/camiseta-trazo-2.webp`): ahora es el frente azul rey, con el mismo encuadre que la negra. Antes era la espalda negra con cian, que sigue en git.
- **Filtro de Ropa hombre:** Azul rey reemplaza a Blanco (Arena, Hielo, Gris, Negro, Azul rey, Vino tinto, Azul oscuro). El filtro Azul rey muestra la camiseta.
- **Probado:**
  - los tres estándares en la página: la foto real aparece solo con el azul;
  - Personalizar con tela roja ($80.000) y luego azul rey con blanco a mano ($60.000, con foto);
  - el mensaje de WhatsApp y la foto del diseño, azul y negra;
  - la tarjeta y el filtro;
  - sin errores en la consola.

### 23:12 — Producto nuevo: Camiseta Dúo, con el color del cuerpo y el de las mangas a elección
> "ahora quiero agregar un nuevo producto, este ya se escoge el color de las mangas y el de la camisa. mapéalos para aplicar también lo de cambio de color."

- **Producto** `camiseta-duo`, en Ropa hombre → Camisetas. El nombre, los precios, la descripción y las combinaciones 2 y 3 son propuesta, por confirmar.
  - Estándar, $60.000: Blanco con mangas rojas (la de la foto), Blanco con mangas azul rey, Negro con mangas blancas.
  - Personalizada, $80.000: cualquier color para el cuerpo y para las mangas.
  - `Rojo` (`#D7263D`) entra a los colores de la casa. Ya estaba en la paleta de Personalizar.
  - Las referencias de los productos que siguen en la lista suben un número (el Pantalón Chino pasa de H-02-08 a H-02-09).
- **Mapeo** (script `mapeo.py` en el scratchpad, con PIL y numpy), de las dos fotos del cliente:
  - las mangas se separan por lo rojo de la foto, y la silueta, del fondo gris;
  - las sombras se sacan de cada zona por aparte y con más contraste, para que se noten también en colores oscuros;
  - Blanco con mangas rojas muestra la foto real (`real`), igual que el azul rey de la Trazo.
- **Código:**
  - `CUSTOM[...].zonas`: nombre de las dos partes. Aquí "Cuerpo" y "Mangas" en lugar de "Tela" y "Costuras", en Personalizar, el mensaje de WhatsApp y la foto del diseño;
  - `CUSTOM[...].z2: 'tela'`: la segunda parte se sombrea como tela y no como hilo;
  - `ft: 'raglan'` y `artT(p)`: dibujo propio en la ficha técnica, con las mangas del color elegido.
- **Bordes:** salían rayitas y puntitos sueltos en hombros, cuello y axilas. Eran dos cosas:
  - Chrome dibuja mal un filtro con máscara dentro de un grupo con otra máscara. Por eso aquí el cuerpo y las mangas llevan cada uno su máscara, sin anidar. La Trazo y el Bóxer siguen como estaban;
  - en el borde, la máscara de las mangas se montaba sobre el cuello y las axilas, y el hueco entre manga y cuerpo quedaba tapado.
- **Probado:**
  - los tres estándares, de frente y de espalda, y una personalizada (azul oscuro con mangas amarillas);
  - precio, mensaje de WhatsApp y foto del diseño;
  - tarjeta y colores del filtro en Ropa hombre;
  - Camiseta Trazo y Bóxer Trazo, sin cambios;
  - ancho de celular (375 px) y sin errores en la consola.

### 23:39 — Camiseta Dúo: la costura del cuello a la axila también cambia de color, y nuevo estándar número 1
> "del nuevo producto, vamos a hacer un cambio, ahora debes mapear la costura que cruza del cuello a las axilas, mapea bien. este va a ser el estándar número 1 de nuestro producto."

- **Estándares ($60.000):**
  1. **Negro con mangas cian y costuras blancas**, con las fotos reales del cliente (galería, tarjeta y foto para WhatsApp)
  2. Blanco con mangas rojas y costuras blancas
  3. Blanco con mangas azul rey y costuras blancas

  Sale Negro con mangas blancas, para seguir en tres.
- **Personalizar ($80.000)** tiene tres paletas: Cuerpo, Mangas y Costuras. El tercer color va en el mensaje de WhatsApp, la foto del diseño, el enlace para compartir (`&vivo=`), "Sorpréndeme" y la ficha técnica. Un enlace viejo, sin ese color, abre con costuras blancas.
- **Mapeo de nuevo, completo**, desde las fotos en negro y cian (`mapeo3.py` en el scratchpad): el cuerpo negro separa mucho mejor la prenda del fondo y las tres partes entre sí. Reemplaza las capas sacadas de las fotos en blanco y rojo, incluida la foto real `blanco-rojo`, que ya no calzaba con la silueta: esa combinación ahora se pinta.
- **Código:** `vi` en el producto (color de la costura de cada estándar), tercera zona en `CUSTOM[...].zonas` y `vivo` en la combinación. La Trazo y el Bóxer no lo tienen y siguen con dos colores.
- **Color exacto** (`CUSTOM[...].lienzo`): en pantallas de gama amplia, Chrome mostraba lo pintado más vivo que la muestra (el verde salvia salía verde intenso) y dejaba puntitos en el borde. Viene de los filtros SVG. La Dúo ahora se pinta en un canvas, con `teeView`, y el color es el de la muestra. El SVG queda para la carga y para cuando la página se abre como archivo.
  - La Camiseta Trazo y el Bóxer Trazo seguían con SVG y se veían más vivos en esas pantallas. **Resuelto el 29/12/2026.**
- **Probado:**
  - los tres estándares y varias personalizadas, de frente y de espalda, y la ficha técnica;
  - precio, mensaje, foto para WhatsApp y enlaces con y sin el tercer color;
  - cambios de color muy seguidos;
  - las fotos para WhatsApp de la Trazo y el Bóxer, iguales píxel por píxel a las de antes;
  - ancho de celular (375 px) y sin errores en la consola.

### 28/12/2026 23:48 — Camiseta Dúo: cuello nítido y estándar número 2 con sus fotos
> "no me gusta cómo se ve el cuello, al cambiar del color se ve borroso. [...] aquí nuestro estándar dúo número 2, puedes aprovechar que es blanca, para mejorar el cambio de colores a colores blancos"

- **Estándar 2:** Blanco con mangas rojas y costuras **negras** (antes blancas), con las fotos reales del cliente.
- **Cuello borroso:** el mapa de luz se suavizaba demasiado para quitarle el grano a la foto negra, y se perdían la costura y el borde del cuello. Ahora se suaviza sin tocar los bordes (filtro guiado) y se calcula al revés de la rampa de color.
- **Dos juegos de capas** (`claro: true` en `CUSTOM`, función `tzClaro`): los cuerpos claros y de color toman la luz de la foto blanca; los muy oscuros (negro, azul oscuro), la de la foto negra. Sirve para los dos modos, canvas y SVG.
- Script: `mapeo4.py` en el scratchpad. Rehace los dos juegos completos.
- **Ojo:** el rojo de la foto (cerca de `#EA0C1D`) es más encendido que el Rojo de la paleta (`#D7263D`), que es el que sale en la foto para WhatsApp.
- **Probado:** los tres estándares con precio y mensaje, siete combinaciones de frente y espalda, "Sorpréndeme", foto para WhatsApp, ancho de celular, cambio de juego en el SVG de respaldo, y la Trazo y el Bóxer iguales píxel por píxel a la versión anterior. Sin errores en la consola.

### 29/12/2026 00:23 — Camiseta Dúo: el estándar 1 pasa a costura recubridora
> "ahora del dúo cambiemos el estándar número 1 por esta, solo cambia la costura, que ahora es de recubridora, ten en cuenta esto para el mapa de la costura" [...] "corrijo nuevamente el estándar 1 del dúo"

- **Estándar 1:** la misma combinación (negro, mangas cian, costuras blancas) con las dos últimas fotos del cliente, de recubridora angosta. Unas primeras fotos, de recubridora ancha, quedaron descartadas por el cliente.
- **Mapa de la costura:** ya no es una franja llena. `vivo` guarda cuánto tapa el hilo en cada punto, y por los huecos de la puntada se ve la manga de un lado y el cuerpo del otro.
- **Capas claras:** la puntada se llevó de la foto negra a la blanca siguiendo la curva de su costura, así que todas las combinaciones pintadas salen con recubridora.
- **Estándar 2:** conserva la foto del cliente, que tiene cinta lisa negra y no recubridora. Al personalizar desde ahí, la costura cambia a recubridora.
- También: imagen de la tarjeta (`img/ai/camiseta-duo*.webp`), costura con puntadas en la ficha técnica y "costura recubridora" en la descripción.
- Scripts: `duo6/mapeo6.py` y `duo5/tarjeta.py` en el scratchpad.
- **Probado:** los tres estándares con precio y mensaje, personalizadas de frente y espalda, "Sorpréndeme", foto para WhatsApp, ficha técnica y ancho de celular. Sin errores en la consola.

### 29/12/2026 00:35 — Camiseta Dúo: estándares 2 y 3 con sus fotos nuevas
> "el estándar número 2 para el dúo [...] el estándar número 3 del dúo"

- **Estándar 2:** blanco, mangas rojas, costuras negras. Sus fotos nuevas ya traen recubridora (`<vista>-blanco-rojo.webp`); la de cinta lisa ya no se usa.
- **Estándar 3:** rojo, mangas negras, costuras blancas (`<vista>-rojo-negro.webp`). Reemplaza a Blanco / mangas azul rey / costuras blancas, que se puede seguir armando en Personalizar.
- **Capas claras** rehechas con las fotos nuevas del estándar 2. Las seis fotos son la misma prenda, así que la camiseta no cambia de forma al cambiar de color.
- **Ojo:** el rojo de las fotos (mangas cerca de `#CF0515`, cuerpo cerca de `#BE0C15`) es más intenso que el Rojo de la paleta (`#D7263D`), que es el que sale escrito en la foto para WhatsApp y el que se pinta al personalizar.
- Script: `duo7/mapeo7.py` en el scratchpad.
- **Probado:** los tres estándares con precio, mensaje y foto para WhatsApp; ocho combinaciones de frente y espalda; escritorio y celular.

### 29/12/2026 00:35 — Solo tres productos a la venta; lo demás, "Próximamente"
> "quita los productos, excepto los bóxers, camisa trazo y camisa dúo, por ahora manejaremos estos 3 productos. no elimines las categorías, solo pon próximamente"

- **`ACTIVOS`** (en el script, debajo de `P`): la lista de lo que se vende. Los otros 14 productos siguen guardados en `P` con sus fotos; para que uno vuelva, se agrega ahí su id. Las referencias (H-02-07, H-02-08, H-02-12) no cambian.
- **Categorías:** Ropa mujer y Hogar siguen en el menú, la portada y la tienda, y dicen "Próximamente". En Ropa hombre, igual con los tipos sin productos (Camisas, Pantalones, Bermudas, Buzos).
- **Enlaces viejos** a un producto escondido: abren su categoría.
- **Portada:** el carrusel muestra las tres prendas, con fotos encuadradas para la cruz (`img/ai/hero-*.webp`).
- **Buscador:** ya no distingue tildes ("duo" encuentra Dúo).
- **Laboratorio:** sus conjuntos usan prendas escondidas; antes de volver a encenderlo (`LAB_ON`) hay que revisar `OUT`.
- **Probado:** portada, tienda, las tres categorías, tipos vacíos, buscador, orden, enlaces viejos y celular a 375 px. Sin errores en la consola.

### 29/12/2026 00:39 — Fuera los textos de muestra
> "quítalos" (los avisos "Productos y precios de ejemplo" y "Sitio de muestra")

- Se quitaron de la tienda, de las páginas de categoría y del pie de página, donde solo queda el crédito de las fotos.
- **Por confirmar:** en cada producto, "Envíos y cambios" todavía termina en "Condiciones de ejemplo", hasta que el cliente confirme las condiciones (envío gratis desde $200.000, si no $12.000, y cambios en 30 días).

### 29/12/2026 10:27 — Bóxer Trazo: el estándar 1 pasa a costuras cian
> "quiero el estándar 1 de los bóxers estos colores" (tela `#141414`, costuras `#00BCD8`, elástico `#141414`)

- **Estándar 1:** negro con costuras cian y elástico negro, a $35.000. Reemplaza a negro con costuras vino tinto, que se puede seguir armando en Personalizar ($45.000). Los estándares 2 y 3 siguen iguales.
- **Fotos rehechas** con las mismas capas y la misma posición: `img/ai/boxer-trazo.webp` (tarjeta) e `img/ai/hero-boxer.webp` (portada).
- **Probado:** los tres estándares con precio y mensaje, el enlace del cliente, la tarjeta y la portada. Sin errores en la consola.

### 29/12/2026 10:47 — Bóxer Trazo: el estándar 3 viene con elástico blanco
> "este es el estándar número 3 de los bóxers" (tela `#1F2A56`, costuras `#FFFFFF`, elástico `#FFFFFF`)

- **Cada estándar trae su elástico** (`el` en el producto): 1 y 2, negro; 3, blanco. Antes todos arrancaban en negro.
- Al elegir un estándar se pone su elástico. Después se puede cambiar en "Elástico" sin que cambie el precio, como antes.
- La tarjeta, su mensaje de WhatsApp y los enlaces sin `elastico=` también usan el del estándar.
- **Probado:** los tres estándares en la página y en la tarjeta, cambio de elástico, Personalizar, y la Trazo y la Dúo sin cambios. Sin errores en la consola.

### 29/12/2026 10:51 — Bóxer Trazo: el estándar 3 pasa a negro con costuras vino tinto
> "que este sea el estándar 3 de los bóxers" (tela `#141414`, costuras `#9A132B`, elástico `#141414`)

- **Estándares:** 1, negro con costuras cian; 2, vino tinto con costuras negras; 3, negro con costuras vino tinto. Los tres con elástico negro.
- Azul oscuro con costuras blancas y elástico blanco, que fue el 3 por un rato, se puede seguir armando en Personalizar ($45.000).
- **Segunda foto de la tarjeta** (`img/ai/boxer-trazo-2.webp`): ahora es la del nuevo estándar 3.
- **Probado:** los tres estándares en la página y en la tarjeta. Sin errores en la consola.

### 29/12/2026 10:57 — Bóxer Trazo: la tela, solo en siete colores
> "vamos a limitar los colores para personalizar, empecemos con los bóxers [...] el color de las telas se debe limitar, usa 5 colores, los más comunes del mercado, aparte del negro y vinotinto"

- **Telas:** Negro, Blanco, Gris, Azul oscuro, Azul rey, Rojo y Vino tinto, sin color libre. Las costuras siguen con los 19 colores y el libre.
- **Los cinco nuevos los escogió Claude** como los básicos de este tipo de prenda; no se encontró una carta de colores que lo confirme. **Por confirmar** con el proveedor de telas.
- **Código:** lista `telas` en `CUSTOM['boxer-trazo']`, con nombres de `PAL`. Para limitar otra prenda se le agrega la suya; sin lista, ofrece toda la paleta.
- "Sorpréndeme" solo usa esas telas. Un enlace viejo con otra tela abre el estándar 1 y muestra un aviso.
- **Probado:** paleta, "Sorpréndeme" (25 veces), enlaces con telas que ya no están, las siete telas pintadas, y la Trazo y la Dúo con su paleta completa. Sin errores en la consola.

### 29/12/2026 11:00 — Camisetas: las mismas siete telas del bóxer
> "ahora limita las telas de las camisetas con esos mismos colores"

- **Lista única `TELAS`** para las tres prendas: Negro, Blanco, Gris, Azul oscuro, Azul rey, Rojo y Vino tinto. Los hilos siguen con los 19 colores y el libre.
- **Camiseta Trazo:** la tela sale de esa lista.
- **Camiseta Dúo:** el cuerpo y las mangas, porque los dos son tela. Las mangas suman el **cian**, que es el de su estándar 1; en el cuerpo no se ofrece. **Por confirmar** con el cliente.
- Un enlace viejo con una tela que ya no está abre el estándar 1 y muestra el aviso, igual que en el bóxer.
- **Probado:** los nueve estándares con su precio, las paletas de cada parte, "Sorpréndeme", enlaces viejos y pasar del estándar 1 de la Dúo a otro cuerpo. Sin errores en la consola.

### 29/12/2026 11:03 — El cian entra en las telas de todas las prendas
> "el cian debe ir, es el color de la marca"

- `TELAS` pasa a ocho colores: Negro, **Cian**, Blanco, Gris, Azul oscuro, Azul rey, Rojo y Vino tinto. Vale para la Trazo, el cuerpo y las mangas de la Dúo, y el bóxer.
- El cian no se quita de la lista aunque se cambien los demás.
- **Probado:** las paletas de las tres prendas, y cada una pintada en cian con su precio. Sin errores en la consola.

### 29/12/2026 11:09 — Color exacto también en la Camiseta Trazo y el Bóxer Trazo
> "corrige" (el tono más vivo de la Trazo y el bóxer en pantallas de gama amplia)

- **`lienzo: true`** en las dos prendas: la página las pinta en canvas, como la Dúo. Queda resuelto el pendiente del 28/12. El SVG sigue para la carga y para la página abierta como archivo.
- **Foto con modelo de la Trazo:** `teeView` ahora pone la foto debajo de la ropa pintada. En la miniatura llena el cuadro, como antes.
- **Medido con tela cian:** el tono más repetido es el mismo en las tres prendas (`#1CC4DC`, el `#00BCD8` con la luz de la foto).
- **Probado:** estándares y personalizadas, la foto real del azul rey, el modelo, el elástico, "Sorpréndeme" seguido y ancho de celular. Sin errores en la consola.

### 29/12/2026 11:26 — Envíos, tiempos y cambios reales, y nuevo estándar 3 de la Camiseta Trazo
> "ahora ajustemos la información a algo real como los envíos, los precios"
> "este va a ser el estándar de la camisa Trazo número 3" (tela vino tinto, costuras blancas)

- **Envío:** $10.000 en Medellín y $15.000 a otras ciudades. Gratis desde $160.000 ("envío gratis desde 160.000"; antes, $200.000).
- **Entrega, con la transportadora incluida:** color estándar, 2 a 5 días hábiles (1 a 2 para salir y 1 a 3 de camino); personalizada, 6 a 11 (5 a 8 y 1 a 3).
- **Cambios, lo que pide la ley:** camisetas estándar, 5 días hábiles desde la entrega. Bóxers y personalizadas, solo por defecto o error en el pedido.
- **Dónde se cambia:** `ENVIO`, `LISTO`, `TRANSPORTE` y `RETRACTO`, antes de la lista de productos. De ahí salen la línea bajo el botón de pedir (`llegaTxt`), "Envíos y cambios" (`condiciones`) y el carrito escondido. La portada y el pie de página están escritos a mano en el HTML.
- El "Desde" de cada categoría ahora sale del producto más barato, ya no de un número fijo.
- **Estándar 3 de la Trazo:** vino tinto con costuras blancas, en lugar del azul rey. Foto de tarjeta nueva: `img/ai/camiseta-trazo-2.webp`. El azul rey sigue como tela para personalizar.
- **Pendiente:** los precios nuevos de las tres prendas; hoy siguen los de antes.
- **Probado:** los nueve estándares, el tiempo que cambia al personalizar, "Envíos y cambios" en camiseta y bóxer, portada, tienda, pie de página y ancho de celular. Sin errores en la consola.

### 29/12/2026 13:25 — Bóxer Trazo: prenda nueva, con frente y espalda
> "quiero que este sea nuestro producto de bóxer Trazo, quiero que lo analices, hagas el mapeo nuevamente, está la vista posterior y de frente, la marquilla déjala negra" · "por cierto ese es el estándar número 1"

- **Mapeo desde cero** con las dos fotos del cliente (pierna larga, elástico ancho acanalado). Reemplaza el bóxer anterior. Lienzo de 1000 × 960.
- **Vista de espalda nueva:** costura del centro, arco de la entrepierna y marquilla "Da+". La galería queda en Frente, Espalda y Ficha técnica.
- **Marquillas siempre negras** (la de cuidado, adentro, y la "Da+", atrás), con cualquier tela o elástico. El "+" va en el cian de la marca (`#00BCD8`).
- **Elástico:** negro o blanco, como antes, y ahora conserva el acanalado de la foto.
- **Luz:** la tela es negra y pareja, así que se suavizó el grano, se emparejó la luz general y se quitó el filo brillante del contorno. Sin eso, los colores claros salían con nubes.
- **Estándar 1:** negro con costuras cian y elástico negro, el de la foto. Se pinta con las capas, no con la foto, para que el cian sea el de la marca (el de la foto es más claro, cerca de `#02DCF6`). Los estándares 2 y 3 siguen con sus colores.
- **También cambió:** las dos fotos de la tarjeta, la de la portada, el dibujo de la ficha técnica (pierna larga y costuras nuevas) y la foto para WhatsApp, que ahora lleva frente y espalda.
- **Probado:** estándares y personalizados de frente y espalda, los dos elásticos, el SVG de respaldo, la foto para WhatsApp (la de la Camiseta Trazo sigue igual), portada, tienda y ancho de celular. Sin errores en la consola.

### 29/12/2026 13:25 — Tarjetas: al pasar el mouse, siempre otro estándar de frente
> "me gusta que cuando paso el mouse por las cards de los productos cambia del estándar 1 al otro estándar, asegúrate que sea así, no que muestra la parte posterior"

- La única que mostraba la espalda era la Camiseta Dúo. `img/ai/camiseta-duo-2.webp` ahora es el frente del estándar 3 (rojo con mangas negras), con la foto del cliente.
- **Regla:** `img/ai/<producto>.webp` es el estándar 1 de frente y `<producto>-2.webp` es el estándar 3 de frente. Si cambia uno de esos estándares, hay que rehacer su foto.
- En computador, la segunda foto se carga de una vez (`CON_MOUSE`). Antes se pedía al pasar el mouse y el primer cambio podía verse tarde. En el celular no se descarga.

### 29/12/2026 13:28 — Bóxer Trazo: se intercambian los estándares 2 y 3
> "cambia el orden del estándar 2 de bóxer, que sea el 3, y viceversa"

- **Orden nuevo:** 1, negro con costuras cian; 2, negro con costuras vino tinto; 3, vino tinto con costuras negras. Los tres con elástico negro.
- `img/ai/boxer-trazo-2.webp`, la foto que sale al pasar el mouse, ahora es la del nuevo estándar 3 (vino tinto con costuras negras).

### 29/12/2026 13:48 — Portada: prendas más pequeñas dentro de la cruz
> "ahora en la cruz principal que las imágenes sean más pequeñas para que el producto se vea más"

- Se rehicieron las tres fotos (`img/ai/hero-trazo.webp`, `hero-duo.webp`, `hero-boxer.webp`), ahora de 1080 × 1080. La cruz y su código no cambian.
- **Cómo se ubican.** La cruz muestra el 86 % del centro de la foto (`.px-in` va con `inset:-8%`), con brazos del 38 %. Las mangas van en los brazos y el cuerpo en el tramo vertical:
  - Trazo: el modelo de cuerpo entero, de la cabeza al borde de la camiseta, sin la segunda figura (la de espalda). Mismo fondo que las otras dos;
  - Dúo: 68 % del ancho de la cruz, antes casi todo;
  - Bóxer: 55 %, antes 93 %.
- La Dúo y el Bóxer llevan una sombra suave debajo.

### 29/12/2026 16:30 — Materiales de cada prenda y precios confirmados
> "deja esos precios" · "en materiales y cuidado, especificar los materiales. Bóxers: polylicra de alta calidad"

- **"Materiales y cuidado"** ahora tiene dos partes, Materiales y Cuidado. El texto sale del campo nuevo `mat` de cada producto; los que no lo tienen siguen mostrando solo el cuidado.
  - Bóxer Trazo: "Polylicra de alta calidad (poliéster con elastano). Elástico en la cintura y costuras en hilo de color."
  - Camiseta Trazo y Camiseta Dúo: "Tela deportiva liviana que respira", lo mismo que ya decía la descripción. **Por confirmar** la composición exacta.
- **Precios sin cambios:** camisetas $60.000 y $80.000 personalizada; bóxer $35.000 y $45.000 personalizado.

### 29/12/2026 16:36 — Las camisetas también son de polylicra
> "también poly-licra"

- Camiseta Trazo y Camiseta Dúo: "Polylicra de alta calidad (poliéster con elastano)" en "Materiales y cuidado", igual que el bóxer. Queda resuelta la composición que faltaba por confirmar.

### 29/12/2026 16:43 — Portada: la cruz cambia más rápido
> "las transiciones de la cruz son muy lentas, más rápidas"

- **Giro de 90°:** 0,55 s, antes 1,2 s (`spinCross`). El cruce de fotos dura 0,4 s, antes 1 s, y la foto se acomoda en 1,2 s, antes 6 s.
- **Cada producto** se ve 3 s, antes 4,8 s (`slbar`). El nombre y el precio entran en 0,32 s.
- **Entrada al abrir la página:** 0,8 s, antes 1,4 s.

### 29/12/2026 17:12 — Reel promocional de la Camiseta Dúo
> "examina los videos promocionales de haz fit […] hazlo así, flow es un apoyo pero no todo el video ahí"

- **Resultado:** 33 s, vertical (1080 × 1920), con música y efectos. Está en `~/Videos/da-plus-promo/reel-01-duo/`, fuera de este repositorio, con portada y texto para publicar.
- **Método:** el de los reels de Haz Fit. Un programa propio dibuja cada cuadro (`motor.py`, `reel01_duo.py`) y los cortes caen con la música.
- **Escenas:** camisetas iguales, los tres estándares, las cinco piezas que se arman, la costura, cuatro hombres entrenando, elegir colores, 1.216 combinaciones, la tienda en el celular y el cierre.
- **De dónde sale cada cosa:** el armado, del video 3D de la Dúo; los colores y precios, de esta página; de Flow, las personas, la camiseta gris del comienzo y un detalle de la costura.
- **Comienzo corregido:** la pared muestra la camiseta deportiva más común, gris, lisa y de manga normal, sin las costuras de la Dúo.
- **Cuatro hombres** (la Dúo es prenda de hombre): corriendo (negro y cian), con pesas y más musculoso (rojo y negro), con cuerdas (blanco y rojo) y con balón (cian y negro).
- **Marca:** el cierre dice solo Da+. "Da+ Lab" queda para la página web.
- **Sin publicar.** Al subirlo hay que marcar "Contenido de IA": las personas son ficticias.

### 29/12/2026 21:30 — Reels promocionales de la Camiseta Trazo y del Bóxer Trazo
> "ahora quiero videos para la otra camiseta y los boxers"

- **Resultado:** dos videos verticales (1080 × 1920) con música y efectos: Trazo, 33 s; Bóxer, 31 s. Están en `~/Videos/da-plus-promo/reel-02-trazo/` y `reel-03-boxer/`, fuera de este repositorio, con portada y texto para publicar.
- **Método:** el mismo del reel de la Dúo. Lo compartido por los dos quedó en `comun.py`.
- **Camiseta Trazo:** una línea de luz dibuja la costura ("Una línea. Lo cambia todo."), los tres estándares, 9 piezas, 4 uniones y 1 trazo, el armado, la costura de cerca, tres hombres entrenando, la prenda girando mientras cambia de tela y de hilo, 152 combinaciones, la tienda en el celular y el cierre.
- **Bóxer Trazo:** un bóxer común que se sube ("¿Se te sube el bóxer? Este, no."), los tres estándares, el armado, pierna larga, elástico y tela que se estira, la marquilla, la comodidad, elegir tela, costuras y elástico, 304 combinaciones, la tienda y el cierre.
- **Bóxer corregido el 30/12/2026:** es ropa interior, no una pantaloneta. Salieron las personas entrenando y entraron la tela en las manos, la prenda doblada y dos hombres con ropa de calle, descansando. El material se nombra "polylicra de alta calidad".
- **Colores:** la prenda en 3D se pinta con los mismos tonos de esta página.
- **Contraste del reel de la Dúo corregido el 30/12/2026:** el archivo anterior se codificó con el rango de color equivocado (negros aplastados y luces quemadas). Se volvió a armar con las mismas escenas y el mismo sonido.
- **Marca:** el cierre dice solo Da+.
- **Sin publicar.** Al subirlos hay que marcar "Contenido de IA": las personas son ficticias.

---

## Cómo se probó

Cada cambio se revisó con capturas automáticas de Chrome sin ventana:
- escritorio 1440 px y 1920 px, y celular 390 px;
- modo oscuro y "reducir movimiento";
- sin errores en la consola.

## Pendiente / ideas

- Borrar las fotos de Pexels que ya no se usan si se eliminan las copias v1 y v2.
- Borrar los zips de Flow (`descarga*.zip`) que quedaron en Descargas: las imágenes ya están en `img/ai/`.
- Las fotos son de ejemplo: cambiarlas por fotos reales de los productos antes de publicar.
- Cambiar las dos imágenes provisionales del Conjunto Brisa (`img/ai/conjunto-brisa*.webp`) por fotos.
