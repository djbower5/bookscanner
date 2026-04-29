# Book Inventory Tool

A mobile-first web app for scanning book ISBNs, looking up metadata, and managing used book inventory — with optional Shopify integration for pushing listings live.

No build step. No dependencies to install. Open `index.html` and go.

---

## Features

- **Camera barcode scanning** — uses your phone's rear camera via the ZXing library to scan ISBN barcodes in real time
- **Manual ISBN entry** — type any ISBN-10 or ISBN-13 and hit Look Up
- **Open Library metadata lookup** — auto-fills title, author, publish date, page count, cover image, subjects, and slug
- **Book preview card** — shows cover thumbnail and subject tags immediately after lookup
- **Full inventory form** — condition, price, notes, description, ratings count, and more
- **Persistent local storage** — inventory survives page refreshes; nothing sent to a server by default
- **History view** — filterable list (All / Pending / Pushed) with per-book stats (total scanned, pending count, total value)
- **CSV export** — one-tap export of your full inventory as a dated `.csv` file
- **Shopify push** — push individual entries to a Shopify store (requires a CORS proxy; see [docs/shopify-setup.md](docs/shopify-setup.md))

---

## Deploy for Free

### Option A — Netlify Drop (fastest, no account needed)

1. Go to [netlify.com/drop](https://app.netlify.com/drop)
2. Drag the `bookscanner/` folder onto the page
3. Netlify gives you a live URL instantly

To use a custom domain or enable continuous deployment, create a free Netlify account and import this GitHub repo.

### Option B — Vercel

1. Install the Vercel CLI: `npm i -g vercel`
2. From the `bookscanner/` directory: `vercel`
3. Follow the prompts — your app will be live at a `*.vercel.app` URL

Or connect this GitHub repo at [vercel.com/new](https://vercel.com/new) for automatic deploys on every push.

---

## How to Use

### Scanning a book
1. Open the app on your phone
2. Tap **SCAN BARCODES**
3. Tap **START CAMERA SCAN** — grant camera permission when prompted
4. Point the camera at the ISBN barcode on the back of the book
5. The barcode is detected automatically; metadata loads from Open Library

### Manual lookup
1. Type an ISBN-10 or ISBN-13 into the ISBN field
2. Tap **LOOK UP** (or press Enter)
3. Metadata fills in automatically if the book is in Open Library

### Saving an entry
1. Fill in or verify the auto-filled details (Title is required)
2. Set **Condition** and **Price**
3. Tap **SAVE ENTRY** — the book is saved to local storage and you're taken to History

### Viewing inventory
1. Tap **VIEW HISTORY**
2. Filter by All / Pending / Pushed
3. Stats bar shows total scanned, pending count, and total inventory value

### Exporting CSV
1. Go to **VIEW HISTORY**
2. Tap **Export CSV**
3. A dated file (`inventory-YYYY-MM-DD.csv`) downloads to your device

---

## Connecting Shopify

The **PUSH ↑** button on each history item sends the entry to Shopify's Admin API. Because Shopify's API doesn't allow direct browser requests (CORS), you need a small proxy server in between.

See **[docs/shopify-setup.md](docs/shopify-setup.md)** for step-by-step instructions on:
- Getting a Shopify Admin API token
- Deploying a free CORS proxy (Cloudflare Worker or Render)
- Wiring the proxy URL into the app

---

## Local Development

No build step required — this is a single HTML file served statically.

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/bookscanner.git
cd bookscanner

# Open directly in browser
open index.html

# Or serve locally (avoids camera permission issues on some browsers)
npx serve .
# then open http://localhost:3000
```

> **Camera note:** Most browsers require HTTPS (or `localhost`) to access the camera. Use `npx serve` or deploy to Netlify/Vercel for camera scanning to work on mobile.

---

## Project Structure

```
bookscanner/
├── index.html          — the entire app (HTML + CSS + JS, no build step)
├── README.md           — this file
├── .gitignore
└── docs/
    └── shopify-setup.md — Shopify API token + CORS proxy setup guide
```

---

## Tech Stack

| Piece | What it does |
|---|---|
| [ZXing JS](https://github.com/zxing-js/library) `@0.19.1` | Barcode decoding via WebRTC camera stream |
| [Open Library API](https://openlibrary.org/dev/docs/api) | Free ISBN → book metadata lookup |
| `localStorage` | Persistent inventory, no backend needed |
| Vanilla JS / CSS | Zero framework dependencies |
