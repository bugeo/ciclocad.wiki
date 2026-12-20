![Elemento selezionato](https://raw.githubusercontent.com/bugeo/ciclocad/main/docs/img/selezione.webp)

Clicca l'elemento sulla mappa o nell'elenco a sinistra. Si apre il riquadro dell'elemento: in alto il nome (e ✕ per chiudere),
sotto il pulsante del
**tipo** (con il colore di ogni tipo), poi quattro schede: **Disegna** (larghezza, linea, elementi affiancati, elimina), **Opzioni** (le
caratteristiche proprie del tipo: strisce di mezzeria per carreggiate e corsie, linee degli stalli per i
parcheggi, altezza per marciapiedi e aiuole), **Variatori (n)** (i variatori di sezione, con il loro
numero) e **Info** (estensione, superficie e larghezze).

- **Tipo**: il pulsante subito sotto al nome (colore e nome del tipo) apre al centro la scelta del tipo, con i
  gruppi di *+ Elemento* (Stradale, Mobilità debole, Sosta, Verde, Segnaletica); il tipo attuale è evidenziato, ✕, Esc o un
  clic fuori chiudono senza cambiare. Ci sono solo i tipi possibili: un albero diventa solo arbusto e viceversa, un
  tracciato o un poligono non diventa albero, arbusto, rotatoria o intersezione, e il filare di alberi si sceglie solo da
  un tracciato; rotatorie e intersezioni non cambiano tipo. Cambiando tipo (es. da marciapiede a pista
  ciclabile) forma e larghezza restano, cambiano colore, layer DXF, materiali 3D e segnaletica. Se il
  nome era quello automatico («Marciapiede 2») diventa quello del nuovo tipo.
- **Opzioni → Strisce di mezzeria** (carreggiata, corsia, pista e corsia ciclabile): numero di
  strisce e tipo (*tratteggiate*, *continue*, *doppie continue*). Le strisce dividono l'elemento in
  parti uguali (es. 3 strisce su 12 m = 4 corsie da 3 m) e seguono le variazioni di larghezza.
  *Automatico* torna alla regola predefinita (una mezzeria sulla carreggiata da 5,5 m in su, sulla
  pista ciclabile bidirezionale da 2,5 m). Compaiono sulla mappa, nel 3D, nel
  fotoinserimento e nel DXF (layer `CD_SEGNALETICA`).
- Sulla mappa l'etichetta di un parcheggio porta anche il numero dei **posti auto**, per esempio «Parcheggio 3 (P17)».
- **Opzioni → Parcheggio** (filare, pettine e lisca; per il pettine e la lisca al posto della lunghezza c'è la **larghezza
  degli stalli**, e per la lisca anche l'**angolo degli stalli**, da 20° a 90°): la casella *Linee degli stalli di sosta* (attiva in modo predefinito) mostra o
  nasconde le linee degli stalli e le due linee continue lungo i lati lunghi; **Colore** sceglie il colore delle linee:
  **Blu** (sosta a pagamento, predefinito, anche per i progetti fatti prima), **Bianco** (sosta libera) o **Giallo** (sosta riservata); *Lunghezza degli stalli* (5,00 m
  in modo predefinito) cambia la distanza tra le linee. Valgono sulla mappa, nel 3D, nel fotoinserimento
  e nel DXF (layer `CD_SEGNALETICA`) e si salvano nel progetto.
- **Opzioni → Senso unico** (carreggiata e corsia tracciate): la strada si percorre dall'inizio alla fine della linea.
  Le **corsie sono a senso unico di norma** (anche quelle dei progetti fatti prima); la casella lo toglie. Sulla mappa,
  al centro dell'elemento, compare una freccia piena nel verso di marcia ogni 15 m circa (almeno una); nella vista 3D tutti i veicoli vanno in quel verso e la segnaletica
  si orienta da sola. Per cambiare verso: *Inverti inizio e fine*. Senza senso unico vale il doppio senso con la guida a
  destra (le corsie a destra della linea vanno avanti, quelle a sinistra indietro).
- **Opzioni → Mista / Separata** (ciclopedonale): percorso misto, oppure separato da una striscia bianca
  continua a metà (sulla mappa, nel 3D, nel fotoinserimento e nel DXF).
- **Opzioni → Tieni gli alberi dei livelli** (aiuola; attiva se non la cambi): gli alberi del GeoPackage che cadono
  dentro l'aiuola restano, sulla mappa, nel 3D (alla quota dell'aiuola), nei fotoinserimenti e nella VR. Spenta, l'aiuola li
  toglie come fanno gli altri elementi del progetto (che sostituiscono ciò che c'è sotto).
- **Opzioni → Altezza** (marciapiede, aiuola e ciclopedonale): quota del piano sopra la strada, 0,15 m se non indicata.
  Vale nel modello 3D, nel fotoinserimento e nel disegno delle sezioni.
- **Larghezza**: pulsanti −0,5 / −0,1 / +0,1 / +0,5, il campo numerico, oppure i tasti + e −.
- **Variatori di sezione** (elementi tracciati: carreggiata, ciclabile, corsia, marciapiede…): per far
  cambiare la larghezza in un tratto. *Aggiungi variatore di sezione*, poi clic sull'elemento dove inizia
  il cambio e dove finisce: tra i due punti la larghezza varia gradualmente e oltre la fine resta quella
  nuova. Nei tracciati su interasse all'inizio e alla fine del variatore si crea una **vertebra**: il lato agganciato a un
  altro elemento (o a una linea della mappa) resta sul suo bordo e si sposta solo l'altro lato. Le due vertebre si spostano
  con i pallini del variatore e se ne vanno quando lo elimini; i variatori dei progetti fatti prima le ricevono all'apertura. Nell'elenco ogni variatore mostra la larghezza prima e dopo (es. «V1 6,00 → 7,00 m»): **+** e **−**
  allargano o restringono il tratto in uscita di 10 cm alla volta (non sotto 10 cm), il cestino lo
  elimina. Negli elementi con le strisce (carreggiata, corsie…) sotto c'è **Linee di mezzeria da qui** con **−** e
  **+**: da quel variatore in avanti ci sono una linea in più o in meno. Nel tratto del variatore le linee che restano si
  spostano per gradi; quelle in più cominciano alla fine del tratto, quelle in meno finiscono al suo inizio.
  Per spostare l'inizio o la fine, trascina sulla mappa i pallini sul variatore (bianco = inizio,
  arancione = fine). Più variatori si sommano: per esempio un allargamento a metà via e poi un restringimento più
  avanti. Sulla mappa il tratto di passaggio è evidenziato in arancione; in navigazione (nessun comando in corso) si vedono i
  tratti con un variatore di tutti i tracciati, senza scritte né maniglie. La fine può stare anche prima
  dell'inizio: in quel caso il cambio vale verso l'inizio della linea.
- **Spezzare il bordo esterno**: doppio clic sul bordo esterno (linea blu) in un punto. Compare un
  quadratino: trascinalo per cambiare la larghezza in quel punto (la larghezza varia linearmente tra
  i punti). Ctrl+clic su un quadratino per toglierlo.
- **Modifica la linea**: mostra i punti chiave della linea (quelli cliccati durante il disegno;
  i vertici aggiunti da *Segui il contorno* lungo i muri non sono punti chiave e si ricalcolano). Nel riquadro, in alto,
  le caselle *Aggancia* e *Segui il contorno*; sotto la spiegazione dei comandi e, in fondo, il numero dei punti chiave
  e la lunghezza:
  - **trascina** un punto per spostarlo (si aggancia a muri ed elementi);
  - **clic** su un punto e **Canc** per toglierlo;
  - **doppio clic** sulla linea per inserire un nuovo punto in quel tratto;
  - **Frecce ai capi**: in *Modifica linea* ai due capi della linea c'è una freccia bianca in un pallino verde
    («Clicca per proseguire» passandoci sopra; al posto delle etichette «inizio» e «fine», che qui non ci sono). Un clic
    sulla freccia nasconde tutti gli altri nodi e lascia solo i tre della vertebra di quel capo (interasse, bordo
    sinistro, bordo destro), cerchiati in arancione, con la scritta «Clicca uno di questi 3 nodi per proseguire.» e il
    puntatore a mano: un clic su uno di loro e si prosegue da lì; un clic altrove torna alla modifica della linea. Per
    una linea non a interasse si prosegue subito da quel capo.
  - dopo il clic sul nodo da cui proseguire si è in *creazione tracciato*, come quando si disegna un tracciato nuovo:
    ogni clic sulla mappa aggiunge un punto; partendo
    dall'interasse si disegna l'interasse, partendo da un nodo di bordo quel bordo (l'interasse si mette a metà larghezza e
    ogni nuova vertebra è agganciata col nodo di quel bordo, all'elemento sotto o fermo sulla mappa). Doppio clic
    (sull'ultimo punto), Esc, **Fine tracciato** o un clic su un nodo del tracciato tornano a *modifica linea*;
  - il pulsante verde **Fine modifica** in fondo al riquadro (o Invio, o ✕) chiude la modifica e si torna all'elemento
    (le modifiche valgono subito); un clic fuori dalla linea non fa nulla (trascinando si sposta la mappa). I punti verdi sono agganciati a un altro elemento.
  Si usa dall'elemento selezionato e anche in «+ Elemento», dopo aver disegnato la linea e prima
  di premere «Prosegui».
- **Disegnato come** (scheda *Disegna*, sotto al *Gruppo*): come è disegnato l'elemento (*Poligono*, oppure *Tracciato ›
  Interasse*, *› Due bordi*); sotto ci sono i pulsanti *Trasforma in*.
- **Aggiungere un elemento a lato**: i due **pulsanti tondi verdi «+»** che sulla mappa stanno ai lati del tracciato
  selezionato, a metà della sua lunghezza:
  apre prima la scelta del **tipo** del nuovo elemento (gli stessi gruppi di *+ Elemento*, solo gli elementi che si
  sviluppano lungo una linea); scelto il tipo, crea un nuovo elemento accanto a quello selezionato, lungo quanto lui,
  appoggiato al suo contorno da quel lato, con la **larghezza predefinita di quel tipo** (es. 2,50 m per una pista
  ciclabile bidirezionale). ✕ o Esc annullano. Destra e sinistra sono
  riferite al verso della linea: con l'elemento selezionato la mappa mostra le frecce, «inizio» e
  «fine» e i due pulsanti «+» sui lati. Il nuovo elemento viene selezionato: cambiane
  larghezza, strisce o linea come per qualsiasi elemento. Resta agganciato: se l'elemento di partenza
  si allarga o cambia linea, lo segue. Se da quel lato c'era già un altro elemento, un avviso lo dice.
- **Tratto**: *Da/A* sulla linea di aggancio (solo per gli elementi riempiti tra due elementi e per
  i progetti precedenti).
- *Inverti lato* (solo per gli elementi disegnati dal bordo).
- **Inverti inizio e fine** (tutti gli elementi tracciati): scambia l'inizio e la fine
  della linea. L'elemento resta dov'è; cambiano il verso (le etichette «inizio» e «fine», destra e sinistra per
  i «+» a lato del tracciato) e quello del senso unico. Larghezze, variatori di sezione ed elementi agganciati
  seguono. Se la linea è stata disegnata per l'elemento si inverte la linea stessa; se è condivisa con altri elementi
  (o l'elemento è riempito tra due bordi), l'elemento la percorre al contrario.
- **Poligono** (in *Trasforma in*, in fondo alla scheda *Disegna*; elementi tracciati): l'elemento diventa un poligono con il contorno che ha in
  quel momento. Prima di convertire compare un avviso: **non si può tornare indietro**. Larghezza,
  variatori di sezione, strisce di mezzeria e lato non saranno più modificabili; restano tipo, nome e
  superficie, e con *Modifica la linea* si spostano i vertici del contorno. Gli elementi agganciati al suo
  contorno restano dove sono ma non lo seguono più; se un elemento è riempito tra questo e un altro, la
  conversione non è possibile finché non lo elimini.
- **Doppio clic su un elemento** già disegnato: lo seleziona ed entra subito in *Modifica la linea* (per un
  tracciato) o *Modifica poligono* (per un poligono).
- **Poligono**: il contorno è chiuso, quindi non ha inizio né fine (niente etichette «inizio»/«fine» né
  pulsanti *Prosegui*).
- **Calamita nei poligoni**: in *Modifica poligono*, se due punti consecutivi del contorno (anche l'ultimo e il primo) sono
  agganciati allo stesso bordo di un elemento, a metà del lato c'è la calamita: un clic e il lato **segue il contorno
  dell'elemento** (spigoli compresi) anche quando quello cambia; la calamita barrata lo riporta dritto. Si aggancia ai bordi
  degli elementi disegnati come tracciato e, come nei tracciati, alle **linee della mappa** (muri, marciapiedi, recinzioni,
  livelli di sfondo): con *Segui il contorno* acceso, due clic sulla stessa linea fanno seguire il lato senza aggiungere punti.
- **Punti curvi** (tracciati e poligoni): in modifica, **doppio clic su un punto** lo rende **curvo** (curva di Bézier): compaiono due
  maniglie da trascinare per cambiare la curva (sono simmetriche); i punti curvi sono tondi, gli spigoli
  quadrati. I lati del punto curvo non seguono più muri o elementi; gli altri lati restano come sono.
  Un altro doppio clic sul punto lo riporta spigolo. Le curve restano quando sposti gli altri punti, si salvano nel progetto e valgono
  per superficie, DXF, 3D e sezioni.
- **Crea elementi da aree ed elementi**: **doppio clic** su una parte vuota della mappa per sceglierla: un'area
  dove non c'è nessun elemento (il più piccolo poligono dei livelli visibili, esclusi gli edifici; altrimenti
  l'area chiusa dalle linee visibili della mappa, dagli edifici e dagli elementi disegnati, entro 120 m; se le
  linee lì non chiudono un'area non si sceglie niente e un messaggio lo dice). Poi **Ctrl+clic** o Maiusc+clic su altre **aree della mappa**
  (⌘+clic sul Mac); Maiusc/Ctrl+clic su un elemento disegnato invece lo sceglie per i *gruppi* per aggiungere altre parti, **anche lontane**; un altro
  Ctrl+clic la toglie. Le aree scelte sono in verde, gli elementi scelti in blu, i contorni uniti in verde
  scuro. In alto compare il pulsante verde **Crea elemento**: si apre al centro la scelta del **tipo**, la stessa di *+ Elemento* con i gruppi (solo i tipi
  che possono essere un poligono). Le
  parti che si toccano (fessure fino a 5 cm comprese) si uniscono e **ogni gruppo diventa un elemento
  poligono** di quel tipo; gli elementi disegnati che facevano parte della scelta vengono sostituiti dai nuovi.
  Un gruppo che racchiude un vuoto non si può creare (il pulsante resta spento e la barra in basso dice
  perché). Un clic semplice o Esc annullano la scelta; Ctrl+Z annulla la creazione.
- **Taglia** (cutter): con un elemento selezionato compare in alto sulla mappa, accanto a *+ Elemento*, il pulsante con
  l'icona del cutter. Premuto (lo stato diventa *taglio elemento*), si fa clic su due punti, da una parte all'altra
  dell'elemento; si vede la linea di taglio rossa. Al secondo clic l'elemento è **diviso in due**: il pezzo dove comincia
  la sua linea tiene il nome, l'altro diventa un elemento nuovo dello stesso tipo, gruppo e opzioni, e resta selezionato (si può tagliare di nuovo
  subito). Un **tracciato resta un
  tracciato**: i due pezzi usano i due tratti della linea, con larghezze e variatori al loro posto. Gli elementi disegnati
  lungo il suo bordo (per esempio una pista lungo il marciapiede) passano al pezzo su cui stanno, o seguono tutti e due se
  li attraversano. Un **poligono** diventa due poligoni. Se la
  linea non attraversa l'elemento, la barra in basso lo dice e si rifanno i due punti. Esc, o di nuovo il pulsante,
  annulla; Ctrl+Z annulla il taglio. Alberi, rotatorie e intersezioni non si tagliano.
- *Elimina elemento* (o tasto Canc): con l'elemento se ne va anche la sua linea. Un elemento usato
  per riempire tra due elementi non si elimina finché non elimini prima quello; le linee che lo
  seguivano restano dov'erano.

Per ogni elemento il programma calcola **estensione** (lunghezza della linea disegnata),
**superficie**, **larghezza minima, massima e media** (misurate tra il bordo interno reale e il
bordo esterno, ogni 10 cm circa). I totali per tipo si leggono nell'esportazione CSV.

![Variatori di sezione](https://raw.githubusercontent.com/bugeo/ciclocad/main/docs/img/variatori.webp)
