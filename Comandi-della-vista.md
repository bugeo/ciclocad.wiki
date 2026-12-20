Rotella = zoom · trascina con tasto destro o centrale = sposta · anche il trascinamento col tasto
sinistro sposta la vista (pure con un elemento selezionato: un clic senza trascinare sceglie ciò che c'è sotto) · Esc = annulla · *Adatta vista* = tutta la piantina (livelli visibili, elementi visibili e sezioni) al massimo
ingrandimento possibile, anche con il disegno ruotato, senza finire sotto i pulsanti e i riquadri aperti sopra la mappa.

**Street View**: **doppio clic con il tasto destro** su un punto della mappa apre Google Street View nel browser, in quel
punto, guardando verso l'alto dello schermo (con la mappa ruotata, nella direzione in cui guardi la mappa). Se lì non ci
sono foto, Google apre la più vicina. Il programma converte le coordinate in latitudine e longitudine per i sistemi di
riferimento in uso in Italia (UTM WGS84, ETRS89 e RDN2008, Gauss-Boaga, ED50, Web Mercator, coordinate geografiche) e per le
altre proiezioni di Gauss descritte nel GeoPackage; per gli altri la barra in basso avvisa che non è possibile.

**Mostra e nascondi** (i pulsanti in basso a sinistra sulla mappa, sotto la scala): accendono e spengono al volo che cosa
si vede; l'occhio aperto o chiuso dice se è acceso: **Gruppi** (i bordi colorati degli elementi dei gruppi; spegnendolo si annulla anche la scelta di un singolo
gruppo), **Etichette** (i nomi degli elementi e dei fotoinserimenti), **Sezioni** (le linee delle sezioni: quella aperta
resta visibile; spente, non si selezionano dalla mappa ma dall'elenco) e **Foto ins.** (le icone dei fotoinserimenti).
**Sconfinamenti**: quando un elemento entra dentro un altro, sulla mappa la parte sovrapposta è rossa e l'elemento che
sconfina (il più piccolo dei due) ha il bordo rosso. Non contano la carreggiata, la rotatoria e l'intersezione (contengono
corsie e parcheggi) e gli alberi; i bordi che si toccano o si sovrappongono di pochi centimetri (meno di 20 cm) non sono
segnalati. Il rosso non compare nelle stampe e nelle esportazioni.
**Filtra elementi** (icona del filtro) apre l'elenco dei tipi di elemento usati nel progetto, tutti accesi: si spegne
ogni tipo con il suo flag, oppure *Nascondi tutti* e poi si riaccendono solo quelli voluti (*Mostra tutti* li rimette).
Il filtro vale finché il progetto resta aperto; con qualche tipo spento il pulsante diventa verde e dice quanti sono
nascosti. Come per i gruppi nascosti, gli elementi filtrati non entrano nemmeno nelle esportazioni.
Etichette e fotoinserimenti si accendono anche dal menu *Visualizza*. Quando si apre una sezione i pulsanti salgono sopra
il suo riquadro.

**Rotazione**: in basso a destra sulla mappa, accanto ad *Adatta vista*, il pulsante **Ruota** fa comparire al centro della
mappa un perno fisso e un'asticella con la pallina **N** (il nord del disegno): trascinando la pallina il disegno gira
attorno al centro, per esempio per avere la via in orizzontale (vicino al nord in alto si aggancia lì). Accanto al perno si
legge l'angolo; un altro clic su *Ruota*, o Esc, toglie l'asticella. Quando il disegno è ruotato compare
un terzo pulsante con l'angolo (es. «+30° · N ↑»): premilo per tornare con il nord in alto. La rotazione
cambia solo la vista (coordinate, DXF, 3D ed esportazioni non cambiano) e si salva nel progetto.

**Mappe di sfondo (OSM, ortofoto e WMS)**: in basso a destra, accanto a **3D**, tre pulsanti mettono una mappa da internet
sotto il disegno (edifici e marciapiedi esistenti diventano semitrasparenti per lasciarla vedere). Gli stessi pulsanti ci
sono anche nella **vista 3D**, dove la mappa è stesa a terra sotto edifici ed elementi (più definita vicino al punto guardato):
- **OSM** accende e spegne la mappa OpenStreetMap;
- il pulsante con il **satellite** apre il riquadro **Ortofoto**: ogni servizio ha un occhio per accenderlo o spegnerlo
  (in alto quelli della zona del progetto, sotto le altre regioni). Ci sono le ortofoto AGEA della Lombardia (2021, 2018-2019,
  2015, 2012), quelle nazionali AGEA 2012 e i servizi di Piemonte, Emilia-Romagna, Toscana e Alto Adige. Se un servizio ha
  più livelli (anni diversi) compare un menu per sceglierlo. **Opacità** rende le foto più o meno trasparenti;
  in **Aggiungi un servizio WMS** si incolla il link di qualsiasi servizio WMS (anche quello «GetCapabilities»): resta
  nell'elenco, sotto *Link aggiunti*, e si toglie con ✕.
- **WMS** apre il riquadro **Servizi WMS**: servizi tematici delle Regioni, con le immagini **trasparenti sopra le ortofoto**.
  Ci sono il catasto dell'Agenzia delle Entrate (tutta Italia), per la Lombardia le mappe catastali, gli ambiti di
  rigenerazione e la Rete Natura 2000, per il Piemonte la BDTRE (viabilità e base cartografica), per l'Emilia-Romagna la
  carta tecnica e il DBTR, per la Toscana la CTR e per il Veneto i servizi dell'IDT (CTRN, itinerari ciclabili…). In alto
  quelli della zona del progetto, sotto le altre regioni. Ogni servizio ha un occhio; il menu sceglie il livello da mostrare
  (anche un gruppo, che li mostra tutti insieme). **Opacità** e **Aggiungi un servizio WMS** funzionano come per le ortofoto.
  Si apre un riquadro alla volta: aprendo *WMS* si chiude *Ortofoto* e viceversa.

Le immagini arrivano a pezzi mentre ti sposti e restano qualche giorno in una cartella del PC, così tornando sulla stessa
zona compaiono subito. Servono internet e un servizio che risponda: se non risponde, nel riquadro compare il motivo.
Le foto sono **solo mostrate** sulla mappa (le licenze delle ortofoto AGEA non ne permettono la copia): non finiscono in PDF,
DXF, 3D o pacchetti. In basso a sinistra compare sempre la fonte. Le scelte restano tra un avvio e l'altro.

**Vista 3D**: il pulsante **3D** in basso a destra, accanto ad *Adatta vista*, mostra la mappa in tre dimensioni: edifici
con le altezze dei dati e le facciate (finestre, persiane, vetrine e portoni, le stesse dell'esportazione 3D), elementi del progetto
rialzati con i cordoli, segnaletica e alberi. Si guarda e basta: per disegnare e modificare si torna al 2D (pulsante **2D**, oppure *+ Elemento*).
- **trascina** con il tasto sinistro per ruotare attorno al centro e inclinare la vista;
- **trascina** con il tasto destro o centrale per spostarti; **rotella** per avvicinarti o allontanarti;
- *Adatta vista* inquadra il progetto.

**Immagine fotorealistica**: in alto, con la vista 3D aperta, il pulsante **Immagine fotorealistica** calcola un'immagine
dell'inquadratura di quel momento (stessi edifici nascosti, facciate e persone e veicoli come sono accesi) con un motore a
raggi: luce del sole con ombre morbide, luce del cielo, un rimbalzo della luce tra le superfici, texture dei materiali
(asfalto, lastre, resina, erba, facciate), foschia in lontananza, anti-aliasing. Si apre una finestra in cui l'immagine si
affina passata dopo passata; si scelgono la **larghezza** (1920, 2560 o 3840 px; l'altezza segue le proporzioni della vista)
e la **qualità** (*Anteprima*, 1 passata; *Buona*, 8; *Alta*, 32). Già la prima passata dà luci, ombre e colori
definitivi; le passate in più rendono lisci i bordi degli oggetti (niente scalettature), le texture in lontananza e i bordi
delle ombre: la differenza si vede ingrandendo l'immagine, poco a schermo intero. *Ferma qui* la tiene com'è, *Salva immagine…* la salva in PNG o JPEG, **Copia** la mette negli appunti (si incolla con Ctrl+V in Word, PowerPoint, nelle email…). Il calcolo
usa tutti i processori del PC: una 1920 px di qualità *Buona* richiede in genere meno di un minuto.

**Esporta per Blender**: in alto nella vista 3D. Si sceglie una cartella; CicloCAD ci crea `CicloCAD-Blender` con la
scena (`scena.glb`, con tutte le texture e senza gli edifici che la vista sta nascondendo), persone e veicoli
(`persone_veicoli.ply`, se sono accesi), l'inquadratura (`scena.json`) e lo script `scena.py`. Se Blender (3.6 o successivo)
è installato, CicloCAD lo apre subito con la scena pronta: stessa inquadratura della vista 3D (1920 px di larghezza,
proporzioni della vista), sole da sud-ovest con ombre morbide, cielo fisico, motore **Cycles** con 256 campioni e filtro del
rumore, resa AgX, scheda video se c'è. Basta premere **F12**. Lo script salva anche `scena.blend` nella cartella: le volte
dopo si apre direttamente quello. Nella cartella ci sono anche **Apri in Blender.bat** (apre Blender con la scena) e
**Renderizza.bat** (fa il render senza aprire Blender e salva `render.png`). Su Mac, o se Blender non si trova: aprire
Blender, scheda *Scripting*, aprire ed eseguire `scena.py`.
Lo script crea per prima la camera e prepara ogni parte (scena, persone e veicoli, sole, cielo, Cycles, scheda video) in modo
indipendente: se una non riesce le altre vanno avanti e la console di Blender scrive `CicloCAD: … NON riuscito`. Non
tocca le preferenze di Blender. Ogni esportazione cancella la `scena.blend` precedente della cartella.

**Render con Blender**: in alto nella vista 3D. Usa il Blender installato sul computer senza aprirlo: CicloCAD prepara la
scena dell'inquadratura in una cartella di lavoro (`%LOCALAPPDATA%\CicloCAD\render-blender`), Blender la renderizza
in background con Cycles e l'immagine compare nella finestra, con l'avanzamento (campioni e tempo che manca). Larghezza
1920, 2560 o 3840 px; qualità *Bozza* (32 campioni), *Buona* (128) o *Alta* (512), tutte con il filtro del rumore. Cambiate
dimensione o qualità, **Renderizza** rifà solo il render (la scena è già pronta). **Ferma** interrompe Blender, **Apri in
Blender** apre la scena per ritoccarla, **Salva immagine…** la salva in PNG o JPEG, **Copia** la mette negli appunti. Se qualcosa non riesce, la finestra
mostra le ultime righe della console di Blender. Se Blender non si trova: **Scarica Blender** apre il sito, **Indica
blender.exe…** lo sceglie a mano (resta nelle impostazioni). La prima volta con la scheda video Blender può impiegare
qualche minuto a prepararla.

Il pulsante in alto **Nascondi automaticamente edifici** (spento in modo predefinito: si vedono tutti gli edifici), acceso,
nasconde mentre ti sposti e ruoti **gli edifici che coprono gli elementi disegnati**: al loro posto resta l'impronta grigia a
terra, e ricompaiono appena non coprono più il progetto.
Il pulsante **Facciate** (acceso in modo predefinito) mostra o toglie le facciate disegnate: spento, gli edifici hanno colori
uniformi e la vista è più leggera. Il pulsante **Persone e veicoli** mette nella scena gli utenti della strada, fermi: auto, moto, camion e corriere sulle
corsie e sulle carreggiate che non hanno corsie disegnate sopra (le corsie e le carreggiate a senso unico nel verso della loro linea, dall'inizio alla fine; le carreggiate a doppio senso tenendo la destra), ciclisti sulle piste e sulle corsie ciclabili, pedoni sui
marciapiedi, pedoni e ciclisti sui ciclopedonali, auto in sosta in circa due stalli su tre dei parcheggi, rivolte nel verso della linea del parcheggio. Sono modelli
a poche facce ma riconoscibili: auto (berline, utilitarie e SUV) con vetri inclinati, ruote, fari e luci posteriori; camion e
corriere con finestrini; pedoni in cammino con braccia, gambe e capelli; biciclette con le ruote vuote e moto con il pilota.
Per lo stesso progetto stanno sempre negli stessi posti; si aggiornano quando cambi il progetto. La scena si aggiorna da sola quando il progetto cambia.

Durante lo zoom e lo spostamento lo sfondo (edifici, marciapiedi esistenti, livelli di sfondo, alberi)
viene ingrandito come un'immagine già pronta, così la mappa resta fluida anche con molti edifici;
appena ti fermi (circa un decimo di secondo) lo sfondo viene ridisegnato nitido. Gli elementi
disegnati sono sempre nitidi.

![Vista ruotata](https://raw.githubusercontent.com/bugeo/ciclocad/main/docs/img/rotazione.webp)
