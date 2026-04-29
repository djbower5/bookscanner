# Shopify Integration Setup

This guide walks through getting a Shopify Admin API token and deploying a CORS proxy so the Book Inventory Tool can push listings directly to your Shopify store from the browser.

---

## Why a CORS Proxy?

Shopify's Admin REST API blocks direct browser requests for security reasons (CORS policy). To call it from a web app running on your phone or laptop, you need a thin proxy server that:

1. Receives the request from your browser
2. Forwards it to Shopify with your secret API token in the header
3. Returns the response to the browser

The proxy keeps your API token out of the client-side code.

---

## Step 1 — Get a Shopify Admin API Token

1. Log in to your Shopify Admin panel
2. Go to **Settings → Apps and sales channels → Develop apps**
3. Click **Create an app** and give it a name (e.g. "Book Inventory Tool")
4. Under **Configuration**, click **Configure Admin API scopes**
5. Enable these scopes:
   - `write_products` — create and update product listings
   - `read_products` — read existing products (needed to check for duplicates)
6. Click **Save**, then go to **API credentials**
7. Click **Install app**, then **Reveal token once**
8. **Copy and save the token** — it starts with `shpat_` and is shown only once

Your store URL looks like: `https://your-store-name.myshopify.com`

---

## Step 2 — Deploy a CORS Proxy

Choose one of the two free options below.

---

### Option A — Cloudflare Worker (recommended, free tier is generous)

1. Create a free account at [cloudflare.com](https://cloudflare.com)
2. Go to **Workers & Pages → Create application → Create Worker**
3. Replace the default code with:

```js
export default {
  async fetch(request, env) {
    const SHOPIFY_TOKEN = env.SHOPIFY_TOKEN;       // set in Worker env vars
    const SHOPIFY_STORE = env.SHOPIFY_STORE;       // e.g. your-store.myshopify.com

    if (request.method === 'OPTIONS') {
      return new Response(null, {
        headers: {
          'Access-Control-Allow-Origin': '*',
          'Access-Control-Allow-Methods': 'POST, GET, OPTIONS',
          'Access-Control-Allow-Headers': 'Content-Type',
        },
      });
    }

    const body = await request.json();
    const shopifyRes = await fetch(
      `https://${SHOPIFY_STORE}/admin/api/2024-01/products.json`,
      {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-Shopify-Access-Token': SHOPIFY_TOKEN,
        },
        body: JSON.stringify(body),
      }
    );

    const data = await shopifyRes.json();
    return new Response(JSON.stringify(data), {
      headers: {
        'Content-Type': 'application/json',
        'Access-Control-Allow-Origin': '*',
      },
    });
  },
};
```

4. Click **Deploy**
5. Go to **Settings → Variables** and add:
   - `SHOPIFY_TOKEN` = your `shpat_...` token
   - `SHOPIFY_STORE` = `your-store-name.myshopify.com`
6. Your proxy URL will be something like: `https://book-proxy.YOUR_SUBDOMAIN.workers.dev`

---

### Option B — Render (free web service)

1. Create a free account at [render.com](https://render.com)
2. Create a new **Web Service** and connect your GitHub repo (or paste the code below into a new repo)
3. Create a file `server.js`:

```js
const express = require('express');
const fetch = require('node-fetch');
const app = express();

app.use(express.json());
app.use((req, res, next) => {
  res.header('Access-Control-Allow-Origin', '*');
  res.header('Access-Control-Allow-Headers', 'Content-Type');
  if (req.method === 'OPTIONS') return res.sendStatus(200);
  next();
});

app.post('/push', async (req, res) => {
  const r = await fetch(
    `https://${process.env.SHOPIFY_STORE}/admin/api/2024-01/products.json`,
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-Shopify-Access-Token': process.env.SHOPIFY_TOKEN,
      },
      body: JSON.stringify(req.body),
    }
  );
  const data = await r.json();
  res.json(data);
});

app.listen(process.env.PORT || 3000);
```

4. Set environment variables in Render dashboard:
   - `SHOPIFY_TOKEN`
   - `SHOPIFY_STORE`
5. Your proxy URL will be: `https://your-service-name.onrender.com/push`

---

## Step 3 — Wire the Proxy URL into the App

Open `index.html` and find the `pushOne` function. Replace the simulated push with a real fetch call:

```js
async function pushOne(id) {
  const idx = history.findIndex(b => b.id === id);
  if (idx === -1) return;
  const b = history[idx];

  const PROXY_URL = 'https://YOUR_PROXY_URL_HERE';  // paste your proxy URL

  const payload = {
    product: {
      title: b.title,
      body_html: b.desc || '',
      vendor: b.author || '',
      product_type: 'Book',
      variants: [{
        price: b.price,
        sku: b.isbn || '',
        inventory_management: 'shopify',
      }],
      images: b.cover ? [{ src: b.cover }] : [],
      tags: [b.condition, b.pubYear, 'book'].filter(Boolean).join(', '),
    }
  };

  try {
    const res = await fetch(PROXY_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload),
    });
    const data = await res.json();
    if (data.product?.id) {
      history[idx].status = 'pushed';
      history[idx].shopifyId = data.product.id;
      saveHistory(); renderHistory(); updateStats();
      showToast('✓ Pushed to Shopify!');
    } else {
      showToast('Push failed — check proxy logs');
    }
  } catch(e) {
    showToast('Network error during push');
  }
}
```

---

## Testing the Integration

1. Add a test book entry in the app
2. Tap **PUSH ↑** on the entry
3. Check your Shopify Admin → Products — the listing should appear within a few seconds
4. The entry status in the app updates to **✓ Pushed**
