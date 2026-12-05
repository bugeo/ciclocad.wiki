![Fotoinserimenti sulla mappa](https://raw.githubusercontent.com/bugeo/ciclodraft/main/docs/img/fotoinserimenti.webp)

Il fotoinserimento disegna il progetto in prospettiva su una foto reale della via.

**Riquadro Fotoinserimenti** (a sinistra, sotto *Elementi*):
- **+ Nuovo**: scegli la foto; il fotoinserimento si apre al posto della mappa centrale (la colonna di sinistra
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
   **Reset** (in alto, prima dei passi) elimina, dopo conferma, tutti i punti, la fotocamera calcolata e la
   deformazione e riparte dal passo 1; la maschera e la foto senza auto restano.
3. **Verifica** – sulla foto compaiono gli edifici a terra (rosso), le gronde (giallo, se ci sono le
   altezze), i marciapiedi esistenti (azzurro) e il progetto (blu): devono combaciare.
4. **Fotoinserimento** – il progetto con texture, cordoli e segnaletica; gli edifici lo coprono dove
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
   (sul Mac accanto a `CicloDraft.app`); se lì non si può scrivere, nella cartella dei dati dell'utente
   (`%LOCALAPPDATA%\CicloDraft\modelli` su Windows). Un download interrotto riprende dal file a cui era
   arrivato. Dopo, «Rimuovi auto» funziona senza internet. Chi ha già la cartella `modelli` può anche copiarla
   a mano accanto al programma.
6. **Esporta immagine…** – salva l'immagine finita e, accanto, `…_livello.png` con il solo progetto
   su fondo trasparente, per il fotoritocco.

Punti, fotocamera, maschera e foto senza auto si salvano da soli accanto alla foto (`foto.fotoinserimento.json`,
`foto.maschera.png`, `foto.senza_auto.png`) e si ritrovano riaprendo la foto.

Esempio: `samples/pamedeo` – progetto di via Pier Amedeo a Mantova, foto, 8 punti di controllo
(errore medio 3,4 px), maschera sulle auto e risultato `via_pamedeo_1_progetto.png`.

Le basi cartografiche con tutte le classi in un solo livello (es. *base DBT per la pianificazione*,
colonna `codice_classe`) vengono divise in un livello per classe (`EDIFC · …`, `AC_PED · …`), così
gli edifici fanno da muri e da maschera.
