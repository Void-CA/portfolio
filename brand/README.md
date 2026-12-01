# Sello AC — Ari Castillo

Paquete de marca para tarjeta personal, papelería y uso digital.

El monograma es un **sello**: la **C** es el marco abierto a la derecha; la **A**
vive adentro; la barra de la A sale por la boca de la C y termina en un **nodo**.
La C es el sistema, la A la estructura y el nodo la conexión; la boca abierta es
la salida.

## Versiones

| Archivo | Fondo | Línea | Nodo | Uso sugerido |
|---|---|---|---|---|
| `sello-negro` | `#10201F` | `#FFFFFF` | `#0F766E` | Fondo blanco o claro. Versión principal de tarjeta. |
| `sello-teal` | `#0F766E` | `#FFFFFF` | `#10201F` | Fondo blanco, crema o negro. Acento de marca. |
| `sello-linea-tinta` | Transparente | `#10201F` | `#0F766E` | Fondo blanco, papel o superficies claras. |
| `sello-linea-blanca` | Transparente | `#FFFFFF` | `#0F766E` | Fondo negro o superficies oscuras. |

Las versiones `linea` no llevan tile: están pensadas para imprimir sobre el color
del papel o para que el diseñador las coloque sobre una foto/textura.

## Colores

- Tinta: `#10201F`
- Teal: `#0F766E`
- Blanco: `#FFFFFF`

No hay degradados, sombras ni efectos. El sello es plano, con esquinas redondeadas
solo en las versiones con tile.

## Archivos

- `svg/` — vectorial, editables. `width`/`height` de referencia: 2048 px; el
  `viewBox` es 32 × 32.
- `png/` — 2048 × 2048 px, fondo transparente, 8 bits/canal.
- `preview.png` — hoja de referencia con las cuatro versiones.
- `preview.html` — misma hoja, para abrir en el navegador.

## Uso

- Aire mínimo alrededor: **25% de la altura del sello**.
- Tamaño mínimo: **16 px** en pantalla; **9 mm** de alto en impresión.
- El sello puede ir solo o acompañado por “Ari Castillo”. En el sitio, el nombre
  va al lado con la tipografía del sistema; no se incluye una fuente en este pack.
- Para la tarjeta:
  - Frente blanco: `sello-linea-tinta` o `sello-negro`.
  - Dorso negro: `sello-linea-blanca`.
  - Fondo teal: `sello-teal` (el tile se integra al fondo y el nodo tinta mantiene
    el contraste).
  - Fondo claro con impresión a una tinta: `sello-linea-tinta` en tinta o teal.

## No hacer

- No estirar, rotar ni inclinar el sello.
- No cambiar el nodo de color ni agregar un segundo acento.
- No reemplazar la A por tipografía: la geometría es parte de la marca.
- No usar la versión línea sobre fondos con textura o fotografías sin una placa
  de contraste.

Contacto: `contacto@acastillo.net` · `acastillo.net`
