# Food and Spend Log

A mobile-first daily log for what you eat and what you spend. Add meals (with optional calories) and expenses in rupees by category, browse any day, and see the last seven days of spending.

Built as a single self-contained `index.html` with plain HTML, CSS and JavaScript. No build step, no dependencies, no backend.

## Features

- Log food with meal type (breakfast, lunch, snack, dinner) and optional calories
- Log spending in ₹ with a category and an optional note
- Entries are time-stamped when saved, or set the time yourself
- Step through days or pick any date
- Daily totals for spend, meals and calories
- Last 7 days spending chart with a category breakdown
- Edit and delete entries, with a confirm tap before delete
- Light and dark theme that follows the phone setting
- Works offline once loaded. Data is stored in the browser (`localStorage`) on your device

## Run it

Open `index.html` in a browser. To try it on a phone, host it with GitHub Pages (below).

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Open the repository, then **Settings → Pages**.
3. Under **Build and deployment**, set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.
5. Open that link on your phone and use **Add to Home Screen** to get an app-style icon.

## Data and privacy

Everything stays in your browser on the device you use. Nothing is sent to a server. Clearing site data removes the entries, and a different phone or browser starts with an empty log.

## Project structure

```
index.html   the whole app: markup, styles and script
README.md    this file
LICENSE      MIT licence
```

## Ideas to extend

- Export entries to CSV
- Monthly totals and budget limits per category
- Install as a PWA with a manifest and service worker
- Sync to Google Sheets through an Apps Script web app

## Author

Vinoth Kanna S

## Licence

MIT. See `LICENSE`.
