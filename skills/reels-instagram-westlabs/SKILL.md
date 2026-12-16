---
name: reels-instagram-westlabs
description: Fes-la servir SEMPRE que es demani el copy, el guió o el text d'un reel, vídeo curt o Story orgànic de Westlabs (Instagram, i la còpia que va a LinkedIn o TikTok), en català o castellà. S'activa amb "/reels-instagram-westlabs + tema", "fes-me el copy del vídeo de X", "guió per a un reel", "què ha de dir el Roger a càmera", "què pengem aquesta setmana a Instagram", "idees de reels", "passa aquest post a vídeo" o "escurça'm el reel". Busca referències (shorts de YouTube transcrits o el banc de ganxos propi), escriu el text per dir a càmera a la mida del temps, el text en pantalla, la portada, el peu d'Instagram i la descripció de LinkedIn, amb dos ganxos alternatius, i ho desa al projecte de reels del Drive amb el seguiment. Substitueix la skill antiga /reel. NO és per a anuncis de pagament de Meta (anuncis-instagram-westlabs), carrusels d'Instagram (carrusel-instagram-westlabs), vídeos llargs de YouTube (guiones-youtube) ni posts de LinkedIn (posts-linkedin-westlabs).
---

# Reels d'Instagram de Westlabs

Tema: `$ARGUMENTS`. Aquesta skill escriu tot el text d'un reel orgànic de Westlabs: el que es diu a càmera i el que l'acompanya. Qui grava, edita i publica és sempre algú de l'equip; l'agent no publica res enlloc.

## On és el projecte
Carpeta del Drive compartit: `Westlabs/02_Màrqueting/03_Instagram/01_Agente Copy Reels/` (a partir d'ara, l'arrel). En aquest Mac el Drive és a `~/Library/CloudStorage/GoogleDrive-<compte>/Unidades compartidas/`. Si la sessió no és en aquesta carpeta, treballa-hi amb rutes absolutes. Abans de res, llegeix en aquest ordre:
1. `CLAUDE.md` de l'arrel (si contradiu aquesta skill, mana el `CLAUDE.md`).
2. `context/westlabs.md` (qui som, qui surt a càmera, públic, pilars, to, llista negra, CTA que existeixen), `context/proves.md` (els únics casos reals que es poden explicar com a viscuts) i `context/idees.md` (banc d'idees).
3. `seguiment.md` (què hi ha en preparació i publicat, per no repetir ganxos ni temes i per equilibrar pilars i persones).
4. Els dos darrers fitxers de `copys/` sense `-v1`, per agafar la veu que l'equip ja ha donat per bona.

## Flux

### 1. Brief
Treu del missatge el que ja hi sigui i pregunta, en un sol missatge, només el que falti:
- Tema. Si no n'hi ha, proposa'n 3 de `context/idees.md` en una línia cadascun (mira que no estiguin ja fets) i espera.
- A qui va: al gerent o propietari d'una pime (per defecte), a qui treballa en una empresa sense dirigir-la, o a tots els públics. Canvia el tracte, els exemples i les solucions, així que val la pena saber-ho.
- Qui surt: si no ho diuen, proposa-ho segons `context/westlabs.md` (Alba, formació i consultoria; Roger, programari, agents i automatitzacions) i mira a `seguiment.md` qui ha sortit menys.
- Durada: 30 a 60 segons per defecte. Més llarg només si l'equip ho diu per a aquest reel.
- Idioma: català per defecte.
- Format: una persona a càmera (per defecte), diàleg entre dues, o pantalla compartida (per al pilar Banc de proves).
Si l'equip diu «fes-me'l» amb un tema, no preguntis: escriu amb els valors per defecte i digues al final què has suposat.

### 2. Referències
Serveixen per veure com la gent explica el tema en vídeo curt i quins ganxos obren. Se n'agafa l'estructura i les idees, mai les frases, i es reescriu de zero amb la veu de Westlabs.
1. Amb `WebSearch`, busca 3 a 5 shorts de YouTube sobre el tema, en castellà i anglès (en català quasi mai n'hi ha). Restringeix la cerca al domini `youtube.com` (`allowed_domains`) i posa «shorts» a la consulta: una cerca oberta torna articles i cap vídeo. Queda't amb vídeos curts d'algú explicant el tema a càmera.
2. Per a cada vídeo, obre amb el navegador integrat (`preview_start` amb `url` la primera vegada, després `navigate`) aquesta adreça, amb l'enllaç del vídeo codificat:
   `https://tactiq.io/tools/run/youtube_transcript?yt=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3D<ID>`
   Un enllaç `youtube.com/shorts/<ID>` es passa a `watch?v=<ID>`. Espera 3 a 5 segons i llegeix-la amb `get_page_text`. Si no surt transcripció, passa al següent. Tanca les pestanyes que obris.
3. Apunta per a tu, de cada un: com comença, com explica el tema i com tanca.
Si el navegador no està disponible, si després de dos vídeos no hi ha transcripció, o si el tema és sobre Westlabs mateix (pilars Des de dins i Ponent, on no hi ha res a buscar fora), fes servir `references/ganxos.md` d'aquesta skill, que recull les estructures que funcionen en vídeo curt. També es pot fer servir en qualsevol cas com a complement. Si has trobat enllaços però no els has pogut transcriure, deixa'ls igualment a la línia «Referències:» amb «(no transcrits)», perquè l'equip els pugui mirar.

### 3. Escriure
Escriu el copy sencer amb el ganxo que recomanis i deixa dos ganxos alternatius al final del fitxer, perquè l'equip pugui triar sense esperar una segona ronda.

**El text per dir a càmera**
- S'escriu per a l'orella: frases que es diuen d'una tirada, paràgrafs curts, zero sigles sense explicar. Si no ho diríeu a un client prenent un cafè, fora.
- Ganxo als primers 3 segons: una pregunta, el problema del client, un terme que no coneixen o el resultat. Sense «hola», sense «avui us porto», sense anunciar el que vindrà. Tria un tipus de ganxo diferent del dels dos darrers reels de `seguiment.md` (la taula de `references/ganxos.md` en dona nou): si tots comencen amb «Ens ho pregunten a moltes reunions», el compte sembla una plantilla.
- Si el tema toca un reel anterior (per exemple, dades i shadow AI comparteixen el compte d'empresa), canvia l'angle i la solució perquè no sembli el mateix vídeo, i digues a «Falta» que millor no publicar-los seguits.
- Una sola idea, amb un exemple concret. Si l'exemple no és a `context/proves.md`, es presenta com a exemple («imagina't», «per exemple») i mai com a cas viscut. Cap xifra, client, anècdota ni cita que no surti de `context/`.
- Termes tècnics, sí (tokens, vectors, al·lucinar, agent), però cadascun explicat just després de dir-lo, perquè ho entengui algú que no sap res d'IA. L'equip ho va demanar així en el reel de com funciona la IA.
- Si el tema és tècnic, explica'l amb una cosa que qui mira pugui fer al moment («Hi havia una vegada...», què ve després?) o amb una comparació de la vida diària. Una sola comparació per copy, i que serveixi per explicar alguna cosa.
- Si el tema és un problema (shadow AI, dades, estafes), explica per què passa, quin risc té i les solucions pràctiques. Si el vídeo va per a treballadors o per a tothom, dona solucions per a l'empresa i també per a qui la fa servir pel seu compte. Això va ser el canvi que l'equip va demanar entre la primera versió i la definitiva del reel de la shadow AI.
- Tanca amb una pregunta curta per als comentaris. CTA comercial només si existeix de debò a `context/westlabs.md`. Cap promesa de «aviat us ensenyem» si no hi ha res planificat a `seguiment.md`.
- Ritme: unes 2,5 paraules per segon. 30 s són unes 75 paraules, 60 s unes 150, 90 s unes 225. Compta les paraules amb el comprovador (pas 5), no a ull: el primer esborrany sol sortir un 10 o 20 % més llarg del que sembla. Posa la durada arrodonida a 5 s a la capçalera. Si surt més llarg del que han demanat (o de 60 s amb la durada per defecte), retalla tu abans de lliurar; no lliuris amb la retallada pendent a «Falta». Només si l'equip ha dit que aquest reel pot ser més llarg es deixa com està.
- Veu: l'empresa sempre en plural («a Westlabs», «hem vist», «recomanem»). Qui surt a càmera pot parlar en primera persona de la seva experiència («jo ho vaig provar»), però mai com si treballés sol. Tracte informal, de tu o de vosaltres, el mateix en tot el copy. Si surten dues persones, **Nom:** davant de cada torn.
- Res de: construccions «no és X, és Y» en cap variant («no és X, sinó Y», «X no és... És...»); tríades i paral·lelismes decoratius; guió llarg (—); dos punts per crear suspens («La veritat és:»); metàfores decoratives; to de gurú («fes-me cas», «aquest és el futur»); paraules de la llista negra de `context/westlabs.md`; català traduït del castellà o de l'anglès.

**El que acompanya el vídeo**
- Text en pantalla: 3 a 6 rètols de 6 paraules com a màxim, un per bloc del vídeo, amb el segon aproximat on entra cada un. El primer és el ganxo. Molta gent mira els reels sense so, i a qui edita li estalvia haver-los de treure del text.
- Portada: 6 paraules com a màxim, que digui el tema sense repetir el ganxo paraula per paraula.
- Descripció d'Instagram: 2 o 3 línies, properes, amb una pregunta o una picada d'ullet a qui mira i no un resum del vídeo. Màxim 3 emojis. Hashtags: `[hashtags per decidir]` fins que `context/westlabs.md` digui quins.
- Descripció de LinkedIn: més llarga, explica el tema sencer amb la veu de Westlabs per a qui no veurà el vídeo, i tanca amb la mateixa pregunta.
- Dos ganxos alternatius: una frase cadascun, d'un tipus diferent del triat (vegeu `references/ganxos.md`).
Els dos reels que l'equip va donar per bons portaven descripció d'Instagram i de LinkedIn tot i que no les havien demanat, així que van per defecte. Si l'equip diu que només vol el text a càmera, escriu només aquest.

### 4. Fitxer i seguiment
Desa a `copys/<AAAA-MM-DD>-<tema-curt>.md` amb aquest format i res més:

```
# <Títol curt>

<Qui surt> · uns <N> s · publicació <data o [per decidir]> · per a <públic>

## Per dir a càmera

<el text, en paràgrafs curts>

## Text en pantalla
- 0 s · <ganxo en 6 paraules>
- <N> s · <rètol>

## Portada
<6 paraules com a màxim>

## Descripció Instagram
<2 o 3 línies>
[hashtags per decidir]

## Descripció LinkedIn
<text>

## Ganxos alternatius
1. <frase> (<tipus>)
2. <frase> (<tipus>)

## Falta
<només si falta una dada real o hi ha una decisió per prendre; si no, treu la secció>

Referències: <enllaços dels vídeos separats per comes, o «banc de ganxos de la skill»>
```

Versions: la primera vegada, desa'l també com a `copys/<AAAA-MM-DD>-<tema-curt>-v1.md` amb « · primera versió» al títol. Aquest fitxer no es toca mai més. Els canvis que demani l'equip s'apliquen sempre al fitxer sense `-v1`, que és la versió actual. No es creen carpetes noves a l'arrel.

Després afegeix una fila a «En preparació» de `seguiment.md` (data, pilar, qui surt, primera frase, fitxer, estat «copy fet», data prevista) i, si el tema venia de `context/idees.md`, marca-hi la data i el fitxer. No toquis mai «Publicats»: només hi passa un reel quan algú de l'equip confirma que s'ha publicat.

### 5. Revisió abans de lliurar
Passa al fitxer que acabes de desar el comprovador de la skill, que compta paraules i durada i detecta salutacions, construccions «no és X, és Y», guió llarg, llista negra, emojis de més i seccions o mides que no quadren:
`python3 <carpeta d'aquesta skill>/scripts/comprova_copy.py copys/<fitxer>.md`
Arregla els «problemes» abans de lliurar i mira els «avisos». El que la màquina no veu ho repasses tu: llegeix el text en veu alta mentalment i comprova: cap construcció prohibida ni paraula de la llista negra; cap dada, client o anècdota inventats; cada terme tècnic explicat; el públic i el tracte iguals de dalt a baix; la durada que han demanat; el ganxo no repeteix cap primera frase de `seguiment.md`; el podria haver dit qualsevol altra empresa del sector? Si sí, afegeix-hi el detall nostre (Lleida, un exemple d'una formació, com ho fem a Westlabs).

### 6. Entrega
Al xat, el text per dir a càmera sencer i, a sota, en poques línies: la durada, qui surt, la ruta del fitxer, què has suposat i què falta confirmar. La resta (rètols, portada, descripcions, ganxos alternatius) ja és al fitxer; no cal enganxar-ho tot.

## Després del lliurament
- Canvis: edita el fitxer actual i torna a comptar la durada. Si l'equip corregeix el mateix dues vegades, proposa convertir-ho en regla al `CLAUDE.md` de l'arrel.
- Quan diguin que un reel s'ha gravat, editat o publicat, actualitza l'estat a `seguiment.md`. A «Publicats» només amb la confirmació de l'equip; les mètriques les omplen ells als 7 dies.
- En castellà, mateix mètode: tracte de tú o de vosotros constant, i res de castellà traduït del català.
