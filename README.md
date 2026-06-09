# aterrahire-www

Marketing landing page for AterraHire. Static site served by Cloudflare Workers
(Workers with static assets — the convergent model CF is steering toward as
Pages is wound down).

## Develop

```sh
npm install
npm run dev   # local at http://localhost:8787
```

## Deploy

```sh
npm run deploy
```

Then in the Cloudflare dashboard, attach routes:
- `www.aterrahire.com/*` — most specific, beats the platform's `*.aterrahire.com`
- `aterrahire.com/*` — apex, or set a CF Redirect Rule sending apex → www

## Files

- `public/index.html` — the landing page (single file, no build step)
- `public/{favicon.svg, favicon.png, logo-aterrahire.svg}` — brand assets,
  copies of `app/src/lib/assets/...`. Keep in sync if the platform updates.
- `wrangler.jsonc` — Worker config; static-only, no entry script.
