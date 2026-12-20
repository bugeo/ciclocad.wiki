## Compilare

Serve il [.NET 10 SDK](https://dotnet.microsoft.com/download).

```
git clone https://github.com/bugeo/ciclocad
cd ciclocad/src
dotnet run -c Release
```

Con Visual Studio 2026 apri `src/CicloCAD.sln` e premi F5.

Struttura del repository: `src/` il programma (codice, temi, esempi in `src/samples`, script per il Mac in
`src/packaging`) e la soluzione `src/CicloCAD.sln`, `docs/` il sito web pubblicato con GitHub Pages.
I comandi qui sotto si lanciano dalla cartella `src`.

Eseguibile Windows in un solo file (dalla cartella `src`):

```
dotnet publish -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -o pub
```

App per Mac (`osx-arm64` per Apple Silicon, `osx-x64` per Intel):

```
dotnet publish -c Release -r osx-arm64 --self-contained -o pub
python3 packaging/make_mac_app.py pub CicloCAD-mac.zip
```

I modelli per la rimozione delle auto (circa 335 MB) non sono nel repository: stanno nella release `modelli-v1` e il programma li
scarica la prima volta che servono (`IO/ModelDownloader.cs`, con le impronte SHA-256 dei quattro file). Per pubblicarli o
aggiornarli c'è `script/pubblica_modelli.bat`. Con la variabile `CICLOCAD_MODELLI_URL` si può usare un altro indirizzo.

## Compilazione automatica

Su GitHub la compilazione è automatica (`.github/workflows/compila.yml`):

- a ogni push che cambia `src/` GitHub esegue la prova automatica e compila `CicloCAD.exe` e le due app per Mac;
  i file si scaricano dalla scheda **Actions**, nella compilazione, sotto *Artifacts* (per 30 giorni);
- con un tag `v1.2.3` (script `pubblica_versione`) crea anche la release **CicloCAD 1.2.3** con i tre file, che
  diventa l'ultima versione: è quella del pulsante *Scarica* del sito.

## Note e prove automatiche

- Usa un GeoPackage in coordinate proiettate in metri (es. EPSG:6707, 7791, 32632, 3003).
  Se il file è in gradi (EPSG:4326) viene proiettato in metri locali e il DXF non è georiferito.
- Ritaglio da riga di comando (prova): `CicloCAD --clip-test uscita.gpkg dbgt.gpkg zona.shp`
  (usa l'estensione dello shapefile come area).
- Prove automatiche senza interfaccia: `CicloCAD --selftest [risultati.txt]` disegna tracciati (un bordo con le tre
  frecce, interasse con vertebre e curve, calamita, affiancati, due bordi), poligoni (chiusura, unione, calamita), salva e
  riapre, taglia ed esporta il DXF, e scrive una riga di misure per passo. Confrontando il file prima e dopo una modifica
  al codice si vede subito se qualcosa è cambiato.
- Versione per Mac da sorgente: `dotnet publish -c Release -r osx-arm64 --self-contained true -o pub`
  (oppure `osx-x64`), poi `python3 packaging/make_mac_app.py pub CicloCAD-mac.zip` crea l'app.
- `samples/make_sample_gpkg.py` e `samples/make_sample_curve.py` rigenerano i GeoPackage di esempio
  (Python 3, solo libreria standard). Puoi cambiare curve, larghezze ed edifici modificando i valori
  in testa allo script.

## Struttura del codice

Nel repository il codice sta nella cartella `src` e il sito web nella cartella `docs`; i percorsi qui sotto sono dentro `src`.

| Cartella | Contenuto |
|---|---|
| `Geometry/Geo.cs` | polilinee: progressive, tratti, proiezione, offset a larghezza variabile, pulizia cappi |
| `Model/Project.cs` | bordi, elementi parametrici, rigenerazione, misure |
| `Model/Editor.cs` | logica di interazione (tracciamento, aggancio, scelta tratto, modifica) |
| `Controls/MapCanvas.cs` | vista planimetrica e mouse |
| `Controls/View3D.cs` | vista 3D della mappa (edifici che si nascondono davanti al progetto) |
| `Controls/View3DUsers.cs` | persone e veicoli nella vista 3D |
| `Model/CrossSection.cs`, `Controls/SectionView.cs` | sezioni stradali: calcolo e disegno (figure in scala) |
| `Model/EditorAreas.cs` | scelta di aree ed elementi, *Crea elemento*, *Seleziona poligoni esistenti* |
| `Model/EditorConvert.cs` | *Trasforma in*: un bordo, due bordi, interasse |
| `Model/EditorGroups.cs` | gruppi e versioni |
| `Model/RoadMarking.cs`, `Model/EditorMarkings.cs` | segnaletica orizzontale (stop, frecce, strisce pedonali), inverti inizio e fine, senso unico |
| `Model/Driveway.cs`, `Model/EditorDriveways.cs` | passi carrai e area di manovra |
| `Model/Maneuver.cs`, `Model/EditorManeuvers.cs` | manovra di un mezzo lungo un tracciato |
| `IO/Wgs84.cs` | conversione in latitudine e longitudine (Street View) |
| `IO/BlenderExport.cs` | esportazione per Blender (GLB, PLY, script che prepara la scena per Cycles) |
| `BlenderRenderWindow.axaml(.cs)` | render con il Blender installato, in background, con l'immagine nella finestra |
| `IO/PhotoReal.cs`, `PhotoRealWindow.axaml` | immagine fotorealistica della vista 3D (BVH, path tracing, filtro à-trous) |
| `Model/EditorHide.cs` | oggetti dei livelli nascosti uno a uno |
| `Model/EditorPoints.cs` | albero e rotatoria: posa con un clic, maniglie del centro e dei raggi |
| `Model/Junction.cs`, `Model/EditorJunction.cs` | intersezione: testate delle corsie, raccordi curvi, scelta con i clic |
| `Model/EditorCut.cs` | cutter: taglio di un elemento in due con una linea |
| `IO/VrScene.cs`, `IO/VrServer.cs`, `VrWindow.axaml`, `Assets/vr.html` | visore VR: scena per materiale, server https sulla rete locale, finestra, pagina WebXR (WebGL2, senza librerie) |
| `IO/McpServer.cs`, `McpHost.cs`, `IO/McpBridge.cs`, `MainWindowMcp.cs`, `IO/ClaudeDesktopConfig.cs` | server MCP per gli assistenti AI |
| `IO/` | lettura GeoPackage, scrittura DXF/CSV, file di progetto |
| `IO/SourceData.cs`, `IO/ShpReader.cs` | lettura di file grandi (indice spaziale del GeoPackage) e shapefile |
| `IO/GpkgClipper.cs` | ritaglio e scrittura del GeoPackage ridotto |
| `IO/ProjectPackage.cs`, `SharePackageWindow.axaml`, `FileAssociations.cs` | pacchetto `.ciclozip` (creazione ed estrazione), finestra «Condividi progetto», doppio clic sui file su Windows |
| `ClipView.axaml`, `Controls/ClipCanvas.cs`, `IO/DbgtNames.cs` | ritaglio, dentro la finestra principale (nomi leggibili delle classi DBGT) |
| `MainWindowComuni.cs`, `IO/ComuniCatalog.cs` | nuovo progetto: scelta del comune, file pronti da scaricare (`comuni.csv` di *ciclocad-dati*) |
| `Controls/WebBase.cs`, `IO/WebTiles.cs`, `MainWindowOrtho.cs`, `MainWindowWms.cs`, `IO/WmsCatalog.cs` | mappe di sfondo da internet: OSM, ortofoto e servizi WMS tematici (catalogo delle Regioni) |
| `IO/Export3D.cs`, `IO/Textures.cs`, `Export3DWindow.axaml` | esportazione 3D in glTF/GLB, texture generate, finestra |
| `IO/PhotoMatch.cs`, `IO/PhotoRender.cs`, `PhotoView.axaml`, `Controls/PhotoCanvas.cs`, `Controls/PickMapCanvas.cs` | fotoinserimento: calcolo della fotocamera, disegno sulla foto, finestra |
| `IO/CarRemoval.cs` | rimozione delle auto: rilevamento (YOLOX), sagome (SAM), appoggio a terra e confronto con il progetto, ricostruzione (LaMa) con ONNX Runtime |
| `IO/ModelDownloader.cs`, `ModelDownloadWindow.axaml` | download dei modelli per «Rimuovi auto» la prima volta che servono |
| `MainWindow.axaml` | interfaccia |
| `MainWindowPdf.cs`, `ExportPdfWindow.axaml` | esportazione PDF (planimetrie dei gruppi, sezioni, fotoinserimenti) |
