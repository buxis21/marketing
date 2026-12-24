# Marketing Westlabs (antes Orquestador de agentes de marketing)

Contexto para Claude Code. Este repo continúa una conversación con Alba (Westlabs); el resumen completo está en `docs/conversacion.md`. Léelo antes de cambiar nada.

## Qué es

- Una página (artefacto de Claude) que Alba tiene instalada como app de escritorio. Se llama "Marketing Westlabs" (título del artefacto y `<title>`). Artefacto: https://claude.ai/artifact/HTHXcgUsU2vGgZqfyhkVgT (slug `853dbe02-a87d-4bbb-b9a6-e4bf65aa7298`).
- Para publicar, usa las herramientas de artefactos de Claude (`publish_files` con `slug`) y sube los archivos de `site/`. Primero llama a `list_files`.
- No crees un artefacto nuevo: la app instalada es esta.
- Capacidades declaradas: `db`, `user`, `sample` (con imágenes), `ui` (claims: all), `desktop` y `mcp` (conectores `WESTLABS` y `Metricool Social Media Management`, solo herramientas de lectura). Se cambian con `declare_capabilities`, pasando siempre la declaración entera, antes de publicar el código que las usa.
- Arriba a la derecha sale el botón "Instalar en el ordenador" (o "Abrir la app" si ya está instalada), solo donde Claude ofrece instalar (`desktop.install.state()`); dentro de la propia app no sale. Alba lo pidió de vuelta el 10 de diciembre.
- Dentro de la app, `desktopSetup()` pone el icono, que es la bola, y llama a `setOptions` siempre con las mismas opciones. Si cambian, la ventana se recarga sin parar.

## Cómo funciona

- **Menú de entrada (`menuView`, `#inicio`):** oscuro, con dos tarjetas: Agentes de marketing (la bola) y Meta Ads. La marca de arriba a la izquierda vuelve al menú.
- **Portada de agentes (`home`, `#agentes`):** oscura, con la bola de píxeles en el centro (`orbFrame`, render por píxel con tramado). Las líneas (`drawWires`) van de la bola a las tarjetas de los agentes.
- **La bola es el orquestador (id `orq`).**
  - Responde con bloques ` ```encargo <id> `.
  - La página los convierte en tarjetas con el botón "Abrir en <agente>".
  - Ese botón abre un chat del agente con el encargo escrito y el material adjunto.
- **Agentes:**
  - `ideas` → skill `ideas` (`skills/ideas/`, de este repo). Qué publicar esta semana y en qué red a partir de un tema, o cómo trocear una pieza hecha (cubre Ideas/calendario y Reutilización del plan). No escribe textos: acaba con «Para encargar», una línea por pieza, que Alba pega en el orquestador o envía con «Enviar a…». Es el primero de la lista para que salga arriba.
  - `video` → `buxis21/westlabs-video`: plano del reel y encargo para `build.py`.
  - `montaje` → skill `reel-montaje` (`skills/reel-montaje/`, de este repo). Planifica un reel con fotos y vídeos ya hechos: qué material entra, orden y duración de los planos, textos, música y cierre, y deja el «Encargo para montar el reel», que se monta con ffmpeg en el ordenador donde están los archivos. Los casos de éxito con transcripción siguen siendo de `video`.
    - Antes de cada respuesta, la página lee los reels publicados en Metricool (`mtrLoad`, `mtrText`; conector `Metricool Social Media Management`, solo `getAnalyticsDataByMetrics` y `getBestTimeToPostByNetwork`, capacidad `mcp`) y se los pasa al agente con las medias ya calculadas. De ahí salen los arranques y la hora sugerida. Si Metricool falla o tarda más de 15 s, el agente responde sin datos y lo dice. No publica ni programa nada.
    - Métricas: IGRE02 fecha, IGRE03 texto, IGRE06 enlace, IGRE11 alcance, IGRE23 visualizaciones, IGRE24 visionado medio (se lee como segundos), IGRE28 % que pasa de 3 s, IGRE12 guardados, IGRE21 compartidos. IGRE26 (duración) e IGRE27 (retención) llegan vacías. Todo llega como texto.
  - `publi` → `buxis21/publi-westlabs`.
  - `newsletter` → `buxis21/newsletter`.
  - `portadas` → skill `carrusel-instagram-westlabs` (no es un repo): prepara el guion del carrusel y el "Encargo para montar el carrusel", que se hace en una conversación de Claude con la skill. `sync.py` lee su `SKILL.md` de las skills sincronizadas en `~/.claude/plugins`, de `skills/<nombre>` o de `SKILLS_DIR`; si no la encuentra, deja el agente como estaba.
  - `animados` → skill `videos-westlabs` (vídeos animados de noticias de IA con West y voz de ElevenLabs). Sus textos (`SKILL.md`, `references/guion.md`, `copy.md`, `marca.md` y el copy de ejemplo) están en `skills/videos-westlabs/`; los scripts, la voz y las imágenes de la skill no se suben. El agente hace la idea, el guion y el copy, y deja el "Encargo para montar el vídeo" para una conversación de Claude en el ordenador de Alba con la skill.
  - `reels` → skill `reels-instagram-westlabs` (copy de reels orgánicos a cámara). Sus textos están en `skills/reels-instagram-westlabs/` con el correo de la ruta del Drive cambiado por `<compte>`; el comprobador `comprova_copy.py` no se sube. El agente escribe el copy y deja el "Encargo para guardar el copy" para la skill en el ordenador de Alba, que lo guarda en `copys/`, pasa el comprobador y apunta el seguimiento.
  - `descripciones` → skill `descripciones` (está en `skills/descripciones/`, es de este repo). Escribe lo que va debajo de una pieza al publicarla: Instagram, TikTok y LinkedIn a la vez, con las reglas de cada red. No hace guiones ni anuncios. Es el primer agente del plan por fases (abajo).
  - `historias` → skill `historias` (`skills/historias/`, de este repo). Secuencias de 3 a 6 historias de Instagram: lo que se ve, el texto en pantalla, lo que se dice, el sticker y el cierre. No monta ni publica.
  - `guion` → skill `guion-video` (`skills/guion-video/`, de este repo). El guion hablado de vídeos informativos a cámara en tres variantes por duración: corto (30-60 s), medio (1-3 min) y largo (5-15 min). Sale de `reels-instagram-westlabs` (ganchos, ritmo, voz) y de `guiones-youtube` (estructura del largo: gancho, promesa y retención, cuerpo, payoff, cierre). El reel orgánico de Instagram desde cero sigue siendo de `reels`.
  - El selector «Enviar a…» de cada respuesta incluye también al Orquestador (antes lo excluía), para pasarle un plan de Ideas y que lo convierta en encargos.
  - Con un número impar de agentes, el último sale centrado debajo de la bola (`.node.C`).
- **Adjuntos (`addFiles`):**
  - Vídeos (.mov, .mp4…): no se suben. El navegador lee su duración y tamaño y saca 4 fotogramas en JPEG, que van como imágenes en ese mensaje. Quedan en `c.vids` (pestaña Material) con el nombre del clip, igual que su transcripción. El habla sigue saliendo de la transcripción. Los .mov HEVC solo se abren si el navegador sabe decodificarlos; si no, sale un aviso.
  - Fotos HEIC o de más de 5 MB: pasan a JPEG. Si el navegador no abre la HEIC, carga `heic2any@0.0.4` de jsDelivr (o cdnjs) solo en ese momento.
  - Audios: se rechazan, hace falta la transcripción.
  - Nombres: cada foto deja en el chat su nombre y su tamaño (`photoInfo`), y el mensaje dice en qué orden van las imágenes y de qué archivo sale cada una (`imgOrder`). Sin eso los agentes veían las fotos pero no sabían cómo se llamaban.
- **Pestaña Meta Ads (`#meta`, `metaView`):** clara, como los chats. Rediseñada el 23 de diciembre: Alba veía demasiada información. Solo tiene tres bloques; no añadas embudos, gráficos, listas de leads ni tarjetas de veredicto sin que lo pida. Lee la agenda de Westlabs con la capacidad `mcp` (conector `WESTLABS`, solo lectura), siempre con `informe_meta` en modo `cohort`:
  - **Privada** (`metaAccess`, `M.own`): Alba pidió el 23 de diciembre limitarla a ella y a Roger. La pestaña y la tarjeta solo salen a la cuenta propietaria del artefacto (`user.isOwner()`). No se puede filtrar por correo: con invitados de fuera de la organización, `user` no da correos. Esos invitados tampoco tienen `mcp`, así que no pueden leer la agenda aunque se les abra la pestaña. No escribas correos en el repo.
  - **Métricas** (`kpis`): Este mes (siempre al abrir), Mes pasado y Este año, comparadas con el periodo anterior. Dos filas aprobadas por Alba el 24 de diciembre. Resultados: gasto, leads, coste por conversación (la destacada), propuestas enviadas y clientes. Llamadas: llamados en menos de 30 min, hasta la primera llamada y más de 24 h sin llamar (de hoy, no del periodo). Encima, un aviso si ninguna campaña gastó ayer (`noSpend`).
    - Propuestas y clientes salen de `informe_meta` en modo `activitat` (lo que pasó en el periodo); el resto, en `cohort`.
    - Los leads de más de 24 h sin llamar se leen de `conclusions` (`pend24`). «Encara no» incluye descartados: no sirve para eso.
  - **Categorías** (24 de diciembre, pedido por Alba): las crea ella a mano (Copilot, Implementación, FUNDAE…) y pone una por campaña. Se guardan en `data/users/<uid>/meta_categorias` (`cats`, `asg`, `ren`; `ren` recuerda los nombres antiguos de campañas renombradas). El filtro de categoría cambia los KPIs, las campañas y la rapidez; con filtro se suman las campañas una a una (`repFor`) y la espera sale como tramo.
  - **Campañas** (`adsModel`, `campRows`, `adsList`), de los últimos 30 días. Cada una es una sola línea: estado, nombre, categoría, leads y coste por conversación; al pulsarla se abre el resto (pedido por Alba el 24 de diciembre: no vuelvas a poner más datos en la línea). El título es el nombre de la campaña; el del anuncio solo sale si la campaña tiene más de uno.
    - Filtros combinables sobre la lista: estado (`M.est`, `ESTADOS`: todas, activas, paradas, por arreglar) y categoría (`M.fil`, el mismo filtro de arriba). El de estado solo afecta a la lista, no a los KPIs.
    - Al final salen las antiguas, sin gasto en 30 días, como «Terminada», con sus cifras de siempre y sin diagnóstico.
    - Al abrir una campaña (`detail`): pasos numerados con lo que hay que hacer con el anuncio, por qué, cuándo volver a mirarla y qué evitar (`plan`, un plan por estado), ideas para el anuncio nuevo si hace falta (`IDEAS`) y dónde se pierden los leads, con los pasos para arreglar el primero que falla (`steps`). Alba pidió este detalle el 23 de diciembre.
    - Reglas de `judge` (guía de Meta Ads de Alba): 3 veces el CPL medio sin leads, apagar; más de 10 leads, coste por conversación frente a la media (50 % peor, floja); más de 25 leads, coste por propuesta; sin gasto en 7 días, sin entrega; más de la mitad del gasto y coste por conversación igual o mejor que la media, ganadora; CTR por debajo del 1 % con 1.000 impresiones, no engancha; si no, pocos datos.
    - Activa: gastó ayer. Si ninguna gastó ayer, sale un aviso con la fecha del último gasto.
    - En periodos largos `informe_meta` puede devolver el nombre antiguo de una campaña renombrada. Los 7 últimos días traen el actual: la página pide cada campaña por ese nombre (filtro `campanya`) y así sabe con qué nombre sale en 30 días (`alias`).
  - **Rapidez de la primera llamada** (`speed`), del periodo elegido: todo el equipo o un comercial (filtro `responsable`). Salen solos los que llevan leads en ese periodo; con dos o más, aparece la comparación. La agenda agrupa de 5 a 30 minutos, así que se mide «en menos de 30 min» y no los 15 de la guía. Las tarjetas de resumen solo salen al elegir a una persona, porque las del equipo ya están arriba. La agenda cuenta el primer contacto: llamada, WhatsApp o correo.
  - **Aspecto** (24 de diciembre, pedido por Alba): sigue el estilo de su artefacto «Calendario de formaciones», solo en esta pestaña y sin poner ningún calendario. Inter fina (400 y 500), tamaño 12,5 px, tarjetas blancas con línea fina y esquinas de 12 px, sin sombras ni rellenos de color, pastillas en pastel, filas con un hilo de color a la izquierda y etiquetas en gris. «GESTIÓN INTERNA» no es la referencia. Las variables están en `.mview` y no afectan al resto de la app.
  - Los datos del conector son reales: nunca los copies en la página ni en el repo.
- **Chats:** se guardan con `db` en `data/users/<uid>`. Cada chat es un documento `c_…` y sus mensajes van en `data/users/<uid>/cmsgs/<chatId>`.

## Plan por fases del flujo de contenido (23 dic)

Alba aceptó pensar los agentes por fase del flujo, no por red social: una idea entra, pasa de agente en agente y cada red es solo un formato de salida. La voz, la marca, el público y los productos van en `reglas/comun.md` una sola vez; las skills solo dicen qué hace cada formato, y se nombran por lo que producen (`guion-video`, `historias`, `descripciones`, `portada`, `reel-montaje`), con la red como parámetro.

1. **Idea y planificación:** **Ideas y calendario (hecho)**, que cubre también Reutilización (trocear una pieza hecha) como segundo modo de la misma skill.
2. **Guion y texto:** **Guiones de vídeo (hecho)**, **Historias de Instagram (hecho)** y **Descripciones (hecho)**.
3. **Producción:** Vídeo animado (`animados`, ya), **Edición de reels con fotos y vídeos (hecho**, agente `montaje`; la página solo planifica y entrega el encargo; el montaje es local), Portadas (`portadas`, ya), Carruseles e infografías (`carrusel-instagram-westlabs`, `infografias-westlabs`).
4. **Distribución:** Publicidad y Newsletter (ya). Opcional: Revisión de marca, que repasa cualquier texto antes de publicar (voz, plural, sin hype, CTA).

Orden para montarlo: primero Descripciones e Historias (solo texto, funcionan del todo en el artefacto), luego Portadas, y los dos de vídeo quedan como planificadores que generan encargo.

## Actualizar las reglas de los agentes

1. Las reglas fijas están en `reglas/`:
   - `comun.md` va delante de todos los agentes.
   - `orquestador.md` son las reglas del orquestador.
2. Pon los repos de los agentes en `repos/<nombre>`. Esta carpeta no se sube al repo; si falta uno, `sync.py` lo clona.
3. Ejecuta `python3 sync.py --pull`. Regenera `site/agentes.json` y `site/agentes/*.md`.
4. Vuelve a publicar `site/` en el artefacto.

## Reglas

- **Este repo es público.** No subas material de clientes. Por ejemplo, `site/ejemplos/igan.json` lleva las transcripciones reales del reel de Igan y está en `.gitignore`; solo vive en el artefacto.
- La página no ejecuta scripts ni envía correos. Lo que haya que ejecutar se entrega como "Encargo para Claude Code".
- Textos de la interfaz en castellano, sin emojis.
- Diseño:
  - Poppins (Meta Ads usa Inter, ver su apartado).
  - Navy `#1E355F`, celeste `#6BC3E1`.
  - Portada oscura; chats claros.
  - Letra contenida: Alba pidió un tamaño algo más pequeño.
