---
name: videos-westlabs
description: Produce vídeos verticales animados (Reels, TikTok, Shorts) de noticias y novedades de IA con la marca Westlabs — mundo isométrico azul noche, Poppins, celeste para destacar, la mascota West — con voz de ElevenLabs sincronizada palabra a palabra y montaje local con node canvas + ffmpeg. Úsala SIEMPRE que Alba pida un vídeo, reel, short o TikTok sobre una noticia, lanzamiento o herramienta de IA (Muse, ChatGPT, Gemini, Claude, una ley, un dato…), aunque diga solo "hazme un vídeo de X", "vídeo para Instagram sobre Y", "un reel explicando Z", "el vídeo de la semana", o pida "la idea y el guion" para un vídeo. También cuando quiera cambiar, rehacer o versionar un vídeo ya hecho con esta skill. NO es para posts de texto (posts-linkedin), infografías estáticas (infografias-westlabs) ni vídeos con cámara (talking head).
---

# Vídeos Westlabs: noticias de IA en vertical

Produce un vídeo de unos 40-50 segundos, 1080×1920, con esta cadena:
**idea → guion → voz (ElevenLabs) → tiempos de palabra → escenas → render → revisión → entrega**.

Todo el montaje es local y determinista: un motor en Node (`scripts/engine.js`) dibuja cada fotograma con canvas y lo
entrega a ffmpeg. No hace falta ningún editor de vídeo. Lo único que cuesta créditos es la voz.

## Qué leer y cuándo

| Momento | Archivo |
|---|---|
| Antes de proponer la idea y escribir el guion | `references/guion.md` |
| Al generar la voz y sacar los tiempos | `references/voz.md` |
| Al escribir `escenas.js` (API del motor, zonas seguras, catálogo de escenas, errores típicos) | `references/escenas.md` |
| Para colores, tipografías y reglas del manual de marca | `references/marca.md` |
| Al redactar el copy de Instagram (post, comentario fijado, fuentes, historias) | `references/copy.md` |
| Para ver un vídeo completo que funcionó | `examples/muse/escenas.js` |

## Flujo de trabajo

### 0. Entender el encargo (1 minuto)
Si Alba solo da el tema ("un vídeo sobre Muse"), el objetivo por defecto es **maximizar guardados y compartidos**:
una noticia convertida en algo útil para el espectador. Pregunta solo si falta algo que cambie el vídeo
(tema, público, duración distinta, si lleva marca Westlabs o no). No preguntes qué voz usar: elige y dilo.

### 1. Investigar (siempre, aunque creas saber la noticia)
Busca en la web la noticia **y** una fuente crítica. Verifica cada cifra que vaya a decirse en voz alta o escribirse
en pantalla. Apunta para cada dato: fuente, fecha y qué NO dice la fuente. Las noticias de IA salen a diario y la
memoria del modelo va con meses de retraso: un dato inventado en un vídeo de marca es el peor resultado posible.
Si un dato solo tiene una fuente, el vídeo puede usarlo, pero dilo en la entrega para que Alba lo compruebe.

### 2. Proponer la idea y el guion
Sigue `references/guion.md`. Entrega en el chat: 2-3 ideas con gancho (una recomendada), el guion elegido por
bloques, el texto de portada y el comentario fijado. **Para antes de generar la voz**: pregunta si adelante.
La voz cuesta créditos y cambiar el guion después obliga a regenerarla.

### 3. Preparar el proyecto
```bash
mkdir -p <carpeta>/video-<tema> && bash <skill>/scripts/setup.sh <carpeta>/video-<tema>
cp <skill>/examples/muse/escenas.js <carpeta>/video-<tema>/escenas.js   # base para editar
```
`setup.sh` instala ffmpeg, canvas y las fuentes dentro del proyecto (unos 30 s la primera vez). La carpeta
queda con `img/`, `salida/` y `node_modules/`.

### 4. Voz y tiempos
Sigue `references/voz.md`: una generación de ElevenLabs con el guion, descarga `voz.mp3` y guarda el array
`words` que devuelve el conector en `words.json`. Ese array es el que sincroniza subtítulos y animaciones,
así que no lo transcribas aparte (cuesta créditos y es lo mismo).

### 5. Recortar imágenes (si las hay)
Logos, mascotas o capturas que Alba pase o que encuentres: recorta el sujeto con Vision de macOS, sin instalar nada:
```bash
swift <skill>/scripts/cutout.swift img/original.png img/recorte     # genera img/recorte_1.png con alfa
```
Funciona muy bien con fondos lisos y objetos 3D. Para un logo plano sobre blanco, mejor alfa por color
(ver `escenas.md`, "Logotipos"). Las poses de West ya vienen recortadas en `assets/west/` y el motor las carga solas.

### 6. Escribir `escenas.js`
Una escena por bloque de guion (normalmente 8-10). Cada una tiene su segundo de inicio tomado de `words.json`,
una posición de cámara, lo que pasa en el mundo 3D y una capa 2D opcional. `references/escenas.md` explica la API
y las reglas de composición; el ejemplo de Muse muestra cada recurso en uso (cubo que cae, podio Nº 1, fábrica
que traga mensajes, pasos de un ajuste, dos columnas a escala, bocadillos de respuesta, lupa sobre un importe).

Claves para que quede bien:
- Los subtítulos ocupan la franja superior (y 300-520) y lo importante de la escena va en el centro-bajo.
- Cada gesto visual nace en el instante en que se dice su palabra: toma el `start` de `words.json`.
- Un impacto por bloque como mucho (`HITS`): sacudida y destello. Más de eso cansa.
- Resalta en `KEY` las 15-20 palabras que llevan el mensaje: salen en caja celeste.

### 7. Renderizar y revisar (en este orden)
```bash
node <skill>/scripts/engine.js <proyecto> sheet hoja.png 1 4 7 12 18 24 30 36 42   # hoja de fotogramas
node <skill>/scripts/engine.js <proyecto> cover                                   # portada
node <skill>/scripts/engine.js <proyecto> video                                   # mp4 + srt (30-60 s)
```
Mira la hoja con la herramienta de lectura de imágenes **antes** del vídeo: cuesta 3 segundos y detecta el 90 %
de los problemas (textos que se pisan, personajes fuera de encuadre, paneles cortados). Después del vídeo,
saca una hoja de transiciones con ffmpeg (`escenas.md`, "Revisión") y mira dos o tres momentos de cámara.
Itera hasta que no haya nada que corregir. Nadie puede oír el audio aquí: dilo en la entrega.

### 8. Copy de Instagram y entrega
Escribe el copy siguiendo `references/copy.md` (post, comentario fijado, comentario con fuentes, historias,
versión corta) y guárdalo en `salida/<name>-copy.md`. Envía el mp4, la portada y el copy con la herramienta de
archivos, y pega el post y el comentario fijado en el mensaje para que se copien sin abrir nada.
En el mensaje también: qué se cambió del guion y por qué, y lo que Alba debe comprobar antes de publicar
(dato de una sola fuente, ruta de un menú no verificada, licencia de ElevenLabs si es uso comercial y el plan es
gratuito). Los pendientes no se esconden: se listan.

## Decisiones ya tomadas (no las vuelvas a abrir)

- **Formato:** 1080×1920, 30 fps, H.264 crf 17, audio normalizado a -14 LUFS. Sin música: Alba la añade
  en la app al publicar, porque las tendencias cambian cada semana.
- **Duración:** 40-50 s. Si el guion pasa de 55 s, recorta el guion, no aceleres la voz.
- **Voz por defecto:** Laura López (ElevenLabs, `yiWEefwu5z3DQCM79clN`), castellano de España, clara y dinámica.
  Modelo `eleven_v4`. Una sola toma salvo que Alba pida variantes.
- **Marca:** fondo negro-azul, celeste `#6BC3E1` para destacar, azul `#1E355F`, lima `#C8FF2E` solo en una
  etiqueta pequeña por vídeo. Poppins en todo el texto (Alba lo pidió así; el manual reserva All Round Gothic
  para titulares pero en vídeo no está instalada). Sin logo de Westlabs dentro del vídeo (la marca se lee en el
  traje de West); en la portada sí, pequeño, porque así están todas las del feed.
- **Portada:** sigue la pauta del feed real (`marca.md`, "Portada"): fotograma oscurecido, titular Poppins 600
  a la izquierda en 2 líneas con una palabra en celeste, logo pequeño, fecha. Siempre comprueba el recorte 4:5.
- **West** sale siempre: es el narrador silencioso. Señala, piensa, celebra, se confunde o saluda según el bloque.
- **Mascotas o logos de terceros** (la mascota de Muse, el icono de una app) se usan si Alba pasa las imágenes:
  son material de prensa y dan mucho más impacto que recrearlos.
- **Cifras que se dicen en voz:** en el prompt de ElevenLabs van en letra ("ochocientos ochenta y ocho") y en
  `words.json` se fusionan en una sola entrada con el número ("888") para los subtítulos. Ver `voz.md`.

## Lo que no se hace

- Afirmar en el vídeo algo que una sola fuente dice y las demás no, sin avisarlo en la entrega.
- Reproducir pantallas reales de una app como si fueran capturas: las recreaciones llevan el rótulo
  "Recreación: el menú puede variar" (`src()`), salvo que Alba pase capturas de verdad.
- Lenguaje que acuse ("te roba", "te espía") cuando la fuente dice "usa por defecto y se puede desactivar".
  El gancho fuerte se consigue con el dato concreto, no con el adjetivo.
- Regenerar la voz para probar: cada llamada cuesta créditos. Si hay que cambiar una frase, cambia solo esa
  frase y regenera una vez.
