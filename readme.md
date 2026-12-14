 # GestioneFamiglia — web app (metodo beauty / tennis / cucina)

Percorso unico: **GitHub da browser → GitHub Pages → Firebase da browser**.
Niente Xcode, niente app da scaricare. Xcode solo per un futuro progetto Apple Watch dedicato.

## Aggiornamento che risolve «non riesco a connettermi»

Il vecchio pannello accettava solo JSON puro: incollando `const firebaseConfig = { … };`
 compariva «Unexpected token 'c' … is not valid JSON».
Questo index.html accetta invece **tre formati** e li riconosce da solo:
1. oggetto JS della console (`const firebaseConfig = { apiKey: "…", … };`) ← il tuo caso
2. JSON puro (`{ "apiKey": "…", … }`)
3. GoogleService-Info.plist (file iOS): convertito automaticamente

In più la configurazione del progetto **gestionefamiglia-37740** è già inclusa nel file:
all'apertura l'app verifica e connette da sola. Il pulsante «↺ Config progetto» la reinserisce.

### Sostituisci il file su GitHub (2 minuti, solo browser)
1. Repo → `index.html` → icona matita
2. Seleziona tutto il vecchio contenuto e cancellalo
3. Incolla il nuovo `index.html` completo → **Commit changes**
4. Ricarica l'URL Pages con Ctrl/Cmd+Shift+R (forza il refresh della cache)
5. Il chip in alto deve diventare **Cloud ✓**; se resta **Cloud ⚠** apri il pannello:
   le righe rosse mostrano «Come risolvere» con testo da copiare e link diretto.

## Riepilogo impostazioni da verificare (checklist di tranquillità)

| # | Impostazione | Dove si verifica | Valore atteso |
|---|---|---|---|
| 1 | Repo con i 4 file aggiornati | github.com → repo → Code | index.html nuovo, manifest.json, icon.svg, README.md |
| 2 | Pages attivo | repo → Settings → Pages | Branch main, /(root), URL verde |
| 3 | Progetto Firebase | console.firebase.google.com | gestionefamiglia-37740 |
| 4 | Database Firestore creato | console → Firestore | NON deve apparire «Crea database» |
| 5 | Regione | Firestore → impostazioni | eur3 (Europa) |
| 6 | Regole | Firestore → Regole | test mode attiva o regole pubblicate (sotto) |
| 7 | App Web registrata | Impostazioni progetto → Le tue app | icona </> presente |
| 8 | firebaseConfig | stessa pagina | coincide con quella inclusa nell'app |
| 9 | Verifica interna | app → pannello Firebase | 9 righe verdi (o avvisi gialli spiegati) |
| 10 | Collection | verifica riga 07 / console → Data | SpeseRicorrenti, MovimentiUnici |
| 11 | Salvataggio locale | verifica riga 08 | localStorage OK + conteggio voci |
| 12 | Backup | app → Export | CSV con righe #Periodo/#Conti/#Tipi |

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

Con login futuro: sostituisci `if true` con `if request.auth != null`.

Se la riga 05 è rossa con «API key not valid»: chiave limitata (tipico iOS).
Crea un'app Web (Impostazioni progetto → </>) e usa la sua apiKey, oppure rimuovi
le restrizioni in Google Cloud → Credenziali.

## Setup da zero (se riparti)

### GitHub (5 min)
1. github.com/new → `GestioneFamiglia` → Private → Create
2. «uploading an existing file» → trascina i 4 file → Commit
3. Settings → Pages → Deploy from a branch → main → /(root) → Save
4. iPhone: Safari → URL → Condividi → Aggiungi a Home
   (Pages su repo privato richiede Pro; in alternativa repo Public: nessuna chiave segreta nel codice)

### Firebase (10 min)
1. console.firebase.google.com → progetto gestionefamiglia-37740
2. Firestore → Crea database → Modalità di test → eur3 → Attiva
3. Impostazioni progetto → Le tue app → </> → registra → copia firebaseConfig
4. App → chip in alto → incolla (qualsiasi formato) → «⚡ Verifica e connetti»
5. «⬆ Pubblica locali» per portare sul cloud i dati del dispositivo
6. Console → Firestore → Data: SpeseRicorrenti e MovimentiUnici

### Lavoro quotidiano
- Codice: matita su github.com → Commit → Pages si aggiorna
- Dati: Firebase + copia locale + Export CSV: riscrivere il codice non li tocca

## Garanzia dati
- Salvataggio locale automatico a ogni modifica
- Sync in tempo reale quando connesso; fallback locale se un controllo fallisce
- Annulla (⌘/Ctrl+Z o toast) dopo ogni eliminazione/import
- Import robusto: virgolette Excel, `;` o `,`, date gg/mm/aaaa · gg/mm/aa · aaaa-mm-gg
- Elimina ricorrente: «Solo questa scadenza» / «Tutte le ricorrenze»
- Date come testo AAAA-MM-GG: nessun problema di Timestamp

## Funzioni incluse
Mese/anno + Oggi · filtri live con suggerimenti · viste salvate · ordinamento · densità ·
tema giorno/notte · totali 4 conti · andamento 6 mesi · colonne drag-reorder · selezione
multipla + bulk export/elimina · dettaglio (doppio click / tap) · nuovo/modifica ·
inserimento multiplo · mensile/trimestrale/annuale/una tantum · giorno 31 = ultimo del mese ·
trasferimenti →/← con persona · export CSV configurabile (NumeroMovimenti, Totale, righe #) ·
Template ed Esempio · tooltip su tutti i comandi · scrollbar in palette · layout Mac/iPhone/iPad ·
pannello Firebase con parser multi-formato, verifica in 9 passi e correzioni copy-paste.
