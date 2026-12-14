 # GestioneFamiglia — web app (GitHub browser → Pages → Firebase)

Niente Xcode, niente app da scaricare. Xcode solo per un futuro progetto Apple Watch dedicato.

## Correzioni di questa versione

1. **Lucchetto a schermo intero (Safari e Chrome identici)**: con «Blocca l'app finché non accedo» attivo,
   una schermata protetta a pagina intera copre tutto (dati, totali, contatori, barra di stato).
   Non ha pulsante di chiusura, non si chiude con Esc né cliccando fuori: finché non accedi,
   sotto non resta nulla di visibile o raggiungibile. Funziona allo stesso modo su Safari, Chrome e iOS.
2. **Elimina selezione riparato**: la selezione aggiorna le righe sul posto (senza ricostruire la tabella),
   il pulsante 🗑 in alto si abilita appena selezioni una o più voci, la barra gialla di selezione
   compare già da 1 voce con «⚙ Assegna · ⬆ Export · 🗑 Elimina · ✕». In più il tasto Canc elimina la selezione.
3. **Reset filtri nel pannello Analisi**: pulsante «✕ Reset filtri» azzera campo e valore del filtro analisi.
4. **Guida Categoria/Metodo** dentro ⚙ Campi: tabella di esempi reali e pulsante
   «✦ Applica tassonomia consigliata» che carica le opzioni consigliate nei due campi.

## Categoria e Metodo: come dividerli (e quando impostarli)

Puoi impostarli **ora o in qualsiasi momento**: ogni movimento si modifica dal dettaglio (doppio clic)
con modifica al volo dei campi, oppure in blocco selezionando le righe e premendo «⚙ Assegna».
Cambiare logica non rompe nulla: i valori già salvati restano finché non li modifichi.

| Spesa tipica | Categoria | Metodo |
|---|---|---|
| Mutuo / affitto | Casa | Addebito SDD |
| Luce / gas / acqua | Bollette | Addebito SDD |
| Telefono / internet | Bollette | Addebito SDD |
| Supermercato | Spesa alimentare | Bancomat |
| Benzina / assicurazione / bollo | Auto | Carta di credito |
| Treno / bus / taxi | Trasporti | Carta di credito |
| Farmacia / visite | Salute | Bancomat |
| Sky / Netflix / cinema | Svago | Addebito SDD |
| Ristorante / pizzeria | Ristoranti | Carta di credito |
| Vestiti / scarpe | Abbigliamento | Carta di credito |
| Scuola / corsi / libri | Istruzione | Bonifico |
| Regali | Regali | Carta di credito |
| Commissioni / tasse / F24 | Tasse e commissioni | Addebito SDD |
| Stipendio / Assegno Unico | Entrate | Bonifico |
| Giroconto tra conti | Trasferimenti | Bonifico |
| Carta di Credito (variabile) | Spesa alimentare o Svago secondo il mese | Carta di credito |

Opzioni consigliate precaricate:
- Categoria: Casa, Bollette, Spesa alimentare, Trasporti, Auto, Salute, Svago, Ristoranti,
  Abbigliamento, Istruzione, Animali, Regali, Risparmio, Tasse e commissioni, Entrate, Trasferimenti, Altro.
- Metodo: Carta di credito, Bancomat, Contanti, Bonifico, Addebito SDD, PayPal, Prepagata.

## Uso quotidiano

- Carta di Credito: importo base 0 → riga gialla «da aggiornare»; doppio clic sulla scadenza del 15,
  scrivi l'importo reale e «Salva importo mese». Il giallo sparisce solo per quel mese.
- Pulsante «⚠ Da aggiornare (N)»: mostra solo le scadenze in attesa.
- Dettaglio: doppio clic sulla voce; la casellina serve solo alla selezione. Su iPhone/iPad un tap.
- Selezione multipla: caselline → barra gialla con Assegna / Export / Elimina / Annulla.
- Elimina ricorrente: «Solo questa scadenza» / «Tutte le ricorrenze».
- Analisi: pannello sotto le colonne, trascinabile dalla intestazione (posizione ricordata),
  doppio clic o «⤓ Aggancia» per riportarlo sotto, «−» per comprimerlo; su iPhone/iPad resta in fondo.
  Raggruppa per Conto/Mese/Tipo/qualsiasi campo, metriche Saldo/Uscite/Entrate/Conteggio/Media,
  filtro per valore e «✕ Reset filtri».
- Import/Export CSV con righe #Periodo/#Conti/#Tipi/#Generato e colonne
  NumeroMovimenti/Totale/ImportiMensili/campi extra. Parser tollerante
  (virgolette Excel, `;` o `,`, date gg/mm/aaaa · gg/mm/aa · aaaa-mm-gg).
- «Stato dati»: pubblica locale→cloud, scarica cloud→locale, sincronizza coda, rimuovi demo, backup (ultimi 5).
- «Ripristina reali»: Mutuo, Telefono, Stipendio, Giroconto, Assegno Unico, Carta di Credito (salta duplicati).

## Protezione dei dati (riepilogo)

1. Console → Authentication → Sign-in method → Email/Password → Attiva → Salva.
2. Authentication → Settings → Authorized domains → aggiungi `TUOUTENTE.github.io`.
3. App → 🔓 Privacy → Crea account → Accedi (oppure dalla schermata protetta a pagina intera).
4. «Copia regole solo-mio-UID» → Firestore → Regole → incolla → Pubblica.
5. «Blocca l'app finché non accedo» per il lucchetto a schermo intero su questo dispositivo.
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
- Annulla (⌘/Ctrl+Z o toast) dopo eliminazioni/import/ripristini/assegnazioni.
- Date come testo AAAA-MM-GG: nessun problema di Timestamp.
- Override mensili e campi extra persistiti nel documento cloud e nei backup.
