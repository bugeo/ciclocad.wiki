![Elemento selezionato](https://raw.githubusercontent.com/bugeo/ciclodraft/main/docs/img/selezione.webp)

Clicca l'elemento sulla mappa o nell'elenco a sinistra. Si apre il riquadro dell'elemento: il titolo dice come è
disegnato (*Poligono*, oppure *Tracciato › Bordo*, *› Interasse*, *› Riempimento*); sotto al nome c'è la tendina del
**tipo** (con il colore di ogni tipo), poi quattro schede: **Disegna** (larghezza, linea, elementi affiancati, elimina), **Opzioni** (le
caratteristiche proprie del tipo: strisce di mezzeria per carreggiate e corsie, linee degli stalli per i
parcheggi, altezza per marciapiedi e aiuole), **Variatori (n)** (i variatori di sezione, con il loro
numero) e **Info** (estensione, superficie e larghezze).

- **Tipo**: la tendina subito sotto al nome cambia il tipo dell'elemento (es. da marciapiede a pista
  ciclabile): forma e larghezza restano, cambiano colore, layer DXF, materiali 3D e segnaletica. Se il
  nome era quello automatico («Marciapiede 2») diventa quello del nuovo tipo.
- **Opzioni → Strisce di mezzeria** (carreggiata, corsia, pista e corsia ciclabile): numero di
  strisce e tipo (*tratteggiate*, *continue*, *doppie continue*). Le strisce dividono l'elemento in
  parti uguali (es. 3 strisce su 12 m = 4 corsie da 3 m) e seguono le variazioni di larghezza.
  *Automatico* torna alla regola predefinita (una mezzeria sulla carreggiata da 5,5 m in su, sulla
  pista ciclabile bidirezionale da 2,5 m). Compaiono sulla mappa, nel 3D, nel
  fotoinserimento e nel DXF (layer `CD_SEGNALETICA`).
- Sulla mappa l'etichetta di un parcheggio porta anche il numero dei **posti auto**, per esempio «Parcheggio 3 (P17)».
- **Opzioni → Parcheggio**: la casella *Linee bianche degli stalli di sosta* (attiva in modo predefinito) mostra o
  nasconde le linee degli stalli e le due linee continue lungo i lati lunghi; *Lunghezza degli stalli* (5,00 m
  in modo predefinito) cambia la distanza tra le linee. Valgono sulla mappa, nel 3D, nel fotoinserimento
  e nel DXF (layer `CD_SEGNALETICA`) e si salvano nel progetto.
- **Opzioni → Senso unico** (carreggiata e corsia tracciate): la strada si percorre dall'inizio alla fine della linea.
  Sulla mappa compaiono delle frecce lungo l'elemento; nella vista 3D tutti i veicoli vanno in quel verso e la segnaletica
  si orienta da sola. Per cambiare verso: *Inverti inizio e fine*. Senza senso unico vale il doppio senso con la guida a
  destra (le corsie a destra della linea vanno avanti, quelle a sinistra indietro).
- **Opzioni → Mista / Separata** (ciclopedonale): percorso misto, oppure separato da una striscia bianca
  continua a metà (sulla mappa, nel 3D, nel fotoinserimento e nel DXF).
- **Opzioni → Altezza** (marciapiede, aiuola e ciclopedonale): quota del piano sopra la strada, 0,15 m se non indicata.
  Vale nel modello 3D, nel fotoinserimento e nel disegno delle sezioni.
- **Larghezza**: pulsanti −0,5 / −0,1 / +0,1 / +0,5, il campo numerico, oppure i tasti + e −.
- **Variatori di sezione** (elementi tracciati: carreggiata, ciclabile, corsia, marciapiede…): per far
  cambiare la larghezza in un tratto. *Aggiungi variatore di sezione*, poi clic sull'elemento dove inizia
  il cambio e dove finisce: tra i due punti la larghezza varia gradualmente e oltre la fine resta quella
  nuova. Nell'elenco ogni variatore mostra la larghezza prima e dopo (es. «V1 6,00 → 7,00 m»): **+** e **−**
  allargano o restringono il tratto in uscita di 10 cm alla volta (non sotto 10 cm), il cestino lo
  elimina. Per spostare l'inizio o la fine, trascina sulla mappa i pallini sul variatore (bianco = inizio,
  arancione = fine). Più variatori si sommano: per esempio un allargamento a metà via e poi un restringimento più
  avanti. Sulla mappa il tratto di passaggio è evidenziato in arancione. La fine può stare anche prima
  dell'inizio: in quel caso il cambio vale verso l'inizio della linea.
- **Spezzare il bordo esterno**: doppio clic sul bordo esterno (linea blu) in un punto. Compare un
  quadratino: trascinalo per cambiare la larghezza in quel punto (la larghezza varia linearmente tra
  i punti). Ctrl+clic su un quadratino per toglierlo.
- **Ignora irregolarità (m)**: i gradini delle facciate più piccoli di questo valore
  non vengono riportati sul bordo esterno, che resta regolare (predefinito 0: il bordo segue esattamente la
  linea; si alza a mano, per esempio a 1,00 m lungo facciate molto frastagliate). Il lato verso il muro segue sempre la facciata reale.
- **Modifica la linea**: mostra i punti chiave della linea (quelli cliccati durante il disegno;
  i vertici aggiunti da *Segui il contorno* lungo i muri non sono punti chiave e si ricalcolano):
  - **trascina** un punto per spostarlo (si aggancia a muri ed elementi);
  - **clic** su un punto e **Canc** per toglierlo;
  - **doppio clic** sulla linea per inserire un nuovo punto in quel tratto;
  - **Prosegui dall'inizio** / **Prosegui dalla fine**, poi clic sulla mappa per aggiungere punti da
    quel lato (le etichette «inizio» e «fine» indicano i due capi); Esc smette di aggiungere;
  - **Salva** (o Invio) per chiudere la modifica. I punti verdi sono agganciati a un altro elemento.
  Si usa dall'elemento selezionato e anche in «Aggiungi elemento», dopo aver disegnato la linea e prima
  di premere «Prosegui».
- **Aggiungi a sinistra / Aggiungi a destra** (in fondo al riquadro, per gli elementi tracciati):
  crea subito un nuovo elemento accanto a quello selezionato, lungo quanto lui, appoggiato al suo
  contorno da quel lato (dello stesso tipo, con la larghezza predefinita). Destra e sinistra sono
  riferite al verso della linea: con l'elemento selezionato la mappa mostra le frecce, «inizio» e
  «fine» e le scritte «sinistra» e «destra». Il nuovo elemento viene selezionato: cambiane tipo,
  larghezza, strisce o linea come per qualsiasi elemento. Resta agganciato: se l'elemento di partenza
  si allarga o cambia linea, lo segue. Se da quel lato c'era già un altro elemento, un avviso lo dice.
- **Tratto**: *Da/A* sulla linea di aggancio (solo per gli elementi riempiti tra due elementi e per
  i progetti precedenti).
- *Inverti lato* (solo per gli elementi disegnati dal bordo).
- **Inverti inizio e fine** (tutti gli elementi tracciati: bordo, interasse e riempimento): scambia l'inizio e la fine
  della linea. L'elemento resta dov'è; cambiano il verso (le etichette «inizio» e «fine», destra e sinistra per
  *Aggiungi a sinistra / a destra*) e quello del senso unico. Larghezze, variatori di sezione ed elementi agganciati
  seguono. Se la linea è stata disegnata per l'elemento si inverte la linea stessa; se è condivisa con altri elementi
  (o l'elemento è riempito tra due bordi), l'elemento la percorre al contrario.
- **Converti in poligono** (elementi tracciati): l'elemento diventa un poligono con il contorno che ha in
  quel momento. Prima di convertire compare un avviso: **non si può tornare indietro**. Larghezza,
  variatori di sezione, strisce di mezzeria e lato non saranno più modificabili; restano tipo, nome e
  superficie, e con *Modifica la linea* si spostano i vertici del contorno. Gli elementi agganciati al suo
  contorno restano dove sono ma non lo seguono più; se un elemento è riempito tra questo e un altro, la
  conversione non è possibile finché non lo elimini.
- **Doppio clic su un elemento** già disegnato: lo seleziona ed entra subito in *Modifica la linea* (per un
  tracciato) o *Modifica poligono* (per un poligono).
- **Poligono**: il contorno è chiuso, quindi non ha inizio né fine (niente etichette «inizio»/«fine» né
  pulsanti *Prosegui*).
- **Punti curvi** (tracciati e poligoni): in modifica, **doppio clic su un punto** lo rende **curvo** (curva di Bézier): compaiono due
  maniglie da trascinare per cambiare la curva (sono simmetriche); i punti curvi sono tondi, gli spigoli
  quadrati. I lati del punto curvo non seguono più muri o elementi; gli altri lati restano come sono.
  Un altro doppio clic sul punto lo riporta spigolo. Le curve restano quando sposti gli altri punti, si salvano nel progetto e valgono
  per superficie, DXF, 3D e sezioni.
- **Crea elementi da aree ed elementi**: **doppio clic** su una parte vuota della mappa per sceglierla: un'area
  dove non c'è nessun elemento (il più piccolo poligono dei livelli visibili, esclusi gli edifici; altrimenti
  lo spazio libero tra edifici ed elementi disegnati). Poi **Ctrl+clic** o Maiusc+clic su altre **aree della mappa**
  (⌘+clic sul Mac); Maiusc/Ctrl+clic su un elemento disegnato invece lo sceglie per i *gruppi* per aggiungere altre parti, **anche lontane**; un altro
  Ctrl+clic la toglie. Le aree scelte sono in verde, gli elementi scelti in blu, i contorni uniti in verde
  scuro. In alto compare il pulsante verde **Crea elemento**: si sceglie solo il **tipo** dall'elenco. Le
  parti che si toccano (fessure fino a 5 cm comprese) si uniscono e **ogni gruppo diventa un elemento
  poligono** di quel tipo; gli elementi disegnati che facevano parte della scelta vengono sostituiti dai nuovi.
  Un gruppo che racchiude un vuoto non si può creare (il pulsante resta spento e la barra in basso dice
  perché). Un clic semplice o Esc annullano la scelta; Ctrl+Z annulla la creazione.
- *Elimina elemento* (o tasto Canc): con l'elemento se ne va anche la sua linea. Un elemento usato
  per riempire tra due elementi non si elimina finché non elimini prima quello; le linee che lo
  seguivano restano dov'erano.

Per ogni elemento il programma calcola **estensione** (lunghezza della linea disegnata),
**superficie**, **larghezza minima, massima e media** (misurate tra il bordo interno reale e il
bordo esterno, ogni 10 cm circa). I totali per tipo si leggono nell'esportazione CSV.

![Variatori di sezione](https://raw.githubusercontent.com/bugeo/ciclodraft/main/docs/img/variatori.webp)
