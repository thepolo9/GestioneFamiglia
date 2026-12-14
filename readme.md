# GestioneFamiglia — web app (metodo beauty / tennis / cucina)

Un solo percorso, già deciso da te: **GitHub da browser → GitHub Pages → Firebase da browser**.
Niente Xcode, niente app da scaricare, niente doppio lavoro.
Xcode tornerà solo se un progetto richiederà un'app Apple Watch dedicata.

## Le due strade a confronto (perché non devi più scegliere)

| | Strada Xcode/Swift (abbandonata) | Strada web (questa) |
|---|---|---|
| Dove giri | Solo Mac con Xcode installato | Qualsiasi browser: Mac, iPhone, iPad |
| Pubblicazione | Compilazione + firma + TestFlight | URL GitHub Pages, immediato |
| Modifiche | Riscrivi file, ricompili, rischi regressioni | Matita su github.com → commit → online |
| Dati | Nel codice/sandbox: persi se il file viene riscritto | Firebase + copia locale + export CSV |
| iPhone/iPad | Serve build separata | Stesso URL, layout adattivo, Aggiungi a Home |
| Apple Watch | Possibile | Non possibile (unica eccezione futura) |

Con questa strada la scelta non esiste più: il codice sta su GitHub, i dati su Firebase,
e una copia locale vive nel dispositivo. Riscrivere il codice non tocca i dati.

---

## 1) GitHub — repo e upload (5 min, solo browser)

1. https://github.com/new → name `GestioneFamiglia` → **Private** → niente README/.gitignore/license → **Create repository**
2. Pagina del repo vuoto → **"uploading an existing file"**
3. Trascina dal Finder: `index.html`, `manifest.json`, `icon.svg`, `README.md`
4. Messaggio `primo upload` → **Commit changes**

### Pubblicazione (GitHub Pages)
1. Repo → **Settings → Pages**
2. Source **Deploy from a branch**, branch **main**, cartella **/(root)** → **Save**
3. URL: `https://TUOUTENTE.github.io/GestioneFamiglia/`
   (Pages su repo privato richiede GitHub Pro; in alternativa repo Public:
   il codice non contiene chiavi, la config Firebase si incolla solo nell'app)
4. iPhone: Safari → Condividi → **Aggiungi a Home**

### Lavoro quotidiano
- Modifica: repo → `index.html` → matita → **Commit changes** (Pages si aggiorna da solo)
- Backup dati: pulsante **Export** nell'app (CSV completo)

## 2) Firebase — database (10 min, solo browser)

1. https://console.firebase.google.com → **Aggiungi progetto** → `GestioneFamiglia` (Analytics off)
2. Menu → **Firestore** → **Crea database** → **Modalità di test** → regione **eur3 (Europa)** → Attiva
3. **Impostazioni progetto → Le tue app → icona </> (Web)** → nickname `GestioneFamiglia` → Registra
4. Copia l'oggetto `firebaseConfig`
5. Nell'app: pulsante **Locale** in alto → pannello Cloud → incolla la config in JSON → **Connetti**
6. **⬆ Pubblica locali** per portare sul cloud i dati già presenti nel dispositivo
7. Verifica: Firestore → **Data** → collection `SpeseRicorrenti` e `MovimentiUnici`

Esempio di config da incollare (valori tuoi):
{
  "apiKey": "AIza…",
  "authDomain": "gestionefamiglia-xxxx.firebaseapp.com",
  "projectId": "gestionefamiglia-xxxx",
  "appId": "1:1234567890:web:abcdef"
}

Regole quando esci dalla modalità test (Firestore → Regole):
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}

## 3) Garanzia dati

- Salvataggio locale automatico a ogni modifica (localStorage)
- Con Firebase connesso: sync in tempo reale sulle due collection
- **Annulla** (⌘/Ctrl+Z o pulsante nel toast) dopo ogni eliminazione/import
- Export CSV = backup; Import con rilevamento duplicati e parser robusto
  (virgolette Excel, separatore `;` o `,`, date `gg/mm/aaaa`, `gg/mm/aa`, `aaaa-mm-gg`)
- Date salvate come testo `AAAA-MM-GG`: nessun problema di Timestamp/decodifica
- Elimina ricorrente → scelta esplicita: **Solo questa scadenza** / **Tutte le ricorrenze**
- Aprendo `index.html` con doppio clic (offline) l'app funziona in modalità Locale

## 4) Funzioni incluse

Mese/anno + Oggi · filtri live (ricerca con suggerimenti, tipo, conto, periodo con anno e date dedicate) ·
Reset · viste salvate · ordinamento · densità · tema giorno/notte · totali 4 conti · andamento 6 mesi ·
colonne riordinabili con drag · selezione multipla + azioni bulk (export/elimina) · dettaglio (doppio click / tap) ·
nuovo/modifica · inserimento multiplo · frequenze mensile/trimestrale/annuale/una tantum ·
giorno 31 = ultimo del mese · trasferimenti →/← con persona · export CSV configurabile
(righe #Periodo/#Conti/#Tipi/#Generato, colonne NumeroMovimenti e Totale) · Template ed Esempio scaricabili ·
tooltip su tutti i comandi · scrollbar in palette · layout adattivo Mac/iPhone/iPad.
