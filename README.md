# pahina_builder_guide38

Pahina Builder Master Guide (static page).

## Cloudflare (since Dec 22, 2026)
- Runs as a Cloudflare Worker with static files: `wrangler.jsonc`, `.assetsignore` (keeps README and config files out of the upload).
- `worker.js` only runs for `/import-your-answers.mp4` so Safari can play it (206 range answers). Add a new local video path to `run_worker_first` in wrangler.jsonc.
- Cloudflare deploys from Git by itself after every push.
