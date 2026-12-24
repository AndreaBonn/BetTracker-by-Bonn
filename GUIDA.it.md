# Guida all'uso di Bet Tracker

<p align="right">
  <a href="GUIDE.md">English</a> · <a href="README.it.md">Torna al README</a>
</p>

Questa guida spiega come usare Bet Tracker passo per passo, senza dare per scontato che tu conosca l'app. Le parole in **grassetto** sono i nomi esatti di pulsanti, schede e voci che trovi sullo schermo. Alcune immagini sono state catturate con una versione precedente e possono mostrare etichette leggermente diverse: fa fede il testo.

L'app si apre all'indirizzo [bet-tracker-by-bonn.web.app](https://bet-tracker-by-bonn.web.app).

## Indice

1. [Cosa serve](#1-cosa-serve)
2. [Provare la demo senza account](#2-provare-la-demo-senza-account)
3. [Creare l'account e primo accesso](#3-creare-laccount-e-primo-accesso)
4. [Inserire una schedina](#4-inserire-una-schedina)
5. [Importare una schedina da foto](#5-importare-una-schedina-da-foto)
6. [Segnare l'esito](#6-segnare-lesito)
7. [Conti bookmaker: ricariche, prelievi e saldo](#7-conti-bookmaker-ricariche-prelievi-e-saldo)
8. [Reale e Virtuale](#8-reale-e-virtuale)
9. [Statistiche e approfondimenti](#9-statistiche-e-approfondimenti)
10. [Chat AI](#10-chat-ai)
11. [La chiave Gemini](#11-la-chiave-gemini)
12. [Condividere una schedina](#12-condividere-una-schedina)
13. [Esportare, fare un backup, ripristinare](#13-esportare-fare-un-backup-ripristinare)
14. [Archiviazione automatica delle schedine vecchie](#14-archiviazione-automatica-delle-schedine-vecchie)
15. [Usarla senza connessione](#15-usarla-senza-connessione)
16. [Installarla sul telefono](#16-installarla-sul-telefono)
17. [Notifiche](#17-notifiche)
18. [Valuta e lingua](#18-valuta-e-lingua)
19. [Eliminare l'account](#19-eliminare-laccount)
20. [Problemi frequenti](#20-problemi-frequenti)
21. [Segnalare un problema](#21-segnalare-un-problema)

---

## 1. Cosa serve

| Cosa | Obbligatorio? | Note |
|------|---------------|------|
| Un browser recente (Chrome, Safari, Firefox, Edge) | Sì | Da computer o da telefono |
| Un account Google **oppure** un indirizzo email | Sì, tranne per la demo | Serve per salvare i tuoi dati |
| Una chiave Gemini di Google | No | Serve solo per le funzioni AI: import da foto, risultati automatici, chat. Vedi [sezione 11](#11-la-chiave-gemini) |

L'app è gratuita. Non serve scaricare nulla.

---

## 2. Provare la demo senza account

1. Apri l'app e, nella schermata di accesso, tocca **Prova la demo**.
2. Si apre lo **Storico** con schedine, bookmaker e movimenti di esempio. Puoi visitare tutte le pagine e aggiungere schedine di prova.

Cosa sapere:

- **I dati della demo restano solo in quella scheda del browser.** Sopravvivono a un ricaricamento della pagina, ma spariscono quando chiudi la scheda.
- **In demo non funzionano**: import da foto, aggiornamento dei risultati, condivisione, Chat AI, notifiche ed eliminazione dei dati. Al loro posto compare un invito a registrarti.
- Quando tocchi **Registrati** nel banner della demo, i dati di prova vengono cancellati e si apre la registrazione. **Le schedine di prova non passano nel tuo account vero.**

---

## 3. Creare l'account e primo accesso

Hai due modi per entrare:

- **Accedi con Google**: si apre la finestra di Google, scegli l'account e sei dentro.
- **Email e password**: tocca **Non hai un account? Registrati**, inserisci email e password. Se dimentichi la password, tocca **Password dimenticata?** e poi **Invia link di reset**: ricevi un'email per sceglierne una nuova.

Al primo accesso l'app ti guida in quattro passi:

1. Benvenuto: tocca **Iniziamo →**.
2. Come funziona: tocca **Avanti →**.
3. Risultati automatici: scegli **Sì, cercali tu** se vuoi che l'app controlli da sola gli esiti delle partite (ti chiederà la chiave Gemini, vedi [sezione 11](#11-la-chiave-gemini)), oppure **No, li segno io**. Puoi cambiare idea in seguito da **Impostazioni**.
4. Notifiche: **Abilita notifiche** oppure **No grazie, non ora**. Poi **Inizia a usare BetTracker! →**.

Alla fine si apre la pagina per inserire la prima schedina.

La barra di navigazione ha cinque voci: **Nuova**, **Storico**, **Statistiche**, **Chat AI**, **Impostazioni**.

---

## 4. Inserire una schedina

Vai su **Nuova**.

<p align="center">
  <img src="assets/screenshots/03-nuova-schedina.png" alt="Form di inserimento di una schedina" width="720" />
</p>

1. **Modalità**: scegli **Reale** (soldi veri) o **Virtuale** (simulazione). La differenza è spiegata nella [sezione 8](#8-reale-e-virtuale).
2. **Partite**: per ogni partita indica sport, squadra di casa, squadra ospite, competizione, data, tipo di scommessa, pronostico e quota. Per aggiungerne un'altra tocca **Aggiungi partita**.
   - Sport disponibili: Calcio, Tennis, Basket, Football americano, Volley, Rugby, Altro. I tipi di scommessa proposti cambiano in base allo sport.
   - **Aggiungi condizione** aggiunge una seconda condizione sulla stessa partita (ad esempio "2 + No Goal").
3. **Importo**: quanto hai puntato.
4. **Bookmaker**: il nome del bookmaker (ad esempio Snai, bet365). Scrivilo sempre allo stesso modo: i conti per bookmaker si raggruppano per nome.
5. **Come hai pagato?**
   - **Dal conto del bookmaker**: la puntata viene scalata dal saldo di quel bookmaker.
   - **In contanti**: la puntata non tocca il saldo (utile per le giocate in ricevitoria).
6. Tocca **Salva Schedina**.

Cosa fa l'app da sola:

- **Calcola la quota totale** moltiplicando le quote delle partite, e la **vincita potenziale** (importo per quota totale). La quota totale non si scrive a mano: se il bookmaker ti mostra una quota totale diversa, controlla di aver inserito bene le singole quote.
- **Decide se è una Singola o una Multipla** in base al numero di partite.

Servono le quote delle singole partite, che trovi sulla ricevuta: con la sola quota totale l'app non può calcolare la schedina.

Campi obbligatori: squadre, data, quota, importo e, per i tipi di scommessa che lo richiedono, il pronostico. Nelle schedine virtuali l'importo è facoltativo: se lo lasci vuoto vale 10.

---

## 5. Importare una schedina da foto

Serve la chiave Gemini ([sezione 11](#11-la-chiave-gemini)).

1. In **Nuova**, nel riquadro **Hai la ricevuta?**, tocca **Importa da foto**.
2. Carica un'immagine oppure tocca **Scatta** per usare la fotocamera. Formati accettati: JPEG, PNG, WebP, fino a 10 MB.
3. Tocca **Analizza con Gemini AI**. L'AI legge partite, quote, importo e bookmaker.
4. Controlla il riepilogo e tocca **Usa questi dati**: il modulo si riempie, **ma la schedina non è ancora salvata**.
5. Correggi quello che l'AI ha letto male (una quota, il nome di una squadra) e tocca **Salva Schedina**.

L'immagine viene inviata a Google per l'analisi.

---

## 6. Segnare l'esito

Lo stato di una schedina può essere **In attesa**, **Vinta**, **Persa** o **Annullata** (rimborso). Lo stato si decide **partita per partita**; quello della schedina lo calcola l'app:

- basta una partita persa e la schedina è **Persa**;
- tutte vinte: **Vinta**;
- tutte annullate: **Annullata**, la puntata ti torna nel saldo;
- una partita annullata dentro una multipla conta come quota 1: la schedina resta valida con le altre partite.

**La vincita la calcola l'app** (importo per il prodotto delle quote delle partite non annullate). Non devi inserirla.

### A mano

1. Vai su **Storico** e apri la schedina.
2. Su ogni partita tocca **Vinta** o **Persa**. Se hai sbagliato, **Resetta** la riporta in attesa.

Non c'è un pulsante per segnare a mano una partita come annullata: questo stato lo assegna l'aggiornamento automatico. Senza chiave Gemini, quindi, un rimborso non si può registrare come tale.

### In automatico

Se hai inserito la chiave Gemini e in **Impostazioni** è attiva **Aggiorna risultati automaticamente** (attiva di default):

- l'app cerca i risultati delle partite **in attesa** usando Gemini con la ricerca Google;
- lo fa **solo mentre l'app è aperta**: il primo controllo dopo una decina di secondi, poi ogni due minuti, e al massimo una volta ogni dieci minuti per ciascuna schedina;
- se trova un risultato, imposta da sola Vinta, Persa o Annullata;
- **non tocca le partite che hai segnato a mano**;
- se il pronostico non è interpretabile (ad esempio un tipo **Altro** scritto a testo libero), la partita resta **In attesa** e va segnata a mano.

Puoi anche forzare il controllo dallo **Storico** con **Aggiorna risultato** su una schedina, o **Aggiorna tutte**.

I risultati arrivano da una ricerca web fatta dall'AI, non da un fornitore ufficiale di dati sportivi: se un esito ti sembra sbagliato, correggilo a mano con **Vinta**, **Persa** o **Resetta**.

### Cashout

Se hai chiuso la schedina in anticipo con il bookmaker:

1. Nello **Storico** tocca **Cashout** sulla schedina.
2. Inserisci in **Importo cashout** quanto hai incassato e tocca **Conferma Cashout**.

L'importo del cashout sostituisce la vincita nel calcolo del saldo. Se hai sbagliato, **Rimuovi cashout** annulla l'operazione.

<p align="center">
  <img src="assets/screenshots/04-storico.png" alt="Storico delle schedine con filtri" width="720" />
</p>

Lo **Storico** si filtra per stato, modalità (**Solo Reali** / **Solo Virtuali**) e bookmaker.

---

## 7. Conti bookmaker: ricariche, prelievi e saldo

Vai su **Statistiche** e apri la scheda **Conti bookmaker**.

<p align="center">
  <img src="assets/screenshots/05-saldo.png" alt="Conti per bookmaker" width="720" />
</p>

- Per registrare un versamento tocca **Ricarica**, scegli il bookmaker, inserisci l'importo e tocca **Conferma ricarica**.
- Per un ritiro tocca **Prelievo** e poi **Conferma prelievo**.

**Il saldo di ogni bookmaker parte da zero.** Se avevi già dei soldi sul conto, registrali come prima **Ricarica**.

Come si calcola il saldo di un bookmaker:

```
saldo = ricariche - prelievi - puntate pagate dal conto + vincite (o cashout) + rimborsi
```

Contano solo le schedine **Reali** pagate **Dal conto del bookmaker**. Le schedine virtuali e quelle pagate in contanti non toccano il saldo.

---

## 8. Reale e Virtuale

| | Reale | Virtuale |
|---|---|---|
| Cosa rappresenta | Una giocata con soldi veri | Una simulazione, per provare una strategia senza spendere |
| Entra nei saldi dei bookmaker | Sì | No |
| Entra nel ROI | Sì | No |
| Entra nei conteggi di vinte e perse | Sì | Sì, se in **Statistiche** il filtro è su **Tutto** |

In **Statistiche** puoi scegliere **Reale**, **Virtuale** o **Tutto** per vedere i numeri separati.

---

## 9. Statistiche e approfondimenti

La pagina **Statistiche** ha tre schede:

| Scheda | Cosa mostra |
|--------|-------------|
| **Conti bookmaker** | Saldo per bookmaker, profitto e perdita, ricariche e prelievi recenti |
| **Riepilogo** | Numero di schedine, percentuale di vincita, ROI, investito e vinto, andamento del bankroll, distribuzione delle quote |
| **Approfondimenti** | Risultati per fascia di quota, singole contro multiple, profitto degli ultimi 7 e 30 giorni, miglior e peggior schedina, serie di vittorie e sconfitte, percentuale di vincita attesa contro quella reale |

<p align="center">
  <img src="assets/screenshots/07-insights.png" alt="Approfondimenti sulle performance" width="720" />
</p>

---

## 10. Chat AI

Serve la chiave Gemini e un account (non funziona in demo).

Vai su **Chat AI** e scrivi una domanda sui tuoi dati, ad esempio "Qual è il mio ROI sulle multiple sopra quota 3?". L'assistente risponde basandosi sulle tue statistiche. Non dà pronostici né consigli di scommessa.

Per rispondere, a ogni domanda l'app invia a Google: le tue statistiche generali, i saldi per bookmaker, le ultime 20 schedine (squadre, quote, importi, bookmaker) e gli ultimi 10 messaggi della conversazione.

---

## 11. La chiave Gemini

La chiave Gemini è un codice personale che permette all'app di usare l'intelligenza artificiale di Google a tuo nome. Sblocca import da foto, risultati automatici e Chat AI. Senza chiave tutto il resto funziona normalmente.

### Come ottenerla

1. Vai su [aistudio.google.com](https://aistudio.google.com) e accedi con un account Google.
2. Cerca la voce per creare una chiave API ("Get API key" / "Crea chiave API") e creane una.
3. Copia la chiave.

### Dove inserirla

1. In Bet Tracker vai su **Impostazioni**, riquadro **Risultati automatici (Gemini)**.
2. Incolla la chiave nel campo **Chiave API**.
3. Tocca **Testa chiave** per verificare che funzioni, poi **Salva chiave**.

### Costi e limiti

- Google offre un piano gratuito con un numero limitato di richieste al giorno. I limiti li decide Google e possono cambiare: quelli aggiornati sono su AI Studio.
- Se il limite è raggiunto, le funzioni AI smettono di rispondere fino al reset giornaliero. L'app prova in automatico diversi modelli Gemini prima di arrendersi.
- Il contatore delle richieste in **Impostazioni** è una stima tenuta su quel dispositivo, non il conteggio ufficiale di Google.

### Quali dati partono verso Google

Le richieste partono direttamente dal tuo browser verso Google, non passano da server di Bet Tracker:

- **Import da foto**: l'immagine della ricevuta.
- **Risultati automatici**: sport, squadre, data e competizione delle partite in attesa; per decidere l'esito anche tipo di scommessa e pronostico. Mai importi o quote.
- **Chat AI**: i dati elencati nella [sezione 10](#10-chat-ai).

L'uso di questi dati da parte di Google segue i termini di servizio dell'API Gemini, che per il piano gratuito sono diversi da quelli a pagamento. Leggili prima di inviare informazioni che consideri riservate.

---

## 12. Condividere una schedina

1. Nello **Storico** tocca **Condividi** sulla schedina.
2. Nella finestra **Condividi Schedina** tocca **Copia link** e mandalo a chi vuoi.

Chi apre il link non ha bisogno di un account e vede: esito, partite, quote, importo puntato, vincita potenziale ed effettiva, e quante volte il link è stato aperto. **Non vede il tuo nome, la tua email né le note della schedina.**

Per revocare il link, riapri **Condividi** e tocca **Disabilita**: chi lo apre da quel momento non vede più nulla.

Il link smette di funzionare anche quando elimini la schedina, quando la schedina viene archiviata ([sezione 14](#14-archiviazione-automatica-delle-schedine-vecchie)) o quando elimini l'account.

---

## 13. Esportare, fare un backup, ripristinare

Tutto in **Impostazioni**, riquadro **Gestione Dati**.

| Pulsante | Cosa fa |
|----------|---------|
| **Scarica le tue schedine (Excel)** | File `.xlsx` da aprire con Excel o Fogli Google |
| **Salva una copia di sicurezza** | File `.json` con schedine, movimenti dei conti e impostazioni del profilo. Non contiene la chiave Gemini |
| **Ripristina una copia** | Ricarica un file `.json` salvato prima |
| **Altri formati (CSV)** → **Esporta in CSV** / **Importa da CSV** | File di testo separato da virgole |

Cosa sapere:

- **Per cambiare telefono non serve il backup**: i dati sono nel tuo account. Basta accedere con lo stesso account Google o la stessa email.
- **Il ripristino unisce, non sovrascrive**: aggiunge ciò che manca e salta ciò che c'è già. Puoi ripristinare due volte lo stesso file senza creare doppioni.
- **Il CSV da importare** deve avere lo stesso formato di quello che l'app esporta: il modo più sicuro è partire da un file esportato da Bet Tracker. Una riga per partita; le righe con lo stesso **ID Schedina** formano una multipla. Colonne: ID Schedina, Data, Tipo, Modalità, Sport, Casa, Ospite, Competizione, Tipo Scommessa, Pronostico, Quota, Importo, Quota Totale, Vincita Potenziale, Stato, Vincita Effettiva, Bookmaker, Note, Data Partita. Le schedine importate da CSV vengono considerate pagate dal conto del bookmaker.

---

## 14. Archiviazione automatica delle schedine vecchie

A ogni accesso l'app alleggerisce le schedine **vinte o perse create più di 2 mesi fa**:

- **restano**: stato, importi, quote, sport e tipo di scommessa, quindi saldi e statistiche non cambiano;
- **si perdono**: nomi delle squadre, competizione, pronostico, note e link di condivisione.

L'operazione non si annulla. Se vuoi conservare tutti i dettagli, fai periodicamente **Salva una copia di sicurezza** ([sezione 13](#13-esportare-fare-un-backup-ripristinare)). Lo stesso alleggerimento si può lanciare a mano con **Archivia schedine vecchie (> 2 mesi)**.

---

## 15. Usarla senza connessione

Senza rete puoi **consultare** i dati già caricati e anche **inserire, modificare ed eliminare** schedine: le modifiche restano in coda sul dispositivo e vengono inviate quando torna la connessione. Mentre sei offline compare un avviso.

Senza rete non funzionano le funzioni AI. Se una modifica non riesce a partire dopo 5 tentativi, viene scartata: dopo un lungo periodo offline controlla che le ultime schedine ci siano.

---

## 16. Installarla sul telefono

Bet Tracker si può aggiungere alla schermata Home e si apre come un'app.

**iPhone e iPad (Safari)**

1. Apri [bet-tracker-by-bonn.web.app](https://bet-tracker-by-bonn.web.app) con Safari.
2. Tocca il pulsante Condividi (il quadrato con la freccia verso l'alto).
3. Scegli **Aggiungi alla schermata Home** e conferma.

**Android (Chrome)**

1. Apri l'indirizzo con Chrome.
2. Tocca il menu con i tre puntini in alto a destra.
3. Scegli **Installa app** (o **Aggiungi a schermata Home**) e conferma.

**Computer (Chrome o Edge)**: nella barra dell'indirizzo compare l'icona di installazione; cliccala e conferma.

<p align="center">
  <img src="assets/screenshots/10-mobile-saldo.png" alt="Conti bookmaker su telefono" width="270" />
  &nbsp;&nbsp;
  <img src="assets/screenshots/11-mobile-stats.png" alt="Statistiche su telefono" width="270" />
</p>

---

## 17. Notifiche

Quando una schedina passa a Vinta, Persa o Annullata, l'app mostra una notifica del browser con l'esito e le partite.

- Si attivano al primo accesso o da **Impostazioni** con **Notifiche push**; il browser ti chiede il permesso.
- **Arrivano solo mentre l'app è aperta** (anche in un'altra scheda): l'app non invia notifiche quando è chiusa.
- Se il browser le ha bloccate, l'app te lo dice: riattivale dalle impostazioni del sito nel browser (icona del lucchetto accanto all'indirizzo, poi Notifiche, poi Consenti).

---

## 18. Valuta e lingua

- **Valuta** (in **Impostazioni**): EUR, USD o GBP. Cambia solo il simbolo e il formato degli importi; **non converte** le cifre già inserite.
- **Lingua**: italiano o inglese. Alla prima apertura l'app usa la lingua del browser; puoi cambiarla in **Impostazioni**.

---

## 19. Eliminare l'account

1. Valuta prima un backup con **Salva una copia di sicurezza**.
2. Vai su **Impostazioni** → **Zona Pericolosa** → **Elimina account e tutti i dati**.
3. Conferma due volte.

Vengono cancellati schedine, movimenti, link condivisi, profilo e infine l'account. **Non si torna indietro.**

Se è passato molto tempo dall'ultimo accesso, per sicurezza l'app cancella i dati ma ti chiede di uscire e rientrare prima di eliminare anche l'account: rientra e ripeti l'operazione.

---

## 20. Problemi frequenti

**La quota totale non coincide con quella del bookmaker.**
L'app la calcola moltiplicando le quote delle partite. Controlla le singole quote: un errore su una cambia il totale.

**Una schedina resta In attesa anche se la partita è finita.**
Le cause possibili: non hai la chiave Gemini, l'aggiornamento automatico è spento, l'app non è rimasta aperta, il pronostico non è interpretabile, o il limite gratuito di Gemini è esaurito. Segnala l'esito a mano con **Vinta** o **Persa**.

**L'aggiornamento automatico ha segnato un esito sbagliato.**
Correggilo con **Vinta**, **Persa** o **Resetta**: le partite segnate a mano non vengono più toccate.

**Il saldo di un bookmaker non torna.**
Controlla di aver registrato come **Ricarica** i soldi che avevi già sul conto, che il nome del bookmaker sia scritto sempre allo stesso modo e che per ogni schedina sia scelto il giusto **Come hai pagato?**.

**Le funzioni AI non rispondono.**
Verifica la chiave con **Testa chiave**. Se il test passa, probabilmente hai raggiunto il limite giornaliero gratuito di Google.

**Il bookmaker mi ha rimborsato una partita e non uso l'aggiornamento automatico.**
Lo stato Annullata lo assegna solo l'aggiornamento automatico ([sezione 6](#6-segnare-lesito)). Senza chiave Gemini non c'è un modo per registrare il rimborso.

**Ho perso i dati della demo.**
È il comportamento previsto: la demo non salva nulla oltre la scheda del browser.

---

## 21. Segnalare un problema

Per bug, dubbi o proposte apri una segnalazione nella sezione [Issues del repository](https://github.com/AndreaBonn/BetTracker-by-Bonn/issues). Per le vulnerabilità di sicurezza segui invece la [Policy di Sicurezza](SECURITY.it.md#segnalare-una-vulnerabilità) e non aprire una issue pubblica.
