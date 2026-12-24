# Policy di Sicurezza

<p align="right">
  <a href="SECURITY.md">English</a> · <a href="README.it.md">Torna al README</a>
</p>

Questo documento spiega dove finiscono i tuoi dati in BetTracker, chi può leggerli e quali misure tecniche li proteggono.

---

## Autenticazione

- **Due modi di accesso**: account Google oppure email e password, entrambi gestiti da Firebase Authentication.
- **Password mai nel database dell'app**: con l'accesso Google la password resta a Google; con email e password è Firebase Authentication a conservarla, in forma cifrata con hash. Il database dell'app (Firestore) non contiene password.
- **Gestione sessioni**: i token di autenticazione sono gestiti dal Firebase SDK, con rinnovo automatico, e salvati nel browser.

## Isolamento dei Dati

Ogni dato che crei in BetTracker è legato al tuo ID utente e protetto da **regole di sicurezza Firestore applicate sul server di Google**. Un estratto:

```
match /schedine/{id} {
  allow read, update, delete: if request.auth.uid == resource.data.userId;
  allow create: if request.auth.uid == request.resource.data.userId;
}
```

Questo significa:
- Puoi **leggere, modificare e cancellare solo i tuoi dati**: lo impone il database, non solo il codice dell'app.
- Anche se qualcuno creasse una richiesta API malevola, Firebase rifiuterebbe qualsiasi tentativo di accedere ai record di un altro utente.
- Le stesse regole si applicano al tuo profilo, alle schedine e alle transazioni finanziarie.
- Le regole valgono per gli utenti dell'app. Come in ogni progetto Firebase, il gestore del progetto ha accesso tecnico al database dalla console di Google.

## Schedine Condivise

Quando condividi una schedina, viene creato uno **snapshot di sola lettura** in una collezione pubblica separata. Questo snapshot:
- Contiene partite, quote, importo puntato, vincita ed esito. Non contiene il tuo nome, la tua email né le note della schedina.
- Contiene l'identificativo anonimo del tuo account: serve alle regole per permettere solo a te di eliminarlo, e non è mostrato nella pagina.
- È accessibile tramite un ID unico e non indovinabile.
- Può essere creato o eliminato solo dal proprietario: per revocarlo, **Condividi** e poi **Disabilita**.
- Viene eliminato anche quando elimini la schedina, quando la schedina viene archiviata dopo 2 mesi o quando elimini l'account.
- L'unico campo scrivibile pubblicamente è il contatore visite.

## Sicurezza Chiave API

Le funzionalità AI di BetTracker (import da foto, risultati automatici e chat) richiedono una chiave API Gemini personale. Ecco come viene gestita:

- **Salvata nel tuo profilo**: la chiave è nel tuo documento profilo su Firestore, protetta dalle regole di isolamento descritte sopra. Non è cifrata dall'app: valgono la cifratura a riposo di Google e la nota sull'accesso del gestore del progetto.
- **Nessun server intermedio**: le chiamate a Gemini partono dal tuo browser verso l'API di Google. BetTracker non ha server propri che vedano o inoltrino la chiave.
- **Nessun altro utente può leggerla**: solo tu puoi leggere il tuo documento profilo.
- **Fuori dai backup**: la copia di sicurezza JSON non contiene la chiave.
- **Puoi rimuoverla in qualsiasi momento** dalle Impostazioni.

### Dati inviati a Google dalle funzioni AI

| Funzione | Cosa viene inviato |
|----------|--------------------|
| Import da foto | L'immagine della ricevuta |
| Risultati automatici | Sport, squadre, data, competizione, tipo di scommessa e pronostico delle partite in attesa. Mai importi o quote |
| Chat AI | Statistiche generali, saldi per bookmaker, ultime 20 schedine (squadre, quote, importi, bookmaker), ultimi 10 messaggi |

Questi dati sono trattati secondo i termini di servizio dell'API Gemini di Google, diversi per il piano gratuito e per quello a pagamento.

## Archiviazione dei Dati

| Dato | Dove | Accesso |
|------|------|---------|
| Schedine | Cloud Firestore | Solo il tuo account autenticato |
| Saldi bookmaker | Cloud Firestore | Solo il tuo account autenticato |
| Transazioni finanziarie | Cloud Firestore | Solo il tuo account autenticato |
| Profilo utente + chiave API | Cloud Firestore | Solo il tuo account autenticato |
| Schedine condivise | Cloud Firestore | Lettura pubblica (solo snapshot) |
| Cache offline e modifiche in attesa di invio | IndexedDB (tuo browser) | Solo dispositivo locale |
| Lingua, contatore richieste AI, dati della demo | localStorage e sessionStorage (tuo browser) | Solo dispositivo locale |

## Cosa NON Facciamo

- **Non** raccogliamo analytics o telemetria di utilizzo.
- **Non** usiamo script di tracciamento di terze parti (niente Google Analytics, niente Meta Pixel, niente cookie di tracciamento).
- **Non** vendiamo, condividiamo o elaboriamo i tuoi dati per scopi diversi dal funzionamento dell'app.
- **Non** abbiamo server propri: BetTracker gira nel browser e comunica direttamente con i servizi Firebase e con l'API Gemini.
- **Non** salviamo i tuoi dati fuori da Firebase e dal tuo browser. Fanno eccezione i dati che scegli di inviare a Google usando le funzioni AI (vedi sopra).

## Eliminazione Account

Hai il pieno controllo sui tuoi dati:

1. Vai in **Impostazioni > Zona Pericolosa**.
2. Tocca **Elimina account e tutti i dati**: una doppia conferma previene cancellazioni accidentali.
3. Tutti i tuoi dati vengono rimossi definitivamente da Firestore: schedine, transazioni, profilo e schedine condivise.
4. Poi viene eliminato il tuo account Firebase Authentication. Se l'ultimo accesso non è recente, Firebase lo rifiuta per sicurezza: l'app te lo segnala, esci, rientra e ripeti.
5. Questa azione è irreversibile.

## Portabilità dei Dati

Prima di eliminare il tuo account, puoi esportare tutti i tuoi dati:

- **Export CSV**: file di testo con tutte le schedine.
- **Export Excel**: foglio di calcolo con tutte le schedine.
- **Copia di sicurezza JSON**: schedine, transazioni e impostazioni del profilo (senza chiave Gemini), reimportabile in BetTracker.

## Infrastruttura

BetTracker gira interamente sull'infrastruttura **Google Cloud** tramite Firebase:

- **Firebase Hosting**: sito statico servito solo in HTTPS, con certificati gestiti da Google.
- **Cloud Firestore**: database gestito con regole di sicurezza applicate sul server e cifratura a riposo.
- **Firebase Authentication**: accesso con Google (OAuth 2.0) o con email e password.

I dati viaggiano cifrati (HTTPS/TLS) e a riposo sono cifrati dalla cifratura predefinita di Google Cloud. Per avere una copia personale dei tuoi dati usa la copia di sicurezza JSON.

## Segnalare una Vulnerabilità

Se scopri una vulnerabilità di sicurezza, segnalala in modo responsabile:

- **Contatto**: scrivi all'autore tramite il suo [profilo GitHub](https://github.com/AndreaBonn), senza dettagli tecnici nel primo messaggio.
- **Non** aprire una issue pubblica per vulnerabilità di sicurezza.

Per bug che non riguardano la sicurezza usa le [Issues](https://github.com/AndreaBonn/BetTracker-by-Bonn/issues).

---

<p align="center">
  <sub>Ultimo aggiornamento: dicembre 2026</sub>
</p>
