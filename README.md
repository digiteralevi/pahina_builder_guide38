# pahina_builder_guide38

Pahina Builder Master Guide (static page).

## Cloudflare (since Dec 22, 2026)
- Runs as a Cloudflare Worker with static files: `wrangler.jsonc`, `.assetsignore` (keeps README and config files out of the upload).
- `worker.js` only runs for `/import-your-answers.mp4` so Safari can play it (206 range answers). Add a new local video path to `run_worker_first` in wrangler.jsonc.
- Cloudflare deploys from Git by itself after every push.

## Ink + Marigold (since Dec 25, 2026, Levi's brand colors for every Pahina app)
- Dark ink (#0F1115, #14171D, #1B1F27), paper (#F6F6F4) and one marigold accent (#F0BE4A; #7A5200 for marigold text on white). Text on marigold is ink, never white.
- Never add purple, violet, indigo, glow gradients or sparkle icons. Colors picked by the owner or saved by users are not changed.

