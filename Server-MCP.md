CicloDraft include un server [MCP](https://modelcontextprotocol.io) (Model Context Protocol): un assistente
AI come Claude lavora **sul progetto aperto nella finestra del programma**, come in Fusion 360. Legge elementi
e misure, li modifica, ne disegna di nuovi ed esporta DXF, CSV e 3D; ogni modifica compare subito sulla mappa
e si annulla con Ctrl+Z come le altre.

**Collegare Claude Desktop (un clic).** Menu **Assistente AI → Collega a Claude Desktop…**, poi chiudi del tutto
Claude Desktop (anche dall'icona vicino all'orologio) e riaprilo. Se sposti o rinomini CicloDraft, ripeti il
passaggio. Il programma deve essere aperto mentre usi l'assistente; se è chiuso, l'assistente riceve un
messaggio che chiede di aprirlo.

**Menu Assistente AI**

| Voce | Cosa fa |
|---|---|
| Server MCP attivo | acceso di default; spento, nessun assistente può toccare il progetto |
| Collega a Claude Desktop… | aggiunge CicloDraft a `claude_desktop_config.json` (la versione precedente resta in `.bak`) |
| Copia indirizzo del server | copia `http://127.0.0.1:47821/mcp`, per gli assistenti che si collegano via HTTP |
| Come collegare altri assistenti… | apre questa pagina |

**Altri assistenti.** Quelli che supportano il trasporto *Streamable HTTP* (Claude Code, Cursor, VS Code…)
si collegano direttamente all'indirizzo copiato, per esempio:

```
claude mcp add --transport http ciclodraft http://127.0.0.1:47821/mcp
```

Quelli che avviano un programma (stdio) usano `CicloDraft.exe --mcp` (su Mac
`CicloDraft.app/Contents/MacOS/CicloDraft --mcp`): è un ponte che inoltra tutto alla finestra aperta.

**Come funziona.** Quando il programma è aperto ascolta su `127.0.0.1` (porta 47821, o la prima libera dopo)
e scrive porta e numero di processo in `mcp.json`, nella cartella delle impostazioni (`%APPDATA%\CicloDraft`).
Accetta solo connessioni dal computer stesso e rifiuta le richieste di pagine web di altri siti. Ogni richiesta
viene eseguita sulla finestra: Annulla e l'avviso delle modifiche non salvate funzionano come sempre.
L'assistente non apre un altro file se ci sono modifiche non salvate.

**Senza finestra.** `CicloDraft.exe --mcp-solo` è il vecchio server a sé stante: non apre finestre e lavora
sui file `.ciclo` (si salvano con `salva_progetto`; se il progetto è aperto nel programma, questo lo ricarica).

**Strumenti**

| Strumento | Cosa fa |
|---|---|
| `apri_progetto` | apre un `.ciclo` (con il suo GeoPackage) e ne restituisce il riepilogo |
| `apri_geopackage` | inizia un progetto vuoto su un GeoPackage |
| `elenco_livelli` | livelli con geometria, numero di elementi, ruolo e visibilità |
| `elenco_elementi` | elementi con tipo, gruppo, modalità, larghezza, estensione, superficie e larghezze |
| `dettaglio_elemento` | tutto di un elemento: linea, misure, variatori, strisce, stalli |
| `totali` | superfici e lunghezze per tipo |
| `disegna_elemento` | nuovo elemento da punti [E, N]: dal bordo, dall'interasse o come poligono |
| `modifica_elemento` | nome, tipo, larghezza, lato, inizio e fine, senso unico, strisce di mezzeria, stalli del parcheggio |
| `aggiungi_variatore` / `elimina_variatore` | variatori di sezione (progressive in metri lungo la linea) |
| `affianca_elemento` | nuovo elemento a destra o a sinistra, lungo come quello indicato |
| `elimina_elemento` | elimina un elemento |
| `aggiungi_segnaletica` / `elenco_segnaletica` / `elimina_segnaletica` | stop, frecce e strisce pedonali sulla strada sotto un punto (stop e frecce nel verso di marcia) |
| `elenco_gruppi` | i gruppi con colore, visibilità, gruppo corrente, elementi, posti auto e superfici per tipo; gli elementi senza gruppo |
| `crea_gruppo` | nuovo gruppo (con nome ed elementi, facoltativi), che diventa il gruppo corrente |
| `modifica_gruppo` | rinomina, sposta nell'elenco, mostra o nasconde, rende corrente o mostra solo quel gruppo |
| `assegna_gruppo` | sposta elementi in un gruppo (0 = nessun gruppo) |
| `nuova_versione_gruppo` | copia il gruppo in «Nome – versione N» e nasconde l'originale |
| `elimina_gruppo` | elimina il gruppo; gli elementi restano, senza gruppo |
| `salva_progetto` | salva il `.ciclo` (stesso file o un altro) |
| `condividi_progetto` / `apri_cicloz` | crea un pacchetto `.ciclozip` (progetto, GeoPackage, fotoinserimenti) o ne estrae e apre uno |
| `progetti_recenti` | i progetti aperti di recente nel programma (per trovare quello su cui lavori) |
| `elenco_note` | i tratti disegnati con la penna e le note di testo: colore, punti, lunghezza, testo, elementi vicini |
| `disegna_lungo_nota` | nuovo elemento usando un tratto come linea (bordo, interasse o poligono) |
| `aggiungi_nota` / `elimina_nota` | scrive o toglie una nota sulla mappa |
| `esporta_dxf` / `esporta_csv` / `esporta_3d` | esportazioni, come dal menu Esporta |

Le coordinate sono in metri nel sistema di riferimento del GeoPackage. Le modifiche si vedono subito nel
programma; il file si salva con Ctrl+S o con `salva_progetto`.

**Disegnare e chiedere all'assistente.** Il modo più comodo di lavorare insieme a un assistente:

1. nel programma disegna con la **penna** la linea lungo cui vuoi l'intervento (es. in rosso lungo la via) e,
   se vuoi, scrivi una nota con il **testo**;
2. nella chat scrivi cosa vuoi, per esempio: «nel mio progetto CicloDraft, lungo la linea rossa voglio una
   ciclabile bidirezionale da 2,50 m con un'aiuola da 1 m verso la carreggiata»;
3. l'assistente legge i disegni (`elenco_note`) e crea gli elementi
   (`disegna_lungo_nota`, `affianca_elemento`, `modifica_elemento`…);
4. gli elementi nuovi compaiono subito sulla mappa e si modificano (o si annullano) come gli altri.
