<p align="center">
  <img src="assets/icon.png" alt="BetTracker" width="120" height="120" style="border-radius: 20px;" />
</p>

<h1 align="center">Bet Tracker by Bonn</h1>

<p align="center">
  <strong>Track, analyze, and improve your sports betting performance.</strong><br/>
  A free Progressive Web App, no download required.
</p>

<p align="center">
  <a href="https://bet-tracker-by-bonn.web.app">
    <img src="https://img.shields.io/badge/Open_App-BetTracker-10b981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open Bet Tracker" />
  </a>
  <a href="#try-the-demo">
    <img src="https://img.shields.io/badge/Try_the_Demo-No_sign--up-f59e0b?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Try the demo, no sign-up" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=white" alt="React 18" />
  <img src="https://img.shields.io/badge/TypeScript-5.6-3178c6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Firebase-10-ffca28?logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-06b6d4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/PWA-Installable-5a0fc8?logo=pwa&logoColor=white" alt="PWA" />
</p>

<p align="center">
  <a href="README.it.md">Italiano</a> · <a href="GUIDE.md">User Guide</a> · <a href="SECURITY.md">Security</a>
</p>

<p align="center">
  <img src="assets/screenshots/06-statistiche.png" alt="Bet Tracker statistics dashboard" width="760" />
</p>

---

## Contents

- [What is Bet Tracker?](#what-is-bet-tracker)
- [Features](#features)
- [How to Use It](#how-to-use-it)
- [Requirements](#requirements)
- [Tech Stack](#tech-stack)
- [Privacy and Security](#privacy-and-security)
- [License](#license)
- [Support](#support)
- [Author](#author)
- [Support the project](#support-the-project)

---

## What is Bet Tracker?

Bet Tracker is a personal sports betting tracker that helps you understand your betting habits through data. It does not encourage gambling. It gives you a clear, honest picture of your results so you can make informed decisions.

Whether you bet with real money or just want to simulate without risk, Bet Tracker keeps everything in one place: your bet slips, bookmaker accounts, performance statistics and AI-powered analysis.

This page introduces the app. Step-by-step instructions, special cases (cash out, refunds, starting balance, CSV format) and answers to common problems are in the **[User Guide](GUIDE.md)**.

---

## Features

### New Bet Slip
Create single or multiple bets with teams, sport, competition, bet type, odds, stake and bookmaker. The app computes total odds and potential winnings for you. Choose between **Real** (real money) and **Virtual** (simulation) mode, and say whether you paid from the bookmaker account or in cash.

<p align="center">
  <img src="assets/screenshots/03-nuova-schedina.png" alt="New bet slip form" width="720" />
</p>

### Import from photo (AI)
Take a picture of the receipt or a screenshot from your bookmaker's app. Bet Tracker uses **Gemini AI** to read matches, odds, stake and bookmaker and fills in the form: you check the data and save.

### History and automatic results
Browse all your bet slips with filters for status (Won, Lost, Pending, Voided), mode and bookmaker. Mark each match with one tap, or let the app look up results by itself while it is open (requires a Gemini key). The app computes the winnings; for bet slips closed early you can record a **cash out**.

<p align="center">
  <img src="assets/screenshots/04-storico.png" alt="Bet slip history with filters" width="720" />
</p>

### Statistics
Three tabs give you a complete performance overview:

| Tab | What it shows |
|-----|---------------|
| **Bookmaker accounts** | Balance per bookmaker, profit and loss, deposits and withdrawals |
| **Summary** | Total bet slips, win rate, ROI, staked vs won, bankroll trend, odds distribution |
| **Insights** | Performance by odds range, single vs multiple, profit over the last 7 and 30 days, best and worst bet, win and loss streaks, expected vs actual win rate |

<p align="center">
  <img src="assets/screenshots/05-saldo.png" alt="Bookmaker accounts" width="49%" />
  <img src="assets/screenshots/07-insights.png" alt="Performance insights" width="49%" />
</p>

### AI Chat
Ask questions about your data in plain language. The assistant, based on **Gemini**, analyses your statistics and answers questions like:
- *"How am I doing on football compared to basketball?"*
- *"What's my ROI on multiples with odds above 3.00?"*
- *"Compare my results across bookmakers"*

The AI only analyses your data. It never gives betting tips or predictions.

<p align="center">
  <img src="assets/screenshots/08-chat.png" alt="AI Chat assistant" width="720" />
</p>

### Share Bet Slips
Generate a public link for any bet slip. People who open it see matches, odds, stake and result without an account, but not your name. A counter shows how many times it was opened, and you can disable the link at any time.

### Settings
- **Profile**: account info and logout
- **Automatic results (Gemini)**: your free key for photo import, automatic results and chat
- **Notifications**: a browser notice when a bet slip settles, while the app is open
- **Preferences**: currency (EUR/USD/GBP), automatic result updates
- **Language**: Italian and English, following the browser language
- **Data Management**: Excel and CSV export, CSV import, JSON backup and restore, archiving of old bet slips
- **Danger Zone**: delete the account and all data, with double confirmation

<p align="center">
  <img src="assets/screenshots/09-impostazioni.png" alt="Settings page" width="720" />
</p>

---

## How to Use It

The essential steps. Each one has its own section in the [User Guide](GUIDE.md).

### Try the Demo
Open [bet-tracker-by-bonn.web.app](https://bet-tracker-by-bonn.web.app) and tap **Try the demo** on the sign-in screen. The app opens with sample bet slips, bookmakers and statistics: you can browse every page and add test bet slips.

- No account needed
- Sample data lives only in that browser tab and disappears when you close it; it does not move to the account you create later
- Photo import, automatic results, sharing and chat show an invitation to sign up

### 1. Sign In
Sign in with **Google** or sign up with **email and password**. On first sign-in a short walkthrough asks whether you want automatic results and notifications.

### 2. Set Up Your AI Key (Optional)
In **Settings**, box **Automatic results (Gemini)**, paste your free key (create it at [aistudio.google.com](https://aistudio.google.com)), tap **Test key** then **Save key**. It unlocks photo import, automatic results and chat. [How to get it and what data is sent to Google](GUIDE.md#11-the-gemini-key).

### 3. Record the Money on Your Accounts
In **Stats > Bookmaker accounts** tap **Top-up** for each bookmaker. Balances start at zero: if you already had money on the account, enter it as a first top-up.

### 4. Add Your First Bet Slip
- Tap **New**
- Choose **Real** or **Virtual**
- Add one or more matches with sport, teams, bet type, pick and odds
- Enter stake and bookmaker, and choose **From the bookmaker account** or **In cash**
- Tap **Save Bet Slip**

Or use **Import from photo** and check the data read by the AI before saving.

### 5. Settle Your Bets
With automatic updates on, the app looks up outcomes by itself while it is open. Otherwise, in **History**, tap **Won** or **Lost** on each match. Winnings, balances and statistics update by themselves. [Cash out, refunds and voided matches](GUIDE.md#6-settle-a-bet-slip).

### 6. Analyze Your Performance
Open **Stats** to see where you win, where you lose and how your strategy changes over time.

### 7. Install as App (Optional)
Bet Tracker is a PWA. On iPhone: Safari, Share button, **Add to Home Screen**. On Android: Chrome, menu, **Install app**. It also works offline: you can browse your data and add bet slips, which are sent when you are back online.

<p align="center">
  <img src="assets/screenshots/10-mobile-saldo.png" alt="Balance view on mobile" width="270" />
  &nbsp;&nbsp;
  <img src="assets/screenshots/11-mobile-stats.png" alt="Statistics view on mobile" width="270" />
</p>

> **Good to know**: won or lost bet slips created more than 2 months ago are slimmed down automatically (outcome, stakes and odds stay; team names, notes and share link are removed). To keep everything, save a backup copy from time to time. [Details](GUIDE.md#14-automatic-archiving-of-old-bet-slips).

---

## Requirements

| Requirement | Details |
|-------------|---------|
| **Browser** | Any modern browser (Chrome, Safari, Firefox, Edge) |
| **Account** | Google account or email and password (not needed for the demo) |
| **AI Features** | Free Gemini API key ([get one here](https://aistudio.google.com)), within the daily limits of Google's free tier |
| **Cost** | Completely free |

---

## Tech Stack

Bet Tracker is a single-page application built with:

| Layer | Technology |
|-------|------------|
| **Frontend** | React 18, TypeScript 5.6, Vite 6 |
| **Styling** | Tailwind CSS 3, shadcn/ui components, Lucide icons |
| **State** | Zustand (global), React Query (server state) |
| **Backend** | Firebase Authentication (Google and email), Cloud Firestore (database), Firebase Hosting |
| **AI** | Google Gemini Flash models (chat, receipt reading, result lookup with Google Search) |
| **Charts** | Recharts |
| **Forms** | React Hook Form + Zod validation |
| **i18n** | i18next with automatic browser language detection |
| **PWA** | vite-plugin-pwa, Service Worker, offline support |
| **Data Export** | CSV, XLSX (SheetJS), JSON backup/restore |

### Architecture Highlights
- **Mobile-first responsive design** with dark and light theme
- **Data isolation** through Firestore rules: each user reads and writes only their own data
- **Gemini key in the user profile**: stored in the user's Firestore document, readable only by them; Gemini calls start from the browser
- **Offline support**: local cache and change queue in IndexedDB, synced when the connection is back
- **No servers of its own**: the app talks directly to Firebase and the Gemini API

---

## Privacy and Security

Your data is stored in the app's Firebase database, tied to your account and protected by Firestore security rules: no other user can read it. As with any Firebase app, the project owner has technical access to the database through the Google console.

When you use the AI features, the data they need (the receipt photo, the matches to check, the summary for the chat) is sent to Google with your Gemini key. [Exactly what is sent](GUIDE.md#what-data-goes-to-google).

For full details, see the [Security Policy](SECURITY.md).

---

## License

This project is released under a [custom license](LICENSE). The app is free to use for personal purposes.

---

## Support

For bugs, questions or ideas, open a report in the [Issues](https://github.com/AndreaBonn/BetTracker-by-Bonn/issues). For vulnerabilities, follow the [Security Policy](SECURITY.md#reporting-a-vulnerability).

---

## Author

**Andrea Bonacci** ([GitHub](https://github.com/AndreaBonn))

---

## Support the project

Bet Tracker is free to use. If it helps you and you want to give something back, you can leave a tip via PayPal. The amount is up to you and it is entirely optional.

<p align="center">
  <a href="https://paypal.me/AndreaBonacci19">
    <img src="https://img.shields.io/badge/Donate-PayPal-00457C?logo=paypal&logoColor=white&style=for-the-badge" alt="Donate with PayPal" />
  </a>
</p>

If you would rather not donate, a star on the [GitHub repository](https://github.com/AndreaBonn/BetTracker-by-Bonn) also helps other people find the project.

---

<p align="center">
  <sub>Bet Tracker does not encourage gambling. It is a personal tracking tool. Bet responsibly.</sub>
</p>
