# Finance Tracker

A personal finance app built with React, Expo and TypeScript. It connects to your bank, shows where
your money goes, works out what you need to earn to keep or grow your lifestyle, and suggests ways
to earn more based on your expertise.

It runs on iOS, Android and the web from one codebase.

## What it does

| Tab | What you get |
| --- | --- |
| **Overview** | Spending so far this month compared with last month, biggest categories, six months of income and spending, account balances. |
| **Spending** | Spending by category (ranked bars), month by month, and the places you spend the most. One period filter scopes the whole screen. |
| **Activity** | Every transaction, with search. Tap one to move it to a different category. |
| **Plan** | How much you need to earn, before tax, to keep your lifestyle, to keep it and save, or to grow it. Shows the split between essentials, lifestyle, savings and tax, and ways to earn more matched to your field. |
| **Accounts** | Connect, sync and remove banks. Load or remove sample data. Erase everything. |

## Run it

The source folders are in this repository as two archives. Unzip `src.zip` and `assets.zip` in
the project folder first, so that `src/` and `assets/` sit beside `package.json`.

```bash
npm install
npx expo start
```

Then press `i` for the iOS simulator, `a` for Android, or `w` for the web. On a phone, install
Expo Go and scan the QR code.

With no setup, the app offers **sample data** so you can look around. Sample data is clearly
labelled on every screen.

## Connect your bank

Bank connections go through [Plaid](https://plaid.com). You need your own free Plaid account,
because the keys identify you to Plaid.

1. Create an account at <https://dashboard.plaid.com> and open **Developers → Keys**.
2. Copy `.env.example` to `.env.local` and fill in `PLAID_CLIENT_ID` and `PLAID_SECRET`.
3. Restart `npx expo start`, open **Accounts** and press **Connect a bank**.

Start with `PLAID_ENV=sandbox`. Sandbox uses practice banks: sign in with the username `user_good`
and the password `pass_good`.

For your real bank, apply for Plaid's free **Trial plan** in the dashboard (real data, up to 10 bank
connections, US and Canada), then set `PLAID_ENV=production` and use the production secret. Set
`PLAID_COUNTRY_CODES` if you bank outside the US.

The app uses Plaid's Hosted Link: the bank login opens in a secure browser sheet, so it works in
Expo Go with no native build. Your bank password is typed on Plaid's page and never reaches this app.

## AI income suggestions (optional)

The Plan tab always shows built-in ideas matched to your role, with the hours and rate worked out
from your own numbers. It can also ask Claude for ideas written for you. To turn that on, add
`ANTHROPIC_API_KEY` to `.env.local` and restart.

Only your role, skills and summary numbers are sent. No transactions, shop names or account details
leave your device for this.

## Where your data lives

- Balances, transactions, settings and your profile are stored **on your device only** (SQLite on
  phones, browser storage on the web).
- The server part of the app (the files ending in `+api.ts`) holds your keys and passes requests to
  Plaid and Claude. It stores nothing.
- After you connect a bank, the server encrypts the bank access token and hands the app the
  encrypted version to keep (in the Keychain or Keystore on phones). Only the server can open it,
  so the phone never holds a token that works against the bank directly.

The encryption key is `TOKEN_SEAL_KEY` in `.env.local`. Keep that file backed up somewhere safe:
if the key is lost or changed, stored connections can no longer be opened and each bank has to be
connected again, which matters on Plaid's Trial plan because it allows 10 connections in total. With
`TOKEN_SEAL_KEY` set you can change `PLAID_SECRET` at any time without reconnecting. (If it is not
set, the Plaid secret itself is used as the key.)

## Back up, and move to another device

**Accounts → Save a backup** writes one file with your banks, transactions, settings and the
encrypted bank connections. **Restore from a backup** on another phone or browser brings it all
across, and the banks keep working without being connected again. Banks already on that device are
kept.

Save a backup after you connect a bank. Your data lives only where you connected it (one browser
profile, or one phone), and on Plaid's Trial plan a lost connection cannot be replaced for free.

The file shows your transactions in readable form, so keep it private. The bank connections inside
it are encrypted and only work with this app's server and its `TOKEN_SEAL_KEY`.

## Using it on your iPhone

The app is not in the App Store. There are three ways to use it on a phone.

**The online version, in Safari. Works anywhere, with the computer switched off.** The app and its
server are hosted on Expo at <https://fintrack-1jt3rt.expo.app>. Open that address on the phone,
then use Share → Add to Home Screen to get an icon. The phone needs an internet connection to open
the app and to sync; it does not need this computer.

**Expo Go, for trying changes.** Install Expo Go from the App Store, join the same Wi-Fi as the
computer running `npx expo start`, and open the project from Expo Go. It works only while that
computer is on and reachable, because the computer is the server.

**A real install.** This needs an Apple Developer membership. Put the online address into `app.json`
as `origin` in the `expo-router` plugin, register the phone with
`npx eas-cli@latest device:create`, and build with
`npx eas-cli@latest build --platform ios --profile preview`. The phone needs Developer Mode switched
on to open it.

Whichever way you use, bring your banks across with **Accounts → Restore from a backup** instead of
connecting them again.

### The online version and its access code

The online server answers only devices that know your access code. The code is the `APP_API_SECRET`
line in `.env.production.local`. On each new device, open **Accounts**, type it under **Unlock your
server** and press **Unlock**. Capitals, spaces and dashes do not matter. The device remembers it.
Sample data and everything already downloaded work without the code; connecting, syncing and AI
ideas need it.

Do not give the code an `EXPO_PUBLIC_` name. That would build it into the app, where anyone who
opens the online version could read it.

The server's settings (the Plaid keys, `TOKEN_SEAL_KEY`, the AI key and `APP_API_SECRET`) are stored
in the Expo project as *sensitive* environment variables for the `production` environment. A
deployment keeps the settings it was made with, so after changing one, or after changing the app,
put a new version online:

```bash
npx eas-cli@latest env:set --name NAME --value VALUE --environment production --visibility sensitive
npx expo export --platform web
npx eas-cli@latest deploy --prod --environment production
```

Never run `eas env:pull` in this folder without `--path`: it writes to `.env.local` and would
replace the file that holds your encryption key.

## How the numbers are worked out

- **Spending** leaves out transfers between your own accounts and credit card payments (card
  purchases are already counted on the card). Refunds reduce the category they belong to.
- **The plan** uses your average spending over the last three complete months.
  - *Keep my lifestyle*: your spending, grossed up for tax.
  - *Keep it and save*: the same, plus your savings goal as a share of take-home pay.
  - *Grow it*: spending raised by your growth rate, plus savings and tax.
- **Tax** is one rate that you set, not a tax table. Check it against a payslip or last year's return.
- **Income ideas** use the hourly rate you enter. If you leave it empty, they use your current
  hourly income, marked up for contract work, and say so.

These are planning figures, not financial or tax advice.

## Development

```bash
npm test             # unit and flow tests
npx tsc --noEmit     # type check
npx expo lint        # lint
```

| Folder | What is in it |
| --- | --- |
| `src/app` | Screens (Expo Router) and server routes (`api/…+api.ts`). |
| `src/lib` | The logic, with no React in it: categories, spending totals, the plan, income ideas, sample data, storage. All tested. |
| `src/server` | Server-only code: the Plaid client, token encryption, request handlers, the Claude call. |
| `src/state` | The app's store, the server client, and the connect/sync/disconnect flows. |
| `src/components` | Shared UI and the three charts. |

The app has one look: dark, purple and glassy, whatever mode the phone is in. Colours live in
`src/constants/theme.ts`. The chart colours are a fixed, ordered set checked for colour-blind
separation against the dark surface, so keep their order if you change them.
