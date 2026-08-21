# PGP Admissions Daily Brief — live dashboard

One static file (`index.html`). It reads the Masters' Union admissions Google Sheet
(Dashboard tab) from the viewer's browser through a seven-step transport chain,
so **sheet edits appear without any redeploy**. It re-reads on load, every 5 minutes,
on tab focus, and via Refresh.

## Update an existing deployment
Replace `index.html` in the repo with this one and commit — Vercel redeploys
automatically. The header should switch to "Live from Google Sheet" or
"Live via public relay".

## First deployment (GitHub + Vercel)
1. github.com/new → create a repo → "uploading an existing file" → drag both files → Commit.
2. vercel.com/new → Import the repo → preset **Other**, no build command → Deploy.

## If it ever shows "Seeded export" on the hosted URL
Open the banner's **How to go live → Connection doctor**. It tests every path,
including a plain reachability ping of docs.google.com, and tells you exactly
which layer is blocking. Copy the report and share it.

Data source: spreadsheet `15B5rA37y_3FDQZUStHHSOHMAmvWZKMyoj7MXu6c9OY8`,
tab `Dashboard` (gid `1258256953`). Sheet must remain "Anyone with the link can view".
