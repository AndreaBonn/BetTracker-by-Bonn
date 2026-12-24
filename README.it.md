<p align="center">
  <img src="assets/icon.png" alt="BetTracker" width="120" height="120" style="border-radius: 20px;" />
</p>

<h1 align="center">Bet Tracker by Bonn</h1>

<p align="center">
  <strong>Traccia, analizza e migliora le tue performance nelle scommesse sportive.</strong><br/>
  Una Progressive Web App gratuita, nessun download richiesto.
</p>

<p align="center">
  <a href="https://bet-tracker-by-bonn.web.app">
    <img src="https://img.shields.io/badge/Apri_App-BetTracker-10b981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Apri Bet Tracker" />
  </a>
  <a href="#prova-la-demo">
    <img src="https://img.shields.io/badge/Prova_la_Demo-Senza_registrazione-f59e0b?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Prova la demo, senza registrazione" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=white" alt="React 18" />
  <img src="https://img.shields.io/badge/TypeScript-5.6-3178c6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Firebase-10-ffca28?logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-06b6d4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/PWA-Installabile-5a0fc8?logo=pwa&logoColor=white" alt="PWA" />
</p>

<p align="center">
  <a href="README.md">English</a> · <a href="GUIDA.it.md">Guida all'uso</a> · <a href="SECURITY.it.md">Sicurezza</a>
</p>

<p align="center">
  <img src="assets/screenshots/06-statistiche.png" alt="Dashboard statistiche di Bet Tracker" width="760" />
</p>

---

## Indice

- [Cos'è Bet Tracker?](#cosè-bet-tracker)
- [Funzionalità](#funzionalità)
- [Come si Usa](#come-si-usa)
- [Requisiti](#requisiti)
- [Stack Tecnologico](#stack-tecnologico)
- [Privacy e Sicurezza](#privacy-e-sicurezza)
- [Licenza](#licenza)
- [Supporto](#supporto)
- [Autore](#autore)
- [Sostieni il progetto](#sostieni-il-progetto)

---

## Cos'è Bet Tracker?

Bet Tracker è un tracker personale per scommesse sportive che ti aiuta a capire le tue abitudini di gioco attraverso i dati. Non incoraggia il gioco d'azzardo. Ti offre un quadro chiaro e onesto dei tuoi risultati per prendere decisioni consapevoli.

Che tu scommetta con soldi veri o voglia solo simulare senza rischiare nulla, Bet Tracker tiene tutto in un unico posto: le tue schedine, i conti dei bookmaker, le statistiche di performance e l'analisi con intelligenza artificiale.

Questa pagina presenta l'app. Le istruzioni passo per passo, i casi particolari (cashout, rimborsi, saldo iniziale, formato CSV) e le risposte ai problemi frequenti sono nella **[Guida all'uso](GUIDA.it.md)**.

---

## Funzionalità

### Nuova Schedina
Crea scommesse singole o multiple con squadre, sport, competizione, tipo di scommessa, quota, importo e bookmaker. L'app calcola da sola quota totale e vincita potenziale. Scegli tra modalità **Reale** (soldi veri) e **Virtuale** (simulazione) e indica se hai pagato dal conto del bookmaker o in contanti.

<p align="center">
  <img src="assets/screenshots/03-nuova-schedina.png" alt="Form nuova schedina" width="720" />
</p>

### Importa da foto (AI)
Fotografa la ricevuta o fai uno screenshot dall'app del bookmaker. Bet Tracker usa **Gemini AI** per leggere partite, quote, importo e bookmaker e compila il modulo: controlli i dati e salvi.

### Storico e risultati automatici
Consulta tutte le schedine con filtri per stato (Vinta, Persa, In attesa, Annullata), modalità e bookmaker. Segna l'esito di ogni partita con un tocco, oppure lascia che l'app cerchi da sola i risultati mentre è aperta (serve la chiave Gemini). La vincita la calcola l'app; per le schedine chiuse in anticipo puoi registrare il **cashout**.

<p align="center">
  <img src="assets/screenshots/04-storico.png" alt="Storico schedine con filtri" width="720" />
</p>

### Statistiche
Tre schede ti danno un quadro completo delle performance:

| Scheda | Cosa mostra |
|--------|-------------|
| **Conti bookmaker** | Saldo per bookmaker, profitto e perdita, ricariche e prelievi |
| **Riepilogo** | Schedine totali, % vincita, ROI, investito e vinto, andamento del bankroll, distribuzione quote |
| **Approfondimenti** | Performance per fascia di quota, singola contro multipla, profitto degli ultimi 7 e 30 giorni, miglior e peggior scommessa, strisce di vittorie e sconfitte, % vincita attesa contro reale |

<p align="center">
  <img src="assets/screenshots/05-saldo.png" alt="Conti per bookmaker" width="49%" />
  <img src="assets/screenshots/07-insights.png" alt="Approfondimenti sulle performance" width="49%" />
</p>

### Chat AI
Fai domande sui tuoi dati in linguaggio naturale. L'assistente, basato su **Gemini**, analizza le tue statistiche e risponde a domande come:
- *"Come sto andando nel calcio rispetto al basket?"*
- *"Qual è il mio ROI sulle multiple sopra quota 3.00?"*
- *"Confronta i miei risultati tra i vari bookmaker"*

L'AI analizza solo i tuoi dati. Non dà mai consigli di scommessa o pronostici.

<p align="center">
  <img src="assets/screenshots/08-chat.png" alt="Assistente AI Chat" width="720" />
</p>

### Condividi Schedine
Genera un link pubblico per qualsiasi schedina. Chi lo apre vede partite, quote, importo e risultato senza un account, ma non il tuo nome. Un contatore mostra quante volte è stato aperto, e puoi disattivare il link quando vuoi.

### Impostazioni
- **Profilo**: info account e logout
- **Risultati automatici (Gemini)**: la tua chiave gratuita per import da foto, risultati automatici e chat
- **Notifiche**: avviso del browser quando una schedina si chiude, mentre l'app è aperta
- **Preferenze**: valuta (EUR/USD/GBP), aggiornamento automatico dei risultati
- **Lingua**: italiano e inglese, con rilevamento della lingua del browser
- **Gestione Dati**: export Excel e CSV, import da CSV, copia di sicurezza JSON e ripristino, archiviazione delle schedine vecchie
- **Zona Pericolosa**: elimina l'account e tutti i dati, con doppia conferma

<p align="center">
  <img src="assets/screenshots/09-impostazioni.png" alt="Pagina impostazioni" width="720" />
</p>

---

## Come si Usa

Qui i passi essenziali. Ogni passo ha la sua sezione nella [Guida all'uso](GUIDA.it.md).

### Prova la Demo
Apri [bet-tracker-by-bonn.web.app](https://bet-tracker-by-bonn.web.app) e tocca **Prova la demo** nella schermata di accesso. L'app si apre con schedine, bookmaker e statistiche di esempio: puoi girare tutte le pagine e aggiungere schedine di prova.

- Non serve un account
- I dati di esempio restano solo nella scheda del browser e spariscono quando la chiudi; non passano nell'account che crei dopo
- Import da foto, risultati automatici, condivisione e chat mostrano un invito a registrarti

### 1. Accedi
Accedi con **Google** oppure registrati con **email e password**. Al primo accesso una breve guida ti chiede se vuoi i risultati automatici e le notifiche.

### 2. Configura la Chiave AI (Opzionale)
In **Impostazioni**, riquadro **Risultati automatici (Gemini)**, incolla la tua chiave gratuita (si crea su [aistudio.google.com](https://aistudio.google.com)), tocca **Testa chiave** e poi **Salva chiave**. Sblocca import da foto, risultati automatici e chat. [Come ottenerla e quali dati vengono inviati a Google](GUIDA.it.md#11-la-chiave-gemini).

### 3. Registra i Soldi sui Conti
In **Statistiche > Conti bookmaker** tocca **Ricarica** per ogni bookmaker. Il saldo parte da zero: se avevi già dei soldi sul conto, inseriscili come prima ricarica.

### 4. Aggiungi la Prima Schedina
- Tocca **Nuova**
- Scegli **Reale** o **Virtuale**
- Aggiungi una o più partite con sport, squadre, tipo di scommessa, pronostico e quota
- Inserisci importo e bookmaker, e scegli **Dal conto del bookmaker** o **In contanti**
- Tocca **Salva Schedina**

In alternativa usa **Importa da foto** e controlla i dati letti dall'AI prima di salvare.

### 5. Segna i Risultati
Con l'aggiornamento automatico attivo l'app cerca gli esiti da sola mentre è aperta. Altrimenti, nello **Storico**, tocca **Vinta** o **Persa** su ogni partita. La vincita, il saldo e le statistiche si aggiornano da soli. [Cashout, rimborsi e partite annullate](GUIDA.it.md#6-segnare-lesito).

### 6. Analizza le Performance
Apri **Statistiche** per capire dove vinci, dove perdi e come cambia la tua strategia nel tempo.

### 7. Installa come App (Opzionale)
Bet Tracker è una PWA. Su iPhone: Safari, pulsante Condividi, **Aggiungi alla schermata Home**. Su Android: Chrome, menu, **Installa app**. Funziona anche senza connessione: puoi consultare i dati e inserire schedine, che vengono inviate quando torni online.

<p align="center">
  <img src="assets/screenshots/10-mobile-saldo.png" alt="Vista saldo su mobile" width="270" />
  &nbsp;&nbsp;
  <img src="assets/screenshots/11-mobile-stats.png" alt="Vista statistiche su mobile" width="270" />
</p>

> **Da sapere**: le schedine vinte o perse create più di 2 mesi fa vengono alleggerite in automatico (restano importi, quote ed esito, si perdono nomi delle squadre, note e link condiviso). Per conservare tutto, salva ogni tanto una copia di sicurezza. [Dettagli](GUIDA.it.md#14-archiviazione-automatica-delle-schedine-vecchie).

---

## Requisiti

| Requisito | Dettagli |
|-----------|----------|
| **Browser** | Qualsiasi browser moderno (Chrome, Safari, Firefox, Edge) |
| **Account** | Account Google oppure email e password (non serve per la demo) |
| **Funzionalità AI** | Chiave API Gemini gratuita ([ottienila qui](https://aistudio.google.com)), con i limiti giornalieri del piano gratuito di Google |
| **Costo** | Completamente gratuito |

---

## Stack Tecnologico

Bet Tracker è una single-page application costruita con:

| Livello | Tecnologia |
|---------|------------|
| **Frontend** | React 18, TypeScript 5.6, Vite 6 |
| **Stile** | Tailwind CSS 3, componenti shadcn/ui, icone Lucide |
| **Stato** | Zustand (globale), React Query (stato server) |
| **Backend** | Firebase Authentication (Google ed email), Cloud Firestore (database), Firebase Hosting |
| **AI** | Google Gemini, modelli Flash (chat, lettura delle ricevute, ricerca dei risultati con Google Search) |
| **Grafici** | Recharts |
| **Form** | React Hook Form + validazione Zod |
| **i18n** | i18next con rilevamento automatico lingua browser |
| **PWA** | vite-plugin-pwa, Service Worker, supporto offline |
| **Export Dati** | CSV, XLSX (SheetJS), backup/ripristino JSON |

### Aspetti Architetturali
- **Design mobile-first responsive** con tema scuro e chiaro
- **Isolamento dei dati** tramite regole Firestore: ogni utente legge e scrive solo i propri dati
- **Chiave Gemini nel profilo dell'utente**: salvata nel suo documento Firestore, leggibile solo da lui; le chiamate a Gemini partono dal browser
- **Funzionamento offline**: cache locale e coda delle modifiche in IndexedDB, sincronizzata al ritorno della connessione
- **Nessun server proprio**: l'app parla direttamente con Firebase e con l'API Gemini

---

## Privacy e Sicurezza

I tuoi dati stanno nel database Firebase dell'app, legati al tuo account e protetti dalle regole di sicurezza di Firestore: nessun altro utente può leggerli. Come in ogni app Firebase, il gestore del progetto ha accesso tecnico al database dalla console di Google.

Quando usi le funzioni AI, i dati necessari (la foto della ricevuta, le partite da verificare, il riepilogo per la chat) vengono inviati a Google con la tua chiave Gemini. [Cosa viene inviato, nel dettaglio](GUIDA.it.md#quali-dati-partono-verso-google).

Per tutti i dettagli, consulta la [Policy di Sicurezza](SECURITY.it.md).

---

## Licenza

Questo progetto è rilasciato con una [licenza personalizzata](LICENSE). L'app è gratuita per uso personale.

---

## Supporto

Per bug, dubbi o proposte apri una segnalazione nelle [Issues](https://github.com/AndreaBonn/BetTracker-by-Bonn/issues). Per le vulnerabilità segui la [Policy di Sicurezza](SECURITY.it.md#segnalare-una-vulnerabilità).

---

## Autore

**Andrea Bonacci** ([GitHub](https://github.com/AndreaBonn))

---

## Sostieni il progetto

Bet Tracker è gratuita. Se ti è utile e vuoi contribuire, puoi lasciare un'offerta tramite PayPal. L'importo lo scegli tu ed è del tutto facoltativo.

<p align="center">
  <a href="https://paypal.me/AndreaBonacci19">
    <img src="https://img.shields.io/badge/Dona-PayPal-00457C?logo=paypal&logoColor=white&style=for-the-badge" alt="Dona con PayPal" />
  </a>
</p>

Se preferisci non donare, anche una stella sulla [repository GitHub](https://github.com/AndreaBonn/BetTracker-by-Bonn) aiuta altre persone a scoprire il progetto.

---

<p align="center">
  <sub>Bet Tracker non incoraggia il gioco d'azzardo. È uno strumento di tracciamento personale. Gioca responsabilmente.</sub>
</p>
