 # GestioneFamiglia — web app (GitHub browser → Pages → Firebase)

Niente Xcode, niente app da scaricare. Xcode solo per un futuro progetto Apple Watch dedicato.

## Novità di questa versione

1. **Importo 0 consentito per le ricorrenti** + **riga gialla «da aggiornare»**:
   - in creazione/modifica, nel dettaglio del mese e negli importi variabili puoi salvare 0;
   - la singola scadenza con importo effettivo 0 ha sfondo giallo ed etichetta «da aggiornare»;
   - quando imposti l'importo reale del mese, il giallo sparisce solo per quel mese;
   - pulsante in alto **⚠ Da aggiornare (N)**: mostra solo le scadenze in attesa; ri-premilo per tornare a tutte.
2. **Dettaglio senza storico**: nel dettaglio resta solo «Importo di <mese>» con Salva / Usa importo base. Niente elenco degli importi personalizzati salvati.
3. **Multiplo rimosso** dalla barra in alto. Inserimenti di gruppo restano via Import CSV e Ripristina reali.
4. **Pannello Analisi sotto le colonne e spostabile a piacere**:
   - posizione di partenza: sotto le colonne;
   - trascinalo dalla intestazione dove vuoi (posizione ricordata al ricaricamento);
   - doppio clic sull'intestazione o «⤓ Aggancia» lo riporta sotto; «↔ Libera» lo sgancia;
   - «−» lo comprime alla sola intestazione; su iPhone/iPad resta agganciato in fondo.
5. **Campi personalizzati per l'analisi** (Analisi → ⚙ Campi):
   - tipi: testo, numero, elenco (opzioni separate da virgola), data, sì/no;
   - predefiniti: Categoria, Metodo, Fonte/Negozio;
   - compaiono in inserimento/modifica e nel dettaglio; valori salvati per ogni voce;
   - l'analisi raggruppa per Conto / Mese / Tipo / qualunque tuo campo, con metriche
     Saldo, Uscite, Entrate, N. movimenti, Media per movimento, barre colorate e filtro per valore;
   - i campi entrano nell'export CSV come colonne extra e vengono ricreati all'import se mancanti.
6. **Auth già funzionante**: pannello 🔓 Privacy con login, blocco opzionale dell'app e regole solo-mio-UID.

## Uso quotidiano

- Carta di Credito: creala una volta con importo base 0 → ogni mese doppio clic sulla scadenza del 15,
  scrivi l'importo reale e «Salva importo mese». Il giallo sparisce per quel mese.
- Dettaglio: doppio clic sulla voce (la casellina serve solo alla selezione). Su iPhone/iPad un tap.
- Elimina ricorrente: «Solo questa scadenza» / «Tutte le ricorrenze».
- Filtri, viste salvate, ordinamento, densità, tema giorno/notte, colonne trascinabili, selezione multipla.
- Import/Export CSV con righe #Periodo/#Conti/#Tipi/#Generato e colonne
  NumeroMovimenti / Totale / ImportiMensili / campi extra. Parser tollerante
  (virgolette Excel, `;` o `,`, date gg/mm/aaaa · gg/mm/aa · aaaa-mm-gg).
- «Stato dati»: pubblica locale→cloud, scarica cloud→locale, sincronizza coda, rimuovi demo, backup (ultimi 5).
- «Ripristina reali»: Mutuo, Telefono, Stipendio, Giroconto, Assegno Unico, Carta di Credito (salta duplicati).

## Protezione dei dati (riepilogo)

1. Console → Authentication → Sign-in method → Email/Password → Attiva → Salva.
2. Authentication → Settings → Authorized domains → aggiungi `TUOUTENTE.github.io`.
3. App → 🔓 Privacy → Crea account → Accedi.
4. «Copia regole solo-mio-UID» → Firestore → Regole → incolla → Pubblica.
5. Opzionale: «Blocca l'app finché non accedo».
Errori comuni: operation-not-allowed (passo 1), unauthorized-domain (passo 2),
api-key-not-valid (usa apiKey app Web / rimuovi restrizioni in Google Cloud → Credenziali).

## Pubblicazione e manutenzione (solo browser)

1. Repo → `index.html` → matita → sostituisci tutto con questo file → Commit.
2. Settings → Pages → Deploy from a branch → main → /(root) → Save.
3. Ricarica l'URL con Ctrl/Cmd+Shift+R.
4. Firebase: progetto gestionefamiglia-37740, Firestore eur3; configurazione già inclusa.
   Se nel pannello vedi «TUO-PROGETTO», premi «↺ Config progetto» prima di verificare.

## Garanzia dati

- Ogni modifica: locale + coda cloud con retry automatico + backup automatico.
- Annulla (⌘/Ctrl+Z o toast) dopo eliminazioni/import/ripristini.
- Date come testo AAAA-MM-GG: nessun problema di Timestamp.
- Override mensili e campi extra persistiti nel documento cloud e nei backup.
