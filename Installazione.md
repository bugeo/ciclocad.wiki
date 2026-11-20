Come avviare CicloDraft su Windows, su Mac o dal codice sorgente.

- **Windows**: apri `CicloDraft.exe` (non serve installare nulla).
- **Mac**: scarica `CicloDraft-mac-AppleSilicon.zip` (Mac con chip M1/M2/M3/M4) oppure
  `CicloDraft-mac-Intel.zip` (Mac con processore Intel; lo dice  → *Informazioni su questo Mac*),
  fai doppio clic sullo zip e sposta `CicloDraft.app` dove preferisci (es. *Applicazioni*).
  L'app non è firmata da uno sviluppatore registrato Apple, quindi **la prima volta** apri il
  Terminale e scrivi queste due righe (trascina `CicloDraft.app` nella finestra del Terminale al
  posto del percorso):
  ```
  xattr -cr /Applications/CicloDraft.app
  codesign --force --deep --sign - /Applications/CicloDraft.app
  ```
  Poi si apre con un normale doppio clic. Per la rimozione delle auto copia la cartella `modelli`
  accanto a `CicloDraft.app` (nella stessa cartella).
- **Da sorgente** (Windows, macOS, Linux): installa .NET 8 SDK, poi nella cartella `CicloDraft`
  esegui `dotnet run -c Release`.
- Per provare subito ci sono due GeoPackage in `samples`:
  - `esempio_via.gpkg`: via dritta di 200 m con edifici sui due lati (EPSG:3003);
  - `esempio_curve.gpkg`: via di circa 265 m con curve leggere, un restringimento graduale
    (da circa 16 a 11,6 m tra le facciate, intorno a 130 m), un edificio avanzato di 2,2 m sul lato
    destro (circa 200 m), piccole rientranze e sporgenze delle facciate e vicoli laterali (EPSG:6707).
