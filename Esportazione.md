- **Esporta DXF…**: DXF ASCII R12 (apribile da AutoCAD, BricsCAD, DraftSight, LibreCAD, QGIS),
  unità **metri** (`$INSUNITS = 6`), coordinate nel sistema di riferimento del GeoPackage.
  Layer: `CD_INTERASSI` (le linee d'asse degli elementi disegnati dall'interasse), `CD_SEGNALETICA` (strisce di mezzeria), `CD_BORDI_STRADA` (progetti precedenti), `CD_MARCIAPIEDE`, `CD_PISTA_CICLABILE`, `CD_CARREGGIATA`, `CD_STRADA` (le strade, con le loro caratteristiche nel progetto), `CD_CORSIA`,
  `CD_PARCHEGGIO`, `CD_AIUOLA`, `CD_CORSIA_CICLABILE`, `CD_SEPARATORE_GIALLO`, `CD_SOSTA_BUS`, `CD_SEGNALETICA_GIALLA` (zig-zag e scritta BUS della sosta bus, stalli gialli), `CD_SEGNALETICA_BLU` (stalli blu), `CD_TESTI` (nome, lunghezza, superficie, larghezze) e, se richiesto,
  il contesto `CTX_MURI`, `CTX_MARCIAPIEDI`, `CTX_<livello>`. Ogni elemento è una polilinea chiusa.
- **Esporta 3D…**: vedi sotto. I fotoinserimenti si fanno dal riquadro *Fotoinserimenti* a sinistra.
- **Esporta PDF…**: si apre una finestra con l'elenco dei **gruppi** (tutti, nessuno o solo alcuni, con il numero
  di elementi; gli elementi che non stanno in nessun gruppo sono la voce *Senza gruppo*; senza gruppi c'è *Tutto il progetto*), le pagine da aggiungere e il formato (**A3** o **A4**, sempre
  orizzontale). Planimetrie e sezioni sono disegnate a vettori: si ingrandiscono senza perdere definizione.
  Per ogni gruppo scelto:
  - una pagina con la **planimetria del solo gruppo** (sopra la cartografia di sfondo, con la rotazione della vista),
    in una scala d'uso (1:200, 1:250, 1:500…), con scala grafica, nord e legenda dei tipi con le superfici;
  - una pagina per ogni **sezione** che attraversa il gruppo, disegnata con i soli elementi del gruppo;
  - una pagina per ogni **fotoinserimento** in cui il gruppo si vede davvero (non troppo lontano né nascosto dagli edifici);
    sulla foto ci sono gli elementi del gruppo insieme a quelli senza gruppo, la base comune del progetto (foto senza auto
    e deformazione comprese, se ci sono).
- **Esporta CSV…**: misure di tutti gli elementi, apribile in Excel.
- **Salva progetto…** (`.ciclo`): bordi, elementi e ruoli dei livelli; si riapre con *Apri progetto…* (entrambi propongono la cartella *Documenti\CicloCAD\Progetti*)
  (il GeoPackage viene cercato nel percorso originale o nella cartella del progetto).

## Esportazione 3D (glTF / GLB)

*Esporta 3D…* crea un file `.glb` (glTF 2.0, texture incluse nel file) che si apre in Blender,
Twinmotion, Unreal, Unity, SketchUp, 3ds Max e nei visualizzatori web.

**Aspetto** (materiali realistici, attivi in modo predefinito)
- Texture generate dal programma e incorporate: asfalto, marciapiede in lastre di pietra, cordolo
  in granito, ciclabile in resina rossa, vernice della segnaletica, erba, coppi.
- **Facciate**: 24 varianti, assegnate a ogni edificio, che combinano dodici colori (ocra, rosa antico, rosso mattone,
  avorio, arancio, grigio caldo, giallo Napoli, verde salvia, cipria, sabbia, terra di Siena e il mattone a vista) con
  quattro stili dei piani (finestre con persiane aperte, a volte socchiuse; finestre ad arco con cornice in pietra;
  portefinestre con balconcino in ferro; persiane chiuse con lesene e timpano) e quattro del piano terra (vetrine con
  tende di colori diversi e portoni; bugnato con portone e finestra con inferriata; portico ad archi; serrande). La
  larghezza delle finestre cambia da una variante all'altra; il numero di piani e di campate si adatta a ogni muro.
  Cornice di gronda in cima e **tetto a falde** in coppi (sei tinte, da un edificio all'altro: coppi nuovi, aranciati,
  scuri, sbiaditi, invecchiati, rossi): tutte le falde hanno la stessa pendenza (circa il 32 %), anche su
  sagome irregolari e con cortili; colmi e compluvi seguono l'asse della sagoma e il colmo non sale oltre 3,5 m. Le stesse facciate si vedono nella vista 3D e nei fotoinserimenti.
- **Alberi** dai punti del livello alberi (DBGT: `ALBERO`, tra i livelli consigliati del ritaglio),
  con dimensioni e forme variabili; quelli che cadono sul progetto vengono tolti.
- **Simboli bici** dipinti ogni 25 m sulla pista (due, in versi opposti, se è bidirezionale).
- **Sole** (luce direzionale da sud-ovest) già impostato.
- Senza *Materiali realistici* la scena usa colori uniformi (file più leggero).

**Progetto**: corsia ciclabile in resina rossa con striscia bianca continua e simboli bici;
striscia gialla di separazione in vernice gialla;
marciapiedi e aiuole rialzati (predefinito 15 cm) con cordolo sul bordo esterno; pista
ciclabile a quota strada (o rialzata) con striscia continua verso la carreggiata e mezzeria
tratteggiata se larga almeno 2,5 m; carreggiata con mezzeria discontinua 4,5 / 7,5 m se larga almeno
5,5 m; corsie con le sole strisce scelte nella scheda *Opzioni* (come sulla mappa); parcheggi con linea continua su entrambi i lati e stalli in linea (lunghezza scelta per ogni parcheggio, 5 m se non indicata; si possono nascondere).

**Edifici**: estrusi con l'altezza reale se nei dati c'è una colonna di altezza (DBGT: livello
`UN_VOL`, colonna `UN_VOL_AV`, ruolo **Edifici 3D**), altrimenti con l'altezza scelta nella finestra.
I volumi larghi meno di 80 cm (schegge dei dati) vengono saltati.

**Contesto**: marciapiedi esistenti (ruolo *Marciapiedi*) rialzati fuori dal progetto, piano stradale
sotto tutta l'area.

**Materiali con nome** (es. «Facciata 3 (piani)», «Cordolo (granito)», «Ciclabile (resina rossa)»):
nel programma di rendering si possono sostituire con materiali fotorealistici. Ogni elemento del
progetto è un oggetto con il suo nome.

**Viste**: *Vista ciclista* (1,6 m sulla pista) e *Vista dall'alto*.

**Coordinate**: metri; asse Y = quota, X = Est, −Z = Nord. L'origine della scena è l'origine locale
del progetto: le coordinate reali e il sistema di riferimento sono scritti nel file (asset → extras).
Le quote sono relative al piano stradale (terreno piano); le coperture sono piane.

Esempio pronto: `samples/mantova_progetto_prova.ciclo` (si apre con *Apri progetto…*) e
`samples/mantova_progetto_prova.glb` (circa 30 MB, 530.000 triangoli): una via di 155 m del centro di
Mantova con due marciapiedi, pista ciclabile bidirezionale, parcheggio in linea e carreggiata, tra
4.854 volumi di edifici con le altezze del DBGT e 1.752 alberi.
