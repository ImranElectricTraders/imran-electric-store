# Imran Electric Traders — Public Store Repository

Is folder ko GitHub par **ek alag PUBLIC repository** (e.g. `imran-electric-store`) mein upload karein.

> **IMPORTANT:** Apna Flutter source code folder (`lib/`, `android/`, `email_service.dart`) kabhi PUBLIC repository mein upload na karein — sirf is `github_store_repo/` folder ke andar wali files upload karein.

## Files
- `catalog.json` — Categories, products, prices & delivery settings (Android app offline sync ke liye)
- `version.json` — Latest APK version & download link (app update popup ke liye)
- `images/` — Product photos & logo
- `index.html` — Customers ke liye free APK download & live catalog website (GitHub Pages)

## Setup Steps (Sirf Ek Dafa)
1. GitHub par free account bana kar **New Public Repository** banayein: `imran-electric-store`
2. Is `github_store_repo/` folder ke andar ki saari files (`catalog.json`, `version.json`, `index.html`, `images/`) upload karein.
3. Repo **Settings → Pages → Source: Deploy from a branch (`main` / root)** on karein.
   - Aapki free website URL hogi: `https://<YOUR_USERNAME>.github.io/imran-electric-store/`
4. Android app ke `lib/services/remote_config.dart` mein `YOUR_GITHUB_USERNAME` replace kar dein apni real username se.
5. GitHub **Settings → Developer settings → Personal access tokens → Fine-grained tokens** se ek token banayein (sirf `imran-electric-store` repo select karein, **Contents: Read and write** permission).
6. Apne PC par `admin_panel/index.html` double-click kar ke kholein, username/repo/token enter karein, aur bina coding ke products & categories add/publish karein!
