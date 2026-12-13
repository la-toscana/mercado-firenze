# Inspección de diseño con Impeccable

Revisión de la primera versión de Mercado Firenze (13 de diciembre de 2026), hecha con las guías de critique, audit y craft floor de [Impeccable](https://github.com/pbakaus/impeccable) y su detector `npx impeccable detect`.

⚠️ Revisión en un solo contexto. Impeccable recomienda dos revisores independientes. Aquí la revisión de diseño y la del detector las hizo el mismo agente, primero la de diseño y después la del detector.

## Veredicto

La primera versión funcionaba bien como tienda, pero se veía como una plantilla. Tenía fondo verde a sangre, un arco con dibujos planos de productos, cifras grandes en la portada y tarjetas redondeadas con ilustraciones vectoriales. Es el mismo repertorio que Impeccable muestra en el ejemplo de Villa Castagneto hecho sin la herramienta. Lo único propio del conjunto era el logo.

## Puntaje por heurística (versión 1)

| # | Heurística | Puntaje | Hallazgo principal |
|---|---|---|---|
| 1 | Estado del sistema | 3 | Contador del carrito, avisos y estados de pago claros |
| 2 | Lenguaje del usuario | 3 | Términos locales (torre, apto, PSE, Nequi) |
| 3 | Control y libertad | 3 | Escape, quitar filtros y cantidades editables |
| 4 | Consistencia | 3 | Botones, chips y campos con el mismo lenguaje |
| 5 | Prevención de errores | 3 | Validación en línea y formato automático de tarjeta |
| 6 | Reconocer antes que recordar | 3 | Filtros visibles y conteos por categoría |
| 7 | Flexibilidad | n/a | Tienda de uso ocasional |
| 8 | Estética y minimalismo | 1 | Ilustraciones genéricas, cifras de portada, animación repartida por todas partes |
| 9 | Recuperación de errores | 3 | Mensajes que dicen qué falta |
| 10 | Ayuda | 2 | Sin explicación de qué pasa después de pagar |
| | **Total** | **24/36** | **Aceptable (67 %)** |

## Hallazgos

| ID | P | Dónde | Qué pasaba | Cambio |
|---|---|---|---|---|
| F1 | P1 | Productos | Dibujos vectoriales planos en recuadros de color: se leen como imágenes de relleno | Se quitaron. El producto se presenta con texto y admite foto real |
| F2 | P1 | Portada | Panel verde con arco y cifras grandes (7 emprendedores, 30 productos, 6 categorías) sobre datos de ejemplo | Portada corta con título, texto y buscador |
| F3 | P2 | Tipografía | Josefin Sans y DM Sans: geométricas y redondas, de aire juvenil | Source Serif 4 para títulos y Archivo para el texto |
| F4 | P2 | Color | Verde a sangre en portada y en la invitación a emprendedores | Fondo blanco. El verde solo marca acciones y estados |
| F5 | P2 | Cómo funciona | Tres columnas iguales con ícono, título y texto | Lista de tres pasos en texto |
| F6 | P2 | Emprendedores | Tarjetas con avatar de iniciales de colores | Directorio en filas con línea fina |
| F7 | P2 | Movimiento | Llamas que titilan, objetos que flotan, tarjetas que aparecen una a una, botón que gira | Solo el carrito reacciona al agregar. Se mantienen las transiciones de las ventanas |
| F8 | P2 | Ficha de producto | Ventana emergente para mostrar una descripción de una línea | La descripción va en la tarjeta |
| F9 | P3 | Tarjetas | Etiqueta de categoría encima de cada nombre | Los productos se agrupan bajo el título de su categoría |
| F10 | P3 | Controles | Todo en forma de píldora (botones, buscador, filtros) | Esquinas de 8 px y pestañas con subrayado |
| F11 | P3 | Pie de página (detector) | `<img>` sin `src`, que se llenaba con JavaScript | La imagen lleva su fuente en el HTML |
| F12 | P3 | Buscador (detector) | Halo de color sin desplazamiento en modo oscuro | Borde y contorno sólidos |

El detector también marcó la portada por falta de margen interior. Era un falso positivo: el margen lo pone el contenedor interno.

## Resultado del detector en la versión 2

- `npx impeccable detect index.html`: sin hallazgos (al principio marcó un salto de encabezado h1 a h3 en los filtros, ya corregido).
- `npx impeccable detect` en navegador a 1280×900 y 390×844: sin hallazgos de diseño. Quedaban avisos de palabras sueltas al final de algunos párrafos, que se resolvieron con `text-wrap: pretty`.

## Pendiente

Las fotos reales de cada producto son lo que más va a mejorar la página. Conviene tomarlas con luz de día, sobre un fondo claro y siempre en horizontal (4:3), para que la retícula se vea pareja.
