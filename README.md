# Marketing Westlabs

Página (artefacto de Claude) para trabajar con los agentes de marketing de Westlabs. Está instalada como app de escritorio.

- **Menú al entrar:** se elige entre Agentes de marketing y Meta Ads. Arriba quedan las dos pestañas para pasar de una a otra.
- **Dos pestañas arriba:** Agentes (lo de siempre) y Meta Ads, que enseña los KPIs de las campañas, los anuncios activos con su desempeño y qué hacer con cada uno, y si funciona, si se puede subir el presupuesto o si hay que reformular, con los datos de la agenda de Westlabs.
- **Portada:** fondo azul noche con una bola de píxeles en el centro (el orquestador). De ella salen líneas hacia las tarjetas de cada agente.
- **Orquestador:** se abre al pulsar la bola. Recibe una petición, decide qué agentes la hacen y en qué orden, y prepara un encargo para cada uno. Con "Abrir en <agente>" se abre un chat de ese agente con el encargo escrito y el material adjunto.
- **Agentes:** cada uno tiene sus chats, admite archivos adjuntos y sigue siempre las reglas de su repositorio:
  - Vídeo (`westlabs-video`): plano del reel y encargo para `build.py`.
  - Edición de reels: sale de la skill `reel-montaje` (`skills/reel-montaje/`). El plan de montaje de un reel con fotos y vídeos ya hechos, y el encargo para montarlo en el ordenador.
  - Publicidad (`publi-westlabs`).
  - Newsletter (`newsletter`).
  - Portadas de Instagram: sale de la skill `carrusel-instagram-westlabs`.
  - Vídeos animados: sale de la skill `videos-westlabs` (sus textos están en `skills/videos-westlabs/`).
  - Reels de Instagram: sale de la skill `reels-instagram-westlabs` (sus textos están en `skills/reels-instagram-westlabs/`).
  - Descripciones: sale de la skill `descripciones` (`skills/descripciones/`). El texto que va debajo de una pieza al publicarla, para Instagram, TikTok y LinkedIn a la vez.
  - Historias: sale de la skill `historias` (`skills/historias/`). Secuencias de historias de Instagram con texto en pantalla, sticker y cierre.
  - Guiones de vídeo: sale de la skill `guion-video` (`skills/guion-video/`). El guion hablado de vídeos informativos, corto, medio o largo.
  - Ideas y calendario: sale de la skill `ideas` (`skills/ideas/`). El plan de la semana a partir de un tema, o cómo trocear una pieza hecha. Da trabajo a los demás.

Contexto completo de cómo se hizo: `docs/conversacion.md`. Notas para Claude Code: `CLAUDE.md`.

## Cómo está montado

- `reglas/`: reglas fijas de cada agente.
  - `comun.md`: va delante de todos los agentes.
  - `orquestador.md`: reglas del orquestador.
- `sync.py`: lee cada repo en `repos/<nombre>` (lo clona si falta; con `--pull` trae lo último) y genera:
  - `site/agentes.json`: lista de agentes, con el commit del que salen.
  - `site/agentes/<id>.md`: las instrucciones que se mandan a Claude. Juntan reglas, documentación y ejemplos del repo.
  - `site/agentes/orq.md`: el orquestador con el resumen de cada agente.
- `site/`: la página. `index.html` lo tiene todo (portada, bola, chats). `ejemplos/` guarda el reel de ejemplo con material de un cliente; no se sube a este repo porque es público, solo está en el artefacto.

La página no puede leer GitHub en directo, así que, cuando cambien los repos, hay que pasar `sync.py --pull` y volver a publicar `site/`.

Desde la página no se ejecutan scripts ni se envían correos. Cuando hace falta ejecutar algo, el agente acaba con un "Encargo para Claude Code", que se pega en una sesión con ese repo.

Los chats se guardan en la cuenta de Claude de quien usa la página.

## Artefacto

- Orquestador, el que está instalado como app: https://claude.ai/artifact/HTHXcgUsU2vGgZqfyhkVgT
