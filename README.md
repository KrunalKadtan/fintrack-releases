# Fintrack

[![Latest Release](https://img.shields.io/github/v/release/KrunalKadtan/fintrack-releases?style=flat-square&label=Latest%20APK&color=5D5FEF)](https://github.com/KrunalKadtan/fintrack-releases/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/KrunalKadtan/fintrack-releases/total?style=flat-square&color=10B981)](https://github.com/KrunalKadtan/fintrack-releases/releases)
![Platform](https://img.shields.io/badge/Platform-Android%20(ARM64%20%2F%20ARMv7)-3DDC84?style=flat-square)

**Personal finance tracker + group expense splits — all in one place.**

Track expenses, income, transfers, budgets, and 1-on-1 debts across all your accounts, and split shared costs with friends or roommates. **No bank logins. No SMS permissions.**

> **Note:** This repository hosts public Android APK releases and release notes for Fintrack. The application source code is maintained in a private repository.

---

## Download

👉 **[Download the Latest Android APK](https://github.com/KrunalKadtan/fintrack-releases/releases/latest)**

Look for **`fintrack-v<version>.apk`** under **Assets** on the latest release page.

---

## Features

- **Multi-Account Tracking** — Manage balances across **Cash**, **UPI**, **Card**, **Wallet**, and **Bank** accounts.
- **Expenses, Income & Transfers** — Log transactions with pre-seeded and custom categories, or record account-to-account transfers without double-counting spend.
- **Budgets** — Set category budgets for custom date ranges and monitor spending progress.
- **1-on-1 Debts & Settlements** — Track money lent (*They owe me*) and borrowed (*I owe them*) per contact, with an audited settlement history.
- **Group Expense Splits** — Create groups, add shared expenses with exact cent-level split math, track who paid, and settle up cleanly.
- **In-App Updates** — Built-in update notifications check for new APK releases and install updates directly inside the app (plus instant over-the-air JS fixes).
- **Light & Dark Mode** — Adaptive theme with an offline status banner when connectivity drops.

---

## How to Install (Android)

1. Open the **[Latest Release](https://github.com/KrunalKadtan/fintrack-releases/releases/latest)** and download **`fintrack-v*.apk`**.
2. Tap the downloaded `.apk` file from your notifications or **Files** app.
3. If Android prompts you, enable **Install unknown apps** for your browser / file manager.
4. Tap **Install** and open **Fintrack**.

> **Future updates:** Once installed, Fintrack checks for new releases on launch and prompts you with an **Update Available** modal so you can download and install newer APKs right from inside the app (you may be asked once to allow Fintrack to install packages).

---

## Privacy & Permissions

Fintrack is intentionally **manual-first and privacy-respecting**:

- **No bank / aggregator linking**
- **No SMS / notification reading permissions**
- Only requests Android's **`REQUEST_INSTALL_PACKAGES`** permission so the in-app updater can launch the system installer when you choose to update.

---

## Tech Stack (Under the Hood)

- **Mobile:** React Native, Expo, React Navigation, Zustand, Expo SecureStore
- **Backend:** Node.js, Express, Prisma ORM, PostgreSQL
- **Auth & Security:** JWT with refresh-token rotation & reuse detection, Helmet, rate limiting
- **Infrastructure & CI/CD:** Render, Neon PostgreSQL, GitHub Actions (signed ARM APK builds + EAS OTA updates)

---

## Troubleshooting & FAQ

### Why does the first load or login take 30–60 seconds?
The backend runs on Render's free tier, which puts the server to sleep after **15 minutes of inactivity**. When you open the app after an idle period, the first request wakes the server back up (usually **30–60 seconds**). Once awake, everything responds immediately.

### "App not installed" or update blocked?
- Make sure Android's **Install unknown apps** permission is enabled for your browser/files app (and for **Fintrack** when using the in-app updater).
- If you previously installed a different debug/EAS build with a different signing key, uninstall it first before installing the signed GitHub Release APK.

---

## Feedback & Bug Reports

Found a bug or have a feature suggestion? Open an issue in **[Issues](https://github.com/KrunalKadtan/fintrack-releases/issues)** with:
- Your app version (shown in the app / release tag)
- Android device & OS version
- Steps to reproduce (and screenshots if helpful)
