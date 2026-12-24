# Security Policy

<p align="right">
  <a href="SECURITY.it.md">Italiano</a> · <a href="README.md">Back to README</a>
</p>

This document explains where your data goes in BetTracker, who can read it, and which technical measures protect it.

---

## Authentication

- **Two ways to sign in**: a Google account or email and password, both handled by Firebase Authentication.
- **Passwords never in the app database**: with Google sign-in the password stays with Google; with email and password, Firebase Authentication stores it as a hash. The app database (Firestore) holds no passwords.
- **Session management**: authentication tokens are managed by the Firebase SDK, refreshed automatically and stored in the browser.

## Data Isolation

Every piece of data you create in BetTracker is tied to your user ID and protected by **Firestore security rules enforced on Google's servers**. An excerpt:

```
match /schedine/{id} {
  allow read, update, delete: if request.auth.uid == resource.data.userId;
  allow create: if request.auth.uid == request.resource.data.userId;
}
```

This means:
- You can **read, modify and delete only your own data**: the database enforces it, not just the app code.
- Even if someone crafted a malicious API request, Firebase would reject any attempt to access another user's records.
- The same rules apply to your profile, bet slips and financial transactions.
- The rules apply to the app's users. As in any Firebase project, the project owner has technical access to the database through the Google console.

## Shared Bet Slips

When you share a bet slip, a **read-only snapshot** is created in a separate public collection. This snapshot:
- Contains matches, odds, stake, winnings and outcome. It does not contain your name, your email or the bet slip notes.
- Contains your account's anonymous identifier: the rules need it so that only you can delete the snapshot, and it is not shown on the page.
- Is accessible via a unique, non-guessable ID.
- Can only be created or deleted by the owner: to revoke it, tap **Share** then **Disable**.
- Is also deleted when you delete the bet slip, when the bet slip is archived after 2 months, or when you delete your account.
- The only publicly writable field is the visit counter.

## API Key Security

BetTracker's AI features (photo import, automatic results and chat) require a personal Gemini API key. Here's how it's handled:

- **Stored in your profile**: the key lives in your Firestore profile document, protected by the isolation rules above. The app does not encrypt it itself: Google's encryption at rest and the note on the project owner's access apply.
- **No intermediate server**: Gemini calls go from your browser to Google's API. BetTracker has no servers of its own that could see or relay the key.
- **No other user can read it**: only you can read your profile document.
- **Not in backups**: the JSON backup copy does not contain the key.
- **You can remove it at any time** from Settings.

### Data sent to Google by the AI features

| Feature | What is sent |
|---------|--------------|
| Photo import | The receipt image |
| Automatic results | Sport, teams, date, competition, bet type and pick of pending matches. Never stakes or odds |
| AI Chat | Overall statistics, balances per bookmaker, last 20 bet slips (teams, odds, stakes, bookmakers), last 10 messages |

Google handles this data under the Gemini API terms of service, which differ between the free and the paid tier.

## Data Storage

| Data | Where | Access |
|------|-------|--------|
| Bet slips | Cloud Firestore | Only your authenticated account |
| Bookmaker balances | Cloud Firestore | Only your authenticated account |
| Financial transactions | Cloud Firestore | Only your authenticated account |
| User profile + API key | Cloud Firestore | Only your authenticated account |
| Shared bet slips | Cloud Firestore | Public read (snapshot only) |
| Offline cache and changes waiting to be sent | IndexedDB (your browser) | Local device only |
| Language, AI request counter, demo data | localStorage and sessionStorage (your browser) | Local device only |

## What We Don't Do

- We **don't** collect analytics or usage telemetry.
- We **don't** use third-party tracking scripts (no Google Analytics, no Meta Pixel, no tracking cookies).
- We **don't** sell, share, or process your data for any purpose beyond the app's functionality.
- We **don't** run servers of our own: BetTracker runs in the browser and talks directly to Firebase services and the Gemini API.
- We **don't** store your data outside Firebase and your browser, except for the data you choose to send to Google through the AI features (see above).

## Account Deletion

You have full control over your data:

1. Go to **Settings > Danger Zone**.
2. Tap **Delete account and all data**: a double confirmation prevents accidental deletion.
3. All your data is permanently removed from Firestore: bet slips, transactions, profile and shared slips.
4. Then your Firebase Authentication account is deleted. If your last sign-in is not recent, Firebase refuses for security: the app tells you, you sign out, sign back in and repeat.
5. This action is irreversible.

## Data Portability

Before deleting your account, you can export all your data:

- **CSV export**: a text file with all bet slips.
- **Excel export**: a spreadsheet with all bet slips.
- **JSON backup copy**: bet slips, transactions and profile settings (without the Gemini key), re-importable into BetTracker.

## Infrastructure

BetTracker runs entirely on **Google Cloud** infrastructure through Firebase:

- **Firebase Hosting**: static site served over HTTPS only, with certificates managed by Google.
- **Cloud Firestore**: managed database with security rules enforced on the server and encryption at rest.
- **Firebase Authentication**: sign-in with Google (OAuth 2.0) or with email and password.

Data travels encrypted (HTTPS/TLS) and is encrypted at rest by Google Cloud's default encryption. To keep a personal copy of your data, use the JSON backup copy.

## Reporting a Vulnerability

If you discover a security vulnerability, please report it responsibly:

- **Contact**: write to the author through their [GitHub profile](https://github.com/AndreaBonn), without technical details in the first message.
- **Do not** open a public issue for security vulnerabilities.

For bugs that are not security-related, use the [Issues](https://github.com/AndreaBonn/BetTracker-by-Bonn/issues).

---

<p align="center">
  <sub>Last updated: December 2026</sub>
</p>
