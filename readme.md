# GestioneFamiglia — web app (metodo beauty / tennis / cucina)

Percorso unico: **GitHub da browser → GitHub Pages → Firebase da browser**.
Niente Xcode, niente app da scaricare. Xcode solo per un futuro progetto Apple Watch dedicato.

## Riepilogo impostazioni da verificare (checklist di tranquillità)

| # | Impostazione | Dove si verifica | Valore atteso |
|---|---|---|---|
| 1 | Repo GitHub con i 4 file | github.com → repo → Code | index.html, manifest.json, icon.svg, README.md |
| 2 | Pages attivo | repo → Settings → Pages | Branch main, /(root), URL verde |
| 3 | Progetto Firebase esistente | console.firebase.google.com | progetto GestioneFamiglia |
| 4 | Database Firestore creato | console → Firestore | NON deve apparire «Crea database» |
| 5 | Regione database | console → Firestore → impostazioni | eur3 (Europa) |
| 6 | Modalità regole | console → Firestore → Regole | test mode attiva, oppure regole pubblicate (vedi sotto) |
| 7 | App Web registrata | console → Impostazioni progetto → Le tue app | icona </> presente |
| 8 | firebaseConfig completo | stessa pagina | apiKey, authDomain, projectId, appId |
| 9 | Config incollata nell'app | app → chip «Locale/Cloud» → textarea | oggetto JS, JSON o plist iOS (convertito) |
| 10 | Verifica interna | app → «Verifica impostazioni» | 9 righe verdi (o avvisi gialli spiegati) |
| 11 | Collection corrette | app → verifica riga 07 / console → Data | SpeseRicorrenti, MovimentiUnici |
| 12 | Salvataggio locale | app → verifica riga 08 | localStorage OK + conteggio voci |
| 13 | Backup CSV | app → Export | file scaricato con righe #Periodo/#Conti/#Tipi |

Se la riga 06 è rossa («permission-denied»): la modalità test scade dopo 30 giorni.
Pubblica queste regole (Firestore → Regole → Pubblica):

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}

Quando aggiungerai il login, sostituisci `if true` con `if request.auth != null`.

Se la riga 05 è rossa con «API key not valid»: la chiave proviene dal plist iOS ed è
limitata al bundle. Crea un'app Web (console → Impostazioni progetto → </>) e usa la sua apiKey.

## Perché la connessione ora si sblocca da sola

Il pannello Firebase dell'app accetta tre formati e li riconosce da solo:
1. oggetto JS della console (`const firebaseConfig = { apiKey: "…", … };`)
2. JSON puro (`{ "apiKey": "…", … }`)
3. GoogleService-Info.plist (file iOS): viene convertito automaticamente

Poi esegue 9 controlli reali (ambiente, config, rete SDK, inizializzazione, lettura,
scrittura+cancellazione, collection, localStorage, pubblicazione) e per ogni errore
mostra «Come risolvere» con il testo esatto da copiare e il link diretto alla console.
Il pulsante «⧉ Report» copia l'intero esito per assistenza.

## Setup rapido

### GitHub (5 min)
1. github.com/new → `GestioneFamiglia` → Private → Create
2. «uploading an existing file» → trascina i 4 file → Commit
3. Settings → Pages → Deploy from a branch → main → /(root) → Save
4. iPhone: Safari → URL → Condividi → Aggiungi a Home
   (Pages su repo privato richiede Pro; in alternativa repo Public: nessuna chiave nel codice)

### Firebase (10 min)
1. console.firebase.google.com → Aggiungi progetto → GestioneFamiglia (Analytics off)
2. Firestore → Crea database → Modalità di test → eur3 → Attiva
3. Impostazioni progetto → Le tue app → </> → registra → copia firebaseConfig
4. App → chip in alto → incolla → «⚡ Verifica e connetti»
5. «⬆ Pubblica locali» per portare sul cloud i dati del dispositivo
6. Console → Firestore → Data: vedi SpeseRicorrenti e MovimentiUnici

### Lavoro quotidiano
- Codice: matita su github.com → Commit → Pages si aggiorna
- Dati: vivono su Firebase + copia locale + Export CSV: riscrivere il codice non li tocca

## Garanzia dati
- Salvataggio locale automatico a ogni modifica
- Sync in tempo reale quando connesso; fallback locale se un controllo fallisce
- Annulla (⌘/Ctrl+Z o toast) dopo ogni eliminazione/import
- Import robusto: virgolette Excel, `;` o `,`, date gg/mm/aaaa · gg/mm/aa · aaaa-mm-gg
- Elimina ricorrente: scelta esplicita «Solo questa scadenza» / «Tutte le ricorrenze»
- Date come testo AAAA-MM-GG: nessun problema di Timestamp

## Funzioni incluse
Mese/anno + Oggi · filtri live con suggerimenti · viste salvate · ordinamento · densità ·
tema giorno/notte · totali 4 conti · andamento 6 mesi · colonne drag-reorder · selezione
multipla + bulk export/elimina · dettaglio (doppio click / tap) · nuovo/modifica ·
inserimento multiplo · mensile/trimestrale/annuale/una tantum · giorno 31 = ultimo del mese ·
trasferimenti →/← con persona · export CSV configurabile (NumeroMovimenti, Totale, righe #) ·
Template ed Esempio · tooltip su tutti i comandi · scrollbar in palette · layout Mac/iPhone/iPad ·
pannello Firebase con verifica impostazioni in 9 passi e correzioni copy-paste.
