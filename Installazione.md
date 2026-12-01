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
  Poi si apre con un normale doppio clic. I modelli per la rimozione delle auto si scaricano da soli la prima
  volta che si usa «Rimuovi auto».
- **Da sorgente** (Windows, macOS, Linux): installa .NET 10 SDK, poi nella cartella `src` del repository
  esegui `dotnet run -c Release`. Con **Visual Studio 2026** (Visual Studio 2022 non supporta .NET 10; carico di lavoro
  *Sviluppo di applicazioni desktop .NET*) apri `src/CicloDraft.sln` e premi F5; con Rider o VS Code basta aprire la
  stessa soluzione o la cartella.
- Per far provare il programma a qualcuno basta l'exe (o lo zip per Mac); per passargli un progetto vedi
  [[Come funziona: dati e file|Come-funziona]] (servono il `.ciclo` e il `.gpkg`).
- Per provare subito ci sono due GeoPackage in `samples`:
  - `esempio_via.gpkg`: via dritta di 200 m con edifici sui due lati (EPSG:3003);
  - `esempio_curve.gpkg`: via di circa 265 m con curve leggere, un restringimento graduale
    (da circa 16 a 11,6 m tra le facciate, intorno a 130 m), un edificio avanzato di 2,2 m sul lato
    destro (circa 200 m), piccole rientranze e sporgenze delle facciate e vicoli laterali (EPSG:6707).
