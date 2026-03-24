# Image Background Remover

Free, fast, no-signup image background removal powered by [Remove.bg](https://www.remove.bg/) API.

## Architecture

```
Browser → Cloudflare Pages (frontend) → Cloudflare Worker (proxy) → Remove.bg API
```

- No image storage — all processing in memory
- Zero server maintenance

## Project Structure

```
├── frontend/
│   └── index.html        # Single-page app (drag & drop upload, preview, download)
└── worker/
    ├── index.js          # Cloudflare Worker (proxies to Remove.bg)
    └── wrangler.toml     # Worker config
```

## Setup

### 1. Deploy the Worker

```bash
cd worker
npm install -g wrangler
wrangler login
wrangler deploy

# Set your Remove.bg API key as a secret (never hardcode it)
wrangler secret put REMOVE_BG_API_KEY
```

### 2. Update the Worker URL in frontend

Edit `frontend/index.html` and replace:
```js
const WORKER_URL = "https://image-bg-remover-worker.YOUR_SUBDOMAIN.workers.dev/remove-bg";
```
with your actual Worker URL from step 1.

### 3. Deploy the Frontend

Push `frontend/index.html` to Cloudflare Pages (connect your GitHub repo in the Cloudflare dashboard).

## Get a Remove.bg API Key

Sign up at [remove.bg](https://www.remove.bg/api) — free tier includes 50 API calls/month.

## License

MIT
