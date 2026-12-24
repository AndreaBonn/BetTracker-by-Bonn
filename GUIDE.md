# Bet Tracker User Guide

<p align="right">
  <a href="GUIDA.it.md">Italiano</a> · <a href="README.md">Back to README</a>
</p>

This guide walks you through Bet Tracker step by step, assuming you have never used it. Words in **bold** are the exact names of the buttons, tabs and options you see on screen (English interface). Some pictures were taken with an earlier version and show the Italian interface or slightly different labels: the text is authoritative.

The app lives at [bet-tracker-by-bonn.web.app](https://bet-tracker-by-bonn.web.app).

## Contents

1. [What you need](#1-what-you-need)
2. [Try the demo without an account](#2-try-the-demo-without-an-account)
3. [Create an account and first sign-in](#3-create-an-account-and-first-sign-in)
4. [Add a bet slip](#4-add-a-bet-slip)
5. [Import a bet slip from a photo](#5-import-a-bet-slip-from-a-photo)
6. [Settle a bet slip](#6-settle-a-bet-slip)
7. [Bookmaker accounts: deposits, withdrawals and balance](#7-bookmaker-accounts-deposits-withdrawals-and-balance)
8. [Real and Virtual](#8-real-and-virtual)
9. [Statistics and insights](#9-statistics-and-insights)
10. [AI Chat](#10-ai-chat)
11. [The Gemini key](#11-the-gemini-key)
12. [Share a bet slip](#12-share-a-bet-slip)
13. [Export, back up, restore](#13-export-back-up-restore)
14. [Automatic archiving of old bet slips](#14-automatic-archiving-of-old-bet-slips)
15. [Using it offline](#15-using-it-offline)
16. [Install it on your phone](#16-install-it-on-your-phone)
17. [Notifications](#17-notifications)
18. [Currency and language](#18-currency-and-language)
19. [Delete your account](#19-delete-your-account)
20. [Troubleshooting](#20-troubleshooting)
21. [Report a problem](#21-report-a-problem)

---

## 1. What you need

| What | Required? | Notes |
|------|-----------|-------|
| A recent browser (Chrome, Safari, Firefox, Edge) | Yes | On a computer or a phone |
| A Google account **or** an email address | Yes, except for the demo | Needed to save your data |
| A Google Gemini key | No | Only for the AI features: photo import, automatic results, chat. See [section 11](#11-the-gemini-key) |

The app is free. Nothing to download.

---

## 2. Try the demo without an account

1. Open the app and, on the sign-in screen, tap **Try the demo**.
2. **History** opens with sample bet slips, bookmakers and transactions. You can browse every page and add test bet slips.

Good to know:

- **Demo data lives only in that browser tab.** It survives a page reload, but disappears when you close the tab.
- **Not available in the demo**: photo import, result updates, sharing, AI Chat, notifications and data deletion. They show an invitation to sign up instead.
- When you tap **Sign up** in the demo banner, the demo data is wiped and the sign-up page opens. **Test bet slips do not move to your real account.**

---

## 3. Create an account and first sign-in

There are two ways in:

- **Sign in with Google**: pick your Google account in the window that opens.
- **Email and password**: tap **Don't have an account? Sign up** and enter an email and a password. If you forget the password, tap **Forgot password?** then **Send reset link**: you get an email to choose a new one.

On your first sign-in the app takes you through four steps:

1. Welcome: tap **Let's go →**.
2. How it works: tap **Next →**.
3. Automatic results: choose **Yes, look them up** if you want the app to check match outcomes by itself (it will ask for a Gemini key, see [section 11](#11-the-gemini-key)), or **No, I'll mark them**. You can change this later in **Settings**.
4. Notifications: **Enable notifications** or **No thanks, not now**. Then **Start using BetTracker! →**.

At the end, the page to add your first bet slip opens.

The navigation bar has five items: **New**, **History**, **Stats**, **AI Chat**, **Settings**.

---

## 4. Add a bet slip

Go to **New**.

<p align="center">
  <img src="assets/screenshots/03-nuova-schedina.png" alt="Bet slip form" width="720" />
</p>

1. **Mode**: choose **Real** (real money) or **Virtual** (simulation). The difference is explained in [section 8](#8-real-and-virtual).
2. **Matches**: for each match enter sport, home team, away team, competition, date, bet type, pick and odds. Tap **Add match** for another one.
   - Sports: Soccer, Tennis, Basketball, Football, Volleyball, Rugby, Other. The bet types offered depend on the sport.
   - **Add condition** adds a second condition on the same match (for example "2 + No Goal").
3. **Stake**: how much you bet.
4. **Bookmaker**: the bookmaker name (for example Snai, bet365). Always spell it the same way: bookmaker accounts are grouped by name.
5. **How did you pay?**
   - **From the bookmaker account**: the stake is taken from that bookmaker's balance.
   - **In cash**: the stake does not touch the balance (useful for bets placed in a shop).
6. Tap **Save Bet Slip**.

What the app does for you:

- **It computes the total odds** by multiplying the odds of the matches, and the **potential win** (stake times total odds). Total odds cannot be typed in: if your bookmaker shows a different total, check the single odds you entered.
- **It decides whether it is a Single or a Multiple** from the number of matches.

You need the odds of each match, printed on the receipt: with only the total odds the app cannot compute the bet slip.

Required fields: teams, date, odds, stake and, for bet types that need it, the pick. For virtual bet slips the stake is optional: if you leave it empty it counts as 10.

---

## 5. Import a bet slip from a photo

Requires the Gemini key ([section 11](#11-the-gemini-key)).

1. In **New**, in the **Got the receipt?** box, tap **Import from photo**.
2. Upload an image or tap **Camera**. Accepted formats: JPEG, PNG, WebP, up to 10 MB.
3. Tap **Analyze with Gemini AI**. The AI reads matches, odds, stake and bookmaker.
4. Check the summary and tap **Use this data**: the form is filled in, **but the bet slip is not saved yet**.
5. Fix anything the AI misread (an odd, a team name) and tap **Save Bet Slip**.

The image is sent to Google for analysis.

---

## 6. Settle a bet slip

A bet slip can be **Pending**, **Won**, **Lost** or **Voided** (refund). The outcome is set **match by match**; the app derives the bet slip outcome:

- one lost match and the bet slip is **Lost**;
- all won: **Won**;
- all voided: **Voided**, and the stake goes back to the balance;
- a voided match inside a multiple counts as odds 1: the bet slip stays valid on the other matches.

**The app computes the winnings** (stake times the product of the odds of the non-voided matches). You do not enter them.

### By hand

1. Go to **History** and open the bet slip.
2. On each match tap **Won** or **Lost**. If you made a mistake, **Reset** puts it back to pending.

There is no button to mark a match as voided by hand: that outcome is set by the automatic update. Without a Gemini key, a refund cannot be recorded as such.

### Automatically

If you saved a Gemini key and **Auto-update results** is on in **Settings** (it is on by default):

- the app looks up the results of **pending** matches using Gemini with Google Search;
- it does so **only while the app is open**: a first check after about ten seconds, then every two minutes, and at most once every ten minutes per bet slip;
- when it finds a result, it sets Won, Lost or Voided by itself;
- **it never changes matches you marked by hand**;
- if the pick cannot be interpreted (for example an **Other** bet type written as free text), the match stays **Pending** and you mark it by hand.

You can also trigger the check from **History** with **Refresh result** on a bet slip, or **Refresh all**.

Results come from a web search made by the AI, not from an official sports data provider: if an outcome looks wrong, fix it by hand with **Won**, **Lost** or **Reset**.

### Cash out

If you closed the bet slip early with the bookmaker:

1. In **History** tap **Cash Out** on the bet slip.
2. Enter in **Cash out amount** what you received and tap **Confirm Cash Out**.

The cash out amount replaces the winnings in the balance. If you made a mistake, **Remove cash out** undoes it.

<p align="center">
  <img src="assets/screenshots/04-storico.png" alt="Bet slip history with filters" width="720" />
</p>

**History** can be filtered by status, mode (**Real only** / **Virtual only**) and bookmaker.

---

## 7. Bookmaker accounts: deposits, withdrawals and balance

Go to **Stats** and open the **Bookmaker accounts** tab.

<p align="center">
  <img src="assets/screenshots/05-saldo.png" alt="Bookmaker accounts" width="720" />
</p>

- To record a deposit tap **Top-up**, pick the bookmaker, enter the amount and tap **Confirm deposit**.
- For a withdrawal tap **Withdrawal** then **Confirm withdrawal**.

**Each bookmaker balance starts at zero.** If you already had money on the account, record it as a first **Top-up**.

How a bookmaker balance is computed:

```
balance = deposits - withdrawals - stakes paid from the account + winnings (or cash out) + refunds
```

Only **Real** bet slips paid **From the bookmaker account** count. Virtual bet slips and those paid in cash do not touch the balance.

---

## 8. Real and Virtual

| | Real | Virtual |
|---|---|---|
| What it is | A bet with real money | A simulation, to test a strategy without spending |
| Counts in bookmaker balances | Yes | No |
| Counts in ROI | Yes | No |
| Counts in won and lost totals | Yes | Yes, when the **Stats** filter is on **All** |

In **Stats** you can pick **Real**, **Virtual** or **All** to see the numbers separately.

---

## 9. Statistics and insights

The **Stats** page has three tabs:

| Tab | What it shows |
|-----|---------------|
| **Bookmaker accounts** | Balance per bookmaker, profit and loss, recent deposits and withdrawals |
| **Summary** | Number of bet slips, win rate, ROI, staked and won, bankroll trend, odds distribution |
| **Insights** | Results by odds range, singles vs multiples, profit over the last 7 and 30 days, best and worst bet slip, win and loss streaks, expected vs actual win rate |

<p align="center">
  <img src="assets/screenshots/07-insights.png" alt="Performance insights" width="720" />
</p>

---

## 10. AI Chat

Requires the Gemini key and an account (not available in the demo).

Go to **AI Chat** and ask a question about your data, for example "What is my ROI on multiples above odds 3?". The assistant answers from your statistics. It never gives tips or predictions.

To answer, for each question the app sends Google: your overall statistics, balances per bookmaker, your last 20 bet slips (teams, odds, stakes, bookmakers) and the last 10 messages of the conversation.

---

## 11. The Gemini key

The Gemini key is a personal code that lets the app use Google's AI on your behalf. It unlocks photo import, automatic results and AI Chat. Without a key everything else works as usual.

### How to get one

1. Go to [aistudio.google.com](https://aistudio.google.com) and sign in with a Google account.
2. Find the option to create an API key ("Get API key") and create one.
3. Copy the key.

### Where to paste it

1. In Bet Tracker go to **Settings**, box **Automatic results (Gemini)**.
2. Paste the key in the **API Key** field.
3. Tap **Test key** to check it works, then **Save key**.

### Costs and limits

- Google offers a free tier with a limited number of requests per day. Google sets the limits and may change them: the current ones are on AI Studio.
- When the limit is reached, AI features stop answering until the daily reset. The app automatically tries several Gemini models before giving up.
- The request counter in **Settings** is an estimate kept on that device, not Google's official count.

### What data goes to Google

Requests go straight from your browser to Google, not through any Bet Tracker server:

- **Photo import**: the receipt image.
- **Automatic results**: sport, teams, date and competition of pending matches; to settle them, also bet type and pick. Never stakes or odds.
- **AI Chat**: the data listed in [section 10](#10-ai-chat).

Google handles this data under the Gemini API terms of service, which differ between the free and the paid tier. Read them before sending information you consider private.

---

## 12. Share a bet slip

1. In **History** tap **Share** on the bet slip.
2. In the **Share Bet Slip** window tap **Copy link** and send it to anyone.

People who open the link need no account and see: outcome, matches, odds, stake, potential and actual winnings, and how many times the link was opened. **They do not see your name, your email or the bet slip notes.**

To revoke the link, open **Share** again and tap **Disable**: from then on the link shows nothing.

The link also stops working when you delete the bet slip, when the bet slip is archived ([section 14](#14-automatic-archiving-of-old-bet-slips)) or when you delete your account.

---

## 13. Export, back up, restore

All in **Settings**, box **Data Management**.

| Button | What it does |
|--------|--------------|
| **Download your bet slips (Excel)** | An `.xlsx` file for Excel or Google Sheets |
| **Save a backup copy** | A `.json` file with bet slips, account transactions and profile settings. It does not contain the Gemini key |
| **Restore a copy** | Loads a `.json` file saved earlier |
| **Other formats (CSV)** → **Export as CSV** / **Import from CSV** | A comma-separated text file |

Good to know:

- **Changing phone needs no backup**: your data is in your account. Just sign in with the same Google account or email.
- **Restore merges, it does not overwrite**: it adds what is missing and skips what is already there. Restoring the same file twice creates no duplicates.
- **The CSV to import** must use the same format the app exports: the safest way is to start from a file exported by Bet Tracker. One row per match; rows with the same **ID Schedina** form a multiple. Column headers are in Italian: ID Schedina, Data, Tipo, Modalità, Sport, Casa, Ospite, Competizione, Tipo Scommessa, Pronostico, Quota, Importo, Quota Totale, Vincita Potenziale, Stato, Vincita Effettiva, Bookmaker, Note, Data Partita. Bet slips imported from CSV are treated as paid from the bookmaker account.

---

## 14. Automatic archiving of old bet slips

At every sign-in the app slims down **won or lost bet slips created more than 2 months ago**:

- **kept**: outcome, stakes, odds, sport and bet type, so balances and statistics do not change;
- **lost**: team names, competition, pick, notes and share link.

This cannot be undone. To keep every detail, use **Save a backup copy** from time to time ([section 13](#13-export-back-up-restore)). You can run the same step by hand with **Archive old bet slips (> 2 months)**.

---

## 15. Using it offline

Without a connection you can **browse** the data already loaded and also **add, edit and delete** bet slips: changes wait in a queue on the device and are sent when the connection is back. A notice shows while you are offline.

AI features do not work offline. If a change still fails after 5 attempts it is dropped: after a long time offline, check that your latest bet slips are there.

---

## 16. Install it on your phone

You can add Bet Tracker to your home screen and open it like an app.

**iPhone and iPad (Safari)**

1. Open [bet-tracker-by-bonn.web.app](https://bet-tracker-by-bonn.web.app) in Safari.
2. Tap the Share button (the square with the arrow pointing up).
3. Choose **Add to Home Screen** and confirm.

**Android (Chrome)**

1. Open the address in Chrome.
2. Tap the three-dot menu at the top right.
3. Choose **Install app** (or **Add to Home screen**) and confirm.

**Computer (Chrome or Edge)**: an install icon appears in the address bar; click it and confirm.

<p align="center">
  <img src="assets/screenshots/10-mobile-saldo.png" alt="Bookmaker accounts on a phone" width="270" />
  &nbsp;&nbsp;
  <img src="assets/screenshots/11-mobile-stats.png" alt="Statistics on a phone" width="270" />
</p>

---

## 17. Notifications

When a bet slip becomes Won, Lost or Voided, the app shows a browser notification with the outcome and the matches.

- Turn them on during the first sign-in or in **Settings** with **Push notifications**; the browser asks for permission.
- **They only arrive while the app is open** (even in another tab): the app does not send notifications when it is closed.
- If the browser blocked them, the app tells you: allow them again from the site settings in your browser (padlock icon next to the address, then Notifications, then Allow).

---

## 18. Currency and language

- **Currency** (in **Settings**): EUR, USD or GBP. It only changes the symbol and number format; it **does not convert** amounts you already entered.
- **Language**: Italian or English. On first launch the app follows the browser language; you can change it in **Settings**.

---

## 19. Delete your account

1. Consider a backup first with **Save a backup copy**.
2. Go to **Settings** → **Danger Zone** → **Delete account and all data**.
3. Confirm twice.

Bet slips, transactions, share links, profile and finally the account are deleted. **There is no going back.**

If your last sign-in was a long time ago, for security the app deletes the data but asks you to sign out and back in before deleting the account itself: sign in again and repeat.

---

## 20. Troubleshooting

**Total odds differ from my bookmaker's.**
The app multiplies the match odds. Check the single odds: one typo changes the total.

**A bet slip stays Pending although the match is over.**
Possible causes: no Gemini key, automatic update turned off, the app was not left open, the pick cannot be interpreted, or the free Gemini limit is used up. Mark it by hand with **Won** or **Lost**.

**The automatic update set a wrong outcome.**
Fix it with **Won**, **Lost** or **Reset**: matches marked by hand are never touched again.

**A bookmaker balance looks wrong.**
Check that the money you already had is recorded as a **Top-up**, that the bookmaker name is always spelled the same, and that each bet slip has the right **How did you pay?** choice.

**AI features do not answer.**
Check the key with **Test key**. If the test passes, you have probably reached Google's free daily limit.

**My bookmaker refunded a match and I don't use automatic updates.**
The Voided outcome is set only by the automatic update ([section 6](#6-settle-a-bet-slip)). Without a Gemini key there is no way to record the refund.

**I lost the demo data.**
That is expected: the demo stores nothing beyond the browser tab.

---

## 21. Report a problem

For bugs, questions or ideas, open a report in the repository [Issues](https://github.com/AndreaBonn/BetTracker-by-Bonn/issues). For security vulnerabilities follow the [Security Policy](SECURITY.md#reporting-a-vulnerability) instead, and do not open a public issue.
