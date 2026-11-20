## Compilare

Serve il [.NET 8 SDK](https://dotnet.microsoft.com/download).

```
git clone https://github.com/bugeo/ciclodraft
cd ciclodraft
dotnet run -c Release
```

Eseguibile Windows in un solo file:

```
dotnet publish -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -o pub
```

App per Mac (`osx-arm64` per Apple Silicon, `osx-x64` per Intel):

```
dotnet publish -c Release -r osx-arm64 --self-contained -o pub
python3 packaging/make_mac_app.py pub CicloDraft-mac.zip
```

La cartella `modelli` (rimozione delle auto nel fotoinserimento, circa 350 MB) non è nel repository: va copiata accanto all'eseguibile.

## Note e prove automatiche

- Usa un GeoPackage in coordinate proiettate in metri (es. EPSG:6707, 7791, 32632, 3003).
  Se il file è in gradi (EPSG:4326) viene proiettato in metri locali e il DXF non è georiferito.
- Ritaglio da riga di comando (prova): `CicloDraft --clip-test uscita.gpkg dbgt.gpkg zona.shp`
  (usa l'estensione dello shapefile come area).
- Prova automatica senza interfaccia:
  `CicloDraft --selftest samples/esempio_via.gpkg cartella_output` (crea un DXF, un CSV e un progetto).
- Versione per Mac da sorgente: `dotnet publish -c Release -r osx-arm64 --self-contained true -o pub`
  (oppure `osx-x64`), poi `python3 packaging/make_mac_app.py pub CicloDraft-mac.zip` crea l'app.
- `samples/make_sample_gpkg.py` e `samples/make_sample_curve.py` rigenerano i GeoPackage di esempio
  (Python 3, solo libreria standard). Puoi cambiare curve, larghezze ed edifici modificando i valori
  in testa allo script.

## Struttura del codice

| Cartella | Contenuto |
|---|---|
| `Geometry/Geo.cs` | polilinee: progressive, tratti, proiezione, offset a larghezza variabile, pulizia cappi |
| `Model/Project.cs` | bordi, elementi parametrici, rigenerazione, misure |
| `Model/Editor.cs` | logica di interazione (tracciamento, aggancio, scelta tratto, modifica) |
| `Controls/MapCanvas.cs` | vista planimetrica e mouse |
| `IO/` | lettura GeoPackage, scrittura DXF/CSV, file di progetto |
| `IO/SourceData.cs`, `IO/ShpReader.cs` | lettura di file grandi (indice spaziale del GeoPackage) e shapefile |
| `IO/GpkgClipper.cs` | ritaglio e scrittura del GeoPackage ridotto |
| `ClipWindow.axaml`, `Controls/ClipCanvas.cs` | finestra *Ritaglia dati* |
| `IO/Export3D.cs`, `IO/Textures.cs`, `Export3DWindow.axaml` | esportazione 3D in glTF/GLB, texture generate, finestra |
| `IO/PhotoMatch.cs`, `IO/PhotoRender.cs`, `PhotoWindow.axaml`, `Controls/PhotoCanvas.cs`, `Controls/PickMapCanvas.cs` | fotoinserimento: calcolo della fotocamera, disegno sulla foto, finestra |
| `IO/CarRemoval.cs` | rimozione delle auto: rilevamento (YOLOX), sagome (SAM), appoggio a terra e confronto con il progetto, ricostruzione (LaMa) con ONNX Runtime |
| `MainWindow.axaml` | interfaccia |
