 # GestioneFamiglia — web app (GitHub browser → Pages → Firebase)

Niente Xcode, niente app da scaricare. Xcode solo per un futuro progetto Apple Watch dedicato.

## Novità di questa versione

1. **Dettaglio con doppio clic sulla voce** (nome/riga), mai sulla casellina: la casellina serve solo alla selezione multipla. Su iPhone/iPad un tap sulla voce apre il dettaglio.
2. **Ricorrenti con importo variabile per mese** (es. Carta di Credito il 15 di ogni mese):
   - doppio clic sulla voce → nel dettaglio trovi «Importo di <mese>»: scrivi l'importo reale e premi «Salva importo mese»;
   - oppure in fase di creazione/modifica: sezione «Importi variabili per mese» (mese + importo + ＋);
   - i mesi senza override usano l'importo base; il tag «var» sulla riga segnala la presenza di override;
   - totali, grafico 6 mesi, export CSV (colonna `ImportiMensili` e `Totale` ricalcolato) e import CSV gestiscono gli override; formato colonna: `2026-12:-356,80|2027-01:-298,40`.
3. **Privacy / login (Firebase Auth)**: pannello «🔓 Privacy» in alto.
   - Passo 1: console → Authentication → Sign-in method → Email/Password → Attiva.
   - Passo 2: nel pannello crea il tuo account e accedi (l'accesso resta memorizzato sul dispositivo).
   - Passo 3: «Copia regole solo-mio-UID» e pubblicale in Firestore → Regole: da quel momento legge e scrive solo il tuo UID.
   - Opzione «Blocca l'app finché non accedo»: sfoca i dati e chiede il login su questo dispositivo.
   - Finché il login non è attivo, chiunque conosca l'URL può leggere i dati: per dati sensibili completa i 3 passi.
4. **Salvataggio garantito**: ogni modifica va in locale + coda di sincronizzazione cloud (retry automatico al ritorno della rete) + backup automatico (ultimi 5, ripristinabili/esportabili da «Stato dati»).

## Uso quotidiano

- Nuovo: «＋ Nuovo» (frequenza mensile/trimestrale/annuale/una tantum; giorno 31 = ultimo del mese).
- Carta di Credito: creala una volta con importo base; ogni mese doppio clic sulla scadenza del 15 e imposta l'importo reale.
- Modifica/elimina/duplica: dal dettaglio o dalla toolbar con voce selezionata.
- Elimina ricorrente: scelta «Solo questa scadenza» / «Tutte le ricorrenze».
- Filtri, viste salvate, ordinamento, densità, tema giorno/notte, colonne trascinabili, selezione multipla con export/eliminazione di gruppo.
- Import/Export CSV con righe #Periodo/#Conti/#Tipi/#Generato e colonne NumeroMovimenti/Totale/ImportiMensili; parser tollerante (virgolette Excel, `;` o `,`, date gg/mm/aaaa · gg/mm/aa · aaaa-mm-gg).
- «Stato dati»: pubblicazione locale→cloud, download cloud→locale, sincronizzazione coda, rimozione demo, backup.
- «Ripristina reali»: reinserisce in un colpo Mutuo, Telefono, Stipendio, Giroconto, Assegno Unico, Carta di Credito (salta i duplicati).

## Pubblicazione e manutenzione (solo browser)

1. Repo GitHub → `index.html` → matita → sostituisci tutto con questo file → Commit.
2. Settings → Pages → Deploy from a branch → main → /(root) → Save.
3. Ricarica l'URL con Ctrl/Cmd+Shift+R.
4. Firebase: progetto gestionefamiglia-37740, Firestore eur3; configurazione già inclusa nell'app.
   Se nel pannello Firebase vedi «TUO-PROGETTO», premi «↺ Config progetto» prima di verificare.
5. Regole: uso personale senza login = `allow read, write: if true;`; con login = regole solo-mio-UID dal pannello Privacy.

## Garanzia dati

- Doppio clic = dettaglio; casellina = sola selezione.
- Override mensili persistiti nel documento cloud e nei backup locali.
- Annulla (⌘/Ctrl+Z o toast) dopo ogni eliminazione/import/ripristino.
- Date come testo AAAA-MM-GG: nessun problema di Timestamp/decodifica.
