# Krishna Anandam voice assistant

- `index.html` - the app (static page, hosted free on GitHub Pages).
- `worker/openrouter-proxy.js` - Cloudflare Worker that talks to OpenRouter. GitHub Pages cannot run it; deploy it on Cloudflare.

## Deploy the page
1. Settings > Pages > Source: Deploy from a branch > `main` / root > Save.
2. Open the Pages URL shown there.

## Deploy the Worker
1. Cloudflare > Workers & Pages > Create > paste `worker/openrouter-proxy.js` > Deploy.
2. Settings > Variables and Secrets:
   - `OPENROUTER_API_KEY` (Secret) - your OpenRouter key. Never commit it to GitHub.
   - `ALLOWED_ORIGINS` - `https://YOUR-USER.github.io,https://ai.krishnaanandam.com`
   - `MODEL` / `FALLBACK_MODEL` (optional)
3. Put the Worker URL in `PROXY_URL` near the top of the script in `index.html`, then commit.
