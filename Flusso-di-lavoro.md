![Panoramica](https://raw.githubusercontent.com/bugeo/ciclodraft/main/docs/img/panoramica.webp)

0. **Ritaglia dati** (per file grandi, es. il DBGT comunale) – menu *File → Ritaglia dati…*. Si apre
   da solo anche quando con *Apri GeoPackage…* scegli un file più grande di 25 MB.
   - *Aggiungi file*: uno o più GeoPackage (`.gpkg`) e shapefile (`.shp`, con i suoi `.dbf`/`.shx`
     accanto; se i dati sono in uno `.zip`, estrailo prima).
   - **Livelli**: *Tieni* = il livello va nel file ritagliato; *Mostra* = lo disegna sulla mappa.
     Il programma propone i livelli utili (per il DBGT: `EDIFC_CR_EDF_IS` edifici, `EDI_MIN_CR_EDF_IS`
     edifici minori, `AC_PED` marciapiedi, `AC_VEI` carreggiate, `AC_CIC` ciclabili, `EL_STR` assi,
     `AR_STR`, `SV_STR`, e per il 3D `UN_VOL` con le altezze degli edifici e `ALBERO`). *Cerca* filtra l'elenco per nome.
   - **Area**: *Rettangolo* (trascina), *Poligono* (clic sui vertici, doppio clic per chiudere),
     coordinate E/N scritte a mano, oppure *Usa l'estensione del livello selezionato* (es. lo
     shapefile della zona di progetto). *Margine* allarga l'area di qualche metro.
   - Accanto a ogni livello compare quanti elementi cadono nell'area.
   - **Salva**: in modo predefinito strade, marciapiedi e assi vengono tagliati sul bordo dell'area,
     mentre gli edifici restano interi (servono completi per ricalcare i muri). In alternativa si può
     tagliare tutto o tenere tutto intero.
   - *Salva e apri in CicloDraft* scrive il nuovo GeoPackage (con attributi, quote Z e sistema di
     riferimento) e lo apre per disegnare. Il file originale non viene mai modificato. I livelli
     vuoti nell'area non vengono salvati. Uno shapefile senza `.prj` viene salvato con il sistema di
     riferimento degli altri livelli (non viene riproiettato).
   - Esempio: il DBGT di Mantova (123 MB, 86 livelli) ritagliato sull'area dello shapefile AC_PED
     diventa un file di 2 MB con 8 livelli, in meno di un secondo.

In alto ci sono i menu: **File** (Apri progetto, Apri GeoPackage, Ritaglia dati, Salva, Salva con nome, Condividi progetto),
**Modifica** (Annulla, Ripeti),
**Esporta** (DXF, 3D, CSV, PDF) e **Visualizza** (*Etichette con i nomi degli elementi*
sulla mappa, attive o no; DXF con o senza contesto, con o senza etichette). Il riquadro con la **cornice verde** è quello su cui agire adesso (stessi colori e stessa
guida di SpeedVision). A sinistra stanno *Livelli*, poi le schede **Gruppi (n) · Foto ins. (n) · Sezioni (n) · Elementi (n)** (tra
parentesi quante voci ci sono; si vede un riquadro alla volta). I riquadri per
aggiungere o modificare un elemento compaiono a destra, sopra la mappa, solo quando servono: la mappa
resta sempre a tutta larghezza. Sulla mappa: **+ Aggiungi elemento**, **+ Segnaletica** e **+ Ingombri** in alto al centro; in basso a sinistra i pulsanti per mostrare o nascondere **Gruppi**, **Etichette**, **Sezioni** e **Foto ins.** (con sopra la scala); in basso a destra **3D**, **Adatta vista**, la rotazione
e gli strumenti penna e testo.

1. **Avvio** – al centro della mappa: *Apri progetto…* (un `.ciclo` salvato) oppure
   *Apri GeoPackage…* (anche dal menu File, Ctrl+O apre un progetto, Ctrl+S salva). Aprendo un
   GeoPackage il primo passo sono i livelli; aprendo un progetto salvato i livelli sono già impostati
   e il loro riquadro resta chiuso (*Modifica* lo riapre).
   Sotto ai pulsanti c'è l'elenco **Aperti di recente** con gli ultimi 5 progetti e GeoPackage aperti:
   clic su una riga per riaprirlo, clic sulla **puntina** per fissarlo in alto all'elenco (resta anche se
   ne apri altri; un secondo clic lo toglie). Un file spostato o cancellato viene tolto dall'elenco.
2. **Livelli** – per ogni livello, sotto al nome, scegli il ruolo (*Muri abitazioni*, *Marciapiedi*,
   *Sfondo*, *Edifici 3D* o *Nascosto*; il programma lo propone dal nome) e la casella **Visibile**
   per vederlo o no sulla mappa (un livello non visibile conserva il suo ruolo: i muri continuano a
   servire per l'aggancio). Premi **Conferma i livelli**: il riquadro si chiude in una riga di
   riepilogo (con *Modifica* per riaprirlo) e in alto sulla mappa compare **+ Aggiungi elemento**.
   Ruoli e visibilità si salvano nel progetto.
3. **Aggiungi elemento** – il pulsante in alto sulla mappa (o **+ Nuovo** nel riquadro *Elementi*, verde
   con il riquadro incorniciato finché non c'è ancora nessun elemento) apre il riquadro a destra, sopra la
   mappa (✕ lo chiude; dopo «Salva» si chiude da solo). Per prima cosa chiede il **tipo di elemento**
   (marciapiede, pista ciclabile, carreggiata…, ognuno con il suo colore); poi come crearlo: **Disegna tracciato**,
   **Disegna poligono** o **Seleziona poligoni esistenti** (in fondo all'elenco dei tipi il pulsante
   **↻ tipo · modalità**, per esempio «Parcheggio · Tracciato › Bordo», ripete l'ultimo elemento creato: stesso tipo, stessa
   modalità e sotto-modalità, e il disegno parte subito):
   - **Disegna poligono**: il contorno chiuso dell'elemento (un'aiuola, un'isola, una piazzola): clic su ogni vertice,
     doppio clic o Invio per chiuderlo. **Appena chiuso il poligono si salva** e resta selezionato. Di un poligono
     si misurano superficie e perimetro.
   - **Seleziona poligoni esistenti**: clic sui poligoni della mappa (aree libere, non gli edifici) o sugli elementi già
     disegnati da usare; un altro clic li toglie (non servono Ctrl o il doppio clic). Le parti che si toccano diventano un
     solo elemento. In alto compare **Crea «tipo»**: premuto, ogni gruppo di parti diventa un elemento poligono del tipo
     scelto, come con *Crea elemento* dalla mappa. Esc o ✕ annullano.
   - **Disegna tracciato**: l'elemento si sviluppa lungo una linea. Compaiono tre pulsanti; un clic su uno di loro
     vale subito e il disegno parte:
     - **Un bordo** (`| ▢`): l'elemento sta da un lato della linea (es. un marciapiede lungo i muri, una ciclabile lungo
       un marciapiede). L'elemento va **a destra** della linea (nel verso in cui l'hai disegnata); se a destra
       c'è già qualcosa (edifici o altri elementi; la carreggiata non conta) e a sinistra no, va a sinistra. Lungo il
       bordo di una carreggiata decide il tipo: parcheggi, corsie, corsie ciclabili e strisce gialle vanno dentro la
       carreggiata; marciapiedi, piste ciclabili, aiuole e ciclopedonali fuori. *Inverti lato* se serve.
     - **Due bordi** (`| ▢ |`): l'elemento sta tra due linee che disegni tu: prima la **linea di demarcazione a destra**, poi
       quella **a sinistra** (ciascuna con clic per ogni punto, doppio clic o Invio per finire; possono agganciarsi agli
       elementi già disegnati, con *Aggancia* e *Segui il contorno*, oppure essere libere). Finita la seconda linea
       l'elemento si salva. Le due linee possono avere lunghezze e versi diversi; se una è agganciata a un elemento, il
       nuovo elemento lo segue quando cambia. Le due linee si modificano **insieme**: doppio clic sull'elemento
       (o *Modifica le linee* nel suo riquadro) mostra i punti di tutte e due; si lavora sulla linea di cui tocchi un punto
       (quella attiva è continua, l'altra tratteggiata), e *Salva* chiude la modifica di entrambe. Esc durante il disegno annulla tutte e due.
     - **Interasse** (`▢|▢`): l'elemento sta metà per parte (es. carreggiata).

     **Trasforma in**: nel riquadro dell'elemento (scheda *Disegna*) un tracciato si trasforma da una modalità all'altra:
     da un bordo a due bordi e viceversa, da interasse a un bordo o a due bordi. L'elemento resta dov'è: passando a
     due bordi il bordo esterno diventa la seconda linea, da modificare a parte; passando a un bordo la larghezza
     diventa costante (la distanza media di prima), e il lato è quello in cui stava l'elemento. Il bordo interno
     resta quello di prima, così gli elementi agganciati non si spostano. Si annulla con Ctrl+Z.
     I riempimenti fatti con le versioni precedenti si aprono e funzionano come prima, e si trasformano anche loro.

   Il poligono si comincia a disegnare subito; per il tracciato il disegno parte con il clic su Un bordo,
   Due bordi o Interasse. Il titolo del riquadro mostra il percorso delle scelte, per esempio
   «Aggiungi › Pista ciclabile › Tracciato › Un bordo»: clic su una voce per tornare a quella scelta. Se annulli il
   disegno (Esc) torni alla scelta della modalità, con lo stesso tipo. Mentre disegni compaiono
   *Aggancia* e *Segui il contorno*. Durante il disegno: clic per ogni punto,
   doppio clic o Invio per finire, Backspace per togliere l'ultimo, Esc per annullare.
   Finito il disegno premi **Salva** (o doppio clic, o Invio): l'elemento si salva subito, con la larghezza
   predefinita del tipo e dal lato proposto, e si apre *Elemento selezionato*, dove cambi larghezza, lato
   (*Inverti lato*), linea e tutto il resto. L'elemento a due bordi si salva appena finita la seconda
   linea. In tutte le modalità:
   - *Aggancia*: il punto si attacca a vertici e lati dei muri, dei marciapiedi esistenti e degli
     **elementi già disegnati** (quadrato = vertice, X = lato).
   - *Segui il contorno*: con due clic sullo stesso edificio o elemento, la linea ne segue il profilo
     (rientranze, sporgenze, spigoli). Per un elemento tutto attorno a un edificio: clic sui vertici e
     di nuovo sul primo.
   - I punti cliccati sul contorno di un elemento restano **agganciati**: se poi quell'elemento si
     allarga, si restringe o si spezza, la linea (o il lato del poligono) lo segue.

   Elementi disponibili (nell'elenco sono in ordine alfabetico):
   - *Aiuola / verde*, *Carreggiata*, *Corsia*, *Marciapiede*, *Parcheggio*, *Pista ciclabile* (in sede propria,
     in resina rossa; rialzabile nel 3D);
   - *Corsia ciclabile* (predefinita 1,50 m): ciclabile ricavata sulla carreggiata, a quota strada,
     in rosso con striscia bianca continua verso il traffico e simboli della bici;
   - *Striscia gialla* (predefinita 0,50 m): fascia gialla di separazione, per esempio tra corsia
     ciclabile e carreggiata o tra due corsie;
   - *Ciclopedonale* (predefinita 3,00 m): percorso per bici e pedoni, **misto** oppure **separato** (striscia
     continua a metà: da una parte le bici, dall'altra i pedoni), da scegliere nella scheda *Opzioni*.

   La *Corsia doppia* non c'è più: per due corsie usa una *Carreggiata* con una striscia di mezzeria. I progetti che
   la usavano si aprono con una carreggiata al suo posto (stessa forma, mezzeria tratteggiata).

   I progetti fatti con le versioni precedenti (con i bordi strada) si aprono e si modificano come
   prima: i loro bordi restano sulla mappa e si possono usare come contorni da cui riempire.
