# Conversación de origen (diciembre de 2026)

Resumen de la sesión de Claude Code en la que se creó este orquestador, para seguir desde aquí.

## Lo que pidió Alba, en orden

1. Un artefacto que se conecte por detrás a sus agentes de GitHub, con chats en los que se puedan adjuntar archivos.
2. Empezar por el creador de vídeos (`westlabs-video`) y después por el de portadas de Instagram.
3. Orquestar varios agentes, no solo uno. Cada agente está entrenado para hacer siempre lo mismo de la misma forma.
4. El panel "coordinador que reparte" no le gustó. Pidió algo general: elegir un agente, entrar, hacerle peticiones y ver sus chats. Todo vinculado a GitHub, con colores claros y sencillos.
5. Instalarlo en su ordenador. Ya lo tiene instalado.
6. Los agentes serán de marketing. Quería en el centro una bola en 3D hecha de píxeles, inspirada en un anuncio con una esfera brillante y herramientas conectadas alrededor, y que los agentes salieran de ella. Pidió un repo nuevo para el orquestador.
7. Quitar el botón de instalar.
8. Migrar la conversación a este repo.
9. Letra algo más pequeña en todos los apartados.

## Lo que se ha hecho

- Primera versión: director de montaje solo para vídeo.
- Segunda: panel coordinador (descartado).
- Tercera: espacio claro de agentes con chats ("Agentes Westlabs"), instalado como app.
- Versión actual: orquestador de marketing, publicado en el mismo artefacto que la app instalada:
  - Portada oscura con bola de píxeles (render 120×120 con luz, anillo, cuadrícula que gira y tramado).
  - Tarjetas de cristal unidas a la bola con líneas de píxeles.
  - El orquestador reparte las peticiones entre los agentes.
  - Chats por agente, con adjuntos.
- `sync.py` copia las reglas y la documentación de cada repo en la página, con el commit del que salen.
- Las pruebas se hicieron con Playwright, con Claude simulado, en escritorio y en móvil.

## Decisiones

- **Agentes de marketing:** Vídeo, Publicidad, Newsletter y Portadas de Instagram.
- **Correos de formaciones** queda fuera por no ser de marketing. Sus chats antiguos siguen guardados, pero no se muestran.
- **Límites de la página:** no puede leer GitHub en directo ni ejecutar scripts. Por eso existe `sync.py`, y el "Encargo para Claude Code" sirve para lo que haya que ejecutar.
- **Correos:** nunca se envían; como mucho se deja un borrador en Gmail, desde Claude Code.
- **Diseño de la bola:** solo los colores de Westlabs, sin logos ni marcas del anuncio de referencia.

## Pendiente

- Hecho (10 dic): el agente de Portadas de Instagram sale de la skill `carrusel-instagram-westlabs`. Hace la fase de texto (preguntas y guion) y deja el encargo para montar el carrusel con la skill en Claude. Si Alba lo tenía en otro sitio, se cambia en `sync.py` y `reglas/portadas.md`.
- Hecho (10 dic): el artefacto duplicado del orquestador ya no existe; solo queda la app instalada.
- Opcional: una tarea programada que pase `sync.py --pull` y vuelva a publicar cada noche.
- Hecho (15 dic): agente de Vídeos animados (id `animados`) con la skill `videos-westlabs`, que Alba pasó como archivo. Hace la idea, el guion, los datos por verificar y el copy; el montaje (voz, escenas, render) se hace con la skill en su ordenador. Es distinto del agente de Vídeo (reels con clips grabados).
- Hecho (16 dic): agente de Reels de Instagram (id `reels`) con la skill `reels-instagram-westlabs`, que Alba pasó como archivo. Escribe el copy completo en el formato de `copys/` y deja el encargo para que la skill lo guarde, pase el comprobador y apunte el seguimiento en el Drive. Publicidad se queda con los anuncios de pago.
- Hecho (17 dic): los chats aceptan vídeos (.mov, .mp4) y fotos HEIC. De cada vídeo se envían duración, tamaño y 4 fotogramas; el agente de Vídeo dice qué se ve en cada clip y sigue pidiendo la transcripción para lo que se dice. Las HEIC y las fotos grandes pasan a JPEG en el navegador.
- Hecho (22 dic): dos pestañas al entrar, Agentes y Meta Ads. La de Meta Ads lee la agenda de Westlabs por el conector y sigue la guía de Meta Ads de Alba para revisar cada día, cada semana y cada mes.
- Hecho (22 dic): al entrar sale un menú para elegir entre Agentes y Meta Ads; Meta Ads pasa a fondo claro; el repo pasa a llamarse `marketing`.
- Hecho (22 dic): Meta Ads pasa a ser solo un panel de KPIs de la agenda (por periodo y comparado con el anterior), sin listas de revisión, notas, objetivos ni lectura de Claude.
- Hecho (22 dic): la app pasa a llamarse "Marketing Westlabs". En Meta Ads, tabla de anuncios con estado (activo), desempeño y qué hacer según la guía, y tarjetas de funciona o darle una vuelta, subir presupuesto y reformular.
- Hecho (23 dic): Alba aceptó organizar los agentes por fase del flujo de contenido (idea, guion y texto, producción, distribución), con la red como parámetro y la voz de Westlabs una sola vez en `reglas/comun.md` (el plan completo está en `CLAUDE.md`). Primer paso: agente de Descripciones (id `descripciones`) con la skill `descripciones`, escrita en este repo (`skills/descripciones/`). Entrega la descripción de Instagram, TikTok y LinkedIn a la vez a partir de una pieza ya hecha; el orquestador lo encarga después del agente que hace la pieza. Siguientes: Historias de Instagram y Guiones de vídeo.
- Hecho (23 dic): agente de Historias (id `historias`) con la skill `historias`, escrita en este repo. Secuencias de 3 a 6 historias de Instagram (anuncio, reutilización, detrás de cámaras, conversación, noticia) con lo que se ve, el texto en pantalla, el sticker y el cierre. Con él quedan hechos los dos agentes de solo texto del plan; el siguiente paso es Guiones de vídeo.
- Hecho (23 dic): agente de Guiones de vídeo (id `guion`) con la skill `guion-video`, escrita en este repo a partir de `reels-instagram-westlabs` y `guiones-youtube`. Una sola skill con la duración como variante: corto (30-60 s), medio (1-3 min) y largo (5-15 min). Reels de Instagram se queda con el reel orgánico desde cero y su flujo del Drive. Con esto está hecha la fase de guion y texto del plan.
- Hecho (23 dic): agente de Ideas y calendario (id `ideas`) con la skill `ideas`, escrita en este repo. Dos modos: plan de la semana a partir de un tema (un tema, varios ángulos, pilares de Westlabs, reparto de caras, valor antes que venta) y troceado de una pieza hecha (cubre Reutilización). Acaba con «Para encargar», y el selector «Enviar a…» ya permite mandarlo al orquestador. `main` se puso al día con la rama antigua y los agentes nuevos.
- Hecho (23 dic): agente de Edición de reels (id `montaje`) con la skill `reel-montaje`, escrita en este repo. Planifica un reel con fotos y vídeos ya hechos (material, planos, textos, música) y deja el encargo para montarlo en el ordenador. Es distinto de Vídeo, que monta casos de éxito desde transcripciones. Además, las fotos adjuntas llegan ahora a todos los agentes con su nombre, su tamaño y su orden. Siguiente de la fase de producción: infografías (los carruseles ya los cubre Portadas).
- Hecho (23 dic): Edición de reels lee los reels publicados y las mejores horas de Metricool (solo lectura) antes de cada respuesta, propone dos o tres arranques apoyados en los que mejor retienen y sugiere la hora.
- 23 dic: Meta Ads, rediseñada a petición de Alba porque tenía demasiada información: métricas de este mes, mes pasado o este año; campañas con su nombre de la agenda y un botón de estado a la izquierda que abre qué hacer según la guía; y rapidez de la primera llamada por comercial. Se quita todo lo demás.
- 23 dic: en Meta Ads, el «qué hacer» de cada campaña pasa a ser un plan por pasos según la guía (qué hacer, por qué, cuándo volver a mirarla, qué evitar e ideas para el anuncio nuevo), y las vistas se hacen más pequeñas tomando como referencia el artefacto «Calendario de formaciones».
- 24 dic: la referencia visual de Meta Ads es el artefacto «Calendario de formaciones» (no «GESTIÓN INTERNA», que se probó por error). Alba quiere solo el estilo, sin calendario: Inter fina, tarjetas blancas de línea fina, pastillas en pastel. Mismo contenido.
- 24 dic: Alba pide en Meta Ads categorías creadas a mano para agrupar y filtrar campañas, KPIs de llamadas a la primera vista, y campañas más reducidas que se abran al pulsar, con filtro de estado (activas, paradas) y de categoría combinados. El filtro de categoría cambia toda la pestaña; el de estado, solo la lista.
