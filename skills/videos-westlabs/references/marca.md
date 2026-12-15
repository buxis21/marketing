# Marca Westlabs en vídeo

Resumen del "Libro de estilos Westlabs v2" (Drive: `Westlabs/02_Màrqueting/01_Branding/Westlabs_logotipo/Manual de marca/`)
aplicado a vídeo vertical.

## Paleta (constantes del motor)

| Uso | Color | Constante | Regla del manual |
|---|---|---|---|
| Fondo | negro → azul noche (degradado) | `bg()` | El negro es el fondo de la marca (50 %). |
| Texto principal | blanco `#FFFFFF` | `WH` | Blanco para texto y piezas claras. |
| Texto secundario | gris azulado `#93A9C4` | `MU` | (propio del vídeo: palabras no activas del subtítulo) |
| Destacar | celeste `#6BC3E1` | `CE` | Celeste destaca palabras y etiquetas. Cajas de selección, chips, toggles. |
| Azul corporativo | `#1E355F` | `AZ` | Para el logotipo sobre claro; en vídeo: texto sobre tarjetas blancas, bocadillos. |
| Acento | lima `#C8FF2E` | `LI` | **Un solo detalle pequeño por vídeo**: una etiqueta Pixelify ("● TUS CONVERSACIONES"). Nunca fondo, nunca sobre blanco. |
| Negro de paneles | `#0A1328` | `NK` | Cajas oscuras, texto sobre celeste. |

Materiales isométricos (`box(...,'w'|'n'|'c'|'d'|'k'|'g')`): blanco, azul marino, celeste, azul medio, negro azulado, gris claro.
Blanco para el objeto protagonista; celeste para el elemento "activo"; azul/negro para suelo y estructura.

## Tipografía

- **Poppins** en todo: 400 texto, 600 chips y botones, 700 subtítulo activo y titulares de panel, 800 cifras
  y portada. (El manual pone All Round Gothic en titulares; Alba pidió Poppins para vídeo y no hay licencia
  web de ARG en el proyecto.)
- **Pixelify Sans** (`w='px'`) solo en una etiqueta corta en mayúsculas, con lima: el guiño tecnológico.
- Tamaños probados: subtítulo 74 px (dos líneas máximo), cifra grande 170-230 px, chip 36-42 px, fuente 27 px.

## Logo y nombre

- **Dentro del vídeo**: sin logo ni nombre; "westlabs" se lee en el parche del traje de West y basta.
- **En la portada**: sí, pequeño, como en el resto del feed (`assets/logo-westlabs-blanco.png`, 210 px de ancho,
  blanco, arriba a la izquierda dentro del recorte 4:5). Es lo que el feed real hace en todas las portadas, aunque
  el manual diga lo contrario: el feed manda.
- Logos de terceros (la app de la noticia): sí, y grandes. Dan credibilidad y reconocimiento inmediato.

## Portada: la pauta del feed (instagram.com/westlabs.es)

Mirado el 15-12-2026. Todas las portadas comparten esto, y la nuestra debe parecer una más:
- Imagen a pantalla completa (fotograma del vídeo o foto), oscura, con degradado negro en la mitad inferior.
- Titular en **Poppins semibold (600), blanco, 84-92 px, alineado a la izquierda, 2 líneas**, en la zona
  y 1200-1400. Frase completa en minúsculas de oración, no mayúsculas. Una palabra o dos en **celeste** (color
  de texto, no caja): la palabra que lleva el mensaje ("tus datos", "t'afecta", "la informació").
- Línea de apoyo opcional debajo, 40 px gris azulado (`MU`): qué saca el espectador ("Y cómo desactivarlo en 3 pasos").
- Logotipo "westlabs" blanco pequeño arriba a la izquierda y, en vídeos de formación o evento, una etiqueta
  de fecha "NOV 2026" arriba a la derecha (30 px, `MU`). En noticias de IA también va bien la fecha: sitúa la noticia.
- Nada centrado y nada en caja grande: las cajas celestes grandes del primer intento no estaban en el feed.
- La cuadrícula del perfil recorta a 4:5 (y 285-1635 del 1080×1920): logo, titular y apoyo deben caer dentro.
  Compruébalo recortando la portada a esa franja antes de entregar.

En `escenas.js`, la portada se define con `cover:{t, dy, zoom, draw(E)}`: `t` es el fotograma del vídeo que sirve de
fondo, `dy` y `zoom` suben y encogen la escena para dejar la mitad inferior libre al texto (valores que funcionan:
`dy:-430, zoom:.9`), y `draw` pinta degradados, logo, fecha y titular. Copia la de `examples/muse/escenas.js`.

## West, la mascota

Astronauta blanco con parche "westlabs". Poses recortadas en `assets/west/` (el motor las carga como
`'00'|'saludando'`, `'04'|'pensando'`, `'06'|'celebrando'`, `'07'|'senalando'`, `'08'|'confundido'`).
Originales (más poses: ordenador, idea, formación, café, cohete) en Drive `01_Branding/West/`; recórtalas con
`scripts/cutout.swift` si hacen falta.

Cómo usarlo: West es el narrador que no habla. Señala lo que la voz nombra, piensa ante el dilema, celebra el dato
bueno, se confunde con el absurdo, saluda al cerrar. Entre 3,3 y 4,9 unidades de alto. Siempre en el suelo
(`z=0`), nunca flotando salvo que salte. Una pose por escena; cambiarla sin corte queda raro, así que cambia
de pose solo al cambiar de escena.

## Formato de publicación

- 1080×1920. Zona segura: nada importante a menos de 90 px de los bordes laterales, y nada relevante en los
  250 px inferiores (botones de la app) ni en los 200 superiores (usuario y audio).
- Portada 1080×1920 con 3 líneas de texto en el tercio superior; se recorta a 1080×1350 en el perfil, así que
  el texto debe caber en y 300-700.
