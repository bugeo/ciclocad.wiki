Il progetto si può percorrere a grandezza naturale con un visore **Meta Quest** (Quest 2, 3, 3S, Pro), da solo, via
Wi-Fi: niente cavo e niente app da installare, basta il browser del visore.

1. In CicloCAD: pulsante **VR** in basso a destra sulla mappa (accanto a *3D*) oppure *Visualizza → Visore VR (Meta Quest)…*.
   Si apre una finestra che prepara la scena (edifici con le facciate, alberi, progetto con la segnaletica e,
   se vuoi, persone e veicoli) e mostra un indirizzo come `https://192.168.1.23:47830`.
2. Visore e PC devono essere sulla **stessa rete Wi-Fi**. La prima volta Windows chiede se permettere a CicloCAD le
   connessioni in arrivo: consenti le **reti private**.
3. Nel visore apri il **Browser** e scrivi l'indirizzo. Il browser avvisa che la connessione non è privata: il
   certificato https è creato da CicloCAD (la VR nel browser funziona solo in https). Premi *Avanzate → Continua*; si fa
   una volta sola.
4. Quando la scena è caricata premi **Entra in VR**.

Si parte dal **centro della mappa**, guardando verso l'alto dello schermo (se lì non c'è un elemento, dal punto più vicino
del progetto, di preferenza su un marciapiede). Comandi:
- **levetta sinistra**: cammina nella direzione in cui guardi (tieni il **grip sinistro** per correre); si segue il terreno
  (si sale e si scende dai marciapiedi);
- **levetta destra**: a destra e a sinistra gira di 30°, avanti e indietro sali e scendi in quota;
- **grilletto destro**: tieni premuto, punta (compare un arco verde) e rilascia per il **teletrasporto**, anche sui tetti;
- **A**: torna al punto di partenza; **B**: passa alla vista dall'alto (40 m) e torna a terra.

Fuori dalla VR la pagina mostra la stessa scena: si trascina per guardarsi intorno e si cammina con W A S D (anche da
un browser del PC, all'indirizzo `https://localhost:47830`).

Nella finestra *Visore VR*: le caselle **Edifici**, **Facciate**, **Persone e veicoli**, **Alberi** e il **raggio** entro cui
tenere edifici e alberi (250 m dal progetto se non lo cambi; 0 = tutti): il visore ha meno potenza del PC, con molti edifici
conviene un raggio basso. **Invia le modifiche al visore** rifà la scena con il progetto di quel momento e con il nuovo
punto di partenza: il visore la ricarica da solo in pochi secondi, restando dove sei. **Chiudi e ferma** spegne il server.

**Da un sito, senza il PC acceso.** *Salva per un sito…* scrive la scena in una cartella `CicloCAD-VR` (`index.html`,
`scena.json`, `scena.bin`, `versione` e la cartella `t` con le texture; circa 20 MB). Caricala così com'è su un sito **https**:
per esempio trascinandola su app.netlify.com/drop (dà subito un indirizzo) o in una cartella del sito GitHub Pages
(es. `docs/vr/` → `https://<utente>.github.io/<repository>/vr/`). Nel visore si apre l'indirizzo della cartella: niente
avviso sul certificato, niente firewall, e il visore può essere su qualsiasi rete. Chi conosce l'indirizzo vede il progetto.
Per aggiornare si salva di nuovo e si sostituiscono i file sul sito.

Il server serve solo la pagina e la scena, in sola lettura, sulla porta 47830 (o la prima libera dopo) e solo finché
la finestra è aperta. Il certificato è salvato nella cartella delle impostazioni (`visore-certificato.pfx`). Se l'indirizzo
non si apre: controlla che il visore non sia su una rete «ospiti» (spesso isola i dispositivi), prova gli altri indirizzi
indicati nella finestra, oppure controlla il firewall di Windows per CicloCAD.
