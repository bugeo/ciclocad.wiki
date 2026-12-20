![Fotoinserimenti sulla mappa](https://raw.githubusercontent.com/bugeo/ciclocad/main/docs/img/fotoinserimenti.webp)

Il fotoinserimento disegna il progetto in prospettiva su una foto reale della via.

**Riquadro Fotoinserimenti** (a sinistra, sotto *Elementi*):
- **+ Nuovo** (o **+ Fotoinserimento**, in alto sulla mappa quando non c'è niente selezionato): scegli la foto; subito una finestra chiede da che altezza è stata scattata (*a piedi* 1,7 m, *da Street
  View* 2,5 m, *da una finestra* 6 m: un clic e si prosegue; si cambia poi in *Foto scattata*). Il fotoinserimento si apre al posto della mappa centrale (la colonna di sinistra
  resta) e la foto entra nell'elenco del progetto. **✕ Chiudi**, in alto a sinistra accanto al nome della foto, riporta alla mappa.
- Ogni riga mostra il nome della foto e lo stato (*da iniziare*, *N punti · fotocamera da calcolare*,
  *fotocamera calcolata*). Clic sulla riga per riaprirlo e continuare a modificarlo; il cestino lo toglie
  dall'elenco (la foto e i suoi file restano dove sono).
- Sulla mappa ogni fotoinserimento con la fotocamera calcolata ha un'**icona con l'occhio** nel punto di
  ripresa, con il cono verde nella direzione in cui guarda la fotocamera: clic sull'icona per aprirlo.
  *Foto ins.* (in basso a sinistra sulla mappa) o *Visualizza → Icone dei fotoinserimenti* le
  mostra o le nasconde.
- L'elenco si salva nel progetto (`.ciclo`, con il percorso della foto anche relativo alla cartella del
  progetto). Punti, fotocamera, maschera e foto senza auto si salvano da soli accanto alla foto.

Nel fotoinserimento (prende tutta la finestra sotto i menu: la colonna di sinistra e la barra di stato in basso si
nascondono e tornano alla chiusura) i
tre passi sono **schede** in alto: *1 · Inserimento punti*, *2 · Verifica allineamenti*, *3 · Fotoinserimento*.
Sotto le schede c'è la fascia dei comandi del passo: a sinistra quelli della foto, a destra quelli della mappa, al
centro quelli che valgono per tutto.
- **Inserimento punti**: a sinistra la foto (16:9), a destra la mappa del progetto, alta come la foto e larga quanto lo
  spazio che resta. In basso a sinistra, dentro il riquadro della foto, *Foto scattata* (a piedi, da Street View,
  da una finestra); in basso a destra, dentro la mappa, la rotazione e la casella *Progetto*; all'inizio i due riquadri non sono evidenziati. In basso, al centro, dopo i riquadri
  dei punti, il pulsante verde «Per calibrare l'immagine sono necessari almeno 3 punti. Procedi inserendo il primo punto»
  (poi, più piccolo, «Aggiungi punto (1/3)», «(2/3)»…): premuto, si illumina la foto con il titolo «Clicca su un punto della
  foto», dopo il clic la mappa con «Clicca sul punto corrispondente nel progetto». Dal terzo punto, a destra del
  pulsante compare **Procedi ›** (passa alla verifica). *Reset* sta all'inizio della riga dei punti. Sotto, un riquadro per ogni punto (P1, P2…) con l'errore in pixel, la
  descrizione, la **quota** (si scrive lì, o con la casetta si prende l'altezza dell'edificio più vicino) e il cestino per
  eliminarlo; clic sul riquadro per evidenziare il punto. I riquadri sono al centro; sotto, su una riga, i dati della
  fotocamera. Il riquadro della foto è 16:9 (una foto con altre proporzioni ci sta dentro, centrata).
- **Verifica allineamenti**: la foto grande, con cornice verde e il titolo «Correggi i punti che ritieni necessari spostandoli…», con le linee della mappa; a destra la legenda dei colori e la fotocamera. Si trascinano i punti da correggere, poi sotto la foto **Punti corretti, procedi ›** porta al fotoinserimento.
- **Fotoinserimento**: la foto grande; a destra le impostazioni (resa del progetto, maschere), senza la mappa e senza
  l'elenco dei punti. La colonna di destra ha la cornice verde e il titolo «Effettua le regolazioni ed esporta
  l'immagine»; mentre si disegna una maschera il verde passa sulla foto («Disegna un poligono nei punti da nascondere»)
  e torna sulla colonna appena la maschera è chiusa. In cima alla colonna *Deforma* e *Annulla deformazione*, sotto *Rimuovi auto*; in fondo
  *Esporta immagine…*. **Maschere di cancellazione**: sono sempre visibili sulla foto (azzurre, con il nome M1, M2…).
  *+ Aggiungi maschera cancellazione* ne disegna una nuova (clic sui vertici, doppio clic, Invio o clic sul primo vertice
  per chiuderla). Nell'elenco ogni maschera ha una riga con il cestino; un clic sulla maschera, sulla foto o nell'elenco,
  la sceglie e illumina la sua riga; trascinando un vertice o l'interno la si corregge, Canc la elimina. *Nascondi
  maschere* (spento in modo predefinito) le toglie dalla vista, ma continuano a valere.

Nel fotoinserimento:

1. **La foto** – si sceglie con *+ Nuovo* nel riquadro Fotoinserimenti e si apre alla massima larghezza:
   una foto scattata ad altezza d'uomo (o uno screenshot di Street View solo per
   studio: per pubblicarlo valgono le condizioni d'uso di Google). Indica a destra se è stata scattata
   a piedi (1,7 m), da Street View (2,5 m) o da una finestra.
2. **Punti** – clic su un punto riconoscibile della foto, poi sullo stesso punto della mappa a destra
   (si aggancia ai vertici). Sopra la mappa: ⟲/⟳ ruotano la vista di 15° (anche Ctrl+rotella),
   *Nord in alto*, *Come la foto* (la direzione di ripresa verso l'alto) e la casella *Progetto*
   per nascondere le corsie disegnate e vedere solo la cartografia di base. Con **Maiusc+clic** sulla mappa si sceglie invece una **linea** (cordolo,
   striscia dei parcheggi, filo di facciata): sulla foto basta un suo punto qualsiasi. Servono almeno
   4 punti, meglio 6–8, distribuiti a destra e a sinistra, vicini e lontani; almeno uno deve essere
   un punto vero (non una linea), meglio due. Per uno spigolo alto (gronda) scrivi la quota, o premi
   *Quota = altezza edificio* se i dati hanno le altezze (DBGT: UN_VOL).
   Il programma calcola posizione, direzione, inclinazione e obiettivo della fotocamera e mostra
   l'errore di ogni punto (verde sotto 6 px). Un punto rosso è quasi sempre abbinato male.
   **Per correggere un punto** lo si trascina: sulla foto (la croce o il numero) o sulla mappa (il pallino col numero,
   che si aggancia di nuovo ai vertici; per una linea, alla linea più vicina). Un clic su un punto lo sceglie, come
   nell'elenco. La fotocamera si ricalcola subito.
   **Reset** (in alto, prima dei passi) elimina, dopo conferma, tutti i punti, la fotocamera calcolata e la
   deformazione e riparte dal passo 1; la maschera e la foto senza auto restano.
3. **Verifica** – sulla foto compaiono gli edifici a terra (rosso), le gronde (giallo, se ci sono le
   altezze), i marciapiedi esistenti (azzurro) e il progetto (blu): devono combaciare.
4. **Fotoinserimento** – il progetto con texture, cordoli e segnaletica (dei parcheggi si disegnano solo gli stalli
   interi: lo spezzone finale più corto di uno stallo non compare, e l'ultimo stallo ha la sua linea di chiusura); gli edifici lo coprono dove
   serve e le ombre della foto vengono riportate sul progetto. Regola luminosità, ombre e opacità: con
   opacità 1 il progetto è pienamente coprente (dalla foto prende solo le ombre ampie, non la trama della
   pavimentazione).
   **Deforma**: se il progetto non combacia perfettamente con la foto, premi *Deforma*: il pulsante
   resta verde finché la modalità è attiva. Clicca quattro vertici sulla foto (per esempio i quattro angoli
   di un tratto di marciapiede o di corsia disegnato): si crea un poligono. Trascinando i suoi vertici il
   progetto si deforma in prospettiva, in modo che quei punti finiscano dove li porti; trascinando dentro il
   poligono lo sposti tutto; cliccando fuori dal poligono ne inizi uno nuovo (la deformazione fatta resta).
   La deformazione vale per tutto il progetto: scegli un poligono ampio, attorno alla parte che ti
   interessa. Premi di nuovo *Deforma* (o Esc) per uscire: il poligono sparisce e la deformazione resta
   applicata. Le auto e le persone davanti restano sopra al progetto. La deformazione si salva con il
   fotoinserimento e vale anche per l'immagine esportata; **Annulla deformazione** riporta il progetto
   com'era.
5. **Rimuovi auto** (casella) – la prima volta che la spunti il programma riconosce auto, furgoni, moto
   e persone nella foto, ne ritaglia la sagoma e, con la fotocamera calcolata, la appoggia a terra: le auto
   che toccano i tracciati disegnati (compresa la carrozzeria oltre le ruote visibili) vengono cancellate e
   la foto viene ricostruita al loro posto, ombra compresa. Le altre auto e le persone restano e passano
   davanti al progetto. Il calcolo richiede circa un minuto e si salva accanto alla foto
   (`foto.senza_auto.png`); dopo, la casella passa subito dalla foto ripulita a quella originale.
   Servono quattro modelli (circa 335 MB: YOLOX-s per riconoscere gli oggetti, Segment Anything per le sagome,
   LaMa per la ricostruzione; tutti con licenza Apache 2.0). **La prima volta** che spunti «Rimuovi auto» il
   programma chiede se scaricarli: con *Scarica* li prende da GitHub (release `modelli-v1`) mostrando
   l'avanzamento, controlla che ogni file sia integro e li mette nella cartella `modelli` accanto al programma
   (sul Mac accanto a `CicloCAD.app`); se lì non si può scrivere, nella cartella dei dati dell'utente
   (`%LOCALAPPDATA%\CicloCAD\modelli` su Windows). Un download interrotto riprende dal file a cui era
   arrivato. Dopo, «Rimuovi auto» funziona senza internet. Chi ha già la cartella `modelli` può anche copiarla
   a mano accanto al programma.
   Al passo 3 la colonna di destra mostra, sotto la mappa, i riquadri **Resa del progetto** e **Maschere** (ai passi 1 e 2
   ci sono i punti di controllo).
   **Maschere**: al passo 3 il pulsante **Maschere** permette di disegnare sulla foto dei poligoni dove il progetto non
   si vede e resta la foto (un palo, un albero, un'auto o una persona davanti alla strada): clic sui vertici, doppio clic,
   Invio o clic sul primo vertice per chiudere. Con il pulsante premuto le maschere si vedono in azzurro: trascinando un
   vertice lo si sposta, trascinando dentro una maschera la si sposta tutta, Canc (o *Elimina maschera* nel riquadro
   *Maschere*) elimina quella scelta, *Elimina tutte* le toglie. Valgono anche con la deformazione e nell'immagine
   esportata, e si salvano nel file del fotoinserimento.
   **Alberi del progetto** (casella nel riquadro *Resa del progetto*, accesa se non la spegni): gli alberi e i filari
   disegnati nel progetto, con chioma e altezza scelte; quelli dei livelli sono già nella foto e non si ridisegnano.
   **Persone e veicoli** (casella nel riquadro *Resa del progetto*): mette sulla foto gli utenti della strada del progetto,
   come nella vista 3D (auto, moto e camion sulle corsie, ciclisti sulle piste, pedoni sui marciapiedi, auto in sosta),
   in prospettiva e coperti dagli edifici e dalle maschere.
6. **Esporta immagine…** – salva l'immagine finita e, accanto, `…_livello.png` con il solo progetto
   su fondo trasparente, per il fotoritocco.

Punti, fotocamera, maschera e foto senza auto si salvano da soli accanto alla foto (`foto.fotoinserimento.json`,
`foto.maschera.png`, `foto.senza_auto.png`) e si ritrovano riaprendo la foto.

Esempio: `samples/pamedeo` – progetto di via Pier Amedeo a Mantova, foto, 8 punti di controllo
(errore medio 3,4 px), maschera sulle auto e risultato `via_pamedeo_1_progetto.png`.

Le basi cartografiche con tutte le classi in un solo livello (es. *base DBT per la pianificazione*,
colonna `codice_classe`) vengono divise in un livello per classe (`EDIFC · …`, `AC_PED · …`), così
gli edifici fanno da muri e da maschera.
