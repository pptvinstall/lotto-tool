# Georgia Lottery Hub (GA HUB)

> **Moved:** This repository is archived. The app is now at https://pptvinstall.github.io/jwood-tools/lotto-tool/ and its source lives in the `jwood-tools` repo under `lotto-tool/`.

A phone-friendly lottery app for Powerball, Mega Millions, Cash4Life and Georgia Fantasy 5. It shows the latest jackpots and draws, and builds "smart pick" numbers from past results. You can add it to your home screen like an app.

Lottery draws are random. Smart picks are for fun and don't raise your odds.

## How it works

The app has two parts:

1. **The app** (`index.html`, `app.js`): what you see on your phone.
2. **A Cloudflare Worker** (`cloudflare-worker.js`): a small online helper that gets the latest lottery results. The app asks it for data.

## Set it up

1. Deploy `cloudflare-worker.js` as a Cloudflare Worker. Its address looks like `https://your-worker.workers.dev`.
2. Host this folder anywhere that serves web pages (GitHub Pages, Cloudflare Pages and similar). Opening `index.html` straight from your computer won't work, because the browser blocks loading `app.js` that way.
3. Open the app, tap **Setup API**, paste your Worker address and tap **Test Connection**.

## Updating the app

Phones that installed the app keep a saved copy. When you change any file, raise the number in `CACHE_NAME` in `sw.js` (for example `v2` to `v3`) so phones pick up the new version.

<details>
<summary>Advanced details</summary>

- React 18.3.1, Babel standalone 8.1.7 and the Tailwind CDN load from the web. Versions are pinned so a new library release can't break the app.
- Worker endpoints: `/api/pb`, `/api/mm`, `/api/cash4life`, `/api/ga/fantasy5`.
</details>
