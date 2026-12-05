Rotella = zoom · trascina con tasto destro o centrale = sposta · in assenza di selezione anche il
trascinamento col tasto sinistro sposta la vista · Esc = annulla · *Adatta vista* = tutta la piantina (livelli visibili, elementi visibili e sezioni) al massimo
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
Etichette e fotoinserimenti si accendono anche dal menu *Visualizza*. Quando si apre una sezione i pulsanti salgono sopra
il suo riquadro.

**Rotazione**: in basso a destra sulla mappa, accanto ad *Adatta vista*, i pulsanti **⟲ +5°** (antiorario) e **⟳ −5°** (orario) ruotano
il disegno sullo schermo, per esempio per avere la via in orizzontale. Quando il disegno è ruotato compare
un terzo pulsante con l'angolo (es. «+30° · N ↑»): premilo per tornare con il nord in alto. La rotazione
cambia solo la vista (coordinate, DXF, 3D ed esportazioni non cambiano) e si salva nel progetto.

**Vista 3D**: il pulsante **3D** in basso a destra, accanto ad *Adatta vista*, mostra la mappa in tre dimensioni: edifici
con le altezze dei dati e le facciate (finestre, persiane, vetrine e portoni, le stesse dell'esportazione 3D), elementi del progetto
rialzati con i cordoli, segnaletica e alberi. Si guarda e basta: per disegnare e modificare si torna al 2D (pulsante **2D**, oppure *Aggiungi elemento*).
- **trascina** con il tasto sinistro per ruotare attorno al centro e inclinare la vista;
- **trascina** con il tasto destro o centrale per spostarti; **rotella** per avvicinarti o allontanarti;
- *Adatta vista* inquadra il progetto, **⟲ +5°** e **⟳ −5°** ruotano la vista.

Mentre ti sposti e ruoti, **gli edifici che coprono gli elementi disegnati si nascondono da soli**: al loro posto resta
l'impronta grigia a terra, e ricompaiono appena non coprono più il progetto. Il pulsante in alto **Nascondi automaticamente
edifici** (acceso in modo predefinito) attiva o spegne questo comportamento: spento, si vedono sempre tutti gli edifici.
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

![Vista ruotata](https://raw.githubusercontent.com/bugeo/ciclodraft/main/docs/img/rotazione.webp)
