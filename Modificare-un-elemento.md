![Elemento selezionato](https://raw.githubusercontent.com/bugeo/ciclodraft/main/docs/img/selezione.webp)

Clicca l'elemento sulla mappa o nell'elenco a sinistra. Nel riquadro *Elemento selezionato*, sotto al nome,
ci sono tre schede: **Dati** (tipo, larghezza, linea, strisce, elementi affiancati, elimina), **Variatori (n)**
(i variatori di sezione, con il loro numero) e **Info** (estensione, superficie e larghezze).

- **Tipo**: la tendina sotto al nome cambia il tipo dell'elemento (es. da marciapiede a pista
  ciclabile): forma e larghezza restano, cambiano colore, layer DXF, materiali 3D e segnaletica. Se il
  nome era quello automatico («Marciapiede 2») diventa quello del nuovo tipo.
- **Strisce di mezzeria** (carreggiata, corsia, corsia doppia, pista e corsia ciclabile): numero di
  strisce e tipo (*tratteggiate*, *continue*, *doppie continue*). Le strisce dividono l'elemento in
  parti uguali (es. 3 strisce su 12 m = 4 corsie da 3 m) e seguono le variazioni di larghezza.
  *Automatico* torna alla regola predefinita (una mezzeria sulla carreggiata da 5,5 m in su, sulla
  corsia doppia e sulla pista ciclabile bidirezionale da 2,5 m). Compaiono sulla mappa, nel 3D, nel
  fotoinserimento e nel DXF (layer `CD_SEGNALETICA`).
- **Parcheggio**: la casella *Linee bianche degli stalli di sosta* (attiva in modo predefinito) mostra o
  nasconde le linee degli stalli e la linea lungo il lato verso la strada; *Lunghezza degli stalli* (5,00 m
  in modo predefinito) cambia la distanza tra le linee. Valgono sulla mappa, nel 3D, nel fotoinserimento
  e nel DXF (layer `CD_SEGNALETICA`) e si salvano nel progetto.
- **Larghezza**: pulsanti −0,5 / −0,1 / +0,1 / +0,5, il campo numerico, oppure i tasti + e −.
- **Variatori di sezione** (elementi tracciati: carreggiata, ciclabile, corsia, marciapiede…): per far
  cambiare la larghezza in un tratto. *Aggiungi variatore di sezione*, poi clic sull'elemento dove inizia
  il cambio e dove finisce: tra i due punti la larghezza varia gradualmente e oltre la fine resta quella
  nuova. Nell'elenco ogni variatore mostra la larghezza prima e dopo (es. «V1 6,00 → 7,00 m»): **+** e **−**
  allargano o restringono il tratto in uscita di 10 cm alla volta (non sotto 10 cm), il cestino lo
  elimina. Per spostare l'inizio o la fine, trascina sulla mappa i pallini sul variatore (bianco = inizio,
  arancione = fine). Più variatori si sommano: per esempio un allargamento a metà via e poi un restringimento più
  avanti. Sulla mappa il tratto di passaggio è evidenziato in arancione. La fine può stare anche prima
  dell'inizio: in quel caso il cambio vale verso l'inizio della linea. *Larghezza costante* toglie i
  variatori; anche *Ridisegnala da capo* li toglie, perché la linea cambia.
- **Spezzare il bordo esterno**: doppio clic sul bordo esterno (linea blu) in un punto. Compare un
  quadratino: trascinalo per cambiare la larghezza in quel punto (la larghezza varia linearmente tra
  i punti). Ctrl+clic su un quadratino per toglierlo; *Larghezza costante* li toglie tutti.
- **Ignora rientranze e sporgenze fino a (m)**: i gradini delle facciate più piccoli di questo valore
  non vengono riportati sul bordo esterno, che resta regolare (predefinito 1,00 m sui bordi strada,
  0 sugli elementi). Il lato verso il muro segue sempre la facciata reale.
- **Modifica la linea**: mostra i punti chiave della linea (quelli cliccati durante il disegno;
  i vertici aggiunti da *Segui il contorno* lungo i muri non sono punti chiave e si ricalcolano):
  - **trascina** un punto per spostarlo (si aggancia a muri ed elementi);
  - **clic** su un punto e **Canc** (o *Elimina punto*) per toglierlo;
  - **doppio clic** sulla linea per inserire un nuovo punto in quel tratto;
  - **Prosegui dall'inizio** / **Prosegui dalla fine**, poi clic sulla mappa per aggiungere punti da
    quel lato (le etichette «inizio» e «fine» indicano i due capi); Esc smette di aggiungere;
  - **Salva** (o Invio) per chiudere la modifica. I punti verdi sono agganciati a un altro elemento.
  Si usa dall'elemento selezionato e anche in «Aggiungi elemento», dopo aver disegnato la linea e prima
  di premere «Disegna».
- **Aggiungi a sinistra / Aggiungi a destra** (in fondo al riquadro, per gli elementi tracciati):
  crea subito un nuovo elemento accanto a quello selezionato, lungo quanto lui, appoggiato al suo
  contorno da quel lato (dello stesso tipo, con la larghezza predefinita). Destra e sinistra sono
  riferite al verso della linea: con l'elemento selezionato la mappa mostra le frecce, «inizio» e
  «fine» e le scritte «sinistra» e «destra». Il nuovo elemento viene selezionato: cambiane tipo,
  larghezza, strisce o linea come per qualsiasi elemento. Resta agganciato: se l'elemento di partenza
  si allarga o cambia linea, lo segue. Se da quel lato c'era già un altro elemento, un avviso lo dice.
- **Ridisegnala da capo**: rifà il bordo, l'interasse o il contorno del poligono (Esc lo lascia com'era).
- **Tratto**: *Da/A* sulla linea di aggancio (solo per gli elementi riempiti tra due elementi e per
  i progetti precedenti).
- *Inverti lato* (solo per gli elementi disegnati dal bordo).
- *Elimina elemento* (o tasto Canc): con l'elemento se ne va anche la sua linea. Un elemento usato
  per riempire tra due elementi non si elimina finché non elimini prima quello; le linee che lo
  seguivano restano dov'erano.

Per ogni elemento il programma calcola **estensione** (lunghezza della linea disegnata),
**superficie**, **larghezza minima, massima e media** (misurate tra il bordo interno reale e il
bordo esterno, ogni 10 cm circa). In basso a destra ci sono i totali per tipo.

![Variatori di sezione](https://raw.githubusercontent.com/bugeo/ciclodraft/main/docs/img/variatori.webp)
