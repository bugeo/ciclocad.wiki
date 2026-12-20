![Panoramica](https://raw.githubusercontent.com/bugeo/ciclocad/main/docs/img/panoramica.webp)

0. **Dati di partenza** – dalla schermata iniziale (o da *File → Nuovo progetto*) con **Crea nuovo progetto**: si sceglie il comune e
   il suo file già pronto, oppure si carica un proprio file (vedi *Avvio* più sotto). Si possono anche trascinare file e cartelle sulla finestra:
   GeoPackage, shapefile, archivi `.zip` scaricati dalla Regione (anche uno dentro l'altro: si estraggono da soli in
   una cartella temporanea, pulita dopo una settimana), cartelle intere, GeoJSON, KML/KMZ, GML, DXF ASCII.
   - Se i dati pesano più di 25 MB il programma propone di **ritagliarne solo una parte** (*Ritaglia una parte*, consigliato)
     oppure di aprirli tutti (*Apri tutto*).
   - Un GeoPackage si apre così com'è. Gli altri formati si convertono da soli in un GeoPackage, salvato accanto ai file
     (per i dati estratti da uno zip, o dove non si può scrivere, in `Documenti\CicloCAD`), con tutti i livelli di linee e
     poligoni e gli alberi, e si apre. Se i file sono in sistemi di riferimento diversi si passa dal ritaglio, per tenerne uno.
   - Un progetto `.ciclo`/`.ciclozip` trascinato si apre come progetto.
   - GeoJSON e KML sono in gradi: si portano in metri in **WGS 84 / UTM** (fuso 32 o 33, secondo la longitudine).
   - GML: il sistema di riferimento si legge da `srsName` (es. EPSG:7791).
   - DXF: un livello per layer CAD e tipo di geometria (polilinee chiuse = poligoni; blocchi e cerchi = punti).
     Il sistema di riferimento si riconosce solo se è Gauss-Boaga (EPSG 3003/3004 dall'intervallo delle coordinate).
     I codici numerici delle CTRN (diversi per ogni Regione) non sono ancora tradotti.
   - Non si leggono: File Geodatabase `.gdb` (esportalo in GeoPackage da QGIS) e DWG (salvalo come DXF).

   **Ritaglio** (per file grandi, es. il DBGT comunale, e per tutti i formati diversi dal GeoPackage).
   - Si apre dentro la finestra principale. In alto a sinistra **Indietro** (torna alla scelta del file) e il nome del
     file caricato; in alto a destra **Annulla** (torna all'inizio). Altri file si possono trascinare sulla finestra.
   - La mappa occupa tutta la finestra; a destra, sopra la mappa, un solo riquadro verde guida in tre passi
     (la freccia in alto a sinistra del riquadro torna al passo prima).
   - **Seleziona quali livelli importare**: la spunta = il livello va nel file ritagliato e si vede sulla mappa.
     *Selezione automatica* spunta i livelli utili (per il DBGT: `EDIFC_CR_EDF_IS` edifici, `EDI_MIN_CR_EDF_IS`
     edifici minori, `AC_PED` marciapiedi, `AC_VEI` carreggiate, `AC_CIC` ciclabili, `EL_STR` assi,
     `AR_STR`, `SV_STR`, `EL_DIV` cancellate, recinzioni e muretti, `MU_DIV_MU_DIV_SUP` muri divisori, e per il 3D `UN_VOL` con le altezze degli edifici e `ALBERO`). Sotto il codice di ogni livello del DBGT c'è cosa contiene, in italiano (es. *AC_VEI* → «Carreggiate»). I livelli doppi (stesse geometrie di un altro livello del file con più attributi, es. *AC_VEI_AC_VEI_SUP_SR* accanto ad *AC_VEI*) sono nascosti: *Mostra anche i livelli doppi*, in fondo all'elenco, li fa vedere. *Cerca* filtra l'elenco per codice o per descrizione. **Prosegui** (attivo solo con almeno un livello spuntato) passa al ritaglio.
   - **Ritaglia solo la parte che ti interessa**: *Disegna un rettangolo* (clic su un angolo, poi sull'angolo opposto), *Disegna un poligono* (clic sui vertici, doppio clic o Invio per chiudere).
     Scelto uno dei due, i pulsanti spariscono e compare **Procedi**, attivo solo a disegno finito; mentre si disegna il
     riquadro ricorda cosa fare. A disegno finito i vertici si trascinano per correggerlo (nel rettangolo i due vertici cliccati, e resta rettangolo; nel poligono doppio clic su un lato aggiunge un vertice); a sinistra di *Procedi*, **Ridisegna** lo cancella e rimette i due pulsanti per scegliere rettangolo o poligono; Esc annulla e rimette i due pulsanti.
   - **Scegli come tagliare e salva** (passo 3, dopo *Procedi*): la modalità di ritaglio e i pulsanti per salvare;
     l'area viene allargata di 20 m su ogni lato. Il nome proposto finisce con `_ritaglio_` e data e ora
     (`AAAAMMGGhhmmss`, es. `020030_mantova_2026-12-15_ritaglio_20261216153042.gpkg`).
   - Accanto a ogni livello compare quanti elementi cadono nell'area.
   - **Modalità di ritaglio**: in modo predefinito strade, marciapiedi e assi vengono tagliati sul bordo dell'area,
     mentre gli edifici restano interi (servono completi per ricalcare i muri). In alternativa si può
     tagliare tutto o tenere tutto intero.
   - *Salva e apri in CicloCAD* scrive il nuovo GeoPackage (proposto in *Documenti\CicloCAD\Ritagli*, si può scegliere un'altra cartella; con attributi, quote Z e sistema di
     riferimento) e lo apre per disegnare. Il file originale non viene mai modificato. I livelli
     vuoti nell'area non vengono salvati. Uno shapefile senza `.prj` viene salvato con il sistema di
     riferimento degli altri livelli (non viene riproiettato).
   - Esempio: il DBGT di Mantova (123 MB, 86 livelli) ritagliato sull'area dello shapefile AC_PED
     diventa un file di 2 MB con 8 livelli, in meno di un secondo.

In alto ci sono i menu: **File** (Nuovo progetto, Apri progetto, Salva, Salva con nome, Condividi progetto, Reset; *Reset* riporta il programma come appena installato — impostazioni, recenti, ritagli recenti, OpenStreetMap e ortofoto — senza cancellare nessun file, e lo riavvia; *Nuovo progetto* — anche Ctrl+N — chiede se salvare le modifiche e mostra sopra la mappa la pagina *Nuovo progetto*: Indietro, Esc o un clic fuori tornano al progetto aperto),
**Modifica** (Annulla, Ripeti),
**Esporta** (DXF, 3D, CSV, PDF) e **Visualizza** (*Etichette con i nomi degli elementi*
sulla mappa, attive o no; DXF con o senza contesto, con o senza etichette). Il riquadro con la **cornice verde** è quello su cui agire adesso (stessi colori e stessa
guida di SpeedVision). A sinistra ci sono le schede **Gruppi (n) · Foto ins. (n) · Sezioni (n) · Elementi (n)** e, in fondo alla colonna, i **Livelli** (tra
parentesi quante voci ci sono; si vede un riquadro alla volta). I riquadri per
aggiungere o modificare un elemento compaiono a destra, sopra la mappa, solo quando servono: la mappa
resta sempre a tutta larghezza. La scelta del tipo e della modalità di *+ Elemento* si apre al centro; quando si
comincia a disegnare il riquadro torna a destra. In fondo alla colonna di sinistra c'è sempre lo **stato** della
finestra (*navigazione*, *aggiunta elemento*, *modifica elemento*, *edit sezione*, *edit fotoinserimento*, *modifica livelli*…): da
lì dipendono i pulsanti di contesto, e la finestra è in un solo stato alla volta (entrando in uno si esce dall'altro). Sotto la
mappa, centrate, le istruzioni del comando in corso; a destra le coordinate del puntatore. Nell'elenco
dei livelli i riquadri dei livelli con un ruolo attivo (muri, marciapiedi, edifici 3D) sono più chiari di quelli di sfondo. Sulla mappa: **+ Elemento** in alto al centro; in basso a sinistra i pulsanti per mostrare o nascondere **Gruppi**, **Etichette**, **Sezioni** e **Foto ins.** e **Filtra elementi** (con sopra la scala); in basso a destra **3D**, **Adatta vista**, la rotazione
e gli strumenti penna e testo.

1. **Avvio** – al centro della mappa due pulsanti: a sinistra **Apri progetto** (un `.ciclo`, oppure un
   pacchetto `.ciclozip`, che si estrae da solo in una cartella con il suo nome accanto al pacchetto e si apre), a destra
   **Crea nuovo progetto**. Sotto,
   **Progetti recenti**: gli ultimi 5 progetti `.ciclo` aperti (più quelli fissati con la **puntina**, che restano in alto;
   un secondo clic la toglie). Un file spostato o cancellato viene tolto dall'elenco.
   **Crea nuovo progetto** guida passo per passo (tutti i riquadri hanno la stessa larghezza, *Indietro*, sotto il riquadro a sinistra, torna al passo prima):
   1. *In quale comune si trova la zona da progettare?* Scrivendo, sotto la casella compaiono i comuni di cui i livelli
      sono già pronti (elenco `comuni.csv` del repository *ciclocad-dati*); cliccarne uno, o **Procedi**, va avanti.
   2. Se il comune è tra quelli pronti, *Scegli uno dei file disponibili*: **Scarica** lo salva in *Documenti\CicloCAD\Comuni* e
      a download finito il pulsante diventa **Seleziona** (se era già scaricato è subito *Seleziona*; compaiono anche le
      versioni scaricate in passato). *Preferisci usare un tuo file?* porta al caricamento.
      Se il comune non è tra quelli pronti: *Carica il file contenente i livelli di strade, marciapiedi, edifici…*
      (**Scegli il file…**: .gpkg, .shp, .dxf, .geojson, .kml, .gml, anche zip) e il link al wiki con i siti delle Regioni.
   3. Il file scelto si apre nel **ritaglio**, dentro la finestra principale (*Annulla* in alto a destra torna indietro).
   Ctrl+O apre un progetto, Ctrl+S salva. Sotto il riquadro,
   il pulsante centrato *Se questo programma ti piace supportaci* (icona della tazzina). Aprendo una mappa il primo passo sono i livelli; aprendo un
   progetto salvato i livelli sono già impostati e il loro riquadro resta chiuso (*Modifica* lo riapre).
2. **Livelli** – aperta una mappa, al centro compare il riepilogo dei **livelli riconosciuti** dal nome (es. «Livelli
   riconosciuti (2/10)»: *Muri abitazioni (2)*, *Marciapiedi (1)*…, con muri, edifici 3D, marciapiedi, muretti e alberi).
   **Prosegui** (verde) li conferma così e si comincia a disegnare; **Modifica** apre a sinistra l'elenco dei livelli. Lì, per ogni livello, sotto al nome, scegli il ruolo (*Muri abitazioni*, *Marciapiedi*,
   *Sfondo*, *Edifici 3D*, *Muretti e recinzioni* o *Nascosto*; il programma lo propone dal nome). Accanto al ruolo due
   interruttori (verdi se accesi, grigi se spenti): l'**occhio** per vedere o no il livello sulla mappa (un livello non
   visibile conserva il suo ruolo, per esempio per il 3D, ma **non serve per l'aggancio**: la sua calamita diventa grigia e
   barrata finché non lo rimetti visibile) e la **calamita** (*Aggancia bordi*):
   accesa, i punti si agganciano alle sue linee e la calamita del bordo le segue; spenta (calamita barrata), il livello
   si vede ma non attira i punti. È accesa per tutti i livelli tranne gli *Edifici 3D* (i volumi dividono gli edifici con
   linee interne) e cambia da sola con il ruolo, finché non la tocchi. Premi
   **Conferma i livelli**: il riquadro si chiude in una riga di riepilogo (con *Modifica* per riaprirlo) e in alto sulla
   mappa compare **+ Elemento**. Ruoli, visibilità e aggancio si salvano nel progetto.
   *Muretti e recinzioni* (proposto per i livelli DBGT MN_MAU e MU_SOS, e per i nomi con «recinz», «muret»,
   «sostegn»): nel 3D diventano muri alti quanto dice l'attributo dell'altezza, altrimenti 1,5 m; quelli disegnati come
   linee diventano muri spessi 25 cm. Sulla mappa si vedono come lo sfondo; la *Manovra mezzo* li considera ostacoli.
   Nei progetti già salvati il ruolo resta quello di prima: per averli in 3D si cambia con *Modifica*.

   **Cambia il file dei livelli** (sotto *Nascondi oggetti*): il progetto prende i livelli da un altro file, per esempio un
   ritaglio più largo, uno con i livelli che erano stati lasciati fuori o una versione aggiornata. Un GeoPackage piccolo si
   usa subito; un file grande (oltre 25 MB) o in un altro formato (shapefile, zip della Regione, GeoJSON, KML, GML, DXF) si
   apre nel ritaglio, e il GeoPackage salvato con *Salva e apri in CicloCAD* diventa il file dei livelli (*Annulla* torna al
   progetto senza cambiare niente). Il disegno resta com'è: elementi, foto e vista non cambiano; ruoli e oggetti nascosti
   restano per i livelli con lo stesso nome, gli altri si controllano con *Modifica*. Il file deve essere nello stesso
   sistema di riferimento del progetto, altrimenti il programma lo dice e non cambia niente. Il cambio vale dopo *Salva*.
   **Nascondi oggetti** (sotto il riepilogo dei livelli): per togliere dalla scena singoli oggetti del GeoPackage, per
   esempio alcuni alberi del livello alberi o un edificio da demolire. Premuto il pulsante, il puntatore evidenzia l'oggetto
   sotto di sé (prima i punti, come gli alberi, poi il poligono più piccolo, poi le linee); un **clic lo nasconde**. Gli
   oggetti nascosti restano visibili in rosso (una crocetta per gli alberi, il contorno tratteggiato per i poligoni) finché
   il pulsante è premuto: un clic su uno di loro lo **rimette**. Un edificio presente sia nei muri sia negli edifici 3D si
   nasconde in tutti e due i livelli. *Fine* (o Esc) chiude; il pulsante mostra quanti oggetti sono nascosti e **Mostra
   tutti** li rimette tutti. Gli oggetti nascosti spariscono dalla mappa, dagli agganci, dalle sezioni, dalla vista 3D,
   dall'esportazione 3D, dai fotoinserimenti, dalla VR e dal DXF; si salvano nel progetto (per posizione, quindi valgono
   anche riaprendo lo stesso GeoPackage) e si annullano con Ctrl+Z.
3. **+ Elemento** – il pulsante in alto sulla mappa (il riquadro si apre con il titolo *Seleziona il tipo di elemento*) (o **+ Nuovo** nel riquadro *Elementi*, verde
   con il riquadro incorniciato finché non c'è ancora nessun elemento) apre al centro della mappa il riquadro con tutto ciò
   che si può aggiungere, in gruppi (in ordine alfabetico per colonna): **Stradale** (strada, carreggiata, corsia, intersezione, rotatoria),
   **Mobilità debole** (pista ciclabile, ciclopedonale, corsia ciclabile, marciapiede), **Sosta** (parcheggio filare, a pettine,
   a lisca), **Verde** (aiuola, albero, filare di
   alberi), **Segnaletica** (striscia gialla, stop, frecce, strisce pedonali), **Ingombri** (passo carraio a senso unico o a
   doppio senso, manovra mezzo). ✕ lo chiude; dopo «Salva» si chiude da solo. Fotoinserimenti e sezioni non sono
   qui: in navigazione (niente selezionato), accanto a *+ Elemento*, ci sono i pulsanti **+ Fotoinserimento** e **+ Sezione**.
   Scelto un elemento della strada o del verde, chiede come crearlo: **Disegna tracciato**,
   **Disegna poligono** o **Seleziona poligoni esistenti** (in cima al riquadro il pulsante **Aggiungi di nuovo:** con tipo
   e modalità, per esempio «Aggiungi di nuovo: Corsia · Tracciato › 1 bordo», ripete l'ultimo elemento creato: stesso
   tipo, stessa modalità e sotto-modalità, e il disegno parte subito):
   - **Disegna poligono**: il contorno chiuso dell'elemento (un'aiuola, un'isola, una piazzola): clic su ogni vertice,
     doppio clic, Invio o un clic sul primo punto per chiuderlo (avvicinandosi
     al primo punto la linea si attacca a lui, che si illumina in arancione con la scritta «Clicca per chiudere il poligono»). **Appena chiuso il poligono si salva** e resta selezionato. Di un poligono
     si misurano superficie e perimetro.
   - **Seleziona poligoni esistenti**: clic sui poligoni della mappa (aree libere, non gli edifici) o sugli elementi già
     disegnati da usare; un altro clic li toglie (non servono Ctrl o il doppio clic). Le parti che si toccano diventano un
     solo elemento. Dal primo poligono scelto si accende in alto, verde, **Conferma (n) poligoni selezionati**: premuto, ogni
     gruppo di parti diventa un elemento poligono del tipo scelto, come con *Crea elemento* dalla mappa. Se la scelta non va
     bene (per esempio le parti racchiudono un vuoto) il pulsante resta verde e al clic un avviso spiega il motivo. Esc o ✕ annullano.
   - **Disegna tracciato**: l'elemento si sviluppa lungo una linea. Si sceglie tra due pulsanti, e un clic fa partire il
     disegno: **Disegna 1 bordo** e **Disegna bordo destro e sinistro** (vedi *Due bordi* più avanti).
     - **Disegna 1 bordo**: clic sul primo e sul secondo punto. Oltre il secondo punto compaiono **tre frecce** con la scritta
       «Seleziona il bordo o l'interasse su cui vuoi che l'elemento venga disegnato»: la freccia a sinistra mette l'elemento
       a sinistra della linea (la linea è il suo bordo destro), quella in mezzo metà per parte (la linea è l'interasse),
       quella a destra a destra (la linea è il bordo sinistro); sinistra e destra nel verso in cui disegni. Passando con il
       mouse su una freccia si vede l'elemento in anteprima; un clic la sceglie e si prosegue col disegno continuo. Backspace
       toglie il secondo punto, Esc annulla. *Bordo sinistro*, *Bordo destro* e *Interasse* qui sotto sono le tre scelte.
     - **Disegno continuo**: con qualsiasi tracciato (bordo sinistro, bordo destro o interasse), appena metti il **secondo
       punto** l'elemento è già disegnato per intero, con l'interasse e le vertebre, e si prosegue dall'ultima vertebra. I suoi
       tre nodi (interasse, bordo sinistro, bordo destro) restano sempre attivi, cerchiati in arancione: quello da cui stai
       proseguendo è pieno. Ogni clic sulla mappa aggiunge un punto di quella linea; un clic su un altro dei tre nodi cambia
       la linea da cui prosegui (per esempio parti dal bordo destro e continui dal sinistro). Doppio clic (anche sul punto
       centrale dell'ultima vertebra), Invio, Esc o il pulsante verde **Fine tracciato** (in fondo al riquadro) per finire.
       **Due modalità**: *creazione tracciato* (disegni un tracciato nuovo o ne **prolunghi** uno esistente) e *modifica
       linea* (sposti i punti del tracciato). In creazione la finestra è nello stato *creazione tracciato* e il tracciato si vede
       come in *modifica linea*: tutte le vertebre con i loro nodi, le calamite e i pulsanti S/I (che funzionano anche qui);
       i tre nodi dell'ultima vertebra sono cerchiati in arancione. Un clic su **uno dei nodi del tracciato** (non quelli
       dell'ultima vertebra) o sull'elemento stesso (dentro, sui bordi o sull'interasse) passa a *modifica linea*, con quel
       punto selezionato.
     - **Bordo sinistro** / **Bordo destro**: disegni uno dei due bordi dell'elemento (es. un marciapiede lungo i muri,
       una ciclabile lungo un marciapiede). Sinistro e destro sono nel verso in cui disegni: col bordo sinistro l'elemento
       sta alla destra della linea, col bordo destro alla sinistra. **Finito il disegno l'elemento diventa sempre un
       tracciato su interasse**: la linea passa a metà dell'elemento e il bordo disegnato resta il **bordo di
       riferimento**. Ogni vertebra è agganciata col nodo che sta sul bordo disegnato (rosso): se quel punto è sul
       contorno di un altro elemento lo segue, altrimenti resta fermo dov'è. Così cambiando la larghezza il bordo
       disegnato non si sposta. Il bordo di riferimento fa anche da «lato marciapiede» per gli stalli dei parcheggi, la
       sosta bus, la striscia delle corsie ciclabili e il cordolo. Anche il «+» a lato del tracciato crea un tracciato su interasse, agganciato al
       contorno dell'elemento di partenza. Aprendo un progetto fatto prima, i suoi tracciati a un
       bordo diventano da soli tracciati su interasse (possono spostarsi di qualche centimetro).
     - **Due bordi** (`| ▢ |`): l'elemento sta tra due linee che disegni tu: prima la **linea di demarcazione a destra**, poi
       quella **a sinistra** (ciascuna con clic per ogni punto, doppio clic o Invio per finire; possono agganciarsi agli
       elementi già disegnati, con *Aggancia* e *Segui il contorno*, oppure essere libere). Finita la seconda linea
       l'elemento si salva. Le due linee possono avere lunghezze e versi diversi; se una è agganciata a un elemento, il
       nuovo elemento lo segue quando cambia. Le due linee si modificano **insieme**: doppio clic sull'elemento
       (o *Modifica le linee* nel suo riquadro) mostra i punti di tutte e due; si lavora sulla linea di cui tocchi un punto
       (quella attiva è continua, l'altra tratteggiata); un clic fuori dalle linee (o Invio, o ✕) chiude la modifica di entrambe.
       Anche qui c'è la **calamita**: se due punti consecutivi della linea attiva sono agganciati allo stesso bordo di un
       elemento (o alla stessa linea della mappa), a metà del tratto compare la calamita; un clic e il tratto segue quel
       contorno (spigoli compresi) anche quando cambia, la calamita barrata lo riporta dritto. Esc durante il disegno annulla tutte e due.
     - **Interasse** (`▢|▢`): l'elemento sta metà per parte (es. carreggiata).
       In *Modifica la linea* ogni punto dell'interasse ha una **vertebra**: il punto stesso e **due nodi sui bordi**
       (rombi), uno per lato, collegati da un tratteggio. Si modella il tracciato trascinando i tre nodi:
       - il punto dell'interasse o un nodo di bordo, col tasto sinistro: la vertebra si sposta tutta e la sua **larghezza
         resta fissa**;
       - un nodo di bordo con **Ctrl** premuto (⌘ sul Mac): cambia la larghezza in quel punto; quel bordo si sposta, l'altro
         resta fermo e l'interasse va a metà (tra un punto e l'altro la larghezza varia gradualmente).
       Ogni vertebra ha **un solo nodo di aggancio**: all'inizio è il punto dell'interasse. Se un nodo di bordo, trascinato,
       si aggancia al contorno di un elemento o a una linea della mappa (muro, marciapiede esistente…), diventa lui il nodo di aggancio (il nodo agganciato è rosso dentro, gli altri
       bianchi): quando quell'elemento cambia, il
       bordo lo segue e la vertebra si sposta con la sua larghezza; se è agganciato alla mappa resta lì anche cambiando la
       larghezza. Le larghezze restano attaccate ai loro punti;
       *Larghezza* nella scheda *Disegna* allarga o restringe tutti i punti insieme. Il tasto destro sposta la mappa.
       Tra una vertebra e l'altra i bordi sono dritti e passano esattamente per i nodi.
       **Segui il bordo (calamita)**: quando due vertebre consecutive hanno i nodi dello stesso lato agganciati allo
       stesso bordo di un altro elemento, tra loro il bordo **segue quello dell'altro elemento** (spigoli e curve compresi)
       e lo segue anche se l'altro cambia forma o larghezza. A metà di quel tratto c'è l'icona della **calamita barrata**:
       un clic e il tratto si sgancia (diventa dritto tra le due vertebre, che restano agganciate); sul tratto sganciato
       compare la **calamita**, che lo fa seguire di nuovo. Vale anche per le **linee dello sfondo** (muri, marciapiedi,
       recinzioni e gli altri livelli della mappa): se i due nodi dello stesso lato sono fermi sulla stessa linea della
       mappa, tra loro il bordo ne segue il percorso (spigoli compresi), con la stessa calamita per sganciarlo. Dove più
       linee della mappa si sovrappongono (succede spesso nei dati regionali: edifici e loro volumi, marciapiedi e aree
       stradali) vale quella del livello più adatto: muri, poi marciapiedi, recinzioni, sfondo, edifici 3D. Si seguono solo i
       livelli con la calamita (*Aggancia bordi*) accesa (vedi *Livelli*). Le icone
       si vedono solo in *Modifica linea*. Il «+» a lato del tracciato crea un elemento con due sole vertebre, ai capi, che segue tutto il
       bordo dell'elemento di partenza.
       **Doppio clic** sull'interasse o su uno dei due bordi: aggiunge lì un punto, cioè una nuova vertebra.
       **Pulsante S / I**: in *Modifica linea*, a metà di ogni tratto dell'interasse c'è un tondino con una «S»: un clic
       rende quel tratto una **curva dolce** che parte nella direzione del tratto prima e arriva in quella del tratto dopo
       (la giunzione non ha più spigoli, i tratti prima e dopo restano dritti) e il tondino diventa una «I»; un clic sulla
       «I» lo rifà dritto. Sui tratti che seguono un bordo (calamita) il pulsante non c'è.

     **Trasforma in**: nel riquadro dell'elemento (scheda *Disegna*) un tracciato si trasforma da una modalità all'altra:
     da un bordo a due bordi e viceversa, da interasse a un bordo o a due bordi, e da un bordo o da due bordi a
     **Interasse** (la nuova linea passa a metà dell'elemento, che resta dov'è; se la larghezza non è costante ogni punto
     della linea, cioè ogni vertebra, prende la larghezza che l'elemento aveva lì; gli elementi agganciati ai lati restano
     agganciati). Con quattro pulsanti la riga va su due righe. L'elemento resta dov'è: passando a
     due bordi il bordo esterno diventa la seconda linea, da modificare a parte; passando a un bordo la larghezza
     diventa costante (la distanza media di prima), e il lato è quello in cui stava l'elemento. Il bordo interno
     resta quello di prima, così gli elementi agganciati non si spostano. Si annulla con Ctrl+Z.
     Da due bordi si passa solo a **Interasse** o a **Poligono**.
     Nella stessa riga c'è **Poligono** (vedi più avanti). Le scritte dei pulsanti vanno a capo quando non ci stanno.

   Il poligono si comincia a disegnare subito; per il tracciato il disegno parte con il clic su *Disegna 1 bordo* o
   *Disegna bordo destro e sinistro*. Il titolo del riquadro mostra il percorso delle scelte, per esempio
   «Aggiungi › Pista ciclabile › Tracciato › 1 bordo»: clic su una voce per tornare a quella scelta. Se annulli il
   disegno (Esc) torni alla scelta della modalità, con lo stesso tipo. Mentre disegni compaiono
   *Aggancia* e *Segui il contorno*. Durante il disegno: clic per ogni punto,
   doppio clic, Invio o il pulsante verde **Fine tracciato** (in fondo al riquadro; compare dal secondo punto) per finire;
   **Elimina ultimo punto**, pulsante in alto al centro della mappa che compare dal primo punto (o Backspace), toglie
   l'ultimo punto, anche dopo il secondo punto, finché ne restano due; Esc o ✕ annullano.
   Finito il disegno premi **Salva** (o doppio clic, o Invio): l'elemento si salva subito, con la larghezza
   predefinita del tipo e dal lato proposto, e si apre *Elemento selezionato*, dove cambi larghezza, lato
   (*Inverti lato*), linea e tutto il resto. L'elemento a due bordi si salva appena finita la seconda
   linea. In tutte le modalità:
   - *Aggancia*: il punto si attacca a vertici e lati dei muri, dei marciapiedi esistenti, delle recinzioni e degli
     altri livelli dello sfondo, e degli **elementi già disegnati** (quadrato = vertice, X = lato).
   - *Segui il contorno* (spento all'avvio del programma): con due clic sullo stesso edificio o elemento, la linea ne segue il profilo
     (rientranze, sporgenze, spigoli) invece di andare dritta tra i due punti. Non si aggiungono punti: in un tracciato
     restano solo le vertebre dei clic e su quel tratto la calamita è attiva (vale anche per muri, marciapiedi e le altre
     linee della mappa). Per un elemento tutto attorno a un edificio: clic sui vertici e
     di nuovo sul primo.
   - I punti cliccati sul contorno di un elemento restano **agganciati**: se poi quell'elemento si
     allarga, si restringe o si spezza, la linea (o il lato del poligono) lo segue.

   Elementi disponibili (nell'elenco sono in ordine alfabetico):
   - *Aiuola / verde*, *Carreggiata*, *Corsia*, *Marciapiede*;
   - Accanto a *Larghezza* c'è la **larghezza minima suggerita** (es. «minima 2,50 m»): un clic e l'elemento prende
     quella larghezza. Valori: pista ciclabile bidirezionale 2,50, monodirezionale 1,50, corsia ciclabile 1,50,
     ciclopedonale 2,50, marciapiede 1,50, corsia 2,75, carreggiata 5,50, parcheggio filare 2,00, a pettine 5,00, a lisca
     4,80, sosta bus 3,00 m;
   - *Pista ciclabile bidirezionale* (predefinita 2,50 m, la larghezza minima per i due sensi) e *Pista ciclabile
     monodirezionale* (predefinita 1,50 m): in sede propria, in resina rossa, rialzabili nel 3D. Sulla mappa piccole
     frecce gialle indicano il verso di marcia: nella bidirezionale una per corsia, in versi opposti (si tiene la destra),
     con la striscia di mezzeria sempre presente (non si toglie dalle *Opzioni*); nella monodirezionale una al centro,
     dall'inizio alla fine della linea (per invertirla: *Inverti inizio e fine*);
   - *Corsia ciclabile* (predefinita 1,50 m): ciclabile ricavata sulla carreggiata, a quota strada,
     in rosso con striscia bianca continua verso il traffico e simboli della bici;
   - *Striscia gialla* (predefinita 0,50 m): fascia gialla di separazione, per esempio tra corsia
     ciclabile e carreggiata o tra due corsie;
   - *Ciclopedonale* (predefinita 3,00 m): percorso per bici e pedoni, **misto** oppure **separato** (striscia
     continua a metà: da una parte le bici, dall'altra i pedoni), da scegliere nella scheda *Opzioni*;
   - **Parcheggi**, tre tipi: *Parcheggio filare* (stalli lungo la strada, uno dietro l'altro; profondo 2,00 m, stalli
     lunghi 5 m), *Parcheggio a pettine* (stalli perpendicolari alla strada; profondo 5,00 m, stalli larghi 2,50 m) e
     *Parcheggio a lisca* (stalli inclinati, 45° se non lo cambi; profondo 5,30 m, stalli larghi 2,50 m misurati di
     traverso all'auto). Nel pettine e nella lisca ogni stallo ha la sua linea d'inizio e di fine e c'è la linea di fondo verso
     il marciapiede; nella lisca le linee sono inclinate nel verso della linea del parcheggio (*Inverti inizio e fine* le
     gira). Sulla mappa l'etichetta porta il numero dei posti (es. «P42»), nel 3D le auto in sosta stanno di muso verso il
     marciapiede; nel DXF i layer `CD_PARCHEGGIO`, `CD_PARCHEGGIO_PETTINE`, `CD_PARCHEGGIO_LISCA`. Sulla mappa sono blu solo gli **stalli interi**: lo spezzone finale, troppo corto per un posto auto,
     resta trasparente (si vede solo il contorno);
   - *Sosta bus* (predefinita 3,00 m): fermata dell'autobus ricavata sulla carreggiata, con la segnaletica gialla: striscia
     continua verso la carreggiata e sulle due testate, **zig-zag** lungo il lato verso la carreggiata (fascia di 1 m, un dente
     ogni metro) e la scritta **BUS** a metà, letta da chi arriva dall'inizio della linea (*Inverti inizio e fine* la gira).
     Disegnata dal bordo di una carreggiata va all'interno, come i parcheggi. In sezione c'è un autobus visto di fronte
     (2,55 × 3,20 m), nella vista 3D con *Persone e veicoli* un autobus fermo a metà della sosta; nel DXF il layer
     `CD_SOSTA_BUS` e la segnaletica gialla su `CD_SEGNALETICA_GIALLA`. Le manovre dei mezzi possono attraversarla.

   - *Albero*: scelto il tipo, **un clic sulla mappa per ogni albero** (Esc per finire). Nel riquadro dell'albero:
     **diametro della chioma** (6 m se non lo cambi) e, in *Opzioni*, l'**altezza** (8 m). Sulla mappa la chioma è un
     cerchio verde; selezionato, si sposta trascinando il centro e si allarga trascinando il cerchio;
   - *Arbusto* (in *Verde*): una pianta bassa, **alta al massimo 1,2 m**. Si mette come l'albero, con un clic per ogni
     arbusto; **diametro** 1,5 m e, in *Opzioni*, l'**altezza** (1 m, da 0,2 a 1,2). Sulla mappa è un cespuglio verde chiaro
     a lobi; in 3D una chioma bassa appoggiata a terra, senza tronco; nel DXF sta nel livello CD_ARBUSTI. A differenza
     degli alberi, la *Manovra mezzo* lo considera un ostacolo;
   - *Filare di alberi*: scelto il tipo, si disegna subito la **linea del filare** (una serie di segmenti, come un tracciato
     all'interasse: clic per ogni punto, doppio clic o Invio per finire). Gli alberi stanno lungo la linea a distanze uguali,
     estremi compresi; in *Opzioni* la **distanza tra gli alberi** (8 m) e l'**altezza**; il diametro della chioma è la
     «larghezza». La linea si modifica come quella di ogni tracciato (*Modifica la linea*);
   - *Rotatoria*: scelto il tipo, **clic sul centro**, poi si muove il puntatore (si vede il raggio) e **clic sul raggio
     esterno** (Invio conferma il raggio sotto il puntatore). Selezionata: il **raggio esterno** nella scheda *Disegna* (o
     trascinando il cerchio esterno sulla mappa), il **raggio interno** dell'isola centrale in *Opzioni* (o trascinando il
     cerchio dell'isola), e trascinando il centro la si sposta. L'isola è rialzata con il cordolo e l'erba, l'anello ha la
     striscia bianca sul bordo esterno; superficie = anello, estensione = circonferenza esterna.

   - *Strada* (gruppo *Stradale*): la via intera, da un fronte all'altro, che **contiene gli altri elementi**. Si disegna
     come la carreggiata (bordo, interasse, riempimento o poligono; predefinita 12 m) e **sta sotto a tutto**: sulla mappa è
     una campitura leggera con il bordo tratteggiato. Nella scheda **Opzioni** ha le **Caratteristiche della strada**:
     tipo (Codice della strada, art. 2), limite di velocità, senso unico, passaggio del bus, ZTL. Le **sezioni** che stanno
     dentro una strada usano queste caratteristiche per la verifica delle larghezze (se le cambi nel riquadro della
     sezione, cambiano per tutta la strada). Non è una superficie da costruire: non compare nelle sezioni, nel 3D, nei
     fotoinserimenti, nei totali e negli sconfinamenti; nel DXF va sul layer `CD_STRADA`. Un clic dentro la strada dove
     non c'è altro la seleziona; il doppio clic invece sceglie l'area della mappa sotto il punto, come fuori dalle strade.
   - *Intersezione* (gruppo *Stradale*): l'area di carreggiata che **unisce più corsie** in un incrocio. Disegnate prima le
     corsie (o carreggiate, piste…) che arrivano all'incrocio, scelto il tipo si fa **clic sulla testata di ogni corsia da
     unire**, cioè sul bordo dove finisce. Si scelgono **solo le testate**, mai i lati lunghi: per una corsia a tracciato
     sono i suoi due capi, per un poligono i lati corti (lunghi al più circa quanto è larga la striscia). Portando il
     puntatore su una testata **si illumina** (alone giallo) prima del clic; quella scelta resta arancione e un altro clic
     la toglie. Se più testate sono vicine vale quella più vicina al puntatore.
     Mentre si scelgono si vede l'area in anteprima: le testate, prese in giro attorno all'incrocio, sono collegate da
     **raccordi curvi tangenti ai bordi delle corsie** (tratteggio verde). **Invio**, doppio clic o **Crea intersezione** la
     creano (servono almeno due testate). L'intersezione **segue le corsie**: se una si allunga, si accorcia o si sposta,
     l'area si ricalcola; con *Inverti inizio e fine* di una corsia collegata l'intersezione resta agganciata alla stessa
     testata, e tagliando la corsia (cutter) la testata passa al pezzo su cui sta. Selezionata, **Cambia le testate** riapre la scelta. È asfalto come la carreggiata (sulla mappa,
     nel 3D, nei fotoinserimenti), sta sotto agli altri elementi e nel DXF va sul layer `CD_INTERSEZIONE`; se una corsia
     collegata viene eliminata l'intersezione lo segnala.
   Alberi e filari non sono fasce della strada: non compaiono nelle sezioni e non contano per scegliere il lato quando
   si disegna. Nel 3D, nei fotoinserimenti e nella vista VR sono alberi con la chioma e l'altezza scelte, alla quota della
   superficie su cui stanno; nel DXF un cerchio (la chioma) e una crocetta (il tronco) per albero sul layer `CD_ALBERI`.
   La rotatoria va sul layer `CD_ROTATORIA` (con il cerchio dell'isola).

   La *Corsia doppia* non c'è più: per due corsie usa una *Carreggiata* con una striscia di mezzeria. I progetti che
   la usavano si aprono con una carreggiata al suo posto (stessa forma, mezzeria tratteggiata).

   I progetti fatti con le versioni precedenti (con i bordi strada) si aprono e si modificano come
   prima: i loro bordi restano sulla mappa e si possono usare come contorni da cui riempire.
