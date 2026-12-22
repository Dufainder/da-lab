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
| `img/ai/hero-blanco.webp` | Foto 1 del carrusel: el vestido de `hero-magenta.webp` recoloreado a lino blanco. |
| `img/sticker-da.svg` | Sticker "De ti, da todo" (diseño del cliente), que gira junto a la cruz de la portada. |
| `img/ai/logo-opcion-1..4.png` | Las 4 propuestas de logo que salieron de Flow. |
| `img/logo-da.png`, `img/logo-da-blanco.png` | Logo oficial "Da+" (opción 2) recortado, versión oscura y blanca. |
| `img/favicon.png` | Ícono de la pestaña. |
| `img/custom/camiseta-trazo/` | Capas de la Camiseta Trazo para pintarla en vivo (silueta, costura y mapa de luz; frente, espalda y la foto con modelo), sacadas de las fotos del cliente. |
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
