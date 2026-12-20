# Ingombri: passi carrai e manovre dei mezzi

Nel riquadro **＋ Elemento**, gruppo *Ingombri*, ci sono **Passo carraio** (a senso unico o a doppio senso) e **Manovra mezzo**.

## Passo carraio

*＋ Elemento → Passo carraio* serve a capire dove una sosta impedirebbe di entrare o uscire da un
ingresso carrabile, per esempio in una strada stretta. Si sceglie **Su strada a senso unico** o **Su strada a doppio senso**.

Il passo carraio si disegna come una **T**:
- **senso unico**: clic sul **cancello** (dove il veicolo entra nella proprietà), poi sulla **corsia**, nel punto davanti
  al cancello. Il gambo della T va dal cancello alla corsia; sulla corsia compare un segmento con la **freccia** del verso
  di marcia;
- **doppio senso**: clic sul cancello, sulla **corsia vicina** e sulla **corsia dell'altro senso**: il gambo prosegue
  fino alla seconda corsia, che ha la sua freccia nel verso opposto.

Il verso proposto è quello del senso unico della strada sotto, altrimenti si tiene la destra; la direzione delle
corsie segue la strada (con una carreggiata disegnata come poligono, il suo lato). Backspace toglie l'ultimo clic, Esc annulla.

Poi si adatta tutto trascinando i **pallini**: il cancello (il gambo può essere storto, non serve che sia perpendicolare
alla corsia), l'**incrocio** con ogni corsia (sposta la corsia: la distanza tra le corsie è libera), la **coda** e la
**punta** della freccia (girano la corsia e ne cambiano la lunghezza). Trascinando una linea si sposta tutta la T.

Il programma calcola l'**area di manovra**: in **entrata** il veicolo arriva lungo la corsia dalla coda della freccia,
gira con il **raggio di sterzata minimo** e percorre il gambo fino a 5,5 m oltre il cancello; in **uscita** fa il
contrario e se ne va verso la punta della freccia. Con il doppio senso valgono le due corsie (dalla corsia lontana il
veicolo attraversa quella vicina). L'area è l'insieme delle sagome del veicolo lungo queste traiettorie (modello a
bicicletta: l'asse posteriore segue la traiettoria, la carrozzeria sporge davanti e dietro).
Misure usate: **Auto** 4,50 × 1,80 m, passo 2,70 m, raggio 3,3 m all'asse posteriore (circa 11 m di diametro di sterzata);
**Furgone** 5,50 × 2,00 m, passo 3,40 m, raggio 3,6 m. Sono valori tipici e indicativi.

Sulla mappa l'area è **arancione**; in **rosso** le parti dei **parcheggi** che il veicolo deve attraversare (lì la sosta
va tolta o spostata). Nel riquadro **Passo carraio**: veicolo di riferimento, **Entrata** e **Uscita** (si possono
considerare separatamente), **Senso unico / Doppio senso** (aggiunge o toglie la seconda corsia), **Inverti il senso di
marcia**, la superficie dell'area e l'elenco dei parcheggi toccati con i m². Canc elimina il passo. L'area si ricalcola
da sola quando cambi la T o i parcheggi. I passi carrai si salvano nel progetto, si annullano con Ctrl+Z, vanno nel PDF e
nel DXF (layer `CD_PASSI_CARRAI` per la T, `CD_MANOVRE` per l'area).

## Manovra mezzo

*＋ Elemento → Manovra mezzo* mostra lo spazio che occupa un mezzo lungo un percorso qualsiasi (una svolta in un incrocio,
l'ingresso in un cortile, un'inversione). Clic sui punti del percorso, doppio clic o Invio per finire, Backspace toglie
l'ultimo punto, Esc annulla. La linea è il percorso del **centro dell'asse anteriore** (dove il conducente porta il mezzo): i punti cliccati
fanno da guida e in ogni angolo il percorso diventa una **curva** con il raggio di sterzata minimo del mezzo (la spezzata
di guida resta tratteggiata quando la manovra è selezionata);
il mezzo parte allineato al primo tratto e le ruote posteriori lo inseguono, quindi in curva tagliano all'interno
(modello a bicicletta). L'**ingombro** (viola) è l'insieme delle sagome della carrozzeria lungo tutto il percorso; sono
disegnate anche la sagoma di partenza e quella di arrivo.

In **rosso** le parti che finiscono fuori dalla strada: marciapiedi, piste ciclabili, parcheggi, aiuole e gli **edifici**
(livelli con ruolo *Muri abitazioni*). Alberi e filari non contano: le chiome stanno sopra il mezzo. Un **cerchio rosso con il punto esclamativo** segna gli angoli dove i tratti vicini sono
troppo corti per la curva (raggio minimo 3,3 m per l'auto, 3,6 m per il furgone all'asse posteriore): lì serve allontanare
i punti o una manovra in più tempi. Nel riquadro **Manovra mezzo**: il mezzo (**Auto** o **Furgone**, le stesse misure del passo carraio),
**Inverti il verso del percorso**, lunghezza, superficie dell'ingombro e l'elenco di ciò che attraversa con i m².
Trascina i punti per modificare il percorso, doppio clic sulla linea per aggiungerne uno, Ctrl+clic su un punto per
toglierlo, trascina la linea per spostarla; Canc elimina la manovra. Si salva nel progetto, si annulla con Ctrl+Z e va nel
PDF e nel DXF (layer `CD_MANOVRE_TRACCIATI` per il percorso, `CD_MANOVRE` per l'ingombro).
