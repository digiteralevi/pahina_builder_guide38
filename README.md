# pahina_builder_guide38

Pahina Builder Master Guide (static page).

## Cloudflare (since Dec 22, 2026)
- Runs as a Cloudflare Worker with static files: `wrangler.jsonc`, `.assetsignore` (keeps README and config files out of the upload).
- `worker.js` only runs for `/import-your-answers.mp4` so Safari can play it (206 range answers). Add a new local video path to `run_worker_first` in wrangler.jsonc.
- Cloudflare deploys from Git by itself after every push.

## Ink + Marigold (since Dec 25, 2026, Levi's brand colors for every Pahina app)
- Dark ink (#101216; panels #191C21), paper (#F5F5F3) and one marigold accent (#F5A70A; #8A5300 for marigold text on white). Text on marigold is ink #14171C, never white. Same colors as Pahina Academy.
- Dark is the default everywhere, with a light switch that remembers the choice. Never follow the device setting by default.
- Never add purple, violet, indigo, glow gradients or sparkle icons. Colors picked by the owner or saved by users are not changed.

