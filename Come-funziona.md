Come lavora CicloCAD dietro le quinte: da quali dati parte, come li legge, che cosa salva e come si sposta
o si condivide un progetto.

## Il procedimento, dall'inizio alla fine

1. **Dati di partenza** – un GeoPackage (`.gpkg`) con almeno gli edifici della zona. Il DBGT comunale, la carta
   tecnica regionale o un export da QGIS vanno bene. Se il file è grande (oltre 25 MB) si passa da
   il ritaglio (si apre da solo dopo *Crea nuovo progetto*, scelto il comune e il file), che ne estrae solo l'area e i livelli che servono in un GeoPackage nuovo e leggero.
2. **Livelli** – a ogni livello si dà un ruolo: *Muri abitazioni* (per agganciarsi alle facciate), *Marciapiedi*,
   *Sfondo*, *Edifici 3D* (volumi con l'altezza) o *Nascosto*. Il programma li propone dal nome.
3. **Disegno** – si aggiungono gli elementi (marciapiedi, piste ciclabili, carreggiate, corsie, parcheggi, aiuole…)
   tracciando una linea (un bordo, due bordi o interasse), il contorno, oppure prendendo il contorno dei poligoni
   della mappa; poi la **segnaletica** orizzontale e gli **ingombri** (passi carrai, manovre dei mezzi). Si possono
   raccogliere in **gruppi**, per esempio per avere più versioni dello stesso tratto.
4. **Verifiche** – **sezioni** stradali con le misure e le figure in scala, **vista 3D** con facciate, persone e
   veicoli e gli edifici che si nascondono da soli, **fotoinserimenti** del progetto sulle foto della via,
   **Street View** nel punto (doppio clic con il tasto destro).
5. **Salvataggio e condivisione** – il progetto va in un file `.ciclo`, accanto al suo GeoPackage; per mandarlo a
   qualcuno c'è il pacchetto `.ciclozip`, un solo file con progetto, GeoPackage e fotoinserimenti.
6. **Esportazione** – DXF per il CAD, CSV per il computo, GLB per il rendering, PDF con tavole, sezioni e foto.

Ogni passo è spiegato nelle pagine [[Flusso di lavoro|Flusso-di-lavoro]], [[Gruppi|Gruppi]],
[[Sezioni stradali|Sezioni]], [[Fotoinserimento|Fotoinserimento]] ed [[Esportazione|Esportazione]].

## Perché si parte da un GeoPackage

- **È il formato standard dei dati geografici vettoriali** (standard OGC). QGIS, ArcGIS, GDAL, AutoCAD Map
  e i portali cartografici delle regioni lo leggono e lo scrivono. Molti comuni e regioni distribuiscono già il
  DBGT in GeoPackage, oppure in shapefile, che il ritaglio converte.
- **Un solo file** contiene tutti i livelli (edifici, marciapiedi, assi stradali, alberi…) con i loro attributi
  e il sistema di riferimento. Non ci sono file accessori da tenere insieme, come per lo shapefile
  (`.shp`, `.dbf`, `.shx`, `.prj`).
- **Coordinate reali**: si disegna nella stessa posizione della cartografia ufficiale. Il DXF esportato si
  sovrappone senza spostamenti alla carta tecnica, alle ortofoto e agli altri progetti.
- **Si legge senza programmi esterni**: è un database SQLite, che CicloCAD apre direttamente e in sola lettura.

## Che cosa contiene un file `.gpkg`

Un GeoPackage è un database **SQLite** con alcune tabelle fissate dallo standard:

| Tabella | Contenuto |
|---|---|
| `gpkg_spatial_ref_sys` | i sistemi di riferimento usati: codice EPSG (es. 3003, 6707, 32632) e definizione WKT |
| `gpkg_contents` | l'elenco dei livelli, con l'estensione di ciascuno |
| `gpkg_geometry_columns` | per ogni livello: la colonna con la geometria, il tipo (punti, linee, poligoni) e il sistema di riferimento |
| una tabella per livello | una riga per oggetto: la geometria e gli attributi (codici, nomi, altezze…) |
| `rtree_<livello>_<colonna>` | l'indice spaziale, per trovare in fretta gli oggetti di una zona |

La **geometria** di ogni oggetto è un blob binario. Comincia con un'intestazione di 8 byte (`GP`, versione,
indicatori, codice del sistema di riferimento), seguita a volte dal rettangolo che lo contiene, poi dalla
geometria vera e propria in formato **WKB** (*Well-Known Binary*): punti, linee o poligoni con i buchi, con coordinate
X, Y ed eventualmente Z.

Che cosa ne fa CicloCAD:
- legge i livelli di **linee e poligoni**; dei livelli di **punti** tiene solo gli **alberi**, che servono per il 3D;
- cerca una colonna con l'**altezza** degli edifici (DBGT: `UN_VOL_AV`; altrimenti `ALTEZZA`, `HEIGHT`,
  `ALT_GRONDA`…) per il 3D e per il fotoinserimento;
- se un livello contiene **più classi in una sola tabella** (colonna `codice_classe`, `classe`, `categoria`…), lo
  divide in un livello per classe, così edifici e marciapiedi possono avere ruoli diversi;
- **non modifica mai** il GeoPackage: lo apre in sola lettura. Il progetto si salva a parte, nel file `.ciclo`.

## Coordinate e conversione in metri

CicloCAD misura tutto in **metri**: larghezze, superfici, quote e tolleranze di aggancio.

- **Sistema proiettato** (il caso normale: Gauss-Boaga EPSG:3003/3004, UTM ETRS89 EPSG:25832/25833, RDN2008
  EPSG:6707/7791, WGS84/UTM 32632/32633…). Le coordinate sono già in metri e si usano così come sono.
  Nessuna conversione, nessuna perdita di precisione.
- **Coordinate geografiche** in gradi (EPSG:4326, longitudine e latitudine). Il programma le proietta in metri con
  una **proiezione locale equirettangolare**, centrata sul centro dei dati:

  `Est = N(φ₀) · cos φ₀ · Δλ`  `Nord = M(φ₀) · Δφ`

  dove Δλ e Δφ sono le differenze in radianti dal centro e N e M sono i raggi di curvatura dell'ellissoide
  WGS84 alla latitudine centrale φ₀ (primo verticale e meridiano). Su un'area di un paio di chilometri l'errore
  di scala resta sotto il due per diecimila, cioè meno di 20 cm per chilometro. In questo caso però il DXF non è
  georiferito, perché resta in metri locali. Per lavorare in coordinate ufficiali conviene riproiettare prima il
  file in QGIS (*Esporta → Salva elementi con nome*, scegliendo per esempio EPSG:6707).
- **Origine locale**: le coordinate proiettate sono numeri grandi (per esempio 1.514.100 / 5.034.000). Per
  disegnare e calcolare, il programma sottrae a tutte un'**origine**, cioè il centro dei dati arrotondato a 100 m.
  All'interno lavora quindi con numeri piccoli, che le schede grafiche gestiscono senza perdere i centimetri.
  L'origine si salva nel progetto. Nel `.ciclo`, nel DXF e nel CSV le coordinate tornano **assolute**, nel
  sistema del GeoPackage.
- Se i livelli usano **sistemi di riferimento diversi**, vale quello del primo e il programma lo segnala.
  Un sistema in **piedi** (es. *State Plane* americani) non viene convertito.

## Il file `.ciclo`

È un file di testo **JSON**, leggibile e confrontabile anche con git. **Non contiene la cartografia**: fa
riferimento al GeoPackage e salva soltanto il progetto. Per questo è leggero (di solito da pochi KB a qualche
centinaio di KB).

| Voce | Contenuto |
|---|---|
| `GpkgPath` | percorso del GeoPackage usato |
| `Origin` | origine locale (Est, Nord) |
| `LayerRoles`, `HiddenLayers` | ruolo di ogni livello (per nome) e livelli nascosti |
| `Edges` | le linee disegnate (bordi, interassi, contorni dei poligoni), in coordinate assolute; per ogni punto anche l'aggancio a un altro elemento (`El`, `S`) e l'eventuale curva di Bézier (`Curve`, `Hx`, `Hy`) |
| `Elements` | gli elementi: nome, tipo, modalità (`Offset` = tracciato, `Fill` = due bordi, `Polygon` = poligono), linea di riferimento, tratto (`Start`/`End`), lato, larghezza, profilo delle larghezze, variatori di sezione, strisce, stalli, altezza, gruppo |
| `Groups` | gruppi: nome, colore, visibilità |
| `Sections` | sezioni stradali: punti A e B, verso |
| `Photos` | fotoinserimenti: percorso della foto, anche relativo alla cartella del progetto |
| `Notes` | tratti a penna e note di testo sulla mappa |
| `ViewRotation`, `NextId`, `Version` | rotazione della vista, contatore degli identificativi, versione del formato |

Gli elementi sono **parametrici**: nel file non c'è il poligono finale, ma la ricetta per costruirlo (*questa linea,
questo lato, questa larghezza, questi variatori*). Alla riapertura il programma ricalcola i contorni. Per questo,
se cambia un elemento, quelli agganciati lo seguono.

**Accanto a ogni foto** del fotoinserimento ci sono altri file con lo stesso nome della foto:
`foto.fotoinserimento.json` (punti di controllo, fotocamera calcolata, deformazione), `foto.maschera.png` (ciò che
sta davanti al progetto) e `foto.senza_auto.png` (la foto ripulita dalle auto). Non stanno dentro il `.ciclo`: vanno
tenuti con la foto.

## Spostare, condividere, riaprire un progetto

Per riaprire un progetto su un altro computer servono **sia il `.ciclo` sia il `.gpkg`**. Il `.ciclo` contiene il
disegno, il GeoPackage la cartografia su cui è disegnato. Senza il GeoPackage mancherebbero gli edifici, i ruoli
dei livelli e l'origine delle coordinate. Se ci sono fotoinserimenti servono anche le foto con i loro file.

Il modo più semplice è un **pacchetto `.ciclozip`**, un unico file con tutto il progetto:

1. *File → Condividi progetto (.ciclozip)…*: la finestra mostra che cosa entra nel pacchetto e quanto pesa. Il
   progetto e il GeoPackage ci sono sempre, intero e senza ritagli. Si possono togliere i **fotoinserimenti** o
   solo le **foto senza auto**, che sono le più pesanti e si possono ricalcolare con «Rimuovi auto».
2. Il file `.ciclozip` si manda come un qualsiasi allegato: per email, con un servizio di trasferimento file, su una
   chiavetta.
3. Chi lo riceve lo apre con *File → Apri progetto…* oppure con un **doppio clic** sul file. Il programma crea
   accanto al pacchetto una cartella con il nome del progetto, ci estrae tutto e apre il progetto (se lì non si può
   scrivere, la cartella va in `Documenti\CicloCAD`). Se la cartella esiste già ne crea una nuova (*nome (2)*), senza sovrascrivere niente. Da quel momento è un progetto
   normale e si salva nella sua cartella. Per rimandarlo indietro si crea un nuovo `.ciclozip`.

Dentro, il `.ciclozip` è un normale archivio **zip**:

```
via_roma.ciclo            il progetto, con i percorsi relativi al pacchetto
via_roma.gpkg             il GeoPackage, intero
foto/                     le foto dei fotoinserimenti con i loro file
  via_1.png  via_1.fotoinserimento.json  via_1.maschera.png  via_1.senza_auto.png
info.json                 l'etichetta del pacchetto
```

`info.json` dice che il file è un pacchetto CicloCAD e di quale versione del formato. Contiene anche il nome del
progetto, la data, il sistema di riferimento, il numero di elementi e di fotoinserimenti e l'elenco dei file. Se un
giorno il formato cambierà, una versione vecchia del programma potrà avvisare che serve aggiornarlo.
Le foto con lo stesso nome che vengono da cartelle diverse vengono rinominate (*foto (2)*), con i loro file.

Altre cose da sapere:

- Il doppio clic su `.ciclozip` e `.ciclo` funziona dopo aver avviato CicloCAD almeno una volta. Su Windows
  l'associazione punta all'ultimo eseguibile avviato. Sul Mac la dichiara l'app stessa.
- Senza pacchetto si può anche copiare a mano il `.ciclo` e il `.gpkg` **nella stessa cartella**. Il GeoPackage si
  cerca prima nel percorso salvato, poi nella cartella del progetto con lo stesso nome; se non lo trova, il programma
  chiede dov'è. Le foto si cercano allo stesso modo. Si può passare da Windows a Mac e viceversa.
- Le **esportazioni** (DXF, CSV, GLB, PDF) servono per altri programmi e non si riaprono in CicloCAD.
- Si può indicare un **GeoPackage diverso**, per esempio un ritaglio più ampio o una versione aggiornata della
  cartografia, purché sia **nello stesso sistema di riferimento**. I ruoli si ritrovano dai nomi dei livelli.
- Il GeoPackage non viene mai modificato: più progetti possono usare lo stesso file.
- I modelli per la rimozione delle auto non fanno parte del progetto né del pacchetto: il programma li scarica una
  volta sola e li tiene accanto a sé.

## Annulla e ripeti

**Annulla** (Ctrl+Z, ⌘Z sul Mac) torna indietro di un'operazione: un elemento disegnato, eliminato o
modificato (larghezza, tipo, linea, variatori, strisce, stalli…), una sezione, un fotoinserimento aggiunto o
tolto, la rotazione della vista. Si possono annullare fino a 100 operazioni. **Ripeti** (Ctrl+Y o
Ctrl+Maiusc+Z) rifà quello che è stato annullato. Mentre si sta disegnando, Annulla interrompe il disegno in
corso. Si trovano anche nel menu *Modifica*. Aprendo un altro progetto la cronologia riparte; i punti del
fotoinserimento hanno il loro *Reset*.

## Salvataggio e chiusura

*Salva* (Ctrl+S) scrive nel file `.ciclo` aperto o salvato per ultimo; la prima volta chiede dove salvarlo,
proponendo la cartella *Documenti\CicloCAD\Progetti* (la stessa da cui parte *Apri progetto*).
*Salva con nome…* lo salva in un altro file. Se chiudi la finestra con modifiche non salvate, il programma
lo segnala e propone **Salva**, **Non salvare** o **Annulla** (resta nel programma).
