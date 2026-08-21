# PGP Admissions Daily Brief — live dashboard

One static file (`index.html`). It reads the Masters' Union admissions Google Sheet
(Dashboard tab) directly from the viewer's browser, so **sheet edits appear on the
dashboard without any redeploy** — it re-reads on load, every 5 minutes, on tab
focus, and via the Refresh button. Redeploy only if the dashboard code itself changes.

## Deploy with GitHub + Vercel (5 minutes)

1. **GitHub** → github.com/new → name it (e.g. `pgp-daily-brief`) → Create repository.
2. On the new repo page, click **"uploading an existing file"**, drag in
   `index.html` and `README.md`, and **Commit**.
3. **Vercel** → vercel.com/new → **Import** the repo →
   Framework preset **Other**, no build command, output directory blank → **Deploy**.
4. Your live URL is ready (e.g. `https://pgp-daily-brief.vercel.app`).
   Share it — anyone with the link sees live data.

### Alternative: add to an existing Vercel project
Drop `index.html` into that project's `public/` folder as `daily-brief.html`,
push, and it serves at `https://<your-app>.vercel.app/daily-brief.html`.

## Requirements
- The Google Sheet stays shared as **"Anyone with the link can view"** (already set).
- Data source: spreadsheet `15B5rA37y_3FDQZUStHHSOHMAmvWZKMyoj7MXu6c9OY8`,
  tab `Dashboard` (gid `1258256953`). Override without code changes via
  `?sheet=<id>&gid=<gid>` on the URL.

## How it stays honest
- Renders instantly from an embedded seed, then upgrades to the live read.
- Header states the mode: **Live from Google Sheet** / **Seeded export** (+ reason & retry).
- ~105 blocking validation checks gate publishing; `#admin` on the URL shows them,
  the transport used, and known source variances.
