# Mercado Firenze

Tienda en línea de los emprendedores del **Conjunto Residencial Firenze La Toscana**, una iniciativa del **Fondo de Emprendedores del Conjunto Residencial Firenze**. Nace de las ferias de emprendimiento que se organizan en el conjunto, para que los vecinos puedan comprarles a los vecinos durante todo el año y no solo el día de la feria.

**Página:** https://la-toscana.github.io/mercado-firenze/

[![Mercado Firenze, iniciativa del Fondo de Emprendedores del Conjunto Residencial Firenze](vista-whatsapp.jpg)](https://la-toscana.github.io/mercado-firenze/)

> Versión en construcción. Los emprendedores, productos, horarios y celulares que aparecen hoy son de ejemplo.

## Qué hace la página

Muestra en un solo catálogo los productos que ofrecen los emprendedores del conjunto: velas y aromas, aseo y cuidado personal, mercado, frutas y verduras, huevos y lácteos, y panadería. Para encontrar algo rápido hay un buscador que no distingue tildes ni mayúsculas, accesos directos por categoría y filtros por precio máximo, por emprendedor y por disponibilidad ("entrega hoy", "nuevos", "ocultar agotados"). Los productos se pueden ver en fotos o como lista de precios, y ordenar por precio o por nombre.

La sección "La semana" muestra qué entrega cada emprendedor cada día y en qué horario, con el día de hoy resaltado. La de emprendedores presenta a cada vecino con su foto de perfil, o con un monograma de sus iniciales si prefiere no poner foto, junto con su torre, su celular y un botón para escribirle por WhatsApp.

Un mismo pedido puede tener productos de varios emprendedores. El carrito los agrupa por vendedor, porque cada uno entrega lo suyo dentro del conjunto, y queda guardado en el navegador aunque la página se cierre.

## Cómo se paga

En esta primera etapa **la tienda no cobra ni recibe dinero**. Al hacer el pedido se piden nombre, celular, torre, apartamento, cuándo recibirlo y cómo se prefiere pagar. Con eso se arma un mensaje de WhatsApp para cada emprendedor con lo que se pidió. El comprador le paga directamente a cada vecino, como acuerden: efectivo al recibir, Nequi o Daviplata, o transferencia.

Así el Fondo no maneja cuentas ni dinero de otros. Si más adelante se quiere cobrar en línea, habría que definir primero quién recibe el dinero y cómo se reparte entre los emprendedores.

## Cómo participar

Los emprendedores del conjunto que quieran aparecer en la tienda envían sus datos a la organización de la feria: nombre del emprendimiento, torre, celular de WhatsApp, productos con precio y unidad de venta, días de entrega y, si quieren, una foto de perfil y fotos de sus productos. Para recogerlos hay una plantilla en Excel (*Mercado Firenze - base de emprendedores*) que también sirve para armar un formulario en línea.

Antes de publicar, cada emprendedor autoriza el uso de su nombre, su celular y su foto (Ley 1581 de 2012). El apartamento y el nombre de la persona responsable no se publican.

## Cómo está hecha

Es un solo archivo, `index.html`, con el estilo, los datos y la lógica adentro. No necesita servidor ni base de datos, por eso funciona en GitHub Pages tal como está.

El público son vecinos adultos y mayores que buscan productos cercanos y naturales. Por eso la letra es grande (17 px el texto, más de 20 px los nombres de producto) y los botones miden al menos 46 px de alto.

El estilo es editorial, inspirado en el ejemplo de Villa Castagneto de la galería de [Impeccable](https://github.com/pbakaus/impeccable). Los títulos van en Bodoni Moda, con subtítulos en cursiva, y el texto en Archivo, las dos de Google Fonts. Las fotos grandes llevan leyenda y las tablas usan líneas finas. El fondo es verde claro, se mueve despacio y cambia de tono en cada sección al bajar por la página. En computador, un carrito de mercado pequeño acompaña al puntero. En celular, y para quien tiene activada la opción de reducir movimiento, las animaciones se apagan.

Mientras llegan las fotos de los emprendedores, los productos usan fotos de referencia de [Pexels](https://www.pexels.com), que son de uso libre. Cada una lleva la marca "Foto de referencia". Si alguna foto no carga, el producto se muestra solo con texto.

En `INSPECCION.md` está la revisión de diseño hecha con Impeccable.

## Versión publicada

El `index.html` de este repositorio es una versión ofuscada: el código y los datos van codificados para que no se puedan leer ni copiar con facilidad. La ofuscación es una barrera para quien no es técnico, no un candado: quien sepa puede ver lo que la página muestra en pantalla.

La versión legible se guarda fuera del repositorio. Los cambios (emprendedores, productos, horarios, fotos o diseño) se hacen sobre ella y luego se genera de nuevo el `index.html` ofuscado que se sube aquí.

## Cómo actualizar

1. Se hacen los cambios sobre la versión legible y se genera el `index.html` ofuscado.
2. En el repositorio: **Add file → Upload files**, con los archivos que cambiaron y el mismo nombre. Las fotos van en la carpeta `fotos/`.
3. GitHub Pages publica el cambio en uno o dos minutos. Si el navegador sigue mostrando la versión anterior, Ctrl + F5.

## Compartir por WhatsApp

La página trae las etiquetas para que el enlace se vea con imagen, título y descripción al pegarlo en WhatsApp. La imagen es `vista-whatsapp.jpg` (1200 × 630). WhatsApp guarda la vista previa la primera vez que ve un enlace. Si alguna vez sale sin imagen, se puede compartir con `?v=2` al final para que la lea de nuevo.

## Pendientes

- Cargar la base real de emprendedores, productos y días de entrega.
- Reemplazar las fotos de referencia por fotos de cada producto, y agregar las fotos de perfil de quien quiera ponerla.
- Tener la autorización de cada emprendedor antes de publicar sus datos. Como el repositorio es público, lo que se sube queda en el historial aunque luego se borre.
