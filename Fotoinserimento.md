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
  *Visualizza → Icone dei fotoinserimenti* le mostra o le nasconde.
- L'elenco si salva nel progetto (`.ciclo`, con il percorso della foto anche relativo alla cartella del
  progetto). Punti, fotocamera, maschera e foto senza auto si salvano da soli accanto alla foto.

Nel fotoinserimento:

1. **Apri foto…** – una foto scattata ad altezza d'uomo (o uno screenshot di Street View solo per
   studio: per pubblicarlo valgono le condizioni d'uso di Google). Indica sotto se è stata scattata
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
3. **Verifica** – sulla foto compaiono gli edifici a terra (rosso), le gronde (giallo, se ci sono le
   altezze), i marciapiedi esistenti (azzurro) e il progetto (blu): devono combaciare.
4. **Fotoinserimento** – il progetto con texture, cordoli e segnaletica; gli edifici lo coprono dove
   serve e le ombre della foto vengono riportate sul progetto. Con **Maschera: dipingi** si colora
   ciò che deve restare davanti (auto, persone, pali, alberi); *Gomma* per correggere.
   Regola luminosità, ombre e opacità: con opacità 1 il progetto è pienamente coprente (dalla foto
   prende solo le ombre ampie, non la trama della pavimentazione).
   **▶ Anteprima** mostra subito il risultato nella vista grande (senza esportare); tieni premuto
   *◐ Originale* per confrontare prima e dopo.
5. **Rimuovi auto** – riconosce auto, furgoni, moto e persone nella foto, ne ritaglia la sagoma e,
   con la fotocamera calcolata, la appoggia a terra: le auto che toccano i tracciati disegnati
   (compresa la carrozzeria oltre le ruote visibili) vengono cancellate e la foto viene ricostruita
   al loro posto, ombra compresa. Le altre auto e le persone restano e vengono aggiunte da sole alla
   maschera, così passano davanti al progetto. Richiede circa un minuto; il risultato si salva
   accanto alla foto (`foto.senza_auto.png`). La casella *Senza auto* passa dalla foto ripulita a
   quella originale. Se il progetto cambia, premi di nuovo *Rimuovi auto*. I ritocchi fini si fanno
   con la maschera e la gomma. Serve la cartella `modelli` accanto a `CicloDraft.exe` (circa 350 MB:
   YOLOX-s per riconoscere gli oggetti, Segment Anything per le sagome, LaMa per la ricostruzione;
   tutti con licenza Apache 2.0, funzionano senza internet).
6. **Esporta immagine…** – salva l'immagine finita e, accanto, `…_livello.png` con il solo progetto
   su fondo trasparente, per il fotoritocco.

Punti, fotocamera, maschera e foto senza auto si salvano da soli accanto alla foto (`foto.fotoinserimento.json`,
`foto.maschera.png`, `foto.senza_auto.png`) e si ritrovano riaprendo la foto.

Esempio: `samples/pamedeo` – progetto di via Pier Amedeo a Mantova, foto, 8 punti di controllo
(errore medio 3,4 px), maschera sulle auto e risultato `via_pamedeo_1_progetto.png`.

Le basi cartografiche con tutte le classi in un solo livello (es. *base DBT per la pianificazione*,
colonna `codice_classe`) vengono divise in un livello per classe (`EDIFC · …`, `AC_PED · …`), così
gli edifici fanno da muri e da maschera.
