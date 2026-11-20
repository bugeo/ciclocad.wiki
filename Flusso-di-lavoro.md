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

In alto ci sono i menu: **File** (Apri progetto, Apri GeoPackage, Ritaglia dati, Salva),
**Esporta** (DXF, 3D, CSV) e **Visualizza** (*Etichette con i nomi degli elementi*
sulla mappa, attive o no; DXF con o senza contesto, con o senza etichette). Il riquadro con la **cornice verde** è quello su cui agire adesso (stessi colori e stessa
guida di SpeedVision). A sinistra stanno *Livelli*, *Elementi*, *Fotoinserimenti* e *Totali per tipo*. I riquadri per
aggiungere o modificare un elemento compaiono a destra, sopra la mappa, solo quando servono: la mappa
resta sempre a tutta larghezza. Sulla mappa: **Adatta vista** in
alto a sinistra e **+ Aggiungi elemento** in alto al centro.

1. **Inizia** – all'avvio, al centro della mappa: *Apri progetto…* (un `.ciclo` salvato) oppure
   *Apri GeoPackage…* (anche dal menu File, Ctrl+O apre un progetto, Ctrl+S salva). Aprendo un
   GeoPackage il primo passo sono i livelli; aprendo un progetto salvato i livelli sono già impostati
   e il loro riquadro resta chiuso (*Modifica* lo riapre).
2. **Livelli** – per ogni livello, sotto al nome, scegli il ruolo (*Muri abitazioni*, *Marciapiedi*,
   *Sfondo*, *Edifici 3D* o *Nascosto*; il programma lo propone dal nome) e la casella **Visibile**
   per vederlo o no sulla mappa (un livello non visibile conserva il suo ruolo: i muri continuano a
   servire per l'aggancio). Premi **Conferma i livelli**: il riquadro si chiude in una riga di
   riepilogo (con *Modifica* per riaprirlo) e in alto sulla mappa compare **+ Aggiungi elemento**.
   Ruoli e visibilità si salvano nel progetto.
3. **Aggiungi elemento** – il pulsante in alto sulla mappa apre il riquadro a destra, sopra la mappa (✕ lo chiude;
   dopo «Disegna» si chiude da solo). All'inizio mostra solo la scelta dell'elemento (nessuno è
   preselezionato); scelto l'elemento compaiono la **modalità** e il resto:
   - **Tracciato**: l'elemento si sviluppa lungo una linea. Scegli cosa disegni:
     - **Bordo**: l'elemento sta da un lato della linea (es. un marciapiede lungo i muri, una ciclabile
       lungo un marciapiede). Dopo il disegno il programma propone il lato libero; *Inverti lato* se serve.
     - **Interasse**: l'elemento sta metà per parte (per carreggiata, corsia doppia e striscia gialla è
       già proposto).
     - **Riempimento**: occupa lo spazio tra due elementi già disegnati: clicca il contorno del primo,
       scegli il tratto, poi il contorno del secondo.
   - **Poligono**: disegni il contorno chiuso dell'elemento (un'aiuola, un'isola, una piazzola):
     clic su ogni vertice, doppio clic o Invio per chiuderlo. Di un poligono si misurano superficie e
     perimetro.

   Premi **Disegna sulla mappa** (o *Disegna il poligono*) e disegna: clic per ogni punto, doppio clic
   o Invio per finire, Backspace per togliere l'ultimo, Esc per annullare. Per un tracciato imposta poi
   la larghezza; controlla l'anteprima e premi **Disegna**. In entrambe le modalità:
   - *Aggancia*: il punto si attacca a vertici e lati dei muri, dei marciapiedi esistenti e degli
     **elementi già disegnati** (quadrato = vertice, X = lato).
   - *Segui il contorno*: con due clic sullo stesso edificio o elemento, la linea ne segue il profilo
     (rientranze, sporgenze, spigoli). Per un elemento tutto attorno a un edificio: clic sui vertici e
     di nuovo sul primo.
   - **Lungo come …**: se il primo punto di un tracciato si aggancia al contorno di un elemento già
     disegnato, compare il pulsante «Lungo come «Marciapiede 1»»: la linea del nuovo elemento prende
     tutto quel contorno, da un capo all'altro (o tutto il giro, se l'elemento gira attorno a un
     edificio), e lo segue se cambia.
   - L'**elemento** si può cambiare dalla tendina anche dopo averlo scelto, mentre disegni o con
     l'anteprima già visibile: la linea resta, e la larghezza passa a quella tipica del nuovo elemento
     se non l'avevi cambiata a mano.
   - I punti cliccati sul contorno di un elemento restano **agganciati**: se poi quell'elemento si
     allarga, si restringe o si spezza, la linea (o il lato del poligono) lo segue. Esempio: due
     edifici con un marciapiede attorno a ciascuno, poi una ciclabile con due clic sul lato strada del
     primo marciapiede e due sul secondo: la ciclabile costeggia entrambi e li segue.

   Elementi disponibili:
   - *Marciapiede*, *Pista ciclabile* (in sede propria, in resina rossa; rialzabile nel 3D),
     *Carreggiata*, *Corsia*, *Parcheggio*, *Aiuola / verde*;
   - *Corsia ciclabile* (predefinita 1,50 m): ciclabile ricavata sulla carreggiata, a quota strada,
     in rosso con striscia bianca continua verso il traffico e simboli della bici;
   - *Striscia gialla* (predefinita 0,50 m): fascia gialla di separazione, per esempio tra corsia
     ciclabile e carreggiata o tra due corsie;
   - *Corsia doppia* (predefinita 6,00 m): due corsie di marcia in un solo elemento, con la
     striscia bianca tratteggiata (4,5 / 7,5 m) a metà larghezza.

   I progetti fatti con le versioni precedenti (con i bordi strada) si aprono e si modificano come
   prima: i loro bordi restano sulla mappa e si possono usare come contorni da cui riempire.
