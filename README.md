# Trip Ledger

A travel expense tracker I made after Triple shut down in November 2026 and took its trip ledger with it. It's a single static page that works offline once installed and keeps all records on the phone.

## What it does

- A separate ledger for each trip, split into pre-trip and day-by-day spending
- Amounts in the local currency, converted to KRW. Each expense keeps the rate used when it was entered.
- Seven categories: flights, stay, transport, food, shopping, sightseeing, other
- Each expense is either shared or personal. Personal ones stay out of the settlement.
- Shared costs are split by who paid and who joined, with a short list of who pays whom
- "My spending only" view, a budget bar, and breakdowns by category, day and payment method
- Currency converter
- CSV import (columns are matched by name, so Triple exports should work) and CSV export
- Full JSON backup and restore

## Install on iPhone

This repo contains a password-locked build.

1. Serve the files with GitHub Pages (main branch, root).
2. Open the Pages URL in Safari, then Share → Add to Home Screen.
3. Open it from the home screen and enter the password. "Remember on this device" skips the prompt next time.

After the first load it opens without a connection. Fetching live exchange rates needs a connection; offline, it uses the last rate entered.

## Privacy

- Records live in localStorage on the phone. Nothing is sent to GitHub or any server.
- The app itself is encrypted with AES-GCM, using a key derived from the password with PBKDF2-SHA256 (600,000 iterations). Without the password you only get a lock screen, and the code can't be read.
- This protects the app files, not the records on the phone. With "remember" on, anyone holding the unlocked phone can open it.
- The encrypted file is public, so use a long password.
- The page has a noindex tag. It keeps the page out of search results but doesn't block access.

## Updating

1. Build a new locked package from the updated app.
2. Bump `VERSION` in `sw.js`.
3. Replace the files in the repo. Records on the phone are kept.

If an unlocked build was ever pushed, it stays in the git history. Start a fresh repo instead.

## Backups

Each install keeps its own storage, so Safari tabs, the home screen app and other devices don't share data. Export a JSON backup before switching phones or reinstalling.

## Built with

Plain HTML, CSS and JavaScript in one file. localStorage, a service worker, a web app manifest and the Web Crypto API. No framework, no backend.
