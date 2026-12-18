# Dove scaricare i dati del tuo comune

CicloCAD lavora meglio con il **database topografico** (DBT, DBGT, DBTR, BDTRE…) o la **carta tecnica regionale
numerica** (CTRN) del tuo comune: edifici, marciapiedi, strade e alberi rilevati in scala 1:1.000–1:5.000. Quasi tutte
le Regioni li danno gratis, di solito con licenza CC BY (va citata la fonte nelle tavole).

**Come aprirli in CicloCAD.** Scarica il file e trascinalo sulla finestra, oppure *Crea nuovo progetto* → scegli il comune → *Preferisci usare un tuo file? Caricalo*. Si aprono così come
arrivano: `.zip` (anche uno dentro l'altro), cartelle, GeoPackage, shapefile, DXF, GeoJSON, KML/KMZ, GML. Se il file è
grande, CicloCAD propone di ritagliare solo la zona del progetto.
- **DWG**: aprilo nel programma CAD e salvalo come DXF.
- **File Geodatabase (.gdb)**: aprilo in QGIS ed esportalo in GeoPackage.
- **Solo servizio WFS**: in QGIS aggiungi il servizio, scegli i livelli e salvali in GeoPackage.

Cosa cercare per un progetto di ciclabili e marciapiedi: **edifici**, **marciapiedi / aree pedonali**, **aree di
circolazione veicolare / carreggiate**, **assi stradali**, **aree verdi e alberi**, **recinzioni e muri**.

## Regioni e province autonome

| Regione | Dove si scarica | Che cosa | Formato | Sistema di riferimento |
|---|---|---|---|---|
| Abruzzo | [Geoportale Regione Abruzzo](http://geoportale.regione.abruzzo.it/Cartanet/) | Carta tecnica regionale, cataloghi tematici | da verificare sul portale | WGS84 / UTM 33 |
| Basilicata | [RSDI Basilicata](https://rsdi.regione.basilicata.it/) | DBT 1:5.000 (una classe per file: edifici, strade, aree stradali…) | shapefile in zip, WMS/WFS | ETRS89 / UTM 33N |
| Calabria | [Geoportale Regione Calabria](http://geoportale.regione.calabria.it/) | Carta tecnica e DB topografico 1:5.000 | da verificare sul portale | — |
| Campania | [SIT Regione Campania](https://sit2.regione.campania.it/) | CTRN 1:5.000 (1998, aggiornata nel 2004) | da verificare sul portale | WGS84 / UTM 33 |
| Emilia-Romagna | [Geoportale ER – download DBTR](https://geoportale.regione.emilia-romagna.it/download/download-data?type=dbtopo) | Database Topografico Regionale (DBTR), per comune o area | shapefile, DXF, KMZ, GeoPackage, GeoJSON, File Geodatabase | RDN2008 / UTM 32N |
| Friuli Venezia Giulia | [IRDAT FVG – ricerca CTRN](https://irdat.regione.fvg.it/CTRN/ricerca-cartografia/) | CTRN 1:5.000 per elemento; DBTfvg | shapefile e DXF (Gauss-Boaga Est o RDN2008/TM33), KML | RDN2008 / TM33 o Gauss-Boaga Est |
| Lazio | [Geoportale Lazio](https://geoportale.regione.lazio.it/) · [dati.lazio.it](https://dati.lazio.it/) | DBGT 2014 per classe; CTRN 1:5.000 per provincia | shapefile, DXF, DWG | vari (vedi metadati) |
| Liguria | [Geoportale Regione Liguria](https://geoportal.regione.liguria.it/) | CTR 1:5.000 / DB topografico, DB geotopografico NC5 | download dal catalogo | Gauss-Boaga Ovest / ETRF |
| Lombardia | [Geoportale Lombardia – download DBGT](https://www.geoportale.regione.lombardia.it/download-pacchetti?p_p_id=dwnpackageportlet_WAR_gptdownloadportlet&p_p_lifecycle=0&p_p_state=normal&p_p_mode=view&_dwnpackageportlet_WAR_gptdownloadportlet_metadataid=r_lombar%3A0092b7ba-c697-433b-b5f2-9f9d9b8694e3&_jsfBridgeRedirect=true) | **DBGT** per comune o provincia (clic sul comune nella mappa) | zip con shapefile / GeoPackage | RDN2008 / UTM 32N |
| Marche | [Regione Marche – Cartografia](https://www.regione.marche.it/Regione-Utile/Paesaggio-Territorio-Urbanistica/Cartografia) | CTR numerica 1:10.000 e 1:2.000, DBGT, edificato | shapefile | Gauss-Boaga Est / RDN2008 |
| Molise | Regione Molise, ufficio cartografico | CTR | non abbiamo trovato un download libero: chiedi alla Regione | — |
| Piemonte | [Geoportale Piemonte](https://www.geoportale.piemonte.it/) | **BDTRE** (edizione annuale), per comune o per classe | shapefile in zip, WMS/WFS | WGS84 / UTM 32N |
| Puglia | [SIT Puglia – cartografie](http://www.sit.puglia.it/portal/portale_cartografie_tecniche_tematiche/Download/Cartografie) | CTR 1:5.000 (2006), un riquadro alla volta | zip con 3 shapefile (punti, linee, poligoni) e DWG delle scritte | WGS84 / UTM 33N |
| Sardegna | [Sardegna Geoportale](https://www.sardegnageoportale.it/) | DBGT 10k (semplificato, uno strato per file); DBGT di dettaglio dei centri urbani | shapefile in zip, WFS | RDN2008 / UTM 32N |
| Sicilia | [SITR Regione Siciliana](https://www.sitr.regione.sicilia.it/) | CTR 1:10.000 (2012-2013) e DB topografico | da verificare sul portale | — |
| Toscana | [Geoscopio – Cartoteca](https://www502.regione.toscana.it/geoscopio/cartoteca.html) | CTR 1:2.000 (centri urbani) e 1:10.000, DB topografico | shapefile, DXF | Gauss-Boaga Ovest / RDN2008 UTM 32N |
| Trentino (PA Trento) | [Geocatalogo PAT](https://siatservices.provincia.tn.it/geonetwork/) | Carta tecnica provinciale, edificato | shapefile in zip | ETRS89 / UTM 32N |
| Alto Adige (PA Bolzano) | [Geokatalog Alto Adige](https://geonetwork1.civis.bz.it/geonetwork/) · [mappa](https://maps.civis.bz.it/) | Edifici (INSPIRE), costruzioni 1:5.000 dei comuni | WFS / download dal catalogo | ETRS89 / TM32 |
| Umbria | [UmbriaGeo – CTR vettoriale](http://www.umbriageo.regione.umbria.it/pagina/distribuzione-carta-tecnica-regionale-vettoriale-1-000) | CTR vettoriale 1:5.000 / 1:10.000; DBT Tevere e Trasimeno | shapefile, DXF | Gauss-Boaga Est / UTM 33N |
| Valle d'Aosta | [Geoportale SCT](https://geoportale.regione.vda.it/) (sezione *Download*) | CTRN, database geotopografici | download dal portale | — |
| Veneto | [IDT Veneto](https://idt2.regione.veneto.it/) | **CTRN** 1:5.000 / 1:10.000 per elemento, comune o provincia | DXF (Gauss-Boaga Ovest ed Est), shapefile (solo Ovest) | Gauss-Boaga |

Nelle righe *da verificare* il portale esiste ma non siamo riusciti a confermare formato e copertura: se lo usi, scrivici
cosa hai trovato (o apri una *issue* nel [repository](https://github.com/bugeo/ciclocad/issues)) e aggiorniamo la tabella.

## Note

- La **CTRN in DXF** (Veneto, FVG, Toscana…) usa codici numerici per i layer, diversi da Regione a Regione: CicloCAD
  apre tutti i layer, ma quelli da tenere vanno scelti a mano guardando la legenda della Regione.
- Molti comuni hanno un **DBT più recente** di quello regionale: chiedilo all'ufficio tecnico o al SIT comunale.
- I link cambiano spesso. Se uno non funziona, cerca «geoportale» e il nome della Regione.
