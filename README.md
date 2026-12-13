# Mercado Firenze

Tienda en línea de los emprendedores del **Conjunto Firenze La Toscana**. Nace de las ferias de emprendimiento que se organizan en el conjunto. La idea es que los vecinos puedan comprarles a los vecinos durante todo el año, no solo el día de la feria.

**Página:** https://jonathant-pub.github.io/mercado-firenze/

[![Vista de Mercado Firenze en computador y celular](vista-previa.png)](https://jonathant-pub.github.io/mercado-firenze/)

> Versión en construcción. Los emprendedores, productos, horarios y celulares que aparecen hoy son de ejemplo.

## Qué hace la página

Muestra en un solo catálogo los productos que ofrecen los emprendedores del conjunto: velas y aromas, aseo y cuidado personal, mercado, frutas y verduras, huevos y lácteos, y panadería. Para encontrar algo rápido hay un buscador que no distingue tildes ni mayúsculas, accesos directos por categoría y filtros por precio máximo, por emprendedor y por disponibilidad ("entrega hoy", "nuevos", "ocultar agotados"). Los productos se pueden ver en fotos o como lista de precios, y ordenar por precio o por nombre.

La sección "La semana" muestra qué entrega cada emprendedor cada día y en qué horario, con el día de hoy resaltado. La de emprendedores presenta a cada vecino con su foto de perfil, o con un monograma de sus iniciales si prefiere no poner foto, junto con su torre, su celular y un botón para escribirle por WhatsApp.

Un mismo pedido puede tener productos de varios emprendedores. El carrito los agrupa por vendedor, porque cada uno entrega lo suyo dentro del conjunto, y queda guardado en el navegador aunque la página se cierre.

## Cómo se paga

En esta primera etapa **la tienda no cobra ni recibe dinero**. Al hacer el pedido se piden nombre, celular, torre, apartamento, cuándo recibirlo y cómo se prefiere pagar. Con eso se arma un mensaje de WhatsApp para cada emprendedor con lo que se pidió. El comprador le paga directamente a cada vecino, como acuerden: efectivo al recibir, Nequi o Daviplata, o transferencia.

Así se evita manejar cuentas o dinero de otros. Si más adelante se quiere cobrar en línea, habría que definir primero quién recibe el dinero y cómo se reparte entre los emprendedores.

## Cómo está hecha

Es un solo archivo, `index.html`, con el estilo, los datos y la lógica adentro. No necesita servidor ni base de datos, por eso funciona en GitHub Pages tal como está. El logo del conjunto va incrustado en el mismo archivo.

El público son vecinos adultos y mayores que buscan productos cercanos y naturales. Por eso la letra es grande (17 px el texto, más de 20 px los nombres de producto) y los botones miden al menos 46 px de alto.

El estilo es editorial, inspirado en el ejemplo de Villa Castagneto de la galería de Impeccable. Los títulos van en Bodoni Moda, con subtítulos en cursiva, y el texto en Archivo, las dos de Google Fonts. Las fotos grandes llevan leyenda ("Lámina i", "Lámina ii"…) y las tablas usan líneas finas. Los números y las marcas van en terracota. En la lista de precios, una ficha lateral muestra el producto señalado. En pantallas anchas, una línea punteada a la izquierda marca en qué parte de la página vas.

El fondo es verde claro y se mueve despacio. Al bajar por la página cambia de tono en cada sección: menta en la portada, casi blanco en el catálogo, aguamarina en la semana, salvia en los emprendedores, verde oscuro en la sección de pago (donde el texto pasa a claro), otra vez claro en "Cómo comprar" y oscuro en el pie. Las tarjetas de producto son siempre blancas para que se lean bien sobre cualquier tono. En computador, un carrito de mercado pequeño acompaña al puntero: sus ruedas giran al moverse y salta con un "+1" al agregar un producto. En celular y para quien tiene activada la opción de reducir movimiento, las animaciones se apagan.

Mientras llegan las fotos de los emprendedores, los productos usan fotos de referencia de [Pexels](https://www.pexels.com), que son de uso libre. Cada una lleva la marca "Foto de referencia". Si alguna foto no carga, el producto se muestra solo con texto.

En `INSPECCION.md` está la revisión de diseño hecha con [Impeccable](https://github.com/pbakaus/impeccable).

## Cómo actualizar los datos

Los datos están al comienzo del bloque `<script>` de `index.html`.

`VEND` tiene a los emprendedores: identificador, nombre, descripción, torre, celular de 10 dígitos y, si quiere, su foto de perfil. Si `foto` está vacío o la foto no carga, se muestra un círculo con sus iniciales.

```js
{id:'v1', n:'Velas Aurora', d:'Velas de soya y aromas para el hogar', torre:'Torre 2', cel:'3000000001', foto:'fotos/emprendedores/velas-aurora.jpg'}
```

`PROD` tiene los productos: identificador, nombre, categoría, emprendedor, precio, unidad y descripción. `px` es el número de la foto de referencia en Pexels y `foto` la foto propia, que tiene prioridad. Se pueden agregar las marcas `hoy:1` (entrega hoy), `nuevo:1` o `agotado:1`.

```js
{id:'p01', n:'Vela de soya lavanda', c:'velas', v:'v1', p:28000, u:'Frasco 200 g', d:'Cera de soya con…', px:8101554, foto:'fotos/vela-lavanda.jpg', hoy:1}
```

`SEMANA` dice qué entrega cada emprendedor cada día y en qué horario (el día 0 es domingo).

`ORG` es el celular de quien organiza la feria. A ese número llegan los mensajes del botón "Escribir por WhatsApp" de la sección "Cómo comprar".

Las fotos se suben a la carpeta `fotos/` del repositorio. Para productos funcionan mejor horizontales (4:3) y para perfiles cuadradas, en los dos casos de menos de 300 KB.

## Publicación

La página se publica con GitHub Pages desde la rama `main`, carpeta raíz (Settings → Pages). Cada cambio que se sube a `main` queda en línea en uno o dos minutos. Si el navegador sigue mostrando la versión anterior, Ctrl + F5.

## Pendientes

- Cargar la base real de emprendedores, productos y días de entrega.
- Reemplazar las fotos de referencia por fotos de cada producto, y agregar las fotos de perfil de quien quiera ponerla.
- Tener la autorización de cada emprendedor para publicar su nombre, su celular y su foto (Ley 1581 de 2012). Como el repositorio es público, lo que se sube queda en el historial aunque luego se borre.
